# Chapter 21: Knapsack Problem Greedy - MCQs

## Level 1: Basic / Conceptual

**Q1. The fractional (continuous) knapsack problem can be solved optimally by:**

A. Dynamic programming  
B. Greedy algorithm sorting by value/weight ratio  
C. Backtracking  
D. Branch and bound

**Correct Answer:** B  
**Explanation:** Greedy selects items by efficiency ratio; fractional allows taking partial items.  
**Difficulty Level:** Easy

---

**Q2. Time complexity of greedy fractional knapsack (after sorting) is:**

A. O(1)  
B. O(n log n)  
C. O(n^2)  
D. O(2^n)

**Correct Answer:** B  
**Explanation:** Sorting dominates; greedy scan is O(n).  
**Difficulty Level:** Easy

---

**Q3. For 0/1 knapsack, the greedy approach (by value/weight) is:**

A. Always optimal  
B. Not always optimal  
C. Optimal if items are sorted  
D. Never works

**Correct Answer:** B  
**Explanation:** Greedy fails on 0/1 knapsack; counterexamples exist.  
**Difficulty Level:** Easy

---

**Q4. The greedy choice for fractional knapsack is:**

A. Item with highest value  
B. Item with lowest weight  
C. Item with highest value/weight ratio  
D. Random item

**Correct Answer:** C  
**Explanation:** Maximizing efficiency (bang-per-buck) is locally optimal.  
**Difficulty Level:** Easy

---

**Q5. Fractional knapsack exhibits:**

A. Optimal substructure and greedy-choice property  
B. Only optimal substructure  
C. Neither  
D. Greedy-choice only

**Correct Answer:** A  
**Explanation:** Both properties hold; greedy solution extends optimally.  
**Difficulty Level:** Easy

---

**Q6. If all items have the same value/weight ratio, the greedy solution for fractional knapsack is:**

A. Take items in any order until capacity full  
B. Take none  
C. Take all  
D. Undefined

**Correct Answer:** A  
**Explanation:** All equally efficient; any order achieves same total value.  
**Difficulty Level:** Easy

---

**Q7. For fractional knapsack, if capacity W and total weight ≤ W, optimal solution is:**

A. Take all items  
B. Take half  
C. Take none  
D. Unsolvable

**Correct Answer:** A  
**Explanation:** All items fit; total value is maximized.  
**Difficulty Level:** Easy

---

**Q8. Greedy algorithm for fractional knapsack sorts items by:**

A. Ascending value/weight  
B. Descending value/weight  
C. Ascending weight  
D. Random order

**Correct Answer:** B  
**Explanation:** Highest efficiency first maximizes value accrued per unit capacity.  
**Difficulty Level:** Easy

---

**Q9. The fractional knapsack problem is:**

A. NP-hard  
B. Polynomial-time solvable (O(n log n))  
C. Undecidable  
D. Exponential only

**Correct Answer:** B  
**Explanation:** Greedy yields optimal solution in polynomial time.  
**Difficulty Level:** Easy

---

**Q10. In the greedy fractional knapsack, partial item inclusion means:**

A. Take a fraction of the item's weight and proportional value  
B. Discard item  
C. Take full item only  
D. Nothing

**Correct Answer:** A  
**Explanation:** Can split items to fill remaining capacity exactly.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Why does greedy fail for 0/1 knapsack?**

A. Optimal solution may require skipping high-ratio items to fit better combinations  
B. Greedy always works  
C. 0/1 has no solution  
D. Sorting is impossible

**Correct Answer:** A  
**Explanation:** Indivisibility breaks greedy-choice property; combinatorial dependencies arise.  
**Difficulty Level:** Medium

---

**Q12. A counterexample for greedy 0/1 knapsack:**

A. Items (v=60,w=10), (v=100,w=20), (v=120,w=30); W=50  
B. All items identical  
C. Single item  
D. Empty knapsack

