# Theory 08 — Priority queues and binary heaps

## 1. Priority queue (abstract data type)
Operations: `push(x)`, `peek()` (best element), `pop()` (remove best). Required by R-DGL-08 because
C89 has no standard container.

| Implementation | push | pop | peek |
|----------------|------|-----|------|
| unsorted array | O(1) | O(n) | O(n) |
| sorted array | O(n) | O(1) | O(1) |
| **binary heap** | **O(log n)** | **O(log n)** | **O(1)** |

## 2. Binary min-heap stored in an array
A complete binary tree where every parent is "before or equal" its children (per comparator). Stored
level by level in an array, index `i` (0-based):
```
parent(i) = (i - 1) / 2      left(i) = 2i + 1      right(i) = 2i + 2
```
- **push**: write at `data[size]`, `size++`, **sift up**: while not root and `cmp(node, parent) < 0`,
  swap with parent.
- **pop**: result = `data[0]`; move `data[size-1]` to root; `size--`; **sift down**: swap with the
  smaller child while a child is smaller.
- **remove(k)** (arbitrary element): replace `data[k]` with the last element, `size--`, then sift up **or**
  down (one of them does nothing).
- **peek**: `data[0]`.

## 3. Comparator design
- Returns negative if `a` must come before `b`. Must be a **strict total order** (antisymmetric,
  transitive, never 0 for different requests) → ties broken by ticket, then id.
- A heap is **not stable**: equal keys come out in arbitrary order. The ticket makes order deterministic.
- Never compute `a->key - b->key` into an `int` if keys are `long` ms timestamps (overflow / truncation):
  compare with `<` / `>`.
- Storing the comparator as a function pointer in the heap makes the policy a **runtime choice**
  (fifo/edf) and isolates the recode to one function.

## 4. Size in Codexion
A dongle is wanted by at most its two neighbours → capacity 2 is enough per dongle heap. That's fine:
the subject asks for the structure and the policy; a generic, correctly tested heap is the deliverable.
Test it with thousands of elements anyway — the bugs (off-by-one in children index, sift-down choosing
the wrong child) only show up on bigger heaps.

## Sources
- Binary heap: https://en.wikipedia.org/wiki/Binary_heap
- Priority queue: https://en.wikipedia.org/wiki/Priority_queue
- CLRS, *Introduction to Algorithms*, ch. 6 "Heapsort" (heaps & priority queues): https://mitpress.mit.edu/9780262046305/introduction-to-algorithms/
- MIT 6.006 lecture notes on heaps: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/resources/lecture-8-binary-heaps/
- Visualisation: https://www.cs.usfca.edu/~galles/visualization/Heap.html
