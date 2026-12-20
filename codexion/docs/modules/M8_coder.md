# M8 — Coder thread

**Dir:** `coders/coder/` · **Time:** 6–8 h
**Requirements:** R-SIM-04/05/06/08/10, R-LOG-01/04/05 · **Decisions:** D-05, D-08
**Theory:** `theory/03_threads.md`, `03_architecture.md §5`

## Responsibility
The life of one coder: acquire → compile → release → debug → refactor → repeat, until stop.

## Contract
```
void *coder_routine(void *arg);         /* arg = t_coder*                    */
```

## Definition of Done
- [ ] Per coder, the log follows exactly: `taken, taken, compiling, debugging, refactoring, taken, …`
- [ ] `debugging_ts − compiling_ts ≈ t_compile`, `refactoring_ts − debugging_ts ≈ t_debug`,
      next `taken_ts − refactoring_ts ≥ t_refactor` (tolerance a few ms)
- [ ] `last_compile_start` updated under `state_mutex` at the instant compile starts
- [ ] n == 1 path never deadlocks on itself
- [ ] Thread returns promptly after stop (any phase)

## What TESTER should check
Per-coder state machine from the log, phase durations, single-coder behaviour.
