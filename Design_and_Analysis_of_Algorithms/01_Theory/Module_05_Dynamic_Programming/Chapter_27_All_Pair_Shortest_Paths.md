# Chapter 27: All Pair Shortest Paths - Warshall's and Floyd's Algorithms

## 1. Chapter Objective
To master all-pairs shortest path algorithms, specifically Warshall's algorithm for transitive closure and Floyd-Warshall algorithm for weighted shortest paths, understand their dynamic programming formulation, analyze complexity, and apply them to solve graph reachability and optimization problems.

## 2. Syllabus Coverage
* **Topic:** All Pair Shortest Paths - Warshall's and Floyd's Algorithms
* **Module:** 05 (Dynamic Programming)

## 3. Conceptual Introduction
All-pairs shortest paths (APSP) finds the shortest path between every pair of vertices in a graph. Two fundamental DP algorithms solve related problems: Warshall's for reachability (transitive closure) and Floyd-Warshall for weighted shortest paths.

* **The Big Picture:** Essential for network analysis, routing protocols, social network analysis, and many graph problems requiring knowledge of all pairwise distances.
* **Why It Matters:** Demonstrates DP's power in graph algorithms, with elegant O(V³) solutions that are simpler to code than running V single-source algorithms.

## 4. Core Theory Explanation

### A. Problem Definitions

**All-Pairs Shortest Path (APSP):**
- **Input:** Weighted directed graph G = (V, E) with weight function w
- **Output:** Matrix D where D[i][j] = shortest path distance from i to j
- **Variations:** May allow/disallow negative weights, detect negative cycles

**Transitive Closure:**
- **Input:** Directed graph G = (V, E)
- **Output:** Matrix T where T[i][j] = 1 if path exists from i to j, else 0
- **Use:** Determines reachability in graphs

### B. Warshall's Algorithm (Transitive Closure)

**Problem:** Given directed graph, find if there's a path from vertex i to vertex j for all pairs.

**DP Formulation:**
Let T^k[i][j] = 1 if there's a path from i to j using only vertices {1, 2, ..., k} as intermediate vertices.

**Recurrence:**
```
T^0[i][j] = 1 if (i,j) ∈ E or i = j
           = 0 otherwise

T^k[i][j] = T^(k-1)[i][j]  OR  (T^(k-1)[i][k] AND T^(k-1)[k][j])
```

**Intuition:** Path from i to j either:
1. Doesn't use vertex k → T^(k-1)[i][j]
2. Uses vertex k → goes i→k→j

**Algorithm:**
```
Algorithm Warshall(Graph G with n vertices)
Input: Adjacency matrix A of graph
Output: Transitive closure matrix T

1. Initialize T = A (or from adjacency matrix)
   for i = 1 to n:
       T[i][i] = 1  // Can reach itself

2. for k = 1 to n:  // Consider each vertex as intermediate
       for i = 1 to n:
           for j = 1 to n:
               T[i][j] = T[i][j] OR (T[i][k] AND T[k][j])

3. Return T
```

**Example:**
```
Graph edges: (1,2), (2,3), (3,4), (4,2)

Initial adjacency matrix:
    1  2  3  4
1 [ 1  1  0  0 ]
2 [ 0  1  1  0 ]
3 [ 0  0  1  1 ]
4 [ 0  1  0  1 ]

After k=1: (no change, vertex 1 doesn't create new paths)
After k=2:
    1  2  3  4
1 [ 1  1  1  0 ]  // 1→2→3
2 [ 0  1  1  0 ]
3 [ 0  0  1  1 ]
4 [ 0  1  1  1 ]  // 4→2→3

After k=3:
    1  2  3  4
1 [ 1  1  1  1 ]  // 1→2→3→4
2 [ 0  1  1  1 ]  // 2→3→4
3 [ 0  0  1  1 ]
4 [ 0  1  1  1 ]

After k=4:
    1  2  3  4
1 [ 1  1  1  1 ]
2 [ 0  1  1  1 ]
3 [ 0  1  1  1 ]  // 3→4→2
4 [ 0  1  1  1 ]

Final transitive closure shows all reachability.
```

**Complexity:**
- **Time:** O(V³) - three nested loops
- **Space:** O(V²) - can be done in-place

### C. Floyd-Warshall Algorithm (Weighted APSP)

