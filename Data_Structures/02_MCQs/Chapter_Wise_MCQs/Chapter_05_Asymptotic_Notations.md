# Chapter 05: Asymptotic Notations - MCQs

## Level 1: Basic / Conceptual

**Q1. Big O notation represents:**

A. Exact running time  
B. Upper bound (worst case)  
C. Lower bound (best case)  
D. Average case

**Correct Answer:** B  
**Explanation:**  
Big O notation O(f(n)) provides an asymptotic upper bound on the growth rate of an algorithm's time complexity. It describes the worst-case scenario.  
**Difficulty Level:** Easy

---

**Q2. Big Omega (Ω) notation represents:**

A. Upper bound  
B. Lower bound (best case)  
C. Tight bound  
D. Average bound

**Correct Answer:** B  
**Explanation:**  
Big Omega Ω(f(n)) provides an asymptotic lower bound on the growth rate. It describes the best-case scenario or minimum time required.  
**Difficulty Level:** Easy

---

**Q3. Big Theta (Θ) notation represents:**

A. Upper bound only  
B. Lower bound only  
C. Tight bound (both upper and lower)  
D. No bound

**Correct Answer:** C  
**Explanation:**  
Big Theta Θ(f(n)) provides a tight bound - both upper and lower bounds. It means the function grows at exactly this rate asymptotically.  
**Difficulty Level:** Easy

---

**Q4. In Big O notation, we drop:**

A. Only constants  
B. Only lower-order terms  
C. Both constants and lower-order terms  
D. Nothing

**Correct Answer:** C  
**Explanation:**  
Big O focuses on growth rate as n approaches infinity. We drop constant factors (e.g., 3n becomes n) and lower-order terms (e.g., n² + n becomes n²).  
**Difficulty Level:** Easy

---

**Q5. The growth rate O(1) is called:**

A. Linear  
B. Constant  
C. Logarithmic  
D. Exponential

**Correct Answer:** B  
**Explanation:**  
O(1) represents constant time complexity - the operation takes the same amount of time regardless of input size.  
**Difficulty Level:** Easy

---

**Q6. Which is the correct order of growth rates (slowest to fastest)?**

A. O(1) < O(log n) < O(n) < O(n²)  
B. O(n) < O(1) < O(log n) < O(n²)  
C. O(log n) < O(1) < O(n) < O(n²)  
D. O(n²) < O(n) < O(log n) < O(1)

**Correct Answer:** A  
**Explanation:**  
The correct growth order from slowest (most efficient) to fastest (least efficient) is: O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ) < O(n!).  
**Difficulty Level:** Easy

---

**Q7. If f(n) = O(g(n)) and g(n) = O(h(n)), then:**

A. f(n) = O(h(n))  
B. f(n) = Ω(h(n))  
C. f(n) = Θ(h(n))  
D. No relationship

**Correct Answer:** A  
**Explanation:**  
Big O notation is transitive: if f is bounded above by g, and g is bounded above by h, then f is bounded above by h. This is the transitivity property.  
**Difficulty Level:** Easy

---

**Q8. The notation o (little o) represents:**

A. Same as Big O  
B. Strictly less than  
C. Greater than  
D. Equal to

**Correct Answer:** B  
**Explanation:**  
Little o notation f(n) = o(g(n)) means f grows strictly slower than g. It's a strict upper bound (not tight), unlike Big O which allows equality.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q9. Which of the following is TRUE about f(n) = 3n² + 2n + 1?**

A. f(n) = O(n)  
B. f(n) = O(n²)  
C. f(n) = O(n³)  
D. Both B and C

**Correct Answer:** D  
**Explanation:**  
f(n) = O(n²) is the tight upper bound. However, f(n) = O(n³) is also technically correct (though not tight) since O represents ≤. The tightest correct answer is O(n²).  
**Difficulty Level:** Medium

---

**Q10. If an algorithm has time complexity Θ(n²), what can we say about its Big O and Big Omega?**

A. O(n²) and Ω(n²)  
B. O(n) and Ω(n³)  
C. O(n³) and Ω(n)  
D. Cannot determine

**Correct Answer:** A  
**Explanation:**  
Θ(n²) means tight bound - the function grows exactly at rate n². This implies both O(n²) (upper bound) and Ω(n²) (lower bound).  
**Difficulty Level:** Medium

---

**Q11. Which statement is FALSE?**

