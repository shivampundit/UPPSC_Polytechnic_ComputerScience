# Chapter 38: String Matching - MCQs

## Level 1: Basic / Conceptual

**Q1. What is the String Matching problem?**

A. Sorting strings alphabetically  
B. Finding all occurrences of pattern P in text T  
C. Comparing two strings for equality  
D. Concatenating strings

**Correct Answer:** B  
**Explanation:**  
String matching finds all positions where pattern P (length m) occurs in text T (length n), a fundamental problem in text processing.  
**Difficulty Level:** Easy

---

**Q2. The naive string matching algorithm has time complexity:**

A. O(n)  
B. O(m)  
C. O((n-m+1) × m) = O(nm)  
D. O(n + m)

**Correct Answer:** C  
**Explanation:**  
Naive algorithm checks each of n-m+1 positions, comparing up to m characters per position, giving O(nm) worst-case complexity.  
**Difficulty Level:** Easy

---

**Q3. The KMP (Knuth-Morris-Pratt) algorithm has time complexity:**

A. O(nm)  
B. O(n + m)  
C. O(n²)  
D. O(m²)

**Correct Answer:** B  
**Explanation:**  
KMP preprocesses pattern in O(m) to build failure function, then scans text in O(n), totaling O(n + m) linear time.  
**Difficulty Level:** Easy

---

**Q4. The KMP failure function (lps array) stores:**

A. Pattern characters  
B. Length of longest proper prefix which is also suffix for each prefix  
C. Text positions  
D. Random values

**Correct Answer:** B  
**Explanation:**  
lps[i] = length of longest proper prefix of P[0..i] that is also a suffix, enabling efficient backtracking on mismatch.  
**Difficulty Level:** Easy

---

**Q5. Boyer-Moore algorithm is efficient because it:**

A. Scans left to right only  
B. Scans pattern right to left and uses bad character/good suffix heuristics  
C. Uses random jumps  
D. Always takes O(nm) time

**Correct Answer:** B  
**Explanation:**  
Boyer-Moore scans pattern right-to-left, using bad character and good suffix rules to skip unnecessary comparisons, often achieving sublinear time.  
**Difficulty Level:** Easy

---

**Q6. Rabin-Karp algorithm uses:**

A. Binary search  
B. Rolling hash for efficient pattern matching  
C. Dynamic programming  
D. Graph traversal

**Correct Answer:** B  
**Explanation:**  
Rabin-Karp computes hash of pattern and text windows, using rolling hash to update in O(1), comparing only when hashes match.  
**Difficulty Level:** Easy

---

**Q7. The average-case time complexity of Rabin-Karp is:**

A. O(n + m)  
B. O(nm)  
C. O(n)  
D. O(m)

**Correct Answer:** A  
**Explanation:**  
With good hash function, spurious hits are rare, giving O(n + m) expected time: O(m) preprocessing + O(n) scanning.  
**Difficulty Level:** Easy

---

**Q8. For multiple pattern matching, which algorithm is most suitable?**

A. Naive  
B. KMP repeated for each pattern  
C. Aho-Corasick  
D. Boyer-Moore repeated

**Correct Answer:** C  
**Explanation:**  
Aho-Corasick builds a trie with failure links, finding all occurrences of multiple patterns in O(n + m + z) where z is output size.  
**Difficulty Level:** Easy

---

**Q9. The Z-algorithm computes:**

A. Pattern occurrences directly  
B. Z[i] = length of longest substring starting at i matching prefix  
C. Hash values  
D. Character frequencies

**Correct Answer:** B  
**Explanation:**  
Z-algorithm computes Z-array where Z[i] is length of longest substring starting at position i that matches prefix, useful for pattern matching.  
**Difficulty Level:** Easy

---

**Q10. The space complexity of KMP algorithm is:**

A. O(1)  
B. O(m) for failure function  
C. O(n)  
D. O(nm)

**Correct Answer:** B  
**Explanation:**  
KMP stores the lps (failure function) array of size m, requiring O(m) extra space beyond input.  
**Difficulty Level:** Easy

## Level 2: Intermediate / Application

**Q11. For pattern "ABABC", the KMP failure function lps[] is:**

A. [0, 0, 0, 0, 0]  
B. [0, 0, 1, 2, 0]  
C. [0, 1, 2, 3, 4]  
D. [1, 1, 1, 1, 1]

