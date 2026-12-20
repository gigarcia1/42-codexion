# M6 — Monitor & stop flag

**Dir:** `coders/monitor/` · **Time:** 6–7 h
**Requirements:** R-MON-01/02/03, R-SIM-08/09, R-LOG-06 · **Decisions:** D-05, D-07, D-15, D-16
**Theory:** `theory/04_mutexes.md`, `theory/09_time.md`

## Responsibility
A dedicated thread that decides when the simulation ends, prints the burnout within 10 ms, and wakes every
waiting coder so all threads can be joined.

## Contract
```
void *monitor_routine(void *arg);       /* arg = t_sim*                                  */
int   sim_should_stop(t_sim *sim);      /* reads stop under log_mutex                     */
void  sim_set_stop(t_sim *sim);         /* sets stop under log_mutex (no print)           */
void  sim_wake_all(t_sim *sim);         /* broadcast every dongle cond (under its mutex)  */
```

## Definition of Done
- [ ] `./codexion 1 800 200 200 200 5 0 fifo` → `0 1 has taken a dongle`, then `8xx 1 burned out`
      with 800 ≤ xx-timestamp ≤ 810, then process exits (no hang)
- [ ] Burnout timestamp − last `is compiling` timestamp of that coder ∈ [t_burnout, t_burnout + 10]
- [ ] With viable params and `compiles_required = k`: process exits by itself, every coder has ≥ k compiles
- [ ] Monitor period ≤ 1 ms; CPU usage reasonable (not a 100 % busy loop without sleep)

## What TESTER should check
Burnout precision over many runs (n = 1, n = 4 impossible params like `4 310 200 100 100`), exit
without hang (timeout wrapper), nothing printed after `burned out`.
