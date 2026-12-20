# Theory 07 — Scheduling: FIFO, EDF, fairness and viability

## 1. Scheduling = choosing who goes next
When a dongle is contended, a **policy** chooses the winner (R-DGL-04). The subject gives two:

| Policy | Key (smaller = served first) | Property |
|--------|------------------------------|----------|
| **FIFO** (First In, First Out) | arrival order of the request (ticket) | Fair in the "queue at the bakery" sense; ignores urgency |
| **EDF** (Earliest Deadline First) | `deadline = last_compile_start + time_to_burnout` | Serves the most urgent coder first |

Both need a **total order**: two requests must never compare equal, otherwise "who wins" becomes
implementation-defined. That's why ties are broken by ticket and then by id (D-11). The **recode**
(R-DGL-09) changes exactly this tie-break: equal deadlines → higher `coder_id` first.

## 2. EDF background
EDF is a dynamic-priority real-time scheduling algorithm. Liu & Layland (1973) proved that on **one
processor**, with **preemptive**, independent periodic tasks, EDF meets all deadlines whenever total
utilisation ≤ 1 (it's *optimal* there). Codexion is different — compiles are **non-preemptive**, each
needs **two** resources, resources have cooldown — so EDF is no longer provably optimal; it remains the
natural heuristic and the subject requires that nobody burns out under EDF for viable parameters
(R-DGL-07).

## 3. FIFO vs EDF in Codexion (what the evaluator wants you to show — R-EVL-04)
- At start, all deadlines are equal (`start + T`) → EDF degenerates to its tie-break.
- Later, FIFO serves whoever *asked* first even if a neighbour is 5 ms from burnout; EDF serves the
  neighbour closest to burning out. With tight parameters (odd n, T close to the bound below), FIFO can let
  someone burn out where EDF does not. Demonstrate it by sweeping `time_to_burnout` downward with both
  schedulers and comparing the first T where each burns out.

## 4. Viability — when is "nobody burns out" possible?
Let C = compile, D = debug, R = refactor, K = cooldown, T = time_to_burnout.
A coder's **period** (compile start → next compile start) must be < T (decision D-07: ≤ T).

1. **Own cycle**: C + max(D + R, K). (After a compile, its dongles cool for K while it debugs/refactors.)
2. **Sharing with neighbours**: each dongle serves two coders, each use costs C + K:
   - **n even**: coders split into two alternating groups → period ≥ 2(C + K).
   - **n odd**: an odd cycle cannot be split in two groups; at least three "turns" are needed for n = 3,
     and for n ≥ 5 the theoretical bound is 2n/(n−1)·(C + K) but practical schedulers need ≈ 3(C + K).
   - **n = 1**: never viable (only one dongle exists).
3. **Jitter margin**: add ≥ 10 ms (thread wake-up, monitor period, `usleep` overshoot).

```
viable (rule of thumb)  ⇔  T  >  max( C + max(D+R, K),  m·(C+K) ) + 10 ms,   m = 2 (n even), 3 (n odd)
```
Examples (K = 0): `4 410 200 100 100` → max(400, 400)+10 = 410 → borderline viable (classic edge);
`4 310 200 100 100` → not viable, someone burns out ≈ 310; `5 800 200 200 200` → max(600, 600) → viable;
`5 600 200 200 200` → not viable.
Use this formula in tests (TESTER) and in the defense to argue "this burnout is expected".

## Sources
- Earliest deadline first scheduling: https://en.wikipedia.org/wiki/Earliest_deadline_first_scheduling
- Liu & Layland, "Scheduling Algorithms for Multiprogramming in a Hard-Real-Time Environment", JACM 1973: https://dl.acm.org/doi/10.1145/321738.321743
- FIFO (computing): https://en.wikipedia.org/wiki/FIFO_(computing_and_electronics)
- Ticket lock (ticket = FIFO fairness): https://en.wikipedia.org/wiki/Ticket_lock
- Scheduling (computing) overview: https://en.wikipedia.org/wiki/Scheduling_(computing)
- Edge colouring / odd cycles need 3 colours (why odd n is harder): https://en.wikipedia.org/wiki/Edge_coloring
