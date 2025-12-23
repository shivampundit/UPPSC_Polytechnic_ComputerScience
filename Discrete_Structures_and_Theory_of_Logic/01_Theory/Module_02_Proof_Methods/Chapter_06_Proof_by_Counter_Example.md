# Chapter 06: Proof by Counter-example

## 1. Chapter Objective
To understand how to disprove universal statements by finding counterexamples, an essential skill for testing conjectures and understanding limitations of mathematical statements.

## 2. Syllabus Coverage
* **Topic:** Proof by Counter-example
* **Module:** 02 (Proof Methods)

## 3. Conceptual Introduction
While proofs establish truth, counterexamples establish falsehood. A single counterexample is enough to disprove a universal statement, making this one of the most efficient proof techniques.

* **The Big Picture:** In mathematics and computer science, we often have conjectures that seem true. Finding counterexamples quickly shows which conjectures are false, saving time that would be wasted trying to prove false statements.
* **Why Counterexamples Matter:** In algorithm design, finding edge cases (counterexamples) prevents bugs. In mathematics, counterexamples guide us toward correct theorems.

## 4. Core Theory Explanation

### A. What is a Counterexample?

**Counterexample:** An example that shows a statement is false.

**For Universal Statements:**
To disprove "∀x, P(x)" (for all x, P(x) is true)
Find one x where P(x) is false
This shows ∃x, ¬P(x), which negates the universal statement

**Key Insight:** One counterexample is sufficient to disprove a universal claim!

### B. When to Use Counterexamples

Use counterexamples to:
1. **Disprove false conjectures**
2. **Test boundaries of theorems**
3. **Find bugs in algorithms** (edge cases)
4. **Understand limitations of statements**

