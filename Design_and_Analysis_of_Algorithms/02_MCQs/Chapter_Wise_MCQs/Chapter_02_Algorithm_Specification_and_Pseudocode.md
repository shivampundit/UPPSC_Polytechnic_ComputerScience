# Chapter 02: Algorithm Specification & Pseudocode - MCQs

## Level 1: Basic / Conceptual

**Q1. Algorithm specification should include:**

A. Only code  
B. Clear input, output, and steps  
C. Hardware diagrams  
D. UI layouts

**Correct Answer:** B  
**Explanation:** Formal specification clarifies what the algorithm expects, produces, and does.  
**Difficulty Level:** Easy

---

**Q2. Pseudocode aims to be:**

A. Language-specific  
B. Readable, concise, and language-neutral  
C. Compilable  
D. Hardware-aware

**Correct Answer:** B  
**Explanation:** Pseudocode communicates algorithm logic without strict syntax.  
**Difficulty Level:** Easy

---

**Q3. Indentation in pseudocode conveys:**

A. Loops and conditional block structure  
B. Hardware levels  
C. Variable types  
D. Compiler phases

**Correct Answer:** A  
**Explanation:** Indentation shows nesting for conditionals/loops, aiding clarity.  
**Difficulty Level:** Easy

---

**Q4. Input preconditions specify:**

A. Assumptions required for correctness  
B. Styling guides  
C. Memory addresses  
D. Test cases only

**Correct Answer:** A  
**Explanation:** Preconditions define valid input ranges and required invariants.  
**Difficulty Level:** Easy

---

**Q5. Postconditions specify:**

A. Output properties after execution  
B. Function names  
C. IDE settings  
D. Logging levels

**Correct Answer:** A  
**Explanation:** Statements about results and state after algorithm finishes.  
**Difficulty Level:** Easy

---

**Q6. Loop invariant is:**

A. A condition true before and after each iteration  
B. A runtime flag  
C. A compiler directive  
D. A caching rule

**Correct Answer:** A  
**Explanation:** Invariants prove loop correctness and termination progress.  
**Difficulty Level:** Easy

---

**Q7. Assertions in pseudocode are used to:**

A. State conditions that must hold at specific points  
B. Replace code  
C. Allocate memory  
D. Format text

**Correct Answer:** A  
**Explanation:** Assertions aid reasoning and debugging.  
**Difficulty Level:** Easy

---

**Q8. Worst-case, best-case, average-case are:**

A. Implementation details  
B. Complexity scenarios  
C. Compiler modes  
D. Error types

**Correct Answer:** B  
**Explanation:** Scenarios considered during analysis/specification.  
**Difficulty Level:** Easy

---

**Q9. Step counting in specification helps:**

A. Estimate time complexity  
B. Choose compiler  
C. Draw UI  
D. Allocate disk

**Correct Answer:** A  
**Explanation:** Counting fundamental operations yields complexity estimates.  
**Difficulty Level:** Easy

---

**Q10. A clear algorithm description should avoid:**

A. Ambiguity  
B. Structure  
C. Examples  
D. Constraints

**Correct Answer:** A  
**Explanation:** Ambiguity prevents correctness and reproducibility.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Example pseudocode for linear search correctness relies on:**

A. A loop invariant that tracks whether target found in visited prefix  
B. Hash table analysis  
C. GPU execution model  
D. Tree rotations

**Correct Answer:** A  
**Explanation:** Invariant: at iteration i, target not found earlier → check A[i].  
**Difficulty Level:** Medium

---

**Q12. Precondition for binary search includes:**

A. Array sorted in non-decreasing order  
B. Array unsorted  
C. Empty array only  
D. Duplicates forbidden

**Correct Answer:** A  
**Explanation:** Binary search requires sorted input to function correctly.  
**Difficulty Level:** Medium

---

**Q13. Postcondition for binary search returning index j:**

A. A[j] equals target or j = -1 if not found  
B. j always ≥ 0  
C. Array sorted  
D. No duplicates

**Correct Answer:** A  
**Explanation:** Ensures correctness of outcome.  
**Difficulty Level:** Medium

---

**Q14. Termination argument for decreasing `high - low` uses:**

A. Ranking function that strictly decreases each iteration  
B. Random restarts  
C. Cache eviction  
D. I/O blocking

**Correct Answer:** A  
**Explanation:** `high - low` decreases → loop ends when `low > high`.  
**Difficulty Level:** Medium

---

**Q15. Pseudocode variable naming should be:**

A. Descriptive and consistent  
B. Arbitrary  
C. Hidden  
D. Random

**Correct Answer:** A  
**Explanation:** Clarity and consistency improve understanding and reduce errors.  
**Difficulty Level:** Medium

---

**Q16. Specifying edge cases in algorithms is important to:**

