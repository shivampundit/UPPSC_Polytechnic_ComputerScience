# Chapter 33: n Queen Problem - MCQs

## Level 1: Basic / Conceptual

**Q1. What is the N-Queens Problem?**

A. Placing N queens on an N×N chessboard such that no two queens attack each other  
B. Placing N queens in one row  
C. Placing N queens in one column  
D. Placing as many queens as possible on a chessboard

**Correct Answer:** A  
**Explanation:**  
N-Queens requires placing N queens on an N×N board such that no two queens share the same row, column, or diagonal.  
**Difficulty Level:** Easy

---

**Q2. Two queens attack each other if they are on:**

A. Same row only  
B. Same column only  
C. Same row, column, or diagonal  
D. Same color square

**Correct Answer:** C  
**Explanation:**  
In chess, queens attack horizontally, vertically, and diagonally, so placement must avoid all three directions.  
**Difficulty Level:** Easy

---

**Q3. The standard algorithm for N-Queens is:**

A. Dynamic Programming  
B. Backtracking  
C. Greedy  
D. Divide and Conquer

**Correct Answer:** B  
**Explanation:**  
Backtracking systematically tries placements and backtracks when conflicts occur, exploring the solution space efficiently.  
**Difficulty Level:** Easy

---

**Q4. For N=4, how many solutions exist to the N-Queens problem?**

A. 0  
B. 1  
C. 2  
D. 4

**Correct Answer:** C  
**Explanation:**  
The 4-Queens problem has exactly 2 distinct solutions (plus their rotations/reflections if counted separately).  
**Difficulty Level:** Easy

---

**Q5. In backtracking for N-Queens, we typically place:**

A. All N queens simultaneously  
B. One queen per row, trying different columns  
C. Queens randomly  
D. Two queens at a time

**Correct Answer:** B  
**Explanation:**  
The standard approach places one queen per row sequentially, ensuring no row conflicts, then checks column and diagonal constraints.  
**Difficulty Level:** Easy

---

**Q6. The worst-case time complexity of N-Queens backtracking is:**

A. O(N)  
B. O(N²)  
C. O(N!)  
D. O(2^N)

**Correct Answer:** C  
**Explanation:**  
In worst case, backtracking explores up to N! permutations (N choices for row 1, N-1 for row 2, etc.), though pruning reduces this significantly.  
**Difficulty Level:** Easy

---

**Q7. For N=1, the N-Queens problem has:**

A. No solution  
B. 1 solution  
C. 2 solutions  
D. Infinite solutions

**Correct Answer:** B  
**Explanation:**  
For N=1, there's exactly one position on a 1×1 board, and one queen trivially satisfies all constraints.  
**Difficulty Level:** Easy

---

**Q8. If a queen is placed at position (r, c), which diagonal cells are attacked?**

A. Cells where |r' - r| = |c' - c|  
B. Cells where r' = c'  
C. Cells where r' + c' = r + c only  
D. No diagonal cells

**Correct Answer:** A  
**Explanation:**  
Diagonal cells satisfy |row_diff| = |col_diff|, covering both main and anti-diagonals: r'-r = c'-c or r'-r = -(c'-c).  
**Difficulty Level:** Easy

---

**Q9. The space complexity of N-Queens backtracking (excluding recursion stack) is:**

A. O(1)  
B. O(N)  
C. O(N²)  
D. O(N!)

**Correct Answer:** B  
**Explanation:**  
We need arrays to track column occupancy and diagonal occupancy (2N-1 diagonals each direction), all O(N) space.  
**Difficulty Level:** Easy

---

**Q10. For N=2 and N=3, the N-Queens problem has:**

A. Solutions for both  
B. No solutions for either  
C. Solution only for N=2  
D. Solution only for N=3

**Correct Answer:** B  
**Explanation:**  
No solutions exist for N=2 or N=3 due to insufficient space to avoid conflicts on small boards.  
**Difficulty Level:** Easy

## Level 2: Intermediate / Application

**Q11. To check if two queens at (r1,c1) and (r2,c2) are on the same diagonal:**

A. r1 - c1 == r2 - c2 OR r1 + c1 == r2 + c2  
B. r1 == r2  
C. c1 == c2  
D. r1 * c1 == r2 * c2

