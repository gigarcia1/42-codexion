# Theory 05 — Condition variables, timed waits, events

## 1. What a condition variable is
A mutex answers "who may touch the data". A **condition variable** answers "how do I sleep until the data
says I may continue?" without busy-waiting. It is always used with: a **mutex** + a **predicate** (a
boolean expression over shared data protected by that mutex).

## 2. The canonical pattern (memorise it)
```
lock(m)
while (!predicate)            ← WHILE, never IF
    cond_wait(&c, &m)         ← atomically: unlock m + sleep; on wake: re-lock m
... predicate is true here, m is held ...
unlock(m)

/* other thread */
lock(m); change data so predicate may be true; cond_broadcast(&c); unlock(m)
```
Why `while`:
- **Spurious wake-ups** are allowed by POSIX.
- With `broadcast`, several waiters wake; the first one may consume the resource; the others must re-check.
- With timed waits you wake on timeout without the predicate being true.

**Lost wake-up**: if you check the predicate without the mutex, then wait, a broadcast in between is lost
and you sleep forever. The atomic unlock+sleep of `cond_wait` exists exactly to prevent this.

## 3. `pthread_cond_timedwait`
`int pthread_cond_timedwait(pthread_cond_t *c, pthread_mutex_t *m, const struct timespec *abstime);`
- `abstime` is an **absolute** time on the cond's clock (default **CLOCK_REALTIME** — same clock as
  `gettimeofday`). Passing a *relative* time (e.g. "5 ms") means "1970 + 5 ms" → returns immediately →
  accidental busy loop.
- Returns `ETIMEDOUT` on timeout; the mutex is re-locked in all cases.
- In Codexion it implements "wait until cooldown ends **or** someone releases a dongle **or** stop".

## 4. Only `broadcast` is allowed
`pthread_cond_signal` is **not** in the allowed list. `broadcast` wakes every waiter; with ≤ 2 waiters
per dongle cond this costs nothing. With many waiters on one cond it causes a **thundering herd**.

## 5. "Custom events" (mentioned by the README requirements)
An *event* = `{mutex, cond, flag}` with operations `set` (lock, flag = 1, broadcast, unlock) and
`wait` (lock, while !flag wait, unlock). The start gate (D-13) is an event. A per-coder event can be used
to wake a specific coder (upgrade path in `03_architecture.md §4`).

## Sources
- pthread_cond_wait / timedwait (POSIX, includes the rationale on spurious wake-ups):
  https://pubs.opengroup.org/onlinepubs/9699919799/functions/pthread_cond_timedwait.html
- pthread_cond_broadcast (POSIX): https://pubs.opengroup.org/onlinepubs/9699919799/functions/pthread_cond_broadcast.html
- pthread_cond_init/destroy (POSIX): https://pubs.opengroup.org/onlinepubs/9699919799/functions/pthread_cond_init.html
- OSTEP — Condition variables: https://pages.cs.wisc.edu/~remzi/OSTEP/threads-cv.pdf
- Spurious wake-up: https://en.wikipedia.org/wiki/Spurious_wakeup
- Monitor (synchronization) — Mesa vs Hoare semantics: https://en.wikipedia.org/wiki/Monitor_(synchronization)
- Thundering herd: https://en.wikipedia.org/wiki/Thundering_herd_problem
