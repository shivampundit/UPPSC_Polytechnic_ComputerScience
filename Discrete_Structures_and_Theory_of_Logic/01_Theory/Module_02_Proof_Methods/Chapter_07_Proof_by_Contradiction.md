# Chapter 07: Proof by Contradiction

## 1. Chapter Objective
To master the technique of proof by contradiction (reductio ad absurdum), one of the most powerful and elegant proof methods in mathematics.

## 2. Syllabus Coverage
* **Topic:** Proof by Contradiction
* **Module:** 02 (Proof Methods)

## 3. Conceptual Introduction
Proof by contradiction is an indirect proof technique where we assume the opposite of what we want to prove, then show this leads to a logical impossibility. This forces the original statement to be true.

* **The Big Picture:** Sometimes proving something directly is hard, but assuming it's false and deriving nonsense is easier. It's like solving a maze by showing all wrong paths lead to dead ends.
* **Why Contradiction Works:** If assuming ¬P leads to logical impossibility, then ¬P must be false, which means P must be true.

## 4. Core Theory Explanation

### A. Method of Proof by Contradiction

**To prove statement P:**

**Step 1:** Assume ¬P (negation of P)
**Step 2:** Using logic, definitions, and known facts, derive a contradiction
**Step 3:** Since assumption led to contradiction, ¬P must be false
**Step 4:** Therefore, P must be true

**Latin name:** *Reductio ad absurdum* (reduction to absurdity)

### B. Types of Contradictions

**1. Self-Contradiction:**
Derive P ∧ ¬P (statement and its negation both true)

**2. Contradiction with Known Facts:**
Derive something that contradicts an axiom or proven theorem

**3. Mathematical Impossibility:**
Derive 0 = 1, or even number = odd number, etc.

### C. When to Use Proof by Contradiction

**Good candidates:**
1. Proving impossibility statements ("there is no...")
2. Proving uniqueness ("there is only one...")
3. Proving irrationality
4. When direct proof seems difficult
5. When negation gives you something concrete to work with

**Classic examples:**
- √2 is irrational
- There are infinitely many primes
- There is no largest prime

### D. Comparison: Contradiction vs Contrapositive

| Aspect | Contradiction | Contrapositive |
|:-------|:-------------|:---------------|
| **To prove** | P | P ⇒ Q |
| **Assume** | ¬P | ¬Q |
| **Show** | ¬P leads to contradiction | ¬Q ⇒ ¬P |
| **Conclude** | P must be true | P ⇒ Q is true |
| **Logic** | Indirect | Equivalent direct |

**Key difference:** Contrapositive is logically equivalent to original; contradiction is more general technique.

## 5. Visual Learning

**FLOWCHART: Proof by Contradiction**
```
Start: Want to prove P
  ↓
Assume ¬P (opposite of P)
  ↓
Apply logical reasoning
  ↓
Derive consequences
  ↓
Reach contradiction?
  ↓ Yes
Assumption ¬P must be false
  ↓
Therefore P must be true (END)
```

**DIAGRAM DESCRIPTION: Dead End Logic**
```
Imagine a Y-shaped road:
- Top: P (destination we want to reach)
- Bottom left: ¬P (wrong direction)
- Bottom right: Dead end (contradiction)

Starting from ¬P (wrong direction) leads to dead end (contradiction)
So we must go back and take the P direction (correct path)
```

## 6. Classic Proofs by Contradiction

### Proof 1: √2 is Irrational

**Theorem:** √2 is irrational (cannot be expressed as a/b where a, b are integers)

**Proof:**
Assume √2 is rational. Then √2 = a/b where a, b ∈ ℤ, b ≠ 0, and a/b is in lowest terms (gcd(a,b) = 1).

√2 = a/b
2 = a²/b²
2b² = a²

So a² is even, which means a is even (if a were odd, a² would be odd).
Let a = 2k for some integer k.

Substituting: 2b² = (2k)² = 4k²
               b² = 2k²

So b² is even, which means b is even.

But if both a and b are even, they have common factor 2.
This contradicts our assumption that a/b is in lowest terms!

Therefore, √2 cannot be rational, i.e., √2 is irrational. ∎

### Proof 2: Infinitely Many Primes (Euclid)

**Theorem:** There are infinitely many prime numbers.

**Proof:**
Assume there are finitely many primes. Let them be p₁, p₂, p₃, ..., pₙ.

Consider N = (p₁ × p₂ × p₃ × ... × pₙ) + 1

N is either prime or composite.

**Case 1:** If N is prime, we've found a new prime not in our list (contradiction).

**Case 2:** If N is composite, it has a prime divisor p.
- Can p be any of p₁, p₂, ..., pₙ?
- If p = pᵢ for some i, then pᵢ divides N and pᵢ divides (p₁ × ... × pₙ)
- So pᵢ divides N - (p₁ × ... × pₙ) = 1
- But no prime divides 1 (contradiction)!

Both cases lead to contradictions.
Therefore, there must be infinitely many primes. ∎

### Proof 3: No Largest Prime

**Theorem:** There is no largest prime number.

**Proof:**
Assume there is a largest prime, call it P.

Consider N = P! + 1 (factorial of P plus 1)

N is larger than P, so if N is prime, we've found a larger prime (contradiction).

