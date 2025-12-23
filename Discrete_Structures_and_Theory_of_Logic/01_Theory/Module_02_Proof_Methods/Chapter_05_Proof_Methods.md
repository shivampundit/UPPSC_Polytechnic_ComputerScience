# Chapter 05: Proof Methods

## 1. Chapter Objective
To understand various techniques for constructing mathematical proofs and develop rigorous logical reasoning skills essential for mathematics and computer science.

## 2. Syllabus Coverage
* **Topic:** Proof Methods
* **Module:** 02 (Proof Methods)

## 3. Conceptual Introduction
A mathematical proof is a logical argument establishing the truth of a statement beyond any doubt. Proofs are the foundation of mathematics and essential for verifying algorithm correctness and software reliability.

* **The Big Picture:** In mathematics and computer science, "proving" something means showing it's true using logic and established facts. It's not about convincing—it's about certainty.
* **Why Proofs Matter:** Algorithms must be proven correct, security protocols must be proven secure, and systems must be proven reliable. Understanding proof techniques is essential for rigorous computer science.

## 4. Core Theory Explanation

### A. What is a Mathematical Proof?

**Proof:** A sequence of logical statements, each following from previous statements or axioms, leading to the conclusion.

**Components:**
1. **Axioms/Postulates:** Self-evident truths (starting points)
2. **Definitions:** Precise meanings of terms
3. **Previously proven theorems:** Can be used as facts
4. **Logical rules of inference:** Valid reasoning steps
5. **Conclusion:** Statement to be proved

### B. Types of Statements

**1. Theorem:** Important statement that has been proved
**2. Lemma:** Minor result used to prove a theorem
**3. Corollary:** Result that follows easily from a theorem
**4. Conjecture:** Statement believed true but not yet proved

**Form of Statements:**
- **Universal:** ∀x, P(x) - "For all x, P(x) is true"
- **Existential:** ∃x, P(x) - "There exists x such that P(x) is true"
- **Conditional:** P ⇒ Q - "If P then Q"

### C. Direct Proof

**Method:** Start with hypothesis, use logical steps to reach conclusion.

**Structure:**
1. Assume P (hypothesis)
2. Use definitions, axioms, and logic
3. Derive Q (conclusion)

**Example - Prove:** If n is even, then n² is even.

**Proof:**
Assume n is even.
Then n = 2k for some integer k (definition of even).
n² = (2k)² = 4k² = 2(2k²)
Since 2k² is an integer, n² is even by definition. ∎

### D. Proof by Cases (Exhaustion)

**Method:** Divide into cases covering all possibilities, prove each case.

**When to use:** When statement naturally splits into distinct cases.

**Example - Prove:** For any integer n, n² ≥ n.

**Proof:**
**Case 1:** n ≤ 0
Then n² ≥ 0 ≥ n (since n is non-positive)

**Case 2:** n = 1
Then n² = 1 = n

**Case 3:** n ≥ 2
Then n² = n × n ≥ n × 2 > n (since n ≥ 2)

All cases covered, so n² ≥ n for all integers n. ∎

### E. Constructive Proof

**Method:** Prove existence by explicitly constructing an example.

**Example - Prove:** There exist irrational numbers a and b such that a^b is rational.

**Proof:**
Let a = √2 and b = √2.
We know √2 is irrational.

**Case 1:** If (√2)^√2 is rational, we're done (a = b = √2).

**Case 2:** If (√2)^√2 is irrational, let a = (√2)^√2 and b = √2.
Then a^b = ((√2)^√2)^√2 = (√2)^(√2×√2) = (√2)² = 2, which is rational.

Either way, we've constructed an example. ∎

### F. Proof by Contrapositive

**Principle:** To prove P ⇒ Q, prove ¬Q ⇒ ¬P (logically equivalent)

**When to use:** When negations are easier to work with than original statements.

**Example - Prove:** If n² is odd, then n is odd.

**Proof:**
Contrapositive: If n is even, then n² is even.

Assume n is even, so n = 2k.
Then n² = 4k² = 2(2k²), which is even.
Therefore, by contrapositive, if n² is odd, then n is odd. ∎

### G. Proof by Induction

**Covered in detail in Chapter 04 (Natural Numbers)**

**Brief recap:**
1. Base case: Prove P(1)
2. Inductive step: Assume P(k), prove P(k+1)
3. Conclude: P(n) true for all n ∈ ℕ

## 5. Table: Proof Technique Selection

| Statement Type | Recommended Technique | Example |
|:--------------|:---------------------|:--------|
| ∀x, P(x) | Direct proof or induction | All even numbers are divisible by 2 |
| ∃x, P(x) | Constructive proof | There exists an even prime (example: 2) |
| P ⇒ Q (hard to prove directly) | Contrapositive | If n² is odd, then n is odd |
| P ⇒ Q (want to assume ¬Q) | Contradiction | √2 is irrational |
| Natural numbers | Induction | Σᵢ₌₁ⁿ i = n(n+1)/2 |
| Several distinct cases | Proof by cases | Properties depend on sign of n |

## 6. Visual Learning

**FLOWCHART: Choosing Proof Method**
```
Start: Need to prove P ⇒ Q
  ↓
Can you directly derive Q from P?
  ↓ Yes → Direct Proof
  ↓ No
Does statement involve natural numbers?
  ↓ Yes → Try Induction
  ↓ No
Is ¬Q easier to work with than Q?
  ↓ Yes → Contrapositive
  ↓ No
Can you assume ¬Q and derive contradiction?
  ↓ Yes → Contradiction
  ↓ No
Are there distinct cases?
  ↓ Yes → Proof by Cases
```

