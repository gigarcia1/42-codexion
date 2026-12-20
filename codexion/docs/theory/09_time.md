# Theory 09 — Time: gettimeofday, usleep, timespec, precision

## 1. `gettimeofday`
`int gettimeofday(struct timeval *tv, void *tz);` → `tv_sec` (seconds) + `tv_usec` (microseconds) since
the Epoch, wall clock (CLOCK_REALTIME). Milliseconds: `tv_sec * 1000 + tv_usec / 1000`.
- Store in **`long`** (64-bit on Linux x86-64). `int` overflows: 1.7e12 ms ≫ 2^31.
- Pass `NULL` as `tz`.
- Wall clock can jump (NTP, manual change). The subject explicitly accepts gettimeofday (S.p11); mention
  the caveat in the defense (the alternative, CLOCK_MONOTONIC via `clock_gettime`, is not allowed).
- The subject notes CPU time vs real time: we measure **real** (wall) time because burnout is about
  elapsed real time, not CPU consumed.

## 2. `usleep` is imprecise
`usleep(us)` suspends for **at least** `us` µs; the kernel timer slack + scheduler latency add tens to
hundreds of µs, more under load. `usleep(200000)` may return after 200.3 ms; 1000 such sleeps drift.
**Precise sleep**: compute the absolute target, then loop `usleep(small chunk)` until `now ≥ target`,
checking the stop flag each iteration → bounded error (~chunk) and fast reaction to stop.
Chunk size trade-off: smaller = more precise but more CPU; 100–500 µs is typical.

## 3. `struct timespec` for `pthread_cond_timedwait`
`tv_sec` + `tv_nsec` (must be in `[0, 999 999 999]`, else EINVAL). Absolute time on CLOCK_REALTIME.
From absolute ms: `tv_sec = ms / 1000; tv_nsec = (ms % 1000) * 1000000;`.

## 4. Timing budget for the 10 ms burnout rule (R-MON-02)
```
print delay ≤ monitor period (≤1 ms) + lock wait for log_mutex + scheduling latency
```
Keep the monitor period ≤ 1 ms and the log critical section tiny. With 200 coders, one monitor pass
locks 200 mutexes — still microseconds.

## 5. Timestamps in logs
`timestamp = now_ms() - start_ms`, computed inside the log lock so printed timestamps never decrease.

## Sources
- gettimeofday(2): https://man7.org/linux/man-pages/man2/gettimeofday.2.html
- usleep(3): https://man7.org/linux/man-pages/man3/usleep.3.html
- time(7) — clocks, timer slack, resolution: https://man7.org/linux/man-pages/man7/time.7.html
- clock_gettime(2) (to understand REALTIME vs MONOTONIC): https://man7.org/linux/man-pages/man2/clock_gettime.2.html
- prctl(2), see PR_SET_TIMERSLACK (why sleeps overshoot): https://man7.org/linux/man-pages/man2/prctl.2.html
- pthread_cond_timedwait abstime: https://pubs.opengroup.org/onlinepubs/9699919799/functions/pthread_cond_timedwait.html
