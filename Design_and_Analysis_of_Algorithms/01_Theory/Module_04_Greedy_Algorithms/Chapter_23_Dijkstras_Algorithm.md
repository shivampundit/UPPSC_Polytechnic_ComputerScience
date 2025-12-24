# Chapter 23: Dijkstra's Algorithm

## 1. Chapter Objective
To master Dijkstra's algorithm for finding single-source shortest paths in weighted graphs with non-negative edge weights, understand its correctness proof, analyze its complexity with different data structures, and apply it to solve routing and optimization problems.

## 2. Syllabus Coverage
* **Topic:** Dijkstra's Algorithm for Single Source Shortest Paths
* **Module:** 04 (Greedy Algorithms)

## 3. Conceptual Introduction
Dijkstra's algorithm solves the single-source shortest path (SSSP) problem: given a weighted graph and a source vertex, find the shortest path from the source to all other vertices. It's a greedy algorithm that always chooses the closest unvisited vertex.

* **The Big Picture:** Fundamental for navigation systems (GPS), network routing protocols (OSPF), and many optimization problems.
* **Why It Matters:** One of the most practically useful graph algorithms, demonstrating greedy strategy's power when problem structure allows.

## 4. Core Theory Explanation

### A. Problem Definition

**Input:**
- Weighted graph G = (V, E) with non-negative edge weights w: E → ℝ⁺
- Source vertex s ∈ V

**Output:**
- Distance d[v] = shortest path distance from s to v, for all v ∈ V
- Predecessor π[v] to reconstruct shortest paths

**Key Constraint:** Edge weights must be non-negative (w(u,v) ≥ 0)

### B. Algorithm Intuition

**Greedy Choice:** Always extend the shortest path tree by adding the closest unvisited vertex.

**Correctness Idea:**
1. Maintain set S of vertices with known shortest distances
2. For v ∈ S, d[v] is the true shortest distance
3. Repeatedly add the closest vertex outside S to S
4. Once v added to S, d[v] never changes (optimal substructure)

### C. Dijkstra's Algorithm

**Algorithm:**
```
Algorithm Dijkstra(Graph G, source s)
Input: Weighted graph G = (V, E), source vertex s
Output: Shortest distances d[] and predecessors π[]

1. Initialize:
   for each vertex v ∈ V:
       d[v] ← ∞
       π[v] ← NIL
   d[s] ← 0
   S ← ∅  // Set of finalized vertices
   Q ← V  // Priority queue of vertices by d[v]

2. While Q is not empty:
   a. u ← Extract-Min(Q)  // Vertex with minimum d[u]
   b. S ← S ∪ {u}
   c. For each neighbor v of u:
      // Relaxation step
      if d[u] + w(u,v) < d[v]:
          d[v] ← d[u] + w(u,v)
          π[v] ← u
          Decrease-Key(Q, v, d[v])

3. Return d[], π[]
```

**Relaxation:** Testing if path through u to v is shorter than current known path to v.

### D. Example Execution

**Graph:**
```
    A --4-- B --2-- C
    |       |       |
    1       5       3
    |       |       |
    D --2-- E --1-- F
```

**Execute Dijkstra from A:**

| Step | u | d[A] | d[B] | d[C] | d[D] | d[E] | d[F] | Q | S |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
| Init | - | 0 | ∞ | ∞ | ∞ | ∞ | ∞ | {A,B,C,D,E,F} | {} |
| 1 | A | 0 | 4 | ∞ | 1 | ∞ | ∞ | {B,C,D,E,F} | {A} |
| 2 | D | 0 | 4 | ∞ | 1 | 3 | ∞ | {B,C,E,F} | {A,D} |
| 3 | E | 0 | 4 | ∞ | 1 | 3 | 4 | {B,C,F} | {A,D,E} |
| 4 | B | 0 | 4 | 6 | 1 | 3 | 4 | {C,F} | {A,D,E,B} |
| 5 | F | 0 | 4 | 5 | 1 | 3 | 4 | {C} | {A,D,E,B,F} |
| 6 | C | 0 | 4 | 5 | 1 | 3 | 4 | {} | {A,D,E,B,F,C} |

