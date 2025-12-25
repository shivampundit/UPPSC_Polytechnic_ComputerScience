# Chapter 15: Sorting Algorithms

## Objectives
- Master comparison and non-comparison sorting algorithms, their properties, and complexities.
- Understand stability, in-place behavior, and lower bounds for comparison-based sorting.
- Implement and analyze divide-and-conquer sorts: mergesort and quicksort.

## Theory
### Sorting Foundations
- Problem: Given array A of n keys, produce a permutation so A[i] ≤ A[i+1].
- Properties:
  - Stability: equal keys retain original relative order (important for multi-key sorting).
  - In-place: uses O(1) extra space (beyond recursion stack).
  - Comparison vs Non-comparison: comparison sorts have Ω(n log n) lower bound; counting/radix beat it under assumptions.

### Mergesort (Divide and Conquer)
- Idea: Split array into halves, sort recursively, merge two sorted halves.
- Recurrence: T(n) = 2T(n/2) + Θ(n) ⇒ T(n) = Θ(n log n).
- Stable: yes. In-place: no (typically O(n) aux array).

Pseudo-code (top-down):
```
MERGE_SORT(A, l, r):
  if l >= r: return
  m = ⌊(l + r)/2⌋
  MERGE_SORT(A, l, m)
  MERGE_SORT(A, m+1, r)
  MERGE(A, l, m, r)

MERGE(A, l, m, r):
  create temp arrays L = A[l..m], R = A[m+1..r]
  i=j=0; k=l
  while i < |L| and j < |R|:
    if L[i] ≤ R[j]: A[k] = L[i]; i++
    else: A[k] = R[j]; j++
    k++
  copy remaining L and R into A
```

Complexity:
- Time: best/avg/worst Θ(n log n). Space: Θ(n).
- External sort: multi-way merge for large datasets.

### Quicksort (Divide and Conquer)
- Idea: Partition array around pivot; recursively sort left and right partitions.
- Partition schemes:
  - Lomuto: simple, more swaps; Hoare: fewer swaps, faster in practice.
- Pivot selection: first/last (bad on sorted inputs), random (expected good), median-of-three (robust).

Pseudo-code (Hoare partition):
```
QUICKSORT(A, l, r):
  if l < r:
    p = PARTITION_HOARE(A, l, r)
    QUICKSORT(A, l, p)
    QUICKSORT(A, p+1, r)

PARTITION_HOARE(A, l, r):
  pivot = A[⌊(l+r)/2⌋]
  i = l - 1; j = r + 1
  while true:
    repeat i++ while A[i] < pivot
    repeat j-- while A[j] > pivot
    if i >= j: return j
    swap A[i], A[j]
```

Complexity:
- Time: best/avg Θ(n log n); worst Θ(n²) (avoid via randomization/median-of-three).
- Space: Θ(log n) expected recursion; in-place: yes; stability: no (typical).

Optimizations:
- Cutoff to insertion sort for small subarrays (e.g., n ≤ 16).
- Tail recursion elimination; 3-way partition for many duplicates.
- Introsort: quicksort with heap sort fallback at depth limit.

### Heapsort (Comparison, In-place)
- Build max-heap; repeatedly extract max to end; sift-down.
- Time: Θ(n log n); Space: Θ(1); Not stable.

### Non-comparison Sorts
- Counting sort: assumes small integer key range [0..k]; Time Θ(n + k); stable with careful implementation.
- Radix sort: LSD/MSD passes using stable bucket sort (often counting sort); Time Θ((n + k) · d) for d digits.

### Lower Bound for Comparison Sorting
- Decision tree model: each comparison is a binary branch; any algorithm must distinguish n! permutations.
- Height ≥ ⌈log₂(n!)⌉ = Ω(n log n) ⇒ no comparison sort beats Ω(n log n) in worst case.

## Key Terms
- Stability, In-place, AE (auxiliary space), Partition, Pivot, Heap, Bucket, Decision tree.

## Quick Revision
- Mergesort: stable, Θ(n log n) time, Θ(n) space.
- Quicksort: in-place, avg Θ(n log n), worst Θ(n²) if pivot poor; randomize.
- Heapsort: Θ(n log n), in-place, not stable.
- Counting/Radix: beat comparison lower bound under assumptions.

## Exam Tips
- Write mergesort and quicksort pseudo-code; explain stability/in-place.
- Compare Lomuto vs Hoare partition; when to prefer each.
- Prove Ω(n log n) lower bound via decision tree argument.
- Choose appropriate sort given constraints (key range, need stability, memory limits).

## Practice Questions
1. Implement mergesort and analyze time/space; show a merge trace.
2. Implement quicksort with median-of-three; explain worst-case avoidance.
3. Design counting sort for keys in [0..k]; analyze Θ(n + k) behavior.
4. Explain why stable sorting matters with a two-key dataset example.
5. Derive the decision tree lower bound and interpret implications.


---

## 📑 Navigation

⬅️ [Previous](../) | 🏠 [Home](../../README.md) | ➡️ [Next](../)
