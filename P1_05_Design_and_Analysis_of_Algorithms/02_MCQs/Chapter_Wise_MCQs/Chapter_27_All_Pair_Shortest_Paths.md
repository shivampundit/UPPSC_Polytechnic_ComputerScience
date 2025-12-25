# Chapter 27: All-Pairs Shortest Paths (APSP) - MCQs

## Level 1: Basic / Conceptual

**Q1. A standard dynamic programming algorithm for APSP on weighted graphs is:**

A. Dijkstra from every node without change  
B. Floyd-Warshall  
C. Kruskal  
D. KMP

**Correct Answer:** B  
**Explanation:** Floyd-Warshall computes APSP in O(V³) with a DP over intermediate vertices.  
**Difficulty Level:** Easy

---

**Q2. Floyd-Warshall handles:**

A. Negative weights and negative cycles  
B. Negative weights but not negative cycles (reports them)  
C. Only non-negative weights  
D. Only unweighted graphs

**Correct Answer:** B  
**Explanation:** It can detect negative cycles via negative diagonal entries; paths are undefined in presence of such cycles.  
**Difficulty Level:** Easy

---

**Q3. Floyd-Warshall recurrence is:**

A. `dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])` for k from 1..V  
B. `dist[i][j] = max(dist[i][j], dist[i][k] + dist[k][j])`  
C. `dist[i][j] = dist[i][k] - dist[k][j]`  
D. `dist[i][j] = dist[k][i] + dist[j][k]`

**Correct Answer:** A  
**Explanation:** Standard DP over increasing set of allowed intermediates.  
**Difficulty Level:** Easy

---

**Q4. Time and space complexity of Floyd-Warshall:**

A. O(V²), O(V)  
B. O(V³), O(V²)  
C. O(EV), O(E)  
D. O(VE), O(V)

**Correct Answer:** B  
**Explanation:** Triple nested loops over vertices with a V×V matrix.  
**Difficulty Level:** Easy

---

**Q5. Johnson's algorithm for APSP is best suited for:**

A. Dense graphs  
B. Sparse graphs (E ≪ V²) with possibly negative edges  
C. Unweighted graphs only  
D. Trees only

**Correct Answer:** B  
**Explanation:** Johnson reweights edges and runs Dijkstra from each vertex; efficient on sparse graphs.  
**Difficulty Level:** Easy

---

**Q6. In Johnson's algorithm, reweighting ensures:**

A. All paths become equal length  
B. All edge weights are non-negative  
C. Graph becomes complete  
D. Distances double

**Correct Answer:** B  
**Explanation:** Potentials make w'(u,v) = w(u,v)+h(u)-h(v) ≥ 0.  
**Difficulty Level:** Easy

---

**Q7. Warshall's algorithm (without weights) computes:**

A. APSP distances  
B. Transitive closure (reachability)  
C. Minimum cuts  
D. MST

**Correct Answer:** B  
**Explanation:** Boolean version of Floyd-Warshall to compute reachability.  
**Difficulty Level:** Easy

---

**Q8. To reconstruct paths in Floyd-Warshall, we typically maintain:**

A. Parent array per source  
B. Next matrix (successor)  
C. Preorder list  
D. Euler tour

**Correct Answer:** B  
**Explanation:** `next[i][j]` indicates next hop from i to j on a shortest path.  
**Difficulty Level:** Easy

---

**Q9. If `dist[i][i]` becomes negative during Floyd-Warshall, it indicates:**

A. Graph is disconnected  
B. Negative cycle reachable from i  
C. No path from i to itself  
D. Overflow only

**Correct Answer:** B  
**Explanation:** Negative diagonal implies a cycle with negative total weight.  
**Difficulty Level:** Easy

---

**Q10. Running Dijkstra from every vertex without reweighting works if:**

A. Graph has negative edges  
B. No negative edges exist  
C. Graph is directed acyclic  
D. Graph is undirected only

**Correct Answer:** B  
**Explanation:** Dijkstra requires non-negative edge weights.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Complexity of Johnson's algorithm with binary heaps is approximately:**

A. O(V³)  
B. O(VE log V)  
C. O(E log E)  
D. O(V²)

**Correct Answer:** B  
**Explanation:** Bellman-Ford O(VE) + V times Dijkstra O((V+E) log V) ≈ O(VE log V) for sparse E.  
**Difficulty Level:** Medium

---

**Q12. In Floyd-Warshall, processing order is over k, then i, then j to ensure:**

A. Cache locality only  
B. Dynamic programming invariant over allowed intermediates up to k  
C. BFS layering  
D. Topological order

**Correct Answer:** B  
**Explanation:** At step k, all paths using intermediates in {1..k} are considered.  
**Difficulty Level:** Medium

---

**Q13. Path reconstruction from `next` matrix builds path i→j by repeatedly:**

A. Taking predecessor  
B. Taking successor `next[i][j]`, then updating i  
C. Randomly picking neighbors  
D. Recomputing Dijkstra

**Correct Answer:** B  
**Explanation:** Follow `i = next[i][j]` until reaching j.  
**Difficulty Level:** Medium

---

**Q14. APSP on unweighted graphs can be computed by:**

A. BFS from each vertex  
B. DFS from each vertex  
C. Kruskal from each vertex  
D. Prim from each vertex

**Correct Answer:** A  
**Explanation:** BFS distance equals shortest path length in unweighted graphs.  
**Difficulty Level:** Medium

---

**Q15. If a graph is very dense (E≈V²), the most practical APSP algorithm is usually:**

