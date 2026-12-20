# M9 — Integration, README, recode & defense

**Dir:** `coders/app/` (`main.c`) + `README.md` · **Time:** 12–16 h
**Requirements:** everything in `01_requirements.md`, especially R-EVL-*, R-RDM-*, R-DLV-*
**Theory:** all; `theory/13_defense.md`

## Responsibility
`main` = parse → init → run → destroy → return status. Then prove the whole program against the
evaluation sheet and prepare the defense.

## Definition of Done
- [ ] All TESTER end-to-end suites green (easy / less easy / medium / recode)
- [ ] valgrind memcheck 0 leaks/errors; helgrind & drd clean; `-fsanitize=thread` clean
- [ ] `norminette` clean on everything that is pushed; `test/` & `report/` not pushed
- [ ] README: exact first line + Description, Instructions, Resources (+AI usage), Blocking cases handled,
      Thread synchronization mechanisms (with race-prevention examples)
- [ ] Recode drill done 3× from a clean checkout in < 10 minutes each
- [ ] EVALUATOR final mock defense passed

## What TESTER should check
Full scale reproduction: easy (no burnout, compiles reached, ≤200 coders, ≥60 ms), less easy (burnout
edges + 10 ms tolerance, no duplication, transitions), medium (cooldown, fifo vs edf, refactor timing,
serialization), recode (contention tests for higher-id tie-break).
