# Chapter 34: Hamiltonian Cycles - MCQs

## Level 1: Basic / Conceptual

**Q1. What is a Hamiltonian Cycle?**

A. A cycle that visits every edge exactly once  
B. A cycle that visits every vertex exactly once and returns to the starting vertex  
C. A cycle that visits some vertices multiple times  
D. Any cycle in a graph

**Correct Answer:** B  
**Explanation:**  
A Hamiltonian cycle is a path that visits each vertex exactly once and returns to the starting vertex, forming a cycle.  
**Difficulty Level:** Easy

---

**Q2. A Hamiltonian Path is:**

A. A path visiting every vertex exactly once (not necessarily a cycle)  
B. Same as Hamiltonian Cycle  
C. A path visiting every edge exactly once  
D. The shortest path between two vertices

**Correct Answer:** A  
**Explanation:**  
A Hamiltonian path visits all vertices exactly once but doesn't require returning to the start, unlike a Hamiltonian cycle.  
**Difficulty Level:** Easy

---

**Q3. Determining if a graph has a Hamiltonian Cycle is:**

A. P problem  
B. NP-Complete problem  
C. Solvable in O(n) time  
D. Solvable in O(n log n) time

**Correct Answer:** B  
**Explanation:**  
The Hamiltonian Cycle problem is NP-Complete; no known polynomial-time algorithm exists, though verification is polynomial.  
**Difficulty Level:** Easy

---

**Q4. Dirac's Theorem states that if every vertex has degree at least n/2 (n ≥ 3), then:**

A. Graph has an Euler cycle  
B. Graph has a Hamiltonian cycle  
C. Graph is planar  
D. Graph is bipartite

**Correct Answer:** B  
**Explanation:**  
Dirac's Theorem (1952) guarantees a Hamiltonian cycle when each vertex degree ≥ n/2 in a graph with n ≥ 3 vertices.  
**Difficulty Level:** Easy

---

**Q5. Ore's Theorem states that if deg(u) + deg(v) ≥ n for every non-adjacent pair u,v (n ≥ 3), then:**

A. Graph is connected  
B. Graph has a Hamiltonian cycle  
C. Graph is complete  
D. Graph is acyclic

**Correct Answer:** B  
**Explanation:**  
Ore's Theorem (1960) generalizes Dirac's: if sum of degrees of every non-adjacent pair ≥ n, the graph is Hamiltonian.  
**Difficulty Level:** Easy

---

**Q6. Every complete graph K_n (n ≥ 3) has:**

A. No Hamiltonian cycle  
B. Exactly one Hamiltonian cycle  
C. (n-1)!/2 distinct Hamiltonian cycles  
D. n Hamiltonian cycles

**Correct Answer:** C  
**Explanation:**  
In K_n, fix a starting vertex, arrange remaining n-1 vertices in (n-1)! ways, divide by 2 for clockwise/counterclockwise, giving (n-1)!/2 cycles.  
**Difficulty Level:** Easy

---

**Q7. The relationship between Hamiltonian Cycle and TSP is:**

A. Unrelated problems  
B. Hamiltonian Cycle is a special case of TSP  
C. TSP is easier than Hamiltonian Cycle  
D. They are identical problems

**Correct Answer:** B  
**Explanation:**  
TSP generalizes Hamiltonian Cycle: HC asks if any cycle exists, TSP finds the minimum-cost cycle. HC reduces to TSP with unit weights.  
**Difficulty Level:** Easy

---

**Q8. The backtracking algorithm for Hamiltonian Cycle has worst-case complexity:**

A. O(n)  
B. O(n²)  
C. O(n!)  
D. O(log n)

**Correct Answer:** C  
**Explanation:**  
Backtracking explores permutations of vertices, leading to O(n!) worst-case time complexity, though pruning reduces average case.  
**Difficulty Level:** Easy

---

**Q9. A cycle graph C_n (n ≥ 3) has how many Hamiltonian cycles?**

A. 0  
B. 1  
C. 2  
D. n

**Correct Answer:** B  
**Explanation:**  
A cycle graph has exactly one Hamiltonian cycle (the cycle itself, considering clockwise/counterclockwise as the same).  
**Difficulty Level:** Easy

---

**Q10. For a graph to have a Hamiltonian cycle, it must be:**

A. Complete  
B. Connected  
C. Planar  
D. Bipartite

**Correct Answer:** B  
**Explanation:**  
A Hamiltonian cycle requires visiting all vertices, so the graph must be connected. However, connectedness alone doesn't guarantee a Hamiltonian cycle.  
**Difficulty Level:** Easy

## Level 2: Intermediate / Application

**Q11. In backtracking for Hamiltonian Cycle, we prune when:**

