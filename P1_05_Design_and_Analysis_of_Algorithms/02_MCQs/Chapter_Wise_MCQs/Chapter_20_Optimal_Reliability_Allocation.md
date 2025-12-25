# Chapter 20: Optimal Reliability Allocation - MCQs

## Level 1: Basic / Conceptual

**Q1. Optimal reliability allocation aims to:**

A. Minimize system failure probability under cost constraints  
B. Maximize sort speed  
C. Find shortest path  
D. Compress data

**Correct Answer:** A  
**Explanation:** Distribute redundancy/resources to maximize reliability within budget.  
**Difficulty Level:** Easy

---

**Q2. System reliability R(system) in series configuration is:**

A. Product of component reliabilities: R_1 × R_2 × … × R_n  
B. Sum of reliabilities  
C. Maximum reliability  
D. 1 − product of failures

**Correct Answer:** A  
**Explanation:** All components must work; R_sys = ∏ R_i.  
**Difficulty Level:** Easy

---

**Q3. For parallel redundancy, system reliability is:**

A. Product of reliabilities  
B. 1 − ∏(1 − R_i)  
C. Sum of reliabilities  
D. Average reliability

**Correct Answer:** B  
**Explanation:** At least one must work; failure probability product gives 1−R_sys.  
**Difficulty Level:** Easy

---

**Q4. A greedy approach to reliability allocation typically:**

A. Allocates resources to component with highest marginal reliability gain per cost  
B. Distributes evenly  
C. Randomly assigns  
D. Ignores cost

**Correct Answer:** A  
**Explanation:** Greedy picks best cost-effectiveness ratio iteratively.  
**Difficulty Level:** Easy

---

**Q5. Dynamic programming for reliability allocation has complexity:**

A. O(n)  
B. O(nC) where C is budget and n is number of components  
C. O(log n)  
D. O(2^n)

**Correct Answer:** B  
**Explanation:** DP table indexed by component and remaining budget.  
**Difficulty Level:** Easy

---

**Q6. The objective function in reliability allocation is typically:**

A. Minimize cost for fixed reliability target  
B. Maximize reliability for fixed budget  
C. Both A and B (dual formulations)  
D. Neither

**Correct Answer:** C  
**Explanation:** Primal/dual forms: max R s.t. cost ≤ C or min cost s.t. R ≥ target.  
**Difficulty Level:** Easy

---

**Q7. Redundancy improves reliability by:**

A. Adding backup components in parallel  
B. Reducing weight  
C. Increasing speed  
D. Removing components

**Correct Answer:** A  
**Explanation:** Parallel redundancy allows failover; series decreases reliability.  
**Difficulty Level:** Easy

---

**Q8. If all components have identical cost and reliability improvement, optimal allocation is:**

A. Equal distribution  
B. All to one component  
C. Random  
D. Depends on structure

**Correct Answer:** D  
**Explanation:** System structure (series/parallel) affects marginal gains.  
**Difficulty Level:** Easy

---

**Q9. Lagrangian relaxation in reliability allocation introduces:**

A. Multipliers penalizing constraint violations  
B. Random noise  
C. Extra variables only  
D. Nothing

**Correct Answer:** A  
**Explanation:** Lagrange multipliers convert constrained problem to unconstrained with penalty.  
**Difficulty Level:** Easy

---

**Q10. For a series system, improving the weakest link has:**

A. High marginal impact on overall reliability  
B. No impact  
C. Low impact  
D. Decreases reliability

**Correct Answer:** A  
**Explanation:** Bottleneck component limits system; improving it yields significant gain.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. DP recurrence for reliability allocation with n components and budget B:**

A. R[i][b] = max over cost c ≤ b of (r_i(c) × R[i−1][b−c])  
B. R[i][b] = R[i−1][b] + R[i][b]  
C. R[i][b] = max(R[i−1][b], r_i(b))  
D. None

**Correct Answer:** A  
**Explanation:** Multiply component reliability by subproblem for series; sum/subtract for parallel variants.  
**Difficulty Level:** Medium

---

**Q12. Greedy vs DP for reliability allocation:**

A. Greedy optimal for some structures (matroid-like)  
B. DP always required  
C. Greedy always optimal  
D. Both identical

**Correct Answer:** A  
**Explanation:** Greedy works when cost functions are concave/diminishing returns; DP handles general cases.  
**Difficulty Level:** Medium

---

**Q13. For k-out-of-n systems (at least k of n must work), reliability is:**

A. Binomial sum of probabilities  
B. Product only  
C. Sum only  
D. Minimum reliability

**Correct Answer:** A  
**Explanation:** R = Σ_{i=k}^n C(n,i) p^i (1−p)^{n−i} for identical components.  
**Difficulty Level:** Medium

---

**Q14. Allocation under weight constraints in addition to cost requires:**

A. Multi-dimensional DP or Lagrangian duality  
B. Simple greedy  
C. Linear time algorithm  
D. No solution

**Correct Answer:** A  
**Explanation:** Multiple knapsack-like constraints lead to multi-dimensional state or dual decomposition.  
**Difficulty Level:** Medium

---

**Q15. If reliability functions r_i(x) are concave in investment x, then:**

A. Greedy (marginal cost-effectiveness) may be near-optimal  
B. DP unnecessary  
C. Problem is linear  
D. No solution

**Correct Answer:** A  
**Explanation:** Diminishing returns favor balanced allocation; greedy approximates well.  
**Difficulty Level:** Medium

