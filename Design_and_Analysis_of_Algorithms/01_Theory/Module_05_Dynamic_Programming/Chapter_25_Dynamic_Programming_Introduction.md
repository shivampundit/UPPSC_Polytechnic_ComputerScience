# Chapter 25: Dynamic Programming Introduction

## 1. Chapter Objective
Learn the DP paradigm: when and why to use it, how to define states and transitions, choose memoization vs tabulation, prove correctness with invariants, and analyze time/space.

## 2. Syllabus Coverage
* Topic: Dynamic Programming (Introduction)  
* Module: 05 (Dynamic Programming)

## 3. Conceptual Introduction
Dynamic programming solves optimization and counting problems by breaking them into overlapping subproblems with optimal substructure. It stores intermediate results to avoid recomputation, turning exponential recursion into polynomial-time algorithms.

* Big Picture: DP is “recursion with caching” (top-down) or “filling a table” (bottom-up).  
* Why It Matters: Many classical problems—edit distance, LIS, matrix-chain multiplication, knapsack—are best tackled with DP.

## 4. Core Theory Explanation

### A. Two Pillars
1. Optimal substructure: An optimal solution contains optimal solutions to subproblems.  
2. Overlapping subproblems: The same subproblems recur many times in naive recursion.

### B. Designing a DP
1. Define state: What subproblem does DP[x] or DP[i][j] represent?  
2. Write recurrence: Express DP[state] in terms of smaller states.  
3. Base cases: Initialize minimal states to known answers.  
4. Order of evaluation: Topological order so dependencies are computed first.  
5. Reconstruction: Track choices to rebuild the optimal solution.

### C. Memoization vs Tabulation
* Memoization (top-down): Cache results of recursive calls; natural when recursion is easy to write.  
* Tabulation (bottom-up): Iteratively fill a table; better control over order and memory; avoids recursion overhead.

### D. DP as DAG
States form nodes in a directed acyclic graph; edges represent transitions. A valid evaluation order is any topological order of this DAG.

## 5. Definitions & Key Terminology
* State: Encodes a subproblem (e.g., prefix length, indices, remaining capacity).  
* Transition: Relation that moves from larger to smaller subproblems.  
* Base case: Trivial subproblems with direct answers.  
* Complexity: Sum over states × transitions per state.  
* Space optimization: Rolling arrays, in-place updates when dependencies allow.

## 6. Visual Learning (Descriptions)
* Table filling: 2D grid for edit distance; arrows show dependencies.  
* DAG perspective: Nodes (states) with edges indicating valid transitions.

## 7. Properties and Analysis
1. Correctness via induction on state order: if all smaller states are correct, recurrence yields correct larger states.  
2. Complexity: O(#states × #transitions). Example: edit distance O(nm).  
3. Memory: Often reducible using dependency structure (e.g., last row/column only).  
4. Pitfalls: Wrong state definition, missing base cases, cycles (illegal), double-counting.

## 8. Worked Examples (Brief)
### A. Edit Distance (Levenshtein)
State: DP[i][j] = min edits to convert A[1..i] → B[1..j].  
Recurrence: If A[i]=B[j], DP[i][j]=DP[i-1][j-1]; else min of insert DP[i][j-1], delete DP[i-1][j], replace DP[i-1][j-1] + 1.  
Base: DP[i][0]=i, DP[0][j]=j. Complexity: O(nm).

### B. Longest Increasing Subsequence (LIS)
State: DP[i] = length of LIS ending at i.  
Recurrence: DP[i] = 1 + max{DP[j] : j<i and A[j]<A[i]} (or patience sorting O(n log n) method). Complexity: O(n²) or O(n log n).

### C. 0/1 Knapsack (DP)
State: DP[i][W] = max value using first i items within capacity W.  
Recurrence: DP[i][W] = max(DP[i-1][W], vᵢ + DP[i-1][W-wᵢ]) if wᵢ≤W; else DP[i-1][W].  
Order: i from 1..n, W from 0..capacity. Complexity: O(nW); space O(W) with rolling array.

## 9. Lecturer Notes
* Encourage writing recurrence before any code.  
* Emphasize dependency order and initialization.  
* Teach space optimization patterns (1D rolling, two rows) where possible.

## 10. Exam-Oriented Highlights
* State, recurrence, base cases, and order—define clearly.  
* Prove correctness via induction or invariants.  
* Analyze time/space from state and transitions.  
* Identify when greedy vs DP applies (knapsack variants, shortest paths).

## 11. Practice Problems
1. Write DP for matrix-chain multiplication; compute parenthesization cost.  
2. Implement edit distance; add path reconstruction.  
3. Solve LIS with both O(n²) DP and O(n log n) method; compare.  
4. Optimize 0/1 knapsack space from O(nW) to O(W).  
5. Formulate DP for coin change (min coins and count ways) and discuss order.

## 12. Real-World Applications
* Spell checking (edit distance), bioinformatics (sequence alignment).  
* Logistics and budgeting (knapsack-style resource allocation).  
* Parsing and NLP (dynamic programs over grammars).

## 13. Summary
Dynamic programming transforms exponential recursion into polynomial-time solutions by caching and structured evaluation. Define states and recurrences carefully, prove correctness, and optimize memory based on dependencies.

---

## 📑 Navigation

⬅️ [Previous](../) | 🏠 [Home](../../README.md) | ➡️ [Next](../)
