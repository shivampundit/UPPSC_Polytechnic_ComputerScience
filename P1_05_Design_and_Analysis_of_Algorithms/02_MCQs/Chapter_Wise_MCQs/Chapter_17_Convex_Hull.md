# Chapter 17: Convex Hull - MCQs

## Level 1: Basic / Conceptual

**Q1. The convex hull of a set S of points is:**

A. The smallest circle containing all points  
B. The smallest convex polygon containing all points of S  
C. The largest convex polygon  
D. The bounding box

**Correct Answer:** B  
**Explanation:** Convex hull is the minimal convex set enclosing S; in 2D, a convex polygon.  
**Difficulty Level:** Easy

---

**Q2. A point p is a vertex of the convex hull if:**

A. It is not in the interior of the convex hull of the other points  
B. It has maximum x-coordinate  
C. It is the centroid  
D. It is always included

**Correct Answer:** A  
**Explanation:** Extreme points (not expressible as convex combinations of others) are hull vertices.  
**Difficulty Level:** Easy

---

**Q3. The worst-case time of gift-wrapping (Jarvis march) is:**

A. O(n)  
B. O(n log n)  
C. O(nh)  
D. O(n^2)

**Correct Answer:** C  
**Explanation:** Jarvis march is O(nh) where h is the hull size; worst case h=n gives O(n^2).  
**Difficulty Level:** Easy

---

**Q4. Graham's scan runs in:**

A. O(n)  
B. O(n log n)  
C. O(n^2)  
D. O(nh)

**Correct Answer:** B  
**Explanation:** Sorting takes O(n log n); stack scan is linear.  
**Difficulty Level:** Easy

---

**Q5. Andrew's monotone chain algorithm also runs in:**

A. O(n)  
B. O(n log n)  
C. O(n^2)  
D. O(nh)

**Correct Answer:** B  
**Explanation:** Sorts by x, then builds upper/lower hulls in linear time after sort.  
**Difficulty Level:** Easy

---

**Q6. The output-sensitive complexity O(n log h) is achieved by:**

A. Graham scan  
B. Chan's algorithm  
C. Jarvis march  
D. Quickhull always

**Correct Answer:** B  
**Explanation:** Chan combines Graham and Jarvis to achieve O(n log h).  
**Difficulty Level:** Easy

---

**Q7. A cross-product test (p1, p2, p3) determines:**

A. Distance  
B. Turn direction (left/right/collinear)  
C. Angle only  
D. Area of triangle only

**Correct Answer:** B  
**Explanation:** Sign of (p2−p1)×(p3−p1) indicates turn orientation.  
**Difficulty Level:** Easy

---

**Q8. The convex hull of n collinear points has:**

A. n vertices  
B. 2 vertices (endpoints)  
C. 1 vertex  
D. 0 vertices

**Correct Answer:** B  
**Explanation:** Only extreme points on the line remain; interior collinear points are not vertices.  
**Difficulty Level:** Easy

---

**Q9. Lower bound for convex hull in comparison model is:**

A. Ω(n)  
B. Ω(n log n)  
C. Ω(n^2)  
D. Ω(log n)

**Correct Answer:** B  
**Explanation:** Sorting reduces to convex hull, so Ω(n log n) lower bound applies.  
**Difficulty Level:** Easy

---

**Q10. Quickhull is typically:**

A. Worst-case O(n log n)  
B. Average O(n log n), worst O(n^2)  
C. Always O(n^2)  
D. O(nh)

**Correct Answer:** B  
**Explanation:** Divide-and-conquer like quicksort; expected linear depth with worst-case quadratic.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. In Graham's scan, sorting by polar angle from the lowest point ensures:**

A. Convexity immediately  
B. Correct counterclockwise order for stack processing  
C. Minimal comparisons  
D. Parallel execution

**Correct Answer:** B  
**Explanation:** Radial ordering allows incremental construction with left-turn checks.  
**Difficulty Level:** Medium

---

**Q12. Chan's algorithm guesses hull size h iteratively; each guess t tries:**

A. Jarvis with partitioned subhulls computed in O(n log t)  
B. Full Graham scan  
C. Quickhull recursion  
D. Brute force

**Correct Answer:** A  
**Explanation:** Partitions into groups of size t, computes subhulls, merges via Jarvis in O(nt) per iteration.  
**Difficulty Level:** Medium

---

**Q13. Andrew's monotone chain builds:**

A. Upper hull only  
B. Lower hull only  
C. Upper and lower hulls separately, then concatenates  
D. Random hull

**Correct Answer:** C  
**Explanation:** Processes sorted points left-to-right for lower, right-to-left for upper hull.  
**Difficulty Level:** Medium

---

**Q14. The cross product (p2−p1)×(p3−p1) > 0 indicates:**

A. Clockwise turn  
B. Counterclockwise (left) turn  
C. Collinear  
D. Right turn

**Correct Answer:** B  
**Explanation:** Positive cross product in standard orientation means left turn.  
**Difficulty Level:** Medium

---

**Q15. Jarvis march is output-sensitive but:**

A. Requires preprocessing  
B. Can be slow when h is large (close to n)  
C. Always faster than Graham  
D. Uses randomization

**Correct Answer:** B  
**Explanation:** O(nh) degrades to O(n^2) for large hulls.  
**Difficulty Level:** Medium

---

**Q16. In 3D, the convex hull is a:**

A. Convex polyhedron  
B. Plane  
C. Line  
D. Circle

