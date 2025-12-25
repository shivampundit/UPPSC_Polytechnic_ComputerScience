# Chapter 12: Tries (Prefix Trees) - MCQs

## Level 1: Basic / Conceptual

**Q1. A trie stores keys typically as:**

A. Binary numbers only  
B. Sequences of characters/digits along root-to-leaf paths  
C. Hash values  
D. Heap nodes

**Correct Answer:** B  
**Explanation:** Tries index by prefixes; each edge represents a symbol from the alphabet.  
**Difficulty Level:** Easy

---

**Q2. Search time in a standard trie for a key of length L is:**

A. O(log n)  
B. O(L)  
C. O(n)  
D. O(1)

**Correct Answer:** B  
**Explanation:** Traverses L edges at most, independent of number of stored keys n.  
**Difficulty Level:** Easy

---

**Q3. Insert time for length L key in a trie is:**

A. O(L)  
B. O(log n)  
C. O(n)  
D. O(L log n)

**Correct Answer:** A  
**Explanation:** Follows existing path and creates missing nodes along the key’s symbols.  
**Difficulty Level:** Easy

---

**Q4. A compressed trie (radix tree / Patricia) reduces:**

A. Height by merging single-child chains  
B. Degree by hashing  
C. Time by randomization  
D. Keys by sorting

**Correct Answer:** A  
**Explanation:** Path compression collapses sequences of single-child edges, lowering height.  
**Difficulty Level:** Easy

---

**Q5. A trie node typically stores:**

A. Array/map of children keyed by alphabet symbols  
B. Parent pointers only  
C. Single value  
D. Heap index

**Correct Answer:** A  
**Explanation:** Children accessible via symbol-indexed structure; may store terminal flag/value.  
**Difficulty Level:** Easy

---

**Q6. Tries are well-suited for:**

A. Prefix queries and autocomplete  
B. Matrix multiplication  
C. Shortest path  
D. FFT

**Correct Answer:** A  
**Explanation:** Efficiently enumerate words with a given prefix.  
**Difficulty Level:** Easy

---

**Q7. Deleting a key from a trie involves:**

A. Unmark terminal and prune leaf chains  
B. Sorting keys  
C. Rebuilding entire trie  
D. Random deletions

**Correct Answer:** A  
**Explanation:** Remove terminal flag; if nodes become non-terminal and have no children, prune upwards.  
**Difficulty Level:** Easy

---

**Q8. Space usage of a naive trie can be:**

A. Large due to many null child pointers  
B. Minimal always  
C. Constant  
D. O(L)

**Correct Answer:** A  
**Explanation:** Sparse keys may yield many nodes with mostly empty child arrays.  
**Difficulty Level:** Easy

---

**Q9. For binary tries of integers, edges represent:**

A. Bits 0/1  
B. Digits 0–9  
C. Characters a–z  
D. Hash buckets

**Correct Answer:** A  
**Explanation:** Each level corresponds to a bit position in the integer.  
**Difficulty Level:** Easy

---

**Q10. Trie vs BST search complexity depends on:**

A. Key length L vs tree height; tries O(L), BSTs ~O(log n) average  
B. Always identical  
C. BSTs always faster  
D. Tries always faster

**Correct Answer:** A  
**Explanation:** Tries depend on key length; BSTs depend on number of keys and balancing.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. A Ternary Search Trie (TST) stores:**

A. Children as low/equal/high pointers for character comparisons  
B. Binary children only  
C. Hash tables  
D. Linked lists

**Correct Answer:** A  
**Explanation:** TSTs combine trie-like prefix handling with BST-like branching on characters.  
**Difficulty Level:** Medium

---

**Q12. Patricia tries are useful because they:**

A. Reduce memory and speed up traversal by path compression  
B. Guarantee O(1) search  
C. Eliminate need for hashing  
D. Use arrays only

**Correct Answer:** A  
**Explanation:** Compressed paths cut height, improving performance on sparse datasets.  
**Difficulty Level:** Medium

---

**Q13. Trie-based routing tables (IP prefixes) use:**

A. Longest prefix match  
B. Shortest prefix match  
C. Random match  
D. Exact key only

**Correct Answer:** A  
**Explanation:** Forwarding decisions rely on the longest matching prefix in the trie.  
**Difficulty Level:** Medium

---

**Q14. Autocomplete in a trie enumerates words under:**

A. The node reached by the prefix  
B. Root only  
C. Leaves only  
D. Random nodes

**Correct Answer:** A  
**Explanation:** DFS/BFS from prefix node lists completions.  
**Difficulty Level:** Medium

---

**Q15. Alphabet size σ affects:**

A. Node degree and memory footprint  
B. Only time  
C. Nothing  
D. Hash collisions

**Correct Answer:** A  
**Explanation:** Larger σ increases potential child pointers per node; affects space/time trade-offs.  
**Difficulty Level:** Medium

---

**Q16. A compact representation for sparse alphabets is:**