A. Johnson's  
B. Floyd-Warshall  
C. Repeated Dijkstra with binary heap  
D. Repeated Bellman-Ford

**Correct Answer:** B  
**Explanation:** O(V³) with good constants and simple implementation is competitive on dense graphs.  
**Difficulty Level:** Medium

---

**Q16. Reweighting preserves shortest paths because:**

A. It adds a constant to all path weights  
B. It adds potentials that cancel along paths  
C. It sorts edges  
D. It removes cycles

**Correct Answer:** B  
**Explanation:** Sum of h(u)−h(v) telescopes; relative path order remains.  
**Difficulty Level:** Medium

---

**Q17. A memory optimization for Floyd-Warshall is to:**

A. Use 3D arrays  
B. Reuse a single V×V matrix per k iteration  
C. Store edges only  
D. Use adjacency lists

**Correct Answer:** B  
**Explanation:** In-place updates are possible with careful loop ordering.  
**Difficulty Level:** Medium

---

**Q18. In presence of a negative cycle reachable from i to j, the APSP distance i→j is:**

A. Well-defined finite value  
B. −∞ (unbounded below)  
C. +∞  
D. 0

**Correct Answer:** B  
**Explanation:** Repeated cycle traversal makes path cost arbitrarily small.  
**Difficulty Level:** Medium

---

**Q19. Using min-plus matrix multiplication, APSP can also be computed by:**

A. Repeated squaring of adjacency matrix under (min,+) semiring  
B. Standard matrix multiplication  
C. FFT  
D. Determinant computation

**Correct Answer:** A  
**Explanation:** Min-plus powers encode shortest paths up to certain lengths.  
**Difficulty Level:** Medium

---

**Q20. The boolean version of Floyd-Warshall for transitive closure uses:**

A. min, +  
B. ∨, ∧  
C. +, ×  
D. xor, and

**Correct Answer:** B  
**Explanation:** Replace arithmetic with logical OR/AND.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Prove Floyd-Warshall correctness by induction on k using the invariant:**

A. Paths use only vertices ≤ k as intermediates  
B. Distances are monotone decreasing in k  
C. Trees remain acyclic  
D. Heaviest edge removed each step

**Correct Answer:** A  
**Explanation:** Standard loop invariant for the triple loop.  
**Difficulty Level:** Hard

---

**Q22. Asymptotically faster APSP for dense graphs exists using:**

A. Strassen-like min-plus multiplication  
B. Kruskal acceleration  
C. Pairing heaps  
D. SPFA

**Correct Answer:** A  
**Explanation:** Min-plus matrix multiplication can beat O(V³) theoretically, though impractical constants.  
**Difficulty Level:** Hard

---

**Q23. In Johnson's algorithm, correctness of reweighting relies on:**

A. Triangle inequality of original weights  
B. Bellman-Ford potentials  
C. MST property  
D. Euler tour

**Correct Answer:** B  
**Explanation:** Potentials ensure non-negative edges and preserve path ordering.  
**Difficulty Level:** Hard

---

**Q24. For graphs with small integer weights, an alternative APSP approach is:**

A. Dial's algorithm per source after reweighting  
B. Sorting edges once  
C. BFS only  
D. DFS per source

**Correct Answer:** A  
**Explanation:** Buckets speed Dijkstra when weights are small integers.  
**Difficulty Level:** Hard

---

**Q25. If we only need reachability, the complexity using Warshall is:**

A. O(V³) time, O(V²) space  
B. O(E) time  
C. O(V²) time  
D. O(VE) time

**Correct Answer:** A  
**Explanation:** Same asymptotics as Floyd-Warshall but with boolean operations.  
**Difficulty Level:** Hard

---

**Q26. Detecting which pairs (i,j) are affected by negative cycles can be done by:**

A. If any k has `dist[k][k]<0`, mark all i,j that can reach k and be reached from k  
B. Mark all pairs  
C. Ignore cycles  
D. Use MST

**Correct Answer:** A  
**Explanation:** Reachability to and from a negative cycle implies −∞ distance.  
**Difficulty Level:** Hard

---

**Q27. In-place Floyd-Warshall may have numerical issues with:**

A. Floating-point precision and overflow/∞ sentinels  
B. Integer addition  
C. Boolean logic  
D. Character arrays

**Correct Answer:** A  
**Explanation:** Care needed with ∞ representation and precision.  
**Difficulty Level:** Hard

---

**Q28. The semiring used by Floyd-Warshall is:**

A. (max, ×)  
B. (min, +)  
C. (⊕, ⊗) over GF(2)  
D. (add, subtract)

**Correct Answer:** B  
**Explanation:** Paths combine via addition; choose minimal sum via min.  
**Difficulty Level:** Hard

---

**Q29. If we require path counts (number of shortest paths), we augment DP by:**

A. Counting all simple paths  
B. Maintaining a `count[i][j]` and updating when equal distances occur  
C. Using MST  
D. Using Euler tour

**Correct Answer:** B  
**Explanation:** When a new shortest equal distance is found, accumulate counts.  
**Difficulty Level:** Hard

---

**Q30. With no negative edges and E≈V log V, the better APSP method is usually:**

A. Floyd-Warshall  
B. Johnson's (Dijkstra from each vertex)  
C. Bellman-Ford from each source  
D. BFS from each source

**Correct Answer:** B  
**Explanation:** Sparse graphs benefit from Johnson's/Dijkstra approach.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 26 - Knapsack (DP)](Chapter_26_Knapsack_Problem_DP.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 28 - Resource Allocation](Chapter_28_Resource_Allocation_Problem.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**

