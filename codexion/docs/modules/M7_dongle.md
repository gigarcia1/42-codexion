# M7 — Dongles: arbitration, cooldown, acquisition

**Dir:** `coders/dongle/` · **Time:** 15–19 h (the core of the project)
**Requirements:** R-DGL-01…09, R-SIM-05/06, R-GLB-04/05, R-LOG-04 · **Decisions:** D-08…D-12, D-17
**Theory:** `theory/06_concurrency_problems.md`, `theory/05_condition_variables.md`,
`theory/07_scheduling_fifo_edf.md`, `03_architecture.md §4`

## Responsibility
Guarantee that a dongle is never held by two coders, honours its cooldown, and is granted according to the
scheduler — without deadlock or starvation.

## Contract
```
int   dongle_init(t_dongle *d, int capacity, t_cmp cmp);  /* mutex + cond + heap; 0 ok          */
void  dongle_destroy(t_dongle *d);
int   dongles_acquire(t_coder *c);   /* blocks; 0 = both taken (2 lines logged), 1 = stopped     */
void  dongles_release(t_coder *c);   /* both freed, available_at = now + cooldown, broadcast     */
long  sim_next_ticket(t_sim *sim);   /* strictly increasing, under ticket_mutex                  */
```

## Invariants (REVIEWER checks them line by line)
1. `in_use`, `available_at`, `queue` only touched with the dongle mutex held.
2. Two dongle mutexes always locked lower index first.
3. A coder never holds a dongle while waiting for another (both-or-nothing) — or, if you choose resource
   hierarchy instead, it is documented and the trade-off explained.
4. `pthread_cond_(timed)wait` always inside a `while (!predicate)` loop (spurious wake-ups).
5. Grant predicate = top of both heaps ∧ both free ∧ `now ≥ available_at` of both ∧ `!stop`.
6. On stop the coder leaves without taking anything and without blocking forever.

## Definition of Done
- [ ] Neighbours never compile simultaneously (log interval check) — n = 2, 3, 4, 5, 200
- [ ] Next compile on a shared dongle starts ≥ previous holder's release (`is debugging` ts) + cooldown
- [ ] `5 800 200 200 200 7 0 edf`, `4 410 200 100 100 7 0 edf`, `200 800 200 200 200 3 0 edf`: no burnout
- [ ] tsan / helgrind / drd: no race, no lock-order inversion reported
- [ ] fifo vs edf: you can show a run and explain the difference in grant order

## What TESTER should check
Contention unit tests (several threads on 2 dongles), cooldown lower bound, FIFO arrival order, EDF
deadline order, recode tie-break target, stop while waiting (no hang).
