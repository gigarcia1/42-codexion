# Theory 02 — C89, the 42 Norm, and Make

## 1. C89 (ANSI X3.159-1989 / ISO C90)
The scale says "coded in C89". Practical consequences:

| Not allowed in C89 | Use instead |
|--------------------|-------------|
| `// comment` | `/* comment */` |
| Declarations after statements (mixed code/decls) | All declarations at the top of a block (Norm forces this anyway) |
| `for (int i = 0; …)` | `for` is forbidden by the Norm anyway → `while` |
| `bool` / `<stdbool.h>` | `int` with 0/1 |
| `long long`, `%lld` | `long` (64-bit on Linux x86-64), `%ld` |
| `inline`, VLAs (`int a[n]`), designated initialisers `{.x = 1}`, compound literals | regular functions, `malloc`, field-by-field assignment |
| `snprintf` | not needed (and not allowed) |

**Feature-test macros.** `gcc -std=c89` hides POSIX declarations like `usleep` and `struct timespec`
unless a feature macro is defined before any include (e.g. `#define _DEFAULT_SOURCE` or
`_XOPEN_SOURCE 500` / `_POSIX_C_SOURCE 200809L`). The required flags don't include `-std=c89`, so the
default dialect (gnu17) works; TESTER can still compile with `-std=c89 -pedantic` to catch C99-isms —
decide whether you define a feature macro in `codexion.h` and be able to explain why.

## 2. The 42 Norm (norminette v3/v4) — the rules that bite in this project
- Functions ≤ **25 lines**, ≤ **4 parameters**, ≤ **5 local variables**; ≤ **5 functions per `.c`**.
- Lines ≤ **80 columns**; tabs for indentation; one instruction per line; one declaration per line;
  **no declaration + initialisation on the same line**; empty line between declarations and code.
- **Forbidden:** `for`, `do…while`, `switch/case`, `goto`, VLAs, **global variables** (Norm allows
  `const`/static globals in some versions, but the *subject* forbids all globals → use none).
- Ternaries: nested ones are forbidden; avoid them altogether to be safe.
- Structs `s_name`, typedefs `t_name`, enums `e_name`, unions `u_name`, globals `g_name`.
- Headers: include guards, only declarations/macros; `#define` only for constants (no multi-line macros
  that replace functions). Every file needs the 42 header.
- `return (value);` with parentheses; `sizeof` etc. follow spacing rules — let `norminette` tell you.

## 3. Make
- A rule: `target: prerequisites` + recipe (TAB-indented). Make rebuilds a target only if a prerequisite
  is newer → **relink** happens when a rule's prerequisites are phony or always-new (e.g. `$(NAME): all`,
  or depending on a directory whose mtime changes). Use **order-only prerequisites** (`| $(OBJ_DIR)`) for
  directories.
- Pattern rule for objects in a separate dir: `$(OBJ_DIR)/%.o: %.c` with `@mkdir -p $(dir $@)`.
- Header dependencies: either list `codexion.h` as a prerequisite of objects, or generate deps with
  `-MMD -MP` and `-include $(DEPS)`.
- `.PHONY: all clean fclean re` — otherwise a file named `clean` breaks the rule.
- `-pthread` must appear at **compile and link** time (it defines `_REENTRANT` and links libpthread).

## Sources
- C89 draft (ANSI X3.159-1989): https://port70.net/~nsz/c/c89/c89-draft.html
- GCC C dialect options (`-std`, `-pedantic`): https://gcc.gnu.org/onlinedocs/gcc/C-Dialect-Options.html
- Feature test macros: https://man7.org/linux/man-pages/man7/feature_test_macros.7.html
- Norminette (official repo, rules in source): https://github.com/42School/norminette
- GNU Make manual: https://www.gnu.org/software/make/manual/make.html
  — order-only prerequisites: https://www.gnu.org/software/make/manual/html_node/Prerequisite-Types.html
- GCC `-pthread`: https://gcc.gnu.org/onlinedocs/gcc/Link-Options.html
