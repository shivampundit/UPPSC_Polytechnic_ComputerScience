# Chapter 28: Resource Allocation Problem (DP) - MCQs

## Level 1: Basic / Conceptual

**Q1. In DP-based resource allocation, the state `f[i][r]` often represents:**

A. Max return using first i activities with r resources  
B. Min return using all activities  
C. Number of ways to assign resources  
D. A greedy choice index

**Correct Answer:** A  
**Explanation:** Standard formulation accumulates best return with bounded resources.  
**Difficulty Level:** Easy

---

**Q2. The generic recurrence is:**

A. `f[i][r] = f[i-1][r]` only  
B. `f[i][r] = max_{0≤k≤r} ( f[i-1][r-k] + R_i(k) )`  
C. `f[i][r] = min(f[i-1][r], R_i(r))`  
D. `f[i][r] = R_i(r-1)`

**Correct Answer:** B  
**Explanation:** Distribute k resources to activity i, rest to first i−1 activities.  
**Difficulty Level:** Easy

---

**Q3. Time complexity with I activities and R resources (naive DP):**

A. O(IR)  
B. O(IR²)  
C. O(I+R)  
D. O(R²)

**Correct Answer:** B  
**Explanation:** For each (i,r), iterate k from 0..r.  
**Difficulty Level:** Easy

---

**Q4. If returns are concave, we can optimize transition using:**

A. Divide-and-conquer or monotone queue  
B. Sorting edges  
C. Union-Find  
D. BFS

**Correct Answer:** A  
**Explanation:** Concavity enables monotonicity of argmax, reducing inner loop.  
**Difficulty Level:** Easy

---

**Q5. A typical base case is:**

A. `f[0][r] = 0` for all r  
B. `f[0][r] = −∞`  
C. `f[i][0] = −∞`  
D. `f[i][r] = r`

**Correct Answer:** A  
**Explanation:** With no activities, max return is 0 regardless of resources.  
**Difficulty Level:** Easy

---

**Q6. If R_i(k) is linear in k and identical across i, the problem reduces to:**

A. Greedy equal distribution or all to any activity  
B. NP-Complete  
C. MST  
D. Min-cut

**Correct Answer:** A  
**Explanation:** Linear, identical returns make any allocation with total r optimal.  
**Difficulty Level:** Easy

---

**Q7. Space optimization from O(IR) to O(R) is possible by:**

A. Iterating i forward and reusing the array in descending r  
B. Iterating r ascending  
C. Hashing  
D. Using 2D only

**Correct Answer:** A  
**Explanation:** Descending r prevents overwriting states needed for current i.  
**Difficulty Level:** Easy

---

**Q8. If R_i(k) is not monotone, then:**

A. DP fails  
B. DP remains correct; only optimization assumptions break  
C. Greedy works  
D. Problem becomes undecidable

**Correct Answer:** B  
**Explanation:** DP correctness unaffected; optimizations may not apply.  
**Difficulty Level:** Easy

---

**Q9. The resource allocation DP is analogous to:**

A. 0/1 Knapsack  
B. Unbounded knapsack with item groups  
C. Matrix-chain multiplication  
D. BFS tree

**Correct Answer:** B  
**Explanation:** Assign k units to each activity like multiple choices per group.  
**Difficulty Level:** Easy

---

**Q10. If resources must be integers, DP assumes:**

A. Continuous optimization  
B. Discrete state space over r  
C. NP-hardness  
D. Randomization

**Correct Answer:** B  
**Explanation:** States enumerate integer resource amounts.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. With convex returns, the optimal allocation tends to:**

A. Spread resources thinly  
B. Concentrate resources on fewer activities  
C. Be random  
D. Always equalize

**Correct Answer:** B  
**Explanation:** Increasing marginal returns favor concentrating resources.  
**Difficulty Level:** Medium

---

**Q12. Lagrangian relaxation for resource constraints leads to:**

A. Decomposition across activities  
B. MST  
C. Pure greedy  
D. Unconstrained problem only

**Correct Answer:** A  
**Explanation:** Dualization separates activities with a common price for resources.  
**Difficulty Level:** Medium

---

**Q13. If we add a budget constraint with different costs c_i per unit, state becomes:**

A. `f[i][b]` where b is budget  
B. `f[i][r]` remains same  
C. `f[b][i]`  
D. `f[i]` only

**Correct Answer:** A  
**Explanation:** Budget becomes the resource dimension.  
**Difficulty Level:** Medium

---

**Q14. Complexity with I=50 and R=10^4 for naive DP is about:**

A. 5×10^5  
B. 5×10^6  
C. 5×10^7  
D. 5×10^8

**Correct Answer:** C  
**Explanation:** O(IR²) ≈ 50×(10^4)^2 = 5×10^7 transitions.  
**Difficulty Level:** Medium

---

**Q15. To reduce inner-loop cost, one can precompute:**

A. Prefix maxima of `f[i-1][r−k]` and convex hull of `R_i(k)`  
B. Suffix sums of costs only  
C. Random samples  
D. MST

**Correct Answer:** A  
**Explanation:** Structure-aware tricks avoid scanning all k.  
**Difficulty Level:** Medium

