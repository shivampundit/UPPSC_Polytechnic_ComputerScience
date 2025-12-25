# Chapter 12: Graphs

## 1. Chapter Objective
To understand graph theory fundamentals, graph representations, traversal algorithms, and applications in computer science and real-world problems.

## 2. Syllabus Coverage
* **Topic:** Graphs
* **Module:** 04 (Logic and Discrete Structures)

## 3. Conceptual Introduction
A graph is a non-linear data structure consisting of vertices (nodes) connected by edges. Unlike trees, graphs can have cycles and multiple paths between nodes.

* **The Big Picture:** Graphs model relationships and networks: social networks, transportation systems, computer networks, dependencies, and more. They're among the most versatile data structures.
* **Why Graphs Matter:** Path finding (GPS), network routing, social network analysis, task scheduling, compiler optimization—all use graph algorithms. Understanding graphs is essential for solving complex real-world problems.

## 4. Core Theory Explanation

### A. Graph Definitions

**Graph G = (V, E):**
- V: Set of vertices (nodes)
- E: Set of edges (connections)

**Types of Graphs:**

1. **Undirected Graph:** Edges have no direction (bidirectional)
   - Edge (u, v) = Edge (v, u)
   - Social friendship networks

2. **Directed Graph (Digraph):** Edges have direction
   - Edge (u, v) ≠ Edge (v, u)
   - Twitter followers, web page links

3. **Weighted Graph:** Edges have weights/costs
   - Road networks with distances
   - Network with bandwidth capacities

4. **Unweighted Graph:** All edges equal weight

**Special Graphs:**
- **Complete Graph Kₙ:** Every pair of vertices connected
- **Cycle Graph Cₙ:** Vertices form a cycle
- **Bipartite Graph:** Vertices dividable into two sets, edges only between sets
- **Tree:** Connected acyclic graph
- **DAG:** Directed Acyclic Graph

### B. Graph Terminology

| Term | Definition |
|:-----|:-----------|
| **Adjacent** | Vertices connected by edge |
| **Degree** | Number of edges incident to vertex |
| **In-degree** | Number of incoming edges (directed) |
| **Out-degree** | Number of outgoing edges (directed) |
| **Path** | Sequence of vertices connected by edges |
| **Simple Path** | Path with no repeated vertices |
| **Cycle** | Path that starts and ends at same vertex |
| **Connected** | Path exists between any two vertices |
| **Component** | Maximal connected subgraph |
| **Strongly Connected** | (Directed) Path exists in both directions between all pairs |

**Handshaking Lemma:** Sum of all degrees = 2|E| (each edge counted twice)

### C. Graph Representations

**1. Adjacency Matrix:**
- n×n matrix where A[i][j] = 1 if edge (i,j) exists, 0 otherwise
- Space: O(n²)
- Check edge: O(1)
- Find neighbors: O(n)
- Good for dense graphs

**Example:** Graph with edges {(1,2), (1,3), (2,3), (3,4)}
```
  1 2 3 4
1[0 1 1 0]
2[0 0 1 0]
3[0 0 0 1]
4[0 0 0 0]
```

**2. Adjacency List:**
- Array of lists, each list contains neighbors
- Space: O(|V| + |E|)
- Check edge: O(degree)
- Find neighbors: O(1)
- Good for sparse graphs

**Example:**
```
1 → [2, 3]
2 → [3]
3 → [4]
4 → []
```

**3. Edge List:**
- List of all edges
- Space: O(|E|)
- Check edge: O(|E|)

### D. Graph Traversals

**1. Breadth-First Search (BFS):**
- Visit nodes level by level
- Uses queue
- Finds shortest path in unweighted graph

**Algorithm:**
1. Start at source, mark visited
2. Add to queue
3. While queue not empty:
   - Dequeue vertex
   - Visit all unvisited neighbors
   - Mark neighbors visited and enqueue

**Applications:** Shortest path, level-order traversal, connected components

**2. Depth-First Search (DFS):**
- Explore as far as possible before backtracking
- Uses stack (or recursion)

**Algorithm:**
1. Start at source, mark visited
2. Recursively visit unvisited neighbors

**Applications:** Cycle detection, topological sorting, pathfinding

### E. Important Graph Algorithms

**1. Shortest Path:**
- **Dijkstra's Algorithm:** Single-source shortest path in weighted graph (no negative weights)
- **Bellman-Ford:** Handles negative weights
- **Floyd-Warshall:** All-pairs shortest paths

