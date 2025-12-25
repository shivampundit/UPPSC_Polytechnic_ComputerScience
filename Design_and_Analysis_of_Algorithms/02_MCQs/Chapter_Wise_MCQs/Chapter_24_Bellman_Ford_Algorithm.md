# Chapter 24: Bellman-Ford Algorithm - MCQs

## Level 1: Basic / Conceptual

**Q1. Bellman-Ford solves which problem?**

A. Minimum Spanning Tree  
B. Single-source shortest path with negative edges allowed  
C. All-pairs shortest path only  
D. Maximum flow

**Correct Answer:** B  
**Explanation:** Bellman-Ford handles SSSP on graphs that may include negative edges, detecting negative cycles.  
**Difficulty Level:** Easy

---

**Q2. Bellman-Ford runs the relaxation loop how many times (without early stop) for V vertices?**

A. V  
B. V-1  
C. E  
D. log V

**Correct Answer:** B  
**Explanation:** After V-1 passes, all shortest paths with at most V-1 edges are found.  
**Difficulty Level:** Easy

---

**Q3. Time complexity of Bellman-Ford on a graph (V,E):**

A. O(E)  
B. O(V+E)  
C. O(VE)  
D. O(E log V)

**Correct Answer:** C  
**Explanation:** Each of V-1 passes relaxes all E edges → O(VE).  
**Difficulty Level:** Easy

---

**Q4. Which statement is true about Bellman-Ford vs Dijkstra?**

A. Bellman-Ford is faster but less general  
B. Bellman-Ford is slower but more general (allows negative edges)  
C. Both require non-negative edges  
D. Both detect negative cycles

**Correct Answer:** B  
**Explanation:** Bellman-Ford works with negative edges and detects negative cycles but is O(VE).  
**Difficulty Level:** Easy

---

**Q5. How does Bellman-Ford detect a negative-weight cycle reachable from the source?**

A. By checking for zero-weight cycles  
B. By a final pass where any relaxable edge indicates a negative cycle  
C. By counting edges in paths  
D. By DFS tree depth

**Correct Answer:** B  
**Explanation:** An additional E-edge relaxation after V-1 passes that still improves a distance flags a negative cycle.  
**Difficulty Level:** Easy

---

**Q6. Initialization step typically sets `dist[s]` and others to:**

A. `dist[s]=∞`, others `0`  
B. `dist[s]=0`, others `∞`  
C. All zeros  
D. All ones

**Correct Answer:** B  
**Explanation:** Source distance is 0; all others start at ∞.  
**Difficulty Level:** Easy

---

**Q7. Relaxation formula used by Bellman-Ford for edge (u,v,w):**

A. `dist[v] = max(dist[v], dist[u] + w)`  
B. `dist[u] = min(dist[u], dist[v] + w)`  
C. `dist[v] = min(dist[v], dist[u] + w)`  
D. `dist[u] = max(dist[u], dist[v] + w)`

**Correct Answer:** C  
**Explanation:** Standard relaxation update for shortest paths.  
**Difficulty Level:** Easy

---

**Q8. Bellman-Ford works on which graph types?**

A. Undirected only  
B. Directed only  
C. Both directed and undirected (treat undirected as two directed edges)  
D. DAG only

**Correct Answer:** C  
**Explanation:** Undirected edges are modeled as two opposite directed edges.  
**Difficulty Level:** Easy

---

**Q9. If a graph has a negative cycle reachable from source s, Bellman-Ford:**

A. Returns incorrect distances  
B. Can detect and report it  
C. Still returns correct shortest distances  
D. Runs forever

**Correct Answer:** B  
**Explanation:** The final check identifies relaxable edges → negative cycle report.  
**Difficulty Level:** Easy

---

**Q10. On graphs with all non-negative weights, Bellman-Ford vs Dijkstra:**

A. Bellman-Ford is asymptotically faster  
B. Dijkstra is typically faster  
C. Both same asymptotics  
D. Neither terminates

**Correct Answer:** B  
**Explanation:** Dijkstra with heap is O((V+E) log V), faster than O(VE).  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Early stopping heuristic for Bellman-Ford:**

A. Stop if a pass performs no relaxation  
B. Stop after E/2 relaxations  
C. Stop after V relaxations  
D. Never stop early

**Correct Answer:** A  
**Explanation:** If no updates occur in a full pass, distances are finalized.  
**Difficulty Level:** Medium

---

**Q12. Parent (predecessor) pointers help to:**

A. Detect cycles  
B. Reconstruct shortest paths  
C. Reduce complexity to O(E)  
D. Replace priority queues

**Correct Answer:** B  
**Explanation:** Recording the improving edge yields the SSSP tree for path reconstruction.  
**Difficulty Level:** Medium

---

**Q13. On an undirected graph with a negative edge weight, shortest path problem is:**

A. Always well-defined  
B. Undefined if a reachable negative cycle exists (which it does by 2-edge cycle)  
C. Equivalent to MST  
D. Solvable only by Dijkstra

**Correct Answer:** B  
**Explanation:** An undirected negative edge creates a 2-edge negative cycle with its reverse.  
**Difficulty Level:** Medium

---

**Q14. In Johnson's algorithm, Bellman-Ford is used to:**

A. Build an MST  
B. Compute vertex potentials h(v) for reweighting  
C. Remove negative cycles  
D. Sort edges

**Correct Answer:** B  
**Explanation:** Potentials ensure all reweighted edges are non-negative, enabling Dijkstra for APSP.  
**Difficulty Level:** Medium

---

**Q15. If during the kth pass (k ≤ V-1) we relaxed no edges, then further passes:**

A. May still change distances  
B. Will not change distances  
C. Will detect negative cycles  
D. Must be repeated E times

