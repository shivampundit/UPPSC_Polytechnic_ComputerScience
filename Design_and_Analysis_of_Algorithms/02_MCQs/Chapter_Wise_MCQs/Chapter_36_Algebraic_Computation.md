# Chapter 36: Algebraic Computation - MCQs

## Level 1: Basic / Conceptual

**Q1. Horner’s method evaluates a degree-n polynomial in:**

A. O(n²) multiplications  
B. O(n) multiplications and additions  
C. O(log n) multiplications  
D. O(1)

**Correct Answer:** B  
**Explanation:** Rewrites p(x)=a0 + x(a1 + x(a2 + ...)) for linear-time evaluation.  
**Difficulty Level:** Easy

---

**Q2. Euclidean algorithm for GCD(a,b) runs in:**

A. Exponential time  
B. O(log(min(a,b))) time  
C. O(a+b) time  
D. O(1)

**Correct Answer:** B  
**Explanation:** Number of steps bounded by logarithm of inputs (in value).  
**Difficulty Level:** Easy

---

**Q3. Fast exponentiation (binary exponentiation) computes a^n in:**

A. O(n) multiplications  
B. O(log n) multiplications  
C. O(n log n)  
D. O(1)

**Correct Answer:** B  ̦ 
**Explanation:** Square-and-multiply halves exponent each step.  
**Difficulty Level:** Easy

---

**Q4. Polynomial multiplication via FFT runs in:**

A. O(n²)  
B. O(n log n)  
C. O(log n)  
D. O(n)

**Correct Answer:** B  
**Explanation:** Convolution via FFT achieves near-linearithmic time.  
**Difficulty Level:** Easy

---

**Q5. Modular inverse of a modulo m (gcd(a,m)=1) is computed by:**

A. Trial division  
B. Extended Euclidean algorithm  
C. Sieve of Eratosthenes  
D. Newton’s method

**Correct Answer:** B  
**Explanation:** Extended GCD provides coefficients x,y with ax+my=gcd(a,m)=1 ⇒ ax≡1 (mod m).  
**Difficulty Level:** Easy

---

**Q6. Karatsuba multiplication improves integer multiplication to:**

A. O(n²)  
B. O(n^{log_2 3}) ≈ O(n^{1.585})  
C. O(n log n)  
D. O(1)

**Correct Answer:** B  
**Explanation:** Divide-and-conquer reduces multiplies from 4 to 3 per split.  
**Difficulty Level:** Easy

---

**Q7. Newton–Raphson can refine roots/polynomial inverses with:**

A. Linear convergence  
B. Quadratic convergence (under conditions)  
C. Cubic convergence  
D. No convergence

**Correct Answer:** B  
**Explanation:** Doubles digits of precision per iteration near solution.  
**Difficulty Level:** Easy

---

**Q8. The Chinese Remainder Theorem allows:**

A. Combining congruences with coprime moduli  
B. Factoring integers  
C. Primality testing  
D. Solving linear systems over reals

**Correct Answer:** A  
**Explanation:** Provides unique solution modulo product of moduli.  
**Difficulty Level:** Easy

---

**Q9. For prime p, Fermat’s little theorem states:**

A. a^{p-1} ≡ 1 (mod p) for a≠0  
B. a^p ≡ a (mod p)  
C. Both A and B  
D. None

**Correct Answer:** C  
**Explanation:** Both forms are standard equivalents used widely.  
**Difficulty Level:** Easy

---

**Q10. Evaluating polynomial at n-th roots of unity is core to:**

A. BFS  
B. FFT  
C. Dijkstra  
D. Kruskal

**Correct Answer:** B  
**Explanation:** FFT computes DFT efficiently using these evaluation points.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Complexity of extended Euclid (bit complexity) for k-bit integers is roughly:**

A. O(k)  
B. O(k²)  
C. O(k log k)  
D. O(1)

**Correct Answer:** B  
**Explanation:** Each step reduces size; bit operations cost yields near-quadratic bounds.  
**Difficulty Level:** Medium

---

**Q12. Multipoint polynomial evaluation can be done in:**

A. O(n²)  
B. O(n log² n) using divide-and-conquer with product/remainder tree  
C. O(n)  
D. O(log n)

**Correct Answer:** B  
**Explanation:** Build product tree of (x−x_i), compute remainders top-down.  
**Difficulty Level:** Medium

---

**Q13. Modular exponentiation a^b mod m using binary exponentiation takes:**

A. O(b) multiplications  
B. O(log b) modular multiplications  
C. O(1)  
D. O(√b)

**Correct Answer:** B  
**Explanation:** Repeated squaring over bits of b.  
**Difficulty Level:** Medium

---

**Q14. Miller–Rabin primality test is:**

A. Deterministic for all n  
B. A Monte Carlo test with small error probability  
C. A Las Vegas algorithm  
D. Exponential time

**Correct Answer:** B  
**Explanation:** Randomized compositeness test; can be made deterministic for bounded ranges.  
**Difficulty Level:** Medium

---

**Q15. Polynomial interpolation via Newton or Lagrange runs in:**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(1)

