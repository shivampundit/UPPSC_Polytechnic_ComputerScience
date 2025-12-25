# Chapter 40: Approximation Algorithms - MCQs

## Level 1: Basic / Conceptual

**Q1. Approximation ratio ρ for minimization is defined as:**

A. ρ = ALG/OPT ≥ 1  
B. ρ = OPT/ALG ≥ 1  
C. ρ = |ALG−OPT|  
D. ρ = ALG + OPT

**Correct Answer:** A  
**Explanation:** For minimization, solution cost is at most ρ times optimal.  
**Difficulty Level:** Easy

---

**Q2. A PTAS provides:**

A. A fixed constant-factor approximation  
B. For any ε>0, a (1+ε)-approx in time poly(n) for fixed ε  
C. An FPT algorithm  
D. An exact algorithm

**Correct Answer:** B  
**Explanation:** Polynomial in n for each fixed ε; not necessarily polynomial in 1/ε.  
**Difficulty Level:** Easy

---

**Q3. For Vertex Cover, a simple 2-approx algorithm is:**

A. Pick highest-degree vertex repeatedly  
B. Repeatedly pick any uncovered edge and add both endpoints  
C. MST-based  
D. Random walk

**Correct Answer:** B  
**Explanation:** Edge picking yields a 2-approx via matching argument.  
**Difficulty Level:** Easy

---

**Q4. Metric TSP admits a:**

A. 2-approximation via doubling MST (or 1.5 via Christofides)  
B. PTAS  
C. FPTAS  
D. No approximation

**Correct Answer:** A  
**Explanation:** Triangle inequality enables constant-factor approximations.  
**Difficulty Level:** Easy

---

**Q5. Set Cover has a well-known approximation ratio of:**

A. O(1)  
B. O(log n) via greedy  
C. O(√n)  
D. 2

**Correct Answer:** B  
**Explanation:** Greedy achieves H_n ≈ ln n + O(1) factor.  
**Difficulty Level:** Easy

---

**Q6. An FPTAS is stronger than PTAS because:**

A. Time polynomial in both n and 1/ε  
B. Requires exponential in 1/ε  
C. Uses randomness  
D. Is exact

**Correct Answer:** A  
**Explanation:** FPTAS scales polynomially with inverse accuracy parameter.  
**Difficulty Level:** Easy

---

**Q7. For MAX-SAT, a simple randomized algorithm achieves:**

A. 1/2-approx  
B. 3/4-approx in expectation  
C. 2-approx  
D. PTAS

**Correct Answer:** B  
**Explanation:** Random assignment satisfies at least half clauses in expectation; better bounds exist per variant.  
**Difficulty Level:** Easy

---

**Q8. Rounding linear programming (LP) relaxations is a common technique in:**

A. Approximation algorithms  
B. Dynamic programming  
C. MST  
D. BFS

**Correct Answer:** A  
**Explanation:** LP relaxations guide near-optimal integral solutions.  
**Difficulty Level:** Easy

---

**Q9. For Knapsack, there exists:**

A. No approximation  
B. An FPTAS  
C. Only PTAS  
D. Only 2-approx

**Correct Answer:** B  
**Explanation:** Value scaling yields FPTAS for 0/1 knapsack.  
**Difficulty Level:** Easy

---

**Q10. Hardness of approximation often relies on:**

A. PCP theorem and gap reductions  
B. BFS  
C. Dijkstra  
D. MST

**Correct Answer:** A  
**Explanation:** PCP connects NP with inapproximability thresholds.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. The 2-approx for metric TSP via MST doubling forms a tour by:**

A. Preorder traversal of MST after doubling edges  
B. Random walk  
C. DFS on original graph  
D. Matching

**Correct Answer:** A  
**Explanation:** Doubling ensures Eulerian; shortcutting yields feasible tour.  
**Difficulty Level:** Medium

---

**Q12. Christofides' algorithm achieves 1.5-approx for metric TSP by:**

A. MST + minimum perfect matching on odd-degree vertices + Euler tour + shortcutting  
B. MST only  
C. Matching only  
D. Randomization

**Correct Answer:** A  
**Explanation:** Combines MST and matching to bound tour length.  
**Difficulty Level:** Medium

---

**Q13. For Set Cover greedy, approximation factor equals:**

A. Number of sets  
B. Harmonic number H_d where d is max set size  
C. H_n where n is universe size  
D. 2

**Correct Answer:** C  
**Explanation:** Bound via charging argument across uncovered elements.  
**Difficulty Level:** Medium

---

**Q14. LP-rounding for Vertex Cover yields factor:**

A. 2 by choosing vertices with x_v ≥ 1/2  
B. 3/2  
C. ln n  
D. 1.1

**Correct Answer:** A  
**Explanation:** Half-integrality of VC LP relaxation.  
**Difficulty Level:** Medium

---

**Q15. For MAX-CUT, Goemans–Williamson achieves:**

A. ~0.878-approx via SDP and randomized hyperplane rounding  
B. 1/2-approx greedy  
C. PTAS  
D. Exact SDP

**Correct Answer:** A  
**Explanation:** Semidefinite relaxation plus randomized rounding.  
**Difficulty Level:** Medium

