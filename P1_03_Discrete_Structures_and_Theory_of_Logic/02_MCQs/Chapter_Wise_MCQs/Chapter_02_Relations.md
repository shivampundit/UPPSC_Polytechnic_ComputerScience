# Chapter 02: Relations - MCQs

## Level 1: Basic / Conceptual

**Q1. A relation R from set A to set B is:**

A. A function from A to B  
B. A subset of A × B  
C. Always one-to-one  
D. The same as A ∪ B

**Correct Answer:** B  
**Explanation:**  
A relation R from set A to set B is defined as any subset of the Cartesian product A × B. It consists of ordered pairs (a, b) where a ∈ A and b ∈ B.  
**Difficulty Level:** Easy

---

**Q2. If A = {1, 2} and B = {3, 4}, how many elements are in A × B?**

A. 2  
B. 3  
C. 4  
D. 6

**Correct Answer:** C  
**Explanation:**  
The Cartesian product A × B contains all ordered pairs (a, b) where a ∈ A and b ∈ B. Here, A × B = {(1,3), (1,4), (2,3), (2,4)}, so |A × B| = 4.  
**Difficulty Level:** Easy

---

**Q3. A relation R on set A is reflexive if:**

A. (a, b) ∈ R implies (b, a) ∈ R for all a, b  
B. (a, a) ∈ R for all a ∈ A  
C. (a, b) ∈ R and (b, c) ∈ R implies (a, c) ∈ R  
D. No element is related to itself

**Correct Answer:** B  
**Explanation:**  
A relation R on set A is reflexive if every element is related to itself, i.e., (a, a) ∈ R for all a ∈ A. Example: ≤ on real numbers is reflexive since a ≤ a for all a.  
**Difficulty Level:** Easy

---

**Q4. A relation R is symmetric if:**

A. (a, a) ∈ R for all a  
B. (a, b) ∈ R implies (b, a) ∈ R  
C. (a, b) ∈ R and (b, c) ∈ R implies (a, c) ∈ R  
D. (a, b) ∈ R implies (a, a) ∈ R

**Correct Answer:** B  
**Explanation:**  
A relation R is symmetric if whenever (a, b) ∈ R, then (b, a) ∈ R. Example: "is married to" is symmetric because if a is married to b, then b is married to a.  
**Difficulty Level:** Easy

---

**Q5. A relation R is transitive if:**

A. (a, b) ∈ R implies (b, a) ∈ R  
B. (a, a) ∈ R for all a  
C. (a, b) ∈ R and (b, c) ∈ R implies (a, c) ∈ R  
D. (a, b) ∈ R implies (c, d) ∈ R

**Correct Answer:** C  
**Explanation:**  
A relation R is transitive if whenever (a, b) ∈ R and (b, c) ∈ R, then (a, c) ∈ R. Example: < is transitive because if a < b and b < c, then a < c.  
**Difficulty Level:** Easy

---

**Q6. An equivalence relation must be:**

A. Reflexive only  
B. Symmetric and transitive only  
C. Reflexive, symmetric, and transitive  
D. Antisymmetric

**Correct Answer:** C  
**Explanation:**  
An equivalence relation must satisfy three properties: reflexive (every element related to itself), symmetric (if a~b then b~a), and transitive (if a~b and b~c then a~c).  
**Difficulty Level:** Easy

---

**Q7. The domain of a relation R ⊆ A × B is:**

A. Set of all second elements in ordered pairs of R  
B. Set of all first elements in ordered pairs of R  
C. A × B  
D. B only

**Correct Answer:** B  
**Explanation:**  
The domain of relation R is the set of all first elements from ordered pairs in R. Domain(R) = {a | (a, b) ∈ R for some b ∈ B}.  
**Difficulty Level:** Easy

---

**Q8. The range of a relation R ⊆ A × B is:**

A. Set of all first elements in ordered pairs of R  
B. Set of all second elements in ordered pairs of R  
C. A only  
D. A ∪ B

**Correct Answer:** B  
**Explanation:**  
The range of relation R is the set of all second elements from ordered pairs in R. Range(R) = {b | (a, b) ∈ R for some a ∈ A}.  
**Difficulty Level:** Easy

---

**Q9. A relation R on set A is antisymmetric if:**

