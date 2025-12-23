# Chapter 03: Functions - MCQs

## Level 1: Basic / Conceptual

**Q1. A function f from set A to set B is:**

A. Any subset of A × B  
B. A relation where each element of A is related to exactly one element of B  
C. A relation where each element of B is related to exactly one element of A  
D. Always a one-to-one mapping

**Correct Answer:** B  
**Explanation:**  
A function f: A → B is a special relation where each element in the domain A is mapped to exactly one element in the codomain B. No element in A can be mapped to multiple elements in B.  
**Difficulty Level:** Easy

---

**Q2. In function notation f: A → B, A is called the:**

A. Range  
B. Codomain  
C. Domain  
D. Image

**Correct Answer:** C  
**Explanation:**  
In f: A → B, A is the domain (set of all input values), B is the codomain (set of all possible output values), and the range is the set of actual output values.  
**Difficulty Level:** Easy

---

**Q3. A function f: A → B is one-to-one (injective) if:**

A. Every element of B has a preimage in A  
B. f(a₁) = f(a₂) implies a₁ = a₂  
C. Every element of A maps to the same element in B  
D. |A| = |B|

**Correct Answer:** B  
**Explanation:**  
A function is one-to-one (injective) if different inputs map to different outputs. That is, if f(a₁) = f(a₂), then a₁ must equal a₂. No two distinct elements of A map to the same element of B.  
**Difficulty Level:** Easy

---

**Q4. A function f: A → B is onto (surjective) if:**

A. Each element of A has exactly one image  
B. Each element of B has at least one preimage in A  
C. f is one-to-one  
D. A = B

**Correct Answer:** B  
**Explanation:**  
A function is onto (surjective) if every element in the codomain B is the image of at least one element in A. That is, Range(f) = B.  
**Difficulty Level:** Easy

---

**Q5. A function that is both one-to-one and onto is called:**

A. Bijective  
B. Injective only  
C. Surjective only  
D. Partial function

**Correct Answer:** A  
**Explanation:**  
A bijective function (or bijection) is both one-to-one (injective) and onto (surjective). It establishes a perfect pairing between elements of A and B.  
**Difficulty Level:** Easy

---

**Q6. The identity function f: A → A is defined as:**

A. f(a) = 0 for all a ∈ A  
B. f(a) = a for all a ∈ A  
C. f(a) = -a for all a ∈ A  
D. f(a) = 1 for all a ∈ A

**Correct Answer:** B  
**Explanation:**  
The identity function maps each element to itself: f(a) = a for all a ∈ A. It's the simplest bijective function and serves as the identity element for function composition.  
**Difficulty Level:** Easy

---

**Q7. A constant function f: A → B maps:**

A. Each element of A to a different element of B  
B. All elements of A to the same element of B  
C. Each element to itself  
D. Each element to its inverse

**Correct Answer:** B  
**Explanation:**  
A constant function maps every element in the domain to the same single element in the codomain: f(x) = c for all x ∈ A, where c is some fixed element in B.  
**Difficulty Level:** Easy

---

**Q8. The composition of functions f: A → B and g: B → C, denoted g ∘ f, is:**

A. A function from C to A  
B. A function from A to C  
C. A function from B to B  
D. Not defined

**Correct Answer:** B  
**Explanation:**  
The composition g ∘ f is a function from A to C defined by (g ∘ f)(a) = g(f(a)). We first apply f, then apply g to the result.  
**Difficulty Level:** Easy

---

**Q9. An inverse function f⁻¹ exists if and only if f is:**

A. Injective  
B. Surjective  
C. Bijective  
D. Constant

**Correct Answer:** C  
**Explanation:**  
A function has an inverse if and only if it's bijective (both one-to-one and onto). The inverse function f⁻¹: B → A satisfies f⁻¹(f(a)) = a and f(f⁻¹(b)) = b.  
**Difficulty Level:** Easy

---

**Q10. The floor function ⌊x⌋ returns:**

A. The smallest integer ≥ x  
B. The largest integer ≤ x  
C. The nearest integer to x  
D. The fractional part of x

**Correct Answer:** B  
**Explanation:**  
The floor function ⌊x⌋ returns the greatest integer less than or equal to x. For example, ⌊3.7⌋ = 3, ⌊-2.3⌋ = -3.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q11. Let f: ℝ → ℝ be defined by f(x) = 2x + 3. Is f one-to-one?**

A. Yes  
B. No  
C. Cannot determine  
D. Only for positive x

**Correct Answer:** A  
**Explanation:**  
f is one-to-one. If f(x₁) = f(x₂), then 2x₁ + 3 = 2x₂ + 3, which gives x₁ = x₂. Different inputs always produce different outputs.  
**Difficulty Level:** Medium

---

**Q12. Let f: ℝ → ℝ be defined by f(x) = x². Is f onto?**

A. Yes  
B. No  
C. Only for non-negative reals  
D. Cannot determine

**Correct Answer:** B  
**Explanation:**  
f is not onto because negative real numbers have no preimage. For instance, there's no real x such that x² = -1. The range is [0, ∞), not all of ℝ.  
**Difficulty Level:** Medium

---

**Q13. If f: A → B where |A| = 5 and |B| = 3, can f be one-to-one?**

A. Yes, always  
B. No, never  
C. Sometimes  
D. Only if A ⊆ B

**Correct Answer:** B  
**Explanation:**  
By the Pigeonhole Principle, if |A| > |B|, then f cannot be one-to-one. At least two elements from A must map to the same element in B.  
**Difficulty Level:** Medium

---

