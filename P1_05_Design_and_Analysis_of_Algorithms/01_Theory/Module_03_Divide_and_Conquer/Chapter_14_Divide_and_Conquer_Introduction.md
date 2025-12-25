# Chapter 14: Divide and Conquer — Introduction

## 1. Chapter Objective
Understand the divide-and-conquer paradigm, model its running time using recurrences, solve them via the Master Theorem and recursion trees, and apply the paradigm to core algorithms like merge sort, quicksort, and binary search.

## 2. Syllabus Coverage
* Topic: Divide and Conquer (Introduction)
* Module: 03 (Divide and Conquer)

## 3. Conceptual Introduction
Divide and conquer solves a problem by splitting it into subproblems, solving those subproblems (often recursively), and combining their solutions.

* Big Picture: The paradigm delivers clean, scalable solutions with predictable performance when subproblems and combine steps are well-structured.
* Why It Matters: Many foundational algorithms use this pattern, and performance analysis hinges on mastering recurrence relations.

## 4. Core Theory Explanation

### A. The Paradigm
1. Divide: Partition input into a fixed number `a` of subinstances of size `n/b` (often equal-sized).  
2. Conquer: Recursively solve each subinstance.  
3. Combine: Merge subresults in `f(n)` time (may be linear or otherwise).

General running time:  
T(n) = a·T(n/b) + f(n), with base T(1) = Θ(1).

### B. Master Theorem (Common Form)
Given T(n) = a·T(n/b) + f(n) with a ≥ 1, b > 1, define n^{log_b a}:

1. If f(n) = O(n^{log_b a - ε}) for some ε > 0 → T(n) = Θ(n^{log_b a}).  
2. If f(n) = Θ(n^{log_b a} · log^k n) for k ≥ 0 → T(n) = Θ(n^{log_b a} · log^{k+1} n).  
3. If f(n) = Ω(n^{log_b a + ε}) for some ε > 0 and regularity holds (a·f(n/b) ≤ c·f(n) for c < 1, large n) → T(n) = Θ(f(n)).

Intuition via recursion trees: compare total leaf work (≈ number of leaves × base cost) to per-level work and identify dominating term.

### C. Examples and Recurrences

1) Merge Sort: a = 2, b = 2, f(n) = Θ(n)  
T(n) = 2·T(n/2) + Θ(n) → Θ(n log n) (case 2 with k = 0).

2) Binary Search: a = 1, b = 2, f(n) = Θ(1)  
T(n) = T(n/2) + Θ(1) → Θ(log n) (height of recursion tree). 

3) Quicksort (average case): partitions roughly in half; combine Θ(n)  
Expected T(n) ≈ 2·T(n/2) + Θ(n) → Θ(n log n). Worst case T(n) = T(n-1) + Θ(n) → Θ(n²); randomized pivots mitigate.

4) Strassen Multiplication: a = 7, b = 2, f(n) = Θ(n²)  
T(n) = 7·T(n/2) + Θ(n²) → Θ(n^{log_2 7}) ≈ Θ(n^{2.807}).

### D. Correctness Themes
* Structural induction over recursion depth.  
* Combine step must be mathematically valid (e.g., merging sorted halves yields sorted whole).  
* Base cases handle minimal instances consistently.

## 5. Definitions & Key Terminology
* Subproblem: A smaller instance of the same problem.  
* Recurrence: Equation describing T(n) in terms of smaller inputs.  
* Regularity condition: Bound ensuring combine term dominates safely (case 3).  
* Recursion tree: Visualization of work distribution across levels.

## 6. Visual Learning (Descriptions)
* Recursion tree: levels show `a^level` subproblems of size `n/b^level`; per-level combine work is `f(n/b^level)` aggregated across subproblems.  
* Merge sort flow: split → recursively sort halves → linear-time merge yielding sorted output.

## 7. Important Properties
1. Balancing subproblem sizes improves height and performance.  
2. Combine costs often determine overall complexity.  
3. Randomization in partitioning (quicksort) stabilizes expected performance.  
4. Boundary handling (odd sizes, duplicates) must be explicit.

## 8. Worked Examples

Example: Merge Sort (Detailed)
* Divide: two halves.  
* Conquer: recursively sort both halves.  
* Combine: linear merge.  
* Recurrence: T(n) = 2·T(n/2) + Θ(n) → Θ(n log n).  
* Stability: preserves order of equal keys.

Example: Binary Search (Proof Sketch)
* Invariant: target lies in [low..high].  
* Each step halves interval; termination when `low > high`.  
* Height: Θ(log n) comparisons.

## 9. Lecturer Notes
* Analogy: Divide tasks among teams, solve locally, then integrate results.  
* Common Mistakes: ignoring worst-case quicksort; misapplying Master Theorem; forgetting base cases.  
* Teaching Tip: Use recursion trees to build intuition before formal Master Theorem cases.

## 10. Exam-Oriented Highlights
* Know the three Master Theorem cases and example mappings.  
* Derive recurrences from algorithm structure; solve via recursion tree when Master Theorem doesn’t apply (e.g., variable splits).  
* Distinguish average vs worst-case for partition-based algorithms.

## 11. Practice Problems
1. Derive and solve the recurrence for merge sort.  
2. Analyze binary search termination and correctness with an invariant.  
3. Show expected quicksort complexity with random pivot assumptions.  
4. Solve T(n) = 3·T(n/3) + n using Master Theorem.

## 12. Real-World Applications
* Sorting libraries (merge sort in stable scenarios).  
* Search in large ordered datasets (binary search).  
* Matrix algorithms (Strassen and beyond).  
* Divide-and-conquer in parallel architectures.

## 13. Summary

Divide and conquer structures problems into subproblems with a recurrence for time; the Master Theorem and recursion trees provide practical solutions for many common patterns.

---

## 📑 Navigation

⬅️ [Previous](../) | 🏠 [Home](../../README.md) | ➡️ [Next](../)