A. Hash/dictionary for children instead of fixed arrays  
B. Full arrays  
C. Bitsets only  
D. Linked lists only

**Correct Answer:** A  
**Explanation:** Associative maps store only existing children symbols, saving memory.  
**Difficulty Level:** Medium

---

**Q17. Deleting with path compression requires:**

A. Merging nodes when a non-branching path remains  
B. No action  
C. Rebalancing  
D. Hashing

**Correct Answer:** A  
**Explanation:** Maintain compact paths after removing keys.  
**Difficulty Level:** Medium

---

**Q18. Trie search with wildcards (like '?', '*') uses:**

A. Backtracking or DFS over matching branches  
B. Hashing  
C. Dijkstra  
D. FFT

**Correct Answer:** A  
**Explanation:** Non-deterministic traversal explores branches consistent with wildcard patterns.  
**Difficulty Level:** Medium

---

**Q19. The time to enumerate k completions after finding a prefix node is:**

A. O(k + L) ignoring output cost details  
B. O(log n)  
C. O(n)  
D. O(1)

**Correct Answer:** A  
**Explanation:** Traversal cost to output k items dominates; initial prefix search is O(L).  
**Difficulty Level:** Medium

---

**Q20. Storing values at internal nodes enables:**

A. Matching prefixes that are themselves valid keys  
B. Only leaves can be keys  
C. Faster hashing  
D. No benefit

**Correct Answer:** A  
**Explanation:** Internal nodes can be terminal for keys that end before a branch.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. Expected space for storing n strings of average length L in a naive trie is:**

A. O(n·L) nodes in worst case  
B. O(n)  
C. O(L)  
D. O(log n)

**Correct Answer:** A  
**Explanation:** Each character may correspond to a node; sharing prefixes reduces actual nodes.  
**Difficulty Level:** Hard

---

**Q22. For binary Patricia tries, search complexity for w-bit keys is:**

A. O(w)  
B. O(log n)  
C. O(n)  
D. O(1)

**Correct Answer:** A  
**Explanation:** Traversal follows compressed bit paths; bound by bit-length w.  
**Difficulty Level:** Hard

---

**Q23. A trie can outperform hash tables when:**

A. Prefix queries and ordered enumeration are needed  
B. Only exact lookup needed  
C. Keys are unique integers  
D. Collisions are impossible

**Correct Answer:** A  
**Explanation:** Tries naturally support prefix matching and lexicographic traversal; hashing does not.  
**Difficulty Level:** Hard

---

**Q24. Memory-optimized double-array tries use:**

A. base and check arrays to encode transitions  
B. Linked lists  
C. Heaps  
D. Hash sets

**Correct Answer:** A  
**Explanation:** Compact array-based representation common in text processing libraries.  
**Difficulty Level:** Hard

---

**Q25. Suffix tries for a text of length n have:**

A. O(n^2) nodes in worst case (naive)  
B. O(n) nodes always  
C. O(log n) nodes  
D. O(1) nodes

**Correct Answer:** A  
**Explanation:** Naive suffix trie stores all suffixes explicitly; suffix trees compress to linear size.  
**Difficulty Level:** Hard

---

**Q26. Using tries for dictionary with dynamic alphabet growth suggests:**

A. Hash maps for children to avoid large fixed arrays  
B. Fixed arrays  
C. Bitmaps only  
D. No changes

**Correct Answer:** A  
**Explanation:** Dynamic alphabets benefit from associative child structures.  
**Difficulty Level:** Hard

---

**Q27. DAWG (Directed Acyclic Word Graph) compared to tries:**

A. Merges identical suffix substructures to save space  
B. Expands memory  
C. Equal memory  
D. Slower always

**Correct Answer:** A  
**Explanation:** Minimization merges equivalent states; compact alternative to tries for large lexicons.  
**Difficulty Level:** Hard

---

**Q28. Trie traversal with failure links (Aho–Corasick) enables:**

A. Multi-pattern string matching in linear time  
B. Faster hashing  
C. Sorting  
D. FFT

**Correct Answer:** A  
**Explanation:** Automaton built on trie of patterns provides O(n + matches) matching.  
**Difficulty Level:** Hard

---

**Q29. The branching factor σ impacts cache performance by:**

A. Larger arrays may cause more cache misses  
B. Always improved locality  
C. No effect  
D. Only improves speed

**Correct Answer:** A  
**Explanation:** Wide nodes with sparse access degrade locality; maps or compressed forms help.  
**Difficulty Level:** Hard

---

**Q30. Trie-based integer sets can support predecessor queries in:**

A. O(w) time using bitwise tries  
B. O(1)  
C. O(log n)  
D. O(n)

**Correct Answer:** A  
**Explanation:** Traversal by bits with tracking of last branching allows predecessor/successor queries.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 11 - Fibonacci Heaps](Chapter_11_Fibonacci_Heaps.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 13 - Skip Lists](Chapter_13_Skip_List.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Keep practicing for speed and accuracy!**
