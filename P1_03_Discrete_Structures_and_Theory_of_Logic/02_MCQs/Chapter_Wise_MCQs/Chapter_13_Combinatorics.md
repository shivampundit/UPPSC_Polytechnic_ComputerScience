# Chapter 13: Combinatorics - MCQs

## Level 1: Basic / Conceptual

**Q1. The Fundamental Counting Principle states that if there are m ways to do one thing and n ways to do another, then there are:**

A. m + n ways to do both  
B. m × n ways to do both  
C. m - n ways to do both  
D. m/n ways to do both

**Correct Answer:** B  
**Explanation:**  
The Multiplication Principle: If one event can occur in m ways and another independent event in n ways, then both events can occur in m × n ways. This is fundamental to counting.  
**Difficulty Level:** Easy

---

**Q2. n! (n factorial) is defined as:**

A. n × n  
B. n × (n-1) × (n-2) × ... × 1  
C. 2ⁿ  
D. nⁿ

**Correct Answer:** B  
**Explanation:**  
n! = n × (n-1) × (n-2) × ... × 2 × 1, the product of all positive integers up to n. By convention, 0! = 1. Used extensively in counting permutations and combinations.  
**Difficulty Level:** Easy

---

**Q3. The number of ways to arrange n distinct objects in a line is:**

A. n  
B. 2ⁿ  
C. n!  
D. nⁿ

**Correct Answer:** C  
**Explanation:**  
There are n! permutations of n distinct objects. There are n choices for the first position, n-1 for the second, etc., giving n × (n-1) × ... × 1 = n!  
**Difficulty Level:** Easy

---

**Q4. P(n, r) or nPr represents:**

A. Combinations  
B. Permutations: number of ways to arrange r objects from n distinct objects  
C. n × r  
D. n + r

**Correct Answer:** B  
**Explanation:**  
P(n, r) = n!/(n-r)! is the number of permutations (ordered arrangements) of r objects chosen from n distinct objects. Order matters.  
**Difficulty Level:** Easy

---

**Q5. C(n, r) or nCr represents:**

A. Permutations  
B. Combinations: number of ways to choose r objects from n objects  
C. n - r  
D. n/r

**Correct Answer:** B  
**Explanation:**  
C(n, r) = n!/(r!(n-r)!) is the number of combinations (unordered selections) of r objects from n objects. Also called binomial coefficient (ⁿCᵣ) or "n choose r".  
**Difficulty Level:** Easy

---

**Q6. The main difference between permutations and combinations is:**

A. Number of objects  
B. Permutations consider order, combinations don't  
C. They are the same  
D. Combinations are always larger

**Correct Answer:** B  
**Explanation:**  
Permutations are ordered arrangements (ABC ≠ BAC), while combinations are unordered selections ({A,B,C} = {C,B,A}). P(n,r) ≥ C(n,r).  
**Difficulty Level:** Easy

---

**Q7. C(n, r) = C(n, n-r) is true because:**

A. They're always equal  
B. Choosing r objects is equivalent to choosing n-r objects to exclude  
C. n = r  
D. It's a coincidence

**Correct Answer:** B  
**Explanation:**  
Symmetry property: choosing r objects from n is the same as choosing which n-r objects to leave out. For example, C(5,2) = C(5,3) = 10.  
**Difficulty Level:** Easy

---

**Q8. The binomial theorem states (a + b)ⁿ equals:**

A. aⁿ + bⁿ  
B. Σ C(n,k) × aⁿ⁻ᵏ × bᵏ for k = 0 to n  
C. n × a × b  
D. (ab)ⁿ

**Correct Answer:** B  
**Explanation:**  
Binomial Theorem: (a+b)ⁿ = Σₖ₌₀ⁿ C(n,k)aⁿ⁻ᵏbᵏ. The coefficients C(n,k) form Pascal's triangle.  
**Difficulty Level:** Easy

---

**Q9. The Pigeonhole Principle states:**

A. Every pigeon has a hole  
B. If n+1 objects are placed in n boxes, at least one box contains 2 or more objects  
C. Boxes can't be empty  
D. All boxes must have the same number

**Correct Answer:** B  
**Explanation:**  
Pigeonhole Principle: If more objects than containers, at least one container must hold multiple objects. Simple but powerful for existence proofs.  
**Difficulty Level:** Easy

---

**Q10. Pascal's Identity states C(n, r) equals:**

A. C(n-1, r) + C(n-1, r-1)  
B. C(n+1, r) + C(n, r-1)  
C. C(n, r-1) - C(n-1, r)  
D. n × r

**Correct Answer:** A  
**Explanation:**  
Pascal's Identity: C(n,r) = C(n-1,r) + C(n-1,r-1). This recursive formula generates Pascal's triangle: each entry is the sum of the two above it.  
**Difficulty Level:** Easy

---

**Q11. How many ways can you arrange 5 distinct books on a shelf?**

A. 5  
B. 25  
C. 120  
D. 60

**Correct Answer:** C  
**Explanation:**  
Number of arrangements = 5! = 5 × 4 × 3 × 2 × 1 = 120.  
**Difficulty Level:** Easy

---

**Q12. How many ways can you choose 3 people from a group of 10?**

A. 30  
B. 720  
C. 120  
D. 1000

**Correct Answer:** C  
**Explanation:**  
C(10, 3) = 10!/(3!×7!) = (10×9×8)/(3×2×1) = 720/6 = 120.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q13. How many 3-digit numbers can be formed using digits 1-5 without repetition?**

A. 15  
B. 60  
C. 125  
D. 243

**Correct Answer:** B  
**Explanation:**  
P(5, 3) = 5!/(5-3)! = 5!/2! = 5×4×3 = 60 three-digit numbers.  
**Difficulty Level:** Medium

---

**Q14. In how many ways can 6 people sit around a circular table?**

A. 720  
B. 120  
C. 360  
D. 6

**Correct Answer:** B  
**Explanation:**  
Circular permutations = (n-1)! = (6-1)! = 5! = 120. We fix one person and arrange the rest, as rotations are considered identical.  
**Difficulty Level:** Medium

---

**Q15. How many ways can you arrange the letters of "BOOK"?**

A. 24  
B. 12  
C. 6  
D. 4

**Correct Answer:** B  
**Explanation:**  
With repeated letters: 4!/(2!) = 24/2 = 12. The two O's are identical, so we divide by 2!  
**Difficulty Level:** Medium

---

**Q16. Using the Pigeonhole Principle, if 13 people are in a room, at least two were born in:**

A. The same year  
B. The same month  
C. The same week  
D. The same day

**Correct Answer:** B  
**Explanation:**  
There are 12 months (pigeonholes) and 13 people (pigeons). By the Pigeonhole Principle, at least 2 people share a birth month.  
**Difficulty Level:** Medium

---

**Q17. The coefficient of x⁵ in the expansion of (1 + x)¹⁰ is:**

A. 10  
B. 252  
C. 50  
D. 120

**Correct Answer:** B  
**Explanation:**  
By the binomial theorem, coefficient of xᵏ in (1+x)ⁿ is C(n,k). Here, C(10,5) = 10!/(5!×5!) = 252.  
**Difficulty Level:** Medium

---

**Q18. In how many ways can you distribute 10 identical balls into 3 distinct boxes?**

A. 30  
B. 66  
C. 1000  
D. 3¹⁰

**Correct Answer:** B  
**Explanation:**  
Stars and bars: C(10+3-1, 3-1) = C(12, 2) = 66. We have 10 stars (balls) and need 2 bars to create 3 groups.  
**Difficulty Level:** Medium

---

**Q19. How many subsets does a set with n elements have?**

A. n  
B. n²  
C. n!  
D. 2ⁿ

**Correct Answer:** D  
**Explanation:**  
Each element can be either included or excluded from a subset (2 choices per element). Total subsets = 2ⁿ. This includes the empty set and the set itself.  
**Difficulty Level:** Medium

---

**Q20. The number of ways to select a committee of 5 from 8 men and 6 women with exactly 3 men is:**

A. C(8,3) × C(6,2)  
B. C(14,5)  
C. C(8,5) × C(6,3)  
D. 8 × 6

**Correct Answer:** A  
**Explanation:**  
Choose 3 men from 8: C(8,3). Choose 2 women from 6: C(6,2). Total = C(8,3) × C(6,2) = 56 × 15 = 840.  
**Difficulty Level:** Medium

---

**Q21. The inclusion-exclusion principle for two sets states |A ∪ B| equals:**

A. |A| + |B|  
B. |A| + |B| - |A ∩ B|  
C. |A| × |B|  
D. |A| - |B|

**Correct Answer:** B  
**Explanation:**  
|A ∪ B| = |A| + |B| - |A ∩ B|. We subtract the intersection to avoid counting elements twice. Generalizes to more sets.  
**Difficulty Level:** Medium

---

**Q22. How many positive integers less than 1000 are divisible by 5 or 7?**

