# Chapter 30: Branch and Bound Introduction - MCQs

## Level 1: Basic / Conceptual

**Q1. Branch and bound is used for:**

A. Feasibility problems only  
B. Optimization problems (minimization/maximization)  
C. Sorting  
D. Searching in arrays

**Correct Answer:** B  
**Explanation:** B&B finds optimal solutions by systematically exploring and pruning the search space using bounds.  
**Difficulty Level:** Easy

---

**Q2. The key difference between backtracking and branch-and-bound is:**

A. B&B uses bounds to prune suboptimal branches  
B. Backtracking uses bounds  
C. No difference  
D. B&B never prunes

**Correct Answer:** A  
**Explanation:** B&B maintains best-so-far solution and prunes branches with worse bounds.  
**Difficulty Level:** Easy

---

**Q3. In branch and bound, bounding means:**

A. Estimating best/worst possible objective in a subtree  
B. Sorting nodes  
C. Hashing  
D. Nothing

**Correct Answer:** A  
**Explanation:** Bound calculations (upper/lower) guide pruning decisions.  
**Difficulty Level:** Easy

---

**Q4. Branch and bound typically uses:**

A. BFS or best-first search with priority queue  
B. Only DFS  
C. Linear scan  
D. Hashing only

**Correct Answer:** A  
**Explanation:** Priority queue orders nodes by bound; explores most promising first.  
**Difficulty Level:** Easy

---

**Q5. For minimization problems, B&B prunes a node if:**

A. Its lower bound ≥ current best solution  
B. Its upper bound < current best  
C. Always  
D. Never

**Correct Answer:** A  
**Explanation:** If lower bound exceeds known solution, subtree can't improve optimum.  
**Difficulty Level:** Easy

---

**Q6. Branch and bound guarantees:**

A. Optimal solution (if run to completion)  
B. Polynomial time  
C. Approximate solutions only  
D. No solution

**Correct Answer:** A  
**Explanation:** Systematic exploration with pruning ensures optimality.  
**Difficulty Level:** Easy

---

**Q7. A common application of B&B is:**

A. 0/1 knapsack, TSP, job scheduling  
B. Binary search  
C. Sorting  
D. Matrix multiplication

**Correct Answer:** A  
**Explanation:** Combinatorial optimization problems benefit from B&B.  
**Difficulty Level:** Easy

---

**Q8. The worst-case complexity of B&B is:**

A. Exponential (explores entire tree if no pruning)  
B. O(n log n)  
C. O(n^2)  
D. O(1)

**Correct Answer:** A  
**Explanation:** Pruning reduces but doesn't eliminate exponential worst case.  
**Difficulty Level:** Easy

---

**Q9. For 0/1 knapsack, the bound used in B&B is often:**

A. Fractional knapsack relaxation (greedy upper bound)  
B. Random guess  
C. No bound  
D. Sorting bound

**Correct Answer:** A  
**Explanation:** Fractional solution provides optimistic bound for pruning.  
**Difficulty Level:** Easy

---

**Q10. B&B explores the search tree by:**

A. Branching into subproblems and bounding each  
B. Random walk  
C. Linear scan  
D. Hashing

**Correct Answer:** A  
**Explanation:** Each node represents a subproblem; bounds guide exploration order.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. For TSP, a common lower bound is:**

A. MST + cheapest edges to/from unvisited cities  
B. Random path cost  
C. Zero  
D. Maximum edge

**Correct Answer:** A  
**Explanation:** MST-based bounds estimate minimum tour cost for pruning.  
**Difficulty Level:** Medium

---

**Q12. Best-first B&B (least-cost search) explores:**

A. Node with best bound first (priority queue)  
B. Random nodes  
C. Depth-first only  
D. Breadth-first strictly

**Correct Answer:** A  
**Explanation:** Prioritizes most promising subproblems to find optimal solution quickly.  
**Difficulty Level:** Medium

---

**Q13. For 0/1 knapsack B&B, branching at each node means:**

A. Include or exclude the next item  
B. Sort items  
C. Hash values  
D. Merge arrays

**Correct Answer:** A  
**Explanation:** Binary decision tree; each level corresponds to an item.  
**Difficulty Level:** Medium

---

**Q14. Pruning in B&B occurs when:**

A. Bound indicates subtree cannot improve current best  
B. Always at leaf  
C. Randomly  
D. Never

**Correct Answer:** A  
**Explanation:** Fathoming rule: if bound ≥ incumbent (for min), prune.  
**Difficulty Level:** Medium

---

**Q15. For maximization, B&B prunes if:**

A. Upper bound ≤ current best solution  
B. Lower bound ≥ best  
C. Always  
D. Never

**Correct Answer:** A  
**Explanation:** If upper bound can't exceed known solution, subtree is suboptimal.  
**Difficulty Level:** Medium

---

**Q16. Job scheduling with B&B might use bounds based on:**

