# Chapter 07: Sorting and Order Statistics - MCQs

## Level 1: Basic / Conceptual

**Q1. The lower bound for comparison-based sorting is:**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(log n)

**Correct Answer:** B  
**Explanation:**  
Any comparison-based sorting algorithm requires at least Ω(n log n) comparisons in the worst case. This is proven using decision tree model - n! possible permutations require log₂(n!) ≈ n log n comparisons to distinguish.  
**Difficulty Level:** Easy

---

**Q2. Counting Sort runs in:**

A. O(n log n)  
B. O(n²)  
C. O(n + k) where k is range  
D. O(2ⁿ)

**Correct Answer:** C  
**Explanation:**  
Counting Sort doesn't use comparisons. It counts occurrences of each value (O(n)), then builds output array using cumulative counts (O(k)). Total: O(n + k). Efficient when k = O(n).  
**Difficulty Level:** Easy

---

**Q3. The kth order statistic is:**

A. Sorted element  
B. kth smallest element  
C. kth largest element  
D. Both B and C depending on convention

**Correct Answer:** D  
**Explanation:**  
Order statistics refer to elements at specific positions in sorted order. kth smallest (1st = min, n/2th = median, nth = max) or kth largest depending on convention. Finding kth smallest is called selection problem.  
**Difficulty Level:** Easy

---

**Q4. QuickSelect algorithm finds kth smallest in:**

A. O(n²) worst case  
B. O(n) expected time  
C. O(n log n) always  
D. O(k) time

**Correct Answer:** B  
**Explanation:**  
QuickSelect uses partitioning like QuickSort but recurses only on one side. Expected time: O(n). Worst case: O(n²) with bad pivots. Randomized version achieves O(n) expected time.  
**Difficulty Level:** Easy

---

**Q5. Radix Sort sorts integers by:**

A. Comparing values  
B. Processing digit by digit  
C. Random selection  
D. Binary search

**Correct Answer:** B  
**Explanation:**  
Radix Sort processes integers digit by digit (LSD or MSD), using stable sort (like Counting Sort) for each digit. For d-digit numbers: O(d(n + k)). No comparisons needed.  
**Difficulty Level:** Easy

---

**Q6. Finding minimum and maximum simultaneously requires:**

A. 2n comparisons  
B. 3n/2 comparisons  
C. n comparisons  
D. n log n comparisons

**Correct Answer:** B  
**Explanation:**  
Optimal algorithm: Compare elements pairwise, then compare smaller with min and larger with max. For n elements: n/2 + n/2 + n/2 = 3n/2 comparisons, better than separate searches (2n).  
**Difficulty Level:** Easy

---

**Q7. Bucket Sort is efficient when:**

A. Elements are uniformly distributed  
B. Elements are sorted  
C. n is small  
D. Never efficient

**Correct Answer:** A  
**Explanation:**  
Bucket Sort distributes elements into buckets based on range, sorts buckets individually. Works best with uniform distribution - each bucket gets few elements. Average O(n), worst O(n²) if all in one bucket.  
**Difficulty Level:** Easy

---

**Q8. A stable sorting algorithm:**

A. Never crashes  
B. Preserves relative order of equal elements  
C. Has O(n log n) complexity  
D. Uses no extra space

**Correct Answer:** B  
**Explanation:**  
Stability means equal elements maintain their original relative order after sorting. Merge Sort, Counting Sort are stable. Quick Sort, Heap Sort are typically unstable. Important for multi-key sorting.  
**Difficulty Level:** Easy

---

**Q9. In-place sorting means:**

A. Sort in original location  
B. Use O(1) or O(log n) extra space  
C. No swaps needed  
D. Always O(n log n)

**Correct Answer:** B  
**Explanation:**  
In-place algorithms use constant O(1) or logarithmic O(log n) extra space beyond input. Examples: QuickSort, HeapSort. Merge Sort uses O(n) extra space, not in-place. Counting Sort uses O(k) space.  
**Difficulty Level:** Easy

---

**Q10. The median of an array is:**

A. Average value  
B. Middle element when sorted  
C. Most frequent element  
D. First element

**Correct Answer:** B  
**Explanation:**  
Median is the middle element in sorted order: (n+1)/2th element for odd n, or average of n/2th and (n/2+1)th for even n. It's the 50th percentile order statistic.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Why can't comparison sorts beat O(n log n)?**

A. Computer limitation  
B. Information-theoretic bound from decision trees  
C. No reason  
D. Programmer limitation

**Correct Answer:** B  
**Explanation:**  
Decision tree model: each comparison gives 1 bit of information. To distinguish n! permutations requires log₂(n!) ≈ n log n comparisons. This is information-theoretic lower bound, independent of algorithm cleverness.  
**Difficulty Level:** Medium

---

**Q12. When is Counting Sort preferred over QuickSort?**

