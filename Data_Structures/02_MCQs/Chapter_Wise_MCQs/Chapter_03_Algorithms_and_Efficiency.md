# Chapter 03: Algorithms and Efficiency - MCQs

## Level 1: Basic / Conceptual

**Q1. An algorithm must have:**

A. At least one input  
B. At least one output  
C. Infinite steps  
D. Ambiguous instructions

**Correct Answer:** B  
**Explanation:**  
An algorithm must produce at least one output. While algorithms typically have inputs, there can be algorithms with zero inputs (e.g., printing "Hello World"). It must be finite and unambiguous.  
**Difficulty Level:** Easy

---

**Q2. Which property of an algorithm ensures that each step is clear and unambiguous?**

A. Finiteness  
B. Definiteness  
C. Effectiveness  
D. Input

**Correct Answer:** B  
**Explanation:**  
Definiteness means each step of the algorithm must be precisely defined and unambiguous. There should be no room for multiple interpretations.  
**Difficulty Level:** Easy

---

**Q3. The property that an algorithm must terminate after a finite number of steps is called:**

A. Effectiveness  
B. Definiteness  
C. Finiteness  
D. Output

**Correct Answer:** C  
**Explanation:**  
Finiteness ensures that an algorithm must always terminate after executing a finite number of steps. It cannot run indefinitely.  
**Difficulty Level:** Easy

---

**Q4. What is the primary measure of an algorithm's efficiency?**

A. Number of lines of code  
B. Time and space complexity  
C. Programming language used  
D. Developer experience

**Correct Answer:** B  
**Explanation:**  
Algorithm efficiency is measured by time complexity (how long it takes) and space complexity (how much memory it uses), independent of implementation details.  
**Difficulty Level:** Easy

---

**Q5. Which of the following is NOT a characteristic of a good algorithm?**

A. Correctness  
B. Efficiency  
C. Complexity  
D. Clarity

**Correct Answer:** C  
**Explanation:**  
Good algorithms should be correct, efficient (fast and memory-efficient), and clear (easy to understand). Complexity is not desirable; simplicity is preferred.  
**Difficulty Level:** Easy

---

**Q6. The number of operations performed by an algorithm is dependent on:**

A. The programming language  
B. The size of the input  
C. The compiler used  
D. The operating system

**Correct Answer:** B  
**Explanation:**  
Algorithm efficiency (number of operations) fundamentally depends on the input size (n). Implementation details like language and compiler affect constant factors but not growth rate.  
**Difficulty Level:** Easy

---

**Q7. In algorithm analysis, what does 'n' typically represent?**

A. Number of operations  
B. Number of variables  
C. Size of the input  
D. Number of functions

**Correct Answer:** C  
**Explanation:**  
In algorithm analysis, 'n' conventionally represents the size of the input (e.g., number of elements in an array, number of nodes in a graph).  
**Difficulty Level:** Easy

---

**Q8. Which is more important for algorithm analysis?**

A. Actual running time  
B. Growth rate of running time  
C. Programming language  
D. Hardware specifications

**Correct Answer:** B  
**Explanation:**  
Algorithm analysis focuses on the growth rate (asymptotic behavior) of running time as input size increases, rather than exact times which depend on hardware and implementation.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q9. Consider two algorithms: Algorithm A takes 100n operations, Algorithm B takes n² operations. For what value of n do they take the same time?**

A. n = 50  
B. n = 100  
C. n = 200  
D. n = 10

**Correct Answer:** B  
**Explanation:**  
Set 100n = n². Dividing both sides by n: 100 = n. So n = 100 is where they are equal. For n > 100, Algorithm A is faster.  
**Difficulty Level:** Medium

---

**Q10. An algorithm with time complexity O(n log n) is generally considered:**

A. Constant time  
B. Linear time  
C. Efficient for large inputs  
D. Inefficient for all inputs

**Correct Answer:** C  
**Explanation:**  
O(n log n) is considered efficient for sorting and many other problems. It's worse than O(n) but much better than O(n²) for large inputs.  
**Difficulty Level:** Medium

---

**Q11. The best case time complexity of an algorithm is:**