---

**Q16. Integrality gap is:**

A. Ratio between optimal integer and optimal fractional (LP) solutions  
B. Difference between ALG and OPT  
C. Running time gap  
D. Space gap

**Correct Answer:** A  
**Explanation:** Measures how loose LP relaxation is.  
**Difficulty Level:** Medium

---

**Q17. Primal-dual schema often constructs:**

A. A feasible dual and primal, proving approximation guarantee  
B. Only primal  
C. Only dual  
D. Exact solution

**Correct Answer:** A  
**Explanation:** Grows dual while maintaining approximately feasible primal.  
**Difficulty Level:** Medium

---

**Q18. Inapproximability for general TSP (without triangle inequality):**

A. No constant-factor unless P=NP  
B. 2-approx exists  
C. PTAS exists  
D. FPTAS exists

**Correct Answer:** A  
**Explanation:** Without metric property, approximating within any constant factor is NP-hard.  
**Difficulty Level:** Medium

---

**Q19. A standard reduction to show Set Cover inapproximability within (1−o(1)) ln n uses:**

A. PCP with gap amplification  
B. Greedy failure  
C. Matching  
D. MST

**Correct Answer:** A  
**Explanation:** PCP-based gap reductions establish tight bounds.  
**Difficulty Level:** Medium

---

**Q20. For Facility Location, LP-based rounding achieves:**

A. Constant-factor approximations (e.g., 1.488…)  
B. PTAS  
C. No approximation  
D. Only logarithmic factor

**Correct Answer:** A  
**Explanation:** Sophisticated LP/dual-fitting yield constants below 1.5.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Show 2-approx for Vertex Cover edge-picking algorithm by:**

A. Reducing to MST  
B. Charging each chosen edge to an optimal matching  
C. BFS proof  
D. Using Dijkstra

**Correct Answer:** B  
**Explanation:** Any vertex cover must cover each matched edge; doubles optimum size.  
**Difficulty Level:** Hard

---

**Q22. Christofides' bound of 1.5 follows by:**

A. Triangle inequality bounding matching and MST  
B. Union-Find  
C. Bellman-Ford  
D. Cut property

**Correct Answer:** A  
**Explanation:** Matching on odd-degree vertices ≤ 1/2 OPT; combined with MST ≤ OPT.  
**Difficulty Level:** Hard

---

**Q23. Prove greedy Set Cover achieves H_n by:**

A. Potential/charging argument decreasing uncovered elements geometrically  
B. MST proof  
C. Cycle property  
D. Contradiction only

**Correct Answer:** A  
**Explanation:** Each step covers at least 1/t of remaining, summing harmonic series.  
**Difficulty Level:** Hard

---

**Q24. PTAS vs FPTAS: a PTAS cannot exist for general metric TSP unless:**

A. P=NP  
B. NP=co-NP  
C. ETH fails  
D. APSP conjecture fails

**Correct Answer:** A  
**Explanation:** Existence of PTAS would imply polynomial-time exact solutions via gap reductions.  
**Difficulty Level:** Hard

---

**Q25. For Knapsack FPTAS, rounding values up vs down affects:**

A. Feasibility only  
B. Approximation guarantee and running time constants  
C. Nothing  
D. Space only

**Correct Answer:** B  
**Explanation:** Rounding strategy influences bound tightness and table size.  
**Difficulty Level:** Hard

---

**Q26. Integrality gap example: Set Cover LP has gap:**

A. Θ(log n)  
B. Θ(1)  
C. Θ(√n)  
D. Θ(n)

**Correct Answer:** A  
**Explanation:** Matches greedy approximation lower bound up to constants.  
**Difficulty Level:** Hard

---

**Q27. For Max-3-SAT, a simple randomized rounding from LP achieves:**

A. 1/2  
B. 2/3  
C. 7/8  
D. 1

**Correct Answer:** C  
**Explanation:** Each clause satisfied with probability ≥ 7/8; tight due to PCP hardness.  
**Difficulty Level:** Hard

---

**Q28. Show that no FPTAS exists for Set Cover unless P=NP by:**

A. Gap-introducing reductions  
B. MST property  
C. Bellman-Ford reductions  
D. Euler tours

**Correct Answer:** A  
**Explanation:** Follows from hardness of approximating within (1−o(1))ln n.  
**Difficulty Level:** Hard

---

**Q29. Local search for k-median yields:**

A. Constant-factor approximations with swap-based neighborhoods  
B. PTAS  
C. Exact in polytime  
D. No guarantees

**Correct Answer:** A  
**Explanation:** Bounded-swap local search admits constant factors.  
**Difficulty Level:** Hard

---

**Q30. Hardness of approximating CLIQUE within n^{1−ε} for any ε>0 is based on:**

A. PCP and parallel repetition  
B. MST lower bounds  
C. Flow cuts  
D. Dijkstra variants

**Correct Answer:** A  
**Explanation:** Gap-creation techniques establish strong inapproximability.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 39 - NP-Completeness Theory](Chapter_39_NP_Completeness_Theory.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 41 - Randomized Algorithms](Chapter_41_Randomized_Algorithms.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
