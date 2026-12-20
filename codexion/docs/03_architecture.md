# 03 — Architecture (recommended design)

> This is a **design**, not code. You write every line. Names below are suggestions; if you rename a
> function or change a signature, update `docs/modules/*.md` (the contracts) in the same commit, because
> TESTER writes unit tests against those contracts.

## 1. Repository layout

```
codexion/                       ← git repo root
├── README.md                   ← graded deliverable (R-RDM-*)
├── AGENTS.md                   ← rules for AI agents working in this repo
├── TEACHER.md REVIEWER.md TESTER.md EVALUATOR.md
├── docs/                       ← all documentation (this folder)
└── coders/                     ← graded deliverable: Makefile + *.c + *.h (R-BLD-06)
    ├── Makefile
    ├── codexion.h              ← shared types + prototypes of every module except heap
    ├── app/        main.c                                       (+ test/ report/)
    ├── parsing/    parse_args.c parse_uint.c                    (+ test/ report/)
    ├── timing/     clock.c precise_sleep.c                      (+ test/ report/)
    ├── logger/     logger.c                                     (+ test/ report/)
    ├── heap/       heap.h heap_core.c heap_ops.c heap_sift.c heap_cmp.c (+ test/ report/)
    ├── simulation/ sim_init.c sim_run.c sim_destroy.c           (+ test/ report/)
    ├── dongle/     dongle_init.c dongle_acquire.c dongle_wait.c dongle_release.c (+ test/ report/)
    ├── coder/      coder_routine.c coder_actions.c              (+ test/ report/)
    └── monitor/    monitor_routine.c monitor_checks.c stop_flag.c (+ test/ report/)
```

- `test/` = written **only** by TESTER. `report/` = written by REVIEWER (`review_*.md`) and EVALUATOR
  (`evaluation_*.md`).
- `test/` and `report/` are **not pushed to Vogsphere** (Norm checks every `.c` in the repo → R-DLV-02).
  They are listed in `.gitignore`.
- Never name a header `time.h`, `sched.h`, `signal.h`… (shadowing system headers). That's why the module
  is `timing/` and the logger is `logger/`.
- Norm: max 5 functions per `.c` file (static helpers included), 25 lines per function → the file split
  above leaves room. Add files if needed; keep them inside their module.

## 2. Module dependency graph (lower layers know nothing about upper layers)

```
             app (main)
                 │
            simulation ───────────────┐
           /     │      \             │
       coder  monitor  dongle         │
          \      │      /   \         │
           logger │   heap   │        │
              \   │          │        │
               timing ── stop_flag ───┘
                 │
              parsing (pure, no threads)
```

`heap` and `parsing` are **pure** (no pthread, no time) → easiest to unit-test, build them early.

## 3. Data model

```
t_config      n_coders, t_burnout, t_compile, t_debug, t_refactor,
              compiles_required, cooldown, scheduler (FIFO | EDF)          ← immutable after parsing

t_request     coder_id, key (deadline ms or ticket), ticket                 ← element stored in heaps

t_heap        array of t_request, size, capacity, comparator function ptr   ← heap/heap.h (standalone)

t_dongle      mutex, cond, in_use, available_at (ms), queue (t_heap)

t_coder       id (1..n), thread, first/second dongle pointers (ordered by dongle index),
              state_mutex, last_compile_start (ms), compiles_done, sim back-pointer

t_sim         config, start_ms, coders[], dongles[], monitor thread,
              log_mutex  + stop flag   (stop is guarded BY log_mutex),
              ticket_mutex + next_ticket,
              gate_mutex + gate_cond + gate_open  (start "event")
```

Everything lives in **one `t_sim` allocated/declared in `main`** and passed by pointer → no globals (R-GLB-01).

Seating: coder index `i` (0-based, id `i+1`) uses dongles `i` and `(i+1) % n`.
`first` = the one with the lower index, `second` = the higher. With `n == 1` both are dongle 0 → special case.

## 4. The dongle protocol ("both-or-nothing", decision D-09)