A. Ensure correctness for minimal/maximal inputs  
B. Improve GUI  
C. Increase file size  
D. Reduce comments

**Correct Answer:** A  
**Explanation:** Edge cases (empty, single element, duplicates) must be handled explicitly.  
**Difficulty Level:** Medium

---

**Q17. Stable sorting specification includes:**

A. Equal keys retain relative order  
B. In-place only  
C. Recursive only  
D. External memory

**Correct Answer:** A  
**Explanation:** Stability is a property to specify and verify.  
**Difficulty Level:** Medium

---

**Q18. Documenting complexity in specification helps:**

A. Users understand performance expectations  
B. Choose font  
C. Enable caching  
D. Create binaries

**Correct Answer:** A  
**Explanation:** Complexity notes guide algorithm selection and resource planning.  
**Difficulty Level:** Medium

---

**Q19. Pseudocode conventions often include:**

A. FOR/WHILE keywords, indentation, clear termination  
B. Assembly macros  
C. Compiler flags  
D. Hardware registers

**Correct Answer:** A  
**Explanation:** Standard conventions enhance clarity and readability.  
**Difficulty Level:** Medium

---

**Q20. Specification usually states assumptions like:**

A. Input type, range, order, uniqueness  
B. OS version  
C. IDE theme  
D. Screen size

**Correct Answer:** A  
**Explanation:** Assumptions are necessary for correctness and complexity guarantees.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Proving partial correctness of insertion sort uses:**

A. Loop invariant: prefix A[0..i] is sorted after iteration i  
B. Hash invariants  
C. Cache invariants  
D. Random priorities

**Correct Answer:** A  
**Explanation:** Maintain invariant across iterations; final state implies sorted array.  
**Difficulty Level:** Hard

---

**Q22. Termination of insertion sort follows from:**

A. Outer loop reaches n, inner while terminates as j decreases to 0  
B. Randomness  
C. GPU warp sync  
D. OS scheduler

**Correct Answer:** A  
**Explanation:** Ranking measures (i and j) ensure termination.  
**Difficulty Level:** Hard

---

**Q23. Hoare logic uses:**

A. Pre/postconditions and assertions to reason about correctness  
B. Timers only  
C. Network models  
D. Hardware proofs

**Correct Answer:** A  
**Explanation:** Formal system for reasoning about programs and algorithms.  
**Difficulty Level:** Hard

---

**Q24. Worst-case specification for quicksort partition involves:**

A. O(n) partition and potential O(n²) overall in worst case  
B. O(1) always  
C. O(n log n) guaranteed  
D. No worst case

**Correct Answer:** A  
**Explanation:** Partition is O(n); pivot choice may lead to worst-case O(n²) without randomization/median-of-three.  
**Difficulty Level:** Hard

---

**Q25. Average-case quicksort runtime with random pivot is:**

A. O(n log n)  
B. O(n²)  
C. O(n)  
D. O(log n)

**Correct Answer:** A  
**Explanation:** Expected balanced partitions lead to O(n log n) average-case behavior.  
**Difficulty Level:** Hard

---

**Q26. In specifications, stability vs in-place are:**

A. Independent properties that may conflict  
B. The same thing  
C. Irrelevant  
D. Always compatible

**Correct Answer:** A  
**Explanation:** Achieving both may be challenging; trade-offs exist.  
**Difficulty Level:** Hard

---

**Q27. Proving binary search correctness requires:**

A. Maintaining invariant: target (if present) lies in [low..high] range  
B. Hashing proof  
C. Cache proof  
D. BFS proof

**Correct Answer:** A  
**Explanation:** Update bounds correctly to preserve invariant until termination.  
**Difficulty Level:** Hard

---

**Q28. Guard conditions in pseudocode help:**

A. Prevent invalid states and ensure safe transitions  
B. Improve graphics  
C. Allocate memory  
D. Set breakpoints

**Correct Answer:** A  
**Explanation:** Guards are conditions that must hold before executing a block.  
**Difficulty Level:** Hard

---

**Q29. Specification of data structure operations should include:**

A. Pre/postconditions and complexity of each operation  
B. Only names  
C. Only code samples  
D. Only diagrams

**Correct Answer:** A  
**Explanation:** Clear operation contracts and performance expectations.  
**Difficulty Level:** Hard

---

**Q30. When translating pseudocode to code, preserve:**

A. Invariants, boundary conditions, and control flow  
B. Comments only  
C. Variable names only  
D. Indentation only

**Correct Answer:** A  
**Explanation:** Ensure correctness properties are maintained in implementation.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 01 - Introduction to Algorithms](Chapter_01_Introduction_to_Algorithms.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 03 - Algorithms and Analysis](Chapter_03_Algorithms_and_Analysis.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Specifications and pseudocode clarify correctness and performance.**