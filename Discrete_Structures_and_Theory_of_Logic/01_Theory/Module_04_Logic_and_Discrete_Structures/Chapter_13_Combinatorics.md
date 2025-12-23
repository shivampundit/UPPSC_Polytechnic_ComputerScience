# Chapter 13: Combinatorics

## 1. Chapter Objective
To understand counting principles, permutations, combinations, and combinatorial techniques essential for probability, algorithm analysis, and discrete mathematics.

## 2. Syllabus Coverage
* **Topic:** Combinatorics
* **Module:** 04 (Logic and Discrete Structures)

## 3. Conceptual Introduction
Combinatorics is the mathematics of counting and arrangement. It answers questions like "How many ways can we arrange objects?" and "How many possibilities exist?"

* **The Big Picture:** Counting isn't always simple! Combinatorics provides systematic methods for counting arrangements, selections, and distributions. It's fundamental to probability, algorithm analysis, and cryptography.
* **Why Combinatorics Matters:** Analyzing algorithm complexity, calculating probabilities, generating test cases, understanding encryption strength—all require combinatorial thinking.

## 4. Core Theory Explanation

### A. Fundamental Counting Principles

**1. Addition Principle (OR):**
If task can be done in n₁ ways OR n₂ ways (mutually exclusive), total ways = n₁ + n₂

**Example:** Choose dessert (3 cakes OR 2 ice creams) = 3 + 2 = 5 ways

**2. Multiplication Principle (AND):**
If task involves n₁ ways for step 1 AND n₂ ways for step 2, total ways = n₁ × n₂

**Example:** Choose meal (3 entrees AND 4 drinks) = 3 × 4 = 12 combinations

### B. Permutations

**Permutation:** Arrangement of objects where order matters

**1. Permutation of n distinct objects:**
P(n, n) = n! = n × (n-1) × (n-2) × ... × 2 × 1

**Example:** Arrange 5 books: 5! = 120 ways

**2. Permutation of n objects taken r at a time:**
P(n, r) = n!/(n-r)!

**Example:** Arrange 3 books from 5: P(5,3) = 5!/(5-3)! = 5!/2! = 60

**3. Permutation with repetition:**
If object i appears nᵢ times in n total objects:
n!/(n₁! × n₂! × ... × nₖ!)

**Example:** Arrangements of MISSISSIPPI (11 letters):
- M: 1, I: 4, S: 4, P: 2
- 11!/(1! × 4! × 4! × 2!) = 34,650

### C. Combinations

**Combination:** Selection of objects where order doesn't matter

**Formula:**
C(n, r) = n!/(r! × (n-r)!)

Also written as (n choose r) or ⁿCᵣ

**Example:** Choose 3 students from 5: C(5,3) = 5!/(3!×2!) = 10