A. O(n) + O(n) = O(n)  
B. O(n) × O(n) = O(n²)  
C. O(log n) < O(n)  
D. O(n²) = O(2n²)

**Correct Answer:** D  
**Explanation:**  
Statement D is FALSE in the sense that while technically correct (we drop constants), writing it as = is misleading. We should say 2n² = O(n²), not O(n²) = O(2n²). The others are correct: A (sum rule), B (product rule), C (log is slower than linear).  
**Difficulty Level:** Medium

---

**Q12. An algorithm with running time 5n³ + 100n² + 1000 is:**

A. O(n²)  
B. O(n³)  
C. O(n⁴)  
D. O(1)

**Correct Answer:** B  
**Explanation:**  
The highest-degree term dominates as n grows large. Drop constants and lower terms: 5n³ + 100n² + 1000 = O(n³).  
**Difficulty Level:** Medium

---

**Q13. If f(n) = n log n and g(n) = n², which is TRUE?**

A. f(n) = O(g(n))  
B. g(n) = O(f(n))  
C. f(n) = Θ(g(n))  
D. No relationship

**Correct Answer:** A  
**Explanation:**  
n log n grows slower than n². As n increases, n² dominates n log n. Therefore, n log n = O(n²). Also, n² ≠ O(n log n).  
**Difficulty Level:** Medium

---

**Q14. The best asymptotic notation to describe an algorithm that always runs in exactly n² operations is:**

A. O(n²)  
B. Ω(n²)  
C. Θ(n²)  
D. o(n²)

**Correct Answer:** C  
**Explanation:**  
When best, average, and worst cases are all the same, use Θ (theta) to indicate a tight bound. O and Ω are also correct but less precise.  
**Difficulty Level:** Medium

---

**Q15. Which complexity is between O(n) and O(n²)?**

A. O(log n)  
B. O(n log n)  
C. O(√n)  
D. O(2ⁿ)

**Correct Answer:** B  
**Explanation:**  
The hierarchy is: O(n) < O(n log n) < O(n²). So n log n sits between linear and quadratic complexity. Common in efficient sorting algorithms like merge sort.  
**Difficulty Level:** Medium

---

**Q16. If T(n) = 2T(n/2) + n, what is the asymptotic complexity?**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(log n)

**Correct Answer:** B  
**Explanation:**  
This recurrence relation (from merge sort) solves to O(n log n) by the Master Theorem. The recursion tree has log n levels, each doing O(n) work.  
**Difficulty Level:** Medium

---

**Q17. An algorithm with O(log log n) complexity is:**

A. Slower than O(log n)  
B. Faster than O(log n)  
C. Same as O(log n)  
D. Slower than O(n)

**Correct Answer:** B  
**Explanation:**  
O(log log n) grows even slower than O(log n). It's extremely efficient. Example: interpolation search on uniformly distributed data.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Complex

**Q18. Prove or disprove: n! = O(nⁿ)**

A. True  
B. False  
C. Sometimes true  
D. Cannot determine

**Correct Answer:** A  
**Explanation:**  
True. n! = 1×2×3×...×n ≤ n×n×n×...×n = nⁿ. Therefore, n! = O(nⁿ). Also, n! = Ω(2ⁿ) by Stirling's approximation. So 2ⁿ ≤ n! ≤ nⁿ.  
**Difficulty Level:** Hard

---

**Q19. Which of the following is TRUE about little o notation?**

A. f(n) = o(g(n)) implies f(n) = O(g(n))  
B. f(n) = o(g(n)) implies lim(n→∞) f(n)/g(n) = 0  
C. f(n) = o(f(n)) is never true  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
All are true: (A) little o implies Big O but not vice versa; (B) definitional property of little o; (C) no function can grow strictly slower than itself.  
**Difficulty Level:** Hard

---

**Q20. If f(n) = O(g(n)), which is definitely TRUE?**

A. g(n) = O(f(n))  
B. f(n) = Θ(g(n))  
C. g(n) = Ω(f(n))  
D. None guaranteed

**Correct Answer:** D  
**Explanation:**  
f(n) = O(g(n)) only means f grows no faster than g. It doesn't imply the reverse relationship. For example, n = O(n²) but n² ≠ O(n).  
**Difficulty Level:** Hard

---

**Q21. The complexity O(n!) represents:**

A. Factorial time  
B. Polynomial time  
C. Exponential time  
D. Logarithmic time

