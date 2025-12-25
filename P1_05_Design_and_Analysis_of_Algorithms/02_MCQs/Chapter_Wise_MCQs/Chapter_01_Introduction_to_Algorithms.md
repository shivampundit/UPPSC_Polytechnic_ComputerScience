# Chapter 01: Introduction to Algorithms - MCQs

## Level 1: Basic / Conceptual

**Q1. What best defines an algorithm?**

A. A programming language  
B. A finite sequence of well-defined steps to solve a problem  
C. A compiler directive  
D. A hardware routine

**Correct Answer:** B  
**Explanation:** An algorithm is a finite, well-defined sequence of instructions for solving a problem, independent of language or hardware.  
**Difficulty Level:** Easy

---

**Q2. Which is NOT a property of a good algorithm?**

A. Finiteness  
B. Definiteness  
C. Ambiguity  
D. Effectiveness

**Correct Answer:** C  
**Explanation:** Algorithms must be unambiguous, finite, and effective; ambiguity violates definiteness.  
**Difficulty Level:** Easy

---

**Q3. An algorithm must accept:**

A. At least one input  
B. Zero or more inputs  
C. Exactly two inputs  
D. No inputs

**Correct Answer:** B  
**Explanation:** Algorithms may be defined with zero or more inputs.  
**Difficulty Level:** Easy

---

**Q4. The output property of an algorithm means:**

A. It prints debug logs  
B. It produces at least one result  
C. It stores in files only  
D. It always displays on screen

**Correct Answer:** B  
**Explanation:** Definition requires at least one output/result.  
**Difficulty Level:** Easy

---

**Q5. A program vs an algorithm differs because:**

A. Programs are ideas; algorithms are implementations  
B. Algorithms are conceptual; programs implement them in a language  
C. Programs always faster  
D. Algorithms only for math

**Correct Answer:** B  
**Explanation:** Algorithms are conceptual instructions; programs are their concrete implementations.  
**Difficulty Level:** Easy

---

**Q6. Pseudocode is used to:**

A. Execute directly on a CPU  
B. Specify algorithms in language-neutral form  
C. Replace code  
D. Define hardware

**Correct Answer:** B  
**Explanation:** Pseudocode expresses algorithms clearly without syntax constraints of a specific language.  
**Difficulty Level:** Easy

---

**Q7. Flowchart symbols represent:**

A. Memory addresses  
B. Algorithmic control and operations  
C. Compiler passes  
D. Hardware diagrams

**Correct Answer:** B  
**Explanation:** Flowcharts model control flow, I/O, decision points, and operations.  
**Difficulty Level:** Easy

---

**Q8. A priori analysis means:**

A. Empirical measurement post-implementation  
B. Mathematical analysis before coding  
C. Profiling  
D. Debugging

**Correct Answer:** B  
**Explanation:** A priori analysis evaluates complexity using mathematical models before coding.  
**Difficulty Level:** Easy

---

**Q9. A posteriori analysis means:**

A. Theoretical analysis  
B. Empirical measurement after coding  
C. Formal proof only  
D. Static analysis

**Correct Answer:** B  
**Explanation:** Measures actual time/memory on real hardware after implementation.  
**Difficulty Level:** Easy

---

**Q10. Algorithm effectiveness implies:**

A. Steps must be simple and feasible  
B. Code compiles  
C. Hardware efficiency  
D. GUI presence

**Correct Answer:** A  
**Explanation:** Each step should be basic enough to be carried out with finite resources.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Choosing an algorithm primarily depends on:**

A. Programming language popularity  
B. Problem constraints and resource limits  
C. GUI design  
D. IDE features

**Correct Answer:** B  
**Explanation:** Input size, time limits, memory constraints, and problem structure drive algorithm choice.  
**Difficulty Level:** Medium

---

**Q12. Which best describes correctness?**

A. Program compiles without errors  
B. Algorithm produces right output for all valid inputs and terminates  
C. Executes fast  
D. Uses minimal space

**Correct Answer:** B  
**Explanation:** Correctness includes partial correctness and termination.  
**Difficulty Level:** Medium

---

**Q13. Loop invariant is used to:**

A. Prove correctness of loops  
B. Estimate memory usage  
C. Measure cache misses  
D. Eliminate recursion

**Correct Answer:** A  
**Explanation:** Invariant holds before and after each iteration, aiding formal proofs.  
**Difficulty Level:** Medium

---

**Q14. Stability in sorting refers to:**

A. Deterministic runtime  
B. Preserving relative order of equal keys  
C. Minimal swaps  
D. In-place operation

**Correct Answer:** B  
**Explanation:** Stable sort keeps original order among equal keys; important in multi-key sorting.  
**Difficulty Level:** Medium

---

**Q15. Abstraction helps algorithm design by:**

A. Hiding irrelevant details to focus on structure  
B. Removing complexity entirely  
C. Eliminating data structures  
D. Avoiding analysis

**Correct Answer:** A  
**Explanation:** Abstractions simplify reasoning; data structures encapsulate representation details.  
**Difficulty Level:** Medium