**Properties:**
- C(n, 0) = 1
- C(n, n) = 1
- C(n, r) = C(n, n-r)
- C(n, r) + C(n, r-1) = C(n+1, r) (Pascal's identity)

### D. Binomial Theorem

**(x + y)ⁿ = Σ C(n,k) × xⁿ⁻ᵏ × yᵏ** for k = 0 to n

**Example:** (x + y)³ = C(3,0)x³ + C(3,1)x²y + C(3,2)xy² + C(3,3)y³
                      = x³ + 3x²y + 3xy² + y³

**Pascal's Triangle:**
```
         1
       1   1
      1  2  1
     1  3  3  1
    1  4  6  4  1
```
Each number is sum of two above it.

### E. Advanced Counting Techniques

**1. Pigeonhole Principle:**
If n items placed in m containers and n > m, at least one container has more than one item.

**Example:** In group of 13 people, at least 2 born in same month.

**2. Inclusion-Exclusion Principle:**
|A ∪ B| = |A| + |B| - |A ∩ B|
|A ∪ B ∪ C| = |A| + |B| + |C| - |A ∩ B| - |A ∩ C| - |B ∩ C| + |A ∩ B ∩ C|

**Example:** Students taking math (50) or physics (30), 20 take both.
Total = 50 + 30 - 20 = 60

**3. Stars and Bars:**
Distribute n identical objects into k bins: C(n+k-1, k-1)

**Example:** Distribute 5 identical candies to 3 children: C(5+3-1, 3-1) = C(7,2) = 21

### F. Recurrence Relations

**Recurrence:** Sequence defined in terms of previous terms

**Examples:**
- Fibonacci: F(n) = F(n-1) + F(n-2), F(0)=0, F(1)=1
- Tower of Hanoi: T(n) = 2T(n-1) + 1, T(1)=1

**Solving Methods:**
- Iteration/substitution
- Generating functions
- Characteristic equation

## 5. Table: Permutations vs Combinations

| Aspect | Permutations | Combinations |
|:-------|:-------------|:-------------|
| **Order** | Matters | Doesn't matter |
| **Formula (n,r)** | n!/(n-r)! | n!/(r!(n-r)!) |
| **Example** | ABC ≠ BAC | {A,B,C} = {B,A,C} |
| **Result** | Arrangement | Selection |
| **Value** | P(n,r) ≥ C(n,r) | C(n,r) ≤ P(n,r) |
| **Use case** | Passwords, rankings | Committees, teams |

## 6. Solved Examples

**Example 1:** How many 4-letter passwords from 26 letters (no repeats)?

**Solution:**
P(26, 4) = 26!/(26-4)! = 26!/22! = 26 × 25 × 24 × 23 = 358,800

**Example 2:** How many ways to choose 3 toppings from 10 for pizza?

**Solution:**
Order doesn't matter (combination).
C(10, 3) = 10!/(3!×7!) = (10×9×8)/(3×2×1) = 120

**Example 3:** Expand (2x + 3)⁴ using binomial theorem

**Solution:**
(2x + 3)⁴ = Σ C(4,k)(2x)⁴⁻ᵏ(3)ᵏ
= C(4,0)(2x)⁴ + C(4,1)(2x)³(3) + C(4,2)(2x)²(9) + C(4,3)(2x)(27) + C(4,4)(81)
= 16x⁴ + 96x³ + 216x² + 216x + 81

**Example 4:** How many non-negative integer solutions to x₁ + x₂ + x₃ = 10?

**Solution:**
Stars and bars: C(10+3-1, 3-1) = C(12, 2) = 66

**Example 5:** In group of 30 students, at least how many have same birthday month?

**Solution:**
Pigeonhole: 30 students, 12 months
⌈30/12⌉ = 3 students must share a birth month.

## 7. Applications in Computer Science

1. **Algorithm Analysis:** Counting operations, analyzing complexity
2. **Probability:** Calculating event probabilities
3. **Cryptography:** Key space size, encryption strength
4. **Testing:** Generating test cases, code coverage
5. **Data Structures:** Hash function design
6. **Graph Theory:** Counting paths, spanning trees
7. **Optimization:** Evaluating solution spaces
8. **Machine Learning:** Feature selection, model complexity

## 8. Exam-Oriented Highlights

* **V. Imp:** Permutation vs combination: order matters vs doesn't matter
* **V. Imp:** P(n,r) = n!/(n-r)!, C(n,r) = n!/(r!(n-r)!)
* **V. Imp:** Binomial theorem: (x+y)ⁿ = Σ C(n,k) xⁿ⁻ᵏ yᵏ
* **V. Imp:** Pascal's identity: C(n,r) + C(n,r-1) = C(n+1,r)
* **V. Imp:** Pigeonhole principle: n items in m boxes, n>m ⇒ some box has >1 item
* **Q:** P(5,3) = ?
  **A:** 5!/(5-3)! = 60
* **Q:** C(6,2) = ?
  **A:** 6!/(2!4!) = 15
* **Q:** Difference between P(n,r) and C(n,r)?
  **A:** P considers order, C doesn't; P(n,r) = C(n,r) × r!

## 9. Common Formulas Reference

| Formula | Expression | Usage |
|:--------|:-----------|:------|
| n! | n × (n-1) × ... × 2 × 1 | Factorial |
| P(n,r) | n!/(n-r)! | Permutation |
| C(n,r) | n!/(r!(n-r)!) | Combination |
| P(n,n) | n! | All arrangements |
| C(n,0) | 1 | Choose nothing |
| C(n,1) | n | Choose one |
| C(n,n) | 1 | Choose all |

## 10. Key Takeaways

1. ✅ Addition principle: mutually exclusive choices add
2. ✅ Multiplication principle: sequential choices multiply
3. ✅ Permutations: order matters, P(n,r) = n!/(n-r)!
4. ✅ Combinations: order doesn't matter, C(n,r) = n!/(r!(n-r)!)
5. ✅ Binomial theorem expands (x+y)ⁿ
6. ✅ Pigeonhole principle: n items in m boxes, if n>m then overlap
7. ✅ Combinatorics essential for probability and algorithm analysis

## 11. Summary

Combinatorics provides systematic methods for counting arrangements and selections. Understanding the difference between permutations (order matters) and combinations (order doesn't matter) is fundamental. The binomial theorem, pigeonhole principle, and inclusion-exclusion principle are powerful counting tools. Combinatorial thinking is essential for algorithm analysis, probability theory, and solving complex counting problems in computer science.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 12: Graphs](Chapter_12_Graphs.md) | [🏠 Table of Contents](../../README.md) | [MCQs Overview ➡️](../../02_MCQs/README.md)

</div>
