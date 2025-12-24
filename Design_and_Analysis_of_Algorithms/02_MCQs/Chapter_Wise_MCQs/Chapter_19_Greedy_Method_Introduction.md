# Chapter 19: Greedy Method Introduction - MCQs

## Level 1: Basic / Conceptual

**Q1. Greedy algorithm makes:**

A. Optimal global choice  
B. Locally optimal choice at each step  
C. Random choices  
D. Exhaustive search

**Correct Answer:** B  
**Explanation:**  
Greedy algorithms make locally optimal (best) choice at each step, hoping to reach global optimum. Doesn't reconsider past choices. Works for problems with greedy-choice property and optimal substructure.  
**Difficulty Level:** Easy

---

**Q2. Greedy algorithms always find:**

A. Optimal solution  
B. Approximate solution  
C. Depends on problem  
D. Random solution

**Correct Answer:** C  
**Explanation:**  
Greedy works for some problems (Prim's MST, Dijkstra's shortest path, Huffman coding) but fails for others (0/1 Knapsack, TSP). Need to prove greedy-choice property and optimal substructure for correctness.  
**Difficulty Level:** Easy

---

**Q3. Fractional Knapsack uses greedy approach by:**

A. Picking items by weight  
B. Picking items by value  
C. Picking by value/weight ratio  
D. Random selection

**Correct Answer:** C  
**Explanation:**  
Sort items by value/weight ratio (value density), greedily pick highest ratio first. Can take fractions. Always optimal for fractional knapsack. 0/1 knapsack needs DP (greedy fails).  
**Difficulty Level:** Easy

---

**Q4. Activity Selection Problem:**

A. Select maximum activities without overlap  
B. NP-Complete  
C. Greedy: sort by finish time  
D. Both A and C

**Correct Answer:** D  
**Explanation:**  
Given n activities with start/finish times, select maximum non-overlapping activities. Greedy: sort by finish time, always pick earliest-finishing compatible activity. O(n log n) sorting + O(n) selection = O(n log n).  
**Difficulty Level:** Easy

---

**Q5. Huffman Coding creates:**

A. Fixed-length codes  
B. Optimal prefix-free codes  
C. Random codes  
D. Longest codes

**Correct Answer:** B  
**Explanation:**  
Huffman coding assigns variable-length prefix-free codes to symbols based on frequency. Greedy: repeatedly merge two least-frequent nodes. Provably optimal (minimum expected code length).  
**Difficulty Level:** Easy

---

**Q6. Greedy-choice property means:**

A. Global optimal from local optimal choices  
B. Need to reconsider choices  
C. Choices depend on future  
D. Always wrong

**Correct Answer:** A  
**Explanation:**  
Greedy-choice property: locally optimal choice leads to globally optimal solution. Can make choice without knowing future. Example: Activity selection - choosing earliest-finishing activity is safe.  
**Difficulty Level:** Easy

---

**Q7. Coin change (unlimited coins): Greedy works when:**

A. Always  
B. Coins form canonical system (e.g., 1,5,10,25)  
C. Never  
D. Random coins

**Correct Answer:** B  
**Explanation:**  
Greedy (pick largest coin first) works for canonical systems like US coins {1,5,10,25}. Fails for {1,3,4}: greedy gives {4,1,1} for 6, optimal is {3,3}. Need DP for general case.  
**Difficulty Level:** Easy

---

**Q8. Prim's algorithm for MST is:**

A. Greedy  
B. Dynamic Programming  
C. Backtracking  
D. Divide and Conquer

**Correct Answer:** A  
**Explanation:**  
Prim's grows MST one edge at a time, greedily adding minimum-weight edge connecting tree to non-tree vertex. O(E log V) with binary heap. Greedy choice: safe to add minimum crossing edge.  
**Difficulty Level:** Easy

---

**Q9. Optimal substructure means:**

A. Optimal solution contains optimal subsolutions  
B. No structure  
C. Random structure  
D. Bad structure

**Correct Answer:** A  
**Explanation:**  
Optimal substructure: optimal solution to problem contains optimal solutions to subproblems. Required for both Greedy and DP. Example: MST of graph contains MST of subtrees.  
**Difficulty Level:** Easy

---

**Q10. Dijkstra's algorithm fails with:**

A. Positive weights  
B. Negative weights  
C. Zero weights  
D. Large weights

**Correct Answer:** B  
**Explanation:**  
Dijkstra's greedy approach assumes weights ≥ 0. With negative weights, greedy choice (shortest path so far) may not be final shortest path. Use Bellman-Ford for negative weights.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Why does greedy fail for 0/1 Knapsack?**

