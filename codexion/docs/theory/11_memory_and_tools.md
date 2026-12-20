# Theory 11 — Memory and verification tools

## 1. Memory rules
- `malloc` can fail → check every return; on failure clean up what exists and return an error.
- `calloc` is not allowed → `malloc` + `memset`.
- Every `malloc` has exactly one `free` on every path (success, parse error, init error, thread error).
- Destroy every initialised mutex/cond once (valgrind's helgrind/drd complain otherwise).

## 2. Tools (use all of them — the evaluator may use any; R-EVL-06)
| Tool | Finds | Command sketch |
|------|-------|----------------|
| valgrind memcheck | leaks, invalid read/write, uninitialised use | `valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./codexion …` |
| valgrind helgrind | data races, lock-order inversions, cond misuse | `valgrind --tool=helgrind ./codexion …` |
| valgrind drd | data races, lock misuse | `valgrind --tool=drd ./codexion …` |
| ThreadSanitizer | data races, lock-order inversion (fast) | build with `-fsanitize=thread -g` (not together with ASan / valgrind) |
| AddressSanitizer | out-of-bounds, use-after-free, leaks | build with `-fsanitize=address -g` |
| gdb | deadlocks: attach and inspect all threads | `gdb -p <pid>` → `info threads`, `thread apply all bt` |
| `nm` | globals & forbidden functions | `nm -u codexion` (imports), `nm codexion \| grep -E ' [BbDd] '` (data/bss symbols) |
| `norminette` | Norm | `norminette coders/` |
| `timeout` | hangs | `timeout 10 ./codexion …; echo $?` (124 = hung) |

**Caveat**: valgrind and sanitizers slow the program 5–50×. A burnout under valgrind with tight timings is
usually an artefact, not a bug. Run race/leak checks with generous timings (`T` ≫ bound) and run timing
checks **without** instrumentation.

## Sources
- Valgrind memcheck manual: https://valgrind.org/docs/manual/mc-manual.html
- Valgrind helgrind manual: https://valgrind.org/docs/manual/hg-manual.html
- Valgrind DRD manual: https://valgrind.org/docs/manual/drd-manual.html
- ThreadSanitizer (Clang docs): https://clang.llvm.org/docs/ThreadSanitizer.html
- GCC instrumentation options (`-fsanitize=`): https://gcc.gnu.org/onlinedocs/gcc/Instrumentation-Options.html
- AddressSanitizer: https://github.com/google/sanitizers/wiki/AddressSanitizer
- GDB — debugging programs with multiple threads: https://sourceware.org/gdb/current/onlinedocs/gdb.html/Threads.html
- nm(1): https://man7.org/linux/man-pages/man1/nm.1.html
