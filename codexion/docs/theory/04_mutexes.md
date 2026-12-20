# Theory 04 — Mutexes, critical sections, data races

## 1. Data race (FATAL in this project — R-GLB-04)
Two threads access the same memory location concurrently, at least one writes, and no synchronization
orders them. In C this is **undefined behaviour**, not just "a wrong value": the compiler may cache the
value in a register, tear a 64-bit write, reorder statements. Example in Codexion: the monitor reads
`last_compile_start` while the coder writes it → race unless both hold `state_mutex`.
Reading a flag "that only goes from 0 to 1" without a lock is **still** a race.

## 2. Mutex
`pthread_mutex_t` provides **mutual exclusion**: between `lock` and `unlock` only one thread executes
(critical section). It also provides **memory visibility**: everything written before `unlock` is visible
to the thread that `lock`s next (happens-before).

API (all return 0 or an error number):
- `pthread_mutex_init(&m, NULL)` — before any use; never init twice.
- `pthread_mutex_lock / unlock` — unlock only a mutex **you** locked; never lock twice from the same
  thread on a default mutex (self-deadlock / undefined).
- `pthread_mutex_destroy` — only when unlocked and no thread will use it again; destroying a locked mutex
  is undefined (EBUSY).

## 3. Rules for this project
- **Keep critical sections short**: never `usleep` while holding a mutex (except inside
  `pthread_cond_wait`, which releases it).
- **Lock ordering**: if code can hold two mutexes, all threads must acquire them in the same global order
  (`03_architecture.md §7`). Two threads taking A→B and B→A can deadlock.
- **One owner per datum**: every shared variable has exactly one mutex that protects it (§6 table).
- The stop flag is protected by `log_mutex` so "set stop + print burned out" is one atomic step.

## 4. Granularity trade-off
One big lock = simple but serializes everything (coders would wait for each other even when not
neighbours). One lock per dongle + per coder = parallel, but needs ordering discipline. The subject
**requires** a mutex per dongle (R-DGL-01).

## Sources
- pthread_mutex_lock (POSIX): https://pubs.opengroup.org/onlinepubs/9699919799/functions/pthread_mutex_lock.html
- pthread_mutex_init/destroy (POSIX): https://pubs.opengroup.org/onlinepubs/9699919799/functions/pthread_mutex_init.html
- POSIX memory synchronization rules (§4.12): https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap04.html#tag_04_12
- OSTEP — Locks: https://pages.cs.wisc.edu/~remzi/OSTEP/threads-locks.pdf
- Race condition (overview): https://en.wikipedia.org/wiki/Race_condition
- Hans Boehm, "Threads Cannot Be Implemented as a Library" (why races are UB): https://www.hboehm.info/misc_slides/pldi05_threads.pdf
