# Chapter 09: Lattices - MCQs

## Level 1: Basic / Conceptual

**Q1. A partially ordered set (poset) (P, ≤) requires:**

A. Reflexivity, antisymmetry, and transitivity  
B. Only reflexivity  
C. Symmetry and transitivity  
D. Only transitivity

**Correct Answer:** A  
**Explanation:**  
A partial order ≤ on set P must be: reflexive (a ≤ a), antisymmetric (a ≤ b and b ≤ a implies a = b), and transitive (a ≤ b and b ≤ c implies a ≤ c).  
**Difficulty Level:** Easy

---

**Q2. In a poset (P, ≤), elements a and b are comparable if:**

A. a = b  
B. a ≤ b or b ≤ a  
C. a < b  
D. They are in different sets

**Correct Answer:** B  
**Explanation:**  
Two elements are comparable if one is related to the other: either a ≤ b or b ≤ a (or both). If neither holds, they're incomparable.  
**Difficulty Level:** Easy

---

**Q3. A total order (linear order) is a partial order where:**

A. No elements exist  
B. Every pair of elements is comparable  
C. No elements are comparable  
D. Only some elements are comparable

**Correct Answer:** B  
**Explanation:**  
A total (or linear) order is a partial order where every pair of elements is comparable. Example: the usual ≤ on real numbers.  
**Difficulty Level:** Easy

---

**Q4. A Hasse diagram represents:**

A. A graph  
B. A poset with transitive edges and reflexive loops removed  
C. A tree structure  
D. A complete graph

**Correct Answer:** B  
**Explanation:**  
A Hasse diagram is a visual representation of a poset where we omit reflexive loops and transitive edges, showing only the "direct" relationships. Elements higher in the diagram are greater.  
**Difficulty Level:** Easy

---

**Q5. A maximal element in a poset (P, ≤) is an element m where:**

A. m ≤ x for all x  
B. There is no x ≠ m with m ≤ x  
C. m is the largest element  
D. All elements equal m

**Correct Answer:** B  
**Explanation:**  
Maximal element m has no element strictly greater than it. Note: a poset can have multiple maximal elements (unlike a maximum, which is unique if it exists).  
**Difficulty Level:** Easy

---

**Q6. A greatest element (maximum) in a poset satisfies:**

A. No element is greater than it  
B. x ≤ max for all x ∈ P  
C. It's equal to all elements  
D. It doesn't exist

**Correct Answer:** B  
**Explanation:**  
A greatest element (or maximum) is an element that is greater than or equal to every element in the poset. Unlike maximal elements, a maximum is unique if it exists.  
**Difficulty Level:** Easy

---

**Q7. The least upper bound (supremum) of elements a and b is:**

A. The smallest element greater than both a and b  
B. The largest element less than both  
C. a + b  
D. Always the maximum

**Correct Answer:** A  
**Explanation:**  
The supremum (or join, denoted a ∨ b) is the least element that is greater than or equal to both a and b. It may not exist in all posets.  
**Difficulty Level:** Easy

---

**Q8. The greatest lower bound (infimum) of elements a and b is:**

A. The smallest element greater than both  
B. The largest element less than or equal to both a and b  
C. a - b  
D. Always the minimum

**Correct Answer:** B  
**Explanation:**  
The infimum (or meet, denoted a ∧ b) is the greatest element that is less than or equal to both a and b. It may not exist in all posets.  
**Difficulty Level:** Easy

---

**Q9. A lattice is a poset where:**

A. All elements are comparable  
B. Every pair of elements has both a supremum and infimum  
C. No pairs have supremum  
D. It's a total order

**Correct Answer:** B  
**Explanation:**  
A lattice is a poset (L, ≤) where every pair of elements a, b has both a least upper bound (a ∨ b) and a greatest lower bound (a ∧ b).  
**Difficulty Level:** Easy

---

**Q10. A bounded lattice has:**

A. No maximum or minimum  
B. Both a greatest element (1 or ⊤) and least element (0 or ⊥)  
C. Only a maximum  
D. Only a minimum

**Correct Answer:** B  
**Explanation:**  
A bounded lattice has both a top element ⊤ (greatest) and bottom element ⊥ (least). These are called the bounds of the lattice.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q11. Consider the poset ({1, 2, 3, 6}, |) where | is "divides". What is 2 ∨ 3 (supremum)?**

A. 5  
B. 6  
C. 3  
D. Does not exist

**Correct Answer:** B  
**Explanation:**  
The least common multiple of 2 and 3 is 6, which is the smallest element in the set that is divisible by both 2 and 3. So 2 ∨ 3 = 6.  
**Difficulty Level:** Medium

---

**Q12. In the same poset ({1, 2, 3, 6}, |), what is 6 ∧ 2 (infimum)?**

A. 12  
B. 3  
C. 2  
D. 1

**Correct Answer:** C  
**Explanation:**  
The greatest common divisor of 6 and 2 is 2, which is the largest element that divides both 6 and 2. So 6 ∧ 2 = 2.  
**Difficulty Level:** Medium

---

**Q13. A complemented lattice is one where every element a has a complement a' such that:**

A. a ∨ a' = ⊤ and a ∧ a' = ⊥  
B. a ∨ a' = ⊥ and a ∧ a' = ⊤  
C. a = a'  
D. a + a' = 0