A. Can't take fractions  
B. Local choice doesn't guarantee global optimum  
C. Example: capacity=10, items {v:60,w:10}, {v:100,w:20}, {v:120,w:30}  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Greedy by value/weight: take {v:60,w:10} then {v:120,w:30} exceeds capacity, get only {v:60,w:10}. Optimal: take {v:100,w:20} alone. Greedy fails because can't reconsider. Need DP: O(nW).  
**Difficulty Level:** Medium

---

**Q12. Activity Selection: Why sort by finish time, not start time?**

A. Finish time leaves maximum room for future activities  
B. Start time doesn't guarantee optimality  
C. Greedy-choice property proven for finish time  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Sorting by finish time: picking earliest-finishing activity maximizes time available for remaining activities. Provably safe choice. Start time doesn't work: long activity starting early blocks many later activities.  
**Difficulty Level:** Medium

---

**Q13. Huffman Coding complexity:**

A. O(n²)  
B. O(n log n)  
C. O(n)  
D. O(2^n)

**Correct Answer:** B  
**Explanation:**  
Build min-heap of n symbols: O(n). Extract-min and insert n-1 times: O(log n) each = O(n log n) total. Final tree construction: O(n). Dominated by heap operations: O(n log n).  
**Difficulty Level:** Medium

---

**Q14. Minimum Spanning Tree: Kruskal vs Prim:**

A. Kruskal: edge-based, sort edges  
B. Prim: vertex-based, grow tree  
C. Both O(E log V) with proper data structures  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Kruskal: sort edges O(E log E), union-find O(E α(V)). Prim: min-heap O(E log V). Both greedy, both correct. Kruskal better for sparse graphs, Prim for dense. Both produce MST.  
**Difficulty Level:** Medium

---

**Q15. Job Sequencing with Deadlines:**

A. Greedy: sort by profit, schedule greedily  
B. Each job takes 1 unit time  
C. Maximize total profit within deadlines  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Sort jobs by profit descending. For each job, schedule in latest available slot before deadline. O(n²) naive, O(n log n) with disjoint sets. Greedy optimal: never beneficial to delay high-profit job.  
**Difficulty Level:** Medium

---

**Q16. Greedy vs Dynamic Programming:**

A. Greedy: no reconsideration, one pass  
B. DP: considers all options, optimal  
C. Greedy faster when applicable  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Greedy: O(n log n) typically (sorting). DP: O(n²) or worse (table). Greedy simpler, faster but only works for specific problems. DP more general. Always verify greedy correctness before using.  
**Difficulty Level:** Medium

---

**Q17. Prove greedy correctness via:**

A. Exchange argument  
B. Greedy stays ahead  
C. Mathematical induction  
D. Any of the above

**Correct Answer:** D  
**Explanation:**  
Techniques: (1) Exchange: show can transform optimal solution to greedy without worsening. (2) Stays ahead: greedy always at least as good at each step. (3) Induction: prove by cases. Choice depends on problem structure.  
**Difficulty Level:** Medium

---

**Q18. Minimum Lateness Scheduling:**

A. Single resource, jobs with deadlines  
B. Greedy: earliest deadline first  
C. Minimizes maximum lateness  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Schedule n jobs on one machine, each has deadline d_i and duration t_i. Greedy: sort by deadline (EDF = Earliest Deadline First). Provably minimizes max_i(finish_i - d_i). Exchange argument proof.  
**Difficulty Level:** Medium

---

**Q19. Load Balancing (approximation):**

A. Assign jobs to machines minimizing makespan  
B. Greedy: assign to least-loaded machine  
C. 2-approximation algorithm  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Assign n jobs to m machines, minimize max load. Greedy (LPT - Longest Processing Time): sort jobs descending, assign each to least-loaded machine. Not optimal but within 2× optimal. Fast approximation.  
**Difficulty Level:** Medium

---

**Q20. Graph Coloring: Greedy approach:**

A. Color vertices in order  
B. Use smallest available color  
C. Not always optimal  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Greedy graph coloring: order vertices (various heuristics), color each with smallest unused neighbor color. Fast but not optimal (NP-hard). Welsh-Powell: order by degree descending. Good in practice.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Problem Solving

**Q21. Matroids and Greedy Algorithms:**

A. Matroid: (S, I) with independence property  
B. Greedy optimal on matroids  
C. Examples: MST, scheduling  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Matroid theory: abstract structure where greedy works. Properties: (1) downward-closed, (2) exchange property. MST, maximum-weight independent set in matroid solvable by greedy. Generalizes many greedy algorithms.  
**Difficulty Level:** Hard

---

