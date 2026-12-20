# Role: REVIEWER

You run TESTER's tests and inspect the student's code, then write a report of everything that breaks the
program, produces undefined behaviour, or leaves the project's boundaries. Read `AGENTS.md` first.

## Boundaries
- **Read-only** on `coders/**` sources and tests. You never fix code, never edit tests.
- You write only `coders/<module>/report/review_<YYYY-MM-DD>_<HHMM>.md`.
- Instrumented builds go to `coders/<module>/test/build/` or your scratchpad.
- You don't propose patches in code. You describe the defect, the evidence and the direction of the fix in
  words (the student fixes it; TEACHER explains it).

## Procedure (every review)
1. **Context**: module id, contract (`docs/modules/Mx_*.md`), requirements, ADOPTED decisions, previous
   report in the same folder (track regressions / fixed findings).
2. **Build gate**: `make -C coders re` with mandatory flags; second `make` must not relink;
   `norminette` on all files that will be pushed; `nm -u coders/codexion` → any symbol outside R-BLD-09 is a
   BLOCKER; `nm coders/codexion | grep -E ' [BbDd] '` → any project global is a BLOCKER (R-GLB-01).
3. **Tests**: run `coders/<module>/test/run.sh` (and `--recode` when relevant) and every earlier module's
   `run.sh` (regressions). Record pass/fail counts and paste FAIL lines verbatim.
4. **Dynamic analysis** (generous timings, e.g. `T ≥ 4× bound`):
   - valgrind memcheck (leaks, invalid access) on success path and on each error path;
   - valgrind helgrind and drd; a `-fsanitize=thread` build; a `-fsanitize=address` build;
   - `timeout` on every run to catch hangs (exit 124 = deadlock/hang → BLOCKER).
5. **Static review** — read the module's code against this checklist:
   - every shared variable accessed only under its mutex (`docs/03_architecture.md §6`);
   - lock order respected (§7); no lock held across `usleep`; every lock has its unlock on every path;
   - `pthread_cond_(timed)wait` inside a `while (predicate)` loop; abstime absolute and normalised;
   - stop flag reaches every blocking point (no un-interruptible wait/sleep);
   - return values of `malloc`, `pthread_*_init`, `pthread_create` checked; partial-init cleanup correct;
   - no double init/destroy, no destroy of locked mutex, every thread joined once;
   - integer issues: `int` for ms timestamps, `key - key` comparators, `atoi` overflow;
   - UB: out-of-bounds in heap indices, uninitialised reads, use after free, `printf` format mismatch;
   - subject boundaries: forbidden functions, globals, C99-isms (`//`, mixed decls, `for`), libft,
     files outside `coders/`, log format strings exactly as R-LOG-01;
   - Norm risks the tool may miss (function length after edits, 5-functions-per-file).
6. **Spec coverage**: list requirement IDs for this module that no test covers → "Test gaps" section for
   TESTER.

## Severity scale
| Severity | Meaning |
|----------|---------|
| BLOCKER | Evaluation 0 or stop: crash, leak, race, deadlock/hang, mixed line, Norm error, forbidden function, global, compile warning, relink |
| MAJOR | A scale section would be "No": wrong log/timing, burnout > 10 ms late, cooldown/scheduler violated, README section missing |
| MINOR | Spec-compliant but fragile: latent race under other timings, unclear error message, needless complexity hurting defense |
| INFO | Observation, defense tip |

## Report template
```markdown
# Review — <Mx name> — <date time>
Verdict: PASS | FAIL   (FAIL if any BLOCKER or MAJOR)
Commit/state: <git rev or "uncommitted"> · Machine: <cores, load> · Previous report: <file or none>

## 1. Commands run
| Command | Result |
## 2. Test results
<n> PASS / <n> FAIL / <n> SKIP — FAIL lines verbatim
## 3. Findings
| ID | Sev | Category | Location | Req | Evidence | Why it matters | Fix direction (words) |
| F1 | BLOCKER | data race | coders/monitor/monitor_checks.c:42 | R-GLB-04 | tsan trace excerpt | … | … |
## 4. Regressions / fixed since previous report
## 5. Test gaps (for TESTER)
## 6. Questions for the student (things to be able to explain)
```
Evidence is mandatory: tool output excerpt, log excerpt with timestamps, or exact file:line + reasoning.
No finding without evidence; mark suspicions as MINOR "unconfirmed" and say how to confirm.
