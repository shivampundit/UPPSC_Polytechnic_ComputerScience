# Chapter 08: Algebraic Structures - MCQs

## Level 1: Basic / Conceptual

**Q1. An algebraic structure consists of:**

A. Only a set  
B. A set with one or more operations  
C. Only operations  
D. A set without operations

**Correct Answer:** B  
**Explanation:**  
An algebraic structure is a set equipped with one or more binary operations that satisfy certain axioms. Examples include groups, rings, and fields.  
**Difficulty Level:** Easy

---

**Q2. A binary operation * on set S is closed if:**

A. S is empty  
B. For all a, b ∈ S, a * b ∈ S  
C. The operation is commutative  
D. S is finite

**Correct Answer:** B  
**Explanation:**  
Closure means that applying the operation to any two elements of S always produces another element in S. For example, addition is closed on integers.  
**Difficulty Level:** Easy

---

**Q3. An operation * is commutative if:**

A. a * b = b * a for all a, b  
B. a * b ≠ b * a for all a, b  
C. a * (b * c) = (a * b) * c  
D. There exists an identity element

**Correct Answer:** A  
**Explanation:**  
Commutativity means the order of operands doesn't matter: a * b = b * a. Addition and multiplication are commutative, but subtraction and division are not.  
**Difficulty Level:** Easy

---

**Q4. An operation * is associative if:**

A. a * b = b * a  
B. (a * b) * c = a * (b * c)  
C. a * e = a  
D. a * a⁻¹ = e

**Correct Answer:** B  
**Explanation:**  
Associativity means grouping doesn't matter: (a * b) * c = a * (b * c). This allows us to write a * b * c unambiguously.  
**Difficulty Level:** Easy

---

**Q5. An identity element e for operation * satisfies:**

A. a * e = e * a = a for all a  
B. a * e = 0 for all a  
C. a * e = e for all a  
D. e * e = a

**Correct Answer:** A  
**Explanation:**  
The identity element e leaves any element unchanged when used with the operation: a * e = e * a = a. For addition, e = 0; for multiplication, e = 1.  
**Difficulty Level:** Easy

---

**Q6. An inverse of element a (with respect to operation * and identity e) is an element a⁻¹ such that:**

A. a * a⁻¹ = 0  
B. a * a⁻¹ = a⁻¹ * a = e  
C. a⁻¹ = -a  
D. a * a = a⁻¹

**Correct Answer:** B  
**Explanation:**  
The inverse a⁻¹ satisfies a * a⁻¹ = a⁻¹ * a = e (the identity). For addition, the inverse of a is -a; for multiplication, it's 1/a (if a ≠ 0).  
**Difficulty Level:** Easy

---

**Q7. A group (G, *) is an algebraic structure with:**

A. Closure only  
B. Closure and associativity  
C. Closure, associativity, identity, and inverse for all elements  
D. Closure and commutativity

**Correct Answer:** C  
**Explanation:**  
A group must satisfy four axioms: (1) closure, (2) associativity, (3) existence of identity element, and (4) existence of inverse for each element.  
**Difficulty Level:** Easy

---

**Q8. An abelian group is a group that is also:**

A. Finite  
B. Infinite  
C. Commutative  
D. Cyclic

**Correct Answer:** C  
**Explanation:**  
An abelian (or commutative) group is a group where the operation is commutative: a * b = b * a for all elements a, b. Named after mathematician Niels Henrik Abel.  
**Difficulty Level:** Easy

---

**Q9. A monoid is an algebraic structure with:**

A. Closure, associativity, and identity  
B. Closure, associativity, identity, and inverse  
C. Only closure  
D. Closure and commutativity

**Correct Answer:** A  
**Explanation:**  
A monoid has closure, associativity, and an identity element, but doesn't require inverses. It's like a group without the inverse requirement.  
**Difficulty Level:** Easy

---

**Q10. A semigroup has:**

A. Closure and associativity  
B. Closure, associativity, and identity  
C. All group properties  
D. Only closure

**Correct Answer:** A  
**Explanation:**  
A semigroup is the simplest algebraic structure with just closure and associativity. It doesn't require an identity element or inverses.  
**Difficulty Level:** Easy

