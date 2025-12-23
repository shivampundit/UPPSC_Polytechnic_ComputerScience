# Solved Numerical Problems

## Problem 1: Set Operations

**Question**: In a class of 50 students, 30 study Math, 25 study Physics, and 10 study both. How many study neither?

**Solution**:
- Students studying Math or Physics: |M ∪ P| = 30 + 25 - 10 = 45
- Students studying neither: 50 - 45 = 5

## Problem 2: Counting Functions

**Question**: How many bijective functions from set A={1,2,3} to itself?

**Solution**:
- Bijective functions from set to itself = permutations
- Answer: 3! = 6

## Problem 3: Mathematical Induction

**Question**: Prove 2^n > n for all n ∈ ℕ by induction.

**Solution**:
**Base case (n=1)**: 2^1 = 2 > 1 ✓

**Inductive step**: Assume 2^k > k
Need to show: 2^(k+1) > k+1

2^(k+1) = 2 × 2^k > 2k (by hypothesis)

For k ≥ 1: 2k ≥ k+1 ⇒ 2k-k-1 = k-1 ≥ 0 ✓

Therefore 2^(k+1) > k+1 ✓

By induction, 2^n > n for all n ∈ ℕ.

## Problem 4: Binary Tree Height

**Question**: A complete binary tree has 100 nodes. What is its height?

**Solution**:
- Minimum height for n nodes: ⌈log₂(n+1)⌉ - 1
- Height = ⌈log₂(101)⌉ - 1 = ⌈6.66⌉ - 1 = 7 - 1 = 6

## Problem 5: Graph Edges

**Question**: How many edges can a simple undirected graph have with 10 vertices?

**Solution**:
- Maximum edges = n(n-1)/2 = 10(9)/2 = 45

## Problem 6: Permutations

**Question**: How many ways to arrange the letters in "DISCRETE"?

**Solution**:
- Total letters: 8
- E appears twice
- Answer: 8!/2! = 40320/2 = 20,160

## Problem 7: Combinations

**Question**: A committee of 5 is to be formed from 8 men and 6 women. How many ways if at least 3 must be women?

**Solution**:
- 3 women, 2 men: C(6,3) × C(8,2) = 20 × 28 = 560
- 4 women, 1 man: C(6,4) × C(8,1) = 15 × 8 = 120
- 5 women, 0 men: C(6,5) × C(8,0) = 6 × 1 = 6
- Total: 560 + 120 + 6 = 686

## Problem 8: Binomial Coefficient

**Question**: Find coefficient of x^5 in expansion of (1+x)^10.

**Solution**:
- Coefficient = C(10,5) = 10!/(5!×5!) = 252

## Problem 9: Pigeonhole Principle

**Question**: How many people needed to guarantee at least 3 born in same month?

**Solution**:
- Worst case: 2 in each of 12 months = 24 people
- Need 24 + 1 = 25 people to guarantee 3 in some month

## Problem 10: Recurrence Relation

**Question**: Solve T(n) = T(n-1) + n with T(1) = 1.

**Solution**:
- T(1) = 1
- T(2) = T(1) + 2 = 1 + 2 = 3
- T(3) = T(2) + 3 = 3 + 3 = 6
- T(4) = T(3) + 4 = 6 + 4 = 10
- Pattern: T(n) = 1 + 2 + 3 + ... + n = n(n+1)/2

---

[🏠 Back to Main](../README.md)
