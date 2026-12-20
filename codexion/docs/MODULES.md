# Modules — Summary, Order & Time Budget

Each module = one directory in `coders/`, one responsibility, one contract file in `docs/modules/`.
Work on them **in this order** (each builds on the previous ones). A module is DONE only when its
**Definition of Done** (DoD) in the contract file is met **and** EVALUATOR has passed you on it.

Per-module workflow (repeat for every module):

```
read theory (docs/theory)  →  read contract (docs/modules/Mx)  →  ask TESTER for tests
→  you implement (TEACHER guides, never writes code)  →  REVIEWER runs tests, writes report
→  fix until report is clean  →  EVALUATOR quiz until all answers are correct  →  next module
```

## Summary table

Times are realistic estimates for a 42 student who has done (or not) `philosophers`. "Theory" is reading
the listed docs + sources; "Build" is coding + fixing review findings; "Eval" is the EVALUATOR loop.

| # | Module | Dir | Responsibility (one line) | Theory to read | Theory | Build | Eval | Total |
|---|--------|-----|---------------------------|----------------|--------|-------|------|-------|
| M0 | Setup | `coders/` `Makefile` `codexion.h` | Build system, Norm environment, shared header, README skeleton | 02_c89_norm_make | 2 h | 2–3 h | 0.5 h | **4–5 h** |
| M1 | Parsing | `parsing/` | Validate the 8 arguments, fill `t_config`, reject bad input | 12_parsing | 1 h | 3–4 h | 0.5 h | **4–5 h** |
| M2 | Timing | `timing/` | Current time in ms, interruptible precise sleep | 09_time | 1.5 h | 2–3 h | 0.5 h | **4–5 h** |
| M3 | Heap | `heap/` | Generic binary min-heap + FIFO/EDF comparators | 08_priority_queue_heap, 07_scheduling | 2 h | 5–7 h | 1 h | **8–10 h** |
| M4 | Logger | `logger/` | Serialized log lines, stop-aware, burnout print | 10_logging, 04_mutexes | 1.5 h | 2–3 h | 0.5 h | **4–5 h** |
| M5 | Simulation | `simulation/` | Allocate/init/destroy everything, create/join threads, start gate | 03_threads, 05_condvars, 11_tools | 3 h | 5–7 h | 1 h | **9–11 h** |
| M6 | Monitor | `monitor/` | Detect burnout ≤10 ms, detect "all done", own the stop flag, wake everyone | 04_mutexes, 09_time | 1 h | 4–5 h | 1 h | **6–7 h** |
| M7 | Dongles | `dongle/` | Arbitration (heaps), cooldown, both-or-nothing acquire, release | 06_concurrency_problems, 05_condvars, 07_scheduling | 3 h | 10–14 h | 1.5 h | **15–19 h** |
| M8 | Coder | `coder/` | Thread routine: acquire → compile → release → debug → refactor | 03_threads | 1 h | 4–6 h | 1 h | **6–8 h** |
| M9 | Integration | `app/` + `README.md` | `main`, end-to-end tests, stress, leaks/races, README, recode drill, defense | all + 13_defense | 2 h | 8–12 h | 2 h | **12–16 h** |
| | | | | **Total** | **18 h** | **45–64 h** | **9.5 h** | **≈ 72–91 h** |

Rule of thumb: ~2 weeks at 6–7 h/day. M7 (dongles) is where most bugs and most learning live; don't rush
M3/M5 to get there — a buggy heap or a broken teardown makes M7 impossible to debug.

## Dependency / test-ability notes

| Module | Can be tested in isolation? | How |
|--------|----------------------------|-----|
| M0 | yes | `make`, `make` again (no relink), `make re`, `norminette`, flags present |
| M1 | yes | black-box via `./codexion …` exit status/stderr + unit test of `parse_args` |
| M2 | yes | unit test: sleep accuracy, interruption by stop flag |
| M3 | yes (pure) | unit test push/pop/peek order, capacity, comparators, recode tie-break |
| M4 | mostly | unit test with N threads hammering the logger → lines never mixed, nothing after stop |
| M5 | yes | init/destroy with valgrind, partial-failure paths, n = 1..200 |
| M6 | with M5 + stub coders | `n=1` burnout timing; "all done" stop |
| M7 | with M3/M5 | contention unit tests: no duplication, cooldown honoured, order honoured |
| M8–M9 | end-to-end | log checker scripts, valgrind, helgrind/drd, `-fsanitize=thread`, timing tolerances |

## Contract files

- [M0 Setup](modules/M0_setup.md)
- [M1 Parsing](modules/M1_parsing.md)
- [M2 Timing](modules/M2_timing.md)
- [M3 Heap](modules/M3_heap.md)
- [M4 Logger](modules/M4_logger.md)
- [M5 Simulation](modules/M5_simulation.md)
- [M6 Monitor](modules/M6_monitor.md)
- [M7 Dongles](modules/M7_dongle.md)
- [M8 Coder](modules/M8_coder.md)
- [M9 Integration & Defense](modules/M9_integration.md)

## Progress tracker (edit by hand)

| Module | Tests written | Implemented | Review clean | Evaluator passed |
|--------|---------------|-------------|--------------|------------------|
| M0 | ☐ | ☐ | ☐ | ☐ |
| M1 | ☐ | ☐ | ☐ | ☐ |
| M2 | ☐ | ☐ | ☐ | ☐ |
| M3 | ☐ | ☐ | ☐ | ☐ |
| M4 | ☐ | ☐ | ☐ | ☐ |
| M5 | ☐ | ☐ | ☐ | ☐ |
| M6 | ☐ | ☐ | ☐ | ☐ |
| M7 | ☐ | ☐ | ☐ | ☐ |
| M8 | ☐ | ☐ | ☐ | ☐ |
| M9 | ☐ | ☐ | ☐ | ☐ |
