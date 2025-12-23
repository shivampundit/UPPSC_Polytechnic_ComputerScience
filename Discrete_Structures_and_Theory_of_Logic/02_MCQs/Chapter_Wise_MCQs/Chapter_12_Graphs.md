# Chapter 12: Graphs - MCQs

## Level 1: Basic / Conceptual

**Q1. A graph G = (V, E) consists of:**

A. Only vertices  
B. Only edges  
C. A set of vertices V and a set of edges E  
D. A tree structure

**Correct Answer:** C  
**Explanation:**  
A graph G consists of a set V of vertices (nodes) and a set E of edges connecting pairs of vertices. It's the fundamental structure in graph theory.  
**Difficulty Level:** Easy

---

**Q2. In an undirected graph, an edge (u, v) means:**

A. There's a directed edge from u to v  
B. There's a connection between u and v in both directions  
C. u < v  
D. There's no connection

**Correct Answer:** B  
**Explanation:**  
In an undirected graph, edges have no direction. Edge (u, v) is the same as (v, u), representing a bidirectional connection.  
**Difficulty Level:** Easy

---

**Q3. The degree of a vertex v in an undirected graph is:**

A. The number of vertices  
B. The number of edges  
C. The number of edges incident to v  
D. Always even

**Correct Answer:** C  
**Explanation:**  
The degree deg(v) of a vertex is the number of edges connected to it. Self-loops contribute 2 to the degree.  
**Difficulty Level:** Easy

---

**Q4. In a directed graph, the out-degree of vertex v is:**

A. Number of edges coming into v  
B. Number of edges going out from v  
C. Total edges in the graph  
D. Always 0

**Correct Answer:** B  
**Explanation:**  
Out-degree is the number of edges leaving vertex v. In-degree is the number of edges entering v. deg⁺(v) + deg⁻(v) gives total degree for directed graphs.  
**Difficulty Level:** Easy

---

**Q5. The Handshaking Lemma states that the sum of all degrees in a graph equals:**

A. |V|  
B. 2|E|  
C. |E|  
D. |V| + |E|

**Correct Answer:** B  
**Explanation:**  
Handshaking Lemma: Σ deg(v) = 2|E|. Each edge contributes 2 to the total degree sum (once for each endpoint). Corollary: the number of odd-degree vertices is even.  
**Difficulty Level:** Easy

---

**Q6. A path in a graph is:**

A. A sequence of vertices where consecutive vertices are connected by edges  
B. A cycle  
C. A single vertex  
D. A tree

**Correct Answer:** A  
**Explanation:**  
A path is a sequence of vertices v₁, v₂, ..., vₙ where each consecutive pair (vᵢ, vᵢ₊₁) is connected by an edge. No vertex is repeated in a simple path.  
**Difficulty Level:** Easy

---

**Q7. A cycle in a graph is:**

A. A path where all vertices are distinct  
B. A path that starts and ends at the same vertex  
C. A tree  
D. An edge

**Correct Answer:** B  
**Explanation:**  
A cycle is a path that begins and ends at the same vertex, with at least one edge, and no other vertex repeated (except the start/end vertex).  
**Difficulty Level:** Easy

---

**Q8. A connected graph is one where:**

A. All vertices have the same degree  
B. There exists a path between every pair of vertices  
C. There are no edges  
D. It's a tree

**Correct Answer:** B  
**Explanation:**  
A graph is connected if there's at least one path between every pair of vertices. An undirected graph that isn't connected consists of multiple connected components.  
**Difficulty Level:** Easy

---

**Q9. A complete graph Kₙ with n vertices has:**

A. n edges  
B. n(n-1)/2 edges  
C. n² edges  
D. n-1 edges

**Correct Answer:** B  
**Explanation:**  
A complete graph has an edge between every pair of vertices. With n vertices, there are C(n,2) = n(n-1)/2 edges. Every vertex has degree n-1.  
**Difficulty Level:** Easy

---

**Q10. A bipartite graph is one where:**

A. Vertices can be divided into two disjoint sets with all edges between the sets  
B. All vertices have degree 2  
C. It's a tree  
D. It has no edges

**Correct Answer:** A  
**Explanation:**  
A bipartite graph's vertices can be partitioned into two sets such that every edge connects a vertex from one set to the other. No edges within either set.  
**Difficulty Level:** Easy