**Shortest Paths:**
- A → A: 0
- A → B: 4 (A-B)
- A → C: 5 (A-D-E-F-C)
- A → D: 1 (A-D)
- A → E: 3 (A-D-E)
- A → F: 4 (A-D-E-F)

### E. Correctness Proof

**Theorem:** Dijkstra's algorithm correctly computes shortest paths when all edge weights are non-negative.

**Proof (by induction on |S|):**

**Base case:** |S| = 1, S = {s}, d[s] = 0 is correct.

**Inductive step:** Assume d[v] is correct for all v ∈ S. Show d[u] is correct when u is next added to S.

Let u be the vertex with minimum d[u] in V - S.

**Claim:** d[u] is the true shortest distance from s to u.

**Proof by contradiction:**
- Assume there exists a shorter path P from s to u
- Let (x,y) be the first edge in P leaving S (x ∈ S, y ∉ S)
- Path s ⇝ x is entirely in S, so d[x] is correct
- Length of path s ⇝ x → y ≤ length of P < d[u] (by assumption)
- But d[y] ≤ d[x] + w(x,y) ≤ length(s ⇝ x → y) < d[u] (by relaxation)
- Since y ∉ S and d[y] < d[u], u wouldn't have been chosen (contradiction!)
- Therefore, d[u] is optimal ∎

**Key insight:** Non-negative weights ensure no path through a later vertex can be shorter.

### F. Complexity Analysis

**Time Complexity (depends on implementation):**

| Implementation | Extract-Min | Decrease-Key | Total Time |
|:---|:---:|:---:|:---:|
| **Array** | O(V) | O(1) | O(V²) |
| **Binary Heap** | O(log V) | O(log V) | O((V+E) log V) |
| **Fibonacci Heap** | O(log V) amortized | O(1) amortized | O(E + V log V) |

**Detailed Analysis (Binary Heap):**
- Initialize: O(V)
- Extract-Min: V times × O(log V) = O(V log V)
- Decrease-Key: At most E times × O(log V) = O(E log V)
- **Total: O((V + E) log V) = O(E log V)** for connected graphs

**Space Complexity:** O(V + E) for graph + O(V) for distances/queue = O(V + E)

**Best Implementation Choice:**
- **Dense graphs** (E ≈ V²): Array implementation O(V²)
- **Sparse graphs** (E ≈ V): Binary heap O(E log V) or Fibonacci heap O(E + V log V)

### G. Why Non-Negative Weights?

**Dijkstra fails with negative weights:**

**Counter-example:**
```
A --1--> B
 \       ↓
  \--2   ↓
      \  ↓
       v ↓
        C

Where B→C has weight -5
```

**Dijkstra's execution:**
1. d[A] = 0, pick A
2. d[B] = 1, d[C] = 2
3. Pick B (d[B] < d[C])
4. Finalize B, then C
5. **Result:** d[C] = 2 via A→C

**Correct answer:** d[C] = -4 via A→B→C

**Why it fails:** Dijkstra finalizes vertices prematurely. With negative weights, going through a later vertex might give a shorter path.

**Solution for negative weights:** Use Bellman-Ford algorithm instead.

## 5. Definitions & Key Terminology

| Term | Definition |
|:---|:---|
| **Single-Source Shortest Path (SSSP)** | Shortest paths from one source to all vertices |
| **Relaxation** | Testing if path through u to v improves d[v] |
| **Finalized Vertex** | Vertex in S with confirmed shortest distance |
| **Priority Queue** | Data structure supporting Extract-Min and Decrease-Key |
| **Greedy Choice** | Always pick closest unvisited vertex |
| **Optimal Substructure** | Shortest path contains shortest subpaths |

## 6. Visual Learning

**TABLE: Dijkstra vs Other Shortest Path Algorithms**
| Algorithm | Edge Weights | Time | Space | Notes |
|:---|:---|:---|:---|:---|
| **Dijkstra** | Non-negative | O(E log V) | O(V) | Greedy, one source |
| **Bellman-Ford** | Any (no neg cycles) | O(VE) | O(V) | Dynamic programming |
| **Floyd-Warshall** | Any (no neg cycles) | O(V³) | O(V²) | All pairs |
| **BFS (unweighted)** | Uniform (= 1) | O(V+E) | O(V) | Simpler, faster |

