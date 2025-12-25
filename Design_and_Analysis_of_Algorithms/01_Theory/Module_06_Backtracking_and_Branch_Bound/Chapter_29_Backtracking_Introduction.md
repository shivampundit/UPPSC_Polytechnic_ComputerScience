# Chapter 29: Backtracking Introduction

## 1. Chapter Objective
Understand the backtracking paradigm, state-space trees, pruning strategies, prove correctness and analyze exponential worst-case complexities; apply to constraint satisfaction and exhaustive enumeration problems.

## 2. Syllabus Coverage
* Topic: Backtracking Introduction  
* Module: 06 (Backtracking and Branch & Bound)

## 3. Conceptual Introduction
Backtracking systematically explores all candidate solutions by incrementally building partial solutions and abandoning ("backtracking" from) paths that cannot lead to valid or optimal solutions. It's a refined brute-force method.

* Big Picture: Backtracking = depth-first search (DFS) in a solution space tree with pruning.  
* Why It Matters: Solves NP-hard problems (N-Queens, Sudoku, graph coloring, TSP) when polynomial algorithms don't exist; yields exact solutions via exhaustive search.

## 4. Core Theory Explanation

### A. State-Space Tree
Each node represents a partial solution; edges represent choices (e.g., placing a queen in row i). A leaf is a complete candidate; valid leaves are solutions. The tree can be exponentially large (e.g., n! for permutations).

### B. General Backtracking Template
```
Backtrack(solution):
  if solution is complete:
    if solution is valid: record/output it
    return
  for each choice c:
    if c is feasible (passes constraints):
      make choice c
      Backtrack(extended solution)
      undo choice c (backtrack step)
```
Complexity: O(branching_factor^depth) in worst case; pruning can drastically reduce search.

### C. Pruning and Bounding
* Constraint checks: Reject infeasible partial solutions early (e.g., two queens attack → prune).  
* Bound functions: For optimization, track best-so-far; prune branches that provably can't improve it.  
* Early termination: Stop as soon as one solution is found (if only existence matters).

### D. Correctness
* Completeness: All valid solutions are eventually explored (if tree is finite or with proper termination).  
* Soundness: Only valid solutions are reported (ensured by constraint checks).

## 5. Definitions & Key Terminology
* State-space tree: Implicit tree of all candidate solutions; nodes = partial solutions, edges = choices.  
* Feasibility check: Test whether a partial solution can be extended without violating constraints.  
* Backtrack: Undo the last choice and try the next option.  
* Pruning: Skipping subtrees that can't yield valid/optimal solutions.  
* Depth-first traversal: Explore one branch fully before others; natural for recursion.

## 6. Visual Learning (Descriptions)
* N-Queens tree: Root = empty board; level i = placement of queen in row i; branches = column choices; prune attacking positions.  
* Subset-sum tree: Binary choices (include/exclude); leaves = complete subsets; prune when sum exceeds target.

## 7. Properties and Analysis
1. Exponential worst-case: For N-Queens, O(n^n) naively; pruning reduces to O(n!) effectively.  
2. Space: O(depth) for recursion stack and solution state.  
3. Best with good heuristics: Choosing promising branches first (e.g., most-constrained variable in CSP).  
4. No guarantee of polynomial time: Backtracking explores NP-hard spaces exhaustively.

## 8. Worked Example (N-Queens on 4×4)
Place 4 queens on a 4×4 board such that no two attack. DFS with constraint: if placing queen at (row, col) conflicts with existing queens (same column/diagonal), skip that choice.

Tree sketch:
- Row 0: try col 0,1,2,3.  
  - Col 0: place Q; row 1: col 2 feasible → place Q; row 2: col 1 infeasible, col 3 infeasible → backtrack row 1.  
  - Eventually find solution: Q at (0,1), (1,3), (2,0), (3,2).

Complexity: O(n!) branches with aggressive pruning.

## 9. Lecturer Notes
* Emphasize the difference from brute-force: backtracking prunes early.  
* Show live trace (e.g., Sudoku solver) to illustrate recursion and undo steps.  
* Discuss heuristics: variable ordering, value ordering, forward checking.

## 10. Exam-Oriented Highlights
* Define state-space tree and explain how backtracking traverses it.  
* Prove completeness (all solutions explored) and soundness (validity checks).  
* Analyze worst-case complexity: typically exponential (factorial, 2^n, n^n).  
* Compare backtracking vs branch-and-bound (latter adds optimality pruning).

## 11. Practice Problems
1. Implement N-Queens with backtracking; count solutions for n=8.  
2. Solve Sudoku with backtracking; measure nodes visited.  
3. Generate all permutations of a string with backtracking.  
4. Subset-sum with target T; use backtracking with sum pruning.  
5. Graph k-coloring: assign colors ensuring adjacent nodes differ.

## 12. Real-World Applications
* Constraint satisfaction (scheduling, resource allocation).  
* Combinatorial puzzles (Sudoku, crosswords, logic games).  
* Optimization problems (when combined with bounding): TSP, knapsack variants.

## 13. Summary

Backtracking systematically explores solution spaces using DFS with pruning. While exponential in worst case, it solves NP-hard problems exactly and is practical with effective constraint propagation and heuristics.

---

## 📑 Navigation

⬅️ [Previous](../) | 🏠 [Home](../../README.md) | ➡️ [Next](../)
