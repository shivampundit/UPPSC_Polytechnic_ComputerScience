# Tricks, Tips and Common Mistakes

## Set Theory

### Tips:
✅ Draw Venn diagrams for complex problems
✅ Use inclusion-exclusion for multiple sets
✅ Remember: |P(A)| = 2^|A|

### Common Mistakes:
❌ Forgetting to subtract intersection in |A ∪ B|
❌ Treating {a} same as a (set vs element)
❌ Writing {1,1,2} instead of {1,2}

## Functions

### Tips:
✅ Check if every input maps to exactly one output
✅ For bijective: must be both injective and surjective
✅ Only bijective functions have inverses

### Common Mistakes:
❌ Confusing injective (different in → different out) with surjective (all out achieved)
❌ Thinking all functions have inverses
❌ Forgetting that P(n,r) ≥ C(n,r) always

## Mathematical Induction

### Tips:
✅ Always prove base case first
✅ Must use inductive hypothesis in inductive step
✅ State assumption clearly

### Common Mistakes:
❌ Forgetting base case
❌ Not using P(k) to prove P(k+1)
❌ Assuming what you want to prove

## Proof Techniques

### Tips:
✅ Try direct proof first
✅ Use contrapositive when negation easier
✅ Contradiction good for impossibility statements

### Common Mistakes:
❌ In contradiction, assuming what to prove instead of negation
❌ Not clearly stating which proof technique used
❌ Confusing contrapositive with contradiction

## Trees

### Tips:
✅ Remember: n nodes ⇒ n-1 edges
✅ BST inorder traversal gives sorted order
✅ Maximum nodes at level i: 2^i

### Common Mistakes:
❌ Confusing height (root to leaf) with depth (root to node)
❌ Forgetting that complete tree fills left to right
❌ Thinking all binary trees are BSTs

## Graphs

### Tips:
✅ Σ degrees = 2|E| (handshaking lemma)
✅ BFS for shortest path, DFS for cycles
✅ Euler circuit: all even degrees

### Common Mistakes:
❌ Forgetting graph can be disconnected
❌ Confusing Euler path (0 or 2 odd) with circuit (all even)
❌ Thinking Hamiltonian is easy (it's NP-complete!)

## Combinatorics

### Tips:
✅ Permutation: order matters (P)
✅ Combination: order doesn't matter (C)
✅ Remember: P(n,r) = C(n,r) × r!

### Common Mistakes:
❌ Using permutation when should use combination
❌ Forgetting 0! = 1
❌ Computing C(n,r) with r > n (undefined!)

## Quick Decision Guide

**When to use:**
- **Permutation**: Arranging (passwords, rankings)
- **Combination**: Selecting (committees, teams)
- **Induction**: Proving for all natural numbers
- **Contradiction**: Proving impossibility
- **BFS**: Shortest path (unweighted)
- **DFS**: Detecting cycles, topology sort

---

[🏠 Back to Main](../README.md)