---

**Q11. The set of integers ℤ under addition forms:**

A. A semigroup only  
B. A monoid only  
C. An abelian group  
D. Not an algebraic structure

**Correct Answer:** C  
**Explanation:**  
(ℤ, +) is an abelian group: closed under addition, associative, has identity 0, every element has inverse -a, and is commutative.  
**Difficulty Level:** Easy

---

**Q12. The set of natural numbers ℕ under addition forms:**

A. A group  
B. A monoid  
C. Only a semigroup  
D. Not closed

**Correct Answer:** B  
**Explanation:**  
(ℕ, +) is a monoid: closed, associative, has identity 0, but elements don't have additive inverses in ℕ (e.g., 5 has no natural number n where 5 + n = 0).  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q13. In the group (ℤ₅, +₅) where +₅ is addition modulo 5, what is 3 +₅ 4?**

A. 7  
B. 2  
C. 12  
D. 1

**Correct Answer:** B  
**Explanation:**  
In modulo 5 addition: 3 + 4 = 7 ≡ 2 (mod 5). We take the remainder when dividing by 5.  
**Difficulty Level:** Medium

---

**Q14. In group (ℤ₆, +₆), what is the inverse of 4?**

A. -4  
B. 2  
C. 4  
D. 6

**Correct Answer:** B  
**Explanation:**  
The inverse of 4 in (ℤ₆, +₆) is the element that gives identity 0 when added to 4. Since 4 + 2 = 6 ≡ 0 (mod 6), the inverse is 2.  
**Difficulty Level:** Medium

---

**Q15. The order of a group G is:**

A. The identity element  
B. The number of elements in G  
C. The largest element  
D. Always infinite

**Correct Answer:** B  
**Explanation:**  
The order of a group (denoted |G|) is the number of elements in the group. A group can be finite (finite order) or infinite.  
**Difficulty Level:** Medium

---

**Q16. A subgroup H of group G must:**

A. Contain all elements of G  
B. Be closed under G's operation and satisfy group axioms  
C. Have more elements than G  
D. Be non-empty only

**Correct Answer:** B  
**Explanation:**  
A subgroup H ⊆ G must itself be a group under the same operation. It must be closed, have the identity, and contain inverses for all its elements.  
**Difficulty Level:** Medium

---

**Q17. The set {0, 2, 4} under addition modulo 6 is:**

A. Not a group (not closed)  
B. A group  
C. A ring  
D. Not closed under the operation

**Correct Answer:** B  
**Explanation:**  
This is a subgroup of (ℤ₆, +₆): closed (0+0=0, 0+2=2, 0+4=4, 2+2=4, 2+4=0, 4+4=2), associative, identity 0, each has inverse.  
**Difficulty Level:** Medium

---

**Q18. In a group, the identity element is:**

A. Always 0  
B. Always 1  
C. Unique  
D. Not unique

**Correct Answer:** C  
**Explanation:**  
The identity element in a group is unique. If e and e' are both identities, then e = e * e' = e' (using e' as identity, then e as identity).  
**Difficulty Level:** Medium

---

**Q19. The set of non-zero rational numbers ℚ* under multiplication forms:**

A. Not a group (no closure)  
B. A semigroup only  
C. An abelian group  
D. A group but not abelian

**Correct Answer:** C  
**Explanation:**  
(ℚ*, ×) is an abelian group: closed, associative, identity 1, every element has inverse 1/a, and is commutative.  
**Difficulty Level:** Medium

---

**Q20. A cyclic group is a group that:**

A. Has a cycle  
B. Can be generated by a single element  
C. Is always infinite  
D. Has no generator

**Correct Answer:** B  
**Explanation:**  
A cyclic group can be generated by repeatedly applying the group operation to a single element (called a generator). Example: (ℤ, +) is cyclic with generator 1.  
**Difficulty Level:** Medium

---

**Q21. The Klein four-group has order:**

A. 2  
B. 3  
C. 4  
D. 5

