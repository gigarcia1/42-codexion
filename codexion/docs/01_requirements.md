# 01 — Requirements Matrix (source of truth, distilled)

Every rule below is extracted from the two authoritative files at the repo root:

- **[S]** `Codexion_subject.pdf` (subject v1.0, Spanish) — page number given as `S.p<N>`
- **[E]** `Codexion Correction Sheet.pdf` (evaluation scale) — section name given as `E.<section>`

Each requirement has a stable ID. Agents (TESTER, REVIEWER, EVALUATOR, TEACHER) **must cite these IDs** in
tests, reports and feedback. If this file and a PDF ever disagree, **the PDF wins** — fix this file.

Severity legend:
- **FATAL** — the evaluation sheet gives 0 (or stops the evaluation) if violated.
- **MAJOR** — a "No" on one of the evaluation sections.
- **MINOR** — expected by the subject, low risk of costing points, but still mandatory.

---

## 1. Build & language

| ID | Requirement | Source | Severity |
|----|-------------|--------|----------|
| R-BLD-01 | Written in **C**; the scale says **C89** | S.p7, E.Basics | FATAL |
| R-BLD-02 | Compiles with `cc` and `-Wall -Wextra -Werror -pthread`, **zero warnings** | S.p7, S.p13, E.Basics | FATAL |
| R-BLD-03 | Makefile has at least rules `$(NAME)`, `all`, `clean`, `fclean`, `re` | S.p7, S.p12 | FATAL |
| R-BLD-04 | Makefile must **not relink** (second `make` does nothing) | S.p7 | FATAL |
| R-BLD-05 | Binary is named exactly `codexion` | S.p12, E.Basics | FATAL |
| R-BLD-06 | Deliverables: `Makefile`, `*.c`, `*.h` inside directory **`coders/`** | S.p12 | FATAL |
| R-BLD-07 | **libft is NOT allowed** | S.p12 | FATAL |
| R-BLD-08 | Code follows the **Norm**; every `.c`/`.h` in the repo is checked (extra files too) | S.p7 | FATAL |
| R-BLD-09 | Only these external functions: `pthread_create, pthread_join, pthread_mutex_init, pthread_mutex_lock, pthread_mutex_unlock, pthread_mutex_destroy, pthread_cond_init, pthread_cond_wait, pthread_cond_timedwait, pthread_cond_broadcast, pthread_cond_destroy, gettimeofday, usleep, write, malloc, free, printf, fprintf, strcmp, strlen, atoi, memset` | S.p12, E.Ratings ("Forbidden function" flag) | FATAL |

> Notable functions that are **NOT** allowed: `pthread_cond_signal`, `pthread_detach`, `pthread_mutex_trylock`,
> `exit`, `calloc`, `strtol`, `clock_gettime`, `nanosleep`, `sched_yield`, `puts`, `perror`, `strerror`.

## 2. Global rules

| ID | Requirement | Source | Severity |
|----|-------------|--------|----------|
| R-GLB-01 | **No global variables** at all (subject); the scale stops the evaluation on any global mutable state managing dongles, scheduling or logging | S.p9, E.Global | FATAL |
| R-GLB-02 | No crash: segfault, bus error, double free, abort, uncontrolled termination | S.p7, E.Guidelines | FATAL |
| R-GLB-03 | No memory leaks (all heap memory freed before end of execution, on every exit path incl. errors) | S.p7, S.p13, E.Guidelines | FATAL |
| R-GLB-04 | No **data race** | E.Basics | FATAL |
| R-GLB-05 | No **deadlock** | E.Basics | FATAL |
| R-GLB-06 | No **interleaved log line** | E.Basics, S.p10 | FATAL |

## 3. Arguments

