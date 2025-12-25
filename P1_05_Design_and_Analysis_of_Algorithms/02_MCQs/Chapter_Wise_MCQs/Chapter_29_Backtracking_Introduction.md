# Chapter 29: Backtracking Introduction - MCQs

## Level 1: Basic / Conceptual

**Q1. Backtracking is a:**

A. Greedy technique  
B. Divide-and-conquer technique  
C. Exhaustive search technique with pruning  
D. Dynamic programming variant

**Correct Answer:** C  
**Explanation:** Backtracking systematically explores solution space, abandoning (pruning) paths that violate constraints.  
**Difficulty Level:** Easy

---

**Q2. Backtracking typically uses:**

A. Iteration only  
B. Recursion to explore decision trees  
C. Hashing  
D. Sorting only

**Correct Answer:** B  
**Explanation:** Recursive calls build partial solutions; backtrack on failure.  
**Difficulty Level:** Easy

---

**Q3. The key advantage of backtracking over brute force is:**

A. Pruning infeasible branches early  
B. Always polynomial time  
C. No recursion needed  
D. Guarantees O(n) time

**Correct Answer:** A  
**Explanation:** Constraint checks avoid exploring subtrees that cannot yield valid solutions.  
**Difficulty Level:** Easy

---

**Q4. Backtracking is commonly used for:**

A. N-Queens, Sudoku, graph coloring, subset sum  
B. Sorting  
C. Binary search  
D. Matrix multiplication

**Correct Answer:** A  
**Explanation:** Constraint satisfaction problems (CSPs) benefit from backtracking.  
**Difficulty Level:** Easy

---

**Q5. The worst-case time complexity of backtracking is often:**

A. O(n log n)  
B. Exponential (e.g., O(2^n) or O(n!))  
C. O(n^2)  
D. O(1)

**Correct Answer:** B  
**Explanation:** Explores combinatorial search spaces; pruning reduces but doesn't eliminate exponential nature.  
**Difficulty Level:** Easy

---

**Q6. A partial solution in backtracking is:**

A. A complete solution  
B. An intermediate state extended step-by-step  
C. Always incorrect  
D. Ignored

**Correct Answer:** B  
**Explanation:** Backtracking builds solutions incrementally, checking feasibility at each step.  
**Difficulty Level:** Easy

---

**Q7. When backtracking discovers a constraint violation, it:**

A. Stops immediately  
B. Undoes the last choice (backtracks) and tries the next alternative  
C. Continues ignoring the violation  
D. Restarts from scratch

**Correct Answer:** B  
**Explanation:** Reverts to the previous decision point and explores other options.  
**Difficulty Level:** Easy

---

**Q8. Backtracking is similar to:**

A. Depth-first search (DFS) on a solution tree  
B. Breadth-first search (BFS)  
C. Dijkstra's algorithm  
D. Prim's algorithm

**Correct Answer:** A  
**Explanation:** DFS explores deeply before backtracking; backtracking follows the same traversal pattern.  
**Difficulty Level:** Easy

---

**Q9. Pruning in backtracking means:**

A. Removing leaves  
B. Skipping branches that cannot lead to valid solutions  
C. Sorting  
D. Compressing data

**Correct Answer:** B  
**Explanation:** Constraint propagation and feasibility checks prune infeasible paths.  
**Difficulty Level:** Easy

---

**Q10. Backtracking guarantees finding:**

A. All solutions or determining none exist (if exploring exhaustively)  
B. Only one solution  
C. Nothing  
D. Approximate solutions only

**Correct Answer:** A  
**Explanation:** Systematically explores space; can enumerate all valid solutions or prove none exist.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. The backtracking template typically involves:**

A. Choose, constrain, explore, unchoose (backtrack)  
B. Sort and search  
C. Divide and conquer  
D. Dynamic table filling

**Correct Answer:** A  
**Explanation:** Make a choice, check constraints, recurse; if fails, undo and try next.  
**Difficulty Level:** Medium

---

**Q12. For N-Queens, backtracking places queens:**

A. Row by row, checking column/diagonal conflicts  
B. Randomly  
C. All at once  
D. Column by column only

**Correct Answer:** A  
**Explanation:** One queen per row; prune positions attacking previous queens.  
**Difficulty Level:** Medium

---

**Q13. Constraint propagation in backtracking:**

A. Reduces domain of future variables when one is assigned  
B. Sorts data  
C. Hashes values  
D. Nothing

**Correct Answer:** A  
**Explanation:** Forward checking and arc consistency tighten constraints dynamically.  
**Difficulty Level:** Medium

---

**Q14. Variable ordering heuristics (e.g., most-constrained-first) aim to:**

A. Detect failures earlier and reduce search tree size  
B. Slow down algorithm  
C. Randomize search  
D. Guarantee polynomial time

**Correct Answer:** A  
**Explanation:** Choosing variables with fewest legal values first prunes quickly.  
**Difficulty Level:** Medium

---

**Q15. For Sudoku, backtracking tries:**

A. Filling cells with digits 1-9, checking row/col/box constraints  
B. Random assignments  
C. Greedy only  
D. No constraints

**Correct Answer:** A  
**Explanation:** Each placement must satisfy uniqueness in row, column, and 3x3 box.  
**Difficulty Level:** Medium