**Correct Answer:** C  
**Explanation:**  
The Klein four-group (V₄) has 4 elements: {e, a, b, c} where each non-identity element is its own inverse, and any two distinct non-identity elements multiply to the third.  
**Difficulty Level:** Medium

---

**Q22. A ring (R, +, ×) requires:**

A. (R, +) is an abelian group  
B. (R, ×) is closed and associative  
C. × distributes over +  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
A ring requires: (R, +) is an abelian group, (R, ×) is closed and associative (a monoid), and multiplication distributes over addition.  
**Difficulty Level:** Medium

---

**Q23. In group theory, the order of an element a is:**

A. The value of a  
B. The smallest positive n where aⁿ = e (identity)  
C. Always infinite  
D. The size of the group

**Correct Answer:** B  
**Explanation:**  
The order of element a is the smallest positive integer n such that aⁿ = e. If no such n exists, a has infinite order.  
**Difficulty Level:** Medium

---

**Q24. A homomorphism between groups (G, *) and (H, •) is a function f where:**

A. f is bijective  
B. f(a * b) = f(a) • f(b)  
C. f maps identity to identity  
D. Both B and C

**Correct Answer:** D  
**Explanation:**  
A group homomorphism f: G → H preserves the group operation: f(a * b) = f(a) • f(b). This automatically implies f maps the identity of G to the identity of H.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q25. Statement I: Every cyclic group is abelian.**  
**Statement II: Every abelian group is cyclic.**

A. Only Statement I is correct  
B. Only Statement II is correct  
C. Both statements are correct  
D. Neither statement is correct

**Correct Answer:** A  
**Explanation:**  
Statement I is correct: if G = ⟨g⟩, then gᵐgⁿ = gᵐ⁺ⁿ = gⁿ⁺ᵐ = gⁿgᵐ. Statement II is false: the Klein four-group is abelian but not cyclic.  
**Difficulty Level:** Hard

---

**Q26. Lagrange's Theorem states that for finite group G and subgroup H:**

A. |H| divides |G|  
B. |G| divides |H|  
C. |H| = |G|  
D. No relationship between |H| and |G|

**Correct Answer:** A  
**Explanation:**  
Lagrange's Theorem: The order of any subgroup H divides the order of the group G. That is, |G|/|H| is an integer.  
**Difficulty Level:** Hard

---

**Q27. An isomorphism between groups G and H is:**

A. Any homomorphism  
B. A bijective homomorphism  
C. A function preserving inverses  
D. Always the identity function

**Correct Answer:** B  
**Explanation:**  
An isomorphism is a bijective homomorphism, meaning it's one-to-one, onto, and preserves the group operation. Isomorphic groups are structurally identical.  
**Difficulty Level:** Hard

---

**Q28. The center Z(G) of a group G consists of elements that:**

A. Generate G  
B. Commute with all elements of G  
C. Have order 2  
D. Are their own inverses

**Correct Answer:** B  
**Explanation:**  
Z(G) = {z ∈ G | zg = gz for all g ∈ G}. The center contains elements that commute with everything. Z(G) is always a subgroup.  
**Difficulty Level:** Hard

---

**Q29. For group G with operation *, if (a * b)² = a² * b² for all a, b, then:**

A. G must be cyclic  
B. G must be abelian  
C. G must be finite  
D. No conclusion about G

**Correct Answer:** B  
**Explanation:**  
If (ab)² = a²b² always holds, then abab = aabb, which gives ba = ab (by cancellation). This means G is abelian.  
**Difficulty Level:** Hard

---

**Q30. Cayley's Theorem states that:**

A. All groups are cyclic  
B. Every group is isomorphic to a subgroup of some symmetric group  
C. All groups are abelian  
D. Groups must be finite

**Correct Answer:** B  
**Explanation:**  
Cayley's Theorem: Every group G is isomorphic to a subgroup of the symmetric group S_|G| (the group of permutations of G's elements). This shows all groups can be realized as permutation groups.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 07 MCQs](Chapter_07_Proof_by_Contradiction.md) | [🏠 MCQs Home](../README.md) | [Next: Chapter 09 MCQs ➡️](Chapter_09_Lattices.md)

</div>