**Q14. Let f(x) = x + 1 and g(x) = 2x. What is (g ∘ f)(x)?**

A. 2x + 1  
B. 2x + 2  
C. x + 2  
D. 3x + 1

**Correct Answer:** B  
**Explanation:**  
(g ∘ f)(x) = g(f(x)) = g(x + 1) = 2(x + 1) = 2x + 2. We first add 1, then multiply by 2.  
**Difficulty Level:** Medium

---

**Q15. If f: A → B is bijective, then f⁻¹ ∘ f equals:**

A. The identity function on A  
B. The identity function on B  
C. The constant function  
D. f

**Correct Answer:** A  
**Explanation:**  
For a bijective function f, (f⁻¹ ∘ f)(a) = f⁻¹(f(a)) = a for all a ∈ A, which is the identity function on A. Similarly, f ∘ f⁻¹ is the identity on B.  
**Difficulty Level:** Medium

---

**Q16. The ceiling function ⌈x⌉ of x = 3.2 is:**

A. 3  
B. 4  
C. 3.2  
D. 0.2

**Correct Answer:** B  
**Explanation:**  
The ceiling function ⌈x⌉ returns the smallest integer ≥ x. Since 3.2 is between 3 and 4, ⌈3.2⌉ = 4.  
**Difficulty Level:** Medium

---

**Q17. A function f: ℕ → ℕ defined by f(n) = n + 1 is:**

A. Bijective  
B. Injective but not surjective  
C. Surjective but not injective  
D. Neither injective nor surjective

**Correct Answer:** B  
**Explanation:**  
f is injective (one-to-one) because different natural numbers map to different numbers. However, it's not surjective because 1 has no preimage (no natural number n satisfies n + 1 = 1).  
**Difficulty Level:** Medium

---

**Q18. If f and g are both one-to-one functions, then g ∘ f is:**

A. Always one-to-one  
B. Never one-to-one  
C. Sometimes one-to-one  
D. Always onto

**Correct Answer:** A  
**Explanation:**  
The composition of two injective functions is always injective. If f(a₁) ≠ f(a₂), then g(f(a₁)) ≠ g(f(a₂)) since g is also one-to-one.  
**Difficulty Level:** Medium

---

**Q19. The range of function f: {1, 2, 3} → {a, b, c, d} where f(1) = a, f(2) = a, f(3) = b is:**

A. {a, b, c, d}  
B. {a, b}  
C. {1, 2, 3}  
D. {c, d}

**Correct Answer:** B  
**Explanation:**  
The range consists of actual output values. Since f maps to only a and b, the range is {a, b}. The codomain is {a, b, c, d}, but c and d are not in the range.  
**Difficulty Level:** Medium

---

**Q20. A hash function in computer science is an example of:**

A. A bijective function  
B. An injective function  
C. A many-to-one function  
D. An inverse function

**Correct Answer:** C  
**Explanation:**  
Hash functions are typically many-to-one functions where multiple inputs can map to the same output (hash collisions). They're designed to distribute inputs across a finite set of hash values.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Statement I: If f: A → B and g: B → C are both bijective, then g ∘ f is bijective.**  
**Statement II: If g ∘ f is bijective, then both f and g must be bijective.**

A. Only Statement I is correct  
B. Only Statement II is correct  
C. Both statements are correct  
D. Neither statement is correct

**Correct Answer:** A  
**Explanation:**  
Statement I is correct: composition of bijections is a bijection. Statement II is false: g ∘ f can be bijective even if f or g individually are not. For example, f could be injective and g surjective without both being bijective.  
**Difficulty Level:** Hard

---

**Q22. How many bijective functions exist from a set A with n elements to itself?**

A. n²  
B. 2ⁿ  
C. n!  
D. 2^(n²)

**Correct Answer:** C  
**Explanation:**  
A bijection from A to A is a permutation of A. The number of permutations of n elements is n! (n factorial). Each bijection represents a different way to rearrange the n elements.  
**Difficulty Level:** Hard

---

**Q23. Let f: ℝ → ℝ be defined by f(x) = x³. What is f⁻¹(8)?**

A. 2  
B. 4  
C. 8  
D. No inverse exists

**Correct Answer:** A  
**Explanation:**  
f(x) = x³ is bijective on ℝ, so f⁻¹ exists. To find f⁻¹(8), we solve x³ = 8, which gives x = 2. Therefore, f⁻¹(8) = 2.  
**Difficulty Level:** Hard

---

**Q24. If |A| = m and |B| = n, how many functions exist from A to B?**

A. m^n  
B. n^m  
C. m × n  
D. m!

**Correct Answer:** B  
**Explanation:**  
For each of the m elements in A, there are n choices in B. By the multiplication principle, the total number of functions is n × n × ... × n (m times) = n^m.  
**Difficulty Level:** Hard

---

**Q25. The function f: ℝ - {1} → ℝ - {1} defined by f(x) = (x+1)/(x-1) is:**

A. Injective only  
B. Surjective only  
C. Bijective  
D. Neither injective nor surjective

**Correct Answer:** C  
**Explanation:**  
This function is bijective. It's injective (can be verified algebraically), and surjective (for any y ≠ 1, we can solve y = (x+1)/(x-1) to get x = (y+1)/(y-1), which exists and is ≠ 1). The inverse is f⁻¹(x) = (x+1)/(x-1), making f self-inverse.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 02 MCQs](Chapter_02_Relations.md) | [🏠 MCQs Home](../README.md) | [Next: Chapter 04 MCQs ➡️](Chapter_04_Natural_Numbers.md)

</div>