**Problem:** Find shortest path distances between all pairs of vertices in weighted graph.

**DP Formulation:**
Let D^k[i][j] = shortest path distance from i to j using only vertices {1, 2, ..., k} as intermediate vertices.

**Recurrence:**
```
D^0[i][j] = w(i,j) if (i,j) ∈ E
          = 0      if i = j
          = ∞      otherwise

D^k[i][j] = min(D^(k-1)[i][j], D^(k-1)[i][k] + D^(k-1)[k][j])
```

**Intuition:** Shortest path from i to j either:
1. Doesn't use vertex k → D^(k-1)[i][j]
2. Uses vertex k → goes i→k→j with distance D^(k-1)[i][k] + D^(k-1)[k][j]

**Algorithm:**
```
Algorithm Floyd-Warshall(Weighted Graph G)
Input: Weight matrix W of graph
Output: Shortest distance matrix D

1. Initialize D = W
   for i = 1 to n:
       D[i][i] = 0

2. for k = 1 to n:
       for i = 1 to n:
           for j = 1 to n:
               if D[i][k] + D[k][j] < D[i][j]:
                   D[i][j] = D[i][k] + D[k][j]

3. Return D
```

**Example:**
```
Graph:  1--3--2
        |     |
        4     5
        |     |
        3-----6

Weight matrix W:
     1  2  3  4
1 [  0  3  ∞  4 ]
2 [  ∞  0  5  ∞ ]
3 [  ∞  ∞  0  6 ]
4 [  ∞  ∞  ∞  0 ]

After k=1:
     1  2  3  4
1 [  0  3  ∞  4 ]
2 [  ∞  0  5  ∞ ]
3 [  ∞  ∞  0  6 ]
4 [  ∞  ∞  ∞  0 ]

After k=2:
     1  2  3  4
1 [  0  3  8  4 ]  // 1→2→3 = 3+5=8
2 [  ∞  0  5  ∞ ]
3 [  ∞  ∞  0  6 ]
4 [  ∞  ∞  ∞  0 ]

After k=3:
     1  2  3  4
1 [  0  3  8  4 ]
2 [  ∞  0  5  11 ] // 2→3→4 = 5+6=11
3 [  ∞  ∞  0  6 ]
4 [  ∞  ∞  ∞  0 ]

After k=4:
     1  2  3  4
1 [  0  3  8  4 ]
2 [  ∞  0  5  11 ]
3 [  ∞  ∞  0  6 ]
4 [  ∞  ∞  ∞  0 ]

Final shortest distances computed.
```

**Path Reconstruction:**
Maintain predecessor matrix P:
```
if D[i][k] + D[k][j] < D[i][j]:
    D[i][j] = D[i][k] + D[k][j]
    P[i][j] = P[k][j]  // Path goes through k's predecessor to j
```

**Negative Cycle Detection:**
After Floyd-Warshall, if D[i][i] < 0 for any i, graph contains negative cycle.

**Complexity:**
- **Time:** O(V³) - three nested loops
- **Space:** O(V²) - distance matrix

### D. Comparison: Floyd-Warshall vs Alternatives

| Algorithm | Use Case | Time | Space | Handles Negative Weights |
|:---|:---|:---:|:---:|:---:|
| **Floyd-Warshall** | All pairs, dense graph | O(V³) | O(V²) | Yes (detects neg cycles) |
| **V × Dijkstra** | All pairs, non-neg weights | O(V²E log V) | O(V²) | No |
| **V × Bellman-Ford** | All pairs, any weights | O(V²E) | O(V²) | Yes |
| **Johnson's** | All pairs, sparse graph | O(V²log V + VE) | O(V²) | Yes |

**When to use Floyd-Warshall:**
- Dense graphs (E ≈ V²)
- Small to medium V (V ≤ 400-500)
- Negative weights possible
- Simple implementation preferred

## 5. Definitions & Key Terminology

| Term | Definition |
|:---|:---|
| **All-Pairs Shortest Path** | Shortest paths between every pair of vertices |
| **Transitive Closure** | Reachability matrix showing if path exists between vertices |
| **Intermediate Vertex** | Vertex used in middle of path (not start/end) |
| **Negative Cycle** | Cycle with total negative weight |
| **Dense Graph** | Graph with E ≈ O(V²) edges |
| **Path Reconstruction** | Building actual path from distance matrix |

