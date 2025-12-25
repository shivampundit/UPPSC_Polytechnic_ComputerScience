# Chapter 31: Travelling Salesman Problem - MCQs

## Level 1: Basic / Conceptual

**Q1. What is the Travelling Salesman Problem (TSP)?**

A. Finding the longest path visiting all cities exactly once  
B. Finding the shortest path visiting all cities exactly once and returning to the starting city  
C. Finding any path that visits some cities  
D. Finding the minimum spanning tree of cities

**Correct Answer:** B  
**Explanation:**  
TSP requires finding the shortest Hamiltonian cycle that visits each city exactly once and returns to the starting city, minimizing total travel distance.  
**Difficulty Level:** Easy

---

**Q2. The brute force approach to TSP has a time complexity of:**

A. O(n²)  
B. O(n³)  
C. O(n!)  
D. O(2^n)

**Correct Answer:** C  
**Explanation:**  
Brute force TSP examines all possible permutations of cities, resulting in (n-1)!/2 tours to check, which is O(n!) complexity.  
**Difficulty Level:** Easy

---

**Q3. TSP is classified as:**

A. P problem  
B. NP-Complete problem  
C. Polynomial-time solvable  
D. Linear-time solvable

**Correct Answer:** B  
**Explanation:**  
TSP is NP-Complete, meaning no known polynomial-time algorithm exists for the general case, and it's at least as hard as any NP problem.  
**Difficulty Level:** Easy

---

**Q4. In the metric TSP, the triangle inequality states:**

A. d(i,j) ≤ d(i,k) + d(k,j) for all cities i, j, k  
B. d(i,j) = d(j,i) for all cities i, j  
C. d(i,i) = 0 for all cities i  
D. d(i,j) ≥ 0 for all cities i, j

**Correct Answer:** A  
**Explanation:**  
The triangle inequality ensures that the direct distance between any two cities is at most the sum of distances via any intermediate city, a key property of metric TSP.  
**Difficulty Level:** Easy

---

**Q5. The Held-Karp dynamic programming algorithm for TSP has complexity:**

A. O(n²)  
B. O(n² × 2^n)  
C. O(n!)  
D. O(n³)

**Correct Answer:** B  
**Explanation:**  
Held-Karp uses DP with bitmask to track visited cities, storing O(n × 2^n) states and taking O(n) time per state, yielding O(n² × 2^n) complexity.  
**Difficulty Level:** Easy

---

**Q6. Which greedy heuristic repeatedly visits the nearest unvisited city?**

A. Christofides algorithm  
B. Nearest Neighbor heuristic  
C. 2-OPT algorithm  
D. Branch and Bound

**Correct Answer:** B  
**Explanation:**  
The Nearest Neighbor heuristic greedily selects the closest unvisited city at each step, providing a fast O(n²) approximate solution.  
**Difficulty Level:** Easy

---

**Q7. The 2-OPT improvement heuristic works by:**

A. Adding two new cities  
B. Removing two edges and reconnecting differently  
C. Doubling the tour length  
D. Finding optimal tours in 2 steps

**Correct Answer:** B  
**Explanation:**  
2-OPT iteratively removes two edges from the tour and reconnects the path in the other possible way, accepting improvements until no better solution is found.  
**Difficulty Level:** Easy

---

**Q8. Christofides algorithm guarantees an approximation ratio of:**

A. 1.0 (optimal)  
B. 1.5 for metric TSP  
C. 2.0 for metric TSP  
D. No guarantee

**Correct Answer:** B  
**Explanation:**  
Christofides algorithm provides a 3/2-approximation for metric TSP by finding an MST, adding a minimum matching on odd-degree vertices, and constructing an Eulerian tour.  
**Difficulty Level:** Easy

---

**Q9. For a TSP with n cities, the number of possible tours is:**

A. n!  
B. (n-1)!  
C. (n-1)!/2  
D. 2^n

**Correct Answer:** C  
**Explanation:**  
Fixing the starting city gives (n-1)! permutations, and since tours are symmetric (clockwise = counterclockwise), we divide by 2, yielding (n-1)!/2 distinct tours.  
**Difficulty Level:** Easy

---

**Q10. In TSP formulation, what does decision variable x_ij typically represent?**

A. Distance between cities i and j  
B. Whether edge (i,j) is included in the tour (binary 0/1)  
C. The order in which city i is visited  
D. The total tour length

**Correct Answer:** B  
**Explanation:**  
In integer programming formulations of TSP, x_ij is a binary variable that equals 1 if the tour includes the edge from city i to city j, and 0 otherwise.  
**Difficulty Level:** Easy

## Level 2: Intermediate / Application

**Q11. Given cities with distances forming a non-metric space (triangle inequality violated), which statement is true?**

A. Christofides algorithm still guarantees 1.5-approximation  
B. No constant-factor approximation exists unless P=NP  
C. Nearest Neighbor always finds optimal solution  
D. DP approach becomes polynomial-time