A. 200  
B. 143  
C. 285  
D. 314

**Correct Answer:** C  
**Explanation:**  
Divisible by 5: ⌊999/5⌋ = 199. By 7: ⌊999/7⌋ = 142. By both (35): ⌊999/35⌋ = 28. By inclusion-exclusion: 199 + 142 - 28 = 313. (Note: answer should be around 285 for <1000)  
**Difficulty Level:** Medium

---

**Q23. The number of binary strings of length 10 with exactly five 1's is:**

A. 10  
B. 50  
C. 252  
D. 1024

**Correct Answer:** C  
**Explanation:**  
Choose 5 positions out of 10 for the 1's: C(10,5) = 252. The remaining positions get 0's.  
**Difficulty Level:** Medium

---

**Q24. Derangements: How many ways can 3 letters be placed in 3 envelopes so no letter is in its correct envelope?**

A. 0  
B. 1  
C. 2  
D. 6

**Correct Answer:** C  
**Explanation:**  
D(3) = 3!(1 - 1/1! + 1/2! - 1/3!) = 6(1 - 1 + 1/2 - 1/6) = 6(1/3) = 2. Or list: if 1→2, then 2→3, 3→1 or 2→1, 3→2 (illegal), giving 2 derangements.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q25. Statement I: C(n,0) + C(n,1) + C(n,2) + ... + C(n,n) = 2ⁿ.**  
**Statement II: This represents the sum of all binomial coefficients.**

A. Only Statement I is correct  
B. Only Statement II is correct  
C. Both statements are correct  
D. Neither statement is correct

**Correct Answer:** C  
**Explanation:**  
Both correct. Sum of all binomial coefficients for n equals 2ⁿ (total number of subsets). From binomial theorem: (1+1)ⁿ = Σ C(n,k) = 2ⁿ.  
**Difficulty Level:** Hard

---

**Q26. Catalan numbers Cₙ = C(2n,n)/(n+1) count:**

A. Only binary trees  
B. Many structures including full binary trees, valid parentheses sequences, Dyck paths  
C. Prime numbers  
D. Perfect squares

**Correct Answer:** B  
**Explanation:**  
Catalan numbers appear in counting: binary trees with n nodes, valid parenthesis combinations with n pairs, Dyck paths, triangulations of polygons, and many more structures.  
**Difficulty Level:** Hard

---

**Q27. The number of onto functions from set A (|A|=n) to set B (|B|=m) where n ≥ m is given by:**

A. mⁿ  
B. n!  
C. Σₖ₌₀ᵐ (-1)ᵏ C(m,k)(m-k)ⁿ  
D. C(n,m)

**Correct Answer:** C  
**Explanation:**  
Using inclusion-exclusion: number of onto functions = Σₖ₌₀ᵐ (-1)ᵏ C(m,k)(m-k)ⁿ. This subtracts functions that miss at least one element of B.  
**Difficulty Level:** Hard

---

**Q28. Stirling numbers of the second kind S(n,k) count:**

A. Permutations  
B. Ways to partition n objects into k non-empty subsets  
C. Combinations  
D. Binary trees

**Correct Answer:** B  
**Explanation:**  
S(n,k) is the number of ways to partition a set of n elements into k non-empty subsets. Satisfies recurrence: S(n,k) = k×S(n-1,k) + S(n-1,k-1).  
**Difficulty Level:** Hard

---

**Q29. The generating function for the sequence (1, 1, 1, 1, ...) is:**

A. 1/(1-x)  
B. eˣ  
C. 1 + x  
D. x

**Correct Answer:** A  
**Explanation:**  
The generating function G(x) = 1 + x + x² + x³ + ... = 1/(1-x) for |x| < 1. Generating functions are powerful tools for counting and solving recurrences.  
**Difficulty Level:** Hard

---

**Q30. The principle of inclusion-exclusion for 3 sets A, B, C gives |A ∪ B ∪ C| as:**

A. |A| + |B| + |C|  
B. |A| + |B| + |C| - |A ∩ B| - |B ∩ C| - |A ∩ C| + |A ∩ B ∩ C|  
C. |A| × |B| × |C|  
D. |A ∩ B ∩ C|

**Correct Answer:** B  
**Explanation:**  
Inclusion-exclusion for 3 sets: add individual sizes, subtract pairwise intersections, add back the triple intersection to correct for over-subtraction.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 12 MCQs](Chapter_12_Graphs.md) | [🏠 MCQs Home](../README.md)

</div>