A. All vertices are visited  
B. Current vertex has no unvisited adjacent vertex (and not all vertices visited yet)  
C. Graph becomes disconnected  
D. Never prune

**Correct Answer:** B  
**Explanation:**  
Pruning occurs when we reach a dead end: current vertex has no unvisited neighbors, but we haven't visited all vertices yet.  
**Difficulty Level:** Medium

---

**Q12. For a graph with n vertices, if we find a Hamiltonian path, we can check for Hamiltonian cycle by:**

A. Verifying edge between path's endpoints exists  
B. Recalculating from scratch  
C. Always impossible  
D. Random guessing

**Correct Answer:** A  
**Explanation:**  
A Hamiltonian path becomes a cycle if an edge connects its start and end vertices, closing the path into a cycle.  
**Difficulty Level:** Medium

---

**Q13. The Petersen graph:**

A. Has a Hamiltonian cycle  
B. Has a Hamiltonian path but no cycle  
C. Has neither Hamiltonian path nor cycle  
D. Is not connected

**Correct Answer:** B  
**Explanation:**  
The Petersen graph is non-Hamiltonian (no HC) but does contain Hamiltonian paths, making it a classic counterexample.  
**Difficulty Level:** Medium

---

**Q14. If a graph has a vertex of degree 1, can it have a Hamiltonian cycle?**

A. Yes, always  
B. No, never  
C. Only if it's a tree  
D. Depends on other vertices

**Correct Answer:** B  
**Explanation:**  
A degree-1 vertex has only one edge. A Hamiltonian cycle requires entering and exiting each vertex, needing degree ≥ 2 for all vertices.  
**Difficulty Level:** Medium

---

**Q15. In a bipartite graph G = (X ∪ Y, E) with |X| ≠ |Y|, can a Hamiltonian cycle exist?**

A. Yes, always  
B. No, never  
C. Only if |X| = |Y|  
D. Depends on edges

**Correct Answer:** C  
**Explanation:**  
Bipartite Hamiltonian cycles alternate between X and Y, requiring equal cardinality |X| = |Y|. Unequal sizes make it impossible.  
**Difficulty Level:** Medium

---

**Q16. The Hamiltonian Path problem is:**

A. Easier than Hamiltonian Cycle  
B. Same difficulty as Hamiltonian Cycle (both NP-Complete)  
C. Polynomial-time solvable  
D. Undecidable

**Correct Answer:** B  
**Explanation:**  
Both Hamiltonian Path and Hamiltonian Cycle are NP-Complete; they can be reduced to each other polynomially.  
**Difficulty Level:** Medium

---

**Q17. To reduce Hamiltonian Cycle to Hamiltonian Path:**

A. Remove any vertex  
B. Split a vertex v into v' and v'' with appropriate edges  
C. Add edges randomly  
D. Cannot be done

**Correct Answer:** B  
**Explanation:**  
Select vertex v, create v' and v'', connect v' to v's neighbors except one, v'' to the other neighbor. HP from v' to v'' gives HC in original graph.  
**Difficulty Level:** Medium

---

**Q18. Which graph class always has a Hamiltonian cycle?**

A. All connected graphs  
B. Complete graphs K_n (n ≥ 3)  
C. All planar graphs  
D. All trees

**Correct Answer:** B  
**Explanation:**  
Complete graphs K_n (n ≥ 3) always have Hamiltonian cycles since every vertex connects to all others, satisfying Dirac's and Ore's theorems.  
**Difficulty Level:** Medium

---

**Q19. The adjacency matrix approach for checking Hamiltonian cycle using backtracking requires:**

A. O(1) space  
B. O(n) space  
C. O(n²) space  
D. O(n!) space

**Correct Answer:** C  
**Explanation:**  
Storing the graph as an adjacency matrix requires O(n²) space, plus O(n) for visited array and path, dominated by O(n²).  
**Difficulty Level:** Medium

---

**Q20. A necessary condition for Hamiltonian cycle is that graph:**

A. Is 2-connected (remains connected after removing any vertex)  
B. Has odd number of vertices  
C. Is planar  
D. Has chromatic number 2

**Correct Answer:** A  
**Explanation:**  
Hamiltonian graphs must be 2-connected (no cut vertex), as removing a vertex from the cycle keeps the rest connected. Not sufficient though.  
**Difficulty Level:** Medium

## Level 3: Advanced / Analytical

**Q21. Prove Dirac's Theorem: If deg(v) ≥ n/2 for all v in G (n ≥ 3), then G is Hamiltonian. The proof uses:**

A. Constructing longest path and showing it forms a cycle  
B. Induction on number of vertices  
C. Greedy algorithm  
D. Divide and conquer