**Correct Answer:** B  
**Explanation:**  
lps[0]=0, lps[1]=0 (no proper prefix), lps[2]=1 ("A"), lps[3]=2 ("AB"), lps[4]=0 ("ABAB" prefix ≠ suffix ending in C).  
**Difficulty Level:** Medium

---

**Q12. In Boyer-Moore, if text character doesn't appear in pattern, we can:**

A. Shift pattern by 1  
B. Shift pattern past the mismatched character  
C. Stop searching  
D. Restart from beginning

**Correct Answer:** B  
**Explanation:**  
Bad character rule: if mismatched text char not in pattern, shift pattern completely past it, potentially skipping m positions.  
**Difficulty Level:** Medium

---

**Q13. Rabin-Karp rolling hash for string "ABCD" moving to "BCDE" (base 256, mod M):**

A. Recompute from scratch  
B. hash_new = (256 × (hash_old - 'A' × 256^3) + 'E') mod M  
C. Add new character only  
D. Random update

**Correct Answer:** B  
**Explanation:**  
Rolling hash: remove leftmost character contribution, shift left (*256), add new character, all mod M, in O(1) time.  
**Difficulty Level:** Medium

---

**Q14. For text "AAAAAAA" and pattern "AAA", naive algorithm performs:**

A. O(n) comparisons  
B. O(nm) comparisons ≈ 15 comparisons  
C. O(n + m) comparisons  
D. O(1) comparisons

**Correct Answer:** B  
**Explanation:**  
Naive checks 5 positions (n-m+1=7-3+1=5), each requiring 3 comparisons, totaling ~15 comparisons, demonstrating O(nm) worst-case.  
**Difficulty Level:** Medium

---

**Q15. KMP never backtracks in:**

A. Pattern  
B. Text (text pointer never decreases)  
C. Both  
D. Neither

**Correct Answer:** B  
**Explanation:**  
KMP's key property: text pointer always advances, never backtracks. Only pattern pointer adjusts using failure function, ensuring O(n) text scanning.  
**Difficulty Level:** Medium

---

**Q16. Aho-Corasick builds a:**

A. Binary tree  
B. Trie with failure links (similar to KMP)  
C. Hash table  
D. Sorted array

