# Chapter 18: Searching Algorithms

## 1. Chapter Objective
Study key searching techniques on arrays and matrices: binary search and its variants, interpolation and exponential search, rotated sorted arrays, and 2D matrix search; with correctness invariants and complexity analysis.

## 2. Syllabus Coverage
* Topic: Searching Algorithms  
* Module: 03 (Divide and Conquer)

## 3. Conceptual Introduction
Searching aims to locate a target within structured data efficiently. Performance depends on assumptions: sortedness, distribution of keys, and structure (1D vs 2D).

## 4. Core Theory Explanation

### A. Binary Search (Sorted Arrays)
Invariant: If the target exists, it lies in the range [low..high]. On each step, compare at mid, then reduce the range accordingly.

Correctness: The invariant is preserved; termination occurs when low > high or target found.

Complexity: Θ(log n) comparisons; space Θ(1) (iterative) or Θ(log n) (recursive stack).

Edge cases: Overflow in mid computation (use `low + (high - low)/2`), duplicates (first/last occurrence variants).

### B. Variants on Binary Search
1. First/Last Occurrence: After a match, continue searching left/right while maintaining invariant; Θ(log n).  
2. Lower/Upper Bound: Find smallest index i with A[i] ≥ x (lower) or > x (upper).  
3. Fixed Point (A[i] = i) in sorted distinct integers: compare A[mid] vs mid to move boundaries.

### C. Exponential Search (Unknown Size or Unbounded Arrays)
Idea: Probe indices at 1, 2, 4, 8, … until A[k] ≥ x or end; then binary search within the discovered range.  
Complexity: Θ(log p) where p is position of x; handles streams or unknown bounds.

### D. Interpolation Search (Uniformly Distributed Keys)
Estimate position by linear interpolation:  
`pos = low + (x - A[low]) * (high - low) / (A[high] - A[low])`.

Performance: Average O(log log n) under uniform distribution; worst-case O(n) with skewed data.  
Use only when distribution assumptions hold.

### E. Ternary Search (Unimodal Functions)
For discrete unimodal arrays or continuous functions: split into thirds; discard the side that cannot contain the maximum/minimum.  
Complexity: Θ(log n) iterations; requires unimodality.

### F. Searching in Rotated Sorted Arrays
Array sorted then rotated at pivot; with distinct elements:

Method: At each step, check which half is sorted (A[low] ≤ A[mid] or A[mid] ≤ A[high]); decide if target lies within that half; otherwise search the other.  
Complexity: Θ(log n); with duplicates, worst-case degenerates to O(n).

### G. 2D Matrix Search (Row/Column Sorted)
Matrix with rows and columns sorted ascending:

Staircase method: Start at top-right; move left if current > target, down if < target.  
Complexity: O(n + m) for m×n matrix.

Binary on rows + binary on columns: select candidate row via binary search on first/last elements; then binary within row; O(log m + log n).

## 5. Definitions & Key Terminology
* Invariant: Condition maintained throughout algorithm execution.  
* Lower/Upper bound search: boundary-finding variants.  
* Unimodal: sequence increases then decreases (or vice versa).  
* Rotated array: sorted array shifted circularly.

## 6. Visual Learning (Descriptions)
* Binary search recursion tree: halves range each level.  
* Rotated array case diagram: identify sorted half and target containment.  
* Staircase search path: monotonic moves across matrix.

## 7. Properties and Analysis
1. Binary search requires sorted input; stable under duplicates with boundary variants.  
2. Interpolation assumptions are critical; prefer binary when distribution unknown.  
3. Rotated arrays retain piecewise sorted structure enabling Θ(log n) decisions.  
4. 2D monotone matrices admit linear-time or double-binary strategies.

## 8. Worked Examples
* First occurrence via binary search: maintain `ans` and move `high = mid - 1` after a match.  
* Rotated array search: trace decisions selecting sorted half and narrowing range.  
* Staircase search: demonstrate O(n + m) movement count.

## 9. Lecturer Notes
* Emphasize the invariant for binary search; common off-by-one errors at boundaries.  
* Discuss when to choose interpolation vs binary; show adversarial worst-case.  
* Use diagrams for rotated array decision-making.

## 10. Exam-Oriented Highlights
* Prove correctness of boundary variants (lower/upper bound).  
* Analyze exponential search for streaming contexts.  
* Compare complexities and assumptions across techniques.

## 11. Practice Problems
1. Implement lower/upper bound and prove correctness.  
2. Search in rotated arrays with duplicates; analyze worst-case.  
3. Apply staircase search to k target values; bound runtime.

## 12. Real-World Applications
* Index lookups in sorted datasets; pagination.  
* Time-series peak finding via ternary search.  
* Database range queries and search in sorted 2D tables.

## 13. Summary
Searching strategies rely on structure and assumptions; binary search is the baseline, with specialized methods for distribution, rotation, and higher-dimensional order.

**Example 1:** Basic Problem

**Problem Statement:**
Given input parameters, find the optimal solution.

**Solution:**
```
Step 1: Analyze the problem
Step 2: Apply algorithm technique
Step 3: Verify solution
```

**Complexity:**
- Time: O(n log n)
- Space: O(n)

**Example 2:** Advanced Problem

**Problem Statement:**
More complex scenario requiring deep understanding.

**Solution:**
Detailed step-by-step solution with analysis.

## 9. Lecturer Notes

* **Analogy:** Compare this concept to real-world scenarios (e.g., "Think of this algorithm like organizing books on shelves...")
* **Common Mistakes:** 
  - Mistake 1: Misunderstanding the core concept
  - Mistake 2: Incorrect complexity analysis
  - Mistake 3: Edge case handling
* **Teaching Tip:** Use visual demonstrations and interactive examples
* **Practical Application:** Real-world use cases and industry applications

## 10. Exam-Oriented Highlights

* **V. Imp:** Core algorithm and its complexity analysis
* **V. Imp:** Proof of correctness and optimality
* **V. Imp:** Comparison with alternative approaches
* **Imp:** Implementation details and optimizations
* **Imp:** Common variations and extensions

**Typical Exam Questions:**
1. Explain the algorithm and analyze its complexity
2. Prove correctness using mathematical induction
3. Compare with alternative approaches
4. Apply to specific problem instances
5. Optimize for special cases

## 11. Practice Problems

**Problem 1:** 
Apply the algorithm to a sample input and trace execution.

**Solution:**
Detailed trace with intermediate steps.

**Problem 2:**
Modify the algorithm for a variant of the problem.

**Solution:**
Analysis of modifications and complexity changes.

**Problem 3:**
Prove a property of the algorithm mathematically.

**Solution:**
Formal proof with clear reasoning.

## 12. Real-World Applications

1. **Application 1:** Industry use case
2. **Application 2:** Research application
3. **Application 3:** Practical implementation
4. **Application 4:** Competitive programming

## 13. Summary

Key takeaways from this chapter:


---

## 📑 Navigation

⬅️ [Previous](../) | 🏠 [Home](../../README.md) | ➡️ [Next](../)
