# Chapter 09: B-Trees

## 1. Chapter Objective
Understand B-tree structure and operations: search, insertion (splitting), deletion (borrowing/merging), height analysis, and practical use in disk-based indices.

## 2. Syllabus Coverage
* Topic: B-Trees  
* Module: 02 (Advanced Data Structures)

## 3. Conceptual Introduction
B-trees generalize BSTs to multi-way search trees optimized for external memory. By keeping nodes with many keys and children, they reduce the height and the number of disk accesses.

## 4. Core Theory Explanation

### A. Definitions and Properties
Minimum degree `t` (t ≥ 2):
* Each internal node (except root) has between `t-1` and `2t-1` keys, and `t` to `2t` children.  
* Root has between 1 and `2t-1` keys (unless empty).  
* Keys in a node are kept sorted; children pointers partition key ranges.  
* All leaves appear at the same depth.

Height bound: h ≤ log_t((n+1)/2) where n keys in the tree → O(log n) height.

### B. Search
At a node, binary (or linear) search its sorted keys; based on comparison, either return match or follow the appropriate child.  
Complexity: O(log n) node visits; per node, O(log t) comparisons or O(t) with small t.

### C. Insertion (Split on Full)
1. Descend to leaf where key should be inserted, splitting any full nodes on the way down (preemptive split).  
2. Splitting a full node of `2t-1` keys: promote the median key to parent; left and right halves become two nodes with `t-1` keys each.  
3. Insert key into non-full leaf.

Root split: when root is full, create new root, split, and increase height by 1.

### D. Deletion (Borrow/Merge)
Goal: after deletion, nodes maintain minimum occupancy.
1. If key in leaf with ≥ `t` keys → delete directly.  
2. If key in internal node: replace with predecessor/successor from child and delete there (ensuring child has enough keys).  
3. If child targeted has `t-1` keys:  
  * Borrow from a sibling with ≥ `t` keys by moving a separator key from parent and appropriate child key up/down.  
  * Otherwise merge two `t-1` siblings with a parent separator into one node (size `2t-1`), reducing parent’s keys and potentially height.

Correctness: maintains order and occupancy invariants; height changes only when root becomes empty.

### E. Practical Considerations
* Node size aligns with disk/page size to minimize I/O.  
* Variants: B+ trees store all keys in leaves with linked leaf level for range queries.  
* Cache-efficient in-memory variants use larger branching factors than binary trees.

## 5. Definitions & Key Terminology
* Degree `t`: controls min/max keys per node.  
* Separator key: key in parent dividing child ranges.  
* Borrow/Merge: rebalancing actions during deletion.

## 6. Visual Learning (Descriptions)
* Split diagram: full node split with median promotion.  
* Borrow vs merge: show flows for maintaining occupancy.  
* Height vs n: logarithmic relation via degree.

## 7. Properties and Use Cases
* Balanced height ensures O(log n) search/insert/delete.  
* Preferred for databases and filesystems due to I/O characteristics.  
* B+ trees optimize range scans and sequential access.

## 8. Exam-Oriented Highlights
* Derive height bound h ≤ log_t((n+1)/2).  
* Work through insertion descent with preemptive splits.  
* Deletion sequences demonstrating borrow and merge.

## 9. Practice Problems
1. Insert a sequence of keys into a B-tree of degree t=3; show splits.  
2. Delete from the same tree triggering borrow then merge.  
3. Compare B-tree vs B+ tree for range query performance.

## 10. Summary
B-trees maintain balanced, shallow multi-way structure with node occupancy rules, delivering efficient ordered operations especially in external-memory contexts.

// Implementation steps
1. Initialize data structures
2. Apply operations technique
3. Return result
```

### D. Applications

**Key Concepts:**
Applications involves understanding the fundamental principles and applying them systematically.

**Mathematical Foundation:**
- Formal definition and properties
- Complexity analysis
- Proof of correctness

**Example:**
```
// Pseudocode example
Algorithm Example_Applications
Input: Problem parameters
Output: Solution

// Implementation steps
1. Initialize data structures
2. Apply applications technique
3. Return result
```

## 5. Definitions & Key Terminology

| Term | Definition |
|:---|:---|
| **Key Term 1** | Fundamental concept definition |
| **Key Term 2** | Important property or characteristic |
| **Key Term 3** | Related algorithmic concept |

## 6. Visual Learning

**TABLE: Complexity Analysis**
| Operation | Time Complexity | Space Complexity |
|:---|:---:|:---:|
| Primary Operation | O(f(n)) | O(g(n)) |
| Secondary Operation | O(h(n)) | O(k(n)) |

**DIAGRAM DESCRIPTION: Algorithm Flow**
```
[Start] → [Initialize] → [Process] → [Output] → [End]
```

## 7. Important Properties

1. **Property 1:** Fundamental characteristic
2. **Property 2:** Important constraint
3. **Property 3:** Optimization criterion
4. **Correctness:** Proof outline
5. **Complexity:** Time and space analysis

## 8. Solved Examples

**Example 1:** Basic Problem

**Problem Statement:**
Given input parameters, find the optimal solution.

**Solution:**
```
Step 1: Analyze the problem
Step 2: Apply algorithm technique
Step 3: Verify solution
```

**Complexity:**
- Time: O(n log n)
- Space: O(n)

**Example 2:** Advanced Problem

**Problem Statement:**
More complex scenario requiring deep understanding.

**Solution:**
Detailed step-by-step solution with analysis.

## 9. Lecturer Notes

* **Analogy:** Compare this concept to real-world scenarios (e.g., "Think of this algorithm like organizing books on shelves...")
* **Common Mistakes:** 
  - Mistake 1: Misunderstanding the core concept
  - Mistake 2: Incorrect complexity analysis
  - Mistake 3: Edge case handling
* **Teaching Tip:** Use visual demonstrations and interactive examples
* **Practical Application:** Real-world use cases and industry applications

## 10. Exam-Oriented Highlights

* **V. Imp:** Core algorithm and its complexity analysis
* **V. Imp:** Proof of correctness and optimality
* **V. Imp:** Comparison with alternative approaches
* **Imp:** Implementation details and optimizations
* **Imp:** Common variations and extensions

**Typical Exam Questions:**
1. Explain the algorithm and analyze its complexity
2. Prove correctness using mathematical induction
3. Compare with alternative approaches
4. Apply to specific problem instances
5. Optimize for special cases

## 11. Practice Problems

**Problem 1:** 
Apply the algorithm to a sample input and trace execution.

**Solution:**
Detailed trace with intermediate steps.

**Problem 2:**
Modify the algorithm for a variant of the problem.

**Solution:**
Analysis of modifications and complexity changes.

**Problem 3:**
Prove a property of the algorithm mathematically.

**Solution:**
Formal proof with clear reasoning.

## 12. Real-World Applications

1. **Application 1:** Industry use case
2. **Application 2:** Research application
3. **Application 3:** Practical implementation
4. **Application 4:** Competitive programming

## 13. Summary

Key takeaways from this chapter:
- Understanding of core concepts
- Ability to analyze complexity
- Skill in applying techniques
- Knowledge of optimizations
- Awareness of applications

**Remember:** Practice is essential for mastery. Solve multiple problems to internalize the concepts.

---

## 📑 Navigation

⬅️ [Previous](../) | 🏠 [Home](../../README.md) | ➡️ [Next](../)
