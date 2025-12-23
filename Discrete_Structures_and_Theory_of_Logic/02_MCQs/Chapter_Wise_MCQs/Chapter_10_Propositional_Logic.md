# Chapter 10: Propositional Logic - MCQs

## Level 1: Basic / Conceptual

**Q1. A proposition is:**

A. A question  
B. A declarative statement that is either true or false  
C. An imperative sentence  
D. Always true

**Correct Answer:** B  
**Explanation:**  
A proposition (or statement) is a declarative sentence that has a definite truth value—it is either true or false, but not both. Questions, commands, and opinions are not propositions.  
**Difficulty Level:** Easy

---

**Q2. The negation of proposition p is denoted by:**

A. p'  
B. ¬p or ~p  
C. p⁻¹  
D. p*

**Correct Answer:** B  
**Explanation:**  
Negation is denoted by ¬p or ~p (read as "not p"). If p is true, ¬p is false, and vice versa.  
**Difficulty Level:** Easy

---

**Q3. The conjunction p ∧ q is true when:**

A. At least one of p or q is true  
B. Both p and q are true  
C. p is false  
D. q is false

**Correct Answer:** B  
**Explanation:**  
Conjunction p ∧ q (read "p and q") is true only when both p and q are true. If either is false, the conjunction is false.  
**Difficulty Level:** Easy

---

**Q4. The disjunction p ∨ q is true when:**

A. Both p and q are false  
B. At least one of p or q is true  
C. Only p is true  
D. Only q is true

**Correct Answer:** B  
**Explanation:**  
Disjunction p ∨ q (read "p or q") is true when at least one of p or q (or both) is true. It's false only when both are false.  
**Difficulty Level:** Easy

---

**Q5. The conditional p → q is false only when:**

A. p is false and q is true  
B. p is true and q is false  
C. Both are true  
D. Both are false

**Correct Answer:** B  
**Explanation:**  
The conditional "if p then q" (p → q) is false only when the hypothesis p is true but the conclusion q is false. In all other cases, it's true.  
**Difficulty Level:** Easy

---

**Q6. The biconditional p ↔ q is true when:**

A. p and q have the same truth value  
B. p and q have different truth values  
C. p is true  
D. q is false

**Correct Answer:** A  
**Explanation:**  
The biconditional p ↔ q (read "p if and only if q") is true when p and q have the same truth value—both true or both false.  
**Difficulty Level:** Easy

---

**Q7. A tautology is a proposition that is:**

A. Always false  
B. Always true  
C. Sometimes true  
D. Undecidable

**Correct Answer:** B  
**Explanation:**  
A tautology is a compound proposition that is true for all possible truth value assignments to its propositional variables. Example: p ∨ ¬p.  
**Difficulty Level:** Easy

---

**Q8. A contradiction is a proposition that is:**

A. Always true  
B. Always false  
C. Sometimes true  
D. A tautology

**Correct Answer:** B  
**Explanation:**  
A contradiction is a compound proposition that is false for all possible truth value assignments. Example: p ∧ ¬p.  
**Difficulty Level:** Easy

---

**Q9. Two propositions are logically equivalent if:**

A. They have different truth tables  
B. They have the same truth table  
C. One is true and one is false  
D. They use different variables

**Correct Answer:** B  
**Explanation:**  
Propositions are logically equivalent (denoted ≡ or ⇔) if they have identical truth values for all possible assignments. Example: p → q ≡ ¬p ∨ q.  
**Difficulty Level:** Easy

---

**Q10. De Morgan's Law states: ¬(p ∧ q) is equivalent to:**

A. ¬p ∧ ¬q  
B. ¬p ∨ ¬q  
C. p ∨ q  
D. p ∧ q

**Correct Answer:** B  
**Explanation:**  
De Morgan's Laws: ¬(p ∧ q) ≡ ¬p ∨ ¬q and ¬(p ∨ q) ≡ ¬p ∧ ¬q. The negation of "and" is "or" (with negated components), and vice versa.  
**Difficulty Level:** Easy

---

**Q11. The converse of p → q is:**

A. q → p  
B. ¬p → ¬q  
C. ¬q → ¬p  
D. p ∧ q

