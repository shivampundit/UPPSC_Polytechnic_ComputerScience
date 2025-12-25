# Chapter 22: Minimum Spanning Trees - MCQs

## Level 1: Basic / Conceptual

**Q1. What is a Minimum Spanning Tree (MST)?**

A. A tree containing shortest paths from a source to all vertices  
B. A spanning tree with the maximum total edge weight  
C. A spanning tree with the minimum total edge weight  
D. A subgraph with the fewest edges

**Correct Answer:** C  
**Explanation:** An MST is a spanning tree of a connected, weighted graph with the minimum possible total edge weight.  
**Difficulty Level:** Easy

---

**Q2. How many edges does any spanning tree of a connected graph with V vertices have?**

A. V  
B. V-1  
C. V+1  
D. Depends on E

**Correct Answer:** B  
**Explanation:** Any tree with V vertices has exactly V-1 edges by definition.  
**Difficulty Level:** Easy

---

**Q3. Which statement about MSTs is true?**

A. MST is unique for every graph  
B. MST does not exist for graphs with cycles  
C. MST may not be unique if multiple edges share the same weight  
D. MST always contains the shortest path between every pair of vertices

**Correct Answer:** C  
**Explanation:** If edge weights are not distinct, multiple MSTs can exist with the same total weight.  
**Difficulty Level:** Easy

---

**Q4. Which of the following is NOT an MST algorithm?**

A. Prim's  
B. Kruskal's  
C. Borůvka's  
D. Bellman-Ford

**Correct Answer:** D  
**Explanation:** Bellman-Ford is for single-source shortest paths, not MST.  
**Difficulty Level:** Easy

---

**Q5. The cut property states that the lightest edge crossing any cut is:**

A. Never in an MST  
B. Always in some MST  
C. Always in every MST  
D. Only in Kruskal's MST

**Correct Answer:** B  
**Explanation:** The cut property guarantees that a minimum-weight crossing edge is part of some MST.  
**Difficulty Level:** Easy

---

**Q6. The cycle property states that in any cycle, the heaviest edge is:**

A. In every MST  
B. Not in any MST  
C. In exactly one MST  
D. Always safe to include first

**Correct Answer:** B  
**Explanation:** The heaviest edge in a cycle can be removed to reduce total weight while maintaining connectivity.  
**Difficulty Level:** Easy

---

**Q7. Time complexity of Kruskal's algorithm using Union-Find with path compression and union by rank (E edges, V vertices):**

A. O(V²)  
B. O(E log E) + O(E α(V)) ≈ O(E log V)  
C. O(E + V)  
D. O(E log V + V²)

**Correct Answer:** B  
**Explanation:** Sorting edges costs O(E log E); Union-Find operations add near-linear overhead O(E α(V)).  
**Difficulty Level:** Easy

---

**Q8. Using a binary heap, Prim's algorithm on an adjacency list runs in:**

A. O(E)  
B. O(V log V)  
C. O((V+E) log V)  
D. O(E log E)

**Correct Answer:** C  
**Explanation:** Each decrease-key/extract-min operation is log V; edges are processed once.  
**Difficulty Level:** Easy

---

**Q9. Using a Fibonacci heap, Prim's runs in:**

A. O(E + V log V)  
B. O(E log V)  
C. O(E log E)  
D. O(V²)

**Correct Answer:** A  
**Explanation:** Decrease-key is amortized O(1), extract-min O(log V), yielding O(E + V log V).  
**Difficulty Level:** Easy

---

**Q10. Prim's algorithm is best suited for:**

A. Dense graphs  
B. Sparse graphs with few edges  
C. Directed acyclic graphs only  
D. Trees only

**Correct Answer:** A  
**Explanation:** With Fibonacci heap, Prim's is efficient on dense graphs; Kruskal's suits sparse edge-list inputs.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. In Kruskal's algorithm, which edges are considered first?**

A. The edges with highest weight  
B. The edges with lowest weight  
C. Edges incident on a fixed start vertex  
D. Edges chosen arbitrarily