**DIAGRAM DESCRIPTION: Direct Proof Structure**
```
[Hypothesis P]
     ↓
[Logical Step 1 using definitions]
     ↓
[Logical Step 2 using axioms]
     ↓
[Logical Step 3 using previous theorems]
     ↓
[Conclusion Q]
```

## 7. Solved Examples

**Example 1 (Direct):** Prove that the sum of two odd integers is even.

**Proof:**
Let a and b be odd integers.
Then a = 2m + 1 and b = 2n + 1 for some integers m, n.
a + b = (2m + 1) + (2n + 1) = 2m + 2n + 2 = 2(m + n + 1)
Since m + n + 1 is an integer, a + b is even. ∎

**Example 2 (Cases):** Prove |xy| = |x||y| for all real numbers x, y.

**Proof:**
**Case 1:** x ≥ 0, y ≥ 0: xy ≥ 0, so |xy| = xy = |x||y|
**Case 2:** x ≥ 0, y < 0: xy ≤ 0, so |xy| = -xy = x(-y) = |x||y|
**Case 3:** x < 0, y ≥ 0: xy ≤ 0, so |xy| = -xy = (-x)y = |x||y|
**Case 4:** x < 0, y < 0: xy ≥ 0, so |xy| = xy = (-x)(-y) = |x||y|
All cases give |xy| = |x||y|. ∎

**Example 3 (Contrapositive):** If 3n + 2 is odd, then n is odd.

**Proof:**
Contrapositive: If n is even, then 3n + 2 is even.
Assume n is even, so n = 2k.
Then 3n + 2 = 3(2k) + 2 = 6k + 2 = 2(3k + 1), which is even.
By contrapositive, if 3n + 2 is odd, then n is odd. ∎

## 8. Common Logical Equivalences

| Statement | Equivalent Form |
|:----------|:----------------|
| P ⇒ Q | ¬P ∨ Q |
| P ⇒ Q | ¬Q ⇒ ¬P (contrapositive) |
| ¬(P ∧ Q) | ¬P ∨ ¬Q (De Morgan's) |
| ¬(P ∨ Q) | ¬P ∧ ¬Q (De Morgan's) |
| ¬(∀x, P(x)) | ∃x, ¬P(x) |
| ¬(∃x, P(x)) | ∀x, ¬P(x) |

## 9. Applications in Computer Science

1. **Algorithm Correctness:** Proving loop invariants and termination
2. **Program Verification:** Formal methods for software correctness
3. **Complexity Theory:** Proving complexity bounds
4. **Cryptography:** Proving security properties
5. **Compiler Correctness:** Proving code transformations preserve meaning
6. **Type Safety:** Proving type systems prevent errors

## 10. Lecturer Notes

* **Analogy:**
  - **Direct Proof:** Like following a map from A to B
  - **Contrapositive:** Taking the reverse route
  - **Proof by Cases:** Checking all possible roads
  - **Induction:** Climbing stairs, one at a time

* **Common Mistake:** Students jump steps without justification. Emphasize that every step must be explicitly justified.

* **Teaching Tip:** Start with simple examples and gradually increase complexity. Always label proof technique being used.

## 11. Exam-Oriented Highlights

* **V. Imp:** Know when to use each proof technique
* **V. Imp:** Contrapositive is logically equivalent to original implication
* **V. Imp:** Direct proof is usually attempted first
* **Q:** What's the contrapositive of "If n is prime, then n is odd"?
  **A:** "If n is even, then n is not prime"
* **Q:** When do we use proof by cases?
  **A:** When the statement naturally splits into distinct scenarios
* **Q:** What must be shown in a constructive existence proof?
  **A:** An explicit example satisfying the property

## 12. Common Problems and Solutions

**Problem 1:** Prove that if n is an integer, then n² + n is even.

**Solution:**
**Case 1:** n is even, so n = 2k
n² + n = (2k)² + 2k = 4k² + 2k = 2(2k² + k), which is even.

**Case 2:** n is odd, so n = 2k + 1
n² + n = (2k+1)² + (2k+1) = 4k² + 4k + 1 + 2k + 1 = 4k² + 6k + 2 = 2(2k² + 3k + 1), which is even.

Both cases give even result. ∎

**Problem 2:** Prove that product of two consecutive integers is even.

**Solution:**
Let n and n+1 be consecutive integers.

**Case 1:** n is even, so n = 2k.
Then n(n+1) = 2k(n+1) = 2[k(n+1)], which is even.

**Case 2:** n is odd, so n+1 is even, say n+1 = 2k.
Then n(n+1) = n(2k) = 2(nk), which is even.

Either way, product is even. ∎

## 13. Key Takeaways

1. ✅ A proof is a logical argument establishing truth beyond doubt
2. ✅ Direct proof: assume hypothesis, derive conclusion
3. ✅ Proof by cases: split into exhaustive cases
4. ✅ Constructive proof: build explicit example
5. ✅ Contrapositive: prove ¬Q ⇒ ¬P instead of P ⇒ Q
6. ✅ Choose technique based on statement structure
7. ✅ Every step must be justified logically

## 14. Summary

Mathematical proofs provide certainty in mathematics and computer science. Various proof techniques—direct proof, proof by cases, constructive proof, contrapositive, and induction—offer different approaches depending on the statement structure. Mastering these techniques is essential for algorithm analysis, program verification, and theoretical computer science.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 04: Natural Numbers](../Module_01_Set_Theory_and_Relations/Chapter_04_Natural_Numbers.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 06: Proof by Counter-example ➡️](Chapter_06_Proof_by_Counter_Example.md)

</div>
