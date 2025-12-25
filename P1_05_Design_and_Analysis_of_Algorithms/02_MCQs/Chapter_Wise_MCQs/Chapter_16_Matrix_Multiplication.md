# Chapter 16: Matrix Multiplication - MCQs

## Level 1: Basic / Conceptual

**Q1. The naive matrix multiplication of two n×n matrices runs in:**

A. O(n^2)  
B. O(n^3)  
C. O(n^2 log n)  
D. O(n^{2.5})

**Correct Answer:** B  
**Explanation:** Triple nested loops compute each of n^2 outputs with n multiplications and additions.  
**Difficulty Level:** Easy

---

**Q2. Strassen’s algorithm reduces matrix multiplication to:**

A. 8 multiplications of half-size matrices  
B. 7 multiplications of half-size matrices  
C. 6 multiplications of half-size matrices  
D. 5 multiplications of half-size matrices

**Correct Answer:** B  
**Explanation:** Strassen uses 7 multiplications and additional additions to achieve O(n^{log2 7}) ≈ O(n^{2.807}).  
**Difficulty Level:** Easy

---

**Q3. The asymptotic exponent ω of matrix multiplication is currently known to be:**

A. Exactly 2  
B. < 2.5  
C. < 2.373  
D. 3

**Correct Answer:** C  
**Explanation:** State-of-the-art algorithms achieve ω below 2.373; exact optimal value remains unknown.  
**Difficulty Level:** Easy

---

**Q4. Matrix-chain multiplication problem asks to:**

A. Multiply matrices faster with Strassen  
B. Find the optimal parenthesization minimizing scalar multiplications  
C. Find the inverse of a matrix  
D. Reduce a matrix to row-echelon form

**Correct Answer:** B  
**Explanation:** Given dimensions, choose multiplication order to minimize total arithmetic operations.  
**Difficulty Level:** Easy

---

**Q5. The DP for matrix-chain multiplication runs in time:**

A. O(n^2)  
B. O(n^3)  
C. O(n log n)  
D. O(n^4)

**Correct Answer:** B  
**Explanation:** Standard DP fills an n×n table and considers O(n) splits for each interval.  
**Difficulty Level:** Easy

---

**Q6. In block matrix multiplication, blocking primarily improves:**

A. Arithmetic count  
B. Cache locality  
C. Numerical stability  
D. Parallel correctness

**Correct Answer:** B  
**Explanation:** Blocking increases temporal/spatial locality by operating on subblocks fitting caches.  
**Difficulty Level:** Easy

---

**Q7. Multiplying an n×k by k×m matrix using the naive algorithm requires:**

A. Θ(nkm) operations  
B. Θ(nk + km) operations  
C. Θ(n+m+k) operations  
D. Θ(nk log m) operations

**Correct Answer:** A  
**Explanation:** Each of n×m outputs requires a dot product of length k.  
**Difficulty Level:** Easy

---

**Q8. Sparse matrix multiplication is efficient when:**

A. Matrices have many zeros and are stored in CSR/COO formats  
B. Matrices are dense  
C. Using only recursion  
D. Using only GPUs

**Correct Answer:** A  
**Explanation:** Exploiting sparsity avoids operations on zeros and reduces memory traffic.  
**Difficulty Level:** Easy

---

**Q9. In Strassen’s algorithm the recurrence is:**

A. T(n) = 8T(n/2) + O(n^2)  
B. T(n) = 7T(n/2) + O(n^2)  
C. T(n) = 7T(n/2) + O(n^3)  
D. T(n) = 6T(n/2) + O(n^2)

**Correct Answer:** B  
**Explanation:** Seven multiplications of half-size matrices plus additions of O(n^2).  
**Difficulty Level:** Easy

---

**Q10. In practice, Strassen is used:**

+A. For small matrices only  
+B. For all matrix sizes  
+C. With a crossover: naive for small sizes, Strassen for larger  
+D. Never

**Correct Answer:** C  
**Explanation:** Due to overhead and numerical concerns, a hybrid with size-based crossover is common.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. The number of parenthesizations of a chain of n matrices equals:**

