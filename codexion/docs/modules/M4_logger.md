# M4 — Logger

**Dir:** `coders/logger/` · **Time:** 4–5 h
**Requirements:** R-LOG-01…06, R-GLB-06, R-MON-02 · **Decisions:** D-04, D-15
**Theory:** `theory/10_logging.md`, `theory/04_mutexes.md`

## Responsibility
The **only** code that writes to stdout during the simulation. Serializes lines, stamps them, and refuses
to print once the simulation is stopped.

## Contract
```
void log_state(t_sim *sim, int coder_id, const char *msg);
     /* lock log_mutex; if !stop → printf("%ld %d %s\n", sim_time, id, msg); unlock */
void log_burnout(t_sim *sim, int coder_id);
     /* lock log_mutex; if !stop → stop = 1, print "<ts> <id> burned out"; unlock */
```
Messages are string constants: `"has taken a dongle"`, `"is compiling"`, `"is debugging"`,
`"is refactoring"` (define them once in `codexion.h`).

## Definition of Done
- [ ] Format exactly `<ms> <id> <msg>\n`, single spaces, no trailing space
- [ ] Timestamp computed **inside** the critical section → output timestamps never decrease
- [ ] After `log_burnout`, no other line ever appears
- [ ] 200 threads × 1000 lines → every line matches the regex, no mixed lines (tsan/helgrind clean)

## What TESTER should check
Line regex `^[0-9]+ [0-9]+ (has taken a dongle|is compiling|is debugging|is refactoring|burned out)$`,
monotonic timestamps, "burned out" is last and unique, behaviour with stdout redirected to a file/pipe.
