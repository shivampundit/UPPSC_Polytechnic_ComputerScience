# Chapter 39: NP-Completeness Theory - MCQs

## Level 1: Basic / Conceptual

**Q1. Class P contains problems that:**

A. Are solvable in polynomial time by a deterministic machine  
B. Are verifiable in polynomial time  
C. Are solvable only in exponential time  
D. Are undecidable

**Correct Answer:** A  
**Explanation:** P = decision problems solvable in polynomial time by deterministic algorithms.  
**Difficulty Level:** Easy

---

**Q2. Class NP contains problems that:**

A. Are solvable in polynomial time deterministically  
B. Have solutions verifiable in polynomial time  
C. Are not solvable  
D. Are only graph problems

**Correct Answer:** B  
**Explanation:** NP = problems with polynomial-time verifiable certificates.  
**Difficulty Level:** Easy

---

**Q3. A problem is NP-Complete (NPC) if it is:**

A. In P and NP-Hard  
B. In NP and NP-Hard  
C. In P only  
D. NP-Hard only

**Correct Answer:** B  
**Explanation:** Definition: NP-Complete = NP ∩ NP-Hard.  
**Difficulty Level:** Easy

---

**Q4. NP-Hard means:**

A. At least as hard as the hardest problems in NP  
B. Strictly harder than NP-Complete  
C. Easier than P  
D. Equivalent to P

**Correct Answer:** A  
**Explanation:** Every problem in NP reduces to an NP-Hard problem.  
**Difficulty Level:** Easy

---

**Q5. Cook-Levin theorem states that:**

A. SAT is in P  
B. SAT is NP-Complete  
C. 2-SAT is NP-Complete  
D. P=NP

**Correct Answer:** B  
**Explanation:** SAT was the first problem proven NP-Complete via polynomial-time reductions.  
**Difficulty Level:** Easy

---

**Q6. To prove a problem X is NP-Complete, we usually:**

A. Reduce unknown X to known Y  
B. Reduce known NP-Complete Y to X  
C. Show X ∈ P  
D. Use a greedy proof

**Correct Answer:** B  
**Explanation:** Take a known NP-Complete problem Y and show Y ≤p X, and show X ∈ NP.  
**Difficulty Level:** Easy

---

**Q7. Which of the following is NP-Complete?**

A. MST  
B. Shortest path with non-negative weights  
C. 3-SAT  
D. Topological sort

**Correct Answer:** C  
**Explanation:** 3-SAT is a canonical NP-Complete problem.  
**Difficulty Level:** Easy

---

**Q8. If P=NP, then:**

A. All NP problems become solvable in polynomial time  
B. Only SAT becomes easy  
C. Nothing changes  
D. NP-Complete problems remain hard

**Correct Answer:** A  
**Explanation:** P=NP collapses the classes, making all NP problems tractable.  
**Difficulty Level:** Easy

---

**Q9. 2-SAT is:**

A. NP-Complete  
B. In P  
C. Undecidable  
D. NP-Hard but not in NP

**Correct Answer:** B  
**Explanation:** 2-SAT is solvable in linear time via SCC or implication graphs.  
**Difficulty Level:** Easy

---

**Q10. CLIQUE and VERTEX COVER are:**

A. Both in P  
B. Both NP-Complete  
C. One in P, one NP-Complete  
D. Undecidable

**Correct Answer:** B  
**Explanation:** Both canonical NP-Complete problems, reducible from each other.  
**Difficulty Level:** Easy

---

## Level 2: Intermediate / Application

**Q11. Polynomial-time reduction X ≤p Y means:**

A. Y can be solved using X as an oracle in polytime  
B. Any instance of X can be converted to an instance of Y in polytime  
C. X is easier than Y by definition  
D. X and Y are equivalent

**Correct Answer:** B  
**Explanation:** Reduction transforms X to Y such that solving Y solves X.  
**Difficulty Level:** Medium

---

**Q12. Steps to prove X is NP-Complete:**

A. Show X ∈ NP, choose NP-Complete Y, construct Y ≤p X  
B. Show X ∈ P  
C. Show X ∉ NP  
D. Show Y ≤p X, X ≤p Y

**Correct Answer:** A  
**Explanation:** Membership in NP plus reduction from known NP-Complete problem.  
**Difficulty Level:** Medium

---

**Q13. SUBSET-SUM is:**

A. In P  
B. NP-Complete  
C. Co-NP-Complete  
D. Undecidable

**Correct Answer:** B  
**Explanation:** Decision version is NP-Complete; pseudo-polynomial algorithms exist.  
**Difficulty Level:** Medium

---

**Q14. If X is NP-Complete and X ≤p Y and Y ∈ P, then:**

A. P=NP  
B. Y is NP-Complete  
C. Y ∉ NP  
D. No conclusion

**Correct Answer:** A  
**Explanation:** A polynomial solution for Y would imply polynomial solution for X and thus for all NP.  
**Difficulty Level:** Medium

---

**Q15. If Y is NP-Complete and X ≤p Y, which is necessarily true?**

A. X is NP-Complete  
B. X is NP-Hard  
C. X ∈ P  
D. X ∉ NP

**Correct Answer:** B  
**Explanation:** Reduction shows X is at least as hard as an NP-Complete problem → NP-Hard.  
**Difficulty Level:** Medium

