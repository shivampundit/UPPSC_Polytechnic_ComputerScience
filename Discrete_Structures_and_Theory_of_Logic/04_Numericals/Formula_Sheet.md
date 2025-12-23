# Formula Sheet - Discrete Structures & Theory of Logic

## Set Theory Formulas

### Basic Operations
- **Union**: A ∪ B = {x | x ∈ A or x ∈ B}
- **Intersection**: A ∩ B = {x | x ∈ A and x ∈ B}
- **Cardinality**: |A ∪ B| = |A| + |B| - |A ∩ B|
- **Power Set**: |P(A)| = 2^|A|
- **Cartesian Product**: |A × B| = |A| × |B|

### Set Laws
- **De Morgan's**: (A ∪ B)' = A' ∩ B', (A ∩ B)' = A' ∪ B'
- **Distributive**: A ∪ (B ∩ C) = (A ∪ B) ∩ (A ∪ C)
- **Absorption**: A ∪ (A ∩ B) = A

## Functions

### Counting Functions
- **Total functions**: n^m from set of size m to set of size n
- **Injective functions**: P(n,m) = n!/(n-m)! when m ≤ n
- **Bijective functions**: n! when |A| = |B| = n

### Composition
- **(g ∘ f)(x) = g(f(x))**

## Mathematical Induction

### Summation Formulas (prove by induction)
- **Σᵢ₌₁ⁿ i = n(n+1)/2**
- **Σᵢ₌₁ⁿ i² = n(n+1)(2n+1)/6**
- **Σᵢ₌₁ⁿ i³ = [n(n+1)/2]²**
- **Σᵢ₌₀ⁿ rⁱ = (rⁿ⁺¹-1)/(r-1)** for r ≠ 1

## Tree Formulas

### Binary Tree
- **Max nodes at level i**: 2^i
- **Max nodes with height h**: 2^(h+1) - 1
- **Min height for n nodes**: ⌈log₂(n+1)⌉ - 1
- **Tree with n nodes**: n-1 edges

### Full Binary Tree
- **If n leaves**: n-1 internal nodes

## Graph Formulas

### Basic Properties
- **Handshaking Lemma**: Σ deg(v) = 2|E|
- **Complete graph Kₙ edges**: n(n-1)/2
- **Tree**: |E| = |V| - 1
- **Connected graph**: |E| ≥ |V| - 1

### Max Edges
- **Simple undirected**: n(n-1)/2
- **Simple directed**: n(n-1)

## Combinatorics Formulas

### Permutations
- **P(n,r) = n!/(n-r)!** - arrangements of r from n
- **Circular permutation**: (n-1)!
- **With repetition**: n!/(n₁! × n₂! × ... × nₖ!)

### Combinations
- **C(n,r) = n!/(r!(n-r))!** - selections of r from n
- **Pascal's Identity**: C(n,r) + C(n,r-1) = C(n+1,r)
- **C(n,0) = C(n,n) = 1**
- **C(n,r) = C(n,n-r)**

### Binomial Theorem
- **(x+y)ⁿ = Σₖ₌₀ⁿ C(n,k) xⁿ⁻ᵏ yᵏ**
- **(1+x)ⁿ = Σₖ₌₀ⁿ C(n,k) xᵏ**

### Advanced Counting
- **Stars and Bars**: Distribute n identical items into k bins = C(n+k-1, k-1)
- **Inclusion-Exclusion**: |A∪B∪C| = |A|+|B|+|C| - |A∩B| - |A∩C| - |B∩C| + |A∩B∩C|
- **Pigeonhole Principle**: n items in m boxes, n>m ⇒ ⌈n/m⌉ in some box

## Propositional Logic

### Equivalences
- **De Morgan's**: ¬(p∨q) ≡ ¬p∧¬q, ¬(p∧q) ≡ ¬p∨¬q
- **Conditional**: p→q ≡ ¬p∨q
- **Contrapositive**: p→q ≡ ¬q→¬p
- **Biconditional**: p↔q ≡ (p→q)∧(q→p)

## Recurrence Relations

### Common Recurrences
- **Fibonacci**: F(n) = F(n-1) + F(n-2), F(0)=0, F(1)=1
- **Tower of Hanoi**: T(n) = 2T(n-1) + 1, T(1)=1 → T(n) = 2ⁿ - 1
- **Binary Search**: T(n) = T(n/2) + 1 → T(n) = log₂n

---

[🏠 Back to Main](../README.md)