---

**Q11. An Eulerian path is:**

A. Any path in a graph  
B. A path that visits every vertex exactly once  
C. A path that visits every edge exactly once  
D. A path that visits every vertex at least twice

**Correct Answer:** C  
**Explanation:**  
An Eulerian path traverses every edge of the graph exactly once. An Eulerian circuit is an Eulerian path that starts and ends at the same vertex.  
**Difficulty Level:** Easy

---

**Q12. A Hamiltonian path is:**

A. A path that visits every edge exactly once  
B. A path that visits every vertex exactly once  
C. Any cycle  
D. A path of length 1

**Correct Answer:** B  
**Explanation:**  
A Hamiltonian path visits every vertex exactly once. A Hamiltonian cycle is a Hamiltonian path that returns to the starting vertex. NP-complete to determine existence.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q13. A graph with 6 vertices and 12 edges. What's the average degree?**

A. 2  
B. 3  
C. 4  
D. 6

**Correct Answer:** C  
**Explanation:**  
By Handshaking Lemma: Σ deg(v) = 2|E| = 2(12) = 24. Average degree = 24/6 = 4.  
**Difficulty Level:** Medium

---

**Q14. For a connected graph with n vertices to have an Eulerian circuit, all vertices must have:**

A. Odd degree  
B. Even degree  
C. Degree 2  
D. Degree n-1

**Correct Answer:** B  
**Explanation:**  
Euler's Theorem: A connected graph has an Eulerian circuit if and only if every vertex has even degree. For an Eulerian path (not circuit), exactly two vertices have odd degree.  
**Difficulty Level:** Medium

---

**Q15. The chromatic number χ(G) of a graph is:**

A. Number of vertices  
B. Number of edges  
C. Minimum number of colors needed to color vertices so no adjacent vertices share a color  
D. Maximum degree

**Correct Answer:** C  
**Explanation:**  
The chromatic number χ(G) is the smallest number of colors needed to properly color the graph's vertices (no two adjacent vertices have the same color).  
**Difficulty Level:** Medium

---

**Q16. The chromatic number of a complete graph Kₙ is:**

A. 2  
B. n-1  
C. n  
D. 1

**Correct Answer:** C  
**Explanation:**  
In Kₙ, every vertex is adjacent to every other vertex, so each vertex needs a unique color. χ(Kₙ) = n.  
**Difficulty Level:** Medium

---

**Q17. A graph is bipartite if and only if:**

A. It contains no cycles  
B. It contains no odd-length cycles  
C. All vertices have even degree  
D. It's a tree

**Correct Answer:** B  
**Explanation:**  
A graph is bipartite if and only if it contains no cycles of odd length. This is equivalent to being 2-colorable (χ(G) ≤ 2).  
**Difficulty Level:** Medium

---

**Q18. The complement of graph G, denoted Ḡ, has:**

A. The same edges as G  
B. An edge between u and v if and only if (u,v) is NOT in G  
C. No edges  
D. All possible edges

**Correct Answer:** B  
**Explanation:**  
The complement Ḡ has the same vertices as G but contains exactly those edges that are NOT in G. If G ∪ Ḡ = Kₙ.  
**Difficulty Level:** Medium

---

**Q19. Depth-First Search (DFS) explores a graph by:**

A. Visiting all neighbors before going deeper  
B. Going as deep as possible before backtracking  
C. Random traversal  
D. Only visiting adjacent vertices

**Correct Answer:** B  
**Explanation:**  
DFS explores by going as deep as possible along each branch before backtracking. Uses a stack (or recursion). Useful for detecting cycles, topological sorting.  
**Difficulty Level:** Medium

---

**Q20. Breadth-First Search (BFS) explores a graph by:**

A. Going as deep as possible first  
B. Visiting all neighbors at current level before going deeper  
C. Random order  
D. Visiting only leaves

**Correct Answer:** B  
**Explanation:**  
BFS explores level by level, visiting all vertices at distance k before any at distance k+1. Uses a queue. Finds shortest paths in unweighted graphs.  
**Difficulty Level:** Medium

---

**Q21. A planar graph is one that:**

A. Has no cycles  
B. Can be drawn on a plane without edge crossings  
C. Is always a tree  
D. Has no vertices

