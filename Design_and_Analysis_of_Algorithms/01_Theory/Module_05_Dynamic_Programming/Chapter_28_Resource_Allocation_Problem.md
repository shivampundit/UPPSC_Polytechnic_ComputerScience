# Chapter 28: Resource Allocation Problem

## 1. Chapter Objective
Understand the resource allocation problem formulation, develop DP solutions for distributing n units among m entities to maximize/minimize a separable objective, prove optimality, and analyze complexity.

## 2. Syllabus Coverage
* Topic: Resource Allocation Problem  
* Module: 05 (Dynamic Programming)

## 3. Conceptual Introduction
Resource allocation distributes limited resources (budget, time, inventory) among competing entities (projects, tasks, facilities) to optimize an objective. The DP approach applies when decisions can be made sequentially and the objective is additive.

* Big Picture: Classical operational research problem solvable via DP when the objective function separates across entities.  
* Why It Matters: Models capital budgeting, workforce assignment, inventory distribution, and bandwidth allocation.

## 4. Core Theory Explanation

### A. Problem Formulation
Given:
- n units of resource (integer or continuous).  
- m entities (projects/tasks).  
- Return function fᵢ(x): benefit/cost if allocating x units to entity i.  
Objective: Allocate x₁,…,xₘ with Σxᵢ = n to maximize Σfᵢ(xᵢ) (or minimize).

Assumptions: fᵢ are known functions (often tabulated or computable); additivity and separability hold.

### B. DP State and Recurrence
State: DP[i][r] = optimal objective when allocating r units among first i entities.

Recurrence:  
DP[i][r] = max_{x=0..r} { fᵢ(x) + DP[i-1][r-x] }  
The outer max chooses how many units to give entity i; the rest go to first i-1 entities.

Base case: DP[0][r] = 0 for all r (no entities, no benefit).  
Goal: DP[m][n].

### C. Implementation and Order
Iterate i from 1 to m (entities), then r from 0 to n (remaining resource). For each state, try all allocations x to entity i and pick the best. Store choices for reconstruction.

Complexity: O(m·n²) when trying all x in [0,r] for each state; O(m·n·k) if k is max allocation per entity.  
Space: O(m·n); can reduce to O(n) with rolling arrays.

### D. Variants
1. Discrete allocation (integer units): standard DP as above.  
2. Continuous allocation: use calculus (Lagrange multipliers) if fᵢ differentiable and convex/concave; DP remains valid if discretized.  
3. Multi-dimensional resources: state becomes DP[i][r₁][r₂]..., complexity exponential in dimensions.  
4. Constraints on allocations: modify recurrence to skip infeasible x.

## 5. Definitions & Key Terminology
* Return function fᵢ(x): objective contribution from allocating x to entity i.  
* Separability: Total objective = Σfᵢ(xᵢ).  
* Additivity: Resource constraint Σxᵢ = n.  
* Stage: Entity index i in sequential decision process.  
* State: Remaining resource after allocating to stages 1..i-1.

## 6. Visual Learning (Descriptions)
* Table DP[i][r]: rows for entities, columns for resource amounts; arrows show recurrence dependencies.  
* Decision tree: Branches represent allocations to each entity; DP prunes and caches.

## 7. Properties and Analysis
1. Optimal substructure: Allocating optimally to first i entities requires optimal allocation to first i-1.  
2. Overlapping subproblems: Same (i,r) state reached from multiple paths.  
3. Polynomial complexity for fixed m and n; pseudo-polynomial if resource is large.  
4. Sensitivity: Changes in fᵢ or n require re-solving; incremental DP techniques exist.

## 8. Worked Example (Numeric)
Problem: Allocate n=5 units among m=3 projects with returns:
- f₁(x): [0,2,5,7,8,9] for x=0..5.  
- f₂(x): [0,3,6,8,9,10].  
- f₃(x): [0,1,4,6,8,10].

DP table (abbreviated):
- DP[1][5]=9 (all to P1).  
- DP[2][5] considers splits: x=0→0+DP[1][5]=9; x=1→3+DP[1][4]=3+8=11; x=2→6+7=13, etc. Optimal DP[2][5]=14 (x=2 to P2, 3 to P1).  
- DP[3][5] tries allocations to P3 and uses DP[2][r-x]. Final DP[3][5] yields the max.

Reconstruction: Backtrack stored choices to list (x₁,x₂,x₃).

Complexity: O(3·5·6) ≈ O(90).

## 9. Lecturer Notes
* Emphasize the separability assumption—if objectives interact, DP state must expand.  
* Show how to reconstruct the allocation from stored decisions.  
* Discuss extensions: stochastic returns (expected value DP), constraints (knapsack-like penalties).

## 10. Exam-Oriented Highlights
* Define state, recurrence, and base case clearly.  
* Prove optimality using induction on i (entities).  
* Analyze complexity as O(m·n·max_allocation).  
* Demonstrate reconstruction of the allocation.

## 11. Practice Problems
1. Implement the DP for resource allocation with given fᵢ tables; output allocation.  
2. Modify for min-cost allocation (e.g., minimize waste).  
3. Add a constraint: at most kᵢ units to entity i; adjust recurrence.  
4. Extend to two resources (e.g., budget and time); write DP[i][r₁][r₂].

## 12. Real-World Applications
* Capital budgeting: allocate investment funds among projects.  
* Workforce scheduling: assign hours to departments.  
* Inventory distribution: allocate stock across warehouses.  
* Bandwidth allocation: distribute network capacity among services.

## 13. Summary
Resource allocation via DP efficiently solves separable optimization problems, delivering polynomial-time solutions and explicit allocations. Master the state definition and recurrence for varied applications.


---

## 📑 Navigation

⬅️ [Previous](../) | 🏠 [Home](../../README.md) | ➡️ [Next](../)
