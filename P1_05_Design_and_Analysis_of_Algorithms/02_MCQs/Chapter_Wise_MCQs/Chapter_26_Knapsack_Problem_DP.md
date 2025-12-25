# Chapter 26: Knapsack Problem (DP) - MCQs

## Level 1: Basic / Conceptual

**Q1. 0/1 Knapsack DP state typically is:**

A. `dp[i]` only  
B. `dp[i][w]` over first i items and capacity w  
C. `dp[w][i]` with order ignored  
D. Only `dp[w]`

**Correct Answer:** B  
**Explanation:** Two-dimensional state tracks prefix of items and remaining capacity.  
**Difficulty Level:** Easy

---

**Q2. 0/1 Knapsack recurrence is:**

A. `dp[i][w] = dp[i-1][w] + dp[i-1][w-wt[i]]`  
B. `dp[i][w] = max(dp[i-1][w], val[i] + dp[i-1][w-wt[i]])`  
C. `dp[i][w] = min(dp[i-1][w], dp[i-1][w-wt[i]])`  
D. `dp[i][w] = dp[i][w-1]`

**Correct Answer:** B  
**Explanation:** Either take the item (if fits) or skip it; choose better value.  
**Difficulty Level:** Easy

---

**Q3. Time complexity of classic 0/1 Knapsack with capacity W and n items:**

A. O(n)  
B. O(W)  
C. O(nW)  
D. O(n log W)

**Correct Answer:** C  
**Explanation:** Filling an n×W table.  
**Difficulty Level:** Easy

---

**Q4. Space optimization to O(W) uses:**

A. Iterating w from 0 to W  
B. Iterating w from W down to 0  
C. Random order  
D. 2D arrays only

**Correct Answer:** B  
**Explanation:** Descending prevents reusing an item multiple times.  
**Difficulty Level:** Easy

---

**Q5. Unbounded Knapsack differs because:**

A. Items can be taken at most once  
B. Items can be taken unlimited times  
C. Only fractional items allowed  
D. It’s a greedy problem

**Correct Answer:** B  
**Explanation:** Unbounded allows reuse; recurrence uses same row/state.  
**Difficulty Level:** Easy

---

**Q6. Fractional Knapsack is optimally solved by:**

A. DP  
B. Backtracking  
C. Greedy by value/weight ratio  
D. Branch and Bound

**Correct Answer:** C  
**Explanation:** Fractional allows splitting items; greedy is optimal.  
**Difficulty Level:** Easy

---

**Q7. If `wt[i] > w`, the recurrence simplifies to:**

A. Take the item  
B. Skip the item: `dp[i][w] = dp[i-1][w]`  
C. Set `dp[i][w]=0`  
D. Use greedy

**Correct Answer:** B  
**Explanation:** Item cannot fit into capacity w.  
**Difficulty Level:** Easy

---

**Q8. Base case initialization for `dp[0][w]` and `dp[i][0]` is:**

A. All ones  
B. All zeros  
C. All infinities  
D. Random

**Correct Answer:** B  
**Explanation:** With no items or zero capacity, best value is 0.  
**Difficulty Level:** Easy

---

**Q9. 0/1 Knapsack is called pseudo-polynomial because:**

A. Complexity depends on numeric value W  
B. Depends only on n  
C. Always polynomial in input length  
D. Exponential in n

**Correct Answer:** A  
**Explanation:** Input length of W is log W; O(nW) is not poly in input size.  
**Difficulty Level:** Easy

---

**Q10. To reconstruct chosen items, store:**

A. Only `dp` values  
B. A choice matrix or track when taking item improves value  
C. Hashes  
D. Nothing

**Correct Answer:** B  
**Explanation:** Backtrack from dp[n][W], comparing take vs skip.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Unbounded Knapsack 1D recurrence:**

A. `dp[w] = max(dp[w], val[i] + dp[w-wt[i]])` iterating w ascending  
B. `dp[w] = max(dp[w], val[i] + dp[w-wt[i]])` iterating w descending  
C. `dp[i] = dp[i-1] + 1`  
D. `dp[w] = min(dp[w], dp[w-1])`

**Correct Answer:** A  
**Explanation:** Ascending allows reusing the same item within the iteration.  
**Difficulty Level:** Medium

---

**Q12. Multiple Knapsack (bounded counts) can be optimized by:**

A. Binary splitting of counts (binary lifting)  
B. Fractional conversion  
C. MST  
D. DFS

**Correct Answer:** A  
**Explanation:** Decompose count ci into powers of two to reduce to O(log ci) items.  
**Difficulty Level:** Medium

---

**Q13. If weights and values are large, an alternative DP is:**

A. Weight-based DP  
B. Value-based DP `dp[v]=min weight to achieve value v`  
C. Graph DP  
D. Greedy only

**Correct Answer:** B  
**Explanation:** Useful when sum of values is smaller than W or weights.  
**Difficulty Level:** Medium

---

**Q14. Time of value-based DP with total value Vsum:**

A. O(Vsum)  
B. O(n·Vsum)  
C. O(W)  
D. O(n log Vsum)

**Correct Answer:** B  
**Explanation:** Iterate items and possible target values.  
**Difficulty Level:** Medium

---

**Q15. 2D knapsack (two constraints) leads to complexity:**

A. O(nW)  
B. O(nW₁W₂)  
C. O(W₁W₂)  
D. O(n)

