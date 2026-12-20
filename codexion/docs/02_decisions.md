# 02 — Ambiguities & Design Decisions

The subject leaves some points open. A peer evaluator will accept a **reasonable, documented, consistently
implemented** choice. For each one below: the ambiguity, the options, the **recommended** choice and the
argument you give in the defense. Copy the final choices into README.md ("Description" or a "Technical
choices" subsection).

Status column: `PROPOSED` until you (the student) confirm it → then change it to `ADOPTED`.
TESTER and REVIEWER treat `ADOPTED` decisions as part of the spec. `PROPOSED` decisions are only tested
by "must not crash / must not leak / must not hang".

| ID | Topic | Recommendation | Status |
|----|-------|----------------|--------|
| D-01 | Valid ranges | `number_of_coders ≥ 1`, `number_of_compiles_required ≥ 1`, every time value `≥ 0`, every value `≤ INT_MAX` | PROPOSED |
| D-02 | Error behaviour | Print one line `Error: <reason>` to **stderr** (`fprintf(stderr, …)`), start no thread, free everything, `return 1` from `main` (no `exit`: not allowed) | PROPOSED |
| D-03 | Number syntax | Accept `^\+?[0-9]+$` only. Reject `""`, `" 5"`, `"5 "`, `"-0"`, `"--5"`, `"5a"`, `"1.5"`, `"0x10"`, overflow `> INT_MAX` | PROPOSED |
| D-04 | Timestamp origin | Milliseconds since simulation start (the examples on S.p10 / S.p13 start at `0`) | PROPOSED |
| D-05 | When is a compile "done"? | `compiles_done++` **after** `time_to_compile` elapsed and dongles released ("has compiled" is past tense; a compile cut in half is not a compile) | PROPOSED |
| D-06 | Message when everyone finished | Print nothing (the subject defines only 5 messages) | PROPOSED |
| D-07 | Burnout comparison | Burned out when `now - last_compile_start > time_to_burnout` ("not started **within** T ms" ⇒ exactly T is still in time). Printed timestamp therefore ∈ `[T, T+10]` | PROPOSED |
| D-08 | One coder | One dongle exists. The coder takes it (logs `has taken a dongle` once), can never take a second, burns out at `time_to_burnout`. **Never lock the same dongle twice** | PROPOSED |
| D-09 | Acquisition strategy | "**Both-or-nothing**": request queued in **both** dongle heaps; the coder takes both dongles at the same instant only when it is at the top of both heaps, both are free and both are cooled down. See `03_architecture.md §4` | PROPOSED |
| D-10 | FIFO key | A per-simulation **ticket counter** (mutex-protected, lives in `t_sim`, never global) gives each request a strictly increasing number | PROPOSED |
| D-11 | EDF key & tie-break | Key = `last_compile_start + time_to_burnout`; ties broken by ticket (arrival order), then by lower id. **Recode**: ties → higher `coder_id` first. The whole policy lives in **one comparator function** | PROPOSED |
| D-12 | Initial dongle state | All dongles available at t=0 (no initial cooldown) | PROPOSED |
| D-13 | Simulation start | All coders + monitor wait on a **start gate** (mutex + cond + flag = "custom event"); `start_ms` and every `last_compile_start` are set before the gate opens | PROPOSED |
| D-14 | Thread creation failure | Set stop flag, open the gate, join the threads already created, destroy & free, return 1 | PROPOSED |
| D-15 | What stops after `burned out` | No line at all is printed after `burned out`; the stop flag is set **inside the same critical section** that prints it | PROPOSED |
| D-16 | Compiles required reached by everyone | Monitor sets stop; coders finish the action they are in only up to the next stop check (≤ ~1 ms) and exit; no further log lines | PROPOSED |
| D-17 | "has taken a dongle" timestamps | Both lines printed right after the atomic grant; same or consecutive ms. Followed immediately by `is compiling` | PROPOSED |

## Notes per decision

**D-01 / D-03.** `atoi` is allowed but **cannot detect errors** (`atoi("12abc") == 12`, `atoi("abc") == 0`,
overflow is undefined behaviour). Validate the string yourself first, then convert yourself with overflow
checks (or call `atoi` only after validating length/digits). Rejecting `0` coders is obvious; rejecting
`0` compiles is a choice (the alternative "stop immediately, print nothing" is also defensible). A
`time_to_burnout` of `0` is legal input but means instant burnout — fine, it's an edge case to show.

**D-05.** The alternative (count at compile start) is also defensible and makes "count the `is compiling`
lines" checks match exactly. Whatever you choose, be able to explain it with the log in front of you.

**D-07.** The 10 ms window is what matters. With a 1 ms monitor period both `>` and `>=` land inside it.

**D-09.** This is the heart of the project; read `03_architecture.md §4` and `docs/theory/06_concurrency_problems.md`.
The classic alternative (take lower-id dongle, then higher-id dongle — "resource hierarchy") is simpler but
keeps **hold-and-wait**, wastes dongle time and makes the EDF "nobody burns out" guarantee weaker.

**D-11 (recode).** The evaluator will ask you to change the tie-break live. If the policy is one comparator
of ~10 lines you change one comparison. If it is spread over the acquire loop you will struggle.
