# Chapter 05: Growth of Functions

## 1. Chapter Objective
To understand how functions grow with input size and learn asymptotic notations (Big O, Omega, Theta) to describe algorithm efficiency mathematically.

## 2. Syllabus Coverage
* **Topic:** Growth of Functions
* **Module:** 01 (Algorithm Fundamentals)

## 3. Conceptual Introduction
When comparing algorithms, we need a mathematical language that describes how their running time grows as input size increases. Growth of functions provides this language through asymptotic analysis.

* **The Big Picture:** We don't care if an algorithm takes 5n or 10n operations—both are linear. We care about the **order of growth**: linear (n), quadratic (n²), or exponential (2ⁿ).
* **Why Asymptotic Analysis?** It lets us ignore constant factors and focus on what really matters for large inputs—the fundamental nature of the algorithm.

## 4. Core Theory Explanation

### A. Asymptotic Notations

Asymptotic notations describe limiting behavior of functions as input size approaches infinity.

**1. Big O Notation (O) - Upper Bound**

**Definition:** f(n) = O(g(n)) if there exist positive constants c and n₀ such that:
```
0 ≤ f(n) ≤ c · g(n) for all n ≥ n₀
```

**Meaning:** f(n) grows no faster than g(n) (upper bound)

**Example:** f(n) = 3n² + 2n + 5
- f(n) = O(n²) because 3n² + 2n + 5 ≤ 4n² for n ≥ 5
- We can choose c = 4, n₀ = 5

**Visual:**
```
f(n)
 ↑
 │      c·g(n)
 │     /
 │    /  f(n)
 │   /  /
 │  /  /
 │ /  /
 │/__/________→ n₀    n
```

**2. Big Omega Notation (Ω) - Lower Bound**

**Definition:** f(n) = Ω(g(n)) if there exist positive constants c and n₀ such that:
```
0 ≤ c · g(n) ≤ f(n) for all n ≥ n₀
```

**Meaning:** f(n) grows at least as fast as g(n) (lower bound)

**Example:** f(n) = 3n² + 2n + 5
- f(n) = Ω(n²) because 3n² + 2n + 5 ≥ 3n² ≥ n² for all n ≥ 1
- We can choose c = 1, n₀ = 1

**3. Big Theta Notation (Θ) - Tight Bound**

**Definition:** f(n) = Θ(g(n)) if there exist positive constants c₁, c₂, and n₀ such that:
```
0 ≤ c₁ · g(n) ≤ f(n) ≤ c₂ · g(n) for all n ≥ n₀
```

**Meaning:** f(n) grows exactly as fast as g(n) (tight bound)

**Example:** f(n) = 3n² + 2n + 5
- f(n) = Θ(n²) because it's both O(n²) and Ω(n²)
- We can choose c₁ = 1, c₂ = 4, n₀ = 5

**Visual:**
```
f(n)
 ↑
 │    c₂·g(n)
 │   /
 │  /  f(n)
 │ /  /
 │/  / c₁·g(n)
 │__/__________→ n₀    n
```

**4. Little o Notation (o) - Strict Upper Bound**

**Definition:** f(n) = o(g(n)) if for any constant c > 0, there exists n₀ such that:
```
0 ≤ f(n) < c · g(n) for all n ≥ n₀
```

**Meaning:** f(n) grows strictly slower than g(n)

**Example:** n = o(n²) but n² ≠ o(n²)

**5. Little omega Notation (ω) - Strict Lower Bound**

**Definition:** f(n) = ω(g(n)) if for any constant c > 0, there exists n₀ such that:
```
0 ≤ c · g(n) < f(n) for all n ≥ n₀
```

**Meaning:** f(n) grows strictly faster than g(n)

**Example:** n² = ω(n) but n² ≠ ω(n²)

### B. Properties of Asymptotic Notations

**1. Transitivity:**
- If f(n) = O(g(n)) and g(n) = O(h(n)), then f(n) = O(h(n))
- Same for Ω and Θ

**2. Reflexivity:**
- f(n) = O(f(n))
- f(n) = Ω(f(n))
- f(n) = Θ(f(n))

**3. Symmetry:**
- f(n) = Θ(g(n)) if and only if g(n) = Θ(f(n))

**4. Transpose Symmetry:**
- f(n) = O(g(n)) if and only if g(n) = Ω(f(n))

### C. Common Growth Rates (Slowest to Fastest)

| Notation | Name | Example |
|:---|:---|:---|
| O(1) | Constant | Array access |
| O(log log n) | Double logarithmic | - |
| O(log n) | Logarithmic | Binary search |
| O(√n) | Square root | Prime checking |
| O(n) | Linear | Linear search |
| O(n log n) | Linearithmic | Merge sort |
| O(n²) | Quadratic | Bubble sort |
| O(n³) | Cubic | Matrix multiplication |
| O(2ⁿ) | Exponential | Subset generation |
| O(n!) | Factorial | Permutation generation |

**Comparison for n = 1000:**
```
O(log n) ≈ 10
O(n) = 1,000
O(n log n) ≈ 10,000
O(n²) = 1,000,000
O(2ⁿ) ≈ 10³⁰⁰ (universe can't compute!)
```

### D. Rules for Asymptotic Analysis

**1. Drop Constants:**
- 5n = O(n), not O(5n)
- 100n² = O(n²), not O(100n²)

**2. Drop Lower Order Terms:**
- n² + n = O(n²), not O(n² + n)
- n³ + n² + n = O(n³)

**3. Addition Rule:**
- If T₁(n) = O(f(n)) and T₂(n) = O(g(n))
- Then T₁(n) + T₂(n) = O(max(f(n), g(n)))

**Example:** O(n²) + O(n) = O(n²)