**Correct Answer:** B  
**Explanation:** Two capacity dimensions multiply state space.  
**Difficulty Level:** Medium

---

**Q16. For large W but small n, a meet-in-the-middle approach runs in:**

A. O(2^(n/2))  
B. O(nW)  
C. O(n²)  
D. O(W²)

**Correct Answer:** A  
**Explanation:** Split items into halves, enumerate sums, then combine efficiently.  
**Difficulty Level:** Medium

---

**Q17. A sufficient condition for greedy to fail on 0/1 knapsack is:**

A. All ratios equal  
B. There exists a counterexample where ratio order gives suboptimal result  
C. Values are integers  
D. W is prime

**Correct Answer:** B  
**Explanation:** 0/1 knapsack generally needs DP; greedy can be suboptimal.  
**Difficulty Level:** Medium

---

**Q18. For path reconstruction in 1D optimized DP, we can:**

A. Recompute DP with 2D or track decisions per item  
B. Always recover from 1D alone  
C. Use randomization  
D. Impossible

**Correct Answer:** A  
**Explanation:** 1D loses provenance; re-run or log choices during fill.  
**Difficulty Level:** Medium

---

**Q19. Profit-to-weight ratio is crucial for:**

A. 0/1 Knapsack DP  
B. Fractional knapsack greedy  
C. Value-based DP  
D. Bounded knapsack only

**Correct Answer:** B  
**Explanation:** Greedy sorts by ratio in the fractional variant.  
**Difficulty Level:** Medium

---

**Q20. Memory footprint of 2D DP table for n=1000, W=10^5 is about:**

A. Feasible  
B. Infeasible (requires ~10^8 cells)  
C. Small  
D. Constant

**Correct Answer:** B  
**Explanation:** 1e8 integers can exceed typical memory; prefer 1D optimization.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Prove optimal substructure of 0/1 knapsack by showing:**

A. Optimal solution either includes item i or not; subproblem is optimal accordingly  
B. Greedy by ratio suffices  
C. Backtracking always prunes  
D. Bellman-Ford applies

**Correct Answer:** A  
**Explanation:** Standard inclusion/exclusion optimal substructure argument.  
**Difficulty Level:** Hard

---

**Q22. FPTAS for knapsack works by:**

A. Scaling weights  
B. Scaling values to reduce Vsum and run value-DP  
C. Using MST  
D. Using branch-and-bound exclusively

**Correct Answer:** B  
**Explanation:** Scale/round values to bound Vsum, giving (1−ε)-approx in polytime.  
**Difficulty Level:** Hard

---

**Q23. With ε-approximation via value scaling, time is roughly:**

A. O(nW/ε)  
B. O(n³)  
C. O(n²/ε)  
D. O(n·Vsum/ε)

**Correct Answer:** D  
**Explanation:** After scaling, Vsum' ≈ Vsum/ε leading to O(n·Vsum').  
**Difficulty Level:** Hard

---

**Q24. Show that unbounded knapsack has optimal substructure by:**

A. Removing the last chosen item and considering `dp[w-wt[i]]`  
B. Using cycle property  
C. Using cut property  
D. Using MST

**Correct Answer:** A  
**Explanation:** Remaining capacity forms a smaller instance of the same problem.  
**Difficulty Level:** Hard

---

**Q25. For items with equal weights, the 0/1 knapsack reduces to selecting:**

A. Any items  
B. Top-k values  
C. Items with smallest weights  
D. Items with smallest indices

**Correct Answer:** B  
**Explanation:** With equal weights, capacity limits count only; choose highest values.  
**Difficulty Level:** Hard

---

**Q26. If all values are equal, optimal 0/1 knapsack selects:**

A. Any items  
B. Items with smallest weights (to fit most items)  
C. Items with largest weights  
D. Random

**Correct Answer:** B  
**Explanation:** Maximize the count subject to capacity → pick smallest weights.  
**Difficulty Level:** Hard

---

**Q27. Prove that 0/1 knapsack is NP-Complete via reduction from:**

A. SUBSET-SUM  
B. MST  
C. BFS  
D. Dijkstra

**Correct Answer:** A  
**Explanation:** Decision version reduces from SUBSET-SUM.  
**Difficulty Level:** Hard

---

**Q28. With small W and large n, complexity O(nW) is:**

A. Practical  
B. Impractical  
C. Exponential  
D. Undefined

**Correct Answer:** A  
**Explanation:** Pseudo-polynomial may be acceptable when W is small.  
**Difficulty Level:** Hard

---

**Q29. A 2-approximation for knapsack can be achieved by:**

A. Greedy on ratio only  
B. Take the best single item or greedy solution, whichever better  
C. Randomization only  
D. DP

**Correct Answer:** B  
**Explanation:** Combining strategies yields constant-factor guarantees.  
**Difficulty Level:** Hard

---

**Q30. In value-based DP, initialization `dp[0]=0` and others:**

A. `0`  
B. `∞` (unreachable)  
C. `−∞`  
D. `W`

**Correct Answer:** B  
**Explanation:** No value other than 0 is achievable with zero weight initially.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 25 - DP Introduction](Chapter_25_Dynamic_Programming_Introduction.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 27 - All-Pairs Shortest Paths](Chapter_27_All_Pair_Shortest_Paths.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
