# Chapter 07: Proof by Contradiction - MCQs

## Level 1: Basic / Conceptual

**Q1. Proof by contradiction starts by assuming:**

A. The statement is true  
B. The statement is false (negation of what we want to prove)  
C. A related statement is true  
D. Nothing needs to be assumed

**Correct Answer:** B  
**Explanation:**  
In proof by contradiction (reductio ad absurdum), we assume the negation of what we want to prove, then derive a logical contradiction, concluding our assumption must be false and the original statement true.  
**Difficulty Level:** Easy

---

**Q2. A proof by contradiction concludes when:**

A. We prove the statement directly  
B. We derive a logical contradiction  
C. We find a counterexample  
D. We complete the inductive step

**Correct Answer:** B  
**Explanation:**  
When we derive a contradiction (a statement that is both true and false, or violates known facts), we conclude our initial assumption was wrong, thus proving the original statement.  
**Difficulty Level:** Easy

---

**Q3. Proof by contradiction is also known as:**

A. Direct proof  
B. Reductio ad absurdum  
C. Proof by induction  
D. Constructive proof

**Correct Answer:** B  
**Explanation:**  
"Reductio ad absurdum" (Latin for "reduction to absurdity") is another name for proof by contradiction, where we reduce an assumption to an absurd or contradictory conclusion.  
**Difficulty Level:** Easy

---

**Q4. To prove "√2 is irrational" by contradiction, we assume:**

A. √2 is irrational  
B. √2 is rational  
C. √2 = 2  
D. √2 doesn't exist

**Correct Answer:** B  
**Explanation:**  
We assume the opposite of what we want to prove: assume √2 is rational (√2 = p/q in lowest terms), then derive a contradiction.  
**Difficulty Level:** Easy

---

**Q5. A contradiction occurs when:**

A. A statement is true  
B. A statement is proven  
C. A statement and its negation are both true  
D. A statement is false

**Correct Answer:** C  
**Explanation:**  
A contradiction is a logical impossibility where both a statement and its negation appear to be true simultaneously (like "P and not P"), which cannot happen.  
**Difficulty Level:** Easy

---

**Q6. Proof by contradiction is particularly useful for proving:**

A. Constructive existence statements  
B. Computational formulas  
C. Negative statements like "X does not exist" or "X is impossible"  
D. Inductive statements

**Correct Answer:** C  
**Explanation:**  
Proof by contradiction excels at proving impossibility or non-existence because directly proving "something doesn't exist" is often harder than assuming it exists and deriving a contradiction.  
**Difficulty Level:** Easy

---

**Q7. In proving "There are infinitely many primes" by contradiction, we assume:**

A. There are infinitely many primes  
B. There are finitely many primes  
C. Primes don't exist  
D. All numbers are prime

**Correct Answer:** B  
**Explanation:**  
Euclid's proof assumes there are finitely many primes (p₁, p₂, ..., pₙ), then constructs N = p₁p₂...pₙ + 1, which can't be divisible by any of these primes, creating a contradiction.  
**Difficulty Level:** Easy

---

**Q8. The Law of Excluded Middle, essential for proof by contradiction, states:**

A. Some statements are neither true nor false  
B. Every statement is either true or false  
C. All statements are true  
D. Contradictions are allowed

**Correct Answer:** B  
**Explanation:**  
The Law of Excluded Middle states that every proposition is either true or false (no middle ground). This principle underlies proof by contradiction: if ¬P leads to contradiction, then P must be true.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q9. In the classic proof that √2 is irrational, assuming √2 = p/q (in lowest terms), we derive:**

A. p and q are both odd  
B. p and q are both even  
C. p is even and q is odd  
D. p = q

