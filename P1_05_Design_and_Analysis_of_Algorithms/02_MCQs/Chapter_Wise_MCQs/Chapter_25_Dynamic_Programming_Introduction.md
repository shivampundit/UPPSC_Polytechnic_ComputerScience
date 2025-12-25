# Chapter 25: Dynamic Programming (DP) Introduction - MCQs

## Level 1: Basic / Conceptual

**Q1. Dynamic Programming is primarily applicable when problems exhibit:**

A. Greedy choice property only  
B. Optimal substructure and overlapping subproblems  
C. Only optimal substructure  
D. Neither optimal substructure nor overlap

**Correct Answer:** B  
**Explanation:** DP requires both optimal substructure and repeated subproblems to gain from memoization/tabulation.  
**Difficulty Level:** Easy

---

**Q2. Memoization vs Tabulation refers to:**

A. Top-down recursion with cache vs bottom-up iterative table  
B. BFS vs DFS  
C. Divide-and-conquer vs greedy  
D. Heaps vs stacks

**Correct Answer:** A  
**Explanation:** Memoization stores results of recursive calls; tabulation builds solutions iteratively.  
**Difficulty Level:** Easy

---

**Q3. Identify a classic DP problem:**

A. MST  
B. Binary Search  
C. 0/1 Knapsack  
D. Topological sort

**Correct Answer:** C  
**Explanation:** 0/1 Knapsack uses DP over items and capacity.  
**Difficulty Level:** Easy

---

**Q4. The “state” in DP typically encodes:**

A. Only input size  
B. Sufficient information to define subproblem uniquely  
C. Output only  
D. Random seed

**Correct Answer:** B  
**Explanation:** A state captures parameters needed to compute the subproblem result.  
**Difficulty Level:** Easy

---

**Q5. Overlapping subproblems means:**

A. Subproblems are independent  
B. The same subproblems recur multiple times  
C. Subproblems cannot be reused  
D. Recursion depth is constant

**Correct Answer:** B  
**Explanation:** Recurrence revisits identical subproblems, enabling caching benefits.  
**Difficulty Level:** Easy

---

**Q6. Time complexity of a DP solution is roughly:**

A. Number of states × time per transition  
B. Number of states only  
C. Transitions only  
D. Always polynomial

**Correct Answer:** A  
**Explanation:** Each state’s transitions determines overall cost.  
**Difficulty Level:** Easy

---

**Q7. Which is NOT a DP hallmark?**

A. Recomputing same subproblems many times  
B. Using a table/cache  
C. Defining recurrence relations  
D. Base cases

**Correct Answer:** A  
**Explanation:** DP avoids recomputation by caching.  
**Difficulty Level:** Easy

---

**Q8. LIS (Longest Increasing Subsequence) classic DP runs in:**

A. O(n)  
B. O(n log n) with patience sorting, O(n²) classic DP  
C. O(log n)  
D. O(n³)

**Correct Answer:** B  
**Explanation:** Quadratic DP exists; optimized method achieves O(n log n).  
**Difficulty Level:** Easy

---

**Q9. DP vs Greedy:**

A. DP is a special case of greedy  
B. Greedy considers all subproblems  
C. DP explores many options and stores results; greedy commits locally  
D. They are identical techniques

**Correct Answer:** C  
**Explanation:** DP exhaustively evaluates substructures; greedy makes irrevocable local choices.  
**Difficulty Level:** Easy

---

**Q10. A common pitfall when designing DP is:**

A. Defining too many or too few states  
B. Using arrays  
C. Having base cases  
D. Considering transitions

**Correct Answer:** A  
**Explanation:** State explosion or insufficient state can break correctness/performance.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. In 0/1 Knapsack, the recurrence is:**

A. `dp[i][w] = max(dp[i-1][w], val[i] + dp[i-1][w-wt[i]])`  
B. `dp[i][w] = dp[i][w-1] + 1`  
C. `dp[i] = dp[i-1] + dp[i-2]`  
D. `dp[w] = min(dp[w], dp[w-1])`

**Correct Answer:** A  
**Explanation:** Standard inclusion/exclusion recurrence.  
**Difficulty Level:** Medium

---

**Q12. Space optimization for 0/1 Knapsack uses:**

A. 2D to 1D by iterating weight w descending  
B. 2D to 1D by iterating w ascending  
C. Hash table for items  
D. No optimization possible

**Correct Answer:** A  
**Explanation:** Descending iteration avoids overwriting values needed for current item.  
**Difficulty Level:** Medium

---

**Q13. For coin change (min coins), the typical recurrence is:**

A. `dp[x] = min(dp[x], dp[x-coin] + 1)`  
B. `dp[x] = max(dp[x], dp[x-coin] + 1)`  
C. `dp[x] = dp[x-1] + dp[x-2]`  
D. `dp[x] = dp[x] + 1`

**Correct Answer:** A  
**Explanation:** Transition tries using each coin denomination.  
**Difficulty Level:** Medium

---

**Q14. For LCS, recurrence is:**

A. `L[i][j] = L[i-1][j-1] + 1 if s1[i]=s2[j] else max(L[i-1][j], L[i][j-1])`  
B. `L[i][j] = L[i-1][j] + L[i][j-1]`  
C. `L[i][j] = L[i-1][j-1]`  
D. `L[i][j] = i+j`

**Correct Answer:** A  
**Explanation:** Standard DP for LCS.  
**Difficulty Level:** Medium

---

**Q15. Acyclic DP ordering is obtained by:**

A. Random order  
B. Topological sorting of DAG of states  
C. BFS on undirected graph  
D. Postorder tree traversal only

