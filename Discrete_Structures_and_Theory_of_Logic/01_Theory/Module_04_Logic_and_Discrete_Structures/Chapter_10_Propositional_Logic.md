# Chapter 10: Propositional Logic

## 1. Chapter Objective
To understand propositional logic, logical connectives, truth tables, and logical equivalences as foundations for reasoning and proof in mathematics and computer science.

## 2. Syllabus Coverage
* **Topic:** Propositional Logic
* **Module:** 04 (Logic and Discrete Structures)

## 3. Conceptual Introduction
Propositional logic (also called Boolean logic or sentential logic) is the study of propositions and their combinations using logical operators. It forms the foundation of mathematical reasoning, digital circuits, and program verification.

* **The Big Picture:** Logic is the language of precise reasoning. Every conditional statement in programming, every circuit design, every proof—all use propositional logic.
* **Why Logic Matters:** Debugging code, designing circuits, verifying software, building AI systems—all require understanding of logical reasoning. Propositional logic is where it all begins.

## 4. Core Theory Explanation

### A. Propositions

**Proposition:** A declarative statement that is either true (T) or false (F), but not both.

**Examples of Propositions:**
- "2 + 2 = 4" (True)
- "Python is a programming language" (True)
- "5 is an even number" (False)

**Not Propositions:**
- "Close the door!" (command)
- "Is it raining?" (question)
- "x > 5" (depends on x, not a complete statement)

**Notation:**
- Use letters p, q, r, s, ... to denote propositions
- T or 1 for True
- F or 0 for False

### B. Logical Connectives

| Connective | Symbol | Name | Read as |
|:-----------|:-------|:-----|:--------|
| ¬ | NOT | Negation | "not p" |
| ∧ | AND | Conjunction | "p and q" |
| ∨ | OR | Disjunction | "p or q" |
| → | IMPLIES | Conditional | "if p then q" |
| ↔ | IFF | Biconditional | "p if and only if q" |
| ⊕ | XOR | Exclusive OR | "p xor q" |

### C. Truth Tables

**Negation (¬):**
| p | ¬p |
|---|---|
| T | F |
| F | T |

**Conjunction (∧):**
| p | q | p ∧ q |
|---|---|--------|
| T | T | T |
| T | F | F |
| F | T | F |
| F | F | F |

**Disjunction (∨):**
| p | q | p ∨ q |
|---|---|--------|
| T | T | T |
| T | F | T |
| F | T | T |
| F | F | F |

**Conditional (→):**
| p | q | p → q |
|---|---|--------|
| T | T | T |
| T | F | F |
| F | T | T |
| F | F | T |

**Note:** "If p then q" is only false when p is true and q is false!

**Biconditional (↔):**
| p | q | p ↔ q |
|---|---|--------|
| T | T | T |
| T | F | F |
| F | T | F |
| F | F | T |

**XOR (⊕):**
| p | q | p ⊕ q |
|---|---|--------|
| T | T | F |
| T | F | T |
| F | T | T |
| F | F | F |

### D. Tautologies, Contradictions, Contingencies

**Tautology:** Always true regardless of truth values of variables
- Example: p ∨ ¬p (always T)

**Contradiction:** Always false
- Example: p ∧ ¬p (always F)

**Contingency:** Sometimes true, sometimes false
- Example: p ∨ q

### E. Logical Equivalences

Two propositions are **logically equivalent** (≡) if they have the same truth table.

**Important Equivalences:**

| Law | Equivalence |
|:----|:------------|
| **Identity** | p ∧ T ≡ p, p ∨ F ≡ p |
| **Domination** | p ∨ T ≡ T, p ∧ F ≡ F |
| **Idempotent** | p ∨ p ≡ p, p ∧ p ≡ p |
| **Double Negation** | ¬(¬p) ≡ p |
| **Commutative** | p ∨ q ≡ q ∨ p, p ∧ q ≡ q ∧ p |
| **Associative** | (p ∨ q) ∨ r ≡ p ∨ (q ∨ r) |
| **Distributive** | p ∧ (q ∨ r) ≡ (p ∧ q) ∨ (p ∧ r) |
| **De Morgan's** | ¬(p ∨ q) ≡ ¬p ∧ ¬q, ¬(p ∧ q) ≡ ¬p ∨ ¬q |
| **Absorption** | p ∨ (p ∧ q) ≡ p, p ∧ (p ∨ q) ≡ p |
| **Negation** | p ∨ ¬p ≡ T, p ∧ ¬p ≡ F |
| **Conditional** | p → q ≡ ¬p ∨ q |
| **Contrapositive** | p → q ≡ ¬q → ¬p |
| **Biconditional** | p ↔ q ≡ (p → q) ∧ (q → p) |