**Acquire (coder c):**
1. Compute the key: FIFO → new ticket; EDF → `last_compile_start + t_burnout` (+ a ticket for ties).
2. Lock `first.mutex`, then `second.mutex` (**always lower index first** — mutex lock ordering).
3. Push the same request into **both** heaps.
4. Loop:
   - if stop → unlock both, return "stopped";
   - if c is **top of both heaps** AND both `!in_use` AND `now ≥ available_at` for both →
     pop both, set `in_use = 1` on both, unlock, log `has taken a dongle` ×2, return "ok";
   - otherwise compute a wake-up time (cooldown end if that's what we wait for, else now + ~1 ms),
     unlock `second`, `pthread_cond_timedwait(first.cond, first.mutex, wake)`, re-lock `second`.

**Release:** lock both (same order), `in_use = 0`, `available_at = now + cooldown`, unlock,
`pthread_cond_broadcast` on both conds.

**Why it is correct (you must be able to say this in the defense):**
- *No mutex deadlock*: every thread that holds two dongle mutexes took them in increasing index order →
  no cycle in the wait-for graph.
- *No resource deadlock*: a coder never holds one dongle while waiting for the other → **Coffman
  "hold and wait" is broken**.
- *Progress*: requests are totally ordered by (key, ticket). The globally smallest pending request is top
  of both of its heaps, so it is served as soon as its dongles are free and cooled.
- *Fairness / no starvation*: FIFO tickets only grow; EDF keys of re-requests are later than keys of
  coders already waiting. A waiting request always ends up being the smallest among its neighbours.
- *Cooldown*: enforced by the `now ≥ available_at` predicate inside the same critical section as the grant.
- *No duplication*: `in_use` is only read/written under the dongle mutex.

**Known weakness (be honest in defense):** a waiter whose *second* dongle gets released is not woken by
that broadcast (it sleeps on its *first* dongle's cond) → it relies on the bounded `timedwait` (~1 ms).
Upgrade path: a per-coder **event** (mutex + cond + flag) signalled by the releaser for the new top of each
released dongle's queue.

**Alternative you should know:** *resource hierarchy* (take lower dongle, log, then higher dongle, log).
Simpler, deadlock-free by ordering, but keeps hold-and-wait: a coder can sit on one dongle while waiting,
starving its other neighbour. See `docs/theory/06_concurrency_problems.md`.

## 5. Threads and their loops

**Coder thread**
```
wait start gate
if n == 1 → take the only dongle, log once, sleep until stop, return
while not stop:
    acquire (logs 2×"has taken a dongle")            → stopped? break
    lock state: last_compile_start = now; unlock      (monitor reads it)
    log "is compiling";  sleep t_compile (interruptible)
    release both dongles
    lock state: compiles_done++; unlock
    log "is debugging";  sleep t_debug
    log "is refactoring"; sleep t_refactor
```

**Monitor thread**
```
wait start gate
loop every ~1 ms (usleep(1000) or less):
    for each coder: lock state, read last_compile_start & compiles_done, unlock
        if now - last > t_burnout → lock log, if !stop {stop = 1; print "burned out"}, unlock;
                                    wake everyone; return
    if every coder has compiles_done ≥ required → set stop; wake everyone; return
```
"wake everyone" = for each dongle: lock mutex, broadcast cond, unlock.

**Main thread:** parse → init → create coders + monitor → open gate → join all → destroy → return.

## 6. Shared-state table (REVIEWER checks every row)

| Data | Written by | Read by | Protected by |
|------|-----------|---------|--------------|
| `config`, `start_ms`, dongle pointers, ids | main (before threads) | all | nothing needed (immutable after gate opens) |
| `dongle.in_use`, `available_at`, `queue` | coders | coders | `dongle.mutex` |
| `coder.last_compile_start`, `compiles_done` | its coder | monitor | `coder.state_mutex` |
| `sim.stop` | monitor (and main on error) | everyone | `sim.log_mutex` |
| stdout | everyone | — | `sim.log_mutex` |
| `sim.next_ticket` | coders | coders | `sim.ticket_mutex` |
| `sim.gate_open` | main | everyone | `sim.gate_mutex` + `gate_cond` |

## 7. Global lock order (never take a lock of lower rank while holding a higher-rank one)

```
1 gate_mutex   (held alone)
2 dongle[low].mutex
3 dongle[high].mutex
4 coder.state_mutex
5 ticket_mutex
6 log_mutex    (leaf: never lock anything while holding it)
```

## 8. Logging rules
- Lock `log_mutex` → if `!stop`: compute timestamp **inside** the lock (output stays monotonic) → `printf` → unlock.
- Burnout: inside **one** critical section: check stop, set stop, print. Then nothing else can print.

## 9. Teardown order
join every created thread → destroy every cond/mutex that was successfully initialised → free heaps →
free arrays. Track "how many were initialised" so partial-init failures clean up exactly what exists.
