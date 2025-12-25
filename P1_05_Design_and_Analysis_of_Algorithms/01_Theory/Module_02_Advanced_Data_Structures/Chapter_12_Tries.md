# Chapter 12: Tries

## 1. Chapter Objective
Understand trie (prefix tree) structure, implement insert/search/delete/prefix-match operations, analyze time (O(m) for key length m) and space (O(ALPHABET_SIZE × N × M)), and apply to autocomplete, spell-check, and IP routing.

## 2. Syllabus Coverage
* Topic: Tries (Prefix Trees)  
* Module: 02 (Advanced Data Structures)

## 3. Conceptual Introduction
A trie is a tree where each node represents a character; paths from root to nodes spell out stored strings. Edges are labeled with alphabet symbols. Common prefixes share paths, enabling fast prefix queries.

* Big Picture: Tries excel at string retrieval, prefix matching, and lexicographic ordering.  
* Why It Matters: Core of autocomplete systems, dictionaries, IP routing tables, and DNA sequence analysis.

## 4. Core Theory Explanation

### A. Structure
* Root represents empty string.  
* Each node has up to |Σ| children (one per alphabet symbol); often stored as array or hash map.  
* End-of-word marker (boolean flag or count) distinguishes complete keys from prefixes.

### B. Operations
1. **Insert(key)**: Start at root; for each character c, follow edge c or create new node; mark last node as end-of-word. Complexity: O(m) where m=|key|.  
2. **Search(key)**: Traverse from root following characters; return true if path exists and end-marker is set. O(m).  
3. **Delete(key)**: Traverse to end, unmark; remove nodes bottom-up if they have no other children or markers. O(m).  
4. **Prefix search**: Traverse to prefix end; collect all words in subtree via DFS. O(m + k) for k results.  
5. **Longest prefix**: Descend as far as possible matching characters; useful for IP routing.

### C. Space Analysis
Worst case: O(ALPHABET_SIZE × total_characters). Sharing common prefixes reduces space vs storing strings separately. Sparse alphabets or long unique suffixes cause overhead.

### D. Compressed Tries (Radix/Patricia Trees)
Merge chains of single-child nodes into one edge labeled with substring. Reduces node count for sparse tries; trade-off is more complex edge management.

## 5. Definitions & Key Terminology
* Node: Represents a prefix; children correspond to next characters.  
* End-of-word: Flag marking valid key termination.  
* Alphabet size Σ: Determines branching factor (e.g., 26 for lowercase English).  
* Compressed trie: Edges labeled with strings; reduces node count.  
* Radix tree / Patricia trie: Variants with edge-label compression.  
* Autocomplete: Prefix query returning all matching completions.

## 6. Visual Learning (Descriptions)
* Trie diagram for {"cat","car","dog"}: root → c → a → {t[end], r[end]}; root → d → o → g[end].  
* Compressed trie: Merge single-child chains (e.g., "cat" and "catastrophe" share "cat" edge).

## 7. Properties and Analysis
1. Insert/Search/Delete: O(m) independent of n (number of keys).  
2. Space: O(ALPHABET_SIZE × N × M) worst case; better with compression or sparse storage.  
3. Prefix queries: Fast; O(m + output_size).  
4. Not cache-friendly: Pointer chasing; high memory if alphabet is large.

## 8. Worked Example (Numeric)
Insert {"the", "there", "answer", "any"}:  
- Root: children 't', 'a'.  
- 't' → 'h' → 'e'[end] → 'r' → 'e'[end].  
- 'a' → 'n' → {'s' → 'w' → 'e' → 'r'[end], 'y'[end]}.  
Search "an": reach 'n' but not end-marked → false.  
Prefix "an": DFS subtree → {"answer", "any"}.

## 9. Lecturer Notes
* Emphasize prefix sharing as memory advantage.  
* Discuss storage strategies: array (fast, memory-heavy), hash map (flexible), compressed (complex).  
* Compare to hash tables (O(1) average but no prefix ops) and BSTs (O(log n) but more comparisons).

## 10. Exam-Oriented Highlights
* Prove insert/search are O(m) where m is key length.  
* Analyze space: O(ALPHABET_SIZE × # nodes).  
* Implement prefix autocomplete and analyze output-sensitive complexity.  
* Contrast standard vs compressed tries.
  - Mistake 2: Incorrect complexity analysis
  - Mistake 3: Edge case handling
* **Teaching Tip:** Use visual demonstrations and interactive examples
* **Practical Application:** Real-world use cases and industry applications

## 10. Exam-Oriented Highlights

* **V. Imp:** Core algorithm and its complexity analysis
* **V. Imp:** Proof of correctness and optimality
* **V. Imp:** Comparison with alternative approaches
* **Imp:** Implementation details and optimizations
* **Imp:** Common variations and extensions

**Typical Exam Questions:**
1. Explain the algorithm and analyze its complexity
2. Prove correctness using mathematical induction
3. Compare with alternative approaches
4. Apply to specific problem instances
5. Optimize for special cases

## 11. Practice Problems

**Problem 1:** 
Apply the algorithm to a sample input and trace execution.

**Solution:**
Detailed trace with intermediate steps.

**Problem 2:**
Modify the algorithm for a variant of the problem.

**Solution:**
Analysis of modifications and complexity changes.

**Problem 3:**
Prove a property of the algorithm mathematically.

**Solution:**
Formal proof with clear reasoning.

## 12. Real-World Applications

1. **Application 1:** Industry use case
2. **Application 2:** Research application
3. **Application 3:** Practical implementation
4. **Application 4:** Competitive programming

## 13. Summary

Key takeaways from this chapter:


---

## 📑 Navigation

⬅️ [Previous](../) | 🏠 [Home](../../README.md) | ➡️ [Next](../)