A. Lower bound on completion time via relaxation or heuristic  
B. Random times  
C. Sorting only  
D. No bound

**Correct Answer:** A  
**Explanation:** Relaxed scheduling (e.g., ignoring precedence) gives optimistic bound.  
**Difficulty Level:** Medium

---

**Q17. B&B vs DP:**

A. B&B for general optimization; DP for overlapping subproblems with optimal substructure  
B. Identical  
C. B&B always faster  
D. DP never works

**Correct Answer:** A  
**Explanation:** DP exploits memoization; B&B for problems without suitable DP formulation.  
**Difficulty Level:** Medium

---

**Q18. Live-node list in B&B contains:**

A. Active nodes awaiting exploration  
B. Dead nodes  
C. Only leaves  
D. Nothing

**Correct Answer:** A  
**Explanation:** Priority queue or stack of unexplored subproblems.  
**Difficulty Level:** Medium

---

**Q19. For TSP B&B, branching typically:**

A. Fixes edges in/out of the tour incrementally  
B. Sorts cities  
C. Random selection  
D. No branching

**Correct Answer:** A  
**Explanation:** Subproblems enforce edge inclusion/exclusion; bounds updated.  
**Difficulty Level:** Medium

---

**Q20. B&B is called implicit enumeration because:**

A. It explores solution space without explicitly generating all candidates  
B. It lists all solutions  
C. It sorts data  
D. It hashes values

**Correct Answer:** A  
**Explanation:** Pruning avoids enumerating entire space; implicit via bounds.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Prove B&B finds optimal solution by:**

A. Showing all branches pruned had provably worse bounds; explored branches include optimum  
B. Random argument  
C. Sorting proof  
D. Nothing

**Correct Answer:** A  
**Explanation:** Correctness via bound validity and exhaustive exploration of promising space.  
**Difficulty Level:** Hard

---

**Q22. Bound tightness affects B&B performance:**

A. Tighter bounds prune more, reducing nodes explored  
B. Loose bounds always better  
C. No effect  
D. Tighter bounds slow down

**Correct Answer:** A  
**Explanation:** Better bounds improve pruning efficiency.  
**Difficulty Level:** Hard

---

**Q23. For 0/1 knapsack, fractional relaxation bound is computed in:**

A. O(n log n) by sorting + greedy  
B. O(n^2)  
C. O(2^n)  
D. O(1)

**Correct Answer:** A  
**Explanation:** Sort by value/weight, greedily fill; bound calculation per node.  
**Difficulty Level:** Hard

---

**Q24. Depth-first B&B (DFS-B&B) has space advantage:**

A. O(depth) vs O(branching factor ^ depth) for BFS  
B. No advantage  
C. Worse space  
D. Identical

**Correct Answer:** A  
**Explanation:** DFS stores path only; BFS/best-first stores all frontier nodes.  
**Difficulty Level:** Hard

---

**Q25. For TSP with n cities, branching factor is roughly:**

A. O(n) at each level (choosing next city)  
B. 2  
C. 1  
D. log n

**Correct Answer:** A  
**Explanation:** At each step, multiple city choices branch the search tree.  
**Difficulty Level:** Hard

---

**Q26. Lagrangian relaxation in B&B:**

A. Provides bounds by relaxing constraints with multipliers  
B. Sorts nodes  
C. Hashes keys  
D. Nothing

**Correct Answer:** A  
**Explanation:** Dual bounds obtained via Lagrangian; used for pruning.  
**Difficulty Level:** Hard

---

**Q27. Parallel B&B distributes:**

A. Subproblems across processors; challenges include load balancing and bound updates  
B. No parallelism possible  
C. Only sequential  
D. Random distribution

**Correct Answer:** A  
**Explanation:** Work stealing and shared incumbent enable parallel exploration.  
**Difficulty Level:** Hard

---

**Q28. B&B for integer programming (IP) uses:**

A. LP relaxations as bounds; branch on fractional variables  
B. Random bounds  
C. Sorting  
D. Hashing

**Correct Answer:** A  
**Explanation:** Linear programming relaxation gives bounds; integrality restored via branching.  
**Difficulty Level:** Hard

---

**Q29. The number of nodes explored in B&B depends on:**

A. Problem structure, bound quality, branching strategy, search order  
B. Only n  
C. Nothing  
D. Sorting algorithm

**Correct Answer:** A  
**Explanation:** Heuristics and bounds drastically affect efficiency.  
**Difficulty Level:** Hard

---

**Q30. For set covering with B&B, bounds are often:**

A. LP relaxation or greedy heuristic cost  
B. Random  
C. Zero  
D. Infinite

**Correct Answer:** A  
**Explanation:** Fractional/greedy solutions provide optimistic bounds for pruning.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 29 - Backtracking Introduction](Chapter_29_Backtracking_Introduction.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 31 - Travelling Salesman Problem](Chapter_31_Travelling_Salesman_Problem.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
