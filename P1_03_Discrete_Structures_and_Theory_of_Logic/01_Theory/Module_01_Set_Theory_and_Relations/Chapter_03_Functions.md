# Chapter 03: Functions

## 1. Chapter Objective
To understand functions as special relations, their types, composition, inverse, and applications in mathematics and computer science.

## 2. Syllabus Coverage
* **Topic:** Functions
* **Module:** 01 (Set Theory and Relations)

## 3. Conceptual Introduction
A function is a special type of relation where each input has exactly one output. Functions are the mathematical foundation of programming and algorithms.

* **The Big Picture:** Functions transform inputs to outputs systematically. In programming, every method/function you write is a mathematical function applied to solve problems.
* **Why Functions Matter:** Algorithms are functions, programs are functions, mathematical models use functions. Understanding functions rigorously is essential for computer science.

## 4. Core Theory Explanation

### A. Definition of a Function

**Function:** A relation f from set A to set B where each element in A is related to exactly one element in B.

**Notation:**
- f: A → B (read as "f from A to B")
- f(a) = b means element a maps to element b
- A is called the **domain**
- B is called the **codomain**
- {f(a) | a ∈ A} is called the **range** or **image**

**Key Property:** For each a ∈ A, there exists unique b ∈ B such that f(a) = b

**Example:**
f: ℕ → ℕ defined by f(x) = 2x
f(1) = 2, f(2) = 4, f(3) = 6, ...

### B. Function vs Relation

| Aspect | Relation | Function |
|:-------|:---------|:---------|
| Definition | Subset of A × B | Special relation |
| Mapping | Element can map to 0, 1, or many | Each element maps to exactly 1 |
| Example | {(1,2), (1,3), (2,4)} | {(1,2), (2,3), (3,4)} |
| Notation | R ⊆ A × B | f: A → B |

**Not a Function Examples:**
1. {(1,2), (1,3)} - one input, two outputs
2. {(2,3), (3,4)} - element 1 has no mapping

### C. Types of Functions

**1. Injective (One-to-One):**
Different inputs produce different outputs
- Definition: f(a₁) = f(a₂) ⇒ a₁ = a₂
- Example: f(x) = 2x on ℝ

**2. Surjective (Onto):**
Every element in codomain is mapped by some element in domain
- Definition: ∀b ∈ B, ∃a ∈ A such that f(a) = b
- Range = Codomain
- Example: f: ℝ → ℝ, f(x) = x³

**3. Bijective (One-to-One and Onto):**
Both injective and surjective
- Perfect pairing between domain and codomain
- Example: f(x) = 3x + 2 from ℝ to ℝ

**4. Identity Function:**
I: A → A where I(a) = a for all a ∈ A
- Maps every element to itself

**5. Constant Function:**
f: A → B where f(a) = c for all a ∈ A (c is fixed)
- All inputs map to same output

### D. Special Functions

**1. Floor Function ⌊x⌋:**
Greatest integer ≤ x
- ⌊3.7⌋ = 3, ⌊-2.3⌋ = -3, ⌊5⌋ = 5

**2. Ceiling Function ⌈x⌉:**
Smallest integer ≥ x
- ⌈3.2⌉ = 4, ⌈-2.8⌉ = -2, ⌈5⌉ = 5

**3. Modulo Function:**
a mod n = remainder when a is divided by n
- 17 mod 5 = 2, 20 mod 4 = 0

**4. Absolute Value Function:**
|x| = x if x ≥ 0, -x if x < 0

### E. Composition of Functions

**Composition (g ∘ f):** If f: A → B and g: B → C, then g ∘ f: A → C
- (g ∘ f)(x) = g(f(x))
- Read as "g composed with f" or "g circle f"

**Example:**
f(x) = x + 2, g(x) = 3x
(g ∘ f)(x) = g(f(x)) = g(x + 2) = 3(x + 2) = 3x + 6

**Properties:**
- Composition is associative: h ∘ (g ∘ f) = (h ∘ g) ∘ f
- Composition is NOT commutative: g ∘ f ≠ f ∘ g in general
- Identity: f ∘ I = I ∘ f = f

### F. Inverse Functions

**Inverse Function f⁻¹:** If f: A → B is bijective, then f⁻¹: B → A exists such that:
- f⁻¹(f(x)) = x for all x ∈ A
- f(f⁻¹(y)) = y for all y ∈ B

**Conditions for Inverse:**
- Function must be bijective (one-to-one and onto)

**Finding Inverse:**
1. Write y = f(x)
2. Solve for x in terms of y
3. Replace x with f⁻¹(y)

**Example:**
f(x) = 2x + 3
y = 2x + 3
x = (y - 3)/2
f⁻¹(y) = (y - 3)/2

**Verification:**
f(f⁻¹(y)) = 2((y-3)/2) + 3 = y - 3 + 3 = y ✓

## 5. Table: Comparing Function Types

| Function Type | Property | Example |
|:-------------|:---------|:--------|
| **Injective** | f(a) = f(b) ⇒ a = b | f(x) = 2x |
| **Surjective** | Range = Codomain | f: ℝ → ℝ⁺, f(x) = x² won't work; f: ℝ → ℝ, f(x) = x³ works |
| **Bijective** | Injective + Surjective | f(x) = 3x + 1 |
| **Identity** | f(x) = x | I(5) = 5 |
| **Constant** | f(x) = c | f(x) = 7 for all x |

