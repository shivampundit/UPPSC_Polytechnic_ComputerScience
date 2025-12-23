# Chapter-Wise Numerical Problems

## Chapter 01: Set Theory

**Problem 1**: If |A| = 5, |B| = 8, and |A ∩ B| = 3, find |A ∪ B|.
**Solution**: |A ∪ B| = |A| + |B| - |A ∩ B| = 5 + 8 - 3 = 10

**Problem 2**: How many elements in power set of A = {1, 2, 3, 4}?
**Solution**: |P(A)| = 2^|A| = 2^4 = 16

**Problem 3**: If |A × B| = 24 and |A| = 6, find |B|.
**Solution**: |A × B| = |A| × |B| ⇒ 24 = 6 × |B| ⇒ |B| = 4

## Chapter 02: Relations

**Problem 1**: Find number of reflexive relations on set with 3 elements.
**Solution**: Reflexive requires 3 diagonal pairs mandatory, 6 optional pairs.
Answer: 2^6 = 64

**Problem 2**: How many relations possible from A to B where |A|=3 and |B|=4?
**Solution**: |A × B| = 3 × 4 = 12, so 2^12 = 4096 relations

## Chapter 03: Functions

**Problem 1**: How many functions from A to B where |A|=3 and |B|=4?
**Solution**: 4^3 = 64

**Problem 2**: How many injective functions from A to B where |A|=3 and |B|=5?
**Solution**: P(5,3) = 5!/(5-3)! = 5!/2! = 60

## Chapter 04: Natural Numbers (Induction)

**Problem 1**: Prove Σᵢ₌₁ⁿ i = n(n+1)/2 by induction.
**Solution**: [See theory chapter for complete proof]

## Chapter 11: Trees

**Problem 1**: Maximum nodes in binary tree of height 3?
**Solution**: 2^(3+1) - 1 = 2^4 - 1 = 15

**Problem 2**: Minimum height for binary tree with 10 nodes?
**Solution**: ⌈log₂(10+1)⌉ - 1 = ⌈log₂11⌉ - 1 = 4 - 1 = 3

## Chapter 12: Graphs

**Problem 1**: Maximum edges in simple undirected graph with 6 vertices?
**Solution**: n(n-1)/2 = 6(5)/2 = 15

**Problem 2**: Verify handshaking lemma for graph with degrees: 2, 3, 3, 2.
**Solution**: Sum of degrees = 2+3+3+2 = 10 = 2×5 edges ✓

## Chapter 13: Combinatorics

**Problem 1**: P(7,3) = ?
**Solution**: 7!/(7-3)! = 7!/4! = 7×6×5 = 210

**Problem 2**: C(10,4) = ?
**Solution**: 10!/(4!×6!) = (10×9×8×7)/(4×3×2×1) = 210

**Problem 3**: Expand (2x+3)^3 using binomial theorem.
**Solution**: 
- C(3,0)(2x)^3 + C(3,1)(2x)^2(3) + C(3,2)(2x)(9) + C(3,3)(27)
- = 8x^3 + 36x^2 + 54x + 27

**Problem 4**: How many ways to distribute 5 identical candies to 3 children?
**Solution**: Stars and bars: C(5+3-1, 3-1) = C(7,2) = 21

---

[🏠 Back to Main](../README.md)
