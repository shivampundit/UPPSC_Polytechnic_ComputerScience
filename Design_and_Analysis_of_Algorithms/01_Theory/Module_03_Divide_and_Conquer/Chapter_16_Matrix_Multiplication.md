# Chapter 16: Matrix Multiplication

## 1. Chapter Objective
Learn classical and fast matrix multiplication algorithms, analyze their complexities (including Strassen’s), and understand practical considerations like cache-friendly blocking and sparsity.

## 2. Syllabus Coverage
* Topic: Matrix Multiplication  
* Module: 03 (Divide and Conquer)

## 3. Conceptual Introduction
Matrix multiplication underpins linear algebra computations across graphics, ML, scientific computing, and systems. Algorithmic choices impact performance dramatically at scale.

* Big Picture: Classical O(n³) is simple and robust; Strassen reduces arithmetic at the cost of complexity and numerical stability; modern libraries optimize memory hierarchy.

## 4. Core Theory Explanation

### A. Classical (Naive) Algorithm
For C = A·B with A, B, C ∈ ℝ^{n×n}:

Definition: c_{i,j} = Σ_{k=1..n} a_{i,k}·b_{k,j}.

Complexity: 2n³ operations (≈ n³ multiplies + n³ adds) → Θ(n³).  
Space: Θ(n²) for output; in-place accumulation possible.

### B. Divide and Conquer (Block Multiplication)
Split matrices into 2×2 blocks when n is even, or recurse on padded sizes:

T(n) = 8·T(n/2) + Θ(n²) (8 block multiplications + additions) → Θ(n³).  
Improves locality when implemented with blocking.

### C. Strassen’s Algorithm (Fast MM)
Reduces 8 multiplications to 7 using clever linear combinations:

Compute 7 products (P1..P7) of sums/differences of submatrices; combine to form C.

Recurrence: T(n) = 7·T(n/2) + Θ(n²) → Θ(n^{log_2 7}) ≈ Θ(n^{2.807}).  
Trade-offs: higher constant factors, more additions, potential numerical stability concerns, and implementation complexity.

### D. Practical Optimizations
1. Blocking/tiling: choose block sizes to fit cache (L1/L2/L3) → fewer cache misses.  
2. Loop ordering: `i,k,j` or `i,j,k` patterns affect locality.  
3. SIMD/vectorization: use fused multiply-add (FMA) and BLAS libraries.  
4. Sparse MM: exploit sparsity with CSR/CSC formats; complexity depends on nonzeros (nnz).  
5. GPU acceleration: leverage cuBLAS; memory transfer and tiling dominate.

## 5. Definitions & Key Terminology
* BLAS: Basic Linear Algebra Subprograms (standardized kernels).  
* Blocking/Tiling: Reorganizing loops to compute on submatrices that fit into caches.  
* nnz: number of nonzero entries in sparse matrices.  
* Recursion threshold: base size where algorithm switches to classical MM.

## 6. Visual Learning (Descriptions)
* Block MM diagram: partition A, B into quadrants; compute submatrix products and sums to assemble C.  
* Strassen flow: show P1..P7 computation and recombination into C11, C12, C21, C22.

## 7. Properties and Analysis
1. Classical MM: robust, easy to implement, stable numerically.  
2. Strassen: fewer multiplications; beneficial for large n and exact arithmetic (e.g., integers), careful with floating points.  
3. Real-world performance: memory hierarchy often dominates; optimized Θ(n³) can beat naive Strassen at moderate sizes.

## 8. Worked Example (Strassen, Outline)
Given A, B partitioned into 2×2 blocks, compute intermediate matrices (P1..P7), then combine; analyze overhead and choose cutoff.

## 9. Lecturer Notes
* Emphasize cache-aware algorithms and practical library usage (BLAS).  
* Warn about precision issues with aggressive re-association.  
* Discuss when to prefer Strassen (very large n) vs classical (typical n).

## 10. Exam-Oriented Highlights
* Derive and solve T(n) = 7·T(n/2) + n² via Master Theorem.  
* Explain blocking and its impact on runtime despite Θ(n³).  
* Compare dense vs sparse multiplication complexities.

## 11. Practice Problems
1. Show how loop order affects cache performance for MM.  
2. Implement blocked MM and measure speedup vs naive.  
3. Solve recurrence for blocked MM (still Θ(n³)).  
4. Discuss conditions when Strassen outperforms classical MM.

## 12. Real-World Applications
* Graphics pipelines, ML (fully connected layers), scientific simulations.  
* High-performance computing libraries (MKL, OpenBLAS, cuBLAS).

## 13. Summary
Matrix multiplication algorithms trade arithmetic counts for memory locality and implementation complexity; understanding both theory and systems aspects is key.


---

## 📑 Navigation

⬅️ [Previous](../) | 🏠 [Home](../../README.md) | ➡️ [Next](../)
