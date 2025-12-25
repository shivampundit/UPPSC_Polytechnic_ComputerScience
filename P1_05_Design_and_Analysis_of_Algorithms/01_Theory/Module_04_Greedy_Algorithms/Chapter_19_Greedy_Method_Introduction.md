# Chapter 19: Greedy Method Introduction

## 1. Chapter Objective
Understand the greedy paradigm, the conditions under which it yields optimal solutions (greedy-choice property and optimal substructure), methods to prove correctness (exchange/cut arguments), classic greedy problems, and common counterexamples where greedy fails.

## 2. Syllabus Coverage
* Topic: Greedy Method Introduction  
* Module: 04 (Greedy Algorithms)

## 3. Conceptual Introduction
Greedy algorithms build solutions step-by-step, making the best local choice at each step with the hope of reaching a global optimum. They are simple and fast but require structural properties to guarantee optimality.

* Big Picture: Greedy is ideal for problems with “choose-next-best” patterns and strong structural guarantees.  
* Why It Matters: Many foundational algorithms (MST, shortest paths on nonnegative edges, compression) are greedy and widely used.

## 4. Core Theory Explanation

### A. Greedy Paradigm
At each iteration, pick the locally optimal choice according to a selection rule (priority). To be correct, the problem must have:
1. Greedy-choice property: There exists an optimal solution that begins with a locally optimal choice.  
2. Optimal substructure: After making the greedy choice, the remaining subproblem can be solved optimally by the same method.

### B. Proving Correctness
Common proof techniques:
* Exchange argument: Transform any optimal solution to one starting with the greedy choice via local exchanges without worsening cost.  
* Cut property (graphs): For MST, the lightest edge crossing any cut that respects partial solution is in some MST.  
* Prefix/optimal merge property: For Huffman coding, merging the two least frequent symbols first yields an optimal prefix code.  
* Loop invariant: Maintain a statement that remains true after each iteration and implies optimality at termination.

### C. Canonical Greedy Problems
1. Activity selection (interval scheduling): Sort intervals by earliest finishing time; keep a compatible set.  
  Complexity: O(n log n) for sort, O(n) select. Correct via exchange argument.  
2. Fractional knapsack: Pick items by highest value/weight ratio; allow splitting.  
  Complexity: O(n log n). Correct via exchange argument; fails for 0/1 knapsack.  
3. Huffman coding: Repeatedly merge two least frequent nodes to build optimal prefix codes.  
  Complexity: O(n log n) with a min-heap. Correct via optimal merge property.  
4. Minimum Spanning Tree: Kruskal (sort edges; union-find) and Prim (grow tree via PQ).  
  Complexity: Kruskal O(m log m + m α(n)), Prim O(m log n). Correct via cut property.  
5. Dijkstra’s shortest paths (nonnegative weights): Greedy selection of next closest vertex; relax outgoing edges.  
  Complexity: O(m log n) with binary heap; correctness requires nonnegative edge weights.

### D. When Greedy Fails (Counterexamples)
* 0/1 knapsack: Greedy by ratio can be suboptimal; DP required.  
* Shortest paths with negative edges: Dijkstra fails; use Bellman–Ford.  
* Scheduling objectives (e.g., minimize total tardiness): Earliest finish not always optimal; needs DP or specialized rules.  
* Set cover: Greedy is only approximate (ln n factor) unless P=NP.

## 5. Definitions & Key Terminology
* Greedy-choice property: Some optimal solution begins with the greedy step.  
* Optimal substructure: Optimal solution contains optimal solutions to subproblems.  
* Exchange argument: Local swaps convert an optimal solution to a greedy-form solution.  
* Cut: Partition of vertices used in MST proofs; lightest crossing edge is safe.  
* Matroid (advanced): Abstract structure explaining when greedy is optimal.  
* Priority queue: Data structure to repeatedly extract best element under a key.

## 6. Visual Learning (Descriptions)
* Interval scheduling timeline: Sorted by finish times; select non-overlapping intervals left-to-right.  
* Huffman tree: Forest of nodes; repeated merge of two smallest weights forming a binary tree.  
* MST cut: Graph partition; highlight lightest crossing edge added by Kruskal/Prim.

## 7. Properties and Analysis
1. Simplicity and speed: Typically O(n log n) due to sorting/PQ; linear scanning thereafter.  
2. Proof burden: Always justify greedy rule via exchange/cut arguments or invariants.  
3. Robustness: Often easier to implement and faster than DP when applicable.  
4. Limitations: Not all problems with optimal substructure admit greedy-choice property.

## 8. Worked Examples (Brief)
### A. Activity Selection
Sort by finish times; greedily pick next interval whose start ≥ last selected finish.  
Correctness: If an optimal set starts with a later-finishing activity than the greedy one, swap it with the greedy choice; the schedule remains feasible and no smaller, preserving optimality.

### B. Fractional Knapsack
Sort items by value/weight; take whole items until full, then take fraction of next.  
Correctness: Exchange argument—any optimal solution not respecting ratio order can be improved by swapping in higher-ratio weight at the margin.

## 9. Lecturer Notes
* Emphasize proof techniques; students often assume greedy correctness without proof.  
* Contrast with DP: DP explores global structure; greedy bets on local optimality.  
* Assign counterexamples to train detection when greedy fails.

## 10. Exam-Oriented Highlights
* Define and distinguish greedy-choice vs optimal substructure.  
* Prove correctness with an exchange or cut argument.  
* Derive complexities for Kruskal, Prim, Dijkstra, Huffman, activity selection.  
* Provide a counterexample where greedy fails and suggest alternative.

## 11. Practice Problems
1. Prove earliest-finish-time rule for activity selection (exchange argument).  
2. Implement fractional knapsack and justify correctness.  
3. Show Dijkstra fails with negative edges; give a concrete counterexample.  
4. Prove cut property and apply it to Kruskal/Prim.  
5. Design a greedy for set cover; analyze approximation ratio.

## 12. Real-World Applications
* Network design (MST), routing (shortest paths), data compression (Huffman).  
* Scheduling resources (interval scheduling), bandwidth allocation (fractional models).  
* Approximation algorithms in large-scale optimization.

## 13. Summary
Greedy algorithms rely on strong structural properties. When those hold, they deliver fast, elegant solutions; when they don’t, use DP or other global methods. Master proof techniques to know the difference in practice.

---

## 📑 Navigation

⬅️ [Previous](../) | 🏠 [Home](../../README.md) | ➡️ [Next](../)
