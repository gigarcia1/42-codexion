# M1 — Parsing

**Dir:** `coders/parsing/` · **Time:** 4–5 h
**Requirements:** R-ARG-01…06, R-GLB-03 · **Decisions:** D-01, D-02, D-03 · **Theory:** `theory/12_parsing.md`

## Responsibility
Turn `argc/argv` into an immutable `t_config`, or refuse with an error. Pure: no threads, no time, no malloc
needed.

## Contract (suggested prototypes — update this file if you change them)
```
int  parse_args(int argc, char **argv, t_config *cfg);
     /* returns 0 on success (cfg filled), non-zero on error (message already printed on stderr) */
int  parse_uint(const char *s, int *out);
     /* returns 0 and stores value if s matches ^\+?[0-9]+$ and value <= INT_MAX, else non-zero */
```
`t_config` fields: `n_coders, t_burnout, t_compile, t_debug, t_refactor, compiles_required, cooldown`
(int or long) and `scheduler` (enum/int: FIFO or EDF).

## Behaviour
| Input | Result |
|-------|--------|
| `argc != 9` | error (usage message) |
| any numeric arg not matching `^\+?[0-9]+$` | error |
| value > `INT_MAX` (e.g. `2147483648`, `99999999999`) | error |
| `n_coders == 0` or `compiles_required == 0` | error (D-01) |
| scheduler not exactly `fifo` / `edf` (`FIFO`, `Edf`, `fifo `, `""`) | error |
| all valid | 0 |

## Definition of Done
- [ ] Every row above handled; error goes to **stderr**, exit status ≠ 0, **no thread created**
- [ ] No leak on any error path (valgrind), no crash with `""` arguments
- [ ] No forbidden function: `strtol`, `exit`, `isdigit` are **not** in the allowed list → write your own helpers

## What TESTER should check
A table-driven `.sh` over valid/invalid argument sets (exit code, stdout empty on error, stderr non-empty,
runs < 1 s); unit test of `parse_uint` boundaries `0`, `+0`, `2147483647`, `2147483648`, `-1`, `""`, `"+"`.
