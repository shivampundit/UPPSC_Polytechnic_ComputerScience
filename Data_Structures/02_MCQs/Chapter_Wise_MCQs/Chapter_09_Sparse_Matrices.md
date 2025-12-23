# Chapter 09: Sparse Matrices - MCQs

## Level 1: Basic / Conceptual

**Q1. A sparse matrix is one where:**

A. All elements are non-zero  
B. Most elements are zero  
C. All elements are the same  
D. Elements are random

**Correct Answer:** B  
**Explanation:**  
A sparse matrix is a matrix in which most of the elements are zero. For efficiency, only non-zero elements are stored along with their positions, saving significant memory.  
**Difficulty Level:** Easy

---

**Q2. The three-tuple representation of a sparse matrix stores:**

A. Only values  
B. (row, column, value) for non-zero elements  
C. Only row and column  
D. All matrix elements

**Correct Answer:** B  
**Explanation:**  
Three-tuple (triplet) representation stores each non-zero element as (row_index, column_index, value). The first tuple typically stores (rows, columns, number_of_non_zero_elements).  
**Difficulty Level:** Easy

---

**Q3. For a 100×100 matrix with only 10 non-zero elements, using sparse representation saves approximately:**

A. No space  
B. 50% space  
C. 99% space  
D. 10% space

**Correct Answer:** C  
**Explanation:**  
Normal storage: 100×100 = 10,000 elements. Sparse storage: 10 triplets + header = ~11 triplets (33 values). Space saved: (10,000-33)/10,000 ≈ 99.67%.  
**Difficulty Level:** Easy

---

**Q4. Which matrix is a good candidate for sparse representation?**

A. Identity matrix  
B. Fully populated matrix  
C. Matrix with all ones  
D. Lower triangular matrix with all non-zero elements

**Correct Answer:** A  
**Explanation:**  
Identity matrix of size n×n has only n non-zero elements (1s on diagonal). For large n, sparse representation is very efficient: n triplets vs n² elements.  
**Difficulty Level:** Easy

---

**Q5. The main advantage of sparse matrix representation is:**

A. Faster operations  
B. Memory efficiency  
C. Simpler implementation  
D. Better accuracy

**Correct Answer:** B  
**Explanation:**  
Primary advantage is memory efficiency - storing only non-zero elements saves significant space for large matrices with few non-zeros. Operations may be slower due to indirect access.  
**Difficulty Level:** Easy

---

**Q6. In sparse matrix representation, the first tuple typically contains:**

A. Largest element  
B. Matrix dimensions and number of non-zero elements  
C. First non-zero element  
D. Smallest element

**Correct Answer:** B  
**Explanation:**  
The header tuple stores metadata: (total_rows, total_columns, count_of_non_zero_elements). This information is needed for matrix operations and reconstruction.  
**Difficulty Level:** Easy

---

**Q7. Compressed Sparse Row (CSR) format is efficient for:**

A. Column operations  
B. Row operations  
C. Both equally  
D. Neither

**Correct Answer:** B  
**Explanation:**  
CSR stores row indices compactly, making row-wise access efficient. It stores: values array, column indices array, and row pointers array. Good for matrix-vector multiplication.  
**Difficulty Level:** Easy

---

**Q8. A tri-diagonal matrix is:**

A. Always sparse  
B. Never sparse  
C. Sparse (only 3 diagonals have non-zero elements)  
D. Fully populated

**Correct Answer:** C  
**Explanation:**  
Tri-diagonal matrix has non-zero elements only on main diagonal and immediately adjacent diagonals (at most 3n-2 elements for n×n matrix). Highly sparse for large n.  
**Difficulty Level:** Easy

---

## Level 2: Moderate / Application-based

**Q9. For a sparse matrix with n rows, m columns, and k non-zero elements, triplet representation uses:**

A. O(nm) space  
B. O(k) space  
C. O(n+m) space  
D. O(1) space

**Correct Answer:** B  
**Explanation:**  
Triplet form stores k non-zero elements (each as 3 values: row, col, value) plus header. Space: O(3k + 3) = O(k). Much better than O(nm) for sparse matrices where k << nm.  
**Difficulty Level:** Medium

---

**Q10. Adding two sparse matrices in triplet form requires:**

A. Converting to normal form first  
B. Merging triplets with same position, O(k1 + k2) time  
C. O(nm) time always  
D. Cannot be done

**Correct Answer:** B  
**Explanation:**  
Merge triplets from both matrices (like merging sorted arrays by row-column position). When positions match, add values. Time: O(k1 + k2) where k1, k2 are non-zero counts.  
**Difficulty Level:** Medium

---

**Q11. Compressed Sparse Column (CSC) format stores:**

A. Column pointers, row indices, values  
B. Row pointers, column indices, values  
C. Only values  
D. Full matrix

**Correct Answer:** A  
**Explanation:**  
CSC is transpose of CSR: stores column pointers array (size m+1), row indices array (size k), values array (size k). Efficient for column-wise operations.  
**Difficulty Level:** Medium

---

**Q12. For matrix-vector multiplication y = Ax where A is sparse (CSR format), time complexity is:**

A. O(nm)  
B. O(k) where k is number of non-zeros  
C. O(n + k)  
D. O(n²)

**Correct Answer:** B  
**Explanation:**  
CSR format allows iterating through only non-zero elements. For each non-zero A[i][j], compute y[i] += A[i][j] * x[j]. Total: O(k) operations.  
**Difficulty Level:** Medium

---

**Q13. The sparsity of a matrix is defined as:**

A. Number of non-zero elements  
B. Number of zero elements / Total elements  
C. Total elements  
D. Number of rows

