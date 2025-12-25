# Chapter 22: Minimum Spanning Trees

## 1. Chapter Objective
To master Minimum Spanning Tree algorithms (Prim's and Kruskal's), understand their correctness proofs, analyze their complexities, and apply them to solve network optimization problems.

## 2. Syllabus Coverage
* **Topic:** Minimum Spanning Trees - Prim's and Kruskal's Algorithms
* **Module:** 04 (Greedy Algorithms)

## 3. Conceptual Introduction
A Minimum Spanning Tree (MST) of a connected, weighted graph is a spanning tree with minimum total edge weight. MST algorithms are fundamental in network design, clustering, and approximation algorithms.

* **The Big Picture:** Given a network (graph), find the cheapest way to connect all nodes. Applications range from computer networks to transportation systems.
* **Why It Matters:** MST is a classic example where greedy algorithms provably find optimal solutions. Understanding MST helps in learning greedy strategy and graph algorithms.

## 4. Core Theory Explanation

### A. Spanning Tree Basics

**Definitions:**
- **Spanning Tree:** Subgraph that includes all vertices, is connected, and acyclic (tree)
- **Minimum Spanning Tree:** Spanning tree with minimum sum of edge weights
- **Cut:** Partition of vertices into two disjoint sets
- **Light Edge:** Minimum weight edge crossing a cut

**Properties:**
1. A connected graph with V vertices has a spanning tree with exactly V-1 edges
2. Adding any edge to a spanning tree creates exactly one cycle
3. Removing any edge from a spanning tree disconnects it
4. MST may not be unique (if multiple edges have same weight)

### B. Prim's Algorithm

**Concept:** Start with any vertex, repeatedly add the cheapest edge connecting the tree to a new vertex.

**Algorithm:**
```
Algorithm Prim(Graph G, starting vertex s)
Input: Weighted graph G = (V, E), start vertex s
Output: MST edges

1. Initialize:
   MST = ∅
   visited = {s}
   Priority Queue PQ with all edges from s

2. While |visited| < |V|:
   a. Extract minimum weight edge (u,v) from PQ where u ∈ visited, v ∉ visited
   b. Add (u,v) to MST
   c. Add v to visited
   d. Add all edges from v to unvisited vertices to PQ

3. Return MST
```

**Complexity Analysis:**
- **Time:** O(E log V) with binary heap
- **Time:** O(E + V log V) with Fibonacci heap
- **Space:** O(V + E) for adjacency list + heap

**Example:**
```
Graph:    A--1--B
         /|     |\
        4 |     | 2
       /  2     3  \
      D   |     |   C
       \  |     |  /
        3 |     | 5
         \|     |/
          E--6--F

Starting from A:
Step 1: Add A, consider edges: A-B(1), A-D(4), A-E(2)
Step 2: Pick A-B(1), add B, consider: B-C(2), B-F(3), A-D(4), A-E(2)
Step 3: Pick A-E(2), add E, consider: E-D(3), E-F(6), B-C(2), B-F(3), A-D(4)
Step 4: Pick B-C(2), add C, consider: C-F(5), E-D(3), E-F(6), B-F(3), A-D(4)
Step 5: Pick E-D(3), add D, consider: C-F(5), E-F(6), B-F(3), A-D(4)
Step 6: Pick B-F(3), add F
MST edges: A-B(1), A-E(2), B-C(2), E-D(3), B-F(3)
Total weight: 11
```

### C. Kruskal's Algorithm

**Concept:** Sort all edges by weight, add them one by one if they don't create a cycle.

**Algorithm:**
```
Algorithm Kruskal(Graph G)
Input: Weighted graph G = (V, E)
Output: MST edges

1. Initialize:
   MST = ∅
   Sort all edges E by weight (ascending)
   Create disjoint-set forest (Union-Find) for V

2. For each edge (u,v) in sorted order:
   a. If Find(u) ≠ Find(v):  // Different components
      i.  Add (u,v) to MST
      ii. Union(u, v)  // Merge components
   b. If |MST| = V-1, break

3. Return MST
```

