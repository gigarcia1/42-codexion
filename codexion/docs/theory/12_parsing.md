# Theory 12 — Robust argument parsing

## 1. Why `atoi` alone is wrong
`atoi` is allowed but: returns 0 for garbage (`"abc"`), stops at the first non-digit (`"12abc"` → 12),
accepts leading whitespace and `-`, and overflow is **undefined behaviour**. So: validate the full
string first, then convert with an explicit overflow check.

## 2. Validation algorithm (in words — you write it)
1. Optional single `+`; then at least one digit; then only digits until `\0`.
2. Accumulate digit by digit in a `long`; before each step check `value > (INT_MAX - digit) / 10` →
   overflow → reject. (`INT_MAX` from `<limits.h>` — a header, not a function.)
3. Apply range rules (D-01).
4. Scheduler: `strcmp(arg, "fifo") == 0` / `"edf"` — exact match only.

## 3. Error reporting
`fprintf(stderr, "Error: …\n")`, return non-zero from `main`. `exit()` is not allowed — propagate errors
by return values.

## Sources
- atoi(3) (note on error detection): https://man7.org/linux/man-pages/man3/atoi.3.html
- limits.h (POSIX): https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/limits.h.html
- CERT INT32-C — avoid signed overflow: https://wiki.sei.cmu.edu/confluence/display/c/INT32-C.+Ensure+that+operations+on+signed+integers+do+not+result+in+overflow
- CERT ERR34-C — detect errors when converting strings to numbers: https://wiki.sei.cmu.edu/confluence/display/c/ERR34-C.+Detect+errors+when+converting+a+string+to+a+number