A. Never  
B. When range k = O(n) and values are integers  
C. Always  
D. When n is large

**Correct Answer:** B  
**Explanation:**  
Counting Sort: O(n + k). QuickSort: O(n log n). When k = O(n), Counting Sort is O(n) < O(n log n). But requires integer values and small range. If k >> n or non-integers, QuickSort better.  
**Difficulty Level:** Medium

---

**Q13. Median-of-medians algorithm guarantees:**

A. O(n²) worst case  
B. O(n log n) worst case  
C. O(n) worst case  
D. O(log n) worst case

**Correct Answer:** C  
**Explanation:**  
Median-of-medians finds good pivot deterministically, guaranteeing at least 30% elements eliminated per recursion. Recurrence: T(n) = T(n/5) + T(7n/10) + O(n) = O(n) worst case. Complex but theoretically optimal.  
**Difficulty Level:** Medium

---

**Q14. Randomized QuickSelect expected time is O(n) because:**

A. Lucky guess  
B. Expected partition is balanced  
C. It's sorted  
D. Uses counting

**Correct Answer:** B  
**Explanation:**  
Random pivot gives expected 50-50 split. Expected recurrence: T(n) = T(n/2) + O(n) = O(n + n/2 + n/4 + ...) = O(2n) = O(n). High probability of good pivots averages out.  
**Difficulty Level:** Medium

---

**Q15. External sorting (data > RAM) typically uses:**

A. QuickSort  
B. Multi-way merge sort  
C. Bubble Sort  
D. Selection Sort

**Correct Answer:** B  
**Explanation:**  
External sort: divide data into chunks fitting in RAM, sort each, then k-way merge from disk. Minimizes disk I/O (most expensive operation). Example: sort 100GB with 1GB RAM using 100-way merge.  
**Difficulty Level:** Medium

---

**Q16. Finding kth largest is same as finding:**

A. kth smallest  
B. (n-k+1)th smallest  
C. (n-k)th smallest  
D. (k-1)th smallest

**Correct Answer:** B  
**Explanation:**  
kth largest = (n-k+1)th smallest. Example: in array of 10, 3rd largest is 8th smallest. Max (1st largest) = nth smallest. Min (nth largest) = 1st smallest. Just different perspectives.  
**Difficulty Level:** Medium

---

**Q17. Counting inversions in array takes:**

A. O(n²) brute force  
B. O(n log n) with modified merge sort  
C. O(n) with counting  
D. Both A and B

**Correct Answer:** D  
**Explanation:**  
Inversion: pair (i,j) where i < j but arr[i] > arr[j]. Brute force: check all pairs O(n²). Clever: count during merge sort when merging - right element goes before left = inversions. O(n log n).  
**Difficulty Level:** Medium

---

**Q18. Bucket Sort with n buckets and n elements has:**

A. O(n) average  
B. O(n²) worst  
C. Both A and B  
D. O(n log n) always

**Correct Answer:** C  
**Explanation:**  
Average (uniform distribution): O(n + n·1) = O(n). Worst (all in one bucket): O(n²) sorting that bucket. Depends critically on input distribution. Works well for floating points in [0,1).  
**Difficulty Level:** Medium

---

**Q19. LSD Radix Sort vs MSD Radix Sort:**

A. LSD sorts from least significant digit  
B. MSD can stop early for variable-length keys  
C. Both process digits differently  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
LSD (Least Significant Digit): right to left, simple, needs all digits. MSD (Most Significant Digit): left to right, recursive, can stop early for strings. Both O(d(n+k)) but different properties.  
**Difficulty Level:** Medium

---

**Q20. Top-k elements from n-element stream efficiently:**

A. Sort all: O(n log n)  
B. Min-heap of size k: O(n log k)  
C. Max-heap: O(n)  
D. Both B is most efficient

**Correct Answer:** D  
**Explanation:**  
Maintain min-heap of k largest elements. For each element: if larger than heap min, remove min and insert new. Total: O(n log k). Better than full sort O(n log n) when k << n.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Problem Solving

**Q21. Prove comparison sort lower bound using decision trees:**

A. Tree has n! leaves, height ≥ log₂(n!)  
B. Stirling: log₂(n!) ≈ n log₂ n  
C. Height = worst-case comparisons  
D. All of the above proves Ω(n log n)

**Correct Answer:** D  
**Explanation:**  
Decision tree: internal nodes = comparisons, leaves = permutations. Must have ≥ n! leaves to distinguish all permutations. Binary tree with n! leaves has height ≥ log₂(n!). Stirling's approximation: log₂(n!) ≈ n log₂ n - n log₂ e = Θ(n log n).  
**Difficulty Level:** Hard

---

**Q22. Median-of-medians: why 70% guarantee?**

