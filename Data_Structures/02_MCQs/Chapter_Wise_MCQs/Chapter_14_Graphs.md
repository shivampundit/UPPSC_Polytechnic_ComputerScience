# Chapter 14: Graphs - MCQs

## Level 1: Basic / Conceptual

**Q1. A graph consists of:**
A. Nodes only B. Edges only C. Vertices and Edges D. Trees
**Correct Answer:** C **Explanation:** A graph G = (V, E) consists of a set of vertices V and a set of edges E connecting pairs of vertices. **Difficulty Level:** Easy

---

**Q2. In a directed graph, edges have:**
A. No direction B. Direction C. Weight only D. Color
**Correct Answer:** B **Explanation:** Directed graph (digraph) has edges with direction, shown as arrows. Edge (u,v) goes from u to v, different from (v,u). **Difficulty Level:** Easy

---

**Q3. The degree of a vertex is:**
A. Number of edges B. Number of incident edges C. Weight D. Color
**Correct Answer:** B **Explanation:** Degree of vertex = number of edges incident to it. In undirected graph, each edge contributes 1 to degree of both endpoints. **Difficulty Level:** Easy

---

**Q4. A path in a graph is:**
A. Any edge B. Sequence of vertices connected by edges C. A vertex D. A cycle
**Correct Answer:** B **Explanation:** Path is a sequence of vertices where each consecutive pair is connected by an edge. Path length = number of edges in path. **Difficulty Level:** Easy

---

**Q5. A graph with no cycles is called:**
A. Complete graph B. Acyclic graph C. Connected graph D. Weighted graph
**Correct Answer:** B **Explanation:** Acyclic graph has no cycles (paths that start and end at same vertex). Trees are connected acyclic graphs. **Difficulty Level:** Easy

---

**Q6. Graph representation using matrix has space complexity:**
A. O(V) B. O(E) C. O(V²) D. O(V+E)
**Correct Answer:** C **Explanation:** Adjacency matrix uses V×V 2D array to store graph, where V is number of vertices. Space: O(V²) regardless of number of edges. **Difficulty Level:** Easy

---

**Q7. Graph representation using adjacency list has space complexity:**
A. O(V) B. O(E) C. O(V²) D. O(V+E)
**Correct Answer:** D **Explanation:** Adjacency list stores vertices (O(V)) and edges for each vertex (O(E) total). Total space: O(V+E), more efficient for sparse graphs. **Difficulty Level:** Easy

---

**Q8. BFS traversal uses which data structure?**
A. Stack B. Queue C. Heap D. Tree
**Correct Answer:** B **Explanation:** BFS uses queue to explore vertices level by level. Enqueue start vertex, then repeatedly: dequeue, visit, enqueue neighbors. **Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q9. In an undirected graph with V vertices, maximum number of edges is:**
A. V B. V² C. V(V-1)/2 D. V(V-1)
**Correct Answer:** C **Explanation:** Each pair of vertices can have at most 1 edge. Number of pairs = C(V,2) = V(V-1)/2. **Difficulty Level:** Medium

---

**Q10. DFS traversal uses which data structure?**
A. Queue B. Stack C. Heap D. Array only
**Correct Answer:** B **Explanation:** DFS uses stack (explicit or implicit via recursion) to explore as deep as possible before backtracking. **Difficulty Level:** Medium

---

**Q11. Time complexity of BFS/DFS with adjacency list:**
A. O(V) B. O(E) C. O(V+E) D. O(V²)
**Correct Answer:** C **Explanation:** BFS/DFS visits each vertex once (O(V)) and explores each edge once (O(E)). Total: O(V+E). **Difficulty Level:** Medium

---

**Q12. Dijkstra's algorithm finds:**
A. MST B. Shortest path from single source C. All pairs shortest paths D. Cycles
**Correct Answer:** B **Explanation:** Dijkstra finds shortest paths from single source to all other vertices in weighted graph with non-negative edge weights. **Difficulty Level:** Medium

---

**Q13. A connected graph with V vertices must have at least how many edges?**
A. V B. V-1 C. V+1 D. V²
**Correct Answer:** B **Explanation:** Connected graph with V vertices needs minimum V-1 edges (forms a tree). Fewer edges = disconnected components. **Difficulty Level:** Medium

---

**Q14. Topological sorting is possible only for:**
A. Any graph B. Directed Acyclic Graph (DAG) C. Undirected graph D. Cyclic graph
**Correct Answer:** B **Explanation:** Topological sort orders vertices such that for every edge (u,v), u comes before v. Only possible in DAGs (no cycles). **Difficulty Level:** Medium

---

**Q15. Kruskal's algorithm is used for:**
A. Shortest path B. Minimum Spanning Tree C. Graph coloring D. Cycle detection
**Correct Answer:** B **Explanation:** Kruskal's algorithm finds MST by sorting edges by weight and greedily adding edges that don't create cycles. Uses Union-Find. **Difficulty Level:** Medium

---

**Q16. Prim's algorithm time complexity with binary heap:**
A. O(V²) B. O(E log V) C. O(V log V) D. O(E)
**Correct Answer:** B **Explanation:** Prim's with binary heap: each edge considered once with decrease-key operation. Total: O(E log V). **Difficulty Level:** Medium