A. Fibonacci(n)  
B. Catalan(n−1)  
C. n!  
D. 2^n

**Correct Answer:** B  
**Explanation:** Count of full binary trees with n leaves equals the (n−1)th Catalan number.  
**Difficulty Level:** Medium

---

**Q12. For rectangular multiplication (n×n by n×m with m≫n), a better approach is often:**

A. Convert to square padding  
B. Use cache-blocked GEMM kernels optimized for aspect ratio  
C. Use FFT-based convolution  
D. Use Gaussian elimination

**Correct Answer:** B  
**Explanation:** Optimized BLAS (GEMM) kernels adapt tile sizes to dimension ratios for throughput.  
**Difficulty Level:** Medium

---

**Q13. Multiplying many small matrices efficiently is best done by:**

A. Running Strassen for each  
B. Batching and using vectorized kernels  
C. One big block multiplication  
D. Using linked lists

**Correct Answer:** B  
**Explanation:** Batched GEMM exploits SIMD and reduces overheads on small fixed-size matrices.  
**Difficulty Level:** Medium

---

**Q14. In matrix-chain DP, the cost of multiplying A_i..A_k and A_{k+1}..A_j adds:**

+A. p_{i−1} p_k p_j  
+B. p_i p_k p_j  
+C. p_{i−1} p_{k−1} p_j  
+D. p_{i} p_{k+1} p_{j}

**Correct Answer:** A  
**Explanation:** Multiplication cost depends on dimensions (p_{i−1}×p_k)·(p_k×p_j) = p_{i−1} p_k p_j.  
**Difficulty Level:** Medium

---

**Q15. Numerical stability: Strassen’s algorithm is generally:**

+A. More stable than classical  
+B. Less stable or comparable; careful implementations needed  
+C. Always unstable  
+D. Exactly the same

**Correct Answer:** B  
**Explanation:** Additional additions/subtractions may amplify rounding errors; blocked classical often preferred.  
**Difficulty Level:** Medium

---

**Q16. In sparse matrix × dense matrix (SpMM), complexity is roughly:**

A. O(n^3)  
B. O(nnz) where nnz is nonzeros of sparse matrix times output dimension  
C. O(n^2)  
D. O(n log n)

**Correct Answer:** B  
**Explanation:** Work scales with nonzero entries; each contributes to a row of the dense result.  
**Difficulty Level:** Medium

---

**Q17. A key optimization for cache in classical multiplication is:**

A. Row-major only  
B. Loop tiling/blocking  
C. Pointer arithmetic removal  
D. Using recursion only

**Correct Answer:** B  
**Explanation:** Tiling improves data reuse in caches across inner loops.  
**Difficulty Level:** Medium

---

**Q18. GPU matrix multiplication performance is driven by:**

A. Branch prediction  
B. High arithmetic intensity and shared memory tiling  
C. Linked lists  
D. Recursion depth

**Correct Answer:** B  
**Explanation:** Maximizing FLOPs/byte with tiling and coalesced memory accesses is critical on GPUs.  
**Difficulty Level:** Medium

---

**Q19. The classical algorithm’s arithmetic count for n×n multiply is:**

A. ~n^2 multiplications and additions  
B. ~n^3 multiplications and ~n^3 additions  
C. ~n^3 multiplications and ~n^2 additions  
D. ~n^2 multiplications and ~n^3 additions

**Correct Answer:** B  
**Explanation:** Each entry requires n multiplications and n−1 additions; totals are Θ(n^3).  
**Difficulty Level:** Medium

---

**Q20. For chain multiplication, optimal split decisions are stored in:**

A. A predecessor list  
B. A separate split table (s[i][j])  
C. The diagonal of cost table  
D. A queue

**Correct Answer:** B  
**Explanation:** The s-table records k that achieves the minimum for interval [i..j].  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Using Master Theorem, T(n)=7T(n/2)+O(n^2) solves to:**

A. Θ(n^2)  
B. Θ(n^{log2 7})  
C. Θ(n^3)  
D. Θ(n^2 log n)

