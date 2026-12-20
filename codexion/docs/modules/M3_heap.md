# M3 — Heap (priority queue) & comparators

**Dir:** `coders/heap/` · **Time:** 8–10 h
**Requirements:** R-DGL-04/05/06/08/09 · **Decisions:** D-10, D-11
**Theory:** `theory/08_priority_queue_heap.md`, `theory/07_scheduling_fifo_edf.md`

## Responsibility
A generic array-based **binary min-heap** of `t_request`, ordered by a comparator chosen at init time
(FIFO or EDF). Pure: no pthread, no time, no printing. `heap.h` is standalone.

## Contract
```
typedef struct s_request { int coder_id; long key; long ticket; } t_request;
typedef int (*t_cmp)(const t_request *a, const t_request *b);
     /* < 0 : a must be served BEFORE b ; > 0 : after ; never 0 for distinct requests */
typedef struct s_heap { t_request *data; int size; int capacity; t_cmp cmp; } t_heap;

int              heap_init(t_heap *h, int capacity, t_cmp cmp);  /* 0 ok, -1 malloc failure */
void             heap_destroy(t_heap *h);                         /* safe on zeroed/failed heap */
int              heap_push(t_heap *h, t_request r);               /* 0 ok, -1 full            */
int              heap_pop(t_heap *h, t_request *out);             /* 0 ok, -1 empty           */
const t_request *heap_peek(const t_heap *h);                      /* NULL if empty            */
int              heap_remove(t_heap *h, int coder_id);            /* 0 removed, -1 not found  */
int              cmp_fifo(const t_request *a, const t_request *b); /* smaller ticket first     */
int              cmp_edf(const t_request *a, const t_request *b);  /* smaller key (deadline) first,
                                                                      tie → smaller ticket, tie → smaller id */
```
**Recode drill (R-DGL-09):** changing `cmp_edf` so equal keys → **higher `coder_id` first** must be a
≤ 3-line change in one function.

## Definition of Done
- [ ] Push N random requests, pop N → non-decreasing order under both comparators (N up to 10 000)
- [ ] Push into full heap fails cleanly; pop/peek on empty fails cleanly
- [ ] `heap_remove` keeps the heap property (verify by draining)
- [ ] No leak, no out-of-bounds (valgrind / `-fsanitize=address`)
- [ ] O(log n) push/pop (sift-up / sift-down), not "sort the array each time"

## What TESTER should check
Order property, stability via ticket, EDF ties, capacity edges (0? 1, 2), remove of root/leaf/middle/
missing, and a separate `recode` test target expecting higher-id-first on equal deadlines.