## 6. Visual Learning

**TABLE: Algorithm Characteristics**
| Property | Warshall's | Floyd-Warshall |
|:---|:---|:---|
| Output | Boolean (path exists) | Distances |
| Weights | Unweighted | Weighted |
| Operation | OR and AND | min and + |
| Initialization | Adjacency matrix | Weight matrix |
| Negative weights | N/A | Yes |

## 7. Important Properties

1. **Optimal Substructure:** Shortest path contains shortest subpaths
2. **Overlapping Subproblems:** Same subproblems computed multiple times
3. **In-place:** Can update matrix in-place (careful with k loop outside)
4. **Correctness:** Proven by induction on k
5. **Symmetry:** For undirected graphs, D[i][j] = D[j][i]

## 8. Solved Examples

**Example 1: Trace Floyd-Warshall**

**Graph:**
```
    1 --2--> 2
    |        |
    3        1
    ↓        ↓
    3 --4--> 4
```

**Initial D:**
```
     1  2  3  4
1 [  0  2  3  ∞ ]
2 [  ∞  0  ∞  1 ]
3 [  ∞  ∞  0  4 ]
4 [  ∞  ∞  ∞  0 ]
```

**After k=1:**
D[3][2] = min(∞, D[3][1]+D[1][2]) = min(∞, 3+2) = 5
D[3][4] = min(4, D[3][1]+D[1][4]) = min(4, 3+∞) = 4
... (similar updates)

**Final D:**
```
     1  2  3  4
1 [  0  2  3  3 ]
2 [  ∞  0  ∞  1 ]
3 [  ∞  5  0  4 ]
4 [  ∞  ∞  ∞  0 ]
```

**Example 2: Detect Negative Cycle**

After Floyd-Warshall, if D[i][i] < 0 for any i, negative cycle exists.

## 9. Lecturer Notes

* **Analogy:** 
  - **Warshall's:** "Can I reach city B from city A?" (yes/no)
  - **Floyd-Warshall:** "What's the shortest route from A to B?" (distance)

* **Common Mistakes:**
  - Wrong loop order (k must be outermost!)
  - Forgetting D[i][i] = 0 initialization
  - Not handling ∞ properly in comparisons
  - Confusing with Dijkstra (single-source vs all-pairs)

* **Teaching Tip:** Draw intermediate matrices for each k to visualize how paths improve

## 10. Exam-Oriented Highlights

* **V. Imp:** Floyd-Warshall algorithm with complete pseudocode
* **V. Imp:** Time and space complexity analysis
* **V. Imp:** DP formulation and recurrence relation
* **V. Imp:** Difference between Warshall's and Floyd-Warshall
* **Imp:** Negative cycle detection method
* **Imp:** Path reconstruction using predecessor matrix

## 11. Practice Problems

**Problem 1:** Run Floyd-Warshall on a 4-vertex graph with negative weights
**Answer:** Follow algorithm step-by-step, update D^k matrices

**Problem 2:** Prove optimal substructure property for APSP
**Answer:** Show shortest path contains shortest subpaths by contradiction

## 12. Real-World Applications

1. **Network Routing:** Finding optimal routes in computer networks
2. **Flight Planning:** Cheapest flights between all city pairs
3. **Social Networks:** Finding degrees of separation
4. **Game Theory:** Analyzing strategic paths
5. **Traffic Navigation:** All-routes analysis in transportation

## 13. Summary

- **Floyd-Warshall:** DP algorithm for all-pairs shortest paths in O(V³)
- **Warshall's:** Finds transitive closure (reachability) in O(V³)
- **DP approach:** Incrementally consider intermediate vertices
- **Handles negative weights:** Can detect negative cycles
- **Simple implementation:** Three nested loops, in-place possible
- **Best for:** Dense graphs, small to medium V

---

## 📑 Navigation

⬅️ [Previous: Chapter 26 - Knapsack (DP)](Chapter_26_Knapsack_Problem_DP.md) | 🏠 [Home](../../README.md) | ➡️ [Next: Chapter 28 - Resource Allocation](Chapter_28_Resource_Allocation_Problem.md)

---

**Master Floyd-Warshall - elegant DP for all-pairs shortest paths!**