A. Always O(1)  
B. The minimum time for any input of size n  
C. Always equal to average case  
D. Not important for analysis

**Correct Answer:** B  
**Explanation:**  
Best case represents the minimum time needed for the most favorable input of size n. It's important but not sufficient; worst case is usually more critical for guarantees.  
**Difficulty Level:** Medium

---

**Q12. Which algorithm design technique divides a problem into smaller subproblems?**

A. Greedy approach  
B. Divide and conquer  
C. Brute force  
D. Backtracking

**Correct Answer:** B  
**Explanation:**  
Divide and conquer breaks a problem into smaller independent subproblems, solves them recursively, and combines the results (e.g., merge sort, quick sort).  
**Difficulty Level:** Medium

---

**Q13. What is the time complexity of accessing an element in an array by index?**

A. O(1)  
B. O(n)  
C. O(log n)  
D. O(n²)

**Correct Answer:** A  
**Explanation:**  
Array elements can be accessed directly using their index through address calculation: Base + (index × size). This is a constant-time O(1) operation.  
**Difficulty Level:** Medium

---

**Q14. If Algorithm A has complexity O(n) and Algorithm B has O(n²), which statement is TRUE?**

A. A is always faster than B  
B. A is faster than B for sufficiently large n  
C. B is faster than A  
D. They have the same speed

**Correct Answer:** B  
**Explanation:**  
For sufficiently large n, O(n) will always be faster than O(n²). However, for small n, B might be faster due to constant factors hidden in Big O notation.  
**Difficulty Level:** Medium

---

**Q15. The space complexity of an algorithm includes:**

A. Only the input size  
B. Only the variables used  
C. Input space + auxiliary space  
D. Only the output size

**Correct Answer:** C  
**Explanation:**  
Total space complexity = input space (space for storing inputs) + auxiliary space (extra space used by the algorithm for variables, recursive calls, etc.).  
**Difficulty Level:** Medium

---

**Q16. An algorithm that always produces the correct result is said to have:**

A. Efficiency  
B. Correctness  
C. Optimality  
D. Completeness

**Correct Answer:** B  
**Explanation:**  
Correctness means the algorithm produces the correct output for all valid inputs. This is the most fundamental requirement of any algorithm.  
**Difficulty Level:** Medium

---

**Q17. Which of the following is an example of a greedy algorithm?**

A. Merge sort  
B. Dijkstra's shortest path  
C. Binary search  
D. Bubble sort

**Correct Answer:** B  
**Explanation:**  
Dijkstra's algorithm is a greedy algorithm that always chooses the next vertex with minimum distance. Merge sort is divide-and-conquer, binary search is a search technique.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Complex

**Q18. Consider an algorithm with nested loops: outer loop runs n times, inner loop runs i times (where i is the outer loop counter). What is the time complexity?**

A. O(n)  
B. O(n²)  
C. O(n log n)  
D. O(2ⁿ)

**Correct Answer:** B  
**Explanation:**  
Total operations = 1 + 2 + 3 + ... + n = n(n+1)/2 = O(n²). This is the classic triangular number sum.  
**Difficulty Level:** Hard

---

**Q19. What is the main limitation of empirical analysis (measuring actual running time)?**

A. It requires implementing the algorithm  
B. Results depend on hardware, language, and input  
C. It's time-consuming  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Empirical analysis requires implementation, and results are heavily dependent on specific hardware, programming language, compiler, and test inputs, making comparisons difficult.  
**Difficulty Level:** Hard

---

**Q20. An algorithm uses 10n² + 5n + 3 operations. What is its time complexity?**

A. O(n)  
B. O(n²)  
C. O(n³)  
D. O(10n²)

**Correct Answer:** B  
**Explanation:**  
In Big O notation, we keep only the highest degree term and drop constants: 10n² + 5n + 3 = O(n²).  
**Difficulty Level:** Hard

---

**Q21. Which of the following statements about algorithm efficiency is FALSE?**

A. An algorithm with better average case may have worse worst case  
B. Lower time complexity always means faster execution  
C. Space and time complexity can be traded off  
D. Best case analysis alone is insufficient

