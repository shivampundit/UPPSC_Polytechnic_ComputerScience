# Chapter 23: Dijkstra's Algorithm - MCQs

## Level 1: Basic / Conceptual

**Q1. Dijkstra's algorithm solves which problem?**

A. Minimum Spanning Tree  
B. All-pairs shortest paths  
C. Single-source shortest path with non-negative edge weights  
D. Maximum flow

**Correct Answer:** C  
**Explanation:** Dijkstra computes shortest paths from one source to all vertices when all edge weights are non-negative.  
**Difficulty Level:** Easy

---

**Q2. Which data structure commonly accelerates Dijkstra's algorithm?**

A. Union-Find  
B. Priority Queue (Min-Heap)  
C. Stack  
D. Deque

**Correct Answer:** B  
**Explanation:** A min-priority queue efficiently selects the next closest unvisited vertex.  
**Difficulty Level:** Easy

---

**Q3. Dijkstra's algorithm fails (may give incorrect answers) when the graph has:**

A. Cycles  
B. Negative edge weights  
C. Parallel edges  
D. Self-loops

**Correct Answer:** B  
**Explanation:** With negative weights, greedy choices can be invalidated by later relaxations.  
**Difficulty Level:** Easy

---

**Q4. Complexity of Dijkstra using binary heap with adjacency list (V vertices, E edges):**

A. O(E + V)  
B. O(V²)  
C. O((V+E) log V)  
D. O(E log E)

**Correct Answer:** C  
**Explanation:** Each extract-min and decrease-key costs log V; edges are relaxed once.  
**Difficulty Level:** Easy

---

**Q5. Complexity using Fibonacci heap:**

A. O(E log V)  
B. O(E + V log V)  
C. O(V log V)  
D. O(V²)

**Correct Answer:** B  
**Explanation:** Decrease-key amortized O(1); extract-min O(log V); total O(E + V log V).  
**Difficulty Level:** Easy

---

**Q6. The invariant maintained by Dijkstra's algorithm is:**

A. All edges are relaxed exactly once  
B. Distances of visited (settled) vertices are final and minimal  
C. The priority queue keys never decrease  
D. The algorithm detects negative cycles

**Correct Answer:** B  
**Explanation:** Once a vertex is extracted, its shortest path distance is finalized.  
**Difficulty Level:** Easy

---

**Q7. Dijkstra's algorithm is essentially a greedy method because it:**

A. Tries all possible paths  
B. Picks the locally nearest vertex next  
C. Solves subproblems optimally  
D. Uses dynamic programming

**Correct Answer:** B  
**Explanation:** It greedily expands the frontier by selecting the current closest vertex.  
**Difficulty Level:** Easy

---

**Q8. If all edge weights are equal and positive, Dijkstra's reduces to:**

A. DFS  
B. BFS  
C. Kruskal's  
D. Bellman-Ford

**Correct Answer:** B  
**Explanation:** Equal weights imply shortest paths minimizing edge count; BFS suffices.  
**Difficulty Level:** Easy

---

**Q9. The number stored for each vertex typically represents:**

A. Number of incident edges  
B. Current shortest known distance from source  
C. Parent degree  
D. Heap index

**Correct Answer:** B  
**Explanation:** The `dist[]` array tracks the best known distances during relaxation.  
**Difficulty Level:** Easy

---

**Q10. Dijkstra's output includes:**

A. Only distances  
B. Only parent pointers  
C. Distances and a predecessor tree  
D. An MST

**Correct Answer:** C  
**Explanation:** By keeping predecessor for each vertex, we can reconstruct shortest paths.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Which change can break correctness of Dijkstra's algorithm?**

A. Using adjacency matrix  
B. Using a max-heap instead of min-heap  
C. Using list instead of heap  
D. Using an array for distances

**Correct Answer:** B  
**Explanation:** A max-heap changes selection order and violates the greedy invariant.  
**Difficulty Level:** Medium

---

**Q12. Dijkstra's algorithm processes a vertex u; for edge (u,v,w), relaxation does:**

A. `dist[v] = min(dist[v], dist[u] + w)`  
B. `dist[u] = min(dist[u], dist[v] + w)`  
C. `w = min(w, dist[u] + dist[v])`  
D. `parent[u] = v`

**Correct Answer:** A  
**Explanation:** Standard relaxation updates v's best known distance via u.  
**Difficulty Level:** Medium

---

**Q13. Early termination is valid when:**

A. The queue becomes empty  
B. All vertices are discovered  
C. The destination vertex is extracted from the queue  
D. After V-1 relaxations

**Correct Answer:** C  
**Explanation:** Once the target is settled, its distance is final; we can stop.  
**Difficulty Level:** Medium

---

**Q14. On a graph with non-negative weights, the order of extracted vertices is:**

A. Non-decreasing by final distances  
B. Non-increasing by degrees  
C. Arbitrary  
D. Sorted by incoming edges

**Correct Answer:** A  
**Explanation:** The algorithm picks the smallest tentative distance next, forming a non-decreasing sequence.  
**Difficulty Level:** Medium

---

**Q15. For dense graphs using an adjacency matrix, an implementation without heaps runs in:**

A. O(V²)  
B. O(E log V)  
C. O(E + V log V)  
D. O(V log V)

**Correct Answer:** A  
**Explanation:** Repeatedly selecting the minimum among V vertices costs O(V) per step for V steps.  
**Difficulty Level:** Medium

---

**Q16. If weights are positive but some are zero, Dijkstra's algorithm:**

A. Fails  
B. Remains correct  
C. Requires reweighting  
D. Needs BFS instead