**Correct Answer:** B  
**Explanation:** a=7, b=2, f(n)=n^2; compare n^{log_b a} with f(n).  
**Difficulty Level:** Hard

---

**Q22. If we use Strassen recursively until base size b, total work is roughly:**

A. Θ(n^3/b)  
B. Θ(n^{log2 7}) + lower-order terms depending on b  
C. Θ(n^2 b)  
D. Θ(n^3 log b)

**Correct Answer:** B  
**Explanation:** Hybrid schemes switch to classical at small b; leading exponent remains log2 7.  
**Difficulty Level:** Hard

---

**Q23. The matrix-chain DP recurrences are:**

A. m[i][j] = min_k m[i][k]+m[k+1][j]  
B. m[i][j] = min_k m[i][k]+m[k+1][j] + p_{i−1}p_k p_j  
C. m[i][j] = max_k m[i][k]+m[k+1][j]  
D. m[i][j] = p_i p_j

**Correct Answer:** B  
**Explanation:** Costs include subproblem costs plus scalar multiplications at the split.  
**Difficulty Level:** Hard

---

**Q24. Fast matrix multiplication algorithms beyond Strassen (e.g., Coppersmith–Winograd) are:**

A. Always faster in practice  
B. Primarily of theoretical interest due to huge constants  
C. Unstable and unusable  
D. Only for sparse matrices

**Correct Answer:** B  
**Explanation:** Enormous hidden constants and complexity make them impractical for most sizes.  
**Difficulty Level:** Hard

---

**Q25. Complexity of multiplying two sparse matrices (A,B) producing C=AB is typically:**

A. Θ(n^3) regardless of sparsity  
B. Θ(nnz(A)·n + nnz(B)·n)  
C. Output-sensitive, about O(nnz(C) + overhead for intersections)  
D. Θ(nnz(A)+nnz(B))

**Correct Answer:** C  
**Explanation:** Work depends on structure and intersection of nonzero patterns; algorithms are output-sensitive.  
**Difficulty Level:** Hard

---

**Q26. Optimizing chain multiplication order using Knuth optimization is:**

A. Applicable  
B. Not applicable (quadrangle inequality often fails)  
C. Always applicable  
D. Replaces DP with greedy

**Correct Answer:** B  
**Explanation:** Matrix-chain does not generally satisfy monotone quadrangle inequality needed for Knuth optimization.  
**Difficulty Level:** Hard

---

**Q27. Communication-avoiding algorithms aim to minimize:**

A. Arithmetic operations only  
B. Data movement between memory hierarchies  
C. Use of SIMD  
D. Number of threads

**Correct Answer:** B  
**Explanation:** Performance is often bounded by bandwidth/latency; reducing I/O can dominate gains.  
**Difficulty Level:** Hard

---

**Q28. For parallel distributed multiplication (Cannon/SUMMA), scalability depends on:**

A. Strong scaling only  
B. Load balance and communication pattern (broadcast/shift)  
C. Pivoting  
D. Recursion depth

**Correct Answer:** B  
**Explanation:** Algorithms partition matrices and orchestrate communication to balance compute and bandwidth.  
**Difficulty Level:** Hard

---

**Q29. Mixed-precision GEMM (e.g., FP16 inputs, FP32 accumulate) is used to:**

A. Save memory with no speed benefit  
B. Improve throughput with acceptable accuracy  
C. Reduce accuracy intentionally  
D. Avoid caching

**Correct Answer:** B  
**Explanation:** Lower-precision units (Tensor Cores) offer higher FLOPs; accumulation mitigates error.  
**Difficulty Level:** Hard

---

**Q30. The principal reason naive triple-loop code is slow on modern CPUs is:**

A. Too many multiplications  
B. Memory bandwidth and cache-unfriendly access patterns  
C. Branch mispredictions  
D. Lack of recursion

**Correct Answer:** B  
**Explanation:** Performance is limited by memory hierarchy; blocking/tiling and vectorization are crucial.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 15 - Sorting Algorithms](Chapter_15_Sorting_Algorithms.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 17 - Convex Hull](Chapter_17_Convex_Hull.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