**Correct Answer:** A  
**Explanation:**  
O(n!) is factorial time complexity, which grows even faster than exponential O(2ⁿ). It's extremely inefficient, typically seen only in brute-force approaches to NP-hard problems.  
**Difficulty Level:** Hard

---

**Q22. Stirling's approximation states that n! ≈ ?**

A. √(2πn) × (n/e)ⁿ  
B. nⁿ  
C. 2ⁿ  
D. n log n

**Correct Answer:** A  
**Explanation:**  
Stirling's approximation: n! ≈ √(2πn) × (n/e)ⁿ. This shows n! grows faster than 2ⁿ but slower than nⁿ. Useful for analyzing factorial algorithms.  
**Difficulty Level:** Hard

---

**Q23. For functions f and g, if f(n) = Θ(g(n)), which is TRUE?**

A. f(n) = O(g(n)) only  
B. f(n) = Ω(g(n)) only  
C. Both f(n) = O(g(n)) and f(n) = Ω(g(n))  
D. Neither

**Correct Answer:** C  
**Explanation:**  
Θ notation implies both upper bound (O) and lower bound (Ω). If f = Θ(g), then f = O(g) AND f = Ω(g) simultaneously.  
**Difficulty Level:** Hard

---

**Q24. Which statement about asymptotic notation is FALSE?**

A. O(log n) = O(log₂ n) = O(log₁₀ n)  
B. O(2ⁿ) = O(3ⁿ)  
C. O(n) + O(n²) = O(n²)  
D. O(n) × O(n) = O(n²)

**Correct Answer:** B  
**Explanation:**  
Statement B is FALSE. O(2ⁿ) ≠ O(3ⁿ) because different exponential bases represent different growth rates. 3ⁿ grows faster than 2ⁿ. All other statements are correct.  
**Difficulty Level:** Hard

---

**Q25. The complexity class P refers to problems solvable in:**

A. Polynomial time  
B. Exponential time  
C. Constant time  
D. Logarithmic time

**Correct Answer:** A  
**Explanation:**  
P (Polynomial time) class contains decision problems solvable in O(nᵏ) time for some constant k. Examples: sorting, shortest path.  
**Difficulty Level:** Hard

---

**Q26. If an algorithm has best case O(n) and worst case O(n²), what can we say?**

A. It's always O(n²)  
B. Average case must be O(n log n)  
C. We cannot use Θ notation  
D. It's always Ω(n)

**Correct Answer:** C  
**Explanation:**  
Θ notation requires tight bounds - same upper and lower bound. Since best and worst differ, we can only use O for worst case and Ω for best case, not Θ.  
**Difficulty Level:** Hard

---

**Q27. Master Theorem applies to recurrences of the form:**

A. T(n) = aT(n/b) + f(n)  
B. T(n) = T(n-1) + f(n)  
C. T(n) = nT(n/2) + f(n)  
D. T(n) = f(n)

**Correct Answer:** A  
**Explanation:**  
Master Theorem solves divide-and-conquer recurrences T(n) = aT(n/b) + f(n) where a ≥ 1, b > 1, and f(n) is asymptotically positive.  
**Difficulty Level:** Hard

---

**Q28. The notation ω (little omega) represents:**

A. Upper bound  
B. Lower bound (strictly greater)  
C. Tight bound  
D. Same as Big Omega

**Correct Answer:** B  
**Explanation:**  
Little omega ω is to Ω what little o is to O. f(n) = ω(g(n)) means f grows strictly faster than g (strict lower bound).  
**Difficulty Level:** Hard

---

**Q29. Which is the tightest correct bound for f(n) = 3n² + 5n?**

A. O(n³)  
B. O(n²)  
C. Θ(n²)  
D. Ω(n)

**Correct Answer:** C  
**Explanation:**  
While O(n²), O(n³), and Ω(n) are all technically correct, Θ(n²) is the tightest bound, indicating the function grows exactly at rate n².  
**Difficulty Level:** Hard

---

**Q30. Asymptotic analysis is most useful for:**

A. Small input sizes  
B. Large input sizes  
C. Exact timing  
D. Hardware comparisons

**Correct Answer:** B  
**Explanation:**  
Asymptotic analysis focuses on behavior as n → ∞, making it most useful for understanding performance on large inputs. For small n, constant factors matter more.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 04 MCQs](Chapter_04_Time_and_Space_Complexity.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 06 MCQs ➡️](Chapter_06_Time_Space_Tradeoff.md)

</div>