**Complexity Analysis:**
- **Time:** O(E log E) for sorting + O(E α(V)) for Union-Find ≈ O(E log V)
- **Space:** O(V) for Union-Find

**Example (same graph):**
```
Sorted edges: A-B(1), A-E(2), B-C(2), E-D(3), B-F(3), A-D(4), C-F(5), E-F(6)

Step 1: Add A-B(1), sets: {A,B}, {C}, {D}, {E}, {F}
Step 2: Add A-E(2), sets: {A,B,E}, {C}, {D}, {F}
Step 3: Add B-C(2), sets: {A,B,C,E}, {D}, {F}
Step 4: Add E-D(3), sets: {A,B,C,D,E}, {F}
Step 5: Add B-F(3), sets: {A,B,C,D,E,F}
Done (5 edges for 6 vertices)

MST edges: A-B(1), A-E(2), B-C(2), E-D(3), B-F(3)
Total weight: 11
```

### D. Correctness Proofs

**Cut Property (Key Lemma):**
For any cut (S, V-S), if edge e is the lightest edge crossing the cut, then e is in some MST.

**Prim's Correctness:**
At each step, Prim's adds the lightest edge crossing the cut (visited, unvisited). By cut property, this edge is in some MST.

**Kruskal's Correctness:**
When Kruskal's considers edge (u,v) with u and v in different components, (u,v) is the lightest edge crossing the cut (component of u, rest). By cut property, it's in some MST.

**Cycle Property:**
For any cycle, the heaviest edge in the cycle is not in any MST (can always replace it with a lighter edge).

### E. Prim's vs Kruskal's Comparison

| Aspect | Prim's | Kruskal's |
|:---|:---|:---|
| **Strategy** | Grow one tree | Merge trees/components |
| **Data Structure** | Priority Queue | Union-Find |
| **Edge Processing** | Only edges from tree | All edges (sorted) |
| **Best For** | Dense graphs | Sparse graphs |
| **Time (Binary Heap)** | O(E log V) | O(E log E) = O(E log V) |
| **Time (Fibonacci Heap)** | O(E + V log V) | O(E log E) |
| **Implementation** | Medium | Easier with Union-Find |

**When to Use:**
- **Dense graphs (E ≈ V²):** Prim's with Fibonacci heap is O(V²)
- **Sparse graphs (E ≈ V):** Both similar, Kruskal's simpler to code
- **Edge list given:** Kruskal's (already have edges)
- **Adjacency list given:** Prim's (natural fit)

## 5. Definitions & Key Terminology

| Term | Definition |
|:---|:---|
| **Spanning Tree** | Connected acyclic subgraph including all vertices |
| **MST** | Spanning tree with minimum total edge weight |
| **Cut** | Partition of vertices into two disjoint sets |
| **Light Edge** | Minimum weight edge crossing a cut |
| **Union-Find** | Data structure for disjoint sets with Union and Find operations |
| **Disjoint-Set Forest** | Collection of trees representing disjoint sets |
| **Cycle Property** | Heaviest edge in cycle not in MST |
| **Cut Property** | Lightest edge crossing cut is in some MST |

## 6. Visual Learning

**TABLE: MST Algorithm Comparison**
| Property | Prim's | Kruskal's |
|:---|:---|:---|
| Approach | Vertex-centric | Edge-centric |
| Maintains | Single tree | Forest of trees |
| Greedy Choice | Min edge from tree | Min edge overall |
| Requires | Adjacency info | Sorted edges |
| Output Order | Tree grows | Components merge |

## 7. Important Properties

1. **Uniqueness:** MST is unique if all edge weights are distinct
2. **Optimality:** Both Prim's and Kruskal's find optimal MST
3. **Cut Property:** Foundation of correctness proof
4. **Cycle Property:** Alternative characterization
5. **Matroids:** MST problem has matroid structure (greedy works)