**Correct Answer:** A  
**Explanation:** 3D hull is a convex polytope with faces, edges, vertices.  
**Difficulty Level:** Medium

---

**Q17. Optimal algorithm for 3D convex hull runs in:**

A. O(n)  
B. O(n log n)  
C. O(n^2)  
D. O(n log h) for output-sensitive

**Correct Answer:** B (or D for output-sensitive)  
**Explanation:** Standard algorithms (e.g., divide-and-conquer or incremental) achieve O(n log n); output-sensitive versions exist.  
**Difficulty Level:** Medium

---

**Q18. Kirkpatrick–Seidel algorithm achieves:**

A. Worst-case O(n log h) for 2D hull  
B. O(n^2)  
C. O(nh)  
D. O(n)

**Correct Answer:** A  
**Explanation:** Optimal output-sensitive convex hull via prune-and-search.  
**Difficulty Level:** Medium

---

**Q19. A practical advantage of quickhull is:**

A. Worst-case guarantee  
B. Simplicity and good average-case with pruning  
C. Always O(n)  
D. Uses no recursion

**Correct Answer:** B  
**Explanation:** Quickhull prunes interior points efficiently on typical data.  
**Difficulty Level:** Medium

---

**Q20. To handle degeneracies (collinear points) in Graham's scan:**

A. Ignore them  
B. Use tie-breaking in angle sort (e.g., distance)  
C. Always fail  
D. Use randomization

**Correct Answer:** B  
**Explanation:** Breaking ties consistently (by distance) ensures correct inclusion/exclusion of boundary collinear points.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Prove Graham's scan correctness using:**

A. Loop invariant: points on stack form convex chain  
B. Induction on number of points  
C. Contradiction via cross-product signs  
D. All of the above

**Correct Answer:** D  
**Explanation:** Invariant maintenance and induction formalize that all left turns preserve convexity.  
**Difficulty Level:** Hard

---

**Q22. Chan's algorithm complexity is O(n log h) because:**

A. Doubling guesses 2^{2^i} for h achieve log* iterations, each O(n log guess)  
B. Uses FFT  
C. Uses randomization  
D. No sorting

**Correct Answer:** A  
**Explanation:** Guessing t=2,4,16,… gives O(log log n) iterations; once t≥h, work is O(n log h).  
**Difficulty Level:** Hard

---

**Q23. Lower bound Ω(n log n) for convex hull follows from:**

A. Reduction from sorting  
B. Information-theoretic counting  
C. Comparison model depth  
D. All of the above

**Correct Answer:** D  
**Explanation:** Sorting n real numbers reduces to finding convex hull of (i, x_i), so hull is at least as hard as sorting.  
**Difficulty Level:** Hard

---

**Q24. In 3D, incremental convex hull with conflict graph runs in:**

A. Expected O(n log n)  
B. Worst O(n^2)  
C. Both A and B  
D. Always O(n)

**Correct Answer:** C  
**Explanation:** Randomized incremental gives expected O(n log n); worst case can be quadratic.  
**Difficulty Level:** Hard

---

**Q25. The dual of a convex hull in 2D relates to:**

A. Half-plane intersection and upper envelope  
B. Voronoi diagram  
C. Minimum spanning tree  
D. Nothing

**Correct Answer:** A  
**Explanation:** Point-line duality transforms hull into intersection of half-planes.  
**Difficulty Level:** Hard

---

**Q26. Complexity of dynamic convex hull (insertions/deletions) per operation is:**

A. O(log n) amortized  
B. O(log^2 n) worst-case  
C. O(√n)  
D. O(n)

**Correct Answer:** B (or A for specific structures)  
**Explanation:** Dynamic data structures (e.g., using persistent trees or bridges) support updates in polylog time.  
**Difficulty Level:** Hard

---

**Q27. Kirkpatrick–Seidel uses:**

A. Median finding and pruning to achieve deterministic O(n log h)  
B. Randomization  
C. FFT  
D. Hashing

**Correct Answer:** A  
**Explanation:** Deterministic prune-and-search partitions by medians for optimal output-sensitive bound.  
**Difficulty Level:** Hard

---

**Q28. The expected number of vertices on a random convex hull (n uniform points in a disk) is:**

A. Θ(n)  
B. Θ(log n)  
C. Θ(n^{1/3})  
D. Θ(n^{2/3})

**Correct Answer:** C  
**Explanation:** For uniform distribution in convex regions, E[h] ≈ Θ(n^{1/3}) or Θ(log n) depending on domain.  
**Difficulty Level:** Hard

---

**Q29. To compute the convex hull of the union of two convex hulls P and Q in O(n):**

A. Merge along tangent lines  
B. Re-sort all points  
C. Use quickhull  
D. Use brute force

**Correct Answer:** A  
**Explanation:** Find upper/lower common tangents and merge chains in linear time.  
**Difficulty Level:** Hard

---

**Q30. For n points in d dimensions, general convex hull algorithms run in:**

A. O(n^{⌊d/2⌋})  
B. O(n log n)  
C. O(n^d)  
D. O(n)

**Correct Answer:** A  
**Explanation:** Optimal algorithms achieve O(n log n + n^{⌊d/2⌋}) for output-sensitive or O(n^{⌊d/2⌋}) in worst case.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 16 - Matrix Multiplication](Chapter_16_Matrix_Multiplication.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 18 - Searching Algorithms](Chapter_18_Searching_Algorithms.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