**Correct Answer:** B  
**Explanation:** Shortest paths are already found; extra passes are redundant.  
**Difficulty Level:** Medium

---

**Q16. Space complexity of Bellman-Ford is typically:**

A. O(1)  
B. O(V)  
C. O(E)  
D. O(V+E)

**Correct Answer:** B  
**Explanation:** Stores distance and predecessor per vertex (plus edge list storage).  
**Difficulty Level:** Medium

---

**Q17. A correct negative-cycle reporting strategy is to:**

A. Return distances as −∞  
B. Report vertices whose distance can still be decreased  
C. Delete all negative edges and rerun  
D. Double weights

**Correct Answer:** B  
**Explanation:** A final relaxation identifies vertices part of or reachable from negative cycles.  
**Difficulty Level:** Medium

---

**Q18. For DAGs (Directed Acyclic Graphs), a faster SSSP approach is:**

A. Bellman-Ford  
B. Topological order relaxation  
C. Edge-doubling  
D. BFS

**Correct Answer:** B  
**Explanation:** Single pass in topological order solves SSSP in O(V+E).  
**Difficulty Level:** Medium

---

**Q19. SPFA (queue-based variant of Bellman-Ford) in worst case runs in:**

A. O(V+E)  
B. O(E log V)  
C. O(VE)  
D. O(E²)

**Correct Answer:** C  
**Explanation:** Although fast in practice on some graphs, worst-case matches Bellman-Ford.  
**Difficulty Level:** Medium

---

**Q20. Which condition guarantees Bellman-Ford and Dijkstra return identical distances?**

A. No cycles  
B. No negative edges  
C. Planarity  
D. Eulerian graph

**Correct Answer:** B  
**Explanation:** With non-negative weights, SSSP is well-defined for both and results match.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Prove correctness via loop invariant: after i passes, all shortest paths with at most i edges are correct. This is shown by:**

A. Strong induction on edges in the path  
B. Exchange argument  
C. Cut property  
D. Greedy choice property

**Correct Answer:** A  
**Explanation:** Induction on path length establishes the invariant for each pass.  
**Difficulty Level:** Hard

---

**Q22. In Johnson's algorithm, if Bellman-Ford detects a negative cycle:**

A. Reweighting still works  
B. APSP is undefined; abort  
C. Run Dijkstra from all vertices  
D. Use Floyd-Warshall instead

**Correct Answer:** B  
**Explanation:** Negative cycles invalidate shortest path distances; APSP cannot proceed.  
**Difficulty Level:** Hard

---

**Q23. Prove that after reweighting with potentials h, every edge weight w'(u,v) = w(u,v) + h(u) − h(v) is non-negative by ensuring:**

A. h satisfies triangle inequality with respect to w  
B. h(v) = shortest distance from super-source to v  
C. h is constant  
D. h is the degree of v

**Correct Answer:** B  
**Explanation:** Bellman-Ford distances satisfy dist[v] ≤ dist[u] + w(u,v), implying w'(u,v) ≥ 0.  
**Difficulty Level:** Hard

---

**Q24. If we run Bellman-Ford from every vertex to solve APSP, complexity is:**

A. O(VE)  
B. O(V²E)  
C. O(E²)  
D. O(V³)

**Correct Answer:** B  
**Explanation:** Each run is O(VE); repeating for V sources multiplies by V.  
**Difficulty Level:** Hard

---

**Q25. Prove that if no negative cycles are reachable from s, Bellman-Ford terminates with finite distances by observing that:**

A. Paths longer than V−1 edges can be shortened  
B. All edges are positive  
C. Graph is acyclic  
D. Distances always increase

**Correct Answer:** A  
**Explanation:** Any simple path has at most V−1 edges; repeated relaxations converge.  
**Difficulty Level:** Hard

---

**Q26. A correct approach to mark all vertices affected by a negative cycle is to:**

A. BFS/DFS from any vertex updated in the final pass  
B. Remove all negative edges  
C. Reverse edges and rerun  
D. Use Kruskal's

**Correct Answer:** A  
**Explanation:** Propagate from vertices whose distance decreased in the Vth pass.  
**Difficulty Level:** Hard

---

**Q27. Bellman-Ford on DAGs compared to topological SSSP is:**

A. Same asymptotic time  
B. Slower  
C. Faster  
D. Undefined

**Correct Answer:** B  
**Explanation:** Topological DP is O(V+E) vs O(VE) for Bellman-Ford.  
**Difficulty Level:** Hard

---

**Q28. For integer weights in [−C, C], one can accelerate SSSP using:**

A. Dial's buckets directly  
B. Reweighting to non-negative then Dial's  
C. Kruskal's  
D. Prim's

**Correct Answer:** B  
**Explanation:** Johnson’s reweighting yields non-negative weights enabling bucket-based Dijkstra.  
**Difficulty Level:** Hard

---

**Q29. If an edge weight decreases after Bellman-Ford completes, to maintain correctness one must:**

A. Do nothing  
B. Re-run or use dynamic SSSP updates  
C. Increase all other distances  
D. Recompute only the last pass

**Correct Answer:** B  
**Explanation:** Distance invariants may be violated; recomputation or appropriate dynamic algorithm is required.  
**Difficulty Level:** Hard

---

**Q30. The proof that negative cycles cause distances to be unbounded below (−∞) hinges on:**

A. Triangle inequality  
B. Repeated traversal decreasing the path cost arbitrarily  
C. Euler’s formula  
D. Matroid properties

**Correct Answer:** B  
**Explanation:** Each cycle traversal reduces path weight; repeating yields arbitrarily negative distances.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 23 - Dijkstra's Algorithm](Chapter_23_Dijkstras_Algorithm.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 25 - Dynamic Programming Intro](Chapter_25_Dynamic_Programming_Introduction.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**

---
 
