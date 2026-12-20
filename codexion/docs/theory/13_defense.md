# Theory 13 — Defense preparation (mapped to the scale)

## 1. Scale walk-through (what will happen, in order)
1. Clone in empty folder, `make` (flags, name, warnings) → R-BLD-*.
2. **Global** check: any global variable managing dongles/scheduler/logging → evaluation stops.
3. **README** sections (6 items) → R-RDM-*.
4. **Easy**: ≤ 200 coders, ≥ 60 ms; nobody burns out; all reach required compiles.
5. **Less easy**: burnout edges, 10 ms tolerance, no dongle duplication, transitions.
6. **Medium**: cooldown, edf vs fifo, refactor timing, serialization.
7. **Recode**: EDF ties → higher `coder_id`; validate with contention tests.
8. Throughout: crash, race, deadlock, mixed line, leak → 0.

## 2. Commands to have ready
```
./codexion 1 800 200 200 200 3 0 edf          # lone coder burns out at ~800
./codexion 2 800 200 200 200 5 0 fifo         # everyone survives, stops after 5 compiles each
./codexion 5 800 200 200 200 7 0 edf          # odd n, viable
./codexion 4 410 200 100 100 10 0 edf         # tight even case
./codexion 4 310 200 100 100 10 0 edf         # must burn out ≈310
./codexion 2 800 200 100 100 5 300 fifo       # cooldown visible between neighbours (2(C+K)=1000>800 → burns out)
./codexion 200 800 200 200 200 3 0 edf        # scale
valgrind --leak-check=full ./codexion 5 800 200 200 200 3 0 edf
valgrind --tool=helgrind ./codexion 4 2000 100 100 100 3 50 edf
```

## 3. Questions you must answer without notes
- Where is every shared variable and which mutex protects it? (architecture §6)
- Which Coffman condition do you break and how? Why no mutex deadlock between two dongles?
- Why `while` around `cond_wait`? What is a spurious wake-up? A lost wake-up?
- Why is `pthread_cond_timedwait`'s time absolute? Which clock?
- How do you guarantee the burnout line ≤ 10 ms? Why nothing is printed after it?
- How does a coder blocked in a wait learn that the simulation stopped?
- Why does the heap need a tie-breaker? Complexity of push/pop?
- FIFO vs EDF: give a scenario where they differ. Why can't EDF save `4 310 200 100 100`?
- What happens with 1 coder? With 2 coders (both share both dongles)?
- Why `long` for ms? Why not `usleep(time_to_compile * 1000)`?
- Show how each `malloc` is freed on a failure in the middle of init.

## 4. Recode drill (R-DGL-09)
From a clean checkout, time yourself: open the EDF comparator, change the equal-deadline branch to
prefer the higher id, rebuild, run the contention test (2 coders, equal initial deadlines; with a
deterministic start gate coder 2 must compile first). Target < 10 min. Then revert.

## Sources
- Subject & correction sheet at the repo root (authoritative).
- 42 peer-evaluation guidelines are in the scale's Introduction/Guidelines sections.
