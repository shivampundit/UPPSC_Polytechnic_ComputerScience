# Chapter 05: Growth of Functions - MCQs

## Level 1: Basic / Conceptual

**Q1. Big O notation describes:**

A. Exact number of operations  
B. Upper bound on growth rate  
C. Lower bound on growth rate  
D. Average case only

**Correct Answer:** B  
**Explanation:**  
Big O (O) notation provides an asymptotic upper bound on the growth rate of a function. It describes the worst-case scenario, showing that f(n) grows no faster than some constant times g(n) for sufficiently large n.  
**Difficulty Level:** Easy

---

**Q2. Which of the following is the tightest upper bound for f(n) = 3n² + 5n + 2?**

A. O(n)  
B. O(n²)  
C. O(n³)  
D. O(2ⁿ)

**Correct Answer:** B  
**Explanation:**  
The highest degree term is n², so the tightest upper bound is O(n²). While O(n³) and O(2ⁿ) are also technically correct upper bounds, O(n²) is the tightest (most precise).  
**Difficulty Level:** Easy

---

**Q3. Big Omega (Ω) notation represents:**

A. Upper bound  
B. Lower bound  
C. Exact bound  
D. Average bound

**Correct Answer:** B  
**Explanation:**  
Big Omega (Ω) provides an asymptotic lower bound, indicating that a function grows at least as fast as another function. It describes the best-case scenario.  
**Difficulty Level:** Easy

---

**Q4. Big Theta (Θ) notation indicates:**

A. Only upper bound  
B. Only lower bound  
C. Tight bound (both upper and lower)  
D. No specific bound

**Correct Answer:** C  
**Explanation:**  
Big Theta (Θ) provides a tight bound, meaning the function is bounded both above and below by the same function (up to constant factors). If f(n) = Θ(g(n)), then f(n) = O(g(n)) and f(n) = Ω(g(n)).  
**Difficulty Level:** Easy

---

**Q5. In the growth order, which is slowest?**

A. O(n!)  
B. O(2ⁿ)  
C. O(n²)  
D. O(log n)

**Correct Answer:** D  
**Explanation:**  
Growth order from slowest to fastest: O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!). Logarithmic growth is very slow.  
**Difficulty Level:** Easy

---

**Q6. If f(n) = O(g(n)) and g(n) = O(h(n)), then:**

A. f(n) = O(h(n))  
B. f(n) = Ω(h(n))  
C. h(n) = O(f(n))  
D. No relationship exists

**Correct Answer:** A  
**Explanation:**  
This demonstrates the transitivity property of Big O notation. If f grows no faster than g, and g grows no faster than h, then f grows no faster than h.  
**Difficulty Level:** Easy

---

**Q7. Which statement about asymptotic notation is FALSE?**

A. Constants are dropped  
B. Lower-order terms are dropped  
C. Base of logarithm matters  
D. Focus is on large n

**Correct Answer:** C  
**Explanation:**  
In asymptotic analysis, the base of logarithm doesn't matter because log_a(n) = log_b(n) / log_b(a), differing only by a constant factor which we drop. So log₂n and log₁₀n are both O(log n).  
**Difficulty Level:** Easy

---

**Q8. Little o notation (o) means:**

A. Upper bound (not tight)  
B. Lower bound (not tight)  
C. Tight bound  
D. Exact bound

**Correct Answer:** A  
**Explanation:**  
Little o (o) notation denotes a strict upper bound - f(n) grows strictly slower than g(n). Unlike Big O, it excludes the case where they grow at the same rate. For example, n = o(n²) but n ≠ o(n).  
**Difficulty Level:** Easy

---

**Q9. For f(n) = 5n³ + 2n² + 7, which is TRUE?**

A. f(n) = O(n²)  
B. f(n) = Θ(n³)  
C. f(n) = Ω(n⁴)  
D. f(n) = o(n³)

**Correct Answer:** B  
**Explanation:**  
The dominant term is 5n³, so f(n) grows at the same rate as n³. This makes it Θ(n³), which means it's both O(n³) and Ω(n³). Option A is wrong (n² is too small), C is wrong (n⁴ is too large), D is wrong (little o means strictly slower).  
**Difficulty Level:** Easy

---

**Q10. If an algorithm takes 2n² + 3n time, its asymptotic complexity is:**

A. Θ(n)  
B. Θ(n²)  
C. Θ(n³)  
D. Θ(2n)

**Correct Answer:** B  
**Explanation:**  
We drop constants (the 2 in 2n²) and lower-order terms (3n). The dominant term is n², so the asymptotic complexity is Θ(n²).  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Prove or disprove: 2n² + n = Θ(n²)**

A. True, because n² is dominant  
B. False, because of the +n term  
C. True, only for small n  
D. False, it's Θ(n)

**Correct Answer:** A  
**Explanation:**  
To prove Θ(n²): Need to find c₁, c₂, n₀ such that c₁n² ≤ 2n² + n ≤ c₂n² for n ≥ n₀. For n ≥ 1: 2n² ≤ 2n² + n ≤ 3n². So c₁ = 2, c₂ = 3, n₀ = 1 works. Therefore, 2n² + n = Θ(n²).  
**Difficulty Level:** Medium

