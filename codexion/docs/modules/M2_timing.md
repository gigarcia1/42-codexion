# M2 — Timing

**Dir:** `coders/timing/` · **Time:** 4–5 h
**Requirements:** R-ARG-05, R-LOG-02, R-MON-02, R-MON-03 · **Theory:** `theory/09_time.md`

## Responsibility
One source of time for the whole program and a sleep that is both **accurate** and **interruptible**.

## Contract
```
long now_ms(void);                       /* gettimeofday → milliseconds since the Epoch */
long sim_time(t_sim *sim);               /* now_ms() - sim->start_ms                     */
void precise_sleep(t_sim *sim, long ms); /* returns after ≈ms, or within ~1 ms of stop  */
void ms_to_timespec(long abs_ms, struct timespec *ts); /* for pthread_cond_timedwait   */
```

## Behaviour
- `precise_sleep` sleeps in short chunks (`usleep` of ≤ 500 µs or the remaining time) and re-checks both
  the target time and the stop flag; it never oversleeps by more than ~1 ms.
- `ms_to_timespec` converts an **absolute** time in ms (same clock as `gettimeofday` = CLOCK_REALTIME) to
  `tv_sec`/`tv_nsec` with `tv_nsec < 1 000 000 000`.

## Definition of Done
- [ ] `precise_sleep(200)` measured over 20 runs: mean error < 1 ms, max error < 2 ms (unloaded machine)
- [ ] Stop set from another thread → `precise_sleep(10000)` returns in < 5 ms
- [ ] No `long` overflow (ms since Epoch ≈ 1.7e12 fits in 64-bit `long`; document that `int` would not)

## What TESTER should check
Accuracy and interruption tests in C (threads + `gettimeofday` for measurement), timespec normalisation
(`tv_nsec` range) for values like `x999`.