**Correct Answer:** A  
**Explanation:**  
The converse swaps the hypothesis and conclusion: the converse of p → q is q → p. Note: a statement and its converse are NOT logically equivalent.  
**Difficulty Level:** Easy

---

**Q12. The contrapositive of p → q is:**

A. q → p  
B. ¬p → ¬q  
C. ¬q → ¬p  
D. p ∨ q

**Correct Answer:** C  
**Explanation:**  
The contrapositive negates and swaps: the contrapositive of p → q is ¬q → ¬p. A statement and its contrapositive ARE logically equivalent.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q13. Evaluate (T ∧ F) ∨ T:**

A. True  
B. False  
C. Undecidable  
D. Invalid

**Correct Answer:** A  
**Explanation:**  
(T ∧ F) = F (conjunction requires both true). Then F ∨ T = T (disjunction requires at least one true).  
**Difficulty Level:** Medium

---

**Q14. If p is false and q is true, what is the truth value of p → q?**

A. True  
B. False  
C. Undecidable  
D. Invalid

**Correct Answer:** A  
**Explanation:**  
When p is false (hypothesis false), the conditional p → q is automatically true regardless of q's value. This is called "vacuous truth."  
**Difficulty Level:** Medium

---

**Q15. Which of the following is a tautology?**

A. p ∧ ¬p  
B. p ∨ ¬p  
C. p → ¬p  
D. p ∧ q

**Correct Answer:** B  
**Explanation:**  
p ∨ ¬p is the Law of Excluded Middle—a tautology because either p is true or ¬p is true. A is a contradiction, C and D are contingent.  
**Difficulty Level:** Medium

---

**Q16. The proposition p → q is logically equivalent to:**

A. ¬p ∨ q  
B. p ∨ ¬q  
C. p ∧ q  
D. ¬p ∧ ¬q

**Correct Answer:** A  
**Explanation:**  
p → q ≡ ¬p ∨ q. This equivalence is fundamental: "if p then q" means "not p or q" (or both).  
**Difficulty Level:** Medium

---

**Q17. If p ↔ q is true, and q is false, then p is:**

A. True  
B. False  
C. Undecidable  
D. Not related to q

**Correct Answer:** B  
**Explanation:**  
Biconditional p ↔ q is true when p and q have the same truth value. If q is false and the biconditional is true, then p must also be false.  
**Difficulty Level:** Medium

---

**Q18. The dual of (p ∧ q) ∨ r is:**

A. (p ∨ q) ∧ r  
B. (p ∧ q) ∧ r  
C. (p ∨ q) ∨ r  
D. ¬(p ∧ q) ∨ r

**Correct Answer:** A  
**Explanation:**  
The dual is obtained by swapping ∧ with ∨ (and vice versa), and swapping T with F (and vice versa) if they appear. The dual of (p ∧ q) ∨ r is (p ∨ q) ∧ r.  
**Difficulty Level:** Medium

---

**Q19. The proposition ¬(p → q) is equivalent to:**

A. p ∧ ¬q  
B. ¬p ∧ q  
C. ¬p ∨ ¬q  
D. p ∨ q

