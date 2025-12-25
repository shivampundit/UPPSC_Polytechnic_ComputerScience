# Chapter 15: Sorting Algorithms - MCQs

## Level 1: Basic / Conceptual

**Q1. A sorting algorithm is stable if it:**

A. Uses O(1) extra space  
B. Preserves relative order of equal keys  
C. Has O(n log n) time  
D. Uses recursion

**Correct Answer:** B  
**Explanation:** Stability means equal elements appear in the output in the same relative order as in the input.  
**Difficulty Level:** Easy

---

**Q2. An in-place sorting algorithm typically uses:**

A. O(n) extra space  
B. O(1) extra space (or O(log n) due to recursion)  
C. O(n log n) extra space  
D. Unlimited extra space

**Correct Answer:** B  
**Explanation:** In-place means constant auxiliary space; recursive algorithms may incur O(log n) stack space.  
**Difficulty Level:** Easy

---

**Q3. The best-case time of insertion sort is:**

A. O(1)  
B. O(log n)  
C. O(n)  
D. O(n log n)

**Correct Answer:** C  
**Explanation:** On an already sorted array, insertion sort performs a single comparison per element.  
**Difficulty Level:** Easy

---

**Q4. The average-case time of quicksort is:**

A. O(n)  
B. O(n log n)  
C. O(n^2)  
D. O(log n)

**Correct Answer:** B  
**Explanation:** With random pivots, expected height is O(log n) and each level costs O(n).  
**Difficulty Level:** Easy

---

**Q5. The worst-case time of quicksort is:**

A. O(n log n)  
B. O(n)  
C. O(n log^2 n)  
D. O(n^2)

**Correct Answer:** D  
**Explanation:** Occurs when partitions are highly unbalanced (e.g., first/last pivot on sorted data).  
**Difficulty Level:** Easy

---

**Q6. The time complexity of merge sort is:**

A. O(n)  
B. O(n log n)  
C. O(n^2)  
D. O(log n)

**Correct Answer:** B  
**Explanation:** Two T(n/2) recursive calls plus O(n) merge yields T(n)=2T(n/2)+O(n).  
**Difficulty Level:** Easy

---

**Q7. The extra space required by standard merge sort is:**

A. O(1)  
B. O(log n)  
C. O(n log n)  
D. O(n)

**Correct Answer:** D  
**Explanation:** Merge needs auxiliary array proportional to input size in the standard implementation.  
**Difficulty Level:** Easy

---

**Q8. Heap sort is typically:**

A. Stable and in-place  
B. Unstable but in-place  
C. Stable but not in-place  
D. Neither stable nor in-place

**Correct Answer:** B  
**Explanation:** Heapsort uses O(1) extra space but does not preserve equal-key order.  
**Difficulty Level:** Easy

---

**Q9. Counting sort works efficiently when:**

A. Keys are integers from a small range  
B. Keys are arbitrary real numbers  
C. Input is almost sorted  
D. Input is linked lists

**Correct Answer:** A  
**Explanation:** Counting sort runs in O(n+k) for integer keys in range k.  
**Difficulty Level:** Easy

---

**Q10. The decision-tree lower bound for comparison sorting is:**

A. Ω(n)  
B. Ω(n^2)  
C. Ω(log n)  
D. Ω(n log n)

**Correct Answer:** D  
**Explanation:** Any comparison sort must distinguish n! permutations; log2(n!)=Ω(n log n).  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Choosing the pivot as median-of-three in quicksort helps to:**

A. Guarantee worst-case O(n log n)  
B. Reduce likelihood of worst-case on nearly sorted data  
C. Make the algorithm stable  
D. Reduce space to O(1)

**Correct Answer:** B  
**Explanation:** Median-of-three avoids consistently poor pivots on structured inputs.  
**Difficulty Level:** Medium

---

**Q12. Hoare partition vs Lomuto partition:**

A. Lomuto uses fewer swaps  
B. Hoare often uses fewer swaps and works well with repeated keys  
C. They are identical  
D. Hoare requires extra memory

**Correct Answer:** B  
**Explanation:** Hoare's scheme typically performs fewer swaps and partitions with fewer writes.  
**Difficulty Level:** Medium

---

**Q13. Timsort (Python/Java) is best described as:**

A. Unstable, in-place quicksort variant  
B. Stable heapsort variant  
C. Stable, adaptive merge-based sort using natural runs  
D. External merge sort

**Correct Answer:** C  
**Explanation:** Timsort detects and merges natural runs; it is stable and adaptive.  
**Difficulty Level:** Medium

---

**Q14. Radix sort requires subroutine stability because:**

A. It ensures correct ordering when processing less significant digits first  
B. It reduces time to O(n)  
C. It makes the algorithm in-place  
D. It guarantees O(n log n)

**Correct Answer:** A  
**Explanation:** LSD radix relies on stable passes so earlier-digit order is preserved.  
**Difficulty Level:** Medium

---

**Q15. The standard algorithm for external sorting is:**

A. External merge sort (run formation + multi-way merge)  
B. Heapsort  
C. Quicksort  
D. Counting sort

**Correct Answer:** A  
**Explanation:** Data too big for memory is sorted by merging sorted runs using k-way merge.  
**Difficulty Level:** Medium

---

**Q16. Introsort achieves worst-case O(n log n) by:**

A. Using only mergesort  
B. Switching from quicksort to heapsort at a depth limit  
C. Using counting sort always  
D. Using randomization exclusively

