# M0 — Setup (Makefile, header, Norm, README skeleton)

**Dir:** `coders/` (Makefile, `codexion.h`) + repo root `README.md` · **Time:** 4–5 h
**Requirements:** R-BLD-01…09, R-DLV-01/02, R-RDM-01 · **Theory:** `theory/02_c89_norm_make.md`

## Responsibility
Make the project buildable, Norm-clean and correctly named from day one, so every later module only adds
sources to the `SRCS` list.

## Contract
- `make` in `coders/` builds `codexion` with `cc -Wall -Wextra -Werror -pthread`.
- Rules: `codexion` (`$(NAME)`), `all`, `clean`, `fclean`, `re` (+ `.PHONY`).
- **No relink**: second `make` prints "Nothing to be done"/"up to date" and does not touch the binary.
- Object files depend on headers (changing `codexion.h` rebuilds; touching nothing rebuilds nothing).
- Sources listed **explicitly** (no `$(wildcard)` — common 42 convention, avoids building test files).
- Objects in a build dir (e.g. `coders/obj/…`) so `clean` is one `rm -rf`.
- `codexion.h` has include guards, the 42 header, only `typedef`s, struct definitions, `#include`s,
  prototypes and `#define`s (Norm: no function bodies, no globals).
- `heap/heap.h` is standalone (includes nothing project-specific) so it can be unit-tested alone.

## Definition of Done
- [ ] `make && make` → second call does nothing; `make re` rebuilds; `make fclean` removes binary + objs
- [ ] `norminette coders/` → only "OK!" (empty files are fine until filled — they will fail on header)
- [ ] `cc` explicitly used, flags exactly include `-Wall -Wextra -Werror -pthread`
- [ ] `.gitignore` excludes objects, binary, `test/`, `report/`
- [ ] README.md first line in exact italic format, 6 required sections present as headings

## What TESTER should check (black-box)
Relink (timestamps of binary unchanged after 2nd make), rule existence, binary name, flags in `make -n`
output, `make` from a clean clone, `nm -u codexion` shows only allowed external symbols (R-BLD-09),
no global symbols in data/bss (`nm codexion | grep -E ' [BDdb] '` must show no project variables).
