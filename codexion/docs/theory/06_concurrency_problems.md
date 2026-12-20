# Theory 06 — Deadlock, starvation, livelock: the dining philosophers

Codexion **is** Dijkstra's Dining Philosophers (1965/1971): coders = philosophers, dongles = forks,
compiling = eating, debug + refactor = thinking/sleeping — plus two twists: **cooldown** and a
**scheduler** (FIFO/EDF) deciding who gets a contended dongle.

## 1. Deadlock and the four Coffman conditions (1971)
A deadlock can occur **only if all four** hold simultaneously:
1. **Mutual exclusion** — a dongle is held by one coder at a time (required by the subject; can't break).
2. **Hold and wait** — a coder holds one dongle while waiting for another.
3. **No preemption** — a dongle can't be taken away from its holder.
4. **Circular wait** — coder 1 waits for 2's dongle, 2 for 3's, … n for 1's.

Classic deadlock: every coder takes its left dongle at the same time → everybody waits for the right one
forever. **Prevent** by breaking at least one condition:

| Strategy | Breaks | Notes |
|----------|--------|-------|
| Resource hierarchy (take lower-index dongle first) | Circular wait | Dijkstra's solution. Still hold-and-wait. |
| Both-or-nothing (take both atomically or none) | Hold and wait | Our recommendation (D-09). |
| Arbitrator / waiter (a single authority grants pairs) | Hold and wait | Needs a shared arbiter object — fine if not global. |
| Odd/even asymmetry (odd take left first, even right first) | Circular wait | Popular in philosophers; less fair. |
| Chandy–Misra (dirty/clean forks, messages) | — | Coders don't communicate here (R-SIM-07). |

Also distinguish **mutex deadlock** (two `pthread_mutex_lock` in opposite orders) from **resource
deadlock** (dongles). You need to prevent both: lock ordering for mutexes, a protocol for dongles.

## 2. Starvation
A thread is ready but never gets the resource because others keep winning. Deadlock-free ≠
starvation-free. In Codexion, starvation = **burnout**. Fair arbitration (FIFO/EDF via a priority queue)
is how the subject asks you to prevent it (R-DGL-04).

## 3. Livelock
Threads keep reacting to each other and make no progress (e.g. "take left, right is busy, put left back,
retry" in lock-step forever). Avoided by queues with a total order instead of retry loops.

## 4. Priority inversion
A high-priority (urgent) coder waits for a dongle held or reserved for a less urgent one. With
both-or-nothing + strict priority heaps, a dongle can stay idle because its top requester waits for its
other dongle — that's the price of strict ordering; it's bounded by one compile + cooldown.

## 5. Race condition vs data race
- *Data race*: unsynchronized concurrent access to memory (undefined behaviour) — tools detect it.
- *Race condition*: the result depends on timing (e.g. monitor reads "not compiling" just before the coder
  starts compiling). Can exist even with locks; you prevent it by making check-and-act **atomic** in one
  critical section (e.g. check stop + print in the same lock).

## 6. Viability in one paragraph (see theory 07)
Deadlock-free and starvation-free doesn't mean nobody burns out: if `time_to_burnout` is shorter than the
time the table needs to serve everyone, someone *will* burn out — that's expected behaviour, not a bug.

## Sources
- Dining philosophers: https://en.wikipedia.org/wiki/Dining_philosophers_problem
- Dijkstra, EWD310 "Hierarchical ordering of sequential processes": https://www.cs.utexas.edu/users/EWD/transcriptions/EWD03xx/EWD310.html
- Coffman, Elphick, Shoshani, "System Deadlocks" (ACM Computing Surveys, 1971): https://dl.acm.org/doi/10.1145/356586.356588
- Deadlock & Coffman conditions: https://en.wikipedia.org/wiki/Deadlock_(computer_science)
- Starvation: https://en.wikipedia.org/wiki/Starvation_(computer_science)
- Priority inversion: https://en.wikipedia.org/wiki/Priority_inversion
- OSTEP — Common concurrency problems: https://pages.cs.wisc.edu/~remzi/OSTEP/threads-bugs.pdf
- Allen Downey, *The Little Book of Semaphores* (dining philosophers chapter): https://greenteapress.com/wp/semaphores/
- Chandy & Misra, "The Drinking Philosophers Problem" (1984): https://dl.acm.org/doi/10.1145/1780.1804
