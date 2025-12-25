# Chapter 06: Performance Measurements - MCQs

## Level 1: Basic / Conceptual

**Q1. Performance measurement in algorithms refers to:**

A. Only time complexity  
B. Only space complexity  
C. Empirical analysis of actual execution  
D. Theoretical analysis only

**Correct Answer:** C  
**Explanation:**  
Performance measurement involves empirical (actual) analysis of algorithm execution, measuring real-world metrics like execution time, memory usage, cache hits, etc. It complements theoretical complexity analysis with practical data.  
**Difficulty Level:** Easy

---

**Q2. Which tool is commonly used for profiling program execution?**

A. Compiler  
B. Debugger  
C. gprof/Valgrind  
D. Text editor

**Correct Answer:** C  
**Explanation:**  
Profiling tools like gprof (GNU Profiler), Valgrind, perf, and similar tools analyze program execution, identifying hotspots, memory leaks, and performance bottlenecks. They provide detailed execution statistics.  
**Difficulty Level:** Easy

---

**Q3. CPU cache affects performance by:**

A. Slowing down execution  
B. Reducing memory access time  
C. Increasing compilation time  
D. Has no effect

**Correct Answer:** B  
**Explanation:**  
CPU cache stores frequently accessed data closer to the processor, significantly reducing memory access time. Cache hits are much faster (~1-10 cycles) than RAM access (~100+ cycles), greatly improving performance.  
**Difficulty Level:** Easy

---

**Q4. Benchmarking is:**

A. Writing code  
B. Comparing algorithm performance using standard tests  
C. Debugging  
D. Compiling

**Correct Answer:** B  
**Explanation:**  
Benchmarking involves running standardized tests to compare performance of different algorithms or implementations. It uses consistent test cases, environments, and metrics for fair comparison.  
**Difficulty Level:** Easy

---

**Q5. Which hardware factor most affects algorithm performance?**

A. Monitor size  
B. Keyboard type  
C. CPU speed and RAM  
D. Mouse quality

**Correct Answer:** C  
**Explanation:**  
CPU speed (clock rate, cores) and RAM (size, speed) directly affect algorithm execution time and memory capacity. Faster CPU and more RAM generally improve performance for compute and memory-intensive algorithms.  
**Difficulty Level:** Easy

---

**Q6. A posteriori analysis is:**

A. Theoretical analysis before implementation  
B. Empirical analysis after implementation  
C. Mathematical proof  
D. Code review

**Correct Answer:** B  
**Explanation:**  
A posteriori (empirical) analysis involves measuring actual performance after implementing and running the algorithm. It provides real-world data but depends on hardware, language, and implementation quality.  
**Difficulty Level:** Easy

---

**Q7. Why take multiple measurements when benchmarking?**

A. To waste time  
B. To account for variability and noise  
C. It's not necessary  
D. To use more memory

**Correct Answer:** B  
**Explanation:**  
Multiple runs account for system variability (OS scheduling, cache state, background processes). Statistical methods (mean, median, standard deviation) on multiple measurements provide more reliable results.  
**Difficulty Level:** Easy

---

**Q8. Cache-friendly algorithms:**

A. Ignore memory access patterns  
B. Optimize for spatial and temporal locality  
C. Use random access  
D. Avoid arrays

**Correct Answer:** B  
**Explanation:**  
Cache-friendly algorithms exploit spatial locality (accessing nearby memory) and temporal locality (reusing recently accessed data). This maximizes cache hits, dramatically improving performance on modern processors.  
**Difficulty Level:** Easy

---

**Q9. Compiler optimization affects:**

A. Algorithm correctness  
B. Actual execution speed  
C. Asymptotic complexity  
D. Nothing

**Correct Answer:** B  
**Explanation:**  
Compiler optimizations (loop unrolling, inlining, dead code elimination) can significantly improve execution speed. However, they don't change asymptotic complexity - O(n²) remains O(n²) but with better constants.  
**Difficulty Level:** Easy

---

**Q10. Profiling helps identify:**

A. Syntax errors  
B. Performance bottlenecks  
C. Compilation errors  
D. Variable names

**Correct Answer:** B  
**Explanation:**  
Profiling reveals which functions/code sections consume most execution time or memory (hotspots). This guides optimization efforts to focus on code that matters most for overall performance.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. If an O(n²) algorithm runs in 1ms for n=100, estimate time for n=1000:**

A. 10ms  
B. 100ms  
C. 1000ms  
D. 10ms

