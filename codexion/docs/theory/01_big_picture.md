# Theory 01 — The big picture: what you are really learning

Codexion is a vehicle for these ideas (read in this order):

1. **C89 + Norm + Make** — the frame every 42 project shares → `02_c89_norm_make.md`
2. **Threads** — many flows of control in one address space → `03_threads.md`
3. **Mutual exclusion & data races** — why shared memory needs locks → `04_mutexes.md`
4. **Waiting without burning CPU** — condition variables, timed waits, events → `05_condition_variables.md`
5. **Liveness** — deadlock (Coffman), starvation, livelock; dining philosophers → `06_concurrency_problems.md`
6. **Scheduling policy** — FIFO vs EDF, total orders, viability → `07_scheduling_fifo_edf.md`
7. **Data structure** — the binary heap that implements the policy → `08_priority_queue_heap.md`
8. **Time** — measuring and sleeping precisely → `09_time.md`
9. **Output under concurrency** — serialized, stop-aware logging → `10_logging.md`
10. **Proving it** — valgrind, helgrind, drd, sanitizers, gdb → `11_memory_and_tools.md`
11. **Input hygiene** — parsing without `strtol` → `12_parsing.md`
12. **Defending it** → `13_defense.md`

## Mapping concepts → code
| Concept | Where it lives |
|---------|----------------|
| Thread per coder + monitor | `simulation/sim_run.c`, `coder/`, `monitor/` |
| Mutex per dongle, cond per dongle | `dongle/` |
| Priority queue + policy | `heap/` |
| Stop flag + serialized output | `logger/`, `monitor/stop_flag.c` |
| Start gate (custom event) | `simulation/` |
| Precise sleep / time | `timing/` |

## Books & long-form references (whole project)
- Remzi & Andrea Arpaci-Dusseau, *Operating Systems: Three Easy Pieces* (free), Concurrency part: https://pages.cs.wisc.edu/~remzi/OSTEP/
- David Butenhof, *Programming with POSIX Threads* (Addison-Wesley, 1997): https://www.oreilly.com/library/view/programming-with-posix/0201633922/
- Paul McKenney, *Is Parallel Programming Hard, And, If So, What Can You Do About It?* (free): https://mirrors.edge.kernel.org/pub/linux/kernel/people/paulmck/perfbook/perfbook.html
- LLNL POSIX threads tutorial: https://hpc-tutorials.llnl.gov/posix/
- Allen Downey, *The Little Book of Semaphores* (free): https://greenteapress.com/wp/semaphores/
