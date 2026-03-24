# Chapter 14: Graphs

## 1. Introduction

A **graph** G = (V, E) is a non-linear data structure consisting of a set of **vertices** V and **edges** E that model pairwise relationships. Unlike trees, graphs can have cycles, multiple paths, and complex connectivity patterns.

**Handshaking Lemma:** In any undirected graph, the sum of all vertex degrees equals twice the number of edges:
$$\sum_{v \in V} \deg(v) = 2|E|$$

---

## 2. Types of Graphs

| Type | Description | Example |
|:-----|:-----------|:--------|
| **Undirected** | Edges have no direction; (u,v) = (v,u) | Facebook friendships |
| **Directed (Digraph)** | Edges have direction; (u,v) ≠ (v,u) | Twitter follows |
| **Weighted** | Each edge carries a numeric weight/cost | Road network with distances |
| **Unweighted** | All edges have equal weight (implicitly 1) | Social connections |
| **Cyclic** | Contains at least one cycle | Road network |
| **Acyclic** | No cycles exist (DAG if directed) | Task dependency |
| **Connected** | Path exists between every vertex pair | Single-piece network |
| **Disconnected** | Some vertices are unreachable from others | Isolated islands |
| **Bipartite** | Vertices split into two sets; edges only between sets | Job assignment |
| **Complete (Kₙ)** | Edge between every pair of vertices; \|E\| = n(n−1)/2 | Tournament bracket |
| **Sparse** | \|E\| ≪ \|V\|² | Road map |
| **Dense** | \|E\| ≈ \|V\|² | Fully connected network |

```
Undirected:        Directed:         Weighted:         Bipartite:
  A ─── B          A ──→ B          A ─5─ B           Set1  Set2
  │     │          ↓     ↓          │     │            A ─── 1
  C ─── D          C ←── D          3     2            B ─── 2
                                    │     │            C ─── 3
                                    C ─4─ D
```

### Special Graph Structures

| Structure | Definition | Key Property |
|:----------|:-----------|:-------------|
| **Tree** | Connected acyclic graph | \|E\| = \|V\| − 1, unique path between any two vertices |
| **Forest** | Collection of disjoint trees | Acyclic, \|E\| = \|V\| − (number of trees) |
| **DAG** | Directed acyclic graph | Has topological ordering, used in scheduling |
| **Planar Graph** | Can be drawn without edge crossings | By Euler's formula: V − E + F = 2 |
| **Eulerian Graph** | Contains Euler circuit (visits every edge once) | All vertices have even degree |
| **Hamiltonian Graph** | Contains Hamiltonian cycle (visits every vertex once) | NP-complete to determine |

---

## 3. Graph Representation

### 3.1 Adjacency Matrix

A 2D array `M[i][j]` where M[i][j] = 1 (or weight) if edge (i, j) exists, else 0.

```
Graph:     0 ── 1       Adjacency Matrix:
           │  ╲ │         0  1  2  3
           2 ── 3       0[ 0  1  1  0 ]
                        1[ 1  0  1  1 ]
                        2[ 1  1  0  1 ]
                        3[ 0  1  1  0 ]
```

**For weighted graphs**, store edge weight instead of 1 (and ∞ for no edge).

### 3.2 Adjacency List

Each vertex maintains a list of its neighbors. More memory-efficient for sparse graphs.

```
Graph:     0 ── 1       Adjacency List:
           │  ╲ │       0 → [1, 2]
           2 ── 3       1 → [0, 2, 3]
                        2 → [0, 1, 3]
                        3 → [1, 2]
```

### 3.3 Edge List

Stores edges as (u, v, weight) triples. Compact for algorithms like Kruskal's.

### 3.4 Incidence Matrix

Rows = vertices, Columns = edges. Entry is 1 if vertex is endpoint of that edge.

### Representation Comparison

| Operation | Adj. Matrix | Adj. List | Edge List |
|:----------|:----------:|:---------:|:---------:|
| **Space** | O(V²) | O(V + E) | O(E) |
| **Check edge (u,v)** | O(1) | O(deg(u)) | O(E) |
| **Add edge** | O(1) | O(1) | O(1) |
| **Remove edge** | O(1) | O(deg(u)) | O(E) |
| **List neighbors of v** | O(V) | O(deg(v)) | O(E) |
| **Best suited for** | Dense graphs | Sparse graphs | Edge-centric algorithms |

Short sample (adjacency list in C++):
```cpp
vector<vector<int>> adj(V);       // unweighted
adj[u].push_back(v);              // add edge u→v
adj[v].push_back(u);              // undirected: add both directions
```

---

## 4. Graph Traversal