**Correct Answer:** A  
**Explanation:**  
In a bounded lattice, element a' is a complement of a if their join equals the top element (a ∨ a' = ⊤) and their meet equals the bottom element (a ∧ a' = ⊥).  
**Difficulty Level:** Medium

---

**Q14. A distributive lattice satisfies:**

A. a ∨ (b ∧ c) = (a ∨ b) ∧ (a ∨ c)  
B. a ∧ (b ∨ c) = (a ∧ b) ∨ (a ∧ c)  
C. Both A and B  
D. Neither A nor B

**Correct Answer:** C  
**Explanation:**  
A distributive lattice satisfies both distributive laws: join distributes over meet, and meet distributes over join. These two laws are equivalent in lattices.  
**Difficulty Level:** Medium

---

**Q15. The power set P(S) with subset relation ⊆ forms:**

A. Not a lattice  
B. A lattice with ∨ = ∪ and ∧ = ∩  
C. A poset but not a lattice  
D. A total order

**Correct Answer:** B  
**Explanation:**  
(P(S), ⊆) is a lattice where A ∨ B = A ∪ B (union) and A ∧ B = A ∩ B (intersection). It's also bounded with ⊥ = ∅ and ⊤ = S.  
**Difficulty Level:** Medium

---

**Q16. In a lattice, the operations ∨ and ∧ are:**

A. Commutative and associative  
B. Only commutative  
C. Only associative  
D. Neither commutative nor associative

**Correct Answer:** A  
**Explanation:**  
Both join (∨) and meet (∧) operations in a lattice are commutative (a ∨ b = b ∨ a) and associative ((a ∨ b) ∨ c = a ∨ (b ∨ c)).  
**Difficulty Level:** Medium

---

**Q17. A Boolean algebra is:**

A. Any lattice  
B. A complemented distributive lattice  
C. A non-distributive lattice  
D. A total order

**Correct Answer:** B  
**Explanation:**  
A Boolean algebra is a special lattice that is: (1) complemented (every element has a complement), (2) distributive, and (3) bounded. It's the algebraic structure underlying Boolean logic.  
**Difficulty Level:** Medium

---

**Q18. In a Boolean algebra with operations ∨, ∧, and complement ', De Morgan's laws state:**

A. (a ∨ b)' = a' ∧ b'  
B. (a ∧ b)' = a' ∨ b'  
C. Both A and B  
D. Neither A nor B

**Correct Answer:** C  
**Explanation:**  
De Morgan's laws in Boolean algebra: (a ∨ b)' = a' ∧ b' and (a ∧ b)' = a' ∨ b'. These generalize the set theory versions.  
**Difficulty Level:** Medium

---

**Q19. The lattice of divisors of 30 under divisibility has how many elements?**

A. 4  
B. 6  
C. 8  
D. 30

**Correct Answer:** C  
**Explanation:**  
The divisors of 30 are {1, 2, 3, 5, 6, 10, 15, 30}, giving 8 elements. This forms a lattice where ∨ is LCM and ∧ is GCD.  
**Difficulty Level:** Medium

---

**Q20. A chain in a poset is:**

A. Any subset  
B. A subset where every pair is comparable  
C. A subset with no comparisons  
D. The whole poset

**Correct Answer:** B  
**Explanation:**  
A chain (or totally ordered subset) is a subset of a poset where every pair of elements is comparable. The length of the longest chain is called the height of the poset.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Statement I: Every finite lattice has both a maximum and minimum element.**  
**Statement II: Every finite poset has both a maximum and minimum element.**

A. Only Statement I is correct  
B. Only Statement II is correct  
C. Both statements are correct  
D. Neither statement is correct

**Correct Answer:** A  
**Explanation:**  
Statement I is correct: finite lattices are bounded. Statement II is false: a poset like {a, b} with no relation between a and b has neither max nor min.  
**Difficulty Level:** Hard

---

**Q22. The lattice of subspaces of a vector space is:**

A. Always distributive  
B. Not always distributive (modular but not distributive)  
C. Not a lattice  
D. A Boolean algebra

**Correct Answer:** B  
**Explanation:**  
The lattice of subspaces is modular (a weaker condition than distributive) but not distributive in general. It's a classic example of a non-distributive lattice for dimensions ≥ 3.  
**Difficulty Level:** Hard

---

**Q23. A modular lattice satisfies: if a ≤ c, then:**

A. a ∨ (b ∧ c) = (a ∨ b) ∧ c  
B. a ∧ (b ∨ c) = (a ∧ b) ∨ c  
C. a = c  
D. b = c

**Correct Answer:** A  
**Explanation:**  
A lattice is modular if whenever a ≤ c, we have a ∨ (b ∧ c) = (a ∨ b) ∧ c. This is weaker than distributivity. Every distributive lattice is modular.  
**Difficulty Level:** Hard

---

**Q24. Stone's Representation Theorem states that:**

A. All lattices are Boolean algebras  
B. Every Boolean algebra is isomorphic to a field of sets  
C. All posets are lattices  
D. No lattices are distributive

**Correct Answer:** B  
**Explanation:**  
Stone's Representation Theorem: Every Boolean algebra is isomorphic to a field of sets (closed under union, intersection, and complement). This connects abstract Boolean algebras to concrete set algebras.  
**Difficulty Level:** Hard

---

**Q25. The lattice of partitions of a set S ordered by refinement is:**

A. Distributive  
B. Modular but not distributive  
C. Not a lattice  
D. A Boolean algebra

**Correct Answer:** B  
**Explanation:**  
The partition lattice is modular but not distributive (for |S| ≥ 4). Meet is intersection of equivalence relations, join is the transitive closure of their union.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 08 MCQs](Chapter_08_Algebraic_Structures.md) | [🏠 MCQs Home](../README.md) | [Next: Chapter 10 MCQs ➡️](Chapter_10_Propositional_Logic.md)

</div>