**Correct Answer:** B  
**Explanation:** Kruskal's sorts edges by non-decreasing weight and adds safe edges avoiding cycles.  
**Difficulty Level:** Medium

---

**Q12. Which data structure is essential to efficiently detect cycles in Kruskal's?**

A. Segment Tree  
B. Union-Find (Disjoint Set Union)  
C. Binary Indexed Tree  
D. Deque

**Correct Answer:** B  
**Explanation:** Union-Find supports component queries and unions in near-constant amortized time.  
**Difficulty Level:** Medium

---

**Q13. For a connected graph G=(V,E), the number of different MSTs can be greater than 1 when:**

A. There are cycles  
B. There are multiple edges with equal weights  
C. The graph is a tree  
D. The graph is directed

**Correct Answer:** B  
**Explanation:** Ties in edge weights can lead to multiple MSTs with the same total weight.  
**Difficulty Level:** Medium

---

**Q14. Consider a connected graph with all distinct edge weights. Which is true?**

A. MST is not guaranteed to be unique  
B. Exactly two MSTs exist  
C. MST is unique  
D. Kruskal's and Prim's may differ in total weight

**Correct Answer:** C  
**Explanation:** With distinct weights, cut/cycle properties ensure a unique MST.  
**Difficulty Level:** Medium

---

**Q15. The output of Prim's and Kruskal's on the same graph:**

A. Always the same set of edges and same total weight  
B. May be different edges but same total weight  
C. Always different edges and different weight  
D. Same edges if and only if graph is complete

**Correct Answer:** B  
**Explanation:** Different safe-edge choices can yield different MSTs with identical minimal weight.  
**Difficulty Level:** Medium

---

**Q16. In Prim's algorithm, the key value of a vertex represents:**

A. Its degree  
B. The current best-known edge weight to add it to the tree  
C. The number of edges processed  
D. The sum of incident edge weights

**Correct Answer:** B  
**Explanation:** The key is the minimum edge weight connecting the vertex to the growing MST.  
**Difficulty Level:** Medium

---

**Q17. Using an adjacency matrix and no heap, Prim's runs in:**

A. O(V²)  
B. O(E log V)  
C. O(E + V log V)  
D. O(V log V)

**Correct Answer:** A  
**Explanation:** Selecting the minimum key among V vertices each step costs O(V), repeated V times.  
**Difficulty Level:** Medium

---

**Q18. Which scenario best favors Kruskal's over Prim's?**

A. Dense graphs with adjacency matrix  
B. Sparse graphs with edge list readily available  
C. Graphs with negative edges  
D. Trees as input

**Correct Answer:** B  
**Explanation:** Sorting a small number of edges and simple Union-Find make Kruskal's efficient for sparse graphs.  
**Difficulty Level:** Medium

---

**Q19. If an edge e is the unique lightest edge crossing some cut, then:**

A. e must be in every MST  
B. e is never in an MST  
C. e may or may not be in an MST  
D. e is in exactly one MST

**Correct Answer:** A  
**Explanation:** Unique lightest crossing edges are forced into all MSTs by the cut property.  
**Difficulty Level:** Medium

---

**Q20. A graph has V vertices and V-1 edges and is connected. What is its MST weight relative to itself?**

A. Greater than any spanning tree  
B. Equal to the sum of all edges (unique tree)  
C. Less than the sum of all edges  
D. Undefined

**Correct Answer:** B  
**Explanation:** The graph is already a tree; it is the only spanning tree and hence the MST.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Suppose you increase all edge weights by a constant c>0. How does the MST change?**

A. The set of MST edges may change  
B. The set of MST edges remains the same  
C. The MST weight remains unchanged  
D. Kruskal's fails

**Correct Answer:** B  
**Explanation:** Adding a constant to all edges preserves relative ordering; greedy choices remain unchanged.  
**Difficulty Level:** Hard

---

**Q22. Multiply all edge weights by a positive constant k>0. What happens?**