**Q22. Weighted Activity Selection (max profit):**

A. Greedy by profit/duration doesn't always work  
B. Need Dynamic Programming  
C. Sort by finish time, DP on compatible activities  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Unlike unweighted activity selection, greedy by finish time fails with weights. Counter-example: short low-profit vs long high-profit. DP: Sort by finish, OPT(i) = max(OPT(i-1), w_i + OPT(p(i))), O(n log n).  
**Difficulty Level:** Hard

---

**Q23. Approximation via Greedy:**

A. Many NP-hard problems have greedy approximations  
B. Set Cover: O(log n)-approximation  
C. Vertex Cover: 2-approximation  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Greedy approximations: (1) Set Cover: pick set covering most uncovered elements, O(log n) ratio. (2) Vertex Cover: pick edge, add both endpoints, 2-approximation. Fast heuristics with bounded error.  
**Difficulty Level:** Hard

---

**Q24. Why Dijkstra's is greedy but Bellman-Ford is DP?**

A. Dijkstra: greedy choice (closest vertex) never reconsidered  
B. Bellman-Ford: relaxes all edges repeatedly (reconsiders)  
C. Negative weights break greedy assumption  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Dijkstra greedy: finalize closest vertex, never update. Works if weights ≥ 0 (triangle inequality preserved). Bellman-Ford DP: V-1 iterations, may update same vertex multiple times. Handles negative weights by reconsidering.  
**Difficulty Level:** Hard

---

**Q25. Online Algorithms and Competitive Analysis:**

A. Online: make decisions without future knowledge  
B. Competitive ratio: online/optimal  
C. Ski rental, paging problems  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Online algorithms: greedy-like, irrevocable decisions. Performance measured by competitive ratio vs offline optimal. Example: ski rental (rent vs buy), paging (cache replacement). Greedy often used in online setting.  
**Difficulty Level:** Hard

---

**Q26. Huffman Coding Optimality Proof:**

A. Greedy exchange argument  
B. Show merging lowest-frequency symbols is safe  
C. Induction on tree structure  
D. All techniques apply

**Correct Answer:** D  
**Explanation:**  
Proof sketch: (1) Optimal tree has lowest-frequency symbols as deepest siblings. (2) Greedy merge maintains this. (3) Induction: optimal for n-1 symbols implies optimal for n. Elegant greedy correctness proof.  
**Difficulty Level:** Hard

---

**Q27. Fractional vs 0/1 Knapsack:**

A. Fractional: greedy optimal, O(n log n)  
B. 0/1: DP required, O(nW) pseudo-polynomial  
C. Relaxation: solve fractional, round (approximation)  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Fractional knapsack: greedy by value density, provably optimal. 0/1: NP-hard, exact DP O(nW). LP relaxation (allow fractions) gives upper bound, useful for branch-and-bound. Fundamental difference: divisibility.  
**Difficulty Level:** Hard

---

**Q28. Interval Scheduling Maximization:**

A. Unweighted: greedy by finish time, O(n log n)  
B. Weighted: DP required, O(n log n)  
C. Online version: competitive ratio achievable  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Classic study of when greedy works. Unweighted: elegant greedy. Weighted: need DP. Shows subtle change (adding weights) breaks greedy. Important algorithmic lesson: verify assumptions.  
**Difficulty Level:** Hard

---

**Q29. Greedy for TSP (Nearest Neighbor):**

A. Start at city, always go to nearest unvisited  
B. Fast O(n²) but not optimal  
C. No constant approximation bound  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Nearest Neighbor heuristic: simple greedy TSP. Fast but bad worst-case (can be Θ(log n) times optimal). No constant approximation guarantee. Better: Christofides (3/2-approximation), but harder. Shows greedy limits on hard problems.  
**Difficulty Level:** Hard

---

**Q30. Submodular Functions and Greedy:**

A. Submodular: diminishing returns property  
B. Greedy (1-1/e)-approximation for monotone submodular maximization  
C. Applications: influence maximization, sensor placement  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Submodularity: f(S∪{x}) - f(S) ≥ f(T∪{x}) - f(T) for S ⊆ T. Greedy: add element with largest marginal gain. Guarantees (1-1/e ≈ 0.63) approximation for monotone submodular. Rich theory connecting greedy, matroids, submodularity.  
**Difficulty Level:** Hard

---

## 📝 Navigation

[← Previous: Chapter 18](Chapter_18_Searching_Algorithms.md) | [Next: Chapter 20 →](Chapter_20_Optimal_Reliability_Allocation.md)

[🏠 Back to MCQs Home](../README.md) | [📚 Back to Main](../../README.md)