**Correct Answer:** A  
**Explanation:**  
Proof: Take longest path P. If P doesn't form HC, use degree condition to show a longer path exists (contradiction), thus P must be HC.  
**Difficulty Level:** Hard

---

**Q22. The Bondy-Chvátal Theorem states: Adding edges between non-adjacent vertices u,v with deg(u)+deg(v) ≥ n preserves:**

A. Planarity  
B. Bipartiteness  
C. Hamiltonicity (graph is Hamiltonian iff closure is)  
D. Tree structure

**Correct Answer:** C  
**Explanation:**  
Bondy-Chvátal: Repeatedly add edges between non-adjacent u,v with deg(u)+deg(v)≥n until no more possible. Original has HC iff closure has HC.  
**Difficulty Level:** Hard

---

**Q23. Hypercube graph Q_n (n-dimensional hypercube) has:**

A. No Hamiltonian cycle  
B. Hamiltonian cycle for all n ≥ 2  
C. Hamiltonian cycle only for even n  
D. Hamiltonian cycle only for n = 3

**Correct Answer:** B  
**Explanation:**  
Hypercube Q_n is Hamiltonian for all n ≥ 2. Gray code construction provides an explicit Hamiltonian cycle.  
**Difficulty Level:** Hard

---

**Q24. To prove Hamiltonian Cycle is NP-Complete, we reduce from:**

A. Traveling Salesman  
B. Vertex Cover  
C. 3-SAT or Directed Hamiltonian Cycle  
D. Sorting

**Correct Answer:** C  
**Explanation:**  
Standard NP-completeness proof reduces from 3-SAT (Cook's theorem) or Directed HC. First prove Directed HC is NP-Complete, then reduce to undirected.  
**Difficulty Level:** Hard

---

**Q25. The Grinberg Theorem provides a necessary condition for planar Hamiltonian graphs. For a planar graph with face degrees f_k, it states:**

A. Sum of face degrees is constant  
B. Σ(k-2)(f_k_inside - f_k_outside) = 0 for any HC  
C. All faces must be triangles  
D. Graph must be 3-connected

**Correct Answer:** B  
**Explanation:**  
Grinberg's Theorem: For planar HC, Σ(k-2)(f^i_k - f^o_k) = 0, where f^i_k, f^o_k are k-sided faces inside/outside cycle. Useful for proving non-Hamiltonicity.  
**Difficulty Level:** Hard

---

**Q26. The Tutte graph is a counterexample showing:**

A. All 3-connected planar graphs are Hamiltonian (FALSE)  
B. All cubic graphs are Hamiltonian (FALSE)  
C. All bipartite graphs are Hamiltonian (FALSE)  
D. Dirac's theorem is wrong (FALSE)

**Correct Answer:** A  
**Explanation:**  
Tutte's graph is 3-connected and planar but non-Hamiltonian, disproving Tait's conjecture that all 3-connected cubic planar graphs are Hamiltonian.  
**Difficulty Level:** Hard

---

**Q27. In the decision version, Hamiltonian Cycle is in:**

A. P only  
B. NP but not NP-Complete  
C. NP-Complete  
D. EXPTIME but not NP

**Correct Answer:** C  
**Explanation:**  
HC is in NP (polynomial verification) and NP-Hard (all NP problems reduce to it), making it NP-Complete.  
**Difficulty Level:** Hard

---

**Q28. Dynamic programming for Hamiltonian Cycle (Held-Karp style) has complexity:**

A. O(n²)  
B. O(n² × 2^n)  
C. O(n!)  
D. O(n³)

**Correct Answer:** B  
**Explanation:**  
DP with bitmask: dp[mask][v] stores whether there's a path visiting vertices in mask ending at v. O(2^n) states × O(n²) transitions = O(n² × 2^n).  
**Difficulty Level:** Hard

---

**Q29. For random graphs G(n, p) where p = c/n, the threshold for Hamiltonicity occurs around:**

A. c = 0.5  
B. c = 1  
C. c = log n / n  
D. c → ∞

**Correct Answer:** D  
**Explanation:**  
For random graphs, Hamiltonicity threshold occurs when connectivity and minimum degree 2 conditions are met, typically requiring p >> log(n)/n.  
**Difficulty Level:** Hard

---

**Q30. The Longest Path problem (finding maximum length simple path) relates to Hamiltonian Path as:**

A. Identical problems  
B. Longest Path is NP-Hard, Hamiltonian Path is its decision version  
C. Longest Path is easier  
D. Unrelated problems

**Correct Answer:** B  
**Explanation:**  
Hamiltonian Path asks if a path of length n-1 exists (decision). Longest Path is the optimization version (NP-Hard), at least as hard.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 33](Chapter_33_n_Queen_Problem.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 35](Chapter_35_Sum_of_Subsets.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