---

**Q16. Asymptotic notation compares:**

A. Exact instruction counts  
B. Growth rates for large n  
C. Only empirical results  
D. GUI performance

**Correct Answer:** B  
**Explanation:** Describes dominating term(s) as input size tends to infinity.  
**Difficulty Level:** Medium

---

**Q17. The RAM model assumes:**

A. Unit-cost basic operations and uniform memory access  
B. Cache hierarchies  
C. Parallelism only  
D. GPU execution

**Correct Answer:** A  
**Explanation:** Unit-cost model abstracts hardware to simplify analysis.  
**Difficulty Level:** Medium

---

**Q18. Algorithm design paradigms include:**

A. Divide and conquer, Greedy, Dynamic Programming, Backtracking  
B. Only recursion  
C. Only brute force  
D. Only hashing

**Correct Answer:** A  
**Explanation:** Common paradigms structure algorithmic solutions across many problems.  
**Difficulty Level:** Medium

---

**Q19. Proof techniques for algorithms include:**

A. Induction and invariants  
B. Guesswork  
C. Simulation only  
D. Brute force

**Correct Answer:** A  
**Explanation:** Mathematical induction and invariants are standard for correctness proofs.  
**Difficulty Level:** Medium

---

**Q20. Time-space trade-off means:**

A. More time always means more space  
B. Sometimes we use extra space to reduce time or vice versa  
C. No relation  
D. Always reduce both

**Correct Answer:** B  
**Explanation:** Caching, precomputation, and data structures can trade memory for speed.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Comparing two algorithms A: O(n log n) and B: O(n²), for large n:**

A. B is better  
B. A is better  
C. Both equal  
D. Depends only on constants

**Correct Answer:** B  
**Explanation:** Asymptotically, n log n grows slower than n²; A scales better for large n.  
**Difficulty Level:** Hard

---

**Q22. The decision-tree model is useful to analyze:**

A. Sorting lower bounds  
B. Memory allocation  
C. Cache replacement  
D. GPU kernels

**Correct Answer:** A  
**Explanation:** Comparison-based sorting lower bound is Ω(n log n) via decision trees.  
**Difficulty Level:** Hard

---

**Q23. In the RAM model, which is typically unit-cost?**

A. Arithmetic and comparison  
B. Cache misses  
C. Disk I/O  
D. Network calls

**Correct Answer:** A  
**Explanation:** Abstract model counts primitive ops with unit cost; I/O costs excluded.  
**Difficulty Level:** Hard

---

**Q24. When constants dominate asymptotics:**

A. For small n the faster asymptotic may be slower in practice  
B. Never  
C. Always  
D. Only in parallel systems

**Correct Answer:** A  
**Explanation:** Large constants may make O(n) slower than O(n log n) on small sizes; asymptotics matter for large n.  
**Difficulty Level:** Hard

---

**Q25. Proving termination often uses:**

A. Ranking functions that strictly decrease and are bounded below  
B. Random delays  
C. Infinite loops  
D. Assertions only

**Correct Answer:** A  
**Explanation:** Show a measure decreases each step and cannot decrease indefinitely.  
**Difficulty Level:** Hard

---

**Q26. An adversary argument is used to:**

A. Establish lower bounds by constructing hard inputs  
B. Prove upper bounds  
C. Optimize constants  
D. Eliminate randomness

**Correct Answer:** A  
**Explanation:** Adversarial inputs demonstrate inherent difficulty in a class of algorithms.  
**Difficulty Level:** Hard

---

**Q27. Using amortized analysis early helps:**

A. Understand average performance over sequences of operations  
B. Remove worst cases  
C. Ignore spikes  
D. Focus only on best case

**Correct Answer:** A  
**Explanation:** Amortization spreads cost of occasional expensive operations across many cheap ones.  
**Difficulty Level:** Hard

---

**Q28. Problem reductions are crucial for:**

A. Relating complexities and transferring solutions  
B. Increasing code size  
C. Hiding bugs  
D. Avoiding proofs

**Correct Answer:** A  
**Explanation:** Reductions allow solving one problem using another’s algorithm; key in NP-completeness.  
**Difficulty Level:** Hard

---

**Q29. Asymptotic dominance A(n) = O(B(n)) means:**

A. A grows no faster than B up to constant factor  
B. A equals B  
C. A grows faster  
D. No relation

**Correct Answer:** A  
**Explanation:** There exist c, n0 such that A(n) ≤ c·B(n) for n ≥ n0.  
**Difficulty Level:** Hard

---

**Q30. Choosing data structures is part of algorithm design because:**

A. They determine feasible operations and complexities  
B. They have no effect  
C. Only aesthetics  
D. Only memory matters

**Correct Answer:** A  
**Explanation:** Data structures enable efficient access patterns; critical to overall performance.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: MCQ Home](../README.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 02 - Algorithm Specification & Pseudocode](Chapter_02_Algorithm_Specification_and_Pseudocode.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Start strong with fundamentals and clear definitions!**