**Correct Answer:** B  
**Explanation:**  
O(n²) means time ∝ n². When n increases 10× (100→1000), time increases 10² = 100×. So 1ms × 100 = 100ms. This assumes same machine, no caching effects, and pure O(n²) behavior.  
**Difficulty Level:** Medium

---

**Q12. Which metric is least affected by system load?**

A. Wall-clock time  
B. CPU cycles  
C. Instruction count  
D. Memory bandwidth

**Correct Answer:** C  
**Explanation:**  
Instruction count (number of instructions executed) is deterministic and independent of system load, CPU speed, or concurrent processes. Wall-clock time varies with load; CPU cycles vary with frequency scaling.  
**Difficulty Level:** Medium

---

**Q13. Amdahl's Law states that speedup is limited by:**

A. RAM size  
B. Sequential portion of program  
C. Compiler version  
D. Programming language

**Correct Answer:** B  
**Explanation:**  
Amdahl's Law: Speedup = 1 / ((1-P) + P/S), where P is parallelizable portion and S is speedup of that portion. The sequential portion (1-P) limits maximum speedup, even with infinite processors.  
**Difficulty Level:** Medium

---

**Q14. When comparing algorithms empirically, control for:**

A. Nothing  
B. Hardware, compiler, input size, input distribution  
C. Only input size  
D. Only hardware

**Correct Answer:** B  
**Explanation:**  
Fair comparison requires controlling: hardware (same machine), compiler (same version/flags), input size (same n), and input characteristics (random, sorted, worst-case). Change one variable at a time.  
**Difficulty Level:** Medium

---

**Q15. Cache miss penalty is typically:**

A. 0 cycles  
B. 1-2 cycles  
C. 100+ cycles  
D. 1000+ cycles

**Correct Answer:** C  
**Explanation:**  
L1 cache hit: ~4 cycles. L2 hit: ~10 cycles. L3 hit: ~40 cycles. RAM access (cache miss): ~100-300 cycles. This 25-100× penalty makes cache performance critical for modern algorithms.  
**Difficulty Level:** Medium

---

**Q16. Which data structure is most cache-friendly?**

A. Linked list  
B. Binary tree with pointers  
C. Array  
D. Hash table with chaining

**Correct Answer:** C  
**Explanation:**  
Arrays provide excellent spatial locality - elements are contiguous in memory. Sequential access gets maximum cache hits. Pointer-based structures (linked lists, trees) have poor locality, causing frequent cache misses.  
**Difficulty Level:** Medium

---

**Q17. Statistical significance in performance comparison means:**

A. Any difference matters  
B. Difference is unlikely due to random chance  
C. Faster is always better  
D. More runs are bad

**Correct Answer:** B  
**Explanation:**  
Statistical tests (t-test, ANOVA) determine if performance difference is significant or just random variation. Small differences with high variance may not be statistically significant (p-value > 0.05).  
**Difficulty Level:** Medium

---

**Q18. Memory bandwidth becomes bottleneck when:**

A. CPU is slow  
B. Algorithm is memory-intensive with poor locality  
C. Cache is large  
D. Never

**Correct Answer:** B  
**Explanation:**  
Memory bandwidth limits data transfer rate between RAM and CPU. Algorithms that access large data with poor locality (many cache misses) become memory-bound rather than CPU-bound.  
**Difficulty Level:** Medium

---

**Q19. Warm-up runs before benchmarking help:**

A. Nothing  
B. Populate caches and JIT compilation  
C. Slow down execution  
D. Clear memory

**Correct Answer:** B  
**Explanation:**  
Initial runs may be slower due to cold caches and JIT (Just-In-Time) compilation. Warm-up runs populate caches, complete JIT compilation, and reach steady state before measurement.  
**Difficulty Level:** Medium

---

**Q20. Big O constants matter when:**

A. Never  
B. Comparing algorithms with same asymptotic complexity  
C. n is infinite  
D. Always ignore constants

**Correct Answer:** B  
**Explanation:**  
When comparing two O(n log n) algorithms, constants matter. Merge Sort (6n log n) vs QuickSort (2n log n) - QuickSort is 3× faster despite same Big O. For different complexities, asymptotic dominates for large n.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Problem Solving

**Q21. Design experiment to measure cache effects on array vs linked list:**

A. Just run once and compare  
B. Vary sizes, measure at each size, plot performance  
C. Use small n only  
D. No way to measure

**Correct Answer:** B  
**Explanation:**  
Measure performance for increasing n (1K, 10K, 100K, 1M). Plot time vs n. Cache effects appear when data exceeds cache size - array performance degrades gracefully, linked list severely. Control other variables.  
**Difficulty Level:** Hard

