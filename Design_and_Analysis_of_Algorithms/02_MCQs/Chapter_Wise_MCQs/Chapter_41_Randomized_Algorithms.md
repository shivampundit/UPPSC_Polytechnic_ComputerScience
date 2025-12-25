# Chapter 41: Randomized Algorithms - MCQs

## Level 1: Basic / Conceptual

**Q1. What is a Randomized Algorithm?**

A. An algorithm that produces random output  
B. An algorithm that uses random choices during execution  
C. An algorithm that only works on random input  
D. An algorithm with random complexity

**Correct Answer:** B  
**Explanation:**  
Randomized algorithms make random decisions (coin flips, random number generation) during execution, affecting performance or correctness probabilistically.  
**Difficulty Level:** Easy

---

**Q2. A Las Vegas algorithm:**

A. Always produces correct output, runtime may vary  
B. May produce incorrect output, runtime is fixed  
C. Never terminates  
D. Always takes exponential time

**Correct Answer:** A  
**Explanation:**  
Las Vegas algorithms guarantee correct output but have probabilistic runtime (e.g., randomized quicksort with expected O(n log n)).  
**Difficulty Level:** Easy

---

**Q3. A Monte Carlo algorithm:**

A. Always produces correct output  
B. May produce incorrect output with bounded error probability, runtime is deterministic/bounded  
C. Never halts  
D. Is deterministic

**Correct Answer:** B  
**Explanation:**  
Monte Carlo algorithms have fixed runtime but may err with small probability (e.g., primality testing with false positive rate).  
**Difficulty Level:** Easy

---

**Q4. The expected time complexity of randomized quicksort is:**

A. O(n²)  
B. O(n log n)  
C. O(n)  
D. O(log n)

**Correct Answer:** B  
**Explanation:**  
Randomized quicksort selects pivot randomly, giving expected O(n log n) time over all inputs, avoiding deterministic O(n²) worst-case scenarios.  
**Difficulty Level:** Easy

---

**Q5. Randomized algorithms are useful for:**

A. Avoiding worst-case inputs  
B. Simplifying algorithm design  
C. Cryptography and simulations  
D. All of the above

**Correct Answer:** D  
**Explanation:**  
Randomization helps avoid worst-case scenarios, simplifies design (e.g., skip lists vs balanced trees), and is essential in cryptography/simulations.  
**Difficulty Level:** Easy

---

**Q6. The Miller-Rabin primality test is a:**

A. Deterministic algorithm  
B. Las Vegas algorithm  
C. Monte Carlo algorithm  
D. Greedy algorithm

**Correct Answer:** C  
**Explanation:**  
Miller-Rabin is Monte Carlo: it has fixed polynomial runtime but may incorrectly classify composites as prime with small error probability.  
**Difficulty Level:** Easy

---

**Q7. A Skip List is:**

A. A randomized data structure providing O(log n) expected search time  
B. A deterministic balanced tree  
C. Always slower than arrays  
D. Unrelated to randomization

**Correct Answer:** A  
**Explanation:**  
Skip lists use randomization to build multiple levels of linked lists, achieving O(log n) expected search/insert/delete without complex balancing.  
**Difficulty Level:** Easy

---

**Q8. Randomized selection (finding kth smallest element) has expected complexity:**

A. O(n²)  
B. O(n log n)  
C. O(n)  
D. O(k)

**Correct Answer:** C  
**Explanation:**  
Randomized quickselect uses random pivot partitioning, achieving expected O(n) time to find kth element, faster than sorting.  
**Difficulty Level:** Easy

---

**Q9. Derandomization means:**

A. Removing randomness while preserving performance  
B. Adding more randomness  
C. Making algorithm slower  
D. Making algorithm incorrect

**Correct Answer:** A  
**Explanation:**  
Derandomization converts randomized algorithms to deterministic ones with similar performance, often using techniques like method of conditional probabilities.  
**Difficulty Level:** Easy

---

**Q10. The Karger's min-cut algorithm is:**

A. Deterministic  
B. Monte Carlo with high success probability  
C. Always fails  
D. Exponential time

**Correct Answer:** B  
**Explanation:**  
Karger's algorithm randomly contracts edges; with O(n² log n) time, it finds min-cut with high probability (failure probability ≤ 1/n).  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. In randomized quicksort, the probability that any specific pivot creates worst-case partition is:**