### 4.1 Breadth-First Search (BFS)

Explores vertices **level by level** using a queue. Discovers shortest paths in unweighted graphs.

**Algorithm:** Enqueue start → while queue non-empty: dequeue u, for each unvisited neighbor v of u, mark visited and enqueue.

```
BFS from vertex 0:
        0              Level 0: {0}
       / \             Level 1: {1, 2}
      1   2            Level 2: {3, 4}
     / \
    3   4

Visit order: 0 → 1 → 2 → 3 → 4
```

| Property | Value |
|:---------|:------|
| Time Complexity | O(V + E) |
| Space Complexity | O(V) |
| Data Structure | Queue |
| Shortest path (unweighted)? | Yes |

**Key Applications:** Shortest path (unweighted), connected components, level-order traversal, bipartiteness check, web crawling.

### 4.2 Depth-First Search (DFS)

Explores as **deep as possible** before backtracking, using recursion or an explicit stack.

**Algorithm:** Mark start visited → for each unvisited neighbor, recurse → backtrack when no unvisited neighbors remain.

```
DFS from vertex 0:
        0                    0 (visit)
       / \                   ↓
      1   2           →     1 (go deep)
     / \                     ↓
    3   4                   3 (go deep, backtrack)
                             ↓
                            4 (backtrack to 0)
                             ↓
                            2 (visit)

Visit order: 0 → 1 → 3 → 4 → 2
```

| Property | Value |
|:---------|:------|
| Time Complexity | O(V + E) |
| Space Complexity | O(V) for recursion stack |
| Data Structure | Stack / Recursion |
| Shortest path? | No |

**Edge Classification in DFS (Directed Graphs):**

| Edge Type | Definition | Significance |
|:----------|:-----------|:-------------|
| **Tree edge** | Edge in the DFS tree | Forms spanning forest |
| **Back edge** | To an ancestor in DFS tree | Indicates a **cycle** |
| **Forward edge** | To a descendant (non-tree) | Shortcut to descendant |
| **Cross edge** | Between unrelated vertices | Cross-subtree connection |

---

## 5. Topological Sorting

A linear ordering of vertices in a **DAG** such that for every directed edge (u → v), u appears before v.

> Exists only for DAGs — a cycle makes topological ordering impossible.

### Algorithm 1: DFS-Based (Reverse Postorder)

Run DFS on entire graph. When DFS finishes a vertex (all descendants explored), push onto a stack. The stack gives topological order.

### Algorithm 2: Kahn's Algorithm (BFS with In-degree)

1. Compute in-degree of all vertices
2. Enqueue all vertices with in-degree 0
3. While queue non-empty: dequeue u, add to result, decrease in-degree of u's neighbors; if any neighbor reaches in-degree 0, enqueue it

```
DAG:   A → B → D        In-degrees: A=0, B=1, C=1, D=2
       ↓       ↑
       C ──────┘

Processing:
  Queue=[A] → output A → B(in=0), C(in=0)
  Queue=[B,C] → output B → D(in=1)
  Queue=[C] → output C → D(in=0)
  Queue=[D] → output D

  Topological Order: A, B, C, D
```

**Time:** O(V + E) for both methods.

**Applications:** Task scheduling, build systems (makefiles), course prerequisites, instruction ordering in compilers, spreadsheet cell evaluation.

---

## 6. Shortest Path Algorithms

### 6.1 Dijkstra's Algorithm (Non-negative Weights)

Greedy approach — always expand the vertex with the smallest known distance from the source.

```
         2
    A ──────→ B          Processing from A:
    │         │          ┌──────────────────────────┐
   4│        1│          │ Vertex │ dist │ via       │
    ↓    3    ↓          │   A    │  0   │  -        │
    C ──────→ D          │   B    │  2   │  A        │
                         │   C    │  4   │  A        │
                         │   D    │  3   │  B (2+1)  │
                         └──────────────────────────┘
    Shortest A→D = 3 (path: A→B→D)
```

| Property | Value |
|:---------|:------|
| Time (binary heap) | O((V + E) log V) |
| Time (Fibonacci heap) | O(E + V log V) |
| Negative weights? | **Not supported** |

### 6.2 Bellman-Ford Algorithm (Handles Negative Weights)

Relax **all edges V−1 times**. Detects **negative-weight cycles** on an extra pass.

| Property | Value |
|:---------|:------|
| Time | O(V × E) |
| Negative weights? | Yes |
| Negative cycle detection? | Yes (extra V-th pass) |

### 6.3 Floyd-Warshall (All-Pairs Shortest Paths)

Dynamic programming — considers each vertex k as a potential intermediate vertex.

**Recurrence:** `dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])` for k = 0 to V−1.

