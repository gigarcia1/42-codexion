# Theory 03 — Processes, threads and the pthread API

## 1. Thread vs process
A **process** has its own address space; a **thread** is an execution flow (own stack, registers,
program counter) **sharing** the address space, heap, file descriptors and globals of its process.
Sharing is what makes threads fast to communicate — and what makes data races possible.
Each coder and the monitor are threads (R-SIM-10, R-MON-01); `main` is a thread too.

## 2. `pthread_create`
`int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void *(*start)(void *), void *arg);`
- Returns **0 or an error number** (it does *not* set `errno`). Check it: failure is possible
  (EAGAIN — resource limits) and you must clean up (decision D-14).
- `arg` is the only input: pass a pointer to that coder's `t_coder` (which points back to `t_sim`).
  Never pass a pointer to a loop variable that changes, or to a stack object that dies before the thread.
- The new thread may start running **before** `pthread_create` returns, or much later → that's why we use
  a start gate (D-13) instead of assuming order.

## 3. `pthread_join`
`int pthread_join(pthread_t thread, void **retval);` waits for the thread to end and frees its resources.
Every created thread must be joined exactly once (an un-joined thread is a "zombie" resource leak;
`pthread_detach` is not allowed anyway). Joining blocks → every thread **must** terminate after stop,
otherwise `main` hangs (R-MON-03).

## 4. Thread lifecycle in Codexion
```
main: create(coders…, monitor) → open gate → join(all) → destroy → return
coder: wait gate → loop{acquire, compile, release, debug, refactor} until stop → return NULL
monitor: wait gate → poll until burnout/all-done → set stop → wake all → return NULL
```

## 5. Why threads make timing non-deterministic
The OS scheduler decides which runnable thread runs on which CPU and when it's preempted. `usleep(x)`
guarantees *at least* x µs, not exactly x. With 200 threads on 8 cores, wake-up latency grows. Your
design must be correct for **any** interleaving, and *precise enough* on a normal machine.

## Sources
- pthreads(7) overview: https://man7.org/linux/man-pages/man7/pthreads.7.html
- pthread_create(3): https://man7.org/linux/man-pages/man3/pthread_create.3.html
- pthread_join(3): https://man7.org/linux/man-pages/man3/pthread_join.3.html
- LLNL POSIX Threads tutorial: https://hpc-tutorials.llnl.gov/posix/
- OSTEP — Concurrency intro: https://pages.cs.wisc.edu/~remzi/OSTEP/threads-intro.pdf
- OSTEP — Thread API: https://pages.cs.wisc.edu/~remzi/OSTEP/threads-api.pdf
