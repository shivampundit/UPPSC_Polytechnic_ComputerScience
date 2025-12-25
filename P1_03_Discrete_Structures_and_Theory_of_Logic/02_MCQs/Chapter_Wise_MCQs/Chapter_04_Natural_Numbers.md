# Chapter 04: Natural Numbers - MCQs

## Level 1: Basic / Conceptual

**Q1. The set of natural numbers ℕ is:**

A. {0, 1, 2, 3, ...}  
B. {1, 2, 3, 4, ...}  
C. {..., -2, -1, 0, 1, 2, ...}  
D. {-1, -2, -3, ...}

**Correct Answer:** B  
**Explanation:**  
Natural numbers are the positive integers starting from 1: ℕ = {1, 2, 3, 4, ...}. Some definitions include 0, making it ℕ₀ = {0, 1, 2, 3, ...}, but the standard definition excludes 0.  
**Difficulty Level:** Easy

---

**Q2. The principle of mathematical induction is used to prove statements about:**

A. All real numbers  
B. Natural numbers  
C. Complex numbers  
D. Rational numbers only

**Correct Answer:** B  
**Explanation:**  
Mathematical induction is a proof technique specifically designed for proving statements about natural numbers (or integers ≥ some starting value). It relies on the well-ordering principle of natural numbers.  
**Difficulty Level:** Easy

---

**Q3. In a proof by induction, the base case verifies:**

A. The statement for all n  
B. The statement for n = 1 (or initial value)  
C. The inductive step  
D. The statement for n = k + 1

**Correct Answer:** B  
**Explanation:**  
The base case is the first step in induction where we verify the statement is true for the initial value, typically n = 1 or n = 0.  
**Difficulty Level:** Easy

---

**Q4. In the inductive step of mathematical induction, we assume:**

A. The statement is true for all n  
B. The statement is true for n = k (inductive hypothesis)  
C. The statement is false for n = k  
D. Nothing is assumed

**Correct Answer:** B  
**Explanation:**  
In the inductive step, we assume the statement holds for some arbitrary natural number k (this is called the inductive hypothesis), and then prove it holds for k + 1.  
**Difficulty Level:** Easy

---

**Q5. The sum of first n natural numbers 1 + 2 + 3 + ... + n equals:**

A. n²  
B. n(n-1)/2  
C. n(n+1)/2  
D. 2n

**Correct Answer:** C  
**Explanation:**  
The sum of first n natural numbers is given by the formula: 1 + 2 + 3 + ... + n = n(n+1)/2. This can be proved using mathematical induction or using Gauss's clever observation.  
**Difficulty Level:** Easy

---

**Q6. The Well-Ordering Principle states that:**

A. Natural numbers are infinite  
B. Every non-empty subset of ℕ has a smallest element  
C. Natural numbers are countable  
D. All natural numbers are positive

**Correct Answer:** B  
**Explanation:**  
The Well-Ordering Principle states that every non-empty subset of natural numbers has a least element. This property is fundamental and equivalent to the principle of mathematical induction.  
**Difficulty Level:** Easy

---

**Q7. Strong induction differs from regular induction in:**

A. The base case  
B. The inductive hypothesis assumes truth for all values ≤ k  
C. It cannot prove the same statements  
D. It's only for even numbers

**Correct Answer:** B  
**Explanation:**  
In strong induction, the inductive hypothesis assumes the statement is true for all natural numbers up to and including k, not just for k. This makes it more powerful for certain proofs.  
**Difficulty Level:** Easy

---

**Q8. The principle of complete induction is:**

A. Weaker than ordinary induction  
B. The same as strong induction  
C. Only applicable to prime numbers  
D. Different from mathematical induction

**Correct Answer:** B  
**Explanation:**  
Complete induction (or course-of-values induction) is another name for strong induction. Both allow assuming the statement holds for all values up to k when proving for k + 1.  
**Difficulty Level:** Easy

---

**Q9. The recursion principle for natural numbers allows:**

A. Defining functions by specifying base case and recursive step  
B. Only linear definitions  
C. Proving statements without induction  
D. Defining only arithmetic operations