**Correct Answer:** B  
**Explanation:**  
A graph is planar if it can be drawn on a plane (or sphere) so that no edges cross except at vertices. K₅ and K₃,₃ are not planar.  
**Difficulty Level:** Medium

---

**Q22. Euler's formula for connected planar graphs states:**

A. V - E + F = 1  
B. V - E + F = 2  
C. V + E + F = 0  
D. V = E + F

**Correct Answer:** B  
**Explanation:**  
Euler's formula: V - E + F = 2, where V = vertices, E = edges, F = faces (including the outer infinite face). A fundamental result in graph theory.  
**Difficulty Level:** Medium

---

**Q23. Dijkstra's algorithm finds:**

A. Euler circuit  
B. Hamiltonian path  
C. Shortest paths from a source vertex in weighted graphs  
D. Maximum flow

**Correct Answer:** C  
**Explanation:**  
Dijkstra's algorithm finds shortest paths from a source vertex to all other vertices in a weighted graph with non-negative weights. Uses a priority queue.  
**Difficulty Level:** Medium

---

**Q24. A directed acyclic graph (DAG) is:**

A. A directed graph with cycles  
B. A directed graph with no cycles  
C. Always a tree  
D. An undirected graph

**Correct Answer:** B  
**Explanation:**  
A DAG is a directed graph with no directed cycles. Used in scheduling, dependency resolution, shortest paths, and topological sorting.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q25. Statement I: Every tree is a planar graph.**  
**Statement II: K₅ (complete graph on 5 vertices) is planar.**

A. Only Statement I is correct  
B. Only Statement II is correct  
C. Both statements are correct  
D. Neither statement is correct

**Correct Answer:** A  
**Explanation:**  
Statement I is correct: trees can be drawn without crossings. Statement II is false: K₅ is one of the two minimal non-planar graphs (Kuratowski's theorem).  
**Difficulty Level:** Hard

---

**Q26. The Four Color Theorem states that:**

A. Every graph can be colored with 4 colors  
B. Every planar graph can be colored with at most 4 colors  
C. Every graph needs at least 4 colors  
D. Only complete graphs need 4 colors

**Correct Answer:** B  
**Explanation:**  
The Four Color Theorem: The chromatic number of any planar graph is at most 4. Proved in 1976 using computer verification (first major theorem proved this way).  
**Difficulty Level:** Hard

---

**Q27. For a planar graph with V ≥ 3 vertices, the maximum number of edges E satisfies:**

A. E ≤ V  
B. E ≤ 2V  
C. E ≤ 3V - 6  
D. E ≤ V²

**Correct Answer:** C  
**Explanation:**  
For planar graphs with V ≥ 3: E ≤ 3V - 6. This inequality is used to prove non-planarity (e.g., K₅ has E = 10 but 3(5) - 6 = 9).  
**Difficulty Level:** Hard

---

**Q28. The Graph Isomorphism problem asks:**

A. If two graphs have the same number of vertices  
B. If two graphs are structurally identical (same connectivity)  
C. If a graph is planar  
D. If a graph has a Hamiltonian cycle

**Correct Answer:** B  
**Explanation:**  
Two graphs are isomorphic if there's a bijection between vertices preserving adjacency. Testing isomorphism is in NP but not known to be NP-complete or in P.  
**Difficulty Level:** Hard

---

**Q29. Kuratowski's Theorem states a graph is planar if and only if:**

A. It has no cycles  
B. It contains no subdivision of K₅ or K₃,₃  
C. It's a tree  
D. It has at most 4 vertices

**Correct Answer:** B  
**Explanation:**  
Kuratowski's Theorem: A graph is planar if and only if it contains no subgraph that is a subdivision of K₅ or K₃,₃. These are the two minimal non-planar graphs.  
**Difficulty Level:** Hard

---

**Q30. The Traveling Salesman Problem (TSP) asks for:**

A. An Eulerian circuit  
B. The shortest Hamiltonian cycle  
C. A spanning tree  
D. Graph coloring

**Correct Answer:** B  
**Explanation:**  
TSP seeks the shortest Hamiltonian cycle in a weighted complete graph (visiting all vertices once and returning to start with minimum total weight). NP-hard optimization problem.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 11 MCQs](Chapter_11_Trees.md) | [🏠 MCQs Home](../README.md) | [Next: Chapter 13 MCQs ➡️](Chapter_13_Combinatorics.md)

</div>
