# M5 — Simulation lifecycle

**Dir:** `coders/simulation/` · **Time:** 9–11 h
**Requirements:** R-GLB-01/02/03, R-SIM-01/02/03/10, R-MON-03 · **Decisions:** D-12, D-13, D-14
**Theory:** `theory/03_threads.md`, `theory/05_condition_variables.md`, `theory/11_memory_and_tools.md`

## Responsibility
Own the `t_sim`: allocate, initialise, wire seats (who uses which dongle), create threads, open the start
gate, join, destroy, free. Correct cleanup on **every** partial failure.

## Contract
```
int  sim_init(t_sim *sim, const t_config *cfg);   /* 0 ok; on failure everything already freed */
int  sim_run(t_sim *sim);                         /* create coders + monitor, open gate, join all */
void sim_destroy(t_sim *sim);                     /* destroy mutexes/conds, free heaps & arrays   */
void sim_wait_start(t_sim *sim);                  /* blocks until the gate is open (cond_wait loop) */
```

## Behaviour
- Coder index `i` (id `i+1`) → dongles `i` and `(i+1) % n`; `first` = lower index; n == 1 → same dongle.
- Each dongle heap capacity ≥ 2 (only two neighbours can ever request it).
- `start_ms` and every `last_compile_start` set **before** the gate opens.
- If `pthread_create` fails at coder k: set stop, open gate, join the k created + monitor if created,
  destroy, return error (D-14).

## Definition of Done
- [ ] `valgrind --leak-check=full` 0 leaks for n = 1, 2, 5, 200 and for every error path
- [ ] Every `*_init` paired with exactly one `*_destroy`; never destroy a locked mutex
- [ ] No global variable anywhere (`nm`)
- [ ] Seating verified for n = 1, 2, 3, 5

## What TESTER should check
Leak/teardown under valgrind for many n; neighbours share exactly one dongle (n ≥ 3) or two (n == 2)
— observable end-to-end: two neighbours are never compiling at the same time.
