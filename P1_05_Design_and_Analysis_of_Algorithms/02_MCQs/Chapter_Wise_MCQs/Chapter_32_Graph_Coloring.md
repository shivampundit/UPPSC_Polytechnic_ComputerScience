# Chapter 32: Graph Coloring - MCQs

## Level 1: Basic / Conceptual

**Q1. What is Graph Coloring?**

A. Coloring vertices such that adjacent vertices have the same color  
B. Coloring vertices such that no two adjacent vertices have the same color  
C. Coloring all vertices with one color  
D. Coloring edges instead of vertices

**Correct Answer:** B  
**Explanation:**  
Graph coloring assigns colors to vertices such that no two adjacent vertices share the same color, a fundamental constraint satisfaction problem.  
**Difficulty Level:** Easy

---

**Q2. The chromatic number χ(G) of a graph is:**

A. The maximum number of colors used  
B. The minimum number of colors needed to properly color the graph  
C. The number of vertices in the graph  
D. The number of edges in the graph

**Correct Answer:** B  
**Explanation:**  
Chromatic number is the smallest number of colors required to color the graph's vertices such that no two adjacent vertices have the same color.  
**Difficulty Level:** Easy

---

**Q3. Determining the chromatic number of a graph is:**

A. P problem  
B. NP-Complete problem  
C. Solvable in O(n) time  
D. Solvable in O(log n) time

**Correct Answer:** B  
**Explanation:**  
Determining whether a graph can be k-colored (for k≥3) is NP-Complete, making chromatic number computation NP-hard.  
**Difficulty Level:** Easy

---

**Q4. The chromatic number of a complete graph K_n is:**

A. 1  
B. 2  
C. n  
D. n-1

**Correct Answer:** C  
**Explanation:**  
In a complete graph, every vertex is adjacent to every other vertex, so each vertex needs a unique color, giving χ(K_n) = n.  
**Difficulty Level:** Easy

---

**Q5. A bipartite graph has chromatic number:**

A. 1  
B. 2  
C. 3  
D. Depends on the graph

**Correct Answer:** B  
**Explanation:**  
Bipartite graphs can be 2-colored by assigning different colors to the two independent vertex sets, so χ(G) = 2 (or 1 if no edges).  
**Difficulty Level:** Easy

---

**Q6. The Four Color Theorem states that:**

A. Any planar graph can be colored with at most 4 colors  
B. Any graph can be colored with exactly 4 colors  
C. Only planar graphs need 4 colors  
D. Complete graphs need 4 colors

**Correct Answer:** A  
**Explanation:**  
The Four Color Theorem (proven in 1976) guarantees that any planar graph's vertices can be colored using at most 4 colors with no adjacent vertices sharing colors.  
**Difficulty Level:** Easy

---

**Q7. The greedy coloring algorithm has time complexity:**

A. O(V)  
B. O(V + E)  
C. O(V²)  
D. O(V!)

**Correct Answer:** B  
**Explanation:**  
Greedy coloring processes each vertex once and checks its neighbors' colors, resulting in O(V + E) time complexity for adjacency list representation.  
**Difficulty Level:** Easy

---

**Q8. For a cycle graph C_n with n vertices, the chromatic number is:**

A. 2 if n is even, 3 if n is odd  
B. Always 2  
C. Always 3  
D. Always n

**Correct Answer:** A  
**Explanation:**  
Even cycles can be 2-colored alternately, while odd cycles require 3 colors to avoid adjacent vertices with the same color.  
**Difficulty Level:** Easy

---

**Q9. The Welsh-Powell algorithm orders vertices by:**

A. Increasing degree  
B. Decreasing degree  
C. Alphabetical order  
D. Random order

**Correct Answer:** B  
**Explanation:**  
Welsh-Powell sorts vertices in decreasing order of degree before applying greedy coloring, often producing better results than arbitrary ordering.  
**Difficulty Level:** Easy

---

**Q10. If a graph has maximum degree Δ, the chromatic number satisfies:**

A. χ(G) = Δ  
B. χ(G) ≤ Δ  
C. χ(G) ≤ Δ + 1  
D. χ(G) = 2Δ

**Correct Answer:** C  
**Explanation:**  
By greedy coloring, we need at most Δ + 1 colors since each vertex has at most Δ neighbors, leaving at least one color available from Δ + 1 colors.  
**Difficulty Level:** Easy

## Level 2: Intermediate / Application

