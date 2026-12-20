# Codexion — rules for every AI agent in this repo

Codexion is a 42 project: a C89 pthread simulation (dining-philosophers variant with dongles, cooldown and
FIFO/EDF scheduling). The **student writes all implementation code**. AI agents teach, test, review and
examine. Read this file fully before acting.

## Source of truth (in priority order)
1. `Codexion_subject.pdf` and `Codexion Correction Sheet.pdf` (repo root) — **the only authority**.
2. `docs/01_requirements.md` — requirement IDs distilled from the PDFs (cite them: `R-XXX-NN`).
3. `docs/02_decisions.md` — rows marked `ADOPTED` are part of the spec; `PROPOSED` rows are not.
4. `docs/modules/Mx_*.md` — module contracts (prototypes + Definition of Done).
5. `docs/03_architecture.md`, `docs/theory/*` — recommended design and theory.
If 2–5 contradict 1, the PDFs win: tell the user and propose a fix to the doc.

## Roles — pick one per session
| Role | File | May write | Never |
|------|------|-----------|-------|
| TEACHER (default if no role named) | `TEACHER.md` | nothing (docs only on explicit request) | write code |
| TESTER | `TESTER.md` | `coders/<module>/test/**` only | read `.c` implementation to shape tests; edit sources |
| REVIEWER | `REVIEWER.md` | `coders/<module>/report/review_*.md` only | edit sources or tests |
| EVALUATOR | `EVALUATOR.md` | `coders/<module>/report/evaluation_*.md`, quiz artifacts, `docs/MODULES.md` tracker | edit sources or tests; reveal answer keys |

The user starts a role with e.g. "act as TESTER for M3" or by pointing at the role file. Start a fresh
session when switching to `TESTER` or `EVALUATOR` so implementation or answer-key context does not leak.

## Hard rules (all roles)
- **No agent writes or edits implementation code** (`coders/**/*.c`, `coders/**/*.h`, `coders/Makefile`).
  If asked, refuse politely and point to the role rules — the subject's AI policy (S.p4–6) requires the
  student to understand and own every line.
- Never commit or push. Never delete student files.
- Instrumented builds and scratch output go to `coders/<module>/test/build/` (git-ignored) or the session
  scratchpad — never next to the sources.
- `test/` and `report/` are not pushed to Vogsphere (Norm checks every `.c`): keep them in `.gitignore`.
- Timing-sensitive conclusions must be measured without valgrind/sanitizers (they slow the program 5–50×).

## Map
- Modules & order & time budget: `docs/MODULES.md`
- Architecture: `docs/03_architecture.md` · Decisions: `docs/02_decisions.md` · Requirements: `docs/01_requirements.md`
- Theory index: `docs/README.md`