A. (a, b) ∈ R implies (b, a) ∈ R  
B. (a, b) ∈ R and (b, a) ∈ R implies a = b  
C. (a, a) ∉ R for all a  
D. (a, b) ∈ R implies a ≠ b

**Correct Answer:** B  
**Explanation:**  
A relation R is antisymmetric if whenever both (a, b) ∈ R and (b, a) ∈ R, then a must equal b. Example: ≤ is antisymmetric because if a ≤ b and b ≤ a, then a = b.  
**Difficulty Level:** Easy

---

**Q10. The inverse relation R⁻¹ of R ⊆ A × B is defined as:**

A. R⁻¹ = {(a, b) | (b, a) ∈ R}  
B. R⁻¹ = {(b, a) | (a, b) ∈ R}  
C. R⁻¹ = A × B - R  
D. R⁻¹ = B × A

**Correct Answer:** B  
**Explanation:**  
The inverse (or converse) relation R⁻¹ is obtained by reversing all ordered pairs in R. If (a, b) ∈ R, then (b, a) ∈ R⁻¹.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q11. Let R = {(1,1), (2,2), (3,3), (1,2), (2,1)} on A = {1, 2, 3}. Is R reflexive?**

A. Yes  
B. No  
C. Cannot determine  
D. Partially reflexive

**Correct Answer:** A  
**Explanation:**  
R is reflexive because it contains (1,1), (2,2), and (3,3), meaning every element in A is related to itself.  
**Difficulty Level:** Medium

---

**Q12. Let R = {(1,2), (2,1), (2,3), (3,2)} on A = {1, 2, 3}. Is R symmetric?**

A. Yes  
B. No  
C. Cannot determine  
D. Partially symmetric

**Correct Answer:** A  
**Explanation:**  
R is symmetric because for every (a,b) in R, (b,a) is also in R: (1,2) and (2,1) are both present, as are (2,3) and (3,2).  
**Difficulty Level:** Medium

---

**Q13. Consider R = {(1,2), (2,3), (1,3)} on A = {1, 2, 3}. Is R transitive?**

A. Yes  
B. No  
C. Cannot determine  
D. Partially transitive

**Correct Answer:** A  
**Explanation:**  
R is transitive. We have (1,2) and (2,3) in R, and (1,3) is also in R, satisfying transitivity. There are no other pairs to check.  
**Difficulty Level:** Medium

---

**Q14. The relation "divides" on natural numbers is:**

A. Reflexive and symmetric  
B. Reflexive and transitive  
C. Symmetric and transitive  
D. An equivalence relation

**Correct Answer:** B  
**Explanation:**  
"Divides" is reflexive (every number divides itself) and transitive (if a|b and b|c then a|c), but not symmetric (2|4 but 4∤2). It's a partial order relation.  
**Difficulty Level:** Medium

---

**Q15. If R₁ and R₂ are equivalence relations on A, then R₁ ∩ R₂ is:**

A. Always an equivalence relation  
B. Never an equivalence relation  
C. Sometimes an equivalence relation  
D. A partial order

**Correct Answer:** A  
**Explanation:**  
The intersection of two equivalence relations is always an equivalence relation. If both R₁ and R₂ are reflexive, symmetric, and transitive, then R₁ ∩ R₂ also satisfies all three properties.  
**Difficulty Level:** Medium

---

**Q16. The composition of relations R₁ ⊆ A × B and R₂ ⊆ B × C, denoted R₂ ∘ R₁, is:**

A. {(a, c) | (a, b) ∈ R₁ and (b, c) ∈ R₂ for some b ∈ B}  
B. R₁ ∪ R₂  
C. R₁ ∩ R₂  
D. {(a, b) | (b, c) ∈ R₂}

**Correct Answer:** A  
**Explanation:**  
The composition R₂ ∘ R₁ consists of pairs (a, c) such that there exists some b with (a, b) ∈ R₁ and (b, c) ∈ R₂. It represents the "chain" relationship through B.  
**Difficulty Level:** Medium

---

**Q17. A partial order relation must be:**

A. Reflexive, symmetric, and transitive  
B. Reflexive, antisymmetric, and transitive  
C. Symmetric and transitive only  
D. Reflexive and symmetric only