**Correct Answer:** A  
**Explanation:**  
Main diagonal: r-c constant; anti-diagonal: r+c constant. Queens conflict if either equality holds.  
**Difficulty Level:** Medium

---

**Q12. An optimized N-Queens backtracking uses arrays for:**

A. Columns, main diagonals, anti-diagonals  
B. Only rows  
C. Only columns  
D. All N×N cells

**Correct Answer:** A  
**Explanation:**  
Three boolean arrays mark occupied columns, main diagonals (r-c+N-1), and anti-diagonals (r+c), enabling O(1) conflict checking.  
**Difficulty Level:** Medium

---

**Q13. For a queen at row r, column c, the main diagonal index is:**

A. r - c  
B. r + c  
C. r - c + N - 1  
D. r * c

**Correct Answer:** C  
**Explanation:**  
To ensure non-negative indices, main diagonal (r-c) is shifted by N-1, giving index r-c+N-1 ∈ [0, 2N-2].  
**Difficulty Level:** Medium

---

**Q14. The number of distinct N-Queens solutions for N=8 is:**

A. 8  
B. 64  
C. 92  
D. 256

**Correct Answer:** C  
**Explanation:**  
The 8-Queens problem has exactly 92 distinct solutions (or 12 fundamental solutions excluding rotations/reflections).  
**Difficulty Level:** Medium

---

**Q15. If we've placed queens in rows 0 to k-1 and are trying row k, the pruning condition is:**

A. Never prune  
B. Prune if current placement conflicts with any previous queen  
C. Prune after N queens placed  
D. Prune randomly

**Correct Answer:** B  
**Explanation:**  
Backtracking prunes when placing a queen at (k, col) conflicts with any queen in rows 0..k-1, avoiding futile exploration.  
**Difficulty Level:** Medium

---

**Q16. The recursion depth in N-Queens backtracking is:**

A. O(1)  
B. O(N)  
C. O(N²)  
D. O(N!)

**Correct Answer:** B  
**Explanation:**  
Recursion depth equals the number of rows (N), as we place one queen per row before backtracking or finding a solution.  
**Difficulty Level:** Medium

---

**Q17. Symmetry reduction in N-Queens can reduce solution count by considering:**

A. Rotations and reflections as equivalent  
B. Only row positions  
C. Only column positions  
D. All solutions as identical

**Correct Answer:** A  
**Explanation:**  
Each fundamental solution has up to 8 symmetric variants (4 rotations × 2 reflections). For N=8, 92 total solutions = 12 fundamental × ~8.  
**Difficulty Level:** Medium

---

**Q18. An iterative N-Queens solution would use:**

A. Recursion only  
B. Explicit stack or loop with state tracking  
C. No data structures  
D. Only arrays

**Correct Answer:** B  
**Explanation:**  
Iterative backtracking replaces recursive calls with an explicit stack or loops managing current row and column indices.  
**Difficulty Level:** Medium

---

**Q19. For large N, the expected number of solutions grows approximately as:**

A. N  
B. N!  
C. N! / c^N for some constant c  
D. 2^N

**Correct Answer:** C  
**Explanation:**  
Asymptotically, the number of N-Queens solutions ≈ (N! × e^(-1-1/2-1/3-...-1/N)) / sqrt(πN/2), roughly N!/c^N.  
**Difficulty Level:** Medium

---

**Q20. If we modify N-Queens to allow K queens (K < N) on an N×N board:**

A. Problem becomes easier  
B. Problem remains NP-Complete  
C. Always has more solutions  
D. Time complexity becomes polynomial

**Correct Answer:** C  
**Explanation:**  
Placing fewer queens (K < N) gives more freedom and typically more solutions, as constraints are less restrictive.  
**Difficulty Level:** Medium

## Level 3: Advanced / Analytical

**Q21. The N-Queens completion problem (given partial placement, find completion) is:**

A. P problem  
B. NP-Complete  
C. Solvable in O(N)  
D. Always impossible

**Correct Answer:** B  
**Explanation:**  
N-Queens completion is NP-Complete, as verifying a solution is polynomial but finding one requires exponential search in worst case.  
**Difficulty Level:** Hard