---

**Q16. HAMILTONIAN-CYCLE is:**

A. In P  
B. NP-Complete  
C. NP-Hard but not in NP  
D. Co-NP

**Correct Answer:** B  
**Explanation:** Classic NP-Complete problem via reduction from 3-SAT.  
**Difficulty Level:** Medium

---

**Q17. A verifier for NP takes:**

A. Only input  
B. Input and a certificate, runs in polynomial time  
C. Exponential time  
D. Random bits only

**Correct Answer:** B  
**Explanation:** Certificates allow polynomial-time verification of YES-instances.  
**Difficulty Level:** Medium

---

**Q18. L ∈ co-NP means:**

A. The complement of L is in NP  
B. L ∈ NP  
C. L is undecidable  
D. L is in P

**Correct Answer:** A  
**Explanation:** co-NP contains complements of NP languages.  
**Difficulty Level:** Medium

---

**Q19. Ladner’s Theorem states (assuming P≠NP):**

A. NP has no complete problems  
B. There exist NP-intermediate problems (neither in P nor NP-Complete)  
C. P=NP  
D. NP=co-NP

**Correct Answer:** B  
**Explanation:** Some problems are in NP but are neither P nor NP-Complete.  
**Difficulty Level:** Medium

---

**Q20. The PCP theorem implies for many problems:**

A. Exact polynomial-time algorithms exist  
B. Inapproximability results (hard to approximate within certain ratios)  
C. Membership in co-NP  
D. All are solvable by DP

**Correct Answer:** B  
**Explanation:** PCP connects NP with hardness of approximation.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Analytical

**Q21. To show CLIQUE is NP-Complete, a standard reduction is from:**

A. MST  
B. VERTEX COVER  
C. 3-SAT  
D. SHORTEST PATH

**Correct Answer:** C  
**Explanation:** SAT/3-SAT reduce to CLIQUE, establishing completeness.  
**Difficulty Level:** Hard

---

**Q22. Proving VERTEX COVER is NP-Complete often proceeds via reduction from:**

A. 3-SAT  
B. CLIQUE  
C. HAMILTONIAN-PATH  
D. TSP

**Correct Answer:** B  
**Explanation:** CLIQUE ≤p VERTEX COVER using complement graph relations.  
**Difficulty Level:** Hard

---

**Q23. If a language L is NP-Complete and L ∈ co-NP, then (widely believed) this suggests:**

A. P=NP  
B. NP=co-NP  
C. Unlikely unless polynomial hierarchy collapses  
D. No relation

**Correct Answer:** C  
**Explanation:** NP=co-NP would be a major collapse; believed unlikely.  
**Difficulty Level:** Hard

---

**Q24. The decision version of TSP (is there a tour of cost ≤ K?) is:**

A. In P  
B. NP-Complete  
C. Undecidable  
D. Co-NP-Complete

**Correct Answer:** B  
**Explanation:** Optimization version is NP-Hard; decision version is NP-Complete.  
**Difficulty Level:** Hard

---

**Q25. If problem X is NP-Hard and in NP, then:**

A. X is NP-Complete  
B. X is in P  
C. X is undecidable  
D. X is co-NP

**Correct Answer:** A  
**Explanation:** NP-Hard + NP membership = NP-Complete.  
**Difficulty Level:** Hard

---

**Q26. A polynomial-time many-one reduction must be:**

A. Bijective  
B. Computable in polynomial time and preserve YES/NO answers  
C. Only computable, not necessarily preserving answers  
D. Randomized

**Correct Answer:** B  
**Explanation:** Mapping preserves membership while being polytime-computable.  
**Difficulty Level:** Hard

---

**Q27. SAT ≤p 3-SAT is used to show 3-SAT is NP-Complete by:**

A. Clause splitting with auxiliary variables  
B. Removing variables  
C. Sorting clauses  
D. Adding constraints to make it harder

**Correct Answer:** A  
**Explanation:** Transform general CNF clauses into 3-literal clauses preserving satisfiability.  
**Difficulty Level:** Hard

---

**Q28. KARP’s 21 problems are:**

A. The only NP-Complete problems  
B. A seminal list of NP-Complete problems reduced from SAT  
C. All in P  
D. Undecidable

**Correct Answer:** B  
**Explanation:** Classic reductions establishing NP-Completeness across domains.  
**Difficulty Level:** Hard

---

**Q29. A polynomial-time algorithm for any NP-Complete problem implies:**

A. Only that problem is easy  
B. All problems in NP are in P  
C. Nothing conclusive  
D. co-NP ⊆ P only

**Correct Answer:** B  
**Explanation:** Because every NP problem reduces to an NP-Complete problem.  
**Difficulty Level:** Hard

---

**Q30. ETH (Exponential Time Hypothesis) informally states that:**

A. P=NP  
B. 3-SAT cannot be solved in sub-exponential time in n variables  
C. All NP problems require exponential time  
D. SAT is undecidable

**Correct Answer:** B  
**Explanation:** ETH is a stronger hypothesis guiding fine-grained complexity lower bounds.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 38 - String Matching](Chapter_38_String_Matching.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 40 - Approximation Algorithms](Chapter_40_Approximation_Algorithms.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**

