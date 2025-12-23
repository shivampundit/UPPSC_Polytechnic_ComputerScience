# Quick Revision Notes - Discrete Structures & Theory of Logic

## Module 1: Set Theory and Relations

### Set Theory
- **Set**: Collection of distinct objects
- **Operations**: ∪ (union), ∩ (intersection), - (difference), ' (complement)
- **De Morgan's Laws**: (A∪B)' = A'∩B', (A∩B)' = A'∪B'
- **Power Set**: |P(A)| = 2^|A|
- **Cartesian Product**: |A×B| = |A|×|B|

### Relations
- **Properties**: Reflexive, Symmetric, Antisymmetric, Transitive
- **Equivalence Relation**: Reflexive + Symmetric + Transitive
- **Partial Order**: Reflexive + Antisymmetric + Transitive
- **Handshaking Lemma**: Σ degrees = 2|E|

### Functions
- **Injective (one-to-one)**: f(a)=f(b) ⇒ a=b
- **Surjective (onto)**: Range = Codomain
- **Bijective**: Injective + Surjective
- **Composition**: (g∘f)(x) = g(f(x))
- **Inverse exists**: Only for bijective functions

### Natural Numbers
- **Induction**: Base case + Inductive step
- **Strong Induction**: Assume all P(1)...P(k) to prove P(k+1)
- **Well-Ordering**: Every non-empty subset of ℕ has minimum

## Module 2: Proof Methods

### Proof Techniques
- **Direct Proof**: Assume P, derive Q
- **Contrapositive**: Prove ¬Q ⇒ ¬P instead of P ⇒ Q
- **Contradiction**: Assume ¬P, derive contradiction
- **Counter-example**: One example disproves universal statement
- **Induction**: P(1) + [P(k) ⇒ P(k+1)] ⇒ ∀n P(n)

## Module 3: Algebraic Structures

### Groups, Rings, Fields
- **Group**: Closure, Associativity, Identity, Inverse
- **Abelian Group**: Group + Commutativity
- **Ring**: (R,+) abelian group + associative multiplication + distributive
- **Field**: Commutative ring + multiplicative inverses for non-zero elements

### Lattices
- **Poset**: Reflexive + Antisymmetric + Transitive
- **Lattice**: Every pair has join (∨) and meet (∧)
- **Boolean Algebra**: Complemented distributive lattice

## Module 4: Logic and Discrete Structures

### Propositional Logic
- **Connectives**: ¬ (NOT), ∧ (AND), ∨ (OR), → (IMPLIES), ↔ (IFF)
- **p → q**: False only when p=T and q=F
- **Tautology**: Always true (p ∨ ¬p)
- **Contradiction**: Always false (p ∧ ¬p)
- **De Morgan's**: ¬(p∨q) ≡ ¬p∧¬q, ¬(p∧q) ≡ ¬p∨¬q

### Trees
- **n nodes ⇒ n-1 edges**
- **Binary Tree**: Max nodes at level i = 2^i
- **Height h**: Max nodes = 2^(h+1) - 1
- **Traversals**: Preorder (NLR), Inorder (LNR), Postorder (LRN)
- **BST**: Inorder gives sorted sequence

### Graphs
- **G = (V, E)**: Vertices and Edges
- **Degree sum**: Σ deg = 2|E|
- **Complete graph Kₙ**: n(n-1)/2 edges
- **BFS**: Level-order, uses queue
- **DFS**: Depth-first, uses stack
- **Euler Circuit**: All vertices even degree

### Combinatorics
- **Permutation**: P(n,r) = n!/(n-r)! (order matters)
- **Combination**: C(n,r) = n!/(r!(n-r)!) (order doesn't matter)
- **Binomial**: (x+y)^n = Σ C(n,k) x^(n-k) y^k
- **Pigeonhole**: n items in m boxes, n>m ⇒ some box has >1 item
- **Inclusion-Exclusion**: |A∪B| = |A| + |B| - |A∩B|

---

[🏠 Back to Main](../README.md)