**4. Multiplication Rule:**
- If T₁(n) = O(f(n)) and T₂(n) = O(g(n))
- Then T₁(n) × T₂(n) = O(f(n) × g(n))

**Example:** O(n) × O(n) = O(n²)

### E. Analyzing Logarithms

**Important Property:**
log_a(n) = Θ(log_b(n)) for any constants a, b > 1

**Why?** Because log_a(n) = log_b(n) / log_b(a)

**Therefore:** We can write O(log n) without specifying base!

**Common Logarithm Identities:**
- log(ab) = log a + log b
- log(aᵇ) = b log a
- log(a/b) = log a - log b
- log(1) = 0
- log(aˡᵒᵍ ᵇ) = log b × log a

## 5. Definitions & Key Terminology

| Term | Definition |
|:---|:---|
| **Asymptotic** | Behavior as input size approaches infinity |
| **Upper Bound (O)** | Function grows no faster than given rate |
| **Lower Bound (Ω)** | Function grows at least as fast as given rate |
| **Tight Bound (Θ)** | Function grows exactly at given rate |
| **Order of Growth** | Rate at which function increases |
| **Dominant Term** | Fastest-growing term in expression |

## 6. Visual Learning

**TABLE: Asymptotic Notation Comparison**
| Notation | Meaning | Example | Analogy |
|:---|:---|:---|:---|
| O | Upper bound | f(n) ≤ g(n) | Speed limit |
| Ω | Lower bound | f(n) ≥ g(n) | Minimum wage |
| Θ | Tight bound | f(n) = g(n) | Exact fit |
| o | Strict upper | f(n) < g(n) | Strictly less than limit |
| ω | Strict lower | f(n) > g(n) | Strictly more than minimum |

**DIAGRAM: Growth Rate Visualization (log scale)**
```
Time
 ↑
10⁶│                           O(2ⁿ)
   │                          /
10⁵│                         /
   │                        / O(n!)
10⁴│                   O(n³)/
   │                   /   /
10³│              O(n²)  /
   │              /     /
10²│         O(n log n)/
   │         /      /
10¹│    O(n)    /
   │   /    /
10⁰│O(log n)/
   │  O(1)/__________________→ n
   0    10   100   1000
```

## 7. Solved Examples

**Example 1:** Prove that 2n² + 3n + 1 = O(n²)

**Solution:**
We need to find c and n₀ such that 2n² + 3n + 1 ≤ c·n² for all n ≥ n₀

2n² + 3n + 1 ≤ 2n² + 3n² + n² (for n ≥ 1)
               = 6n²

Choose c = 6, n₀ = 1
Therefore, 2n² + 3n + 1 = O(n²) ✓

**Example 2:** Prove that n² = Ω(n)

**Solution:**
We need to find c and n₀ such that n² ≥ c·n for all n ≥ n₀

n² ≥ n for all n ≥ 1

Choose c = 1, n₀ = 1
Therefore, n² = Ω(n) ✓

**Example 3:** Determine if 3n + 2 = Θ(n)

**Solution:**
Need to prove both O(n) and Ω(n):

**Upper bound (O):**
3n + 2 ≤ 3n + 2n = 5n for n ≥ 1
Choose c₂ = 5, n₀ = 1 ✓

**Lower bound (Ω):**
3n + 2 ≥ 3n for all n ≥ 1
Choose c₁ = 3, n₀ = 1 ✓

Therefore, 3n + 2 = Θ(n) ✓

**Example 4:** Compare n² and n log n

**Solution:**
For large n, n² grows faster than n log n
- n log n = o(n²)
- n² = ω(n log n)

## 8. Lecturer Notes

* **Analogy:** Think of asymptotic notation like describing heights:
  - O (upper bound): "John is at most 6 feet tall"
  - Ω (lower bound): "John is at least 5 feet tall"
  - Θ (tight bound): "John is exactly 5'10" tall"

* **Common Student Mistakes:**
  - Using O when they mean Θ (saying "O(n)" when the tight bound is known)
  - Forgetting to drop constants and lower-order terms
  - Confusing little-o with Big-O

* **Teaching Tip:** Use graphs to show how functions grow for different n values

## 9. Exam-Oriented Highlights

* **V. Imp:** Definitions of O, Ω, and Θ notations
* **V. Imp:** Proving asymptotic relationships mathematically
* **V. Imp:** Comparing growth rates: O(log n) < O(n) < O(n log n) < O(n²)
* **V. Imp:** Rules for dropping constants and lower-order terms
* **Imp:** Properties of asymptotic notations (transitivity, reflexivity)
* **Imp:** Little-o and little-omega notations

## 10. Practice Problems

**Problem 1:** Prove or disprove: 10n² + 5n = O(n)
**Answer:** False. 10n² + 5n grows as n², not n.

**Problem 2:** Find tight bound for T(n) = 2n³ + 3n² + 5
**Answer:** Θ(n³)

**Problem 3:** Order these functions by growth rate (slowest to fastest):
n!, 2ⁿ, n², n log n, log n, n

**Answer:** log n < n < n log n < n² < 2ⁿ < n!

## 11. Summary

- Asymptotic notations describe function growth as n → ∞
- O: upper bound (≤), Ω: lower bound (≥), Θ: tight bound (=)
- Drop constants and lower-order terms
- Common order: O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ) < O(n!)
- Use Θ when exact growth rate is known, O for upper bound guarantees

---

## 📑 Navigation

⬅️ [Previous: Chapter 04 - Complexity of Algorithms](Chapter_04_Complexity_of_Algorithms.md) | 🏠 [Home](../../README.md) | ➡️ [Next: Chapter 06 - Performance Measurements](Chapter_06_Performance_Measurements.md)

---

**Master asymptotic analysis - it's the mathematical foundation of algorithm analysis!**