---

**Q22. For the first queen placed in row 0, how many choices can lead to at least one solution for large N?**

A. 1 choice  
B. N/2 choices (due to symmetry)  
C. All N choices  
D. No choice guarantees a solution

**Correct Answer:** B  
**Explanation:**  
By symmetry, only N/2 (rounded up) column choices in row 0 need testing; reflections produce equivalent solution sets.  
**Difficulty Level:** Hard

---

**Q23. The minimum N for which N-Queens has a solution is:**

A. N = 1  
B. N = 2  
C. N = 4  
D. Solutions exist for all N ≥ 1 except N = 2, 3

**Correct Answer:** D  
**Explanation:**  
Solutions exist for N=1 and all N ≥ 4. N=2 and N=3 have no solutions due to insufficient board size.  
**Difficulty Level:** Hard

---

**Q24. Using bitwise operations for N-Queens, three bitmasks track:**

A. Rows, columns, diagonals  
B. Columns, left diagonals, right diagonals  
C. Only columns  
D. All cells

**Correct Answer:** B  
**Explanation:**  
Bitwise N-Queens uses three integers as bitmasks for occupied columns, left-diagonals (<<1 propagation), and right-diagonals (>>1 propagation).  
**Difficulty Level:** Hard

---

**Q25. The practical speedup of bitwise N-Queens over array-based is:**

A. No speedup  
B. About 2-5x faster for N ≤ 64  
C. Exponentially faster  
D. Only faster for N > 1000

**Correct Answer:** B  
**Explanation:**  
Bitwise operations leverage CPU-level parallelism and cache efficiency, providing constant-factor speedup (2-5x) for N fitting in machine word size.  
**Difficulty Level:** Hard

---

**Q26. To count all N-Queens solutions, we modify backtracking to:**

A. Stop at first solution  
B. Continue exploring after finding each solution  
C. Only check the first row  
D. Use dynamic programming

**Correct Answer:** B  
**Explanation:**  
Instead of returning upon finding a solution, we increment a counter and continue backtracking to explore all branches.  
**Difficulty Level:** Hard

---

**Q27. The N-Queens problem on a toroidal board (wrapping edges):**

A. Has more solutions  
B. Has the same solutions  
C. Has no solutions for any N  
D. Changes diagonal definition

**Correct Answer:** D  
**Explanation:**  
Toroidal topology changes diagonal attack patterns due to edge wrapping, creating a different problem with modified constraints.  
**Difficulty Level:** Hard

---

**Q28. For N-Queens, the number of fundamental solutions (excluding symmetries) for N=10 is:**

A. 10  
B. 92  
C. 724  
D. 46

**Correct Answer:** D  
**Explanation:**  
N=10 has 724 total solutions, but only 46 fundamental solutions when rotations and reflections are considered equivalent.  
**Difficulty Level:** Hard

---

**Q29. Parallel N-Queens algorithms typically:**

A. Assign different first-row placements to different processors  
B. Cannot be parallelized  
C. Only work for N=8  
D. Use single-threaded execution

**Correct Answer:** A  
**Explanation:**  
Parallelization distributes work by assigning different initial column choices (row 0) to separate threads/processors, as these branches are independent.  
**Difficulty Level:** Hard

---

**Q30. The N-Queens problem demonstrates which algorithm design paradigm most clearly?**

A. Greedy approach  
B. Dynamic programming  
C. Backtracking with constraint propagation  
D. Divide and conquer

**Correct Answer:** C  
**Explanation:**  
N-Queens exemplifies backtracking: systematically exploring possibilities, immediately pruning invalid states (constraint propagation), and backtracking upon conflicts.  
**Difficulty Level:** Hard

---

## 📑 Navigation

⬅️ [Previous: Chapter 32](Chapter_32_Graph_Coloring.md) | 🏠 [MCQ Home](../README.md) | ➡️ [Next: Chapter 34](Chapter_34_Hamiltonian_Cycles.md)

---

## Summary Statistics
- **Total Questions:** 30
- **Level 1 (Easy):** 10 questions
- **Level 2 (Medium):** 10 questions
- **Level 3 (Hard):** 10 questions

**Practice diligently for mastery!**