**Correct Answer:** A  
**Explanation:**  
Since p → q ≡ ¬p ∨ q, we have ¬(p → q) ≡ ¬(¬p ∨ q) ≡ p ∧ ¬q (by De Morgan's Law).  
**Difficulty Level:** Medium

---

**Q20. A satisfiable proposition is one that:**

A. Is always true (tautology)  
B. Can be true for at least one truth assignment  
C. Is always false (contradiction)  
D. Has no truth value

**Correct Answer:** B  
**Explanation:**  
A proposition is satisfiable if there exists at least one truth assignment that makes it true. Tautologies are satisfiable, contradictions are not.  
**Difficulty Level:** Medium

---

**Q21. Modus Ponens is the inference rule:**

A. p → q, q ⊢ p  
B. p → q, p ⊢ q  
C. p → q, ¬q ⊢ ¬p  
D. p ∨ q, ¬p ⊢ q

**Correct Answer:** B  
**Explanation:**  
Modus Ponens: If p → q is true and p is true, then we can conclude q is true. It's one of the most fundamental inference rules.  
**Difficulty Level:** Medium

---

**Q22. Modus Tollens is the inference rule:**

A. p → q, p ⊢ q  
B. p → q, ¬q ⊢ ¬p  
C. p → q, q ⊢ p  
D. p ∨ q, ¬p ⊢ q

**Correct Answer:** B  
**Explanation:**  
Modus Tollens: If p → q is true and q is false (¬q), then we can conclude p is false (¬p). It uses the contrapositive.  
**Difficulty Level:** Medium

---

**Q23. The Disjunctive Syllogism states:**

A. p → q, q ⊢ p  
B. p ∨ q, ¬p ⊢ q  
C. p ∧ q ⊢ p  
D. p ⊢ p ∨ q

**Correct Answer:** B  
**Explanation:**  
Disjunctive Syllogism: If p ∨ q is true and p is false (¬p), then q must be true. We eliminate the false disjunct.  
**Difficulty Level:** Medium

---

**Q24. Convert to CNF (Conjunctive Normal Form): (p ∨ q) ∧ r**

A. It's already in CNF  
B. (p ∧ r) ∨ (q ∧ r)  
C. p ∨ q ∨ r  
D. p ∧ q ∧ r

**Correct Answer:** A  
**Explanation:**  
CNF is a conjunction of disjunctions (clauses). (p ∨ q) ∧ r is already in CNF: it's a conjunction of two clauses: (p ∨ q) and r (which is a single-literal clause).  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q25. Statement I: If p → q and q → r are both true, then p → r is true.**  
**Statement II: This is called Hypothetical Syllogism.**

A. Only Statement I is correct  
B. Only Statement II is correct  
C. Both statements are correct  
D. Neither statement is correct

**Correct Answer:** C  
**Explanation:**  
Both are correct. Hypothetical Syllogism states: (p → q) ∧ (q → r) ⊢ p → r. This is the transitivity of implication and a fundamental inference rule.  
**Difficulty Level:** Hard

---

**Q26. The SAT problem (Boolean satisfiability) is:**

A. In P (polynomial time)  
B. NP-complete  
C. Undecidable  
D. In constant time

**Correct Answer:** B  
**Explanation:**  
SAT is the first problem proven to be NP-complete (Cook-Levin theorem). It asks whether a Boolean formula can be satisfied by some truth assignment.  
**Difficulty Level:** Hard

---

**Q27. A Horn clause is:**

A. Any CNF clause  
B. A clause with at most one positive literal  
C. A clause with all positive literals  
D. A tautology

**Correct Answer:** B  
**Explanation:**  
A Horn clause is a disjunction with at most one positive literal (and any number of negated literals). Horn clauses are important because satisfiability can be decided in linear time.  
**Difficulty Level:** Hard

---

**Q28. The Sheffer stroke (NAND, ↑) p ↑ q is equivalent to:**

A. p ∧ q  
B. p ∨ q  
C. ¬(p ∧ q)  
D. p → q

**Correct Answer:** C  
**Explanation:**  
The Sheffer stroke p ↑ q (NAND) means ¬(p ∧ q). NAND is functionally complete—all other logical operations can be expressed using only NAND.  
**Difficulty Level:** Hard

---

**Q29. The resolution principle for {p ∨ q, ¬q ∨ r} produces:**

A. p ∨ r  
B. q ∨ r  
C. p ∧ r  
D. ¬p ∨ ¬r

**Correct Answer:** A  
**Explanation:**  
Resolution: from clauses (p ∨ q) and (¬q ∨ r), we can eliminate q to get (p ∨ r). This is a fundamental inference rule used in automated theorem proving.  
**Difficulty Level:** Hard

---

**Q30. Quantifier equivalence: ¬(∀x P(x)) is equivalent to:**

A. ∀x ¬P(x)  
B. ∃x ¬P(x)  
C. ∃x P(x)  
D. ¬∃x P(x)

**Correct Answer:** B  
**Explanation:**  
De Morgan's Law for quantifiers: ¬(∀x P(x)) ≡ ∃x ¬P(x). "Not all x satisfy P" means "there exists an x that doesn't satisfy P."  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 09 MCQs](Chapter_09_Lattices.md) | [🏠 MCQs Home](../README.md) | [Next: Chapter 11 MCQs ➡️](Chapter_11_Trees.md)

</div>