## 6. Visual Learning

**DIAGRAM DESCRIPTION: Injective Function**
```
Set A: {1, 2, 3}
Set B: {a, b, c, d}
Arrows: 1→a, 2→b, 3→c
Note: Different inputs go to different outputs
Element d is not mapped (that's okay for injective)
```

**DIAGRAM DESCRIPTION: Surjective Function**
```
Set A: {1, 2, 3, 4}
Set B: {a, b, c}
Arrows: 1→a, 2→b, 3→c, 4→a
Note: Every element in B is hit by at least one arrow
```

**DIAGRAM DESCRIPTION: Bijective Function**
```
Set A: {1, 2, 3}
Set B: {a, b, c}
Arrows: 1→a, 2→b, 3→c
Note: Perfect one-to-one pairing
```

**FLOWCHART: Checking if Relation is a Function**
```
Start
  ↓
Is each element in domain mapped?
  ↓ No → Not a function (STOP)
  ↓ Yes
Does any element map to more than one output?
  ↓ Yes → Not a function (STOP)
  ↓ No
It's a function (STOP)
```

## 7. Solved Examples

**Example 1:** Is f = {(1,a), (2,b), (3,c)} a function from A = {1,2,3} to B = {a,b,c,d}?

**Solution:**
YES - Each element in domain {1,2,3} maps to exactly one element in codomain.

**Example 2:** Check if f(x) = x² from ℝ to ℝ is injective, surjective, or bijective.

**Solution:**
- Injective? NO - f(-2) = f(2) = 4 but -2 ≠ 2
- Surjective? NO - No real x gives f(x) = -1
- Bijective? NO

**Example 3:** Find (g ∘ f)(x) if f(x) = x² and g(x) = x + 1

**Solution:**
(g ∘ f)(x) = g(f(x)) = g(x²) = x² + 1

**Example 4:** Find the inverse of f(x) = 5x - 3

**Solution:**
y = 5x - 3
5x = y + 3
x = (y + 3)/5
f⁻¹(x) = (x + 3)/5

## 8. Applications in Computer Science

1. **Programming:** Every function/method is a mathematical function
2. **Cryptography:** Bijective functions for encryption (invertible)
3. **Hashing:** Hash functions map data to fixed-size values
4. **Databases:** Functions in SQL queries, stored procedures
5. **Compilers:** Translation functions from source to machine code
6. **Graphics:** Transformation functions for rendering

## 9. Lecturer Notes

* **Analogy:**
  - **Function:** Like a vending machine - insert coin (input), get specific item (output)
  - **Injective:** Different buttons give different items (no duplicates)
  - **Surjective:** Every item in machine can be obtained by some button
  - **Bijective:** Each button gives unique item, all items available

* **Common Mistake:** Students think all functions have inverses. Emphasize that only bijective functions have inverses.

* **Teaching Tip:** Use arrow diagrams for small finite sets to visualize different function types.

## 10. Exam-Oriented Highlights

* **V. Imp:** A function must map each domain element to exactly one codomain element
* **V. Imp:** Bijective ⟺ Injective + Surjective
* **V. Imp:** Only bijective functions have inverses
* **Q:** How many functions from A to B where |A|=m and |B|=n?
  **A:** n^m
* **Q:** How many injective functions from A to B where |A|=m and |B|=n (m≤n)?
  **A:** P(n,m) = n!/(n-m)!
* **Q:** If f(x) = 3x + 2, what is f⁻¹(x)?
  **A:** f⁻¹(x) = (x-2)/3

## 11. Common Problems and Solutions

**Problem 1:** Prove that if f: A → B and g: B → C are bijective, then g ∘ f is bijective.

**Solution:**
- Injective: If (g ∘ f)(a₁) = (g ∘ f)(a₂), then g(f(a₁)) = g(f(a₂))
  Since g is injective, f(a₁) = f(a₂)
  Since f is injective, a₁ = a₂
- Surjective: For any c ∈ C, since g is surjective, ∃b ∈ B with g(b) = c
  Since f is surjective, ∃a ∈ A with f(a) = b
  Thus (g ∘ f)(a) = c
Therefore, g ∘ f is bijective.

**Problem 2:** Find the range of f: ℕ → ℕ where f(x) = x²

**Solution:**
Range = {1, 4, 9, 16, 25, ...} = {n² | n ∈ ℕ}
Not all natural numbers are perfect squares, so range ≠ codomain.

## 12. Key Takeaways

1. ✅ A function maps each input to exactly one output
2. ✅ Injective (one-to-one): different inputs → different outputs
3. ✅ Surjective (onto): every output is achieved
4. ✅ Bijective: both injective and surjective
5. ✅ Composition: (g ∘ f)(x) = g(f(x))
6. ✅ Only bijective functions have inverses
7. ✅ Functions are fundamental to programming and algorithms

## 13. Summary

Functions are special relations where each input maps to exactly one output. Understanding function types (injective, surjective, bijective), composition, and inverses is crucial for computer science, as programming constructs, algorithms, and mathematical models all rely on function concepts.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 02: Relations](Chapter_02_Relations.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 04: Natural Numbers ➡️](Chapter_04_Natural_Numbers.md)

</div>