**2. Minimum Spanning Tree (MST):**
- **Prim's Algorithm:** Grows tree from single vertex
- **Kruskal's Algorithm:** Adds edges in order of increasing weight

**3. Topological Sort:**
- Linear ordering of vertices in DAG
- Applications: Task scheduling, course prerequisites

### F. Special Paths and Cycles

**Euler Path:** Path visiting every edge exactly once
- Exists if graph has 0 or 2 odd-degree vertices

**Euler Circuit:** Cycle visiting every edge exactly once
- Exists if all vertices have even degree

**Hamiltonian Path:** Path visiting every vertex exactly once

**Hamiltonian Cycle:** Cycle visiting every vertex exactly once

## 5. Table: Graph Comparison

| Type | Edges | Direction | Applications |
|:-----|:------|:----------|:-------------|
| **Undirected** | Bidirectional | No | Friendship, roads |
| **Directed** | One-way | Yes | Web links, dependencies |
| **Weighted** | Have costs | Maybe | Road distances, network bandwidth |
| **DAG** | Directed, no cycles | Yes | Task scheduling, version control |
| **Tree** | Connected, acyclic | No | Hierarchies, file systems |
| **Bipartite** | Two vertex sets | No | Job matching, assignments |

## 6. Solved Examples

**Example 1:** Find degree of each vertex in graph with edges: {(A,B), (A,C), (B,C), (B,D), (C,D)}

**Solution:**
- deg(A) = 2 (edges to B, C)
- deg(B) = 3 (edges to A, C, D)
- deg(C) = 3 (edges to A, B, D)
- deg(D) = 2 (edges to B, C)
- Sum = 10 = 2 × 5 edges ✓

**Example 2:** BFS traversal starting from vertex 0:
```
  0 - 1
  |   |
  2 - 3
```

**Solution:**
1. Visit 0, enqueue neighbors: [1, 2]
2. Visit 1, enqueue neighbors: [2, 3]
3. Visit 2 (already visited 0), enqueue 3 (already in queue)
4. Visit 3
BFS Order: 0, 1, 2, 3

**Example 3:** Can graph have Euler circuit?
Vertices: A(deg 2), B(deg 3), C(deg 3), D(deg 2)

**Solution:**
Euler circuit requires all even degrees.
B and C have odd degrees.
NO, cannot have Euler circuit. ✗
But has Euler path (start at odd-degree vertex).

## 7. Applications in Computer Science

1. **Social Networks:** Friend connections, influence propagation
2. **GPS/Maps:** Shortest path, route planning
3. **Computer Networks:** Routing, network topology
4. **Compilers:** Control flow graphs, dependency analysis
5. **Operating Systems:** Deadlock detection, resource allocation
6. **Web:** PageRank, web crawling
7. **AI:** State space search, game trees
8. **Databases:** Query optimization, join operations
9. **Bioinformatics:** Protein interaction networks

## 8. Exam-Oriented Highlights

* **V. Imp:** Sum of degrees = 2 × number of edges (Handshaking Lemma)
* **V. Imp:** BFS finds shortest path in unweighted graph
* **V. Imp:** DFS used for cycle detection and topological sort
* **V. Imp:** Euler circuit exists ⟺ all vertices have even degree
* **V. Imp:** Tree with n vertices has n-1 edges
* **Q:** Maximum edges in undirected graph with n vertices?
  **A:** n(n-1)/2
* **Q:** When does Euler path exist?
  **A:** When graph has exactly 0 or 2 odd-degree vertices

## 9. Key Takeaways

1. ✅ Graph G = (V, E) consists of vertices and edges
2. ✅ Can be directed or undirected, weighted or unweighted
3. ✅ Two main representations: adjacency matrix and adjacency list
4. ✅ BFS: level-by-level, uses queue, finds shortest path
5. ✅ DFS: depth-first, uses stack/recursion, detects cycles
6. ✅ Euler circuit requires all even-degree vertices
7. ✅ Graphs model networks, relationships, and dependencies

## 10. Summary

Graphs are versatile data structures representing relationships between objects. Understanding graph types, representations, and traversal algorithms (BFS, DFS) is fundamental to solving network problems. Graph algorithms enable GPS navigation, social network analysis, compiler optimization, and countless other applications across computer science.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 11: Trees](Chapter_11_Trees.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 13: Combinatorics ➡️](Chapter_13_Combinatorics.md)

</div>
