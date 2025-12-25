# Chapter 06: Time-Space Trade-off - MCQs

## Level 1: Basic / Conceptual

**Q1. The time-space trade-off principle states that:**

A. More space always means less time  
B. You can often reduce time complexity by using additional space  
C. Space and time are always inversely proportional  
D. Memory is always more important than speed

**Correct Answer:** B  
**Explanation:**  
Time-space trade-off means you can often reduce time complexity by using extra space for storing intermediate results, lookup tables, or precomputed values. The relationship isn't always inverse - sometimes both can be optimized together.  
**Difficulty Level:** Easy

---

**Q2. Which technique demonstrates time-space trade-off?**

A. Bubble sort  
B. Linear search  
C. Memoization in dynamic programming  
D. Simple recursion without storing results

**Correct Answer:** C  
**Explanation:**  
Memoization stores previously computed results in memory (extra space) to avoid recomputation, significantly reducing time complexity. For example, Fibonacci with memoization goes from O(2^n) to O(n) time.  
**Difficulty Level:** Easy

---

**Q3. A lookup table is an example of:**

A. Space optimization  
B. Time-space trade-off favoring time  
C. Memory compression  
D. In-place algorithm

**Correct Answer:** B  
**Explanation:**  
Lookup tables precompute and store results (using extra space) to provide O(1) access time. This trades space for faster retrieval time, favoring time efficiency over space efficiency.  
**Difficulty Level:** Easy

---

**Q4. Which is NOT a common application of time-space trade-off?**

A. Hash tables  
B. Caching  
C. Bubble sort  
D. Dynamic programming

**Correct Answer:** C  
**Explanation:**  
Bubble sort is a simple comparison-based sorting algorithm that doesn't inherently use time-space trade-off principles. Hash tables, caching, and dynamic programming all use extra space to improve time complexity.  
**Difficulty Level:** Easy

---

**Q5. In-place algorithms prioritize:**

A. Time over space  
B. Space over time  
C. Both equally  
D. Neither

**Correct Answer:** B  
**Explanation:**  
In-place algorithms use O(1) or very little extra space, prioritizing space efficiency. They may take more time than algorithms that use auxiliary space (like merge sort using O(n) space vs quicksort in-place).  
**Difficulty Level:** Easy

---

**Q6. Precomputation is a technique that:**

A. Reduces both time and space  
B. Uses extra space to save time during execution  
C. Reduces space usage  
D. Has no effect on complexity

**Correct Answer:** B  
**Explanation:**  
Precomputation calculates and stores results before they're needed (using extra space), so that during execution, results can be retrieved in O(1) time rather than computed again.  
**Difficulty Level:** Easy

---

**Q7. Which data structure best demonstrates time-space trade-off?**

A. Array (unsorted)  
B. Hash table  
C. Linked list  
D. Binary search on sorted array

**Correct Answer:** B  
**Explanation:**  
Hash tables use extra space for the hash array and handle collisions, but provide O(1) average-case lookup time. This is a classic time-space trade-off - more space for faster access.  
**Difficulty Level:** Easy

---

**Q8. Caching in computer systems is an example of:**

A. Time optimization only  
B. Space optimization only  
C. Time-space trade-off  
D. Neither time nor space optimization

**Correct Answer:** C  
**Explanation:**  
Caching stores frequently accessed data in faster but more expensive memory (using extra space) to reduce access time. This is a fundamental time-space trade-off in computer architecture.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q9. Fibonacci calculation without memoization has time complexity O(2^n). With memoization, it becomes:**

A. O(n²)  
B. O(n log n)  
C. O(n)  
D. O(log n)

**Correct Answer:** C  
**Explanation:**  
With memoization, each Fibonacci number is calculated once and stored. For F(n), we calculate F(0) through F(n) exactly once: n+1 calculations = O(n). Space complexity also becomes O(n) for storing results.  
**Difficulty Level:** Medium

---

**Q10. A program needs to frequently check if a number is prime. Which approach demonstrates time-space trade-off?**

A. Check divisibility each time  
B. Precompute and store prime numbers in a table  
C. Use binary search  
D. Use linked list storage

**Correct Answer:** B  
**Explanation:**  
Precomputing primes (e.g., using Sieve of Eratosthenes) and storing them uses O(n) space but allows O(1) lookup time. Checking divisibility each time takes O(√n) per check with no extra space.  
**Difficulty Level:** Medium

---

**Q11. String matching using the KMP algorithm vs naive approach demonstrates:**

A. Only time optimization  
B. Only space optimization  
C. Time-space trade-off  
D. No trade-off

**Correct Answer:** C  
**Explanation:**  
KMP algorithm preprocesses the pattern to create a failure function array (O(m) space), which helps avoid unnecessary comparisons, reducing time from O(nm) to O(n+m) where n is text length and m is pattern length.  
**Difficulty Level:** Medium

---

**Q12. Which statement about time-space trade-off is TRUE?**

A. More space always guarantees less time  
B. The trade-off is always beneficial  
C. The choice depends on constraints and requirements  
D. Space is always more important than time

**Correct Answer:** C  
**Explanation:**  
The decision to trade space for time (or vice versa) depends on the specific constraints: available memory, performance requirements, and the nature of the problem. Not all trade-offs are beneficial in all contexts.  
**Difficulty Level:** Medium

---

**Q13. Matrix chain multiplication using dynamic programming vs recursive approach:**

A. Uses less space and less time  
B. Uses more space but less time  
C. Uses less space but more time  
D. Uses more space and more time

**Correct Answer:** B  
**Explanation:**  
DP solution stores intermediate results in a table (O(n²) space), reducing time from exponential O(2^n) to polynomial O(n³). This is a classic example of trading space for time.  
**Difficulty Level:** Medium

---