**Correct Answer:** B  
**Explanation:**  
Aho-Corasick constructs trie of all patterns, augmented with failure links (like KMP's failure function) for efficient multi-pattern matching.  
**Difficulty Level:** Medium

---

**Q17. For exact string matching with wildcards (e.g., "AB?D"), which algorithm adapts easily?**

A. Rabin-Karp with modified hash  
B. KMP with modifications  
C. Both A and B possible  
D. Neither

**Correct Answer:** C  
**Explanation:**  
Rabin-Karp can skip wildcard positions in hash computation. KMP can modify failure function to handle wildcards. Both require adaptation.  
**Difficulty Level:** Medium

---

**Q18. The worst-case time complexity of Boyer-Moore is:**

A. O(n + m)  
B. O(nm)  
C. O(n)  
D. O(m)

**Correct Answer:** B  
**Explanation:**  
Worst-case (e.g., text="AAAA...", pattern="AAAB") requires O(nm) time, but average case is often O(n/m) sublinear with good heuristics.  
**Difficulty Level:** Medium

---

**Q19. To find approximate matches (allowing k mismatches), we can use:**

A. Exact matching algorithms unchanged  
B. Dynamic programming (edit distance based)  
C. Only brute force  
D. Cannot solve

**Correct Answer:** B  
**Explanation:**  
Approximate matching uses DP-based algorithms computing edit distance, or filtering approaches with q-gram indices, typically O(nm) for k mismatches.  
**Difficulty Level:** Medium

---

**Q20. Suffix array for text "banana" (indices of sorted suffixes) is:**

A. [5, 3, 1, 0, 4, 2] ("a", "ana", "anana", "banana", "na", "nana")  
B. [0, 1, 2, 3, 4, 5]  
C. Random order  
D. [5, 4, 3, 2, 1, 0]

**Correct Answer:** A  
**Explanation:**  
Sorted suffixes: "a"(5), "ana"(3), "anana"(1), "banana"(0), "na"(4), "nana"(2), giving suffix array [5,3,1,0,4,2].  
**Difficulty Level:** Medium

## Level 3: Advanced / Analytical

**Q21. The automaton-based string matching builds:**

A. DFA accepting strings ending with pattern  
B. NFA only  
C. No automaton  
D. Random state machine

**Correct Answer:** A  
**Explanation:**  
Finite automaton approach builds DFA with states representing pattern prefixes; accepting state reached when pattern found. Preprocessing O(m|Σ|), matching O(n).  
**Difficulty Level:** Hard

---

**Q22. For KMP, the total number of character comparisons (including failure function construction) is:**

A. Exactly 2n  
B. At most 2n (amortized)  
C. At most n + m  
D. Unbounded

**Correct Answer:** B  
**Explanation:**  
Amortized analysis: each text character compared at most twice (once advancing, once via failure link), giving ≤2n total comparisons.  
**Difficulty Level:** Hard

---

**Q23. The good suffix rule in Boyer-Moore states:**

A. If suffix matches, shift by 1  
B. Shift pattern to align next occurrence of matched suffix  
C. Ignore suffixes  
D. Always shift by m

**Correct Answer:** B  
**Explanation:**  
Good suffix rule: when suffix matches but mismatch occurs, shift to align next occurrence of that suffix (or longest matching prefix) in pattern.  
**Difficulty Level:** Hard

---

**Q24. Rabin-Karp with modulus M and d patterns has expected time:**

A. O(n)  
B. O(nm)  
C. O(n + m) for single pattern, O(n + dm) for d patterns  
D. O(n²)

**Correct Answer:** C  
**Explanation:**  
With good hash, expected O(n) text scanning + O(m) per pattern preprocessing = O(n + dm) for d patterns.  
**Difficulty Level:** Hard

---

**Q25. The Z-algorithm runs in:**

A. O(n²)  
B. O(n) linear time  
C. O(n log n)  
D. O(nm)

**Correct Answer:** B  
**Explanation:**  
Z-algorithm computes Z-array in O(n) using Z-boxes to avoid recomputations: maintains rightmost Z-box and extends efficiently.  
**Difficulty Level:** Hard

---

**Q26. Aho-Corasick for k patterns with total length m and text length n has complexity:**

A. O(n + m + z) where z is number of pattern occurrences  
B. O(knm)  
C. O(n²)  
D. O(k × nm)

**Correct Answer:** A  
**Explanation:**  
Build trie in O(m), scan text in O(n), report z occurrences in O(z), totaling O(n + m + z) regardless of k.  
**Difficulty Level:** Hard

---

**Q27. Suffix tree construction using Ukkonen's algorithm has complexity:**

A. O(n²)  
B. O(n log n)  
C. O(n) linear time  
D. O(n!)

**Correct Answer:** C  
**Explanation:**  
Ukkonen's online algorithm builds suffix tree in O(n) time using suffix links and edge-label compression, enabling linear-time construction.  
**Difficulty Level:** Hard

---

**Q28. For 2D pattern matching (finding matrix pattern in larger matrix), time complexity is:**

A. O(NM) for N×M text  
B. O(NM × nm) naive, O(NM) using preprocessing  
C. O(N + M)  
D. Impossible

**Correct Answer:** B  
**Explanation:**  
Naive: check each position in O(nm) for n×m pattern. Optimized: use Aho-Corasick or FFT-based methods to achieve near-O(NM) time.  
**Difficulty Level:** Hard

---

**Q29. The Commentz-Walter algorithm combines:**

A. KMP and Boyer-Moore  
B. Boyer-Moore and Aho-Corasick for multiple patterns  
C. Only naive methods  
D. Hash-based techniques

**Correct Answer:** B  
**Explanation:**  
Commentz-Walter extends Boyer-Moore's bad character and good suffix rules to multiple pattern matching, combining with Aho-Corasick structure.  
**Difficulty Level:** Hard

---

**Q30. For string matching in compressed text (LZ77/LZ78), we can:**

A. Decompress then search  
B. Search directly in compressed form using modified algorithms  
C. Cannot search  
D. Only brute force

**Correct Answer:** B  
**Explanation:**  
Compressed pattern matching searches without full decompression using specialized algorithms that work on compressed representations, potentially faster than decompress+search.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 37](Chapter_37_Fast_Fourier_Transform.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 39](Chapter_39_Complexity_Classes.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