If N is not prime, it has a prime divisor p.
- Since N > P, we have p ≤ P
- But p divides P! (since p is in the product 1×2×3×...×P)
- And p divides N
- So p divides N - P! = 1
- No prime divides 1 (contradiction)!

Therefore, there is no largest prime. ∎

## 7. More Solved Examples

**Example 1:** Prove there is no rational number r such that r² = 3.

**Proof:**
Assume r² = 3 for some rational r = a/b in lowest terms.

3 = a²/b²
3b² = a²

So a² is divisible by 3, which means a is divisible by 3.
Let a = 3k.

3b² = (3k)² = 9k²
b² = 3k²

So b² is divisible by 3, which means b is divisible by 3.

Both a and b are divisible by 3, contradicting lowest terms.
Therefore, no such rational r exists. ∎

**Example 2:** Prove that if n² is even, then n is even.

**Proof:**
Assume n² is even but n is odd.

If n is odd, then n = 2k + 1 for some integer k.
n² = (2k + 1)² = 4k² + 4k + 1 = 2(2k² + 2k) + 1

This shows n² is odd (contradiction, since we assumed n² is even).
Therefore, if n² is even, then n must be even. ∎

**Example 3:** Prove √3 + √5 is irrational.

**Proof:**
Assume √3 + √5 = r for some rational r.

√3 = r - √5
3 = r² - 2r√5 + 5
-2 - r² = -2r√5
(2 + r²)/(2r) = √5

But left side is rational (r is rational), while √5 is irrational (contradiction).
Therefore, √3 + √5 is irrational. ∎

## 8. Applications in Computer Science

1. **Algorithm Analysis:** Proving lower bounds (no algorithm can be faster than...)
2. **Impossibility Results:** Proving certain problems are undecidable (Halting Problem)
3. **Cryptography:** Proving security (assuming break leads to contradiction with known hard problems)
4. **Complexity Theory:** Showing problems are NP-complete
5. **Logic:** Automated theorem proving uses contradiction

## 9. Lecturer Notes

* **Analogy:**
  - **Contradiction:** Like detective work—assume suspect is innocent, find evidence that makes this impossible, conclude guilt
  - **Another analogy:** Trying to fit a square peg in a round hole—keep trying shows it's impossible

* **Common Mistake:** Students assume what they want to prove instead of its negation. Emphasize: assume the OPPOSITE!

* **Teaching Tip:** Start with √2 irrationality—it's the classic example that students remember forever.

## 10. Exam-Oriented Highlights

* **V. Imp:** Structure: (1) Assume ¬P, (2) Derive contradiction, (3) Conclude P
* **V. Imp:** √2 irrationality proof is most commonly asked
* **V. Imp:** Infinitely many primes proof (Euclid's) is classic
* **Q:** What do you assume in proof by contradiction to prove P?
  **A:** Assume ¬P (the negation/opposite of P)
* **Q:** Difference between contrapositive and contradiction?
  **A:** Contrapositive proves P⇒Q by proving ¬Q⇒¬P; Contradiction proves P by assuming ¬P and deriving contradiction
* **Q:** When is proof by contradiction most useful?
  **A:** When proving impossibility, uniqueness, or irrationality; when direct proof is difficult

## 11. Practice Problems

**Problem 1:** Prove there is no largest even number.

**Solution:**
Assume n is the largest even number.
Consider n + 2, which is also even and larger than n (contradiction).
Therefore, there is no largest even number. ∎

**Problem 2:** Prove that log₂3 is irrational.

**Solution:**
Assume log₂3 = p/q where p, q ∈ ℤ, q ≠ 0.
Then 2^(p/q) = 3
2^p = 3^q

Left side is even (power of 2), right side is odd (power of 3).
Even ≠ Odd (contradiction).
Therefore, log₂3 is irrational. ∎

**Problem 3:** Prove that between any two distinct rational numbers, there exists another rational number.

**Proof:**
(This is actually easier directly, but let's try contradiction)

Assume between rationals a and b (a < b), there is no rational.
Consider (a+b)/2, which is rational (sum and quotient of rationals is rational).
Also, a < (a+b)/2 < b, so (a+b)/2 is between a and b.
But this contradicts assumption that no rational exists between them.
Therefore, there exists a rational between any two distinct rationals. ∎

## 12. Key Takeaways

1. ✅ Proof by contradiction: assume ¬P, derive contradiction, conclude P
2. ✅ Also called *reductio ad absurdum*
3. ✅ Used for impossibility, uniqueness, irrationality proofs
4. ✅ Classic examples: √2 irrational, infinitely many primes
5. ✅ Different from contrapositive (but related)
6. ✅ Powerful when direct proof is difficult
7. ✅ Must derive genuine logical contradiction

## 13. Summary

Proof by contradiction is a powerful indirect proof technique where we assume the negation of what we want to prove and show this leads to a logical impossibility. This method is particularly useful for proving impossibility statements, uniqueness, and irrationality. Classic applications include proving √2 is irrational and that there are infinitely many prime numbers. Understanding this technique is essential for advanced mathematics and theoretical computer science.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 06: Proof by Counter-example](Chapter_06_Proof_by_Counter_Example.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 08: Algebraic Structures ➡️](../Module_03_Algebraic_Structures/Chapter_08_Algebraic_Structures.md)

</div>