**Correct Answer:** B  
**Explanation:**  
Lower asymptotic complexity doesn't always mean faster execution for small inputs due to constant factors and hidden costs. For example, O(n log n) might be slower than O(n²) for small n.  
**Difficulty Level:** Hard

---

**Q22. The amortized time complexity of an operation is:**

A. Always equal to worst case  
B. Average time per operation over a sequence  
C. Always equal to best case  
D. The time for a single operation

**Correct Answer:** B  
**Explanation:**  
Amortized analysis considers the average time per operation over a worst-case sequence of operations. It's useful when occasional expensive operations are balanced by many cheap ones.  
**Difficulty Level:** Hard

---

**Q23. An algorithm that examines every possible solution is called:**

A. Greedy algorithm  
B. Brute force algorithm  
C. Divide and conquer  
D. Dynamic programming

**Correct Answer:** B  
**Explanation:**  
Brute force algorithms systematically enumerate all possible solutions and check each one. They're often inefficient (exponential complexity) but guarantee finding the solution.  
**Difficulty Level:** Hard

---

**Q24. In comparing algorithms, why is worst-case analysis most commonly used?**

A. It's easiest to calculate  
B. It provides guaranteed upper bound on performance  
C. It's the most accurate  
D. Best and average cases are hard to define

**Correct Answer:** B  
**Explanation:**  
Worst-case analysis provides a guaranteed performance bound - the algorithm will never perform worse than this, which is crucial for real-time and critical systems.  
**Difficulty Level:** Hard

---

**Q25. Which complexity class represents algorithms that can verify a solution in polynomial time but may not find it in polynomial time?**

A. P  
B. NP  
C. NP-Complete  
D. Exponential

**Correct Answer:** B  
**Explanation:**  
NP (Nondeterministic Polynomial time) problems can verify a solution in polynomial time. Whether they can be solved in polynomial time is the famous P vs NP question.  
**Difficulty Level:** Hard

---

**Q26. An algorithm with space complexity O(1) is called:**

A. Constant space algorithm  
B. In-place algorithm  
C. Linear space algorithm  
D. Both A and B

**Correct Answer:** D  
**Explanation:**  
O(1) space complexity means the algorithm uses a constant amount of extra space regardless of input size. Such algorithms are often called in-place algorithms.  
**Difficulty Level:** Hard

---

**Q27. Consider recursive algorithm analysis. If T(n) = 2T(n/2) + n, what is the complexity?**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(log n)

**Correct Answer:** B  
**Explanation:**  
This recurrence (from merge sort) has solution O(n log n) by Master Theorem: a=2, b=2, f(n)=n. Since f(n)=Θ(n^log₂2)=Θ(n), we have case 2, giving O(n log n).  
**Difficulty Level:** Hard

---

**Q28. The effectiveness property of an algorithm means:**

A. It solves the problem efficiently  
B. Every operation is basic enough to be done exactly in finite time  
C. It produces output  
D. It terminates

**Correct Answer:** B  
**Explanation:**  
Effectiveness means each step must be basic and feasible - executable in principle by a person using paper and pencil in finite time. It ensures practical computability.  
**Difficulty Level:** Hard

---

**Q29. Which algorithm paradigm builds solutions incrementally, making locally optimal choices?**

A. Divide and conquer  
B. Dynamic programming  
C. Greedy algorithm  
D. Backtracking

**Correct Answer:** C  
**Explanation:**  
Greedy algorithms make locally optimal choices at each step, hoping to find a global optimum. They don't always work but are efficient when applicable (e.g., Huffman coding).  
**Difficulty Level:** Hard

---

**Q30. What is the significance of analyzing average-case complexity?**

A. It's always equal to worst case  
B. It represents expected performance on typical inputs  
C. It's easier to compute than worst case  
D. It's not useful in practice

**Correct Answer:** B  
**Explanation:**  
Average-case analysis considers the expected running time over all possible inputs (often with assumed probability distribution), representing typical performance rather than guaranteed bounds.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 02 MCQs](Chapter_02_Built_in_Data_Types.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 04 MCQs ➡️](Chapter_04_Time_and_Space_Complexity.md)

</div>
