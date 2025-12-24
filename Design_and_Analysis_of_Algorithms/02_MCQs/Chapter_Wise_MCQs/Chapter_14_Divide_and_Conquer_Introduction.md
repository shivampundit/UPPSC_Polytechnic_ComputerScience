# Chapter 14: Divide and Conquer Introduction - MCQs

## Level 1: Basic / Conceptual

**Q1. Divide and Conquer paradigm consists of:**

A. Only dividing problems  
B. Divide, Conquer, Combine  
C. Sequential processing  
D. Random approach

**Correct Answer:** B  
**Explanation:**  
Divide and Conquer has three steps: (1) Divide problem into smaller subproblems, (2) Conquer by solving subproblems recursively, (3) Combine solutions to solve original problem.  
**Difficulty Level:** Easy

---

**Q2. Which is a Divide and Conquer algorithm?**

A. Bubble Sort  
B. Merge Sort  
C. Selection Sort  
D. Insertion Sort

**Correct Answer:** B  
**Explanation:**  
Merge Sort divides array in half, recursively sorts each half, then merges sorted halves. Classic Divide and Conquer. Bubble/Selection/Insertion sorts don't use this paradigm.  
**Difficulty Level:** Easy

---

**Q3. Recurrence relation for Merge Sort is:**

A. T(n) = T(n-1) + O(1)  
B. T(n) = 2T(n/2) + O(n)  
C. T(n) = T(n/2) + O(n)  
D. T(n) = nT(n-1) + O(1)

**Correct Answer:** B  
**Explanation:**  
Merge Sort divides array into 2 halves (2T(n/2)), then merges in O(n) time. Recurrence: T(n) = 2T(n/2) + cn. Solves to O(n log n) by Master Theorem.  
**Difficulty Level:** Easy

---

**Q4. Master Theorem applies to recurrences of form:**

A. T(n) = aT(n/b) + f(n)  
B. T(n) = T(n-1) + f(n)  
C. T(n) = T(n) + 1  
D. Any recurrence

**Correct Answer:** A  
**Explanation:**  
Master Theorem solves recurrences T(n) = aT(n/b) + f(n) where a ≥ 1, b > 1. Doesn't apply to subtract-and-conquer (T(n-k)) or other forms.  
**Difficulty Level:** Easy

---

**Q5. The "divide" step in Divide and Conquer typically takes:**

A. O(n²) time  
B. O(1) or O(log n) time  
C. O(n log n) time  
D. Exponential time

**Correct Answer:** B  
**Explanation:**  
Dividing is usually simple: split array at midpoint O(1), or binary split O(log n). Complex work happens in conquer (recursion) and combine steps.  
**Difficulty Level:** Easy

---

**Q6. Binary Search uses Divide and Conquer by:**

A. Not dividing  
B. Dividing search space in half  
C. Dividing into n parts  
D. Random division

**Correct Answer:** B  
**Explanation:**  
Binary Search divides search space in half each comparison. Recurrence: T(n) = T(n/2) + O(1) = O(log n). Classic one-sided divide and conquer (only recurse on one half).  
**Difficulty Level:** Easy

---

**Q7. Which is NOT a characteristic of Divide and Conquer?**

A. Recursive structure  
B. Problem decomposition  
C. Always iterative  
D. Subproblem independence

**Correct Answer:** C  
**Explanation:**  
Divide and Conquer is inherently recursive. Subproblems solved independently, solutions combined. Iterative approaches (like bottom-up DP) are different paradigm.  
**Difficulty Level:** Easy

---

**Q8. QuickSort's average-case time complexity is:**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(log n)

**Correct Answer:** B  
**Explanation:**  
QuickSort (randomized) average: O(n log n). Partition: O(n), divides into roughly equal parts. Recurrence: T(n) ≈ 2T(n/2) + n. Worst case (bad pivots): O(n²).  
**Difficulty Level:** Easy

---

**Q9. Strassen's Algorithm is used for:**

A. Sorting  
B. Searching  
C. Matrix Multiplication  
D. Graph Traversal

**Correct Answer:** C  
**Explanation:**  
Strassen's Algorithm multiplies n×n matrices in O(n^2.807) using Divide and Conquer (7 recursive multiplications instead of 8). Beats naive O(n³).  
**Difficulty Level:** Easy

---

**Q10. Master Theorem Case 1 applies when:**

A. f(n) = O(n^c) where c < log_b a  
B. f(n) = Θ(n^(log_b a))  
C. f(n) = Ω(n^c) where c > log_b a  
D. Never

**Correct Answer:** A  
**Explanation:**  
Case 1: f(n) polynomially smaller than n^(log_b a). Then T(n) = Θ(n^(log_b a)). Example: T(n) = 2T(n/2) + O(1), c=0 < log_2(2)=1, so T(n) = Θ(n).  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Solve using Master Theorem: T(n) = 4T(n/2) + n**

A. Θ(n)  
B. Θ(n log n)  
C. Θ(n²)  
D. Θ(n³)

