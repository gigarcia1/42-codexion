# Theory 10 — Thread-safe logging and stdio

## 1. Is `printf` thread-safe?
POSIX requires stdio functions to lock the `FILE` internally (as with `flockfile`), so one `printf` call
won't tear in the middle on glibc. **That is not enough** for this project:
- the evaluation forbids interleaved lines **by design**, and the subject explicitly asks for a mutex
  (R-LOG-03);
- you need atomicity of **check stop → compute timestamp → print**, which no stdio lock gives you;
- `write` calls don't take the FILE lock; mixing `write(1, …)` and `printf` on stdout breaks ordering
  (printf output sits in a buffer while write goes straight out). Pick one for stdout.

## 2. Buffering
- stdout on a **terminal**: line-buffered (flushed at `\n`).
- stdout on a **pipe/file** (`./codexion … | cat -e`, `> out.txt`): **fully buffered** (4–8 KB),
  flushed when full or at normal exit (`return` from `main` flushes). Order inside the buffer equals call
  order, so serialization still holds. Never terminate abnormally or the tail is lost.
- stderr: unbuffered (use for errors).

## 3. The two invariants your logger must give
1. **Serialization**: one line at a time (mutex).
2. **No line after `burned out`**: stop flag read and written under the *same* mutex as printing;
   burnout = `lock; if (!stop) { stop = 1; print; } unlock;`.

## 4. Monotonic timestamps
If the timestamp is computed before taking the lock, thread A (ts 100) may print after thread B (ts 101).
Not forbidden by the subject, but it looks like a bug to evaluators and breaks log-checking scripts.

## Sources
- flockfile(3) (stdio locking): https://man7.org/linux/man-pages/man3/flockfile.3.html
- POSIX on thread-safety of stdio (2.5 Standard I/O Streams): https://pubs.opengroup.org/onlinepubs/9699919799/functions/V2_chap02.html#tag_15_05
- setbuf(3) / buffering modes: https://man7.org/linux/man-pages/man3/setbuf.3.html
- stdio(3): https://man7.org/linux/man-pages/man3/stdio.3.html
- printf(3): https://man7.org/linux/man-pages/man3/printf.3.html