## 8. Solved Examples

**Example 1: Find MST using Prim's**

**Problem:** Find MST for graph with edges:
```
A-B: 4, A-C: 3, B-C: 1, B-D: 2, C-D: 4, D-E: 2, C-E: 3
```

**Solution:**
Start from A:
1. Add A, edges: A-B(4), A-C(3)
2. Pick A-C(3), add C, edges: A-B(4), B-C(1), C-D(4), C-E(3)
3. Pick B-C(1), add B, edges: A-B(4), B-D(2), C-D(4), C-E(3)
4. Pick B-D(2), add D, edges: A-B(4), D-E(2), C-D(4), C-E(3)
5. Pick D-E(2), add E

**MST:** A-C(3), B-C(1), B-D(2), D-E(2)
**Total weight:** 8

**Example 2: Prove edge e is in MST**

**Problem:** In MST problem, if edge e is the unique lightest edge crossing some cut, prove e is in every MST.

**Solution:**
- Assume MST T doesn't contain e
- Let e = (u,v) cross cut (S, V-S) where u ∈ S, v ∈ V-S
- T is spanning tree, so path from u to v exists in T
- This path must cross the cut (S, V-S) at some edge f ≠ e
- Since e is unique lightest, weight(f) > weight(e)
- Replace f with e in T: T' = T - {f} + {e}
- T' is spanning tree (connected, V-1 edges)
- weight(T') = weight(T) - weight(f) + weight(e) < weight(T)
- Contradiction! T was minimum
- Therefore, e must be in T ∎

## 9. Lecturer Notes

* **Analogy:** Building a road network:
  - **Prim's:** Start from one city, expand network by adding nearest city each time
  - **Kruskal's:** List all possible roads by cost, build cheapest roads that don't create loops

* **Common Mistakes:**
  - Forgetting that MST may not be unique
  - Using Prim's without priority queue (O(V²) instead of O(E log V))
  - Not checking for cycles in Kruskal's (must use Union-Find properly)
  - Confusing spanning tree with shortest path tree

* **Teaching Tip:** Visualize with physical cities/roads, have students trace both algorithms on same graph to see they produce same total weight

## 10. Exam-Oriented Highlights

* **V. Imp:** Prim's and Kruskal's algorithms - complete pseudocode
* **V. Imp:** Time complexity analysis for both algorithms
* **V. Imp:** Cut property and its role in correctness proof
* **V. Imp:** When to use Prim's vs Kruskal's
* **Imp:** Union-Find data structure for Kruskal's
* **Imp:** Uniqueness conditions for MST

## 11. Practice Problems

**Problem 1:** Trace Prim's starting from vertex D on Example 1 graph
**Answer:** D→E(2), E→C(3) or D→B(2), B→C(1), C→A(3), MST weight = 8 (same tree)

**Problem 2:** Why can't greedy approach work for shortest path with negative weights?
**Answer:** Greedy makes irrevocable choice. With negative weights, a longer path might become shorter later.

## 12. Summary

- **MST:** Minimum weight tree connecting all vertices
- **Two classic algorithms:** Prim's (grow tree) and Kruskal's (merge components)
- **Both optimal:** Greedy strategy works due to cut property/matroid structure
- **Complexity:** O(E log V) for both with appropriate data structures
- **Choose based on graph:** Dense → Prim's, Sparse → Kruskal's
- **Applications:** Network design, clustering, approximation algorithms

---

## 📑 Navigation

⬅️ [Previous: Chapter 21 - Knapsack (Greedy)](Chapter_21_Knapsack_Problem_Greedy.md) | 🏠 [Home](../../README.md) | ➡️ [Next: Chapter 23 - Dijkstra's Algorithm](Chapter_23_Dijkstras_Algorithm.md)

---

**Master MST algorithms - foundational greedy technique with guaranteed optimality!**