**Correct Answer:** B  
**Explanation:** Zero weights are allowed; only negative weights break correctness.  
**Difficulty Level:** Medium

---

**Q17. Which variant supports decreasing a key efficiently?**

A. Binary heap  
B. Fibonacci heap  
C. Unsorted array  
D. Hash table

**Correct Answer:** B  
**Explanation:** Fibonacci heap supports amortized O(1) decrease-key, improving asymptotics.  
**Difficulty Level:** Medium

---

**Q18. Dijkstra with adjacency list and binary heap on a sparse graph (E≈V) runs in:**

A. O(V²)  
B. O(V log V)  
C. O(V log V + V) ≈ O(V log V)  
D. O(E²)

**Correct Answer:** C  
**Explanation:** With E≈V, O((V+E) log V) simplifies to O(V log V).  
**Difficulty Level:** Medium

---

**Q19. Which statement is false?**

A. Dijkstra can be used on undirected graphs  
B. Dijkstra can be adapted for dynamic graphs with careful updates  
C. Dijkstra works with negative weights if no negative cycles  
D. Dijkstra produces a shortest path tree

**Correct Answer:** C  
**Explanation:** Even without negative cycles, any negative edge invalidates Dijkstra's greedy property.  
**Difficulty Level:** Medium

---

**Q20. To handle graphs with negative edges (and no negative cycles), use:**

A. Kruskal's  
B. Prim's  
C. Bellman-Ford or Johnson's algorithm  
D. Floyd-Warshall only

**Correct Answer:** C  
**Explanation:** Bellman-Ford handles negatives for SSSP; Johnson's reweights to run Dijkstra on all-pairs.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Consider a graph with non-negative weights. If you decrease some edge weights, Dijkstra's correctness:**

A. Is unaffected  
B. May be violated mid-run; recomputation or dynamic update needed  
C. Improves runtime automatically  
D. Turns into MST

**Correct Answer:** B  
**Explanation:** Changing weights during execution breaks invariants; dynamic algorithms must restart or adjust.  
**Difficulty Level:** Hard

---

**Q22. Proof technique establishing correctness of Dijkstra's is typically based on:**

A. Exchange argument  
B. Cut property  
C. Loop invariant with induction on extracted vertices  
D. Potential method

**Correct Answer:** C  
**Explanation:** The invariant: when extracted, a vertex has its final shortest distance; proved inductively.  
**Difficulty Level:** Hard

---

**Q23. With integer non-negative weights bounded by C, a faster variant uses:**

A. Pairing heap  
B. Bucket-based priority queue (Dial's algorithm)  
C. Splay tree  
D. Skip list

**Correct Answer:** B  
**Explanation:** Buckets achieve O(E + V·C) which is efficient for small C.  
**Difficulty Level:** Hard

---

**Q24. The predecessor subgraph from Dijkstra is:**

A. Always an MST  
B. A shortest path tree rooted at the source  
C. A BFS tree  
D. A minimum cut

**Correct Answer:** B  
**Explanation:** Parent pointers form a directed tree containing shortest paths from the source.  
**Difficulty Level:** Hard

---

**Q25. A correct condition for relaxation to strictly improve `dist[v]` is:**

A. `dist[u] + w(u,v) < dist[v]`  
B. `dist[u] + w(u,v) ≤ dist[v]`  
C. `dist[u] < dist[v]`  
D. `w(u,v) < 0`

**Correct Answer:** A  
**Explanation:** Strictly smaller distance updates `dist[v]` and parent; non-strict may still keep existing parent.  
**Difficulty Level:** Hard

---

**Q26. For directed graphs, Dijkstra works if:**

A. All edges non-negative  
B. Graph is strongly connected  
C. Graph is acyclic  
D. Source has out-degree ≥ 1

**Correct Answer:** A  
**Explanation:** Edge weight constraint matters; connectivity/directivity does not restrict correctness by itself.  
**Difficulty Level:** Hard

---

**Q27. Using an unsorted array for the queue yields complexity:**

A. O(E + V)  
B. O(V² + E)  
C. O(E log V)  
D. O(V log V)

**Correct Answer:** B  
**Explanation:** Each extract-min is O(V); total O(V²) plus O(E) relaxations.  
**Difficulty Level:** Hard

---

**Q28. If you run Dijkstra from every vertex on a graph with non-negative weights, complexity with binary heap is approximately:**

A. O(VE)  
B. O(V·(E log V))  
C. O(E²)  
D. O(V²)

**Correct Answer:** B  
**Explanation:** Each run is O((V+E) log V); multiplied by V sources: O(VE log V) on sparse graphs.  
**Difficulty Level:** Hard

---

**Q29. In practice, which combination is often best for large sparse graphs?**

A. Adjacency list + binary heap  
B. Adjacency matrix + array  
C. Adjacency list + Fibonacci heap  
D. Adjacency matrix + Fibonacci heap

**Correct Answer:** A  
**Explanation:** Binary heaps are simpler and fast in practice; Fibonacci heaps have high constants.  
**Difficulty Level:** Hard

---

**Q30. Which is a common optimization when only the distance to a single target t is needed?**

A. Continue until queue empty  
B. Stop when `t` is extracted (settled)  
C. Skip relaxations to t  
D. Run Bellman-Ford instead

**Correct Answer:** B  
**Explanation:** Once t is settled, its shortest path is known, so early exit is correct.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 22 - Minimum Spanning Trees](Chapter_22_Minimum_Spanning_Trees.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 24 - Bellman-Ford](Chapter_24_Bellman_Ford_Algorithm.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