---

**Q22. If algorithm A is 2× faster than B for n < 1000 but slower for n > 1000:**

A. A is always better  
B. B is always better  
C. Choice depends on typical input size  
D. They're equivalent

**Correct Answer:** C  
**Explanation:**  
Crossover point matters in practice. If typical n < 1000, use A. If n > 1000, use B. Hybrid approach: use A for small n, B for large n. Real-world performance depends on actual use case.  
**Difficulty Level:** Hard

---

**Q23. Roofline model analyzes:**

A. Only time  
B. Compute vs memory bandwidth bottlenecks  
C. Only space  
D. Syntax errors

**Correct Answer:** B  
**Explanation:**  
Roofline model plots performance (FLOPS) vs operational intensity (FLOPS/byte). Shows if algorithm is compute-bound (limited by CPU) or memory-bound (limited by bandwidth). Guides optimization strategy.  
**Difficulty Level:** Hard

---

**Q24. Why might O(n log n) algorithm be slower than O(n²) for n < 100?**

A. Impossible  
B. Higher constant factors or overhead  
C. Big O is wrong  
D. Measurement error

**Correct Answer:** B  
**Explanation:**  
O(n log n) algorithm might have constant c₁ = 1000, while O(n²) has c₂ = 1. For small n: 1000·n·log n > 1·n². Asymptotic analysis ignores constants, but they matter for small n. Examples: QuickSort vs Insertion Sort for small arrays.  
**Difficulty Level:** Hard

---

**Q25. To measure memory allocator overhead:**

A. Impossible to measure  
B. Compare execution with different allocators or pool allocation  
C. Ignore it  
D. Only matters for large n

**Correct Answer:** B  
**Explanation:**  
Run same algorithm with: standard malloc/free, custom allocator (jemalloc, tcmalloc), memory pool. Compare performance and fragmentation. Allocation overhead can dominate for algorithms with many small allocations.  
**Difficulty Level:** Hard

---

**Q26. Branch prediction affects performance of:**

A. All code equally  
B. Code with unpredictable branches  
C. Sequential code  
D. Nothing

**Correct Answer:** B  
**Explanation:**  
Modern CPUs predict branch outcomes to maintain pipeline. Misprediction (15-20 cycle penalty) hurts performance. Unpredictable branches (random data) suffer most. Predictable patterns (sorted data in binary search) perform better.  
**Difficulty Level:** Hard

---

**Q27. SIMD (Single Instruction Multiple Data) speedup requires:**

A. Any code  
B. Data parallelism and aligned data  
C. Single operations  
D. Pointer arithmetic

**Correct Answer:** B  
**Explanation:**  
SIMD processes multiple data elements simultaneously (e.g., 8 floats). Requires: data-parallel operations (same operation on array), aligned memory, and vectorizable code. Can achieve 4-8× speedup on suitable algorithms.  
**Difficulty Level:** Hard

---

**Q28. Energy efficiency of algorithm measured by:**

A. Time only  
B. Energy consumed per operation  
C. Space only  
D. Code length

**Correct Answer:** B  
**Explanation:**  
Energy = Power × Time. Energy-efficient algorithms minimize both computation time and power draw. Important for mobile/embedded systems. Cache-friendly algorithms are often more energy-efficient (cache uses less power than RAM).  
**Difficulty Level:** Hard

---

**Q29. Performance regression testing involves:**

A. Breaking code  
B. Detecting performance degradation across versions  
C. One-time measurement  
D. Ignoring old versions

**Correct Answer:** B  
**Explanation:**  
Continuous performance testing across code versions detects regressions (slowdowns). Compare each version against baseline. Alert if performance drops >5-10%. Catches accidental algorithmic changes or optimization losses.  
**Difficulty Level:** Hard

---

**Q30. When profiling shows even time distribution (no hotspot):**

A. Code is optimal  
B. Need better algorithm (all parts slow)  
C. Profiler is broken  
D. Give up

**Correct Answer:** B  
**Explanation:**  
If 100 functions each take 1% time, no single optimization helps much. Need algorithmic improvement (better time complexity) rather than micro-optimization. Example: replace O(n³) with O(n²) algorithm affects all parts.  
**Difficulty Level:** Hard

---

## 📝 Navigation

[← Previous: Chapter 05](Chapter_05_Growth_of_Functions.md) | [Next: Chapter 07 →](Chapter_07_Sorting_and_Order_Statistics.md)

[🏠 Back to MCQs Home](../README.md) | [📚 Back to Main](../../README.md)