**Correct Answer:** B  
**Explanation:**  
A partial order (or poset) relation must be reflexive (a ≤ a), antisymmetric (if a ≤ b and b ≤ a then a = b), and transitive (if a ≤ b and b ≤ c then a ≤ c).  
**Difficulty Level:** Medium

---

**Q18. The equivalence class [a] of element a under equivalence relation R contains:**

A. Only element a  
B. All elements related to a by R  
C. All elements in the domain  
D. The complement of {a}

**Correct Answer:** B  
**Explanation:**  
The equivalence class [a] = {x ∈ A | (a, x) ∈ R} contains all elements that are related to a under the equivalence relation R.  
**Difficulty Level:** Medium

---

**Q19. If A has n elements, the maximum number of binary relations on A is:**

A. n²  
B. 2^n  
C. 2^(n²)  
D. n!

**Correct Answer:** C  
**Explanation:**  
A binary relation on A is a subset of A × A. Since |A × A| = n², and the number of subsets of a set with n² elements is 2^(n²), there are 2^(n²) possible relations.  
**Difficulty Level:** Medium

---

**Q20. A relation R on set A is irreflexive if:**

A. (a, a) ∈ R for all a ∈ A  
B. (a, a) ∉ R for all a ∈ A  
C. Some elements are related to themselves  
D. R is not reflexive

**Correct Answer:** B  
**Explanation:**  
A relation is irreflexive if no element is related to itself, i.e., (a, a) ∉ R for all a ∈ A. Example: < is irreflexive because a < a is false for all a.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Statement I: Every equivalence relation partitions a set into disjoint equivalence classes.**  
**Statement II: Every partition of a set defines an equivalence relation.**

A. Only Statement I is correct  
B. Only Statement II is correct  
C. Both statements are correct  
D. Neither statement is correct

**Correct Answer:** C  
**Explanation:**  
Both statements are correct. Equivalence relations and partitions are dual concepts: any equivalence relation creates a partition (Statement I), and any partition defines an equivalence relation (Statement II) where elements are related if they're in the same partition class.  
**Difficulty Level:** Hard

---

**Q22. The transitive closure of relation R on set A is:**

A. The smallest reflexive relation containing R  
B. The smallest symmetric relation containing R  
C. The smallest transitive relation containing R  
D. The largest transitive relation contained in R

**Correct Answer:** C  
**Explanation:**  
The transitive closure of R is the smallest transitive relation that contains R. It's formed by adding the minimum necessary ordered pairs to make R transitive.  
**Difficulty Level:** Hard

---

**Q23. Let R be an equivalence relation on set A with |A| = n. What is the minimum number of ordered pairs in R?**

A. 0  
B. n  
C. n²  
D. 2n

**Correct Answer:** B  
**Explanation:**  
Since R must be reflexive, it must contain at least (a, a) for all a ∈ A, giving n pairs. This occurs when R is the identity relation, which is also symmetric and transitive.  
**Difficulty Level:** Hard

---

**Q24. Consider relation R = {(1,2), (2,3)} on A = {1, 2, 3, 4}. What must be added to make R transitive?**

A. (1,3)  
B. (2,1), (3,2)  
C. (1,3), (1,1), (2,2), (3,3)  
D. Nothing, R is already transitive

**Correct Answer:** A  
**Explanation:**  
To make R transitive, we need to add (1,3) because (1,2) ∈ R and (2,3) ∈ R, so transitivity requires (1,3) ∈ R. Adding reflexive pairs would make it reflexive too, but the question only asks about transitivity.  
**Difficulty Level:** Hard

---

**Q25. If R is a symmetric and transitive relation on a non-empty set A, what additional property makes R an equivalence relation?**

A. Antisymmetry  
B. Reflexivity  
C. Irreflexivity  
D. Asymmetry

**Correct Answer:** B  
**Explanation:**  
An equivalence relation requires reflexivity, symmetry, and transitivity. If R already has symmetry and transitivity, adding reflexivity makes it an equivalence relation. Note: Symmetric + transitive doesn't automatically imply reflexivity unless the relation is non-empty on each element.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 01 MCQs](Chapter_01_Set_Theory.md) | [🏠 MCQs Home](../README.md) | [Next: Chapter 03 MCQs ➡️](Chapter_03_Functions.md)

</div>