**Correct Answer:** A  
**Explanation:** Greedy picks (60,10) and (100,20) leaving 20 unused; optimal is (100,20)+(120,30)=220 vs greedy=160 (after (60,10)+(100,20)=160 with 20 left, can't fit (120,30)). Actually greedy would take all three partially in fractional; for 0/1: taking first two by ratio might miss better combo.  
**Difficulty Level:** Medium

---

**Q13. For fractional knapsack, the last item taken is:**

A. Fully included if capacity permits  
B. Fractionally included to exactly fill capacity  
C. Either A or B  
D. Never included

**Correct Answer:** C  
**Explanation:** Depends on remaining capacity; may be partial or full.  
**Difficulty Level:** Medium

---

**Q14. If fractional knapsack items are already sorted by value/weight descending, algorithm is:**

A. O(n) to fill knapsack  
B. O(n log n)  
C. O(n^2)  
D. O(1)

**Correct Answer:** A  
**Explanation:** Linear scan to pack items greedily.  
**Difficulty Level:** Medium

---

**Q15. Greedy heuristic for 0/1 knapsack can serve as:**

A. Upper bound (fractional relaxation) or quick approximate solution  
B. Exact optimal  
C. Lower bound only  
D. Nothing

**Correct Answer:** A  
**Explanation:** Fractional solution ≥ 0/1 optimal; provides bound for branch-and-bound.  
**Difficulty Level:** Medium

---

**Q16. In practice, greedy 0/1 heuristics include:**

A. Take items by ratio, skip if doesn't fit  
B. Always optimal  
C. Use DP always  
D. Random selection

**Correct Answer:** A  
**Explanation:** Simple heuristic; not guaranteed optimal but fast.  
**Difficulty Level:** Medium

---

**Q17. The approximation ratio of greedy for 0/1 knapsack (taking best of greedy and single max-value item) is:**

A. 2-approximation  
B. Exact  
C. 3-approximation  
D. No bound

**Correct Answer:** A  
**Explanation:** max(greedy_value, max_single_item) ≥ OPT/2.  
**Difficulty Level:** Medium

---

**Q18. For bounded knapsack (at most k_i copies of item i), greedy approach:**

A. Expands items into k_i separate units, then applies fractional greedy  
B. Fails always  
C. Uses DP  
D. Random

**Correct Answer:** A  
**Explanation:** Treat bounded as fractional over expanded set (or DP for 0/1 variant).  
**Difficulty Level:** Medium

---

**Q19. Greedy vs DP for knapsack variants:**

A. Greedy optimal for fractional; DP for 0/1, bounded, unbounded  
B. Greedy always  
C. DP always  
D. No algorithms exist

**Correct Answer:** A  
**Explanation:** Problem structure determines whether greedy suffices or DP required.  
**Difficulty Level:** Medium

---

**Q20. If weights are very large, greedy fractional knapsack scales:**

A. Linearly in n after sort; weight magnitude doesn't affect complexity  
B. Exponentially in weight  
C. Quadratic  
D. Fails

**Correct Answer:** A  
**Explanation:** Greedy runs in O(n log n); weight values don't impact time (only space for representation).  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Prove greedy optimality for fractional knapsack using exchange argument:**

A. Show any optimal solution can be transformed to greedy solution without loss  
B. Use contradiction  
C. Induction  
D. All of the above

**Correct Answer:** D  
**Explanation:** Exchange proof: swap lower-ratio item for higher; induction on items; contradiction if non-greedy better.  
**Difficulty Level:** Hard

---

**Q22. For fractional knapsack with n items, lower bound on comparisons is:**

A. Ω(n log n) due to sorting  
B. Ω(n)  
C. Ω(n^2)  
D. Ω(1)

**Correct Answer:** A  
**Explanation:** Must determine order of efficiencies; comparison-based sorting is Ω(n log n).  
**Difficulty Level:** Hard

---

**Q23. If fractional knapsack input is given sorted, complexity becomes:**

A. O(n)  
B. O(n log n)  
C. O(log n)  
D. O(1)

**Correct Answer:** A  
**Explanation:** Linear scan to pack items.  
**Difficulty Level:** Hard

---

**Q24. The linear-time median-finding can be used in fractional knapsack to:**

A. Find pivot to partition items, achieving O(n) expected time without full sort  
B. Nothing  
C. Sort faster  
D. Find minimum

**Correct Answer:** A  
**Explanation:** Quickselect partitions around median ratio; recur on relevant half until capacity filled; expected O(n).  
**Difficulty Level:** Hard

---

**Q25. For 0/1 knapsack, the greedy bound (fractional relaxation) is used in:**

A. Branch-and-bound to prune subproblems  
B. Heapsort  
C. MST  
D. Nothing

**Correct Answer:** A  
**Explanation:** Upper bound from fractional solution guides branching; prune if bound ≤ current best.  
**Difficulty Level:** Hard

---

**Q26. For fractional knapsack with capacity W and items with total weight S, if S ≤ W:**

A. Optimal value = sum of all item values; no need to sort  
B. Must sort  
C. No solution  
D. Exponential time

**Correct Answer:** A  
**Explanation:** All items fit; trivial solution.  
**Difficulty Level:** Hard

---

**Q27. Greedy fractional knapsack generalizes to:**

A. Multi-dimensional knapsack (multiple constraints) via Lagrangian or approximate greedy  
B. Only 1D  
C. No generalization  
D. Sorting only

**Correct Answer:** A  
**Explanation:** Multiple constraints complicate greedy; heuristics and duality used.  
**Difficulty Level:** Hard

---

**Q28. The space complexity of greedy fractional knapsack is:**

A. O(n) for storing items  
B. O(n^2)  
C. O(1) if items streamed  
D. O(W)

**Correct Answer:** A (or C with streaming)  
**Explanation:** Need array for items; in-place sort possible.  
**Difficulty Level:** Hard

---

**Q29. Approximate greedy for 0/1 knapsack: taking max of (greedy_pack, single_heaviest_value_item) guarantees:**

A. At least OPT/2  
B. Exact OPT  
C. No guarantee  
D. OPT/3

**Correct Answer:** A  
**Explanation:** One of the two choices is ≥ OPT/2 by case analysis.  
**Difficulty Level:** Hard

---

**Q30. In online fractional knapsack (items arrive sequentially, irrevocable decisions):**

A. Competitive analysis shows no constant-competitive algorithm without assumptions  
B. Greedy always optimal  
C. DP applies  
D. Trivial

**Correct Answer:** A  
**Explanation:** Adversarial inputs can force poor decisions; offline greedy not directly applicable.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 20 - Optimal Reliability Allocation](Chapter_20_Optimal_Reliability_Allocation.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 22 - Minimum Spanning Trees](Chapter_22_Minimum_Spanning_Trees.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