**Q14. A compiler maintains a symbol table using hash tables instead of arrays. This represents:**

A. Space waste  
B. Time-space trade-off for faster lookups  
C. Poor design choice  
D. Space optimization

**Correct Answer:** B  
**Explanation:**  
Hash tables use more space (for hash array and collision handling) but provide O(1) average lookup time vs O(n) for linear search in arrays. Critical for compiler performance during symbol resolution.  
**Difficulty Level:** Medium

---

**Q15. The space complexity of memoized recursive solution is often:**

A. O(1)  
B. O(log n)  
C. O(n) or O(n²)  
D. Always exponential

**Correct Answer:** C  
**Explanation:**  
Memoization stores results of subproblems. For 1D problems, space is typically O(n); for 2D problems like matrix chain multiplication, it's O(n²). The space stores all unique subproblem results.  
**Difficulty Level:** Medium

---

**Q16. Tabulation vs Memoization in dynamic programming:**

A. Tabulation uses less space  
B. Memoization uses less space  
C. Both use same space  
D. Depends on the problem

**Correct Answer:** D  
**Explanation:**  
Space usage depends on the problem. Memoization only stores computed subproblems (potentially less space if many aren't needed), while tabulation computes all subproblems (more predictable space). Both demonstrate time-space trade-off.  
**Difficulty Level:** Medium

---

**Q17. Which scenario benefits LEAST from time-space trade-off?**

A. Repeated computations  
B. One-time calculations with limited memory  
C. Frequent lookups  
D. Recursive problems with overlapping subproblems

**Correct Answer:** B  
**Explanation:**  
One-time calculations with limited memory don't benefit from storing results (no reuse) and can't afford extra space. Time-space trade-off is most beneficial when results are reused multiple times.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Complex

**Q18. The Bellman-Ford algorithm uses O(V) space for distance array. An alternative using O(V²) space could:**

A. Never improve time complexity  
B. Potentially detect negative cycles faster  
C. Store shortest paths, not just distances  
D. Make the algorithm incorrect

**Correct Answer:** C  
**Explanation:**  
Using O(V²) space, we can store the actual paths (not just distances), trading space for the ability to reconstruct paths without additional traversal. This doesn't change the time complexity but provides more information.  
**Difficulty Level:** Hard

---

**Q19. Consider two algorithms: A uses O(n) space and O(n²) time; B uses O(n²) space and O(n log n) time. For n=10⁶:**

A. Always choose A  
B. Always choose B  
C. Depends on memory availability and time constraints  
D. Both are equivalent

**Correct Answer:** C  
**Explanation:**  
For n=10⁶: B uses ~1TB space (10¹²) but is much faster. A uses ~1MB space but takes ~10¹² operations. The choice depends on whether memory or time is the critical constraint, and available resources.  
**Difficulty Level:** Hard

---

**Q20. In competitive programming with time limits but memory limits:**

A. Always optimize for time  
B. Always optimize for space  
C. Balance based on specific limits  
D. Ignore both limits

**Correct Answer:** C  
**Explanation:**  
Competitive programming has both time (typically 1-2 seconds) and memory limits (typically 256-512 MB). The optimal solution balances both, sometimes choosing a slightly slower O(n) space solution over O(n²) if memory is tight.  
**Difficulty Level:** Hard

---

**Q21. Cache-oblivious algorithms are designed to:**

A. Ignore cache completely  
B. Work efficiently across cache hierarchies without explicit tuning  
C. Maximize cache misses  
D. Minimize memory usage only

**Correct Answer:** B  
**Explanation:**  
Cache-oblivious algorithms automatically benefit from any cache hierarchy without being tuned for specific cache sizes. They implicitly leverage time-space trade-offs at hardware level through good memory access patterns.  
**Difficulty Level:** Hard

---

**Q22. Space-efficient dynamic programming techniques include:**

A. Using rolling arrays to reduce space from O(n²) to O(n)  
B. Always using 2D tables  
C. Avoiding memoization  
D. Using recursion without storage

**Correct Answer:** A  
**Explanation:**  
Many DP problems only need the previous row/column of the table. Rolling arrays or space optimization techniques can reduce space from O(n²) to O(n) while maintaining O(n²) time complexity.  
**Difficulty Level:** Hard

---

**Q23. The optimal page replacement algorithm (MIN/OPT) is:**

A. Implementable in practice  
B. Theoretical only - requires future knowledge  
C. Worse than FIFO  
D. Uses no extra space

**Correct Answer:** B  
**Explanation:**  
MIN/OPT algorithm replaces the page that won't be used for the longest time - requires future knowledge, making it theoretical. It demonstrates the ultimate time-space trade-off if perfect prediction were possible.  
**Difficulty Level:** Hard

---

**Q24. Bloom filters demonstrate time-space trade-off by:**

A. Using minimal space with no false positives  
B. Using space efficiently but allowing false positives for faster lookups  
C. Using maximum space for accuracy  
D. Avoiding hash functions

**Correct Answer:** B  
**Explanation:**  
Bloom filters use bit arrays and multiple hash functions (space-efficient) for very fast O(k) membership testing, but may have false positives (claiming element exists when it doesn't). Trade accuracy for space and speed.  
**Difficulty Level:** Hard

---

**Q25. In distributed systems, replication represents:**

A. Space-time trade-off (more space for faster access)  
B. Only space waste  
C. Only time waste  
D. Neither trade-off

**Correct Answer:** A  
**Explanation:**  
Data replication stores multiple copies (more space) to provide faster access (closer replicas), higher availability, and better fault tolerance. Classic distributed systems time-space trade-off at large scale.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 05 MCQs](Chapter_05_Asymptotic_Notations.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 07 MCQs ➡️](Chapter_07_Abstract_Data_Types.md)

</div>