---

**Q17. For detecting cycle in undirected graph:**
A. Use BFS/DFS B. Use sorting C. Impossible D. Use heap
**Correct Answer:** A **Explanation:** DFS can detect cycles: if back edge found (edge to visited ancestor, not parent), cycle exists. Time: O(V+E). **Difficulty Level:** Medium

---

## Level 3: Advanced / Complex

**Q18. Bellman-Ford algorithm can handle:**
A. Only positive weights B. Negative weights C. No weights D. Infinite weights
**Correct Answer:** B **Explanation:** Bellman-Ford handles negative edge weights (unlike Dijkstra) and can detect negative cycles. Time: O(VE). **Difficulty Level:** Hard

---

**Q19. Floyd-Warshall algorithm solves:**
A. Single source shortest path B. All pairs shortest paths C. MST D. Topological sort
**Correct Answer:** B **Explanation:** Floyd-Warshall finds shortest paths between all pairs of vertices using dynamic programming. Time: O(V³). **Difficulty Level:** Hard

---

**Q20. Time complexity of Dijkstra with Fibonacci heap:**
A. O(V²) B. O(E + V log V) C. O(V log V) D. O(E log V)
**Correct Answer:** B **Explanation:** With Fibonacci heap, decrease-key is O(1) amortized. Total: O(E) for edges + O(V log V) for extract-min = O(E + V log V). **Difficulty Level:** Hard

---

**Q21. A bipartite graph can be colored using:**
A. 1 color B. 2 colors C. 3 colors D. V colors
**Correct Answer:** B **Explanation:** Bipartite graph has vertices in two sets where edges only go between sets. Can be 2-colored. Check using BFS/DFS. **Difficulty Level:** Hard

---

**Q22. Strongly connected components can be found using:**
A. BFS only B. Kosaraju's or Tarjan's algorithm C. Prim's D. Kruskal's
**Correct Answer:** B **Explanation:** Kosaraju: two DFS passes. Tarjan: single DFS with low-link values. Both find strongly connected components in O(V+E). **Difficulty Level:** Hard

---

**Q23. Graph coloring with minimum colors is:**
A. P problem B. NP-Complete problem C. Always solvable in O(V) D. Trivial
**Correct Answer:** B **Explanation:** Finding chromatic number (minimum colors to color graph) is NP-Complete. Greedy gives upper bound but not always optimal. **Difficulty Level:** Hard

---

**Q24. Hamiltonian path problem is:**
A. P problem B. NP-Complete C. Solvable in O(V) D. Same as Euler path
**Correct Answer:** B **Explanation:** Finding Hamiltonian path (visits each vertex exactly once) is NP-Complete. No known polynomial algorithm. **Difficulty Level:** Hard

---

**Q25. Articulation point (cut vertex) is:**
A. Any vertex B. Vertex whose removal increases connected components C. First vertex D. Last vertex
**Correct Answer:** B **Explanation:** Articulation point: removing it disconnects the graph. Find using DFS with discovery/low times. Critical for network reliability. **Difficulty Level:** Hard

---

**Q26. Euler path exists if:**
A. All vertices have even degree B. Exactly 0 or 2 vertices have odd degree C. All odd degree D. No edges
**Correct Answer:** B **Explanation:** Euler path (visits each edge exactly once) exists iff graph has 0 or 2 odd-degree vertices. 0 odd = Euler circuit. **Difficulty Level:** Hard

---

**Q27. A*  search algorithm uses:**
A. Only g(n) B. Only h(n) C. f(n) = g(n) + h(n) D. Random selection
**Correct Answer:** C **Explanation:** A* uses f(n) = g(n) + h(n) where g = cost from start, h = heuristic to goal. With admissible heuristic, finds optimal path. **Difficulty Level:** Hard

---

**Q28. The maximum flow problem can be solved using:**
A. DFS only B. Ford-Fulkerson method C. Prim's algorithm D. Topological sort
**Correct Answer:** B **Explanation:** Ford-Fulkerson (with BFS = Edmonds-Karp) finds maximum flow in network. Time: O(VE²) for Edmonds-Karp. **Difficulty Level:** Hard

---

**Q29. Graph isomorphism problem:**
A. Known to be in P B. Known to be NP-Complete C. In NP but unknown if P or NP-Complete D. Not in NP
**Correct Answer:** C **Explanation:** Graph isomorphism (determining if two graphs are structurally identical) is in NP, but not known to be P or NP-Complete. Intermediate complexity. **Difficulty Level:** Hard

---

**Q30. Bridge in a graph is:**
A. Any edge B. Edge whose removal increases connected components C. First edge D. Cycle
**Correct Answer:** B **Explanation:** Bridge is an edge whose removal disconnects the graph. Find using DFS similar to articulation points. Important for network reliability. **Difficulty Level:** Hard

---

## 📚 Navigation
<div align="center">
[⬅️ Previous](Chapter_13_Searching_and_Sorting.md) | [🏠 TOC](../../README.md) | [Next ➡️](Chapter_15_Trees.md)
</div>