| ID | Requirement | Source | Severity |
|----|-------------|--------|----------|
| R-ARG-01 | Exactly 8 args, all mandatory, in this order: `number_of_coders time_to_burnout time_to_compile time_to_debug time_to_refactor number_of_compiles_required dongle_cooldown scheduler` | S.p9, S.p10, E.Basics | FATAL |
| R-ARG-02 | Reject negative numbers | S.p10 | MAJOR |
| R-ARG-03 | Reject non-integer values (`1.5`, `12abc`, `abc`, empty string, …) | S.p10 | MAJOR |
| R-ARG-04 | `scheduler` must be **exactly** `fifo` or `edf` (case-sensitive) | S.p9, S.p10, E.Basics | MAJOR |
| R-ARG-05 | Times are in **milliseconds** | S.p9 | MAJOR |
| R-ARG-06 | Invalid input → error message, **no threads started**, no leak, non-zero exit status (see decision D-02) | S.p10 + R-GLB-03 | MAJOR |

## 4. Simulation model

| ID | Requirement | Source | Severity |
|----|-------------|--------|----------|
| R-SIM-01 | Coders sit in a **circle**; coder 1 is next to coder N; coder K sits between K-1 and K+1 | S.p10 | MAJOR |
| R-SIM-02 | Coders are numbered **1..number_of_coders** | S.p10 | MAJOR |
| R-SIM-03 | **#dongles == #coders**; one dongle between each pair of neighbours; with **1 coder there is exactly 1 dongle** | S.p8, S.p12 | MAJOR |
| R-SIM-04 | Cycle: **compile → debug → refactor → (immediately) try to acquire dongles → compile …**; states are mutually exclusive | S.p8, S.p9 | MAJOR |
| R-SIM-05 | Compiling requires holding **two** dongles (left + right) simultaneously for the whole `time_to_compile` | S.p8, S.p9 | MAJOR |
| R-SIM-06 | After compiling, the coder **releases both dongles** then starts debugging | S.p8 | MAJOR |
| R-SIM-07 | Coders do **not communicate** and do **not know** if another is about to burn out | S.p8 | MINOR (design) |
| R-SIM-08 | Burnout: a coder burns out if it does not **start** compiling within `time_to_burnout` ms of the **start** of its last compile (or of the simulation start) | S.p9 | MAJOR |
| R-SIM-09 | Stop when a coder burns out **or** when **all** coders have compiled at least `number_of_compiles_required` times | S.p9, S.p13 | MAJOR |
| R-SIM-10 | Each coder is a **thread** created with `pthread_create` | S.p12, E.Basics | FATAL |

## 5. Dongles, cooldown, scheduling

| ID | Requirement | Source | Severity |
|----|-------------|--------|----------|
| R-DGL-01 | Each dongle's state protected by a **`pthread_mutex_t`** (no duplication: never held by two coders) | S.p12, E.Less easy | MAJOR |
| R-DGL-02 | A `pthread_cond_t` **may** be used for wait queues | S.p12 | — |
| R-DGL-03 | **Cooldown is mandatory**: after release, a dongle cannot be taken until `dongle_cooldown` ms have elapsed | S.p9, S.p12, E.Medium | MAJOR |
| R-DGL-04 | **Fair arbitration is mandatory**: when several coders request the same dongle, it is granted according to the scheduler | S.p13 | MAJOR |
| R-DGL-05 | `fifo`: grant to the request that **arrived first** | S.p9, S.p13 | MAJOR |
| R-DGL-06 | `edf`: grant to the coder with the **earliest deadline** = `last_compile_start + time_to_burnout` | S.p9, S.p13 | MAJOR |
| R-DGL-07 | Under `edf`, **nobody burns out** when parameters are viable (see `docs/theory/07_scheduling_fifo_edf.md` §viability) | S.p13 | MAJOR |
| R-DGL-08 | A **priority queue (heap)** must be implemented for FIFO/EDF scheduling | S.p13 | MAJOR |
| R-DGL-09 | **Recode**: EDF must be easily modifiable to prefer the **higher coder_id on equal deadlines**, validated by contention tests | E.Recode | MAJOR |

## 6. Monitor

