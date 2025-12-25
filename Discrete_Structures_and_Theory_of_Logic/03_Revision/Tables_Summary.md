# Tables Summary - Discrete Structures & Theory of Logic

### Contents
- Set Operations
- Relation Properties
- Function Types
- Logical Connectives (Truth Tables)
- Algebraic Structures Comparison
- Graph Types
- Combinatorics Formulas

## Set Operations

| Operation | Symbol | Definition | Example |
|:----------|:-------|:-----------|:--------|
| Union | A ∪ B | {x | x∈A or x∈B} | {1,2}∪{2,3} = {1,2,3} |
| Intersection | A ∩ B | {x | x∈A and x∈B} | {1,2}∩{2,3} = {2} |
| Difference | A - B | {x | x∈A and x∉B} | {1,2}-{2,3} = {1} |
| Complement | A' | {x | x∈U and x∉A} | If U={1,2,3}, A={1}, then A'={2,3} |

## Relation Properties

| Property | Definition | Example |
|:---------|:-----------|:--------|
| Reflexive | ∀a, (a,a)∈R | "=" on ℝ |
| Symmetric | (a,b)∈R ⇒ (b,a)∈R | "is sibling of" |
| Antisymmetric | (a,b)∈R ∧ (b,a)∈R ⇒ a=b | "≤" on ℝ |
| Transitive | (a,b)∈R ∧ (b,c)∈R ⇒ (a,c)∈R | "is ancestor of" |

## Function Types

| Type | Property | Example |
|:-----|:---------|:--------|
| Injective | Different inputs → different outputs | f(x)=2x |
| Surjective | Every output achieved | f:ℝ→ℝ, f(x)=x³ |
| Bijective | Injective + Surjective | f(x)=3x+1 |

## Logical Connectives Truth Tables

### Negation (¬)
| p | ¬p |
|---|---|
| T | F |
| F | T |

### Conjunction (∧)
| p | q | p∧q |
|---|---|-----|
| T | T | T |
| T | F | F |
| F | T | F |
| F | F | F |

### Disjunction (∨)
| p | q | p∨q |
|---|---|-----|
| T | T | T |
| T | F | T |
| F | T | T |
| F | F | F |

### Implication (→)
| p | q | p→q |
|---|---|-----|
| T | T | T |
| T | F | F |
| F | T | T |
| F | F | T |

## Algebraic Structure Comparison

| Structure | Operations | Closure | Assoc | Identity | Inverse | Commutative |
|:----------|:-----------|:--------|:------|:---------|:--------|:------------|
| Semigroup | 1 | ✓ | ✓ | | | |
| Monoid | 1 | ✓ | ✓ | ✓ | | |
| Group | 1 | ✓ | ✓ | ✓ | ✓ | Maybe |
| Ring | 2 | ✓ | ✓ | ✓(+) | ✓(+) | ✓(+) |
| Field | 2 | ✓ | ✓ | ✓ | ✓ | ✓ |

## Graph Types

| Type | Edges | Direction | Applications |
|:-----|:------|:----------|:-------------|
| Undirected | Bidirectional | No | Friendships |
| Directed | One-way | Yes | Web links |
| Weighted | Has costs | Maybe | Road networks |
| Tree | n-1 edges | No | Hierarchies |
| DAG | Acyclic | Yes | Dependencies |

## Combinatorics Formulas

| Formula | Expression | Usage |
|:--------|:-----------|:------|
| Permutation | P(n,r) = n!/(n-r)! | Order matters |
| Combination | C(n,r) = n!/(r!(n-r)!) | Order doesn't matter |
| Factorial | n! = n×(n-1)×...×2×1 | Total arrangements |

---

[🏠 Back to Main](../README.md)

### Exam Traps
- Truth tables: implication `p→q` is true when `p` is false; avoid intuition traps.
- Equivalence of functions: bijection requires both injective and surjective.
- Relations: antisymmetry vs symmetry confusion; check definitions carefully.
- Counting: use inclusion–exclusion for overlapping sets; avoid double counting.