**Correct Answer:** B  
**Explanation:**  
For general (non-metric) TSP, no polynomial-time constant-factor approximation exists unless P=NP, making it harder than metric TSP.  
**Difficulty Level:** Medium

---

**Q12. In Held-Karp DP, the state dp[mask][i] represents:**

A. Minimum cost to visit cities in mask starting from city i  
B. Minimum cost to visit cities in mask ending at city i  
C. Maximum cost path through cities in mask  
D. Number of tours visiting cities in mask

**Correct Answer:** B  
**Explanation:**  
dp[mask][i] stores the minimum cost of visiting exactly the cities represented in the bitmask, with the tour ending at city i.  
**Difficulty Level:** Medium

---

**Q13. If TSP tour costs are {10, 15, 12, 18} for 4 candidate tours, and Nearest Neighbor gives cost 15, the approximation ratio is:**

A. 1.0  
B. 1.5  
C. 1.5  
D. Cannot determine without optimal cost

**Correct Answer:** D  
**Explanation:**  
Approximation ratio = (heuristic cost)/(optimal cost). Without knowing which tour is optimal (minimum cost = 10), we need to identify optimal=10, so ratio=15/10=1.5, but the question doesn't specify optimal.  
**Difficulty Level:** Medium

---

**Q14. Branch and Bound for TSP uses lower bounds typically computed by:**

A. Brute force on remaining cities  
B. Minimum spanning tree relaxation  
C. Random guessing  
D. Greedy selection only

**Correct Answer:** B  
**Explanation:**  
Branch and Bound prunes search space using lower bounds derived from MST or assignment problem relaxations, which are easier to compute than the full TSP.  
**Difficulty Level:** Medium

---

**Q15. In TSP with 10 cities, Held-Karp algorithm stores how many DP states?**

A. 10  
B. 100  
C. 1024  
D. 10 × 2^10 = 10240

**Correct Answer:** D  
**Explanation:**  
The state space has 2^n possible subsets of cities and n possible ending cities, giving n × 2^n = 10 × 1024 = 10240 states.  
**Difficulty Level:** Medium

---

**Q16. When applying 2-OPT, if swapping edges (i,i+1) and (j,j+1) improves the tour, the new cost formula is:**

A. old_cost - d(i,i+1) - d(j,j+1) + d(i,j) + d(i+1,j+1)  
B. old_cost + d(i,j) + d(i+1,j+1)  
C. old_cost - d(i,j) - d(i+1,j+1)  
D. old_cost × 2

**Correct Answer:** A  
**Explanation:**  
2-OPT removes edges (i,i+1) and (j,j+1) and adds edges (i,j) and (i+1,j+1), so Δcost = -d(i,i+1) - d(j,j+1) + d(i,j) + d(i+1,j+1).  
**Difficulty Level:** Medium

---

**Q17. For symmetric TSP with n=5 cities, the adjacency matrix size and number of unique distances are:**

A. 5×5 matrix, 25 distances  
B. 5×5 matrix, 10 distances  
C. 5×5 matrix, 5 distances  
D. 25×25 matrix, 10 distances

**Correct Answer:** B  
**Explanation:**  
Symmetric TSP has d(i,j)=d(j,i) and d(i,i)=0, so unique distances = n(n-1)/2 = 5×4/2 = 10 stored in a 5×5 matrix.  
**Difficulty Level:** Medium

---

**Q18. Nearest Neighbor heuristic for TSP has worst-case approximation ratio:**

A. 1.5  
B. 2.0  
C. Unbounded (can be arbitrarily bad)  
D. O(log n)

**Correct Answer:** C  
**Explanation:**  
Nearest Neighbor has no bounded approximation guarantee; pathological instances exist where it produces solutions arbitrarily worse than optimal.  
**Difficulty Level:** Medium

---

**Q19. Subtour elimination constraints in TSP integer programming ensure:**

A. No disconnected subtours exist  
B. All edges have positive weights  
C. Tour visits at most n cities  
D. Triangle inequality holds

**Correct Answer:** A  
**Explanation:**  
Subtour elimination constraints prevent solutions with multiple disconnected cycles, ensuring a single connected tour visiting all cities.  
**Difficulty Level:** Medium

---

**Q20. If a TSP instance has distances d(i,j) = |x_i - x_j| + |y_i - y_j| (Manhattan distance), it is:**

A. Non-metric TSP  
B. Metric TSP  
C. Euclidean TSP  
D. Asymmetric TSP

**Correct Answer:** B  
**Explanation:**  
Manhattan distance satisfies the triangle inequality and symmetry, making it a metric TSP (specifically, L₁ metric), though not Euclidean (L₂).  
**Difficulty Level:** Medium

## Level 3: Advanced / Analytical

**Q21. Prove that finding a 1.0-approximation for general TSP is NP-hard:**