A. 0  
B. 1/n  
C. 1/2  
D. 1

**Correct Answer:** B  
**Explanation:**  
Worst-case occurs when smallest/largest element chosen as pivot (2 out of n elements), probability = 2/n ≈ 1/n for large n.  
**Difficulty Level:** Medium

---

**Q12. For Miller-Rabin with k rounds, the error probability is at most:**

A. 1/k  
B. 1/2^k  
C. 1/4^k  
D. 1/k²

**Correct Answer:** C  
**Explanation:**  
Each Miller-Rabin round has error probability ≤1/4 for composites. With k independent rounds, error ≤ (1/4)^k = 1/4^k.  
**Difficulty Level:** Medium

---

**Q13. Skip list with n elements has expected space complexity:**

A. O(n)  
B. O(n log n)  
C. O(n²)  
D. O(log n)

**Correct Answer:** A  
**Explanation:**  
Each element promoted to next level with probability 1/2, expected total nodes = n × (1 + 1/2 + 1/4 + ...) = 2n = O(n).  
**Difficulty Level:** Medium

---

**Q14. In randomized quickselect, if pivot divides array 1:9, expected number of recursive calls to find element is:**

A. O(1)  
B. O(log n)  
C. O(n)  
D. Unbounded

**Correct Answer:** C  
**Explanation:**  
Even with bad 1:9 splits, expected recurrence T(n) = T(9n/10) + O(n) solves to O(n) by geometric series summation.  
**Difficulty Level:** Medium

---

**Q15. Freivald's algorithm verifies matrix multiplication (A×B=C) in:**

A. O(n³)  
B. O(n²) probabilistically  
C. O(n)  
D. O(log n)

**Correct Answer:** B  
**Explanation:**  
Freivald's checks if A(Br) = Cr for random vector r, taking O(n²) time with error probability ≤1/2 per trial.  
**Difficulty Level:** Medium

---

**Q16. The expected depth of a randomized binary search tree (treap) is:**

A. O(n)  
B. O(log n)  
C. O(n log n)  
D. O(√n)

**Correct Answer:** B  
**Explanation:**  
Treaps assign random priorities, expected tree depth O(log n) without explicit balancing, similar to expected quicksort recursion depth.  
**Difficulty Level:** Medium

---

**Q17. To amplify success probability of Monte Carlo algorithm from 2/3 to 1-δ, run it:**

A. Once  
B. O(log(1/δ)) times and take majority vote  
C. n times  
D. Infinitely

**Correct Answer:** B  
**Explanation:**  
Running k independent trials and taking majority, error probability ≤ e^(-ck) by Chernoff bound. Set k = O(log(1/δ)) to achieve 1-δ.  
**Difficulty Level:** Medium

---

**Q18. Randomized rounding for approximation algorithms:**

A. Rounds LP solution deterministically  
B. Rounds LP solution randomly with probabilities from LP values  
C. Ignores LP  
D. Always produces exact solution

**Correct Answer:** B  
**Explanation:**  
Randomized rounding sets variable x_i to 1 with probability equal to LP value x_i*, giving approximation guarantees via probabilistic analysis.  
**Difficulty Level:** Medium

---

**Q19. Bloom filters use randomization to:**

A. Store exact sets  
B. Probabilistically test set membership with false positives possible  
C. Sort elements  
D. Encrypt data

**Correct Answer:** B  
**Explanation:**  
Bloom filters use multiple hash functions mapping to bit array, allowing fast membership queries with possible false positives but no false negatives.  
**Difficulty Level:** Medium

---

**Q20. The Schwartz-Zippel lemma helps in:**

A. Sorting  
B. Polynomial identity testing probabilistically  
C. Graph coloring  
D. String matching

**Correct Answer:** B  
**Explanation:**  
Schwartz-Zippel: non-zero polynomial of degree d has few roots, so evaluating at random point detects identity with high probability (error ≤ d/|S|).  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. For randomized quicksort, prove expected O(n log n) comparisons using:**

A. Worst-case analysis  
B. Indicator random variables and linearity of expectation  
C. Amortized analysis  
D. Brute force