**Correct Answer:** C  
**Explanation:**  
a=4, b=2, f(n)=n. Compare f(n) with n^(log_2 4) = n². Since n = O(n^(2-ε)) for ε<1 (Case 1), T(n) = Θ(n²).  
**Difficulty Level:** Medium

---

**Q12. Why doesn't Master Theorem apply to T(n) = 2T(n/2) + n log n?**

A. It does apply (Case 2)  
B. f(n) = n log n doesn't match any case exactly  
C. a=2, b=2, so it applies  
D. Need extended version

**Correct Answer:** D  
**Explanation:**  
n^(log_b a) = n. f(n) = n log n is larger than n by log factor, but not polynomially larger (Case 3 needs n^(1+ε)). Extended Master Theorem: T(n) = Θ(n log² n).  
**Difficulty Level:** Medium

---

**Q13. Recurrence T(n) = T(n/3) + T(2n/3) + n solves to:**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. Can't use Master Theorem

**Correct Answer:** B  
**Explanation:**  
Uneven split (1/3 and 2/3). Use recursion tree: each level sums to n, depth is log_{3/2}(n). Total: O(n log n). Can't use standard Master Theorem (different subproblem sizes).  
**Difficulty Level:** Medium

---

**Q14. Karatsuba's algorithm for multiplying n-digit numbers:**

A. O(n²)  
B. O(n^(log_2 3)) ≈ O(n^1.585)  
C. O(n log n)  
D. O(n)

**Correct Answer:** B  
**Explanation:**  
Karatsuba uses 3 recursive multiplications (instead of 4) on n/2-digit numbers. T(n) = 3T(n/2) + O(n). Master Theorem Case 1: T(n) = Θ(n^(log_2 3)) ≈ Θ(n^1.585).  
**Difficulty Level:** Medium

---

**Q15. When dividing doesn't reduce problem size proportionally:**

A. Divide and Conquer fails  
B. Use Decrease and Conquer  
C. Still works but different analysis  
D. Switch to Dynamic Programming

**Correct Answer:** C  
**Explanation:**  
Unbalanced divisions (like QuickSort with bad pivots) still work but affect complexity. Best to ensure balanced divisions. Extreme: T(n) = T(n-1) + n degrades to O(n²).  
**Difficulty Level:** Medium

---

**Q16. Substitution method for solving recurrences:**

A. Guess solution, prove by induction  
B. Build recursion tree  
C. Apply formula directly  
D. Random trial

**Correct Answer:** A  
**Explanation:**  
Substitution: (1) Guess T(n) = O(f(n)), (2) Prove by induction using recurrence. Example: Guess T(n) = O(n log n) for Merge Sort, verify T(n) ≤ cn log n.  
**Difficulty Level:** Medium

---

**Q17. Recursion tree method:**

A. Draw tree, sum levels  
B. Guess solution  
C. Apply formula  
D. Iterate manually

**Correct Answer:** A  
**Explanation:**  
Draw tree: root is T(n), children are subproblems. Each level: number of nodes, cost per node. Sum all levels = total cost. Gives intuition before formal proof.  
**Difficulty Level:** Medium

---

**Q18. Maximum subarray problem (Divide and Conquer) complexity:**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(log n)

**Correct Answer:** B  
**Explanation:**  
Divide array, find max subarray in left, right, and crossing middle. Recurrence: T(n) = 2T(n/2) + O(n) (linear time to find crossing max). T(n) = O(n log n). Kadane's algorithm is O(n) but not Divide and Conquer.  
**Difficulty Level:** Medium

---

**Q19. Divide and Conquer vs Dynamic Programming:**

A. D&C: independent subproblems  
B. DP: overlapping subproblems  
C. D&C usually top-down, DP bottom-up  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
D&C: subproblems independent, solve separately, combine. DP: subproblems overlap, store results, reuse (memoization or tabulation). Example: Merge Sort (D&C) vs Fibonacci (DP).  
**Difficulty Level:** Medium

---

**Q20. Closest pair of points (Divide and Conquer) complexity:**

A. O(n log n)  
B. O(n²)  
C. O(n log² n)  
D. O(n³)

**Correct Answer:** A  
**Explanation:**  
Divide points by x-coordinate, find closest in each half, check strip near dividing line. With clever strip checking: O(n) per level, log n levels = O(n log n). Brute force: O(n²).  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Problem Solving

**Q21. Prove Master Theorem Case 2: If f(n) = Θ(n^(log_b a)), then T(n) = Θ(n^(log_b a) log n)**

A. Use recursion tree with log n levels  
B. Each level contributes Θ(n^(log_b a))  
C. Sum = log n · Θ(n^(log_b a))  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Recursion tree: depth = log_b n levels. At level i: a^i subproblems of size n/b^i, each costs f(n/b^i). If f(n) = Θ(n^c) where c = log_b a, each level sums to Θ(n^c). Total: Θ(n^c log n).  
**Difficulty Level:** Hard

---