---

**Q16. For active vs standby redundancy:**

A. Standby may offer better reliability per cost (no simultaneous wear)  
B. Active always better  
C. No difference  
D. Standby worse

**Correct Answer:** A  
**Explanation:** Standby components activate on failure; reduced exposure time.  
**Difficulty Level:** Medium

---

**Q17. Reliability importance measures (e.g., Birnbaum importance) guide:**

A. Which components to improve for maximum system reliability gain  
B. Sorting algorithms  
C. Graph coloring  
D. Nothing

**Correct Answer:** A  
**Explanation:** Partial derivative ∂R_sys/∂R_i indicates sensitivity.  
**Difficulty Level:** Medium

---

**Q18. Monte Carlo simulation in reliability allocation is used to:**

A. Estimate system reliability under complex structures/dependencies  
B. Sort data  
C. Compress files  
D. Nothing

**Correct Answer:** A  
**Explanation:** Simulates random failures to approximate R_sys when analytical formulas are intractable.  
**Difficulty Level:** Medium

---

**Q19. For large-scale problems, heuristics like genetic algorithms are used because:**

A. Exact DP/enumeration becomes computationally prohibitive  
B. They are always optimal  
C. DP doesn't exist  
D. No constraints

**Correct Answer:** A  
**Explanation:** High-dimensional or nonlinear problems require metaheuristics for practical solutions.  
**Difficulty Level:** Medium

---

**Q20. If component failures are dependent (correlated), then:**

A. Standard series/parallel formulas break; need copulas or joint distributions  
B. No change  
C. Reliability increases automatically  
D. DP impossible

**Correct Answer:** A  
**Explanation:** Independence assumption critical; dependencies require joint probability modeling.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Prove greedy optimality for reliability allocation under:**

A. Concave reliability functions and single resource constraint (submodular optimization)  
B. No conditions  
C. Convex functions  
D. Random inputs

**Correct Answer:** A  
**Explanation:** Submodularity ensures greedy achieves optimal or near-optimal via matroid/polymatroid theory.  
**Difficulty Level:** Hard

---

**Q22. DP complexity for n components, budget B, discrete costs is:**

A. O(nB) space and time  
B. O(n log B)  
C. O(2^n)  
D. O(n^2)

**Correct Answer:** A  
**Explanation:** Table size n×B; each entry constant-time update.  
**Difficulty Level:** Hard

---

**Q23. Lagrangian dual formulation converts constrained max R(x) s.t. cost(x)≤C to:**

A. Unconstrained min over λ max over x [R(x) − λ(cost(x)−C)]  
B. Linear program  
C. Sorting problem  
D. Nothing

**Correct Answer:** A  
**Explanation:** Dual iterates over multipliers; inner max gives primal solution.  
**Difficulty Level:** Hard

---

**Q24. For series-parallel hybrid systems, reliability computation is:**

A. Recursively combine series/parallel rules bottom-up  
B. Linear sum  
C. Always O(1)  
D. Unsolvable

**Correct Answer:** A  
**Explanation:** Decompose into substructures; apply product/complement rules.  
**Difficulty Level:** Hard

---

**Q25. Universal generating function (UGF) method allows:**

A. Efficient reliability computation for multi-state systems with discrete performance levels  
B. Only binary systems  
C. Compression  
D. Nothing

**Correct Answer:** A  
**Explanation:** UGF encodes state distributions; composition via convolution.  
**Difficulty Level:** Hard

---

**Q26. Optimal allocation under both cost and weight constraints uses:**

A. 2D DP (state=[component, cost_left, weight_left]) or Lagrangian with two multipliers  
B. Simple greedy  
C. Linear scan  
D. Sorting only

**Correct Answer:** A  
**Explanation:** Multiple dimensions in state or dual decomposition for each constraint.  
**Difficulty Level:** Hard

---

**Q27. The reliability-cost frontier (Pareto front) is computed by:**

A. Solving for varying budgets or multi-objective optimization  
B. Single DP run  
C. Sorting  
D. Random sampling

**Correct Answer:** A  
**Explanation:** Trace trade-offs by sweeping budget parameter or enumerating non-dominated solutions.  
**Difficulty Level:** Hard

---

**Q28. For repairable systems with Markov models, steady-state reliability involves:**

A. Solving balance equations for state probabilities  
B. One-time DP  
C. Sorting  
D. Nothing

**Correct Answer:** A  
**Explanation:** Continuous-time Markov chains model repair/failure transitions; steady-state from πQ=0.  
**Difficulty Level:** Hard

---

**Q29. Sensitivity analysis in reliability allocation computes:**

A. ∂R_sys/∂(resource to component i) to prioritize investments  
B. Random values  
C. Sort orders  
D. Nothing

**Correct Answer:** A  
**Explanation:** Marginal reliability gains guide incremental resource decisions.  
**Difficulty Level:** Hard

---

**Q30. Common-cause failures (CCF) violate independence; modeling requires:**

A. Beta-factor, alpha-factor models or fault trees with shared events  
B. Standard series/parallel only  
C. No modeling  
D. Sorting

**Correct Answer:** A  
**Explanation:** CCF parameters capture simultaneous failures; adjust reliability calculations.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 19 - Greedy Method Introduction](Chapter_19_Greedy_Method_Introduction.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 21 - Knapsack Problem Greedy](Chapter_21_Knapsack_Problem_Greedy.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