| ID | Requirement | Source | Severity |
|----|-------------|--------|----------|
| R-MON-01 | A **separate monitor thread** detects burnout and stops the simulation | S.p13 | MAJOR |
| R-MON-02 | The `burned out` line is printed **≤ 10 ms** after the real burnout instant | S.p10, S.p13, E.Less easy | MAJOR |
| R-MON-03 | Coders waiting/sleeping must notice the stop and exit so threads can be joined (no hang) | R-GLB-05, R-SIM-09 | FATAL |

## 7. Logging

| ID | Requirement | Source | Severity |
|----|-------------|--------|----------|
| R-LOG-01 | Exact formats: `timestamp_in_ms X has taken a dongle`, `… is compiling`, `… is debugging`, `… is refactoring`, `… burned out` | S.p10 | MAJOR |
| R-LOG-02 | `timestamp_in_ms` = current time in ms (relative to simulation start, see examples S.p10/S.p13); `X` = coder number (1-based) | S.p10 | MAJOR |
| R-LOG-03 | One message never mixes with another; logging serialized by a **mutex** | S.p10, S.p13, E.Basics | FATAL |
| R-LOG-04 | Every `is compiling` is preceded by **two** `has taken a dongle` lines from the same coder | S.p13 | MAJOR |
| R-LOG-05 | Every state change must be logged | S.p10 | MAJOR |
| R-LOG-06 | Nothing should be printed after `burned out` (implied by "the simulation stops"; checked by evaluators) | S.p9, E.Less easy | MAJOR |

## 8. README.md (repo root)

| ID | Requirement | Source | Severity |
|----|-------------|--------|----------|
| R-RDM-01 | First line, italic, exactly: `*This project has been created as part of the 42 curriculum by <login1>[, <login2>[, …]].*` | S.p14, E.README | MAJOR |
| R-RDM-02 | Section **Description** (goal + overview) | S.p14, E.README | MAJOR |
| R-RDM-03 | Section **Instructions** (compile, install, run) | S.p14, E.README | MAJOR |
| R-RDM-04 | Section **Resources** (references) + **how AI was used** (which tasks, which parts) | S.p14, E.README | MAJOR |
| R-RDM-05 | Section **Blocking cases handled** (deadlock prevention & Coffman conditions, starvation prevention, cooldown handling, precise burnout detection, log serialization) | S.p14, E.README | MAJOR |
| R-RDM-06 | Section **Thread synchronization mechanisms** (mutex, cond, custom events; how they coordinate dongles, logging, monitor state; examples of race prevention and thread-safe coder↔monitor communication) | S.p14, E.README | MAJOR |

## 9. Evaluation test bounds (what the evaluator will do)

| ID | Bound / test | Source |
|----|--------------|--------|
| R-EVL-01 | ≤ **200** coders, timing values ≥ **60 ms** | E.Easy |
| R-EVL-02 | Easy: no coder burns out and all complete required compiles (viable params) | E.Easy |
| R-EVL-03 | Less easy: burnout edge cases; correct logging and timing tolerances; no dongle duplication; correct state transitions | E.Less easy |
| R-EVL-04 | Medium: cooldown behaviour; scheduler differences edf vs fifo; refactoring timing; log serialization | E.Medium |
| R-EVL-05 | Recode: EDF tie-breaker → higher coder_id on equal deadlines | E.Recode |
| R-EVL-06 | Memory checked with valgrind/leaks/e_fence; races with any available tool | E.Guidelines |
| R-EVL-07 | You must be able to **explain every line** (AI rules) — cannot explain = fail | S.p4-6 |

## 10. Delivery hygiene

| ID | Requirement | Source | Severity |
|----|-------------|--------|----------|
| R-DLV-01 | Only the git repository content is evaluated; check file names | S.p16 | FATAL |
| R-DLV-02 | Every `.c`/`.h` pushed is Norm-checked → **test `.c` files must not be pushed** (see `.gitignore`) | S.p7 | FATAL |