A. Reduce from Hamiltonian Cycle problem  
B. Reduce from Knapsack problem  
C. Use greedy algorithm  
D. Apply divide and conquer

**Correct Answer:** A  
**Explanation:**  
If we could solve general TSP within any constant factor, we could solve Hamiltonian Cycle (NP-Complete) by setting edge weights to 1 (present) or M (absent, large M), so 1.0-approximation is NP-hard.  
**Difficulty Level:** Hard

---

**Q22. In Held-Karp DP recurrence, dp[mask][i] = min over all j in mask (dp[mask\{i}][j] + d[j][i]). What is the base case?**

A. dp[{0}][0] = 0  
B. dp[full_mask][0] = minimum tour cost  
C. dp[{0,i}][i] = d[0][i] for all i  
D. dp[empty][i] = ∞

**Correct Answer:** C  
**Explanation:**  
Base case: starting from city 0, visiting only city 0 and city i, ending at i, costs dp[{0,i}][i] = d[0][i].  
**Difficulty Level:** Hard

---

**Q23. Lin-Kernighan heuristic generalizes 2-OPT by:**

A. Using 3-OPT only  
B. Adaptively choosing variable number of edges to swap (k-OPT with variable k)  
C. Running 2-OPT twice  
D. Using genetic algorithms

**Correct Answer:** B  
**Explanation:**  
Lin-Kernighan is a sophisticated local search that dynamically determines the number of edges to swap, exploring beyond fixed 2-OPT or 3-OPT moves.  
**Difficulty Level:** Hard

---

**Q24. If a metric TSP has optimal cost OPT, Christofides algorithm cost CC satisfies:**

A. CC ≤ 1.5 × OPT  
B. CC ≥ 1.5 × OPT  
C. CC = OPT  
D. CC ≤ 2 × OPT always, 1.5 sometimes

**Correct Answer:** A  
**Explanation:**  
Christofides provides a proven 1.5-approximation: the algorithm's tour cost is at most 1.5 times the optimal tour cost for metric TSP.  
**Difficulty Level:** Hard

---

**Q25. For TSP with n cities, the space complexity of Held-Karp algorithm is:**

A. O(n!)  
B. O(n × 2^n)  
C. O(n²)  
D. O(2^n)

**Correct Answer:** B  
**Explanation:**  
Held-Karp stores dp[mask][i] for each of 2^n subsets and n possible ending cities, requiring O(n × 2^n) space.  
**Difficulty Level:** Hard

---

**Q26. In the assignment problem relaxation of TSP, why is the lower bound often weak?**

A. It allows disconnected subtours  
B. It uses too much memory  
C. It takes exponential time  
D. It requires triangle inequality

**Correct Answer:** A  
**Explanation:**  
Assignment problem relaxation finds minimum cost perfect matching, which may contain multiple disconnected cycles (subtours), thus underestimating the true TSP tour cost.  
**Difficulty Level:** Hard

---

**Q27. Given a TSP instance, if we solve its MST and use twice the MST cost, this is a:**

A. 1-approximation  
B. 2-approximation for metric TSP  
C. Exact algorithm  
D. No guarantee

**Correct Answer:** B  
**Explanation:**  
For metric TSP, MST cost ≤ OPT (since removing any edge from optimal tour gives spanning tree). Doubling MST edges creates Eulerian graph; shortcutting gives a tour with cost ≤ 2×MST ≤ 2×OPT.  
**Difficulty Level:** Hard

---

**Q28. The Concorde TSP solver uses:**

A. Only nearest neighbor  
B. Branch and cut with sophisticated cutting planes  
C. Pure brute force  
D. Genetic algorithm only

**Correct Answer:** B  
**Explanation:**  
Concorde is a state-of-the-art exact TSP solver using branch-and-cut methods with advanced cutting plane techniques to solve large instances optimally.  
**Difficulty Level:** Hard

---

**Q29. If TSP distances satisfy d(i,j) ∈ {1, 2}, the problem is:**

A. Polynomial-time solvable  
B. Still NP-Complete  
C. Solvable in O(n²)  
D. Trivial

**Correct Answer:** B  
**Explanation:**  
Even with restricted distances {1,2}, TSP remains NP-Complete. The Hamiltonian Cycle problem (NP-Complete) reduces to this restricted case.  
**Difficulty Level:** Hard

---

**Q30. Analyze: For random Euclidean TSP instances with n cities uniformly distributed in a unit square, the expected optimal tour length grows as:**

A. O(√n)  
B. O(n)  
C. O(n log n)  
D. O(n²)

**Correct Answer:** A  
**Explanation:**  
Beardwood-Halton-Hammersley theorem proves that for random Euclidean TSP in a unit square, expected optimal tour length ≈ β√n where β is a constant ≈ 0.7124.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 30](Chapter_30_Backtracking.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 32](Chapter_32_Graph_Coloring.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