| Property | Value |
|:---------|:------|
| Time | O(V³) |
| Space | O(V²) |
| Use | All-pairs shortest paths, transitive closure |

### Shortest Path Algorithms Comparison

| Algorithm | Time | Negative Weights | All-Pairs | Best For |
|:----------|:-----|:----------------:|:---------:|:---------|
| BFS | O(V+E) | N/A (unweighted) | No | Unweighted graphs |
| Dijkstra | O((V+E)logV) | No | No | Non-negative weighted |
| Bellman-Ford | O(VE) | Yes | No | Negative weights, cycle detection |
| Floyd-Warshall | O(V³) | Yes | Yes | Small dense graphs, all-pairs |

---

## 7. Minimum Spanning Tree (MST)

A **spanning tree** of a connected undirected graph is a subgraph that is a tree containing all vertices. The **minimum spanning tree** minimizes total edge weight.

**Properties:**
- MST of a graph with V vertices has exactly **V − 1 edges**
- MST is **unique** if all edge weights are distinct
- **Cut property:** The lightest edge crossing any cut must be in the MST

### 7.1 Kruskal's Algorithm (Edge-based)

Sort all edges by weight → greedily add the lightest edge that doesn't form a cycle (Union-Find to detect cycles).

```
Edges sorted by weight:
  (A-B, 1), (B-C, 2), (A-C, 3), (C-D, 4), (B-D, 5)

Step 1: Add A─B (1) ✓     A ─── B
Step 2: Add B─C (2) ✓     A ─── B ─── C
Step 3: Skip A─C (3) ✗    (would create cycle A-B-C-A)
Step 4: Add C─D (4) ✓     A ─── B ─── C ─── D

MST total weight = 1 + 2 + 4 = 7
```

**Time:** O(E log E) — dominated by sorting.

### 7.2 Prim's Algorithm (Vertex-based)

Start from any vertex → always add the cheapest edge connecting the tree to a non-tree vertex.

**Time:** O((V + E) log V) with binary heap.

| Feature | Kruskal's | Prim's |
|:--------|:---------:|:------:|
| Approach | Edge-based (global sort) | Vertex-based (grow tree) |
| Data Structure | Union-Find | Min-Heap / Priority Queue |
| Better for | Sparse graphs | Dense graphs |
| Time | O(E log E) | O((V+E) log V) |

---

## 8. Graph Coloring

**Graph Coloring** assigns labels (colors) to vertices such that **no two adjacent vertices share the same color**.

**Chromatic Number χ(G):** The minimum number of colors needed to properly color G.

| Graph Type | Chromatic Number |
|:-----------|:----------------|
| Any tree | χ = 2 |
| Even cycle C₂ₖ | χ = 2 |
| Odd cycle C₂ₖ₊₁ | χ = 3 |
| Complete graph Kₙ | χ = n |
| Bipartite graph | χ ≤ 2 |
| Planar graph | χ ≤ 4 (Four Color Theorem) |
| Empty graph (no edges) | χ = 1 |

### Greedy Coloring Algorithm

1. Order vertices in some sequence
2. For each vertex, assign the **smallest color not used by any neighbor**

```
    A ─── B          Greedy coloring:
    │ ╲   │          A → Color 1
    │  ╲  │          B → Color 2 (neighbor A has 1)
    C ─── D          C → Color 2 (neighbor A has 1, not adjacent to B)
                     D → Color 3 (neighbors B=2, C=2... wait, also A?)
```

**Upper Bound:** Greedy uses at most **Δ(G) + 1 colors** where Δ(G) is max vertex degree.

**Brooks' Theorem:** For connected graphs that are neither complete graphs nor odd cycles: χ(G) ≤ Δ(G).

### Applications of Graph Coloring

| Application | Vertices represent | Colors represent |
|:------------|:-----------------|:-----------------|
| Map coloring | Geographic regions | Colors (Four Color Theorem) |
| Register allocation | Variables in compiler | CPU registers |
| Exam scheduling | Exams | Time slots (conflicting exams get different slots) |
| Frequency assignment | Radio transmitters | Frequencies (avoid interference) |
| Sudoku | Cells | Digits 1–9 |

### Graph Coloring Complexity

- Determining χ(G) is **NP-hard** for general graphs
- Checking if a graph is **2-colorable** (bipartite) is O(V + E) via BFS
- Checking if a graph is **3-colorable** is NP-complete

---

## 9. Bipartite Graphs and Matching

### Bipartite Graph

A graph whose vertices can be partitioned into two disjoint sets U and V such that every edge connects a vertex in U to one in V.

**Key Theorem:** A graph is bipartite **if and only if** it contains **no odd-length cycle**.

