# Chapter 21: Knapsack Problem Greedy

## 1. Chapter Objective
Master the fractional knapsack greedy algorithm and its proof of optimality; understand why greedy fails for the 0/1 knapsack and what alternatives (DP/branch-and-bound) are appropriate.

## 2. Syllabus Coverage
* Topic: Knapsack Problem (Greedy)  
* Module: 04 (Greedy Algorithms)

## 3. Conceptual Introduction
Given items with values vᵢ and weights wᵢ, capacity W, choose items to maximize total value without exceeding W. Two variants:
* Fractional knapsack: items can be split; greedily taking highest value/weight ratio is optimal.  
* 0/1 knapsack: items are indivisible; simple greedy strategies can be suboptimal—requires dynamic programming or other methods.

## 4. Core Theory Explanation

### A. Fractional Knapsack (Greedy Optimal)
Rule: Sort items by decreasing density ρᵢ = vᵢ/wᵢ, take whole items in that order until capacity is near full, then take a fraction of the next item to fill W.

Pseudocode sketch:
1. Sort items by ρᵢ descending (O(n log n)).  
2. For each item i: if wᵢ ≤ remaining, take full; else take fraction (remaining / wᵢ) and stop.  
3. Return total value and selected fractions.

Complexity: O(n log n) for sorting; O(n) selection. Space: O(1)–O(n) depending on tracking selections.

### B. Correctness (Exchange Argument)
Consider an optimal solution S that violates density order (contains lower-density weight before higher-density weight while capacity is tight). Swap a small amount of lower-density weight with higher-density weight; total value increases. Repeating swaps yields a solution that respects density order without decreasing value, hence the greedy solution is optimal.

Alternative view: Linear programming relaxation yields a basic feasible solution that picks highest ρᵢ; fractional knapsack is the LP itself, so greedy coincides with the optimal LP solution.

### C. 0/1 Knapsack (Greedy Fails)
Counterexample: W=50; items A: v=60, w=10 (ρ=6); B: v=100, w=20 (ρ=5); C: v=120, w=30 (ρ=4). Greedy by ρ picks A+B+C? Capacity exceeded; picking A+B (w=30, v=160) leaves room 20 not enough for C; optimal is B+C (w=50, v=220), which greedy by ρ misses. Therefore greedy by ρ is not optimal for 0/1.

Solutions: Dynamic programming over weight (O(nW)) or value (pseudo-polynomial), meet-in-the-middle (O(2^{n/2})), branch-and-bound with upper bounds from fractional relaxation.

### D. Other Greedy Heuristics (Not Always Optimal)
* Greedy by highest value vᵢ or lowest weight wᵢ can also fail for 0/1.  
* Combination heuristics may work well empirically but lack guarantees.

## 5. Definitions & Key Terminology
* Density (ratio) ρᵢ = vᵢ/wᵢ: value per unit weight.  
* Capacity W: maximum total weight allowed.  
* Fractional selection: taking a portion of an item; valid only in fractional variant.  
* Optimal substructure: subproblem after the greedy choice remains a fractional knapsack instance.  
* Exchange argument: swap operations that strictly improve value respecting the greedy rule.

## 6. Visual Learning (Descriptions)
* Ratio bar chart: items sorted by ρᵢ; cumulative fill of capacity with optional partial last bar.  
* Counterexample timeline: show 0/1 selection sets vs greedy outcome.

## 7. Properties and Analysis
1. Fractional knapsack is solvable optimally by sorting (or selection + partition around threshold) and greedy fill.  
2. 0/1 knapsack lacks greedy-choice property under common rules; requires global optimization (DP/BB).  
3. Upper bounds from fractional relaxation guide branch-and-bound for 0/1.

## 8. Worked Example (Numeric)
Items: (v,w) = (60,10), (100,20), (120,30); W=50.  
* Fractional: take ρ order A(6), B(5) fully (w=30), then take 20/30 of C ⇒ value = 60+100+120*(20/30)=240.  
* 0/1: optimal is B+C = 220; greedy by ρ choosing A+B = 160 (suboptimal).

## 9. Lecturer Notes
* Emphasize distinguishing fractional vs 0/1 early.  
* For proofs, prefer exchange argument; optionally mention LP relaxation.  
* Discuss ties (equal ρᵢ): any tie-breaking is fine for fractional.

## 10. Exam-Oriented Highlights
* Prove fractional knapsack greedy optimality via exchange.  
* Provide a concrete 0/1 counterexample against ratio/value/weight heuristics.  
* Outline DP recurrence for 0/1: DP[i][W] = max(DP[i-1][W], vᵢ + DP[i-1][W-wᵢ]).

## 11. Practice Problems
1. Implement fractional knapsack; analyze time and space.  
2. Construct and prove a counterexample where ratio-greedy fails for 0/1.  
3. Derive an O(nW) DP for 0/1 knapsack and optimize space to O(W).  
4. Use fractional relaxation to compute upper bounds in branch-and-bound.

## 12. Real-World Applications
* Resource allocation with divisible resources (bandwidth, fluids).  
* Approximate upper bounds for discrete optimization.  
* Packing and portfolio selection under linear constraints.

## 13. Summary
Greedy by ratio solves fractional knapsack optimally and efficiently. For 0/1 knapsack, greedy strategies fail—use dynamic programming or bounding-based search. Recognize the variant before choosing the method.

---

## 📑 Navigation

⬅️ [Previous](../) | 🏠 [Home](../../README.md) | ➡️ [Next](../)