**Correct Answer:** B  
**Explanation:** Respecting dependencies ensures values are ready when needed.  
**Difficulty Level:** Medium

---

**Q16. The “transition function” in DP means:**

A. How to print the answer  
B. How to move from smaller states to larger states  
C. How to allocate memory  
D. How to hash states

**Correct Answer:** B  
**Explanation:** It defines computation of current state from sub-states.  
**Difficulty Level:** Medium

---

**Q17. Detecting overlapping subproblems can be done by:**

A. Evaluating the recursion tree for repeated parameters  
B. Counting edges  
C. Checking stack size  
D. Using a max-heap

**Correct Answer:** A  
**Explanation:** Repeated calls with same arguments indicate overlap.  
**Difficulty Level:** Medium

---

**Q18. Bitset optimization can reduce complexity for:**

A. 0/1 subset sum and knapsack variants  
B. Dijkstra  
C. Kruskal  
D. BFS

**Correct Answer:** A  
**Explanation:** Bitset convolution enables faster subset transitions on large W with dense constraints.  
**Difficulty Level:** Medium

---

**Q19. Choosing between memoization and tabulation often depends on:**

A. Recursion depth, sparsity of reachable states, and stack limits  
B. CPU brand  
C. Programming language only  
D. Heap size fixed at compile time

**Correct Answer:** A  
**Explanation:** Memoization avoids exploring unreachable states but may hit recursion limits.  
**Difficulty Level:** Medium

---

**Q20. A common mistake in tabulation is:**

A. Incorrect iteration order violating dependencies  
B. Using arrays  
C. Using base cases  
D. Using for-loops

**Correct Answer:** A  
**Explanation:** Wrong order can use uninitialized values, producing incorrect results.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Knuth optimization applies when:**

A. Quadrangle inequality and monotonicity of argmin hold  
B. Graph is planar  
C. All weights equal  
D. Inputs are random

**Correct Answer:** A  
**Explanation:** These conditions allow reducing DP from O(n³) to O(n²).  
**Difficulty Level:** Hard

---

**Q22. Divide-and-Conquer DP optimization applies when:**

A. The DP has monotone opt split points  
B. DP is cyclic  
C. States are independent  
D. Graph is bipartite

**Correct Answer:** A  
**Explanation:** If opt indices are monotone, we can compute in O(n log n) layers.  
**Difficulty Level:** Hard

---

**Q23. Convex Hull Trick optimization applies to DPs of the form:**

A. `dp[i] = min_j (m_j x_i + b_j)` with monotone x_i and m_j  
B. `dp[i] = dp[i-1] + dp[i-2]`  
C. `dp[i] = max(dp[i-1], dp[i-2])`  
D. `dp[i] = sum(dp[j])`

**Correct Answer:** A  
**Explanation:** CHT maintains lower envelope of lines to answer queries efficiently.  
**Difficulty Level:** Hard

---

**Q24. Prove optimal substructure by:**

A. Showing an optimal solution can be built from optimal subsolutions  
B. Using greedy exchange on edges  
C. Using MST cut property  
D. BFS layering

**Correct Answer:** A  
**Explanation:** This is the definition and proof technique for optimal substructure.  
**Difficulty Level:** Hard

---

**Q25. When DP and greedy both apply, greedy is preferred because:**

A. Always asymptotically faster  
B. Simpler and often faster with proofs of correctness  
C. Never needs proofs  
D. Uses less memory by definition

**Correct Answer:** B  
**Explanation:** Greedy avoids large tables; but must be proven correct.  
**Difficulty Level:** Hard

---

**Q26. A sufficient condition for DP correctness is that the dependency graph of states is:**

A. Acyclic  
B. Complete  
C. With negative cycles  
D. Star-shaped

**Correct Answer:** A  
**Explanation:** Acyclic dependencies ensure well-defined evaluation order.  
**Difficulty Level:** Hard

---

**Q27. For matrix-chain multiplication, the recurrence is:**

A. `m[i][j] = min_{i≤k<j} { m[i][k] + m[k+1][j] + p[i-1]p[k]p[j] }`  
B. `m[i][j] = m[i][j-1] + 1`  
C. `m[i][j] = m[i-1][j-1]`  
D. `m[i][j] = p[i]p[j]`

**Correct Answer:** A  
**Explanation:** Classic O(n³) DP for optimal parenthesization.  
**Difficulty Level:** Hard

---

**Q28. For edit distance with operations insert/delete/replace, the recurrence uses:**

A. `d[i][j] = min(d[i-1][j]+1, d[i][j-1]+1, d[i-1][j-1]+cost)`  
B. `d[i][j] = d[i-1][j] + d[i][j-1]`  
C. `d[i][j] = d[i-1][j-1]`  
D. `d[i][j] = i+j`

**Correct Answer:** A  
**Explanation:** Standard Levenshtein distance DP.  
**Difficulty Level:** Hard

---

**Q29. A DP with state dimension k and per-state transition O(1) over N per dimension has complexity:**

A. O(N)  
B. O(N^k)  
C. O(kN)  
D. O(N log k)

**Correct Answer:** B  
**Explanation:** Total states ≈ N^k; constant-time transition per state.  
**Difficulty Level:** Hard

---

**Q30. The main reason DP can be infeasible in practice is:**

A. Recursion  
B. State-space explosion (time/memory)  
C. Arrays are slow  
D. Compiler limits

**Correct Answer:** B  
**Explanation:** Large tables may exceed memory/time even for polynomial bounds.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 24 - Bellman-Ford](Chapter_24_Bellman_Ford_Algorithm.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 26 - Knapsack (DP)](Chapter_26_Knapsack_Problem_DP.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**