---

**Q12. Which function grows faster: n^(log n) or (log n)^n?**

A. n^(log n)  
B. (log n)^n  
C. Both grow at same rate  
D. Cannot be determined

**Correct Answer:** A  
**Explanation:**  
n^(log n) = 2^((log n)·(log n)) = 2^((log n)²). This grows very fast, faster than polynomial but slower than exponential. For large n, n^(log n) dominates (log n)^n.  
**Difficulty Level:** Medium

---

**Q13. If T(n) = 2T(n/2) + n, then T(n) is:**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(log n)

**Correct Answer:** B  
**Explanation:**  
Using Master Theorem: a=2, b=2, f(n)=n. n^(log₂2) = n. Since f(n) = Θ(n), we're in Case 2, so T(n) = Θ(n log n). This is the complexity of Merge Sort.  
**Difficulty Level:** Medium

---

**Q14. The sum 1 + 2 + 3 + ... + n is:**

A. Θ(n)  
B. Θ(n log n)  
C. Θ(n²)  
D. Θ(2ⁿ)

**Correct Answer:** C  
**Explanation:**  
Sum = n(n+1)/2 = (n² + n)/2. Dropping constants and lower-order terms: Θ(n²). This is why nested loops with dependent bounds often have quadratic complexity.  
**Difficulty Level:** Medium

---

**Q15. For algorithms A with O(n²) and B with O(n log n), which is better for large n?**

A. Algorithm A  
B. Algorithm B  
C. Both same  
D. Depends on constants

**Correct Answer:** B  
**Explanation:**  
For sufficiently large n, n log n < n², so Algorithm B is better asymptotically. However, for small n or when constants matter significantly, A might be faster in practice. Asymptotic notation ignores constants.  
**Difficulty Level:** Medium

---

**Q16. Which satisfies f(n) + g(n) = Θ(max(f(n), g(n)))?**

A. Always true  
B. Only if f(n) = g(n)  
C. Never true  
D. Only for polynomials

**Correct Answer:** A  
**Explanation:**  
The sum of two functions is asymptotically dominated by the faster-growing one. For example, n² + n = Θ(n²), and n³ + n² = Θ(n³). The max function captures the dominant term.  
**Difficulty Level:** Medium

---

**Q17. If f(n) = O(g(n)), then log(f(n)) is:**

A. O(log(g(n)))  
B. Ω(log(g(n)))  
C. Θ(log(g(n)))  
D. Cannot be determined

**Correct Answer:** A  
**Explanation:**  
If f(n) ≤ c·g(n) for n ≥ n₀, then log(f(n)) ≤ log(c) + log(g(n)) ≤ 2log(g(n)) for large n (since log(c) is constant). Thus log(f(n)) = O(log(g(n))).  
**Difficulty Level:** Medium

---

**Q18. The complexity of T(n) = T(n-1) + n is:**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(2ⁿ)

**Correct Answer:** C  
**Explanation:**  
Expanding: T(n) = T(n-1) + n = T(n-2) + (n-1) + n = ... = T(0) + 1 + 2 + ... + n = Θ(n²). This is arithmetic series sum.  
**Difficulty Level:** Medium

---

**Q19. Which statement about little omega (ω) is TRUE?**

A. f(n) = ω(g(n)) means f grows strictly faster than g  
B. f(n) = ω(g(n)) means f grows slower than g  
C. ω is same as Ω  
D. ω provides upper bound

**Correct Answer:** A  
**Explanation:**  
Little omega (ω) is the counterpart to little o. f(n) = ω(g(n)) means f grows strictly faster than g asymptotically. For example, n² = ω(n) but n² ≠ ω(n²).  
**Difficulty Level:** Medium

---

**Q20. Order these functions by growth rate (slowest to fastest): n!, 2ⁿ, n³, n log n**

A. n log n, n³, 2ⁿ, n!  
B. n!, 2ⁿ, n³, n log n  
C. n³, n log n, 2ⁿ, n!  
D. n log n, 2ⁿ, n³, n!

**Correct Answer:** A  
**Explanation:**  
Correct order: O(n log n) < O(n³) < O(2ⁿ) < O(n!). Polynomial (n³) beats log-linear. Exponential (2ⁿ) beats polynomial. Factorial beats exponential.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Problem Solving

**Q21. Prove: If f(n) = O(g(n)) and g(n) = O(h(n)), prove f(n) = O(h(n)) (transitivity)**

A. Use definition with constants  
B. Cannot be proven  
C. True only for specific functions  
D. Requires calculus

**Correct Answer:** A  
**Explanation:**  
f(n) = O(g(n)) means ∃c₁, n₁: f(n) ≤ c₁g(n) for n ≥ n₁. g(n) = O(h(n)) means ∃c₂, n₂: g(n) ≤ c₂h(n) for n ≥ n₂. For n ≥ max(n₁, n₂): f(n) ≤ c₁g(n) ≤ c₁c₂h(n). So f(n) = O(h(n)) with constant c₁c₂.  
**Difficulty Level:** Hard