---

**Q16. For separable returns with diminishing gains, a near-greedy method is:**

A. Water-filling/marginal gain priority queue  
B. DFS  
C. Dijkstra  
D. Kruskal

**Correct Answer:** A  
**Explanation:** Allocate units to highest current marginal return until budget is exhausted.  
**Difficulty Level:** Medium

---

**Q17. Multi-dimensional resource allocation (e.g., CPU and memory) requires:**

A. 1D DP only  
B. 2D/3D DP with increased complexity  
C. MST  
D. Max-flow always

**Correct Answer:** B  
**Explanation:** Each resource dimension adds to DP state.  
**Difficulty Level:** Medium

---

**Q18. For stochastic returns, a suitable framework is:**

A. Deterministic DP only  
B. Markov Decision Processes (MDP)  
C. MST  
D. Bellman-Ford

**Correct Answer:** B  
**Explanation:** Randomness in outcomes aligns with MDP and expected returns.  
**Difficulty Level:** Medium

---

**Q19. If all R_i(k) are concave and integer-valued, complexity can be improved using:**

A. Divide-and-conquer DP to O(IR log R)  
B. O(I+R)  
C. O(IR)  
D. Greedy only

**Correct Answer:** A  
**Explanation:** Monge/Knuth-like optimizations reduce argmax search.  
**Difficulty Level:** Medium

---

**Q20. A correctness pitfall is:**

A. Iterating r in wrong direction when using 1D optimization  
B. Using arrays  
C. Using base cases  
D. Using loops

**Correct Answer:** A  
**Explanation:** Must avoid overwriting states needed for current i.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Show optimal substructure by:**

A. Demonstrating decomposability across last allocated units  
B. Using cut property  
C. Using greedy exchange only  
D. BFS proof

**Correct Answer:** A  
**Explanation:** Optimal allocation for i activities builds on optimal allocation for i−1 with remaining resources.  
**Difficulty Level:** Hard

---

**Q22. A Lagrangian multiplier λ leads to solving per-activity:**

A. `max_k ( R_i(k) − λ·k )`  
B. `min_k ( R_i(k) + λ·k )`  
C. `max_k ( R_i(k) + k )`  
D. `min_k ( R_i(k) − k )`

**Correct Answer:** A  
**Explanation:** Subproblem trades off return and resource price.  
**Difficulty Level:** Hard

---

**Q23. Prove monotonicity of optimal k*(r) under concavity:**

A. Show k*(r) is non-decreasing in r  
B. Show k*(r) is decreasing  
C. Show k*(r) is random  
D. No relation

**Correct Answer:** A  
**Explanation:** Additional resource does not reduce optimal allocation to current activity.  
**Difficulty Level:** Hard

---

**Q24. With piecewise-linear concave R_i(k), we can convert DP to:**

A. Min-cost max-flow  
B. Maximum bipartite matching  
C. MST  
D. Euler tour

**Correct Answer:** A  
**Explanation:** Each segment becomes an edge with unit capacity and cost (negative profit).  
**Difficulty Level:** Hard

---

**Q25. For large I and R, a practical heuristic is:**

A. Random assignment  
B. Greedy by marginal return with periodic DP refinement  
C. DFS  
D. Hill-climbing only

**Correct Answer:** B  
**Explanation:** Hybrid approaches balance speed and quality.  
**Difficulty Level:** Hard

---

**Q26. Show correctness of divide-and-conquer DP optimization by proving:**

A. Quadrangle inequality or monotone queue property  
B. Euler property  
C. Planarity  
D. Treewidth small

**Correct Answer:** A  
**Explanation:** Structural properties guarantee monotone argmax indices.  
**Difficulty Level:** Hard

---

**Q27. If returns are supermodular across activities (complementarities), then DP:**

A. Factorizes easily  
B. May need higher-dimensional states to capture interactions  
C. Is identical  
D. Reduces to greedy

**Correct Answer:** B  
**Explanation:** Interactions break separability; additional dimensions or alternative models required.  
**Difficulty Level:** Hard

---

**Q28. Complexity lower bound indicates that without structure, naive DP is:**

A. O(IR²) and essentially tight  
B. O(IR)  
C. O(I+R)  
D. O(R)

**Correct Answer:** A  
**Explanation:** Each (i,r) considers all k values.  
**Difficulty Level:** Hard

---

**Q29. If we allow fractional allocation and R_i(k) is concave, the problem becomes:**

A. Linear/convex program solvable efficiently  
B. NP-Complete  
C. Undecidable  
D. Equivalent to MST

**Correct Answer:** A  
**Explanation:** Convex optimization solves continuous variants in polynomial time.  
**Difficulty Level:** Hard

---

**Q30. Prove that the DP recurrence computes the optimal value by:**

A. Induction on i and r using the choice of k  
B. Greedy exchange  
C. Cut property  
D. BFS tree

**Correct Answer:** A  
**Explanation:** Induct over activities and resources to show optimality of the recurrence.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 27 - All-Pairs Shortest Paths](Chapter_27_All_Pair_Shortest_Paths.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 29 - Backtracking Introduction](Chapter_29_Backtracking_Introduction.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