**Cannot use counterexamples to:**
- Prove universal statements (one example isn't enough!)
- Disprove existential statements (would need to check all possibilities)

### C. Types of Statements and Counterexamples

| Statement Type | Can Disprove with Counterexample? | Method |
|:--------------|:---------------------------------|:-------|
| ∀x, P(x) | YES | Find one x where P(x) is false |
| ∃x, P(x) | NO | Would need to check all x |
| P ⇒ Q | YES | Find case where P is true but Q is false |
| P ⟺ Q | YES | Find case where one is true but not the other |

### D. Strategy for Finding Counterexamples

**1. Try extreme values:**
   - Very large numbers
   - Very small numbers
   - Zero
   - Negative numbers

**2. Try special cases:**
   - Even vs odd
   - Prime numbers
   - Powers of 2
   - Fractions vs integers

**3. Try boundary cases:**
   - Minimum/maximum values
   - Edge of domains

**4. Look for exceptions to rules:**
   - Think about what could go wrong
   - Consider vacuous truth cases

## 5. Visual Learning

**FLOWCHART: Disproving with Counterexample**
```
Start: Given statement ∀x, P(x)
  ↓
Suspect it might be false?
  ↓ Yes
Try extreme values (0, 1, -1, very large, very small)
  ↓
Found x where P(x) is false?
  ↓ Yes → Statement disproved! (END)
  ↓ No
Try special cases (primes, even/odd, powers)
  ↓
Found x where P(x) is false?
  ↓ Yes → Statement disproved! (END)
  ↓ No
Try boundary values
  ↓
Found x where P(x) is false?
  ↓ Yes → Statement disproved! (END)
  ↓ No
Maybe statement is true; try proving it (END)
```

**DIAGRAM DESCRIPTION: One Bad Apple**
```
Imagine a barrel with 1000 apples
Claim: "All apples are red"
Finding one green apple disproves the entire claim
That one green apple is the counterexample
```

## 6. Solved Examples

**Example 1:** Disprove: "For all integers n, n² ≥ n"

**Counterexample:**
Let n = -1
n² = (-1)² = 1
n = -1
Is 1 ≥ -1? YES

Try n = 0:
n² = 0, n = 0
Is 0 ≥ 0? YES

Hmm, let me try between 0 and 1... Oh wait, we need integers.

Actually, for all integers n, this IS true! The statement is correct.
(We couldn't find a counterexample because none exists)

**Example 2:** Disprove: "For all real numbers x, x² > x"

**Counterexample:**
Let x = 0.5
x² = 0.25
Is 0.25 > 0.5? NO!

Therefore, statement is false. 0.5 is a counterexample. ✓

**Example 3:** Disprove: "If n is prime, then n is odd"

**Counterexample:**
Let n = 2
2 is prime (only divisible by 1 and 2)
2 is even (not odd)

Therefore, statement is false. 2 is a counterexample. ✓

**Example 4:** Disprove: "All prime numbers are of the form 4k + 1 or 4k + 3"

**Counterexample:**
Let's check small primes:
- 2: 2 = 4(0) + 2 (neither form!)
- 3: 3 = 4(0) + 3 ✓
- 5: 5 = 4(1) + 1 ✓
- 7: 7 = 4(1) + 3 ✓

Therefore, statement is false. 2 is a counterexample. ✓

**Example 5:** Disprove: "For all positive integers n, n! > 2ⁿ"

**Counterexample:**
n = 1: 1! = 1, 2¹ = 2, Is 1 > 2? NO!
n = 2: 2! = 2, 2² = 4, Is 2 > 4? NO!
n = 3: 3! = 6, 2³ = 8, Is 6 > 8? NO!
n = 4: 4! = 24, 2⁴ = 16, Is 24 > 16? YES

Therefore, statement is false. n = 1, 2, or 3 are counterexamples. ✓

## 7. Famous Counterexamples in Mathematics

**1. Fermat's Conjecture on Prime Numbers:**
**Claim:** All numbers of form 2^(2ⁿ) + 1 are prime
**Counterexample:** n = 5 gives 2³² + 1 = 4,294,967,297 = 641 × 6,700,417 (not prime!)

**2. Euler's Conjecture:**
**Claim:** No three positive integers a, b, c can satisfy aⁿ + bⁿ = cⁿ for n ≥ 3
**Counterexample:** 2,682,440⁴ + 15,365,639⁴ + 18,796,760⁴ = 20,615,673⁴
(Found in 1988 using computers)

**3. Polya's Conjecture:**
**Claim:** For any n, at most half of numbers ≤ n have an odd number of prime factors
**Counterexample:** First fails at n = 906,150,257 (found in 1960)

## 8. Counterexamples in Computer Science

**1. Algorithm Bugs:**
- Testing edge cases to find where algorithm fails
- Example: Sorting algorithm failing on already-sorted arrays

**2. Data Structure Invariants:**
- Finding inputs that violate claimed properties
- Example: Hash table claiming O(1) but failing on specific key patterns

**3. Program Specifications:**
- Finding inputs where program doesn't meet specification
- This is essentially software testing!

## 9. Table: Common False Statements & Counterexamples

| False Statement | Counterexample |
|:---------------|:---------------|
| All primes are odd | 2 |
| If n² is even, then n is even | No counterexample (this is actually true!) |
| x² ≥ x for all real x | x = 0.5 (0.25 ≱ 0.5) |
| If a\|bc then a\|b or a\|c | a=6, b=2, c=3: 6\|6 but 6∤2 and 6∤3 |
| (a+b)² = a² + b² | a=1, b=1: 4 ≠ 2 |

## 10. Lecturer Notes

* **Analogy:**
  - **Universal Statement:** "All swans are white"
  - **Counterexample:** One black swan proves statement false
  - **Lesson:** One exception disproves the rule

* **Common Mistake:** Students think multiple examples prove a statement. Emphasize: examples support but don't prove; one counterexample disproves.

* **Teaching Tip:** Have students propose conjectures and challenge class to find counterexamples. Makes learning interactive and fun.

## 11. Exam-Oriented Highlights

* **V. Imp:** One counterexample is sufficient to disprove a universal statement
* **V. Imp:** Counterexamples CANNOT prove universal statements
* **V. Imp:** Try extreme and special values first when seeking counterexamples
* **Q:** How many counterexamples needed to disprove "∀x, P(x)"?
  **A:** Just ONE
* **Q:** Can you disprove "∃x, P(x)" with counterexample?
  **A:** No, you'd need to check all x to show none satisfies P(x)
* **Q:** What's a counterexample to "All odd numbers are prime"?
  **A:** 9 (odd but not prime)

## 12. Practice Problems

**Problem 1:** Disprove: "For all integers n, if n is divisible by 6, then n is divisible by 12"

**Solution:**
Counterexample: n = 6
6 is divisible by 6 ✓
6 is NOT divisible by 12 ✗
Statement disproved. ✓

**Problem 2:** Disprove: "For all real x and y, if x < y then x² < y²"

**Solution:**
Counterexample: x = -2, y = 1
-2 < 1 ✓
(-2)² = 4, 1² = 1
Is 4 < 1? NO!
Statement disproved. ✓

**Problem 3:** Disprove: "Every perfect square ends in 0, 1, 4, 5, 6, or 9"

**Solution:**
Let's check: 
1² = 1 ✓, 2² = 4 ✓, 3² = 9 ✓, 4² = 16 ✓, 5² = 25 ✓, 6² = 36 ✓, 7² = 49 ✓, 8² = 64 ✓, 9² = 81 ✓

Actually, this statement appears true! Cannot find counterexample because none exists.

## 13. Key Takeaways

1. ✅ One counterexample disproves a universal statement
2. ✅ Counterexamples are the fastest way to disprove false claims
3. ✅ Try extreme values, special cases, and boundaries
4. ✅ Examples support but don't prove universal statements
5. ✅ Counterexamples are like edge cases in software testing
6. ✅ Cannot use counterexamples to disprove existential statements
7. ✅ Famous conjectures have been disproved by counterexamples

## 14. Summary

Proof by counterexample is a powerful technique for disproving universal statements. Finding a single instance where the statement fails is sufficient to show it's false. This technique is essential for testing conjectures in mathematics and finding edge cases in algorithm design. Systematic strategies like trying extreme values, special cases, and boundary conditions help in discovering counterexamples efficiently.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 05: Proof Methods](Chapter_05_Proof_Methods.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 07: Proof by Contradiction ➡️](Chapter_07_Proof_by_Contradiction.md)

</div>