A. Groups of 5, median eliminates 3/10 each side  
B. At least 3n/10 smaller, 3n/10 larger  
C. Recurrence T(n) ≤ T(n/5) + T(7n/10) + cn  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Divide n into groups of 5, find median of each (n/5 medians). Median-of-medians M guarantees: ≥3n/10 elements ≤ M and ≥3n/10 elements ≥ M. So at most 7n/10 remain. Recurrence solves to O(n).  
**Difficulty Level:** Hard

---

**Q23. Why is randomized QuickSelect simpler than deterministic?**

A. Random pivot: simple, expected O(n)  
B. Median-of-medians: complex, guaranteed O(n)  
C. Practice prefers randomized for simplicity  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Randomized: Pick random pivot, partition, recurse one side. Simple code, O(n) expected, O(n²) worst (rare). Deterministic: Median-of-medians complex, O(n) worst guaranteed. Real-world uses randomized for simplicity despite worst case.  
**Difficulty Level:** Hard

---

**Q24. Lower bound for finding both min and max:**

A. 2n - 3 comparisons (tournament method)  
B. 3n/2 - 2 comparisons (pairwise method)  
C. B is optimal  
D. Can't be less than n

**Correct Answer:** C  
**Explanation:**  
Lower bound: need ⌈n/2⌉ comparisons to establish potential min candidates, ⌊n/2⌋ for max candidates, n - 1 total to find both. Achievable by pairwise: 3⌈n/2⌉ - 2 comparisons. Proven optimal via adversary argument.  
**Difficulty Level:** Hard

---

**Q25. Counting Sort stability: why important for Radix Sort?**

A. Radix Sort processes digits sequentially  
B. Stability preserves previous sorting  
C. Unstable would scramble earlier digit sorts  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
LSD Radix Sort: sort by rightmost digit (stable), then next digit (stable), etc. Stability ensures earlier sorts preserved. If unstable, sorting digit d scrambles work from digits 1..d-1. Example: [170, 45] → sort by 1s → [170, 45] → sort by 10s stable keeps order.  
**Difficulty Level:** Hard

---

**Q26. Order statistics in expected linear time with SELECT:**

A. Random pivot gives balanced partition  
B. Expected partition: max(left, right) ≤ 3n/4  
C. Recurrence: T(n) ≤ T(3n/4) + O(n) = O(n)  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Randomized SELECT: partition around random pivot. Expected case: pivot rank between n/4 and 3n/4 with probability 1/2. Expected recurrence: T(n) ≤ T(3n/4) + cn. Solves to T(n) = O(n). High-probability bound also possible.  
**Difficulty Level:** Hard

---

**Q27. Cache-efficient sorting: why Merge Sort beats Quick Sort?**

A. Merge Sort: sequential access, predictable  
B. QuickSort: random pivot access, cache misses  
C. Modern CPUs: prefetching helps Merge Sort  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Merge Sort: sequential merging, excellent spatial locality, predictable for prefetching. QuickSort: partitioning scattered memory access, worse cache. Modern CPUs with large caches favor Merge Sort. But QuickSort has better constants, so k depends on n and cache size.  
**Difficulty Level:** Hard

---

**Q28. Why is parallel sorting harder than sequential?**

A. Load balancing across processors  
B. Synchronization overhead  
C. Cache coherence issues  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Parallel challenges: balanced work distribution, avoiding contention, minimizing synchronization, managing shared cache. Sample Sort: sample to split evenly, sort locally, merge. Requires Θ(n/p) work per processor, O(n/p log(n/p) + n) overall with p processors.  
**Difficulty Level:** Hard

---

**Q29. Sorting networks: why O(log² n) depth possible?**

A. Bitonic sort: O(log² n) stages  
B. Each stage: O(log n) comparisons  
C. Oblivious comparisons, data-independent  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Sorting network: fixed comparison sequence independent of data. Bitonic sorter: recursively build bitonic sequences, split. Depth (parallel time): O(log² n). Width: O(n log² n) comparators. AKS network achieves O(log n) depth but impractical constants.  
**Difficulty Level:** Hard

---

**Q30. Approximate quantiles in streaming data:**

A. q-digest or t-digest structures  
B. Trade accuracy for space  
C. O(1/ε) space for ε-approximate quantile  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Streaming quantiles: can't store all n elements. Approximate: return value within rank ±εn. Algorithms: GK algorithm (O(1/ε log(εn)) space), t-digest (adaptive), Count-Min sketch variants. Useful for large-scale analytics, monitoring.  
**Difficulty Level:** Hard

---

## 📝 Navigation

[← Previous: Chapter 06](Chapter_06_Performance_Measurements.md) | [Next: Chapter 08 →](Chapter_08_Red_Black_Trees.md)

[🏠 Back to MCQs Home](../README.md) | [📚 Back to Main](../../README.md)