A. MST edges may change  
B. MST edges remain the same; total weight scales by k  
C. MST becomes shortest path tree  
D. MST disappears

**Correct Answer:** B  
**Explanation:** Scaling preserves ordering; selected edges remain identical; total cost scales by k.  
**Difficulty Level:** Hard

---

**Q23. Consider an undirected connected graph G and any of its MSTs T. For any non-tree edge e=(u,v), adding e to T creates a unique cycle. Which edge can be removed to still have an MST?**

A. Any edge on the cycle  
B. The lightest edge on the cycle  
C. The heaviest edge on the cycle  
D. The edge adjacent to u

**Correct Answer:** C  
**Explanation:** By the cycle property, removing the heaviest edge retains minimality and connectivity.  
**Difficulty Level:** Hard

---

**Q24. For a connected graph with possibly negative edges (no negative cycles needed), MST algorithms:**

A. Fail due to negative edges  
B. Require edges to be non-negative  
C. Still work without modification  
D. Require reweighting like Johnson's

**Correct Answer:** C  
**Explanation:** MST uses only relative comparisons; negative weights are allowed as long as the graph is connected and undirected.  
**Difficulty Level:** Hard

---

**Q25. Which statement is true about shortest path trees (SPT) vs MST?**

A. SPT and MST are always identical  
B. MST minimizes sum of distances from a source  
C. SPT depends on source; MST does not  
D. SPT exists only if all edges are equal

**Correct Answer:** C  
**Explanation:** SPTs depend on chosen source and edge weights; MST is source-agnostic and minimizes total edge sum.  
**Difficulty Level:** Hard

---

**Q26. You run Kruskal's but mistakenly skip Union-Find and just avoid adding edges that cause cycles detected by DFS each time. Complexity becomes approximately:**

A. O(E log E + E)  
B. O(E log E + V(E+V))  
C. O(E + V log V)  
D. O(V²)

**Correct Answer:** B  
**Explanation:** Each cycle check via DFS is O(E+V) in worst case, repeated O(E) times after sorting.  
**Difficulty Level:** Hard

---

**Q27. In Prim's, if you break ties arbitrarily among equal-weight edges, the algorithm:**

A. May become incorrect  
B. Remains correct but may return a different MST  
C. Becomes O(V³)  
D. Requires Union-Find

**Correct Answer:** B  
**Explanation:** Greedy choice remains safe; different tie-breaking yields possibly different but optimal MSTs.  
**Difficulty Level:** Hard

---

**Q28. A connected graph has two distinct MSTs. Which must be true?**

A. There exists at least one cycle with two or more edges of equal weight  
B. Graph must be bipartite  
C. Graph must be planar  
D. Graph has bridges only

**Correct Answer:** A  
**Explanation:** Multiple MSTs imply some cycles allow exchanging equal-weight edges without changing total weight.  
**Difficulty Level:** Hard

---

**Q29. Let T be an MST. Replacing an edge e∈T with a non-tree edge f of strictly lower weight that connects the two components after removing e will:**

A. Always increase total weight  
B. Maintain minimality and produce another MST  
C. Create a cycle and is invalid  
D. Disconnect the graph

**Correct Answer:** B  
**Explanation:** If f reconnects the two components with lower weight, the new tree is lighter, contradicting minimality unless e was not minimal; this swap can only reduce or preserve weight, producing another MST if equal.  
**Difficulty Level:** Hard

---

**Q30. For a graph with E≫V, the asymptotically best implementation among the following for MST is:**

A. Prim's with adjacency matrix  
B. Prim's with Fibonacci heap and adjacency list  
C. Kruskal's with naive cycle check  
D. Kruskal's with Union-Find and no sorting

**Correct Answer:** B  
**Explanation:** For dense graphs, Prim's with Fibonacci heap achieves O(E + V log V) which is optimal among listed options.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 21 - Knapsack (Greedy)](Chapter_21_Knapsack_Problem_Greedy.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 23 - Dijkstra's Algorithm](Chapter_23_Dijkstras_Algorithm.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
