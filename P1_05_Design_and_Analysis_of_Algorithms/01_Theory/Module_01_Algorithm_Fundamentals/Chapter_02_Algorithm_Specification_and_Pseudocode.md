# Chapter 02: Algorithm Specification & Pseudocode

## 1. Chapter Objective
Provide a clear framework to specify algorithms using inputs/outputs, pre/postconditions, invariants, and readable pseudocode conventions.

## 2. Syllabus Coverage
* **Topic:** Algorithm Specification & Pseudocode  
* **Module:** 01 (Algorithm Fundamentals)

## 3. Conceptual Introduction
Good algorithm specifications reduce errors and make reasoning about correctness and performance straightforward. Pseudocode communicates logic clearly without getting bogged down in language syntax.

* **Big Picture:** Clear specifications → fewer bugs and easier proofs.  
* **Why It Matters:** Correctness and complexity are easier to reason about when assumptions are explicit.

## 4. Core Theory Explanation

### A. Inputs, Outputs, Preconditions, Postconditions
- **Inputs:** Types, ranges, ordering, uniqueness assumptions.  
- **Outputs:** What the algorithm returns; properties it must satisfy.  
- **Preconditions:** Must hold before execution (e.g., array is sorted).  
- **Postconditions:** Must hold after execution (e.g., index returned points to target).

### B. Pseudocode Conventions
- Use clear loops (FOR/WHILE), decisions (IF/ELSE), procedures (FUNCTION).  
- Indentation for block structure.  
- Descriptive variable names and comments for edge cases.

### C. Loop Invariants and Correctness
- **Invariant:** A statement true before and after each iteration; proves partial correctness.  
- **Termination:** Ranking functions strictly decrease (or increase) toward a bound.

### D. Complexity in Specification
- Include expected time and space complexity for each algorithm.  
- Discuss best/average/worst-case scenarios where relevant.

## 5. Illustrative Examples

**Binary Search (Pseudocode)**
```
low = 0; high = n - 1
while low <= high:
    mid = floor((low + high) / 2)
    if A[mid] == x:
        return mid
    else if A[mid] < x:
        low = mid + 1
    else:
        high = mid - 1
return -1
```
- **Precondition:** A is sorted.  
- **Invariant:** If x exists, it lies in A[low..high].  
- **Postcondition:** Returns a valid index of x or -1.  
- **Time:** O(log n), **Space:** O(1).

**Insertion Sort (Invariant)**
- Invariant: After i-th iteration, prefix A[0..i] is sorted and contains the original elements of that prefix.

## 6. Common Mistakes
- Unclear or missing preconditions/postconditions.  
- Ambiguous pseudocode and inconsistent indentation.  
- Ignoring edge cases (empty inputs, duplicates, boundaries).

## 7. Summary
- Explicit specs and readable pseudocode are essential for correctness.  
- Invariants and termination arguments provide formal assurance.  
- Complexity notes guide practical usage.

## 8. Quick Revision
- Inputs/Outputs, Preconditions/Postconditions, Invariants, Termination.  
- Pseudocode best practices and clarity.  
- Complexity annotations.

## 9. Practice Prompts
1. Write pseudocode for selection sort and state an invariant.  
2. Specify pre/postconditions for merging two sorted arrays.  
3. Prove termination for a loop that halves the search interval each step.  
4. Annotate complexity for common algorithms (search, sort, merge).

---

⬅️ [Previous: Chapter 01 - Introduction to Algorithms](Chapter_01_Introduction_to_Algorithms.md) | 🏠 [Module 01](.) | 📖 [Next: Chapter 03 - Algorithms and Analysis](Chapter_03_Algorithms_and_Analysis.md)