### F. Normal Forms

**Literal:** Variable or its negation (p or ¬p)

**Conjunctive Normal Form (CNF):**
Conjunction of disjunctions: (p ∨ q) ∧ (¬p ∨ r)

**Disjunctive Normal Form (DNF):**
Disjunction of conjunctions: (p ∧ q) ∨ (¬p ∧ r)

### G. Rules of Inference

**Valid Arguments:**

| Rule | Form | Name |
|:-----|:-----|:-----|
| p, p → q ⊢ q | Modus Ponens | Direct reasoning |
| ¬q, p → q ⊢ ¬p | Modus Tollens | Indirect reasoning |
| p ∨ q, ¬p ⊢ q | Disjunctive Syllogism | Elimination |
| p ⊢ p ∨ q | Addition | Weakening |
| p ∧ q ⊢ p | Simplification | And-elimination |
| p, q ⊢ p ∧ q | Conjunction | And-introduction |

## 5. Solved Examples

**Example 1:** Construct truth table for (p → q) ∧ (q → r)

| p | q | r | p→q | q→r | (p→q)∧(q→r) |
|---|---|---|-----|-----|-------------|
| T | T | T | T | T | T |
| T | T | F | T | F | F |
| T | F | T | F | T | F |
| T | F | F | F | T | F |
| F | T | T | T | T | T |
| F | T | F | T | F | F |
| F | F | T | T | T | T |
| F | F | F | T | T | T |

**Example 2:** Prove ¬(p → q) ≡ p ∧ ¬q using truth table

| p | q | p→q | ¬(p→q) | ¬q | p∧¬q |
|---|---|-----|--------|----|----- |
| T | T | T | F | F | F |
| T | F | F | T | T | T |
| F | T | T | F | F | F |
| F | F | T | F | T | F |

Columns 4 and 6 match, so ¬(p → q) ≡ p ∧ ¬q ✓

**Example 3:** Show that ((p → q) ∧ (q → r)) → (p → r) is a tautology

Using logical equivalences:
((¬p ∨ q) ∧ (¬q ∨ r)) → (¬p ∨ r)
≡ ¬((¬p ∨ q) ∧ (¬q ∨ r)) ∨ (¬p ∨ r)
≡ (p ∧ ¬q) ∨ (q ∧ ¬r) ∨ (¬p ∨ r)
... [further simplification shows it's always T]

## 6. Applications in Computer Science

1. **Digital Circuits:** AND, OR, NOT gates implement logical operations
2. **Programming:** if-then-else statements use conditional logic
3. **Databases:** SQL queries use logical operators (AND, OR, NOT)
4. **AI:** Expert systems and reasoning engines
5. **Verification:** Model checking and theorem proving
6. **Compilers:** Optimizing boolean expressions

## 7. Exam-Oriented Highlights

* **V. Imp:** p → q is false only when p is true and q is false
* **V. Imp:** De Morgan's Laws: ¬(p∨q) ≡ ¬p∧¬q, ¬(p∧q) ≡ ¬p∨¬q
* **V. Imp:** p → q ≡ ¬p ∨ q
* **V. Imp:** Tautology is always true, contradiction is always false
* **Q:** What's the contrapositive of p → q?
  **A:** ¬q → ¬p

## 8. Key Takeaways

1. ✅ Proposition is a statement that's either true or false
2. ✅ Five main connectives: ¬, ∧, ∨, →, ↔
3. ✅ Truth tables determine truth values of compound propositions
4. ✅ Tautology is always true, contradiction is always false
5. ✅ Logical equivalences allow simplification of expressions
6. ✅ Rules of inference enable valid logical reasoning

## 9. Summary

Propositional logic provides the foundation for mathematical reasoning and computer science. Understanding propositions, logical connectives, truth tables, and logical equivalences is essential for proof writing, circuit design, and program verification. Mastering propositional logic enables precise reasoning about statements and their relationships.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 09: Lattices](../Module_03_Algebraic_Structures/Chapter_09_Lattices.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 11: Trees ➡️](Chapter_11_Trees.md)

</div>