## 7. Important Properties

1. **Greedy correctness:** Only works with non-negative weights
2. **Optimal substructure:** Subpath of shortest path is also shortest
3. **No vertex revisiting:** Once in S, distance never changes
4. **Relaxation property:** d[v] ≥ true distance, converges to equality
5. **Path reconstruction:** Use predecessor array π[]

## 8. Solved Examples

**Example 1: Trace Dijkstra from vertex A**

**Graph:**
```
A--2--B--3--C
|     |     |
1     4     2
|     |     |
D--5--E--1--F
```

**Solution:**
| Step | Extract | d[A] | d[B] | d[C] | d[D] | d[E] | d[F] |
|:---|:---|:---|:---|:---|:---|:---|:---|
| 0 | - | 0 | ∞ | ∞ | ∞ | ∞ | ∞ |
| 1 | A | 0 | 2 | ∞ | 1 | ∞ | ∞ |
| 2 | D | 0 | 2 | ∞ | 1 | 6 | ∞ |
| 3 | B | 0 | 2 | 5 | 1 | 6 | ∞ |
| 4 | C | 0 | 2 | 5 | 1 | 6 | 7 |
| 5 | E | 0 | 2 | 5 | 1 | 6 | 7 |
| 6 | F | 0 | 2 | 5 | 1 | 6 | 7 |

**Paths:** A→D(1), A→B(2), A→B→C(5), A→D→E(6), A→B→C→F(7)

**Example 2: Why does Dijkstra fail with negative weights?**

Consider: A→B(5), A→C(10), B→C(-8)

Dijkstra picks B first (d[B]=5), finalizes it, then C (d[C]=10).
Correct answer: A→B→C = 5+(-8) = -3, not 10.

## 9. Lecturer Notes

* **Analogy:** Finding cheapest flights from home city to all others:
  - Start from home (source)
  - Always book the cheapest available flight to a new city (greedy)
  - Once you've found the cheapest way to a city, you're done with it
  - Won't work if airline credits exist (negative weights)

* **Common Mistakes:**
  - Using Dijkstra with negative weights
  - Forgetting to use priority queue (using set makes it O(V²))
  - Not implementing Decrease-Key properly
  - Confusing with BFS (Dijkstra for weighted, BFS for unweighted)

* **Teaching Tip:** Animate on graph, show how distances decrease and vertices get finalized

## 10. Exam-Oriented Highlights

* **V. Imp:** Complete algorithm with pseudocode
* **V. Imp:** Time complexity with different data structures
* **V. Imp:** Why non-negative weights are required
* **V. Imp:** Correctness proof using greedy choice
* **Imp:** Difference from Bellman-Ford
* **Imp:** Path reconstruction using predecessor array

## 11. Practice Problems

**Problem 1:** Run Dijkstra on a 6-vertex graph from vertex 1
**Answer:** Follow relaxation steps, maintain priority queue, trace distances

**Problem 2:** Prove or disprove: Dijkstra works correctly if exactly one edge has negative weight
**Answer:** Disprove with counter-example (depends on edge location)

## 12. Real-World Applications

1. **GPS Navigation:** Google Maps, Waze - shortest route
2. **Network Routing:** OSPF protocol in IP networks
3. **Robot Path Planning:** Navigate around obstacles
4. **Game AI:** Path-finding for NPCs
5. **Social Networks:** Finding influential users (weighted connections)

## 13. Summary

- **Dijkstra's algorithm** finds SSSP with non-negative weights
- **Greedy approach:** Always pick closest unvisited vertex
- **Correctness:** Greedy choice property + optimal substructure
- **Complexity:** O(E log V) with binary heap, O(E + V log V) with Fibonacci heap
- **Limitation:** Fails with negative weights (use Bellman-Ford instead)
- **Applications:** Navigation, routing, path planning

---

## 📑 Navigation

⬅️ [Previous: Chapter 22 - Minimum Spanning Trees](Chapter_22_Minimum_Spanning_Trees.md) | 🏠 [Home](../../README.md) | ➡️ [Next: Chapter 24 - Bellman Ford Algorithm](Chapter_24_Bellman_Ford_Algorithm.md)

---

**Master Dijkstra's - the greedy champion of shortest paths!**