---

**Q16. Graph coloring via backtracking assigns:**

A. Colors to vertices one-by-one, ensuring adjacent vertices differ  
B. Random colors  
C. All same color  
D. No colors

**Correct Answer:** A  
**Explanation:** Backtrack if no valid color remains for a vertex.  
**Difficulty Level:** Medium

---

**Q17. Subset sum problem with backtracking explores:**

A. Including/excluding each element, pruning if sum exceeds target  
B. Sorting only  
C. Greedy selection  
D. DP only

**Correct Answer:** A  
**Explanation:** Binary tree of choices; prune branches where partial sum > target (for positive integers).  
**Difficulty Level:** Medium

---

**Q18. Backtracking vs branch-and-bound:**

A. Backtracking for feasibility; B&B for optimization with bounds  
B. Identical  
C. Backtracking faster always  
D. B&B never prunes

**Correct Answer:** A  
**Explanation:** Backtracking finds valid solutions; B&B optimizes objective using bounds to prune.  
**Difficulty Level:** Medium

---

**Q19. Hamiltonian cycle problem via backtracking:**

A. Constructs path vertex-by-vertex, checking edge existence and no revisits  
B. Uses MST  
C. Greedy only  
D. DP only

**Correct Answer:** A  
**Explanation:** Backtrack if no valid next vertex or cycle cannot close.  
**Difficulty Level:** Medium

---

**Q20. Backtracking space complexity is typically:**

A. O(depth of recursion) for call stack  
B. O(2^n)  
C. O(1)  
D. O(n^3)

**Correct Answer:** A  
**Explanation:** Recursive depth proportional to solution length; no need to store entire tree.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Prove backtracking explores all solutions by:**

A. Induction on decision tree depth; each branch eventually tried  
B. Sorting proof  
C. Greedy property  
D. Nothing

**Correct Answer:** A  
**Explanation:** Recursive exhaustive exploration ensures completeness.  
**Difficulty Level:** Hard

---

**Q22. Worst-case nodes explored in N-Queens backtracking is:**

A. O(n!) in naive version; optimized with pruning reduces significantly  
B. O(n log n)  
C. O(n^2)  
D. O(1)

**Correct Answer:** A  
**Explanation:** Permutations of queen placements; pruning (checking diagonals) improves but still exponential.  
**Difficulty Level:** Hard

---

**Q23. AC-3 (Arc Consistency) algorithm used with backtracking:**

A. Propagates constraints to reduce variable domains before search  
B. Sorts nodes  
C. Computes MST  
D. Hashes values

**Correct Answer:** A  
**Explanation:** Enforces local consistency; removes values that can't be part of any solution.  
**Difficulty Level:** Hard

---

**Q24. Chronological backtracking vs backjumping:**

A. Backjumping skips irrelevant decision levels to the conflicting variable  
B. Identical  
C. Chronological always better  
D. Backjumping slower

**Correct Answer:** A  
**Explanation:** Intelligent backtracking analyzes conflicts to jump directly to cause.  
**Difficulty Level:** Hard

---

**Q25. For constraint satisfaction problems (CSPs), backtracking complexity depends on:**

A. Variable ordering, constraint tightness, and domain sizes  
B. Sorting algorithm  
C. Nothing  
D. Only n

**Correct Answer:** A  
**Explanation:** Heuristics and problem structure drastically affect search efficiency.  
**Difficulty Level:** Hard

---

**Q26. Forward checking in backtracking:**

A. Eliminates values from future variable domains that conflict with current assignment  
B. Looks backward only  
C. Sorts data  
D. Nothing

**Correct Answer:** A  
**Explanation:** Proactive constraint propagation detects dead-ends earlier.  
**Difficulty Level:** Hard

---

**Q27. Least-constraining-value heuristic chooses:**

A. Value that rules out fewest options for neighboring variables  
B. Random value  
C. Maximum value  
D. Minimum value

**Correct Answer:** A  
**Explanation:** Leaves maximum flexibility for future assignments.  
**Difficulty Level:** Hard

---

**Q28. Backtracking for graph k-coloring is NP-complete for:**

A. k ≥ 3  
B. k = 2 (2-coloring is polynomial via BFS)  
C. All k  
D. No k

**Correct Answer:** A  
**Explanation:** 2-coloring reduces to bipartiteness; 3+ is NP-complete.  
**Difficulty Level:** Hard

---

**Q29. Iterative deepening with backtracking:**

A. Combines depth-limited search with increasing depth bounds  
B. Uses BFS only  
C. Random search  
D. No iteration

**Correct Answer:** A  
**Explanation:** Trades time for space; useful when solution depth unknown.  
**Difficulty Level:** Hard

---

**Q30. Backtracking for Hamiltonian cycle has worst-case:**

A. O(n!) exploring permutations of vertices  
B. O(n log n)  
C. O(n^2)  
D. O(log n)

**Correct Answer:** A  
**Explanation:** Enumerating paths is factorial; pruning helps but remains exponential.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 28 - Resource Allocation Problem](Chapter_28_Resource_Allocation_Problem.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 30 - Branch and Bound Introduction](Chapter_30_Branch_and_Bound_Introduction.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