**Correct Answer:** A  
**Explanation:**  
The recursion principle allows us to define functions on natural numbers by giving a base value and a rule for computing f(n+1) from f(n). Examples include factorial and Fibonacci sequences.  
**Difficulty Level:** Easy

---

**Q10. The factorial function n! is defined recursively as:**

A. n! = n × (n-1)  
B. n! = n × (n-1)! with 0! = 1  
C. n! = n²  
D. n! = 2ⁿ

**Correct Answer:** B  
**Explanation:**  
The factorial is defined recursively: 0! = 1 (base case), and n! = n × (n-1)! for n > 0. This gives 1! = 1, 2! = 2, 3! = 6, etc.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q11. Prove by induction: 1 + 2 + ... + n = n(n+1)/2. In the inductive step, if 1 + 2 + ... + k = k(k+1)/2, what should we prove?**

A. 1 + 2 + ... + k + (k+1) = k(k+1)/2  
B. 1 + 2 + ... + k + (k+1) = (k+1)(k+2)/2  
C. k + (k+1) = (k+1)(k+2)/2  
D. 1 + 2 + ... + k = (k+1)(k+2)/2

**Correct Answer:** B  
**Explanation:**  
In the inductive step, we need to show the statement holds for n = k+1. So we must prove: 1 + 2 + ... + k + (k+1) = (k+1)(k+2)/2, which can be derived from the inductive hypothesis.  
**Difficulty Level:** Medium

---

**Q12. The sum of first n odd numbers 1 + 3 + 5 + ... + (2n-1) equals:**

A. n²  
B. n(n+1)  
C. 2n - 1  
D. n(2n-1)

**Correct Answer:** A  
**Explanation:**  
The sum of first n odd numbers equals n². For example: 1 = 1², 1+3 = 4 = 2², 1+3+5 = 9 = 3². This can be proved by mathematical induction.  
**Difficulty Level:** Medium

---

**Q13. Using strong induction to prove all integers n ≥ 2 can be factored into primes, the base case is:**

A. n = 0  
B. n = 1  
C. n = 2  
D. All primes

**Correct Answer:** C  
**Explanation:**  
For this problem, the base case is n = 2, which is itself prime and thus has a prime factorization. We then use strong induction assuming all numbers from 2 to k have prime factorizations to prove it for k+1.  
**Difficulty Level:** Medium

---

**Q14. The Fibonacci sequence is defined by F(0) = 0, F(1) = 1, F(n) = F(n-1) + F(n-2). What is F(5)?**

A. 3  
B. 5  
C. 8  
D. 13

**Correct Answer:** B  
**Explanation:**  
Computing recursively: F(0)=0, F(1)=1, F(2)=1, F(3)=2, F(4)=3, F(5)=5. Each term is the sum of the two preceding terms.  
**Difficulty Level:** Medium

---

**Q15. To prove by induction that 2ⁿ > n for all n ≥ 1, the base case verification shows:**

A. 2¹ > 1  
B. 2⁰ > 0  
C. 2² > 2  
D. 2ⁿ > n for all n

**Correct Answer:** A  
**Explanation:**  
The base case is n = 1, where we check 2¹ > 1, which is true (2 > 1). This establishes the foundation for the inductive proof.  
**Difficulty Level:** Medium

---

**Q16. The principle of mathematical induction is logically equivalent to:**

A. The Archimedean property  
B. The Well-Ordering Principle  
C. The Completeness axiom  
D. Fermat's Little Theorem

**Correct Answer:** B  
**Explanation:**  
The Principle of Mathematical Induction and the Well-Ordering Principle are logically equivalent—each can be derived from the other. They are both fundamental properties of natural numbers.  
**Difficulty Level:** Medium

---

**Q17. The sum formula ∑(i=1 to n) i² = n(n+1)(2n+1)/6 can be proved by:**

A. Mathematical induction  
B. Contradiction  
C. Contrapositive  
D. Direct proof only

**Correct Answer:** A  
**Explanation:**  
This formula is typically proved using mathematical induction. The base case checks n=1, and the inductive step shows if it holds for k, then it holds for k+1 by adding (k+1)² to both sides.  
**Difficulty Level:** Medium

---

**Q18. A recursive definition must have:**

A. Only a recursive case  
B. Only a base case  
C. Both a base case and a recursive case  
D. Neither base nor recursive case

**Correct Answer:** C  
**Explanation:**  
A proper recursive definition must have: (1) a base case (stopping condition) to prevent infinite recursion, and (2) a recursive case that reduces the problem toward the base case.  
**Difficulty Level:** Medium

---

**Q19. Which statement requires strong induction rather than ordinary induction?**

A. Sum of first n numbers  
B. Every integer ≥ 2 can be written as a product of primes  
C. 2ⁿ > n for all n ≥ 1  
D. n! > 2ⁿ for n ≥ 4

**Correct Answer:** B  
**Explanation:**  
The fundamental theorem of arithmetic (prime factorization) typically requires strong induction because proving it for k+1 may require using the statement for multiple previous values, not just k.  
**Difficulty Level:** Medium

---

**Q20. In a proof by induction, if the base case fails, then:**

A. The statement is false  
B. We can still try the inductive step  
C. The statement might still be true  
D. We should use strong induction instead

**Correct Answer:** A  
**Explanation:**  
If the base case fails, the statement is false for at least that initial value, so the entire induction proof fails. Both the base case and inductive step must succeed for induction to prove the statement.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Statement I: Every statement provable by ordinary induction can also be proved by strong induction.**  
**Statement II: Every statement provable by strong induction can also be proved by ordinary induction.**

A. Only Statement I is correct  
B. Only Statement II is correct  
C. Both statements are correct  
D. Neither statement is correct

**Correct Answer:** C  
**Explanation:**  
Both statements are correct. Ordinary induction and strong induction are logically equivalent—they can prove exactly the same set of statements. Strong induction is sometimes more convenient, but not more powerful.  
**Difficulty Level:** Hard

---

**Q22. The Tower of Hanoi problem with n disks requires a minimum of how many moves?**

A. n²  
B. 2ⁿ - 1  
C. n!  
D. 2ⁿ

**Correct Answer:** B  
**Explanation:**  
The minimum number of moves for n disks is 2ⁿ - 1. This can be proved by induction on n. With the recursive solution T(n) = 2T(n-1) + 1 and T(1) = 1, we get T(n) = 2ⁿ - 1.  
**Difficulty Level:** Hard

---

**Q23. Consider proving ∑(i=1 to n) i³ = [n(n+1)/2]². In the inductive step, adding (k+1)³ to k²(k+1)²/4 should yield:**

A. (k+1)²(k+2)²/4  
B. k(k+1)²(k+2)/4  
C. (k+1)³(k+2)/4  
D. (k+1)²/4

**Correct Answer:** A  
**Explanation:**  
When proving for k+1, we need to show ∑(i=1 to k+1) i³ = [(k+1)(k+2)/2]² = (k+1)²(k+2)²/4. Starting from the hypothesis and adding (k+1)³ should yield this.  
**Difficulty Level:** Hard

---

**Q24. Which of the following cannot be proved by simple mathematical induction?**

A. All horses are the same color (a famous false statement)  
B. ∑(i=1 to n) i = n(n+1)/2  
C. n! > 2ⁿ for n ≥ 4  
D. 2ⁿ > n² for sufficiently large n

**Correct Answer:** A  
**Explanation:**  
The "all horses are the same color" is a famous example of a flawed induction proof. The error is in the inductive step, which fails for small n. This demonstrates that induction must be applied carefully.  
**Difficulty Level:** Hard

---

**Q25. The Ackermann function A(m,n) is defined recursively with multiple parameters. It demonstrates:**

A. All recursive functions can be evaluated quickly  
B. Some recursive functions grow faster than any primitive recursive function  
C. Induction only works on single variables  
D. Natural numbers are bounded

**Correct Answer:** B  
**Explanation:**  
The Ackermann function is a famous example of a total computable function that grows faster than any primitive recursive function. It demonstrates the power and complexity of recursion beyond simple cases, and requires sophisticated analysis.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 03 MCQs](Chapter_03_Functions.md) | [🏠 MCQs Home](../README.md) | [Next: Chapter 05 MCQs ➡️](Chapter_05_Proof_Methods.md)

</div>