---

**Q22. Is n^(√n) = O(2^n)?**

A. Yes  
B. No  
C. Only for even n  
D. Depends on base

**Correct Answer:** A  
**Explanation:**  
n^(√n) = 2^(√n · log n). Since √n · log n = o(n) (grows slower than n), we have 2^(√n · log n) = o(2^n). Therefore n^(√n) = O(2^n).  
**Difficulty Level:** Hard

---

**Q23. Find the tightest bound: T(n) = T(n/2) + T(n/4) + n**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(√n)

**Correct Answer:** A  
**Explanation:**  
This doesn't fit standard Master Theorem. Using recursion tree: Each level sums to at most n. Tree depth is log₂n (following larger branch). But sum is geometric: n + 3n/4 + (3/4)²n + ... < 4n = O(n). Tight bound is Θ(n).  
**Difficulty Level:** Hard

---

**Q24. Which is TRUE about Θ notation?**

A. f(n) = Θ(g(n)) ⟺ g(n) = Θ(f(n))  
B. f(n) = Θ(g(n)) ⟺ f(n) = O(g(n))  
C. Θ provides only upper bound  
D. Θ is not symmetric

**Correct Answer:** A  
**Explanation:**  
Θ notation is symmetric. If f and g grow at the same rate (within constant factors), then f = Θ(g) implies g = Θ(f). This property doesn't hold for O or Ω alone, only for Θ.  
**Difficulty Level:** Hard

---

**Q25. Calculate: lim(n→∞) (log n)²/n = ?**

A. 0  
B. 1  
C. ∞  
D. Does not exist

**Correct Answer:** A  
**Explanation:**  
Using L'Hôpital's rule twice: lim(n→∞) (log n)²/n = lim(n→∞) 2log(n)/(n·ln(2)) = lim(n→∞) 2/(n·ln(2)²) = 0. This proves (log n)² = o(n), meaning logarithmic functions grow much slower than linear.  
**Difficulty Level:** Hard

---

**Q26. If f(n) = Θ(g(n)), what about f(n)²?**

A. f(n)² = Θ(g(n)²)  
B. f(n)² = Θ(g(n))  
C. f(n)² = O(g(n)²) only  
D. No relationship

**Correct Answer:** A  
**Explanation:**  
f(n) = Θ(g(n)) means c₁g(n) ≤ f(n) ≤ c₂g(n). Squaring: c₁²g(n)² ≤ f(n)² ≤ c₂²g(n)². So f(n)² = Θ(g(n)²). This generalizes: f^k = Θ(g^k) for any positive k.  
**Difficulty Level:** Hard

---

**Q27. Determine the relationship: log(n!) vs n log n**

A. log(n!) = o(n log n)  
B. log(n!) = Θ(n log n)  
C. log(n!) = ω(n log n)  
D. No relationship

**Correct Answer:** B  
**Explanation:**  
Using Stirling's approximation: n! ≈ √(2πn) · (n/e)^n. So log(n!) ≈ (1/2)log(2πn) + n log n - n log e = Θ(n log n). More simply, log(n!) = log(1·2·3·...·n) ≈ n log n.  
**Difficulty Level:** Hard

---

**Q28. Is 2^(n+1) = O(2^n)?**

A. Yes, constant factor  
B. No, grows twice as fast  
C. Only for small n  
D. Depends on base

**Correct Answer:** A  
**Explanation:**  
2^(n+1) = 2 · 2^n = O(2^n) with constant c = 2. In asymptotic notation, constant multipliers are absorbed. So 2^(n+1) and 2^n grow at the same rate asymptotically: both are Θ(2^n).  
**Difficulty Level:** Hard

---

**Q29. Find the tightest bound: ∑(i=1 to n) i²**

A. Θ(n²)  
B. Θ(n³)  
C. Θ(n log n)  
D. Θ(n)

**Correct Answer:** B  
**Explanation:**  
Sum of squares formula: ∑i² = n(n+1)(2n+1)/6 = (2n³ + 3n² + n)/6. Dominant term is n³, so Θ(n³). This is why triply nested loops typically have cubic complexity.  
**Difficulty Level:** Hard

---

**Q30. Advanced: Is there a function that is O(n²) but not Θ(n²)?**

A. Yes, any function growing slower than n²  
B. No, O and Θ are equivalent  
C. Only constant functions  
D. Impossible to have

**Correct Answer:** A  
**Explanation:**  
Yes! For example, f(n) = n is O(n²) (since n ≤ 1·n² for n ≥ 1) but f(n) ≠ Θ(n²) because there's no lower bound: f(n) is not Ω(n²). O provides only an upper bound, not a tight bound.  
**Difficulty Level:** Hard

---

## 📝 Navigation

[← Previous: Chapter 04](Chapter_04_Complexity_of_Algorithms.md) | [Next: Chapter 06 →](Chapter_06_Performance_Measurements.md)

[🏠 Back to MCQs Home](../README.md) | [📚 Back to Main](../../README.md)