**Correct Answer:** C  
**Explanation:** Naive methods are quadratic; FFT-based methods can improve under special nodes.  
**Difficulty Level:** Medium

---

**Q16. Using NTT (Number Theoretic Transform) instead of FFT requires:**

A. Modulus m with primitive n-th root of unity  
B. Real arithmetic  
C. Complex doubles  
D. No special modulus

**Correct Answer:** A  
**Explanation:** NTT uses modular roots for integer-safe convolution.  
**Difficulty Level:** Medium

---

**Q17. Strassen’s algorithm for matrices runs in:**

A. O(n³)  
B. O(n^{log_2 7}) ≈ O(n^{2.807})  
C. O(n²)  
D. O(n^{1.585})

**Correct Answer:** B  
**Explanation:** Reduces 8 multiplies to 7 via block recursion.  
**Difficulty Level:** Medium

---

**Q18. The complexity of Karatsuba compared to FFT-based multiplication is:**

A. Worse asymptotically than FFT for very large n  
B. Better asymptotically than FFT  
C. Equal  
D. Constant-factor equivalent

**Correct Answer:** A  
**Explanation:** FFT-based methods have lower asymptotic exponents for huge n.  
**Difficulty Level:** Medium

---

**Q19. CRT speeds up RSA decryption by:**

A. Reducing modulo to two smaller primes and recombining  
B. Using floats  
C. Skipping exponentiation  
D. Setting e=1

**Correct Answer:** A  
**Explanation:** Work modulo p and q separately, then recombine via CRT.  
**Difficulty Level:** Medium

---

**Q20. Fast doubling method computes Fibonacci numbers in:**

A. O(n) additions  
B. O(log n) using recurrences  
C. O(1)  
D. O(n log n)

**Correct Answer:** B  
**Explanation:** Uses identities to halve problem size each step.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Prove correctness of Horner’s method by:**

A. Induction on polynomial degree  
B. Exchange argument  
C. Cut property  
D. Random test

**Correct Answer:** A  
**Explanation:** Show equivalence after expanding nested form.  
**Difficulty Level:** Hard

---

**Q22. Bit complexity of FFT with k-bit coefficients and size n is roughly:**

A. O(n log n · M(k)) where M(k) is k-bit multiplication cost  
B. O(n²)  
C. O(k)  
D. O(1)

**Correct Answer:** A  
**Explanation:** Arithmetic on k-bit integers dominates; use appropriate M(k).  
**Difficulty Level:** Hard

---

**Q23. Prove extended Euclid yields Bezout coefficients by:**

A. Back-substitution of remainders  
B. Greedy choice  
C. MST cut  
D. BFS

**Correct Answer:** A  
**Explanation:** Express each remainder as linear combination to reach gcd.  
**Difficulty Level:** Hard

---

**Q24. Show that NTT convolution is exact over integers if:**

A. Modulus and root support length ≥ n and no wrap-around occurs  
B. We use doubles  
C. We round aggressively  
D. We drop carries

**Correct Answer:** A  
**Explanation:** Proper modulus prevents aliasing; CRT can combine multiple moduli.  
**Difficulty Level:** Hard

---

**Q25. Given black-box polynomial evaluation, interpolation lower bound is:**

A. Ω(n)  
B. Ω(n log n)  
C. Ω(n²) in general fields  
D. Ω(1)

**Correct Answer:** C  
**Explanation:** Without structure, interpolation needs quadratic work.  
**Difficulty Level:** Hard

---

**Q26. To avoid numerical instability in FFT, one can:**

A. Use higher precision and iterative refinement or switch to NTT  
B. Use floats only  
C. Ignore rounding  
D. Reduce n

**Correct Answer:** A  
**Explanation:** Precision/NTT mitigates floating error accumulation.  
**Difficulty Level:** Hard

---

**Q27. Strassen’s is beneficial when:**

A. Very small n  
B. Moderate/large n where constant factors amortize  
C. Any n  
D. Only for sparse matrices

**Correct Answer:** B  
**Explanation:** Overhead makes it advantageous beyond a crossover size.  
**Difficulty Level:** Hard

---

**Q28. Schönhage–Strassen integer multiplication runs in approximately:**

A. O(n log n log log n)  
B. O(n²)  
C. O(n^{1.585})  
D. O(log n)

**Correct Answer:** A  
**Explanation:** Uses FFT over complex or modular rings for very large integers.  
**Difficulty Level:** Hard

---

**Q29. For polynomial division, the complexity with naive long division is:**

A. O(n)  
B. O(n²)  
C. O(n log n)  
D. O(1)

**Correct Answer:** B  
**Explanation:** Each step reduces degree but touches many coefficients.  
**Difficulty Level:** Hard

---

**Q30. Prove correctness of CRT reconstruction by:**

A. Showing the constructed solution satisfies each congruence and is unique mod product  
B. Greedy check  
C. BFS  
D. Random samples

**Correct Answer:** A  
**Explanation:** Follows from pairwise coprimeness and isomorphism Z_m×Z_n ≅ Z_{mn}.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 35 - Sum of Subsets](Chapter_35_Sum_of_Subsets.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 37 - FFT](Chapter_37_Fast_Fourier_Transform.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