**Q22. Akra-Bazzi method generalizes Master Theorem for:**

A. Variable subproblem sizes  
B. Different number of subproblems  
C. T(n) = Σ a_i T(n/b_i) + f(n)  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Akra-Bazzi handles T(n) = Σ a_i T(n/b_i) + f(n) with different a_i, b_i. Finds p where Σ a_i/b_i^p = 1, then T(n) = Θ(n^p(1 + ∫ f(u)/u^(p+1) du)). More general than Master Theorem.  
**Difficulty Level:** Hard

---

**Q23. Why is naive matrix multiplication O(n³) but Strassen is O(n^2.807)?**

A. Naive: 8 multiplications, Strassen: 7  
B. Reduces recurrence from T(n)=8T(n/2)+O(n²) to 7T(n/2)+O(n²)  
C. log_2 7 ≈ 2.807 vs log_2 8 = 3  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Naive divides into 2×2 blocks, 8 multiplications: T(n) = 8T(n/2) + O(n²), Case 1 gives T(n) = Θ(n³). Strassen uses 7 multiplications via clever formula: T(n) = 7T(n/2) + O(n²) = Θ(n^(log_2 7)).  
**Difficulty Level:** Hard

---

**Q24. Median-of-medians in linear-time selection uses Divide and Conquer how?**

A. Divide into groups of 5  
B. Find median recursively  
C. Partition around median-of-medians  
D. All of the above guarantees O(n)

**Correct Answer:** D  
**Explanation:**  
Algorithm: (1) Divide n elements into groups of 5. (2) Find median of each group. (3) Recursively find median-of-medians M. (4) Partition around M (eliminates ≥30%). Recurrence: T(n) ≤ T(n/5) + T(7n/10) + O(n) = O(n).  
**Difficulty Level:** Hard

---

**Q25. Recurrence with floor/ceiling: T(n) = T(⌊n/2⌋) + T(⌈n/2⌉) + n**

A. Still O(n log n)  
B. Changes asymptotic complexity  
C. Need induction to prove  
D. Both A and C

**Correct Answer:** D  
**Explanation:**  
Floor/ceiling doesn't change asymptotics but complicates proof. Prove by strong induction: assume T(k) ≤ ck log k for k < n, show T(n) ≤ cn log n. Careful with base cases and constants.  
**Difficulty Level:** Hard

---

**Q26. Parallelizing Divide and Conquer:**

A. Solve subproblems in parallel  
B. Work: same as sequential  
C. Span (critical path): usually O(log n)  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Parallel D&C: independent subproblems solved simultaneously. Work W(n) unchanged. Span S(n) = max(spans of subproblems) + combine time, often O(log n). Parallelism = W(n)/S(n). Example: Merge Sort span O(log² n).  
**Difficulty Level:** Hard

---

**Q27. Cache-oblivious algorithms via Divide and Conquer:**

A. No knowledge of cache size  
B. Optimal for all cache levels  
C. Recursive division improves locality  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Cache-oblivious: optimal without knowing cache parameters. D&C naturally adapts: when subproblems fit in cache, high reuse. Example: Cache-oblivious matrix transpose via recursive subdivision, optimal I/O complexity.  
**Difficulty Level:** Hard

---

**Q28. Why can't we use Divide and Conquer for shortest path in general graphs?**

A. Subproblems not independent  
B. Dividing graph destroys shortest path structure  
C. Need to consider edges between partitions  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Graph division creates edges between parts. Shortest path may go through multiple partitions. Subproblems aren't independent - need information from other parts. DP (Floyd-Warshall) or Greedy (Dijkstra) better suited.  
**Difficulty Level:** Hard

---

**Q29. Advanced: Recurrence T(n) = √n · T(√n) + n**

A. Change variables: S(m) = T(2^m)  
B. Get S(m) = S(m/2) + 2^m  
C. Solve to S(m) = O(2^m m) = O(n log log n)  
D. All of the above technique works

**Correct Answer:** D  
**Explanation:**  
Complex recurrence, change variables: let n = 2^m, T(2^m) = S(m). Then T(√n) = S(m/2). Substituting: S(m) = √2^m · S(m/2) + 2^m. Simplify and solve. Technique: variable substitution for non-standard recurrences.  
**Difficulty Level:** Hard

---

**Q30. Tradeoff: Divide and Conquer vs Iterative for small n:**

A. Recursion overhead  
B. Cache behavior  
C. Hybrid: D&C for large n, iteration for small n  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Recursion has overhead (function calls, stack). For small n, iterative often faster. Practical: use D&C for n > threshold (e.g., 10-50), switch to insertion sort for small subarrays. Merge Sort, QuickSort implementations use this hybrid approach.  
**Difficulty Level:** Hard

---

## 📝 Navigation

[← Previous: Chapter 13](Chapter_13_Skip_List.md) | [Next: Chapter 15 →](Chapter_15_Sorting_Algorithms.md)

[🏠 Back to MCQs Home](../README.md) | [📚 Back to Main](../../README.md)