**Correct Answer:** B  
**Explanation:**  
Define X_ij = indicator that elements i,j are compared. E[comparisons] = Σ E[X_ij] = Σ 2/(j-i+1) = O(n log n) by linearity of expectation.  
**Difficulty Level:** Hard

---

**Q22. Karger's min-cut algorithm contracts edges randomly. After t contractions in n-vertex graph, number of vertices is:**

A. n  
B. n - t  
C. t  
D. Depends on graph

**Correct Answer:** B  
**Explanation:**  
Each contraction merges two vertices into one, reducing vertex count by 1. After t contractions: n - t vertices remain.  
**Difficulty Level:** Hard

---

**Q23. To boost Karger's success probability from O(1/n²) to 1-1/n, run it:**

A. Once  
B. O(n² log n) times  
C. n times  
D. Cannot boost

**Correct Answer:** B  
**Explanation:**  
Single run succeeds with probability ≥ 2/n². Running O(n² log n) independent trials, failure probability ≤ (1-2/n²)^(n² log n) → 1/n.  
**Difficulty Level:** Hard

---

**Q24. The Chernoff bound states for sum of independent Bernoulli trials X = ΣX_i with μ = E[X]:**

A. P(|X - μ| ≥ εμ) ≤ 2e^(-ε²μ/3)  
B. P(X > μ) = 1/2  
C. X is always μ  
D. No bound exists

**Correct Answer:** A  
**Explanation:**  
Chernoff bound gives exponential tail bounds for sums of independent random variables, key tool for analyzing randomized algorithms.  
**Difficulty Level:** Hard

---

**Q25. Universal hashing requires hash family where collision probability for any two keys is:**

A. 0  
B. At most 1/m (where m is table size)  
C. 1  
D. Arbitrary

**Correct Answer:** B  
**Explanation:**  
Universal hash family {h}: for any x≠y, P_h[h(x)=h(y)] ≤ 1/m, ensuring expected O(1) collision handling in randomized hashing.  
**Difficulty Level:** Hard

---

**Q26. Randomized primality testing (Miller-Rabin) for n with k=100 trials has error probability:**

A. 1/100  
B. 1/2^100  
C. 1/4^100 ≈ 2^(-200)  
D. 1/10

**Correct Answer:** C  
**Explanation:**  
With k=100 rounds, error ≤ (1/4)^100 = 1/4^100 ≈ 2^(-200), negligibly small, making the test highly reliable in practice.  
**Difficulty Level:** Hard

---

**Q27. The method of conditional expectations derandomizes by:**

A. Removing all randomness  
B. Greedily choosing value that doesn't decrease expected objective  
C. Using more randomness  
D. Ignoring expectations

**Correct Answer:** B  
**Explanation:**  
Conditional expectations method: at each step, deterministically choose value maximizing (or not decreasing) conditional expectation, matching randomized algorithm's expected performance.  
**Difficulty Level:** Hard

---

**Q28. For random walk on undirected graph, expected time to visit all vertices (cover time) is:**

A. O(log n)  
B. O(n)  
C. O(n²) to O(n³) depending on graph  
D. Exponential

**Correct Answer:** C  
**Explanation:**  
Cover time is O(|V| × |E|) for arbitrary graphs, O(n³) worst-case (e.g., paths), O(n log n) for expanders.  
**Difficulty Level:** Hard

---

**Q29. BPP (Bounded-error Probabilistic Polynomial) class contains problems solvable by:**

A. Deterministic polynomial algorithm  
B. Randomized polynomial algorithm with error ≤ 1/3  
C. Exponential algorithm  
D. No algorithm

**Correct Answer:** B  
**Explanation:**  
BPP: problems with polynomial-time randomized algorithm having error probability ≤ 1/3 (amplifiable). Major open question: BPP = P?  
**Difficulty Level:** Hard

---

**Q30. Randomized algorithms can achieve better complexity than deterministic for:**

A. Sorting (no improvement)  
B. Primality testing (polynomial randomized vs no known polynomial deterministic)  
C. Matrix multiplication (no proven improvement)  
D. Addition

**Correct Answer:** B  
**Explanation:**  
Primality testing: polynomial randomized (Miller-Rabin) known since 1970s; deterministic AKS (2002) exists but randomized is more practical. For some problems, randomization provably helps.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 40](Chapter_40_Amortized_Analysis.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Main README](../../../README.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
