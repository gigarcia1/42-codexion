# Codexion documentation

Start here, in this order:

1. [01_requirements.md](01_requirements.md) — every rule from the subject and the evaluation sheet, with IDs.
2. [02_decisions.md](02_decisions.md) — open points of the subject and the recommended choices.
3. [03_architecture.md](03_architecture.md) — recommended design: data model, dongle protocol, lock order.
4. [MODULES.md](MODULES.md) — module order, responsibilities, time budget, progress tracker.
5. `modules/` — one contract per module (prototypes, behaviour, Definition of Done, what to test).
6. `theory/` — everything to learn, with sources:

| File | Topic |
|------|-------|
| [theory/01_big_picture.md](theory/01_big_picture.md) | Roadmap of concepts, books |
| [theory/02_c89_norm_make.md](theory/02_c89_norm_make.md) | C89, Norm, Makefile without relink |
| [theory/03_threads.md](theory/03_threads.md) | Threads, `pthread_create`, `pthread_join` |
| [theory/04_mutexes.md](theory/04_mutexes.md) | Data races, mutexes, lock ordering |
| [theory/05_condition_variables.md](theory/05_condition_variables.md) | Cond vars, timed waits, spurious/lost wake-ups, events |
| [theory/06_concurrency_problems.md](theory/06_concurrency_problems.md) | Deadlock (Coffman), starvation, livelock, dining philosophers |
| [theory/07_scheduling_fifo_edf.md](theory/07_scheduling_fifo_edf.md) | FIFO, EDF, tie-breaks, viability formula |
| [theory/08_priority_queue_heap.md](theory/08_priority_queue_heap.md) | Binary heap, comparators |
| [theory/09_time.md](theory/09_time.md) | `gettimeofday`, `usleep`, `timespec`, precise sleep |
| [theory/10_logging.md](theory/10_logging.md) | stdio thread-safety, buffering, serialized logs |
| [theory/11_memory_and_tools.md](theory/11_memory_and_tools.md) | valgrind, helgrind, drd, sanitizers, gdb, nm |
| [theory/12_parsing.md](theory/12_parsing.md) | Robust integer parsing without `strtol` |
| [theory/13_defense.md](theory/13_defense.md) | Scale walk-through, demo commands, questions, recode drill |

Agent roles: `../TEACHER.md`, `../TESTER.md`, `../REVIEWER.md`, `../EVALUATOR.md` (rules in `../AGENTS.md`).