**Correct Answer:** B  
**Explanation:**  
From √2 = p/q, we get p² = 2q², so p² is even, thus p is even. Writing p = 2k gives 4k² = 2q², so q² = 2k², making q even. This contradicts "lowest terms" (both can't be even).  
**Difficulty Level:** Medium

---

**Q10. To prove "If n² is even, then n is even" by contradiction, we assume:**

A. n² is even and n is even  
B. n² is even and n is odd  
C. n² is odd and n is even  
D. n² is odd and n is odd

**Correct Answer:** B  
**Explanation:**  
We assume the hypothesis (n² is even) is true but the conclusion (n is even) is false, i.e., n is odd. Then show this leads to contradiction: odd n gives odd n², contradicting n² being even.  
**Difficulty Level:** Medium

---

**Q11. Proof by contradiction of "There is no largest prime" assumes:**

A. Primes are infinite  
B. There exists a largest prime P  
C. All numbers are prime  
D. No primes exist

**Correct Answer:** B  
**Explanation:**  
We assume there is a largest prime P, then construct a number larger than P that is prime (or not divisible by any prime ≤ P), contradicting the assumption.  
**Difficulty Level:** Medium

---

**Q12. To prove "log₂(3) is irrational" by contradiction, we would assume:**

A. log₂(3) is irrational  
B. log₂(3) = p/q for integers p, q  
C. log₂(3) doesn't exist  
D. log₂(3) = 3

**Correct Answer:** B  
**Explanation:**  
Assume log₂(3) is rational, so log₂(3) = p/q, giving 2^(p/q) = 3, or 2^p = 3^q. Since 2^p is even and 3^q is odd, this is a contradiction.  
**Difficulty Level:** Medium

---

**Q13. In proving "Between any two rational numbers exists another rational", assuming no rational exists between p and q leads to:**

A. Finding one anyway (contradiction)  
B. Proving p = q  
C. Both are irrational  
D. No contradiction

**Correct Answer:** A  
**Explanation:**  
We can always find (p+q)/2 between p and q, which is rational if p and q are. This contradicts the assumption that no rational exists between them.  
**Difficulty Level:** Medium

---

**Q14. The statement "√(2) + √(3) is irrational" can be proved by:**

A. Direct calculation  
B. Assuming it's rational and deriving contradiction  
C. Induction  
D. Counterexample

**Correct Answer:** B  
**Explanation:**  
Assume √2 + √3 = r (rational). Squaring and manipulating: 5 + 2√6 = r², giving √6 = (r²-5)/2 (rational), which contradicts that √6 is irrational.  
**Difficulty Level:** Medium

---

**Q15. Proving "There are no integer solutions to x² - y² = 10" uses:**

A. Finding solutions directly  
B. Assuming a solution exists and deriving contradiction  
C. Proof by induction  
D. It has solutions

**Correct Answer:** B  
**Explanation:**  
Assume integers x, y satisfy x² - y² = 10. Factor: (x-y)(x+y) = 10. Checking all factor pairs of 10 leads to non-integer or contradictory values, proving no integer solutions exist.  
**Difficulty Level:** Medium

---

**Q16. In proving "The set of real numbers is uncountable" (Cantor), we assume:**

A. Reals are uncountable  
B. Reals are countable  
C. Reals are finite  
D. Reals don't exist

**Correct Answer:** B  
**Explanation:**  
Cantor's diagonal argument assumes reals in (0,1) can be listed (countable), then constructs a real not in the list (contradiction), proving reals are uncountable.  
**Difficulty Level:** Medium

---

**Q17. To prove "No rational number squares to 3", we assume:**

A. √3 is irrational  
B. √3 = p/q in lowest terms  
C. 3 is irrational  
D. p² = 3

**Correct Answer:** B  
**Explanation:**  
Assume √3 is rational: √3 = p/q in lowest terms. Then p² = 3q², making p² divisible by 3, so p is divisible by 3. This eventually shows both p and q are divisible by 3 (contradiction with lowest terms).  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q18. Statement I: Proof by contradiction and proof by contrapositive are the same.**  
**Statement II: Both methods involve assuming something is false to prove the original statement.**

A. Only Statement I is correct  
B. Only Statement II is correct  
C. Both statements are correct  
D. Neither statement is correct

**Correct Answer:** D  
**Explanation:**  
Both are false. Contrapositive proves "P → Q" by proving "¬Q → ¬P" directly. Contradiction assumes ¬(P → Q), i.e., "P and ¬Q", then derives contradiction. They're related but distinct methods.  
**Difficulty Level:** Hard

---

**Q19. Proving the Halting Problem is undecidable uses contradiction by assuming:**

A. A halting decider exists  
B. No halting decider exists  
C. All programs halt  
D. No programs halt

**Correct Answer:** A  
**Explanation:**  
Turing's proof assumes a halting decider H exists, then constructs a program that creates a paradox when run on itself, contradicting H's existence. This proves the halting problem is undecidable.  
**Difficulty Level:** Hard

---

**Q20. Russell's Paradox (set of all sets not containing themselves) demonstrates:**

A. All sets contain themselves  
B. Self-referential definitions can lead to contradiction  
C. Set theory is wrong  
D. Contradictions don't exist

**Correct Answer:** B  
**Explanation:**  
Russell's Paradox shows that naive set theory allowing "the set of all sets not containing themselves" leads to contradiction (R ∈ R iff R ∉ R). This led to axiomatization of set theory to avoid such contradictions.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 06 MCQs](Chapter_06_Proof_by_Counter_Example.md) | [🏠 MCQs Home](../README.md) | [Next: Chapter 08 MCQs ➡️](Chapter_08_Algebraic_Structures.md)

</div>