**Q11. Given a graph where greedy coloring uses 5 colors but optimal is 3, this demonstrates:**

A. Greedy is always optimal  
B. Greedy can produce suboptimal solutions  
C. The graph is uncolorable  
D. Chromatic number is 5

**Correct Answer:** B  
**Explanation:**  
Greedy coloring is a heuristic that doesn't guarantee optimal results; vertex ordering significantly affects the number of colors used.  
**Difficulty Level:** Medium

---

**Q12. For a planar graph, the chromatic number is at most:**

A. 2  
B. 3  
C. 4  
D. 5

**Correct Answer:** C  
**Explanation:**  
The Four Color Theorem guarantees χ(G) ≤ 4 for any planar graph, though some planar graphs may need fewer colors.  
**Difficulty Level:** Medium

---

**Q13. The edge chromatic number (chromatic index) is:**

A. Number of colors needed to color vertices  
B. Number of colors needed to color edges so adjacent edges have different colors  
C. Always equal to vertex chromatic number  
D. Always 2

**Correct Answer:** B  
**Explanation:**  
Edge chromatic number χ'(G) is the minimum colors needed to color edges such that edges sharing a vertex have different colors.  
**Difficulty Level:** Medium

---

**Q14. Vizing's Theorem states that for edge chromatic number χ'(G) and maximum degree Δ:**

A. χ'(G) = Δ  
B. Δ ≤ χ'(G) ≤ Δ + 1  
C. χ'(G) = 2Δ  
D. χ'(G) ≤ Δ

**Correct Answer:** B  
**Explanation:**  
Vizing's Theorem proves that edge chromatic number is either Δ or Δ + 1, classifying graphs as Class 1 or Class 2 respectively.  
**Difficulty Level:** Medium

---

**Q15. A graph is k-colorable if and only if:**

A. It has k vertices  
B. It has a valid k-coloring assignment  
C. It is bipartite  
D. k = n

**Correct Answer:** B  
**Explanation:**  
A graph is k-colorable if there exists an assignment of k colors to vertices such that no two adjacent vertices share the same color.  
**Difficulty Level:** Medium

---

**Q16. In backtracking for graph coloring, pruning occurs when:**

A. All colors are assigned  
B. Current partial assignment cannot lead to valid solution  
C. Graph becomes disconnected  
D. Number of vertices decreases

**Correct Answer:** B  
**Explanation:**  
Backtracking prunes branches when a partial coloring violates constraints (adjacent vertices with same color), avoiding futile exploration.  
**Difficulty Level:** Medium

---

**Q17. The chromatic polynomial P(G,k) represents:**

A. Number of ways to properly color graph G with exactly k colors  
B. Number of ways to properly color graph G with at most k colors  
C. Minimum colors needed  
D. Maximum colors needed

**Correct Answer:** B  
**Explanation:**  
Chromatic polynomial P(G,k) counts the number of proper k-colorings using at most k colors, where P(G,k) > 0 iff χ(G) ≤ k.  
**Difficulty Level:** Medium

---

**Q18. Brooks' Theorem states that χ(G) ≤ Δ unless:**

A. G is a complete graph or odd cycle  
B. G is bipartite  
C. G is planar  
D. G is acyclic

**Correct Answer:** A  
**Explanation:**  
Brooks' Theorem: For connected graph (not complete or odd cycle), χ(G) ≤ Δ. Exceptions: K_n needs n colors, odd cycles need 3.  
**Difficulty Level:** Medium

---

**Q19. Graph coloring has practical applications in:**

A. Register allocation in compilers  
B. Scheduling problems  
C. Map coloring  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Graph coloring models register allocation (interference graphs), exam scheduling (conflict graphs), frequency assignment, and map coloring.  
**Difficulty Level:** Medium

---

**Q20. If a graph G has chromatic number 2, then G is:**

A. Complete  
B. Bipartite  
C. A tree  
D. Planar

**Correct Answer:** B  
**Explanation:**  
A graph is 2-colorable if and only if it is bipartite (contains no odd cycles), as the two colors correspond to the two independent vertex sets.  
**Difficulty Level:** Medium

## Level 3: Advanced / Analytical

**Q21. The clique number ω(G) and chromatic number χ(G) satisfy:**

A. χ(G) = ω(G) always  
B. χ(G) ≥ ω(G) always  
C. χ(G) ≤ ω(G) always  
D. No relation exists

