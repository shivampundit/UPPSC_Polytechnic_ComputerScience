# Chapter 17: Convex Hull

## 1. Chapter Objective
Learn convex hull definitions, core algorithms (Graham scan, Jarvis march, divide-and-conquer, Andrew’s monotone chain), and analyze correctness and complexity.

## 2. Syllabus Coverage
* Topic: Convex Hull  
* Module: 03 (Divide and Conquer)

## 3. Conceptual Introduction
Given a set of points in the plane, the convex hull is the smallest convex polygon containing all points. Hull algorithms are fundamental in computational geometry and serve as building blocks for many geometric problems.

## 4. Core Theory Explanation

### A. Definitions
* Convex set: for any two points, the line segment lies entirely in the set.  
* Convex hull: intersection of all convex sets containing S; equivalently, the set of extreme points (vertices) forming the outer boundary.

Orientation test: Given points a, b, c, cross product `cross(b−a, c−a)` > 0 indicates counter-clockwise (left turn), < 0 right turn, = 0 collinear.

### B. Graham Scan (O(n log n))
1. Choose pivot (lowest y, break ties by x).  
2. Sort remaining points by polar angle around pivot (break ties by distance).  
3. Traverse sorted list; maintain stack. While stack’s top two and next point make a non-left turn, pop. Push next point.  
Correctness: invariant maintains a strictly convex boundary; sorting ensures radial sweep.  
Complexity: sorting dominates O(n log n); scan is O(n).

### C. Jarvis March (Gift Wrapping) (O(nh))
1. Start from leftmost point.  
2. At each step, pick next point that is most counter-clockwise relative to current (select by orientation).  
3. Continue until returning to start.  
Correctness: selects extreme points in angular order.  
Complexity: O(nh) where h is hull size; efficient when hull is small.

### D. Andrew’s Monotone Chain (O(n log n))
1. Sort points by x (then y).  
2. Build lower hull by scanning and popping non-left turns; then build upper hull similarly.  
3. Concatenate lower and upper hulls (excluding endpoints duplication).  
Correctness: orientation test guarantees convexity.  
Complexity: sort O(n log n), scans O(n).

### E. Divide and Conquer (O(n log n))
Divide points by x-coordinate; recursively compute left/right hulls; merge by finding upper and lower tangents and splicing.  
Correctness: tangents preserve convexity; merge forms a valid hull of union.  
Complexity: recurrence T(n) = 2T(n/2) + O(n) → O(n log n).

## 5. Definitions & Key Terminology
* Extreme point, tangent, left/right turn, hull size `h`, orientation test, collinearity handling.

## 6. Visual Learning (Descriptions)
* Monotone chain diagram: sorted points, building lower then upper boundary using pops on right turns.  
* Jarvis march: angular sweep selecting next hull vertex.  
* Divide-and-conquer merge: finding tangents and stitching hulls.

## 7. Properties and Edge Cases
1. Handle collinear points: include/exclude based on problem (strict vs non-strict hull).  
2. Duplicate points: deduplicate before processing.  
3. Degenerate cases: all points collinear → hull is segment endpoints; 1–2 points trivial.

## 8. Worked Example
Given a small set of points, run monotone chain: sort, build lower/upper by orientation tests; show stack operations and final hull ordering.

## 9. Lecturer Notes
* Emphasize orientation test and stack invariants.  
* Compare O(nh) vs O(n log n) algorithms depending on hull size.  
* Visual demos help intuit tangents and sweeping.

## 10. Exam-Oriented Highlights
* Derive and argue correctness of Graham scan’s popping rule.  
* Complexity differences: when Jarvis march excels.  
* Outline D&C merge tangents and recurrence.

## 11. Practice Problems
1. Implement monotone chain and prove correctness.  
2. Modify monotone chain to include/exclude collinear boundary points.  
3. Analyze Jarvis march for uniformly random points (expected h).  
4. Explain tangent finding in D&C merge.

## 12. Real-World Applications
* Pattern recognition, collision detection, GIS, graphics, clustering boundary identification.

## 13. Summary
Convex hull algorithms rely on orientation tests and well-structured scans or merges; mastering them strengthens geometric reasoning and algorithm analysis.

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