**Detection:** Run BFS and attempt 2-coloring. If any edge connects two same-colored vertices → not bipartite.

```
Bipartite:                  Not Bipartite (triangle):
  U       V                    A ─── B
  1 ───── 4                    │     │
  2 ───── 5                    C ────┘
  3 ───── 6                  (3-cycle = odd cycle)
```

### Matching

A **matching** is a set of edges with no shared vertices. **Maximum matching** = largest such set.

**König's Theorem:** In bipartite graphs, the size of a maximum matching equals the size of a minimum vertex cover.

**Algorithms:** Hungarian Algorithm (O(V³)), Hopcroft-Karp (O(E√V)).

---

## 10. Cycle Detection

### Undirected Graphs
- **DFS:** If we encounter a visited vertex that is **not the parent** → cycle exists
- **Union-Find:** If both endpoints of an edge are already in the same component → cycle

### Directed Graphs (DFS with 3-coloring)

Color vertices: **WHITE** (unvisited), **GRAY** (in current DFS path), **BLACK** (finished).

If DFS reaches a **GRAY** vertex → back edge → **cycle detected**.

```
           A (GRAY)
          ↙     ↘
    B(GRAY)     C(BLACK)
      ↓
    D(GRAY) ──→ A (GRAY!)
    Back edge found → CYCLE: A → B → D → A
```

---

## 11. Strongly Connected Components (SCC)

An SCC is a maximal set of vertices in a directed graph where every vertex is reachable from every other vertex within the set.

### Kosaraju's Algorithm (Two-pass DFS)

1. **First DFS:** Record vertices in order of finish time (push to stack when done)
2. **Transpose** the graph (reverse all edge directions)
3. **Second DFS** on transposed graph, processing vertices in reverse finish order
4. Each DFS tree in step 3 = one SCC

### Tarjan's Algorithm

Single-pass DFS using a stack and **low-link values**. A vertex is root of an SCC if its low-link equals its discovery time.

Both algorithms: **O(V + E)**.

---

## 12. Network Flow (Introduction)

**Max-Flow Problem:** Determine the maximum flow from source s to sink t through a directed graph with edge capacities.

**Ford-Fulkerson Method:** Repeatedly find augmenting paths (s→t paths with available capacity in residual graph) and push flow along them.

**Max-Flow Min-Cut Theorem:** The maximum flow equals the minimum total capacity of edges in any s-t cut.

**Applications:** Network bandwidth, bipartite matching, circulation problems, project selection.

---

## 13. Summary of All Graph Algorithms

| Algorithm | Problem Solved | Time | Key Technique |
|:----------|:--------------|:-----|:-------------|
| BFS | Shortest path (unweighted), components | O(V+E) | Queue, level-by-level |
| DFS | Traversal, cycle detection, SCC | O(V+E) | Stack/recursion, backtrack |
| Topological Sort | DAG ordering | O(V+E) | DFS postorder / Kahn's |
| Dijkstra | Shortest path (non-neg weights) | O((V+E)logV) | Greedy + min-heap |
| Bellman-Ford | Shortest path (negative weights) | O(VE) | Relax all edges V−1 times |
| Floyd-Warshall | All-pairs shortest paths | O(V³) | DP with intermediate vertices |
| Kruskal | MST | O(E logE) | Sort edges + Union-Find |
| Prim | MST | O((V+E)logV) | Grow tree + min-heap |
| Greedy Coloring | Vertex coloring | O(V+E) | Smallest available color |
| Kosaraju/Tarjan | Strongly connected components | O(V+E) | Two-pass DFS / low-link |
| Ford-Fulkerson | Maximum flow | O(E × max_flow) | Augmenting paths |
| Hopcroft-Karp | Maximum bipartite matching | O(E√V) | Layered BFS + DFS |

---

## 14. Important Theorems and Properties

| Theorem/Property | Statement |
|:----------------|:----------|
| **Handshaking Lemma** | Σ deg(v) = 2\|E\| |
| **Tree edges** | A tree with n vertices has exactly n−1 edges |
| **Euler's Formula (Planar)** | V − E + F = 2 |
| **Four Color Theorem** | Every planar graph is 4-colorable |
| **Brooks' Theorem** | χ(G) ≤ Δ(G) unless G is Kₙ or odd cycle |
| **König's Theorem** | In bipartite graphs: max matching = min vertex cover |
| **Max-Flow Min-Cut** | Maximum flow = minimum s-t cut capacity |
| **Euler Circuit** | Exists iff every vertex has even degree (undirected) |
| **Bipartite Characterization** | G is bipartite ⟺ G has no odd-length cycle |