**Correct Answer:** B  
**Explanation:**  
Since a clique of size k requires k colors, χ(G) ≥ ω(G). However, χ(G) can be arbitrarily larger (e.g., Mycielski graphs have ω=2 but arbitrarily large χ).  
**Difficulty Level:** Hard

---

**Q22. For chromatic polynomial P(G,k) = k(k-1)^(n-1), the graph G is:**

A. Complete graph  
B. Tree with n vertices  
C. Cycle  
D. Empty graph

**Correct Answer:** B  
**Explanation:**  
Trees have chromatic polynomial P(T,k) = k(k-1)^(n-1): choose k colors for root, then k-1 for each of n-1 remaining vertices.  
**Difficulty Level:** Hard

---

**Q23. The Mycielski construction creates graphs that:**

A. Are triangle-free but have arbitrarily large chromatic number  
B. Are always 2-colorable  
C. Have chromatic number equal to clique number  
D. Are always planar

**Correct Answer:** A  
**Explanation:**  
Mycielski's construction produces triangle-free graphs (no K_3) with chromatic number increasing arbitrarily, showing χ(G) can exceed ω(G) significantly.  
**Difficulty Level:** Hard

---

**Q24. For a graph G with n vertices and m edges, if m > ⌊(k-1)n/2⌋, then:**

A. χ(G) > k  
B. χ(G) ≤ k  
C. χ(G) = k  
D. Graph is k-colorable

**Correct Answer:** A  
**Explanation:**  
If G is k-colorable, each color class is independent (at most n/k vertices), so m ≤ ⌊(k-1)n/2⌋. Contrapositive: if m exceeds this, χ(G) > k.  
**Difficulty Level:** Hard

---

**Q25. DSatur (Degree of Saturation) algorithm chooses next vertex to color based on:**

A. Highest degree  
B. Lowest degree  
C. Most colors used by neighbors  
D. Random selection

**Correct Answer:** C  
**Explanation:**  
DSatur selects the vertex with highest saturation degree (number of different colors already assigned to neighbors), often outperforming Welsh-Powell.  
**Difficulty Level:** Hard

---

**Q26. The complexity of deciding k-colorability for fixed k=3 is:**

A. O(n)  
B. O(n²)  
C. NP-Complete  
D. Polynomial

**Correct Answer:** C  
**Explanation:**  
3-coloring is NP-Complete (proven by reduction from SAT). Note: 2-coloring is polynomial (bipartiteness testing via BFS/DFS).  
**Difficulty Level:** Hard

---

**Q27. Greedy coloring on a graph with vertex order v1,v2,...,vn uses at most how many colors?**

A. Exactly Δ colors  
B. At most 1 + max_i(min{deg(v_i), i-1}) colors  
C. Exactly n colors  
D. At most 2 colors

**Correct Answer:** B  
**Explanation:**  
When coloring vertex v_i, it has at most min{deg(v_i), i-1} already-colored neighbors, so needs at most 1 + max_i(min{deg(v_i), i-1}) colors total.  
**Difficulty Level:** Hard

---

**Q28. The chromatic number of the Petersen graph is:**

A. 2  
B. 3  
C. 4  
D. 5

**Correct Answer:** B  
**Explanation:**  
The Petersen graph is 3-chromatic: it has odd cycles (not bipartite, so χ ≥ 3) but can be 3-colored, and contains no K_4.  
**Difficulty Level:** Hard

---

**Q29. For interval graphs, chromatic number equals:**

A. Always 2  
B. Clique number ω(G)  
C. Number of vertices  
D. Maximum degree + 1

**Correct Answer:** B  
**Explanation:**  
Interval graphs are perfect graphs where χ(G) = ω(G). Greedy coloring with intervals sorted by left endpoint achieves optimal coloring.  
**Difficulty Level:** Hard

---

**Q30. The Strong Perfect Graph Theorem characterizes perfect graphs (χ(H) = ω(H) for all induced subgraphs H) as:**

A. Graphs with no induced odd cycles  
B. Graphs with no induced C_2k+1 or its complement for k ≥ 2  
C. All planar graphs  
D. All bipartite graphs

**Correct Answer:** B  
**Explanation:**  
Strong Perfect Graph Theorem (Chudnovsky et al., 2006): G is perfect iff neither G nor its complement contains an induced odd cycle of length ≥ 5.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 31](Chapter_31_Travelling_Salesman_Problem.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 33](Chapter_33_n_Queen_Problem.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