**Correct Answer:** B  
**Explanation:**  
Sparsity = (number of zeros) / (total elements) = (nm - k) / (nm). High sparsity (close to 1) means most elements are zero, good for sparse representation.  
**Difficulty Level:** Medium

---

**Q14. Which data structure is NOT commonly used for sparse matrices?**

A. Array of triplets  
B. Linked lists  
C. Binary search tree  
D. Compressed row/column formats

**Correct Answer:** C  
**Explanation:**  
Binary search trees are not commonly used for sparse matrices. Common representations: arrays (triplet, CSR, CSC), linked lists (for dynamic insertion), but not BSTs.  
**Difficulty Level:** Medium

---

**Q15. Transposing a sparse matrix in triplet form requires:**

A. Swapping all elements  
B. Swapping row and column indices in each triplet  
C. O(nm) time  
D. Cannot be done

**Correct Answer:** B  
**Explanation:**  
To transpose: swap row and column indices in each triplet, then sort by new (row, column) order. Time: O(k log k) for sorting, where k is number of non-zeros.  
**Difficulty Level:** Medium

---

**Q16. Dictionary of Keys (DOK) format uses:**

A. Array storage  
B. Hash table with (row, col) as key and value as value  
C. Linked list  
D. Tree structure

**Correct Answer:** B  
**Explanation:**  
DOK format uses hash table/dictionary where key is (row, column) tuple and value is matrix element. Efficient for incremental construction: O(1) average insert/access.  
**Difficulty Level:** Medium

---

**Q17. For iterative solvers on sparse linear systems, which format is preferred?**

A. Dense array  
B. CSR or CSC  
C. Triplet only  
D. None

**Correct Answer:** B  
**Explanation:**  
CSR/CSC formats are optimal for iterative solvers (Conjugate Gradient, GMRES) as they provide efficient matrix-vector multiplication - the core operation in these algorithms.  
**Difficulty Level:** Medium

---

## Level 3: Advanced / Complex

**Q18. The optimal time complexity for sparse matrix multiplication (result also sparse) is:**

A. O(nm)  
B. O(k1 × k2 / n) average case  
C. O(k1 + k2)  
D. Depends on sparsity pattern

**Correct Answer:** D  
**Explanation:**  
Complexity depends on sparsity patterns. Worst case can be O(nmk1/n) if every element of first matrix multiplies with every element of second. Special algorithms exploit structure.  
**Difficulty Level:** Hard

---

**Q19. List of Lists (LIL) format stores:**

A. One list per row containing (column, value) pairs  
B. Single sorted list  
C. Full matrix  
D. Only diagonal elements

**Correct Answer:** A  
**Explanation:**  
LIL maintains one list per row, each containing (column_index, value) pairs for non-zeros in that row. Good for incremental matrix construction, converting to CSR for computation.  
**Difficulty Level:** Hard

---

**Q20. Converting from triplet to CSR format requires:**

A. O(k) time with counting sort  
B. O(k log k) time with general sorting  
C. O(nm) time  
D. Cannot be done

**Correct Answer:** A  
**Explanation:**  
Can use counting sort on row indices (range known: 0 to n-1). Count elements per row, compute row pointers, place elements. Total: O(k + n) = O(k) when k >> n.  
**Difficulty Level:** Hard

---

**Q21. For sparse matrices, fill-in during LU decomposition means:**

A. Matrix becomes denser  
B. Matrix becomes sparser  
C. No change  
D. Matrix becomes diagonal

**Correct Answer:** A  
**Explanation:**  
Fill-in occurs when zeros become non-zeros during factorization. Initially sparse matrix can become dense during LU decomposition. Reordering strategies (AMD, RCM) minimize fill-in.  
**Difficulty Level:** Hard

---

**Q22. The bandwidth of a sparse matrix is:**

A. Maximum distance from diagonal containing non-zeros  
B. Number of non-zeros  
C. Total memory used  
D. Number of rows

**Correct Answer:** A  
**Explanation:**  
Bandwidth = max(|i - j|) for all non-zero A[i][j]. Matrices with small bandwidth can use banded storage (store only diagonals within bandwidth), more efficient than general sparse.  
**Difficulty Level:** Hard

---

**Q23. Coordinate (COO) format is same as:**

A. CSR format  
B. CSC format  
C. Triplet format  
D. Dense format

**Correct Answer:** C  
**Explanation:**  
COO (Coordinate) format is another name for triplet format: stores (row_index, column_index, value) for each non-zero. Simple but not as efficient as CSR/CSC for matrix operations.  
**Difficulty Level:** Hard

---

**Q24. For a pentadiagonal matrix of size n×n, number of non-zeros is at most:**

A. n  
B. 3n  
C. 5n - 4  
D. n²

**Correct Answer:** C  
**Explanation:**  
Pentadiagonal has non-zeros on 5 diagonals: main (n elements), 2 adjacent (2(n-1) elements), 2 next (2(n-2) elements). Total: n + 2(n-1) + 2(n-2) = 5n - 6. Upper bound accounting for corners: 5n - 4.  
**Difficulty Level:** Hard

---

**Q25. Skyline storage format is efficient for:**

A. Totally random sparsity  
B. Symmetric matrices with clustered non-zeros near diagonal  
C. Dense matrices  
D. All matrices equally

**Correct Answer:** B  
**Explanation:**  
Skyline (profile) storage exploits structure where non-zeros cluster near diagonal. Stores each row from first to last non-zero (including zeros in between). Efficient for finite element matrices.  
**Difficulty Level:** Hard

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 08 MCQs](Chapter_08_Arrays_and_Applications.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 10 MCQs ➡️](Chapter_10_Linked_Lists.md)

</div>