**Correct Answer:** B  
**Explanation:** Depth limit prevents quadratic behavior; introsort = quicksort + heapsort fallback.  
**Difficulty Level:** Medium

---

**Q17. Bucket sort runs in average O(n) when:**

A. Buckets are merged with heaps  
B. Keys are arbitrary strings  
C. Input is drawn uniformly from a fixed interval  
D. k = Θ(n log n)

**Correct Answer:** C  
**Explanation:** Uniform distribution yields expected constant bucket sizes and linear work.  
**Difficulty Level:** Medium

---

**Q18. Which is true of selection sort?**

A. Stable and O(n log n)  
B. Stable and O(n^2)  
C. Unstable and O(n log n)  
D. Unstable, O(n^2) comparisons with O(n) swaps

**Correct Answer:** D  
**Explanation:** Selection sort does Θ(n^2) comparisons but at most n−1 swaps; not stable.  
**Difficulty Level:** Medium

---

**Q19. The comparison lower bound follows from:**

A. Decision tree with ≥ n! leaves giving log2(n!) comparisons  
B. Pigeonhole principle  
C. Master theorem  
D. Amortized analysis

**Correct Answer:** A  
**Explanation:** Each permutation must map to a distinct leaf; height is Ω(log n!).  
**Difficulty Level:** Medium

---

**Q20. Which sort is both stable and in-place (ignoring recursion)?**

A. Insertion sort  
B. Merge sort  
C. Heapsort  
D. Quicksort

**Correct Answer:** A  
**Explanation:** Insertion sort is stable and uses O(1) extra space. Standard mergesort is not in-place.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. The Ω(n log n) lower bound for comparison sorts is proved using:**

A. Loop invariants  
B. Decision-tree model and counting n! permutations  
C. Exchange arguments  
D. Potential functions

**Correct Answer:** B  
**Explanation:** Minimum height of a binary tree with n! leaves is log2(n!).  
**Difficulty Level:** Hard

---

**Q22. Expected comparisons of randomized quicksort on n distinct keys is approximately:**

A. n log2 n  
B. 3 n log2 n  
C. ≈ 1.386 n log2 n (i.e., 2 n ln n)  
D. n^2/2

**Correct Answer:** C  
**Explanation:** H_n ≈ ln n + γ gives E[comparisons] ≈ 2(n+1)H_n − 4n ≈ 2 n ln n.  
**Difficulty Level:** Hard

---

**Q23. If quicksort always chooses the exact median as pivot, its worst-case time is:**

A. O(n log n)  
B. O(n^2)  
C. O(n log^2 n)  
D. Θ(n)

**Correct Answer:** A  
**Explanation:** Balanced partitions guarantee logarithmic depth and linear work per level.  
**Difficulty Level:** Hard

---

**Q24. Cache behavior comparison (typical implementations):**

A. Mergesort usually has better cache locality than quicksort  
B. Quicksort typically has better locality due to in-place partitioning  
C. Heapsort has best locality  
D. Counting sort has poorest locality

**Correct Answer:** B  
**Explanation:** Partitioning touches contiguous regions; mergesort accesses two arrays which may hurt locality.  
**Difficulty Level:** Hard

---

**Q25. Sorting n integers in [0, k) stably is possible in:**

A. O(n + k) time and O(n + k) space  
B. O(n log n) time and O(1) space  
C. O(k log n) time  
D. O(n^2) time and O(1) space

**Correct Answer:** A  
**Explanation:** Counting sort (stable) runs in linear time in n plus range size k.  
**Difficulty Level:** Hard

---

**Q26. Time of LSD radix sort with base b and d digits is:**

A. O(n log_b n)  
B. O(d log b)  
C. O(d (n + b))  
D. O((n + d) b)

**Correct Answer:** C  
**Explanation:** Each of d passes uses a stable bucket/counting sort in O(n + b).  
**Difficulty Level:** Hard

---

**Q27. Upper bound on comparisons in heapsort is:**

A. ≤ 2 n log2 n + O(n)  
B. ≤ n log2 n + O(n)  
C. ≤ n^2  
D. ≤ 3 n log2 n

**Correct Answer:** A  
**Explanation:** Building heap is linear; each delete-max needs O(log n) comparisons with a constant ≤ 2.  
**Difficulty Level:** Hard

---

**Q28. Worst-case for quicksort with first-element pivot is when input is:**

A. Random  
B. Already sorted ascending or descending  
C. With many duplicates only  
D. Nearly sorted

**Correct Answer:** B  
**Explanation:** First pivot is always min/max, giving unbalanced partitions and Θ(n^2) time.  
**Difficulty Level:** Hard

---

**Q29. Complexity of Timsort on already sorted input is:**

A. Θ(n log n)  
B. Θ(n log log n)  
C. Θ(n)  
D. Θ(1)

**Correct Answer:** C  
**Explanation:** Timsort detects long increasing runs and merges minimally; adaptive to presortedness.  
**Difficulty Level:** Hard

---

**Q30. Which algorithm is stable, adaptive, and merges pre-existing runs?**

A. Heapsort  
B. Quicksort  
C. Timsort  
D. Radix sort

**Correct Answer:** C  
**Explanation:** Timsort was designed to exploit natural runs and maintain stability.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 14 - Divide and Conquer Introduction](Chapter_14_Divide_and_Conquer_Introduction.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 16 - Matrix Multiplication](Chapter_16_Matrix_Multiplication.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
