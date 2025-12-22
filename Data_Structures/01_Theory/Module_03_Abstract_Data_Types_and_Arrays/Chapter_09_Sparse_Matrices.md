# Chapter 09: Sparse Matrices and Representations

## 1. Chapter Objective
To understand sparse matrices, their efficient representation techniques, and operations to save memory when dealing with matrices containing mostly zero elements.

## 2. Syllabus Coverage
* **Topic:** Sparse Matrices and their representations
* **Module:** 03 (Abstract Data Types and Arrays)

## 3. Conceptual Introduction
A sparse matrix is a matrix in which most of the elements are zero. Storing all elements (including zeros) wastes memory. Sparse matrix representations store only non-zero elements, significantly reducing space requirements.

* **Why Sparse Matrices?** Many real-world applications (graphs, scientific computing) produce matrices with mostly zeros.
* **Real-World Example:** Social network adjacency matrix—millions of users but each person knows only hundreds.

## 4. Core Theory Explanation

### A. What is a Sparse Matrix?

**Definition:** A matrix is considered sparse if the number of zero elements is significantly greater than non-zero elements.

**Sparsity Ratio:**
```
Sparsity = (Number of Zero Elements) / (Total Elements)
```

**Example:**
```
Matrix (4×5):
[ 0  0  3  0  4 ]
[ 0  0  5  7  0 ]
[ 0  0  0  0  0 ]
[ 0  2  6  0  0 ]

Total elements: 20
Non-zero elements: 6
Zero elements: 14
Sparsity: 14/20 = 70%
```

### B. When to Use Sparse Representation?

**Use sparse representation when:**
- Sparsity > 50% (more than half elements are zero)
- Matrix is very large
- Memory is limited
- Operations benefit from skipping zeros

### C. Sparse Matrix Representations

#### 1. **Triplet Representation (Coordinate List)**

Store only non-zero elements as (row, column, value) tuples.

```
Structure:
- First row: [rows, cols, non-zero count]
- Remaining rows: [row, col, value]
```

**Example:**
```
Original Matrix (3×3):
[ 0  0  3 ]
[ 4  0  5 ]
[ 0  0  0 ]

Triplet Representation:
Row  Col  Value
 3    3    3       (matrix dimensions + count)
 0    2    3
 1    0    4
 1    2    5
```

**Implementation:**
```cpp
struct Element {
    int row;
    int col;
    int value;
};

class SparseMatrix {
    int rows, cols, nonZero;
    Element elements[MAX];
};
```

#### 2. **Compressed Sparse Row (CSR)**

Stores matrix row-wise using three arrays:
- **Values:** Non-zero values
- **Column Indices:** Column of each value
- **Row Pointers:** Where each row starts in values array

**Example:**
```
Matrix:
[ 0  0  3  0 ]
[ 4  0  5  7 ]
[ 0  0  0  0 ]

CSR Representation:
Values:      [3, 4, 5, 7]
Col_Index:   [2, 0, 2, 3]
Row_Ptr:     [0, 1, 4, 4]
```

**Row_Ptr[i]** gives starting index in Values array for row i.
Number of non-zeros in row i = Row_Ptr[i+1] - Row_Ptr[i]

#### 3. **Compressed Sparse Column (CSC)**

Similar to CSR but stores column-wise:
- **Values:** Non-zero values
- **Row Indices:** Row of each value
- **Column Pointers:** Where each column starts

#### 4. **Linked List Representation**

Each non-zero element is a node:
```cpp
struct Node {
    int row, col, value;
    Node *next;
};
```

Variations:
- Single linked list of all elements
- Array of linked lists (one per row)
- Cross-linked structure (links in both row and column)

## 5. Definitions & Key Terminology

| Term | Definition |
| :--- | :--- |
| **Sparse Matrix** | Matrix with majority of elements as zero. |
| **Dense Matrix** | Matrix with few or no zero elements. |
| **Sparsity** | Proportion of zero elements in matrix. |
| **Triplet** | (row, column, value) representation of non-zero element. |
| **CSR** | Compressed Sparse Row format for efficient row access. |
| **CSC** | Compressed Sparse Column format for efficient column access. |

## 6. Visual Learning 🎨

### 📊 Diagram: Memory Comparison

```
Dense Representation (4×5 = 20 integers):
┌───┬───┬───┬───┬───┐
│ 0 │ 0 │ 3 │ 0 │ 4 │  20 × 4 bytes = 80 bytes
│ 0 │ 0 │ 5 │ 7 │ 0 │
│ 0 │ 0 │ 0 │ 0 │ 0 │
│ 0 │ 2 │ 6 │ 0 │ 0 │
└───┴───┴───┴───┴───┘

Sparse Triplet Representation:
Rows  Cols  Count
  4     5     6
Row   Col   Value
  0     2     3     6 × 3 integers × 4 bytes = 72 bytes
  0     4     4     + 3 integers = 84 bytes total
  1     2     5
  1     3     7
  3     1     2
  3     2     6

Savings: Minimal for small matrix, significant for large sparse matrices
```

### 📊 Table: Representation Comparison

| Representation | Space | Access | Insert/Delete | Best For |
|:---------------|:------|:-------|:--------------|:---------|
| **Triplet** | O(k) | O(k) | O(k) | Simple, flexible |
| **CSR** | O(k) | O(1) row | Complex | Row operations |
| **CSC** | O(k) | O(1) col | Complex | Column operations |
| **Linked List** | O(k) | O(k) | O(1) | Dynamic changes |

k = number of non-zero elements

### 🔄 Flowchart: Choosing Representation

```
         Start: Have sparse matrix
                    │
                    ▼
         Mostly read operations?
            ┌───────┴────────┐
          Yes                No
            │                │
            ▼                ▼
    Row operations?    Dynamic changes?
         │                   │
    ┌────┴────┐         ┌───┴────┐
   Yes       No        Yes       No
    │         │         │         │
   CSR       CSC    Linked    Triplet
                     List
```

## 7. Code Examples

### Example 1: Triplet Representation
```cpp
#include <iostream>
using namespace std;

struct Element {
    int row, col, value;
};

class SparseMatrix {
private:
    int rows, cols, nonZero;
    Element *elements;
    
public:
    SparseMatrix(int r, int c, int nz) {
        rows = r;
        cols = c;
        nonZero = nz;
        elements = new Element[nz];
    }
    
    void read() {
        cout << "Enter elements (row col value):\n";
        for(int i = 0; i < nonZero; i++) {
            cin >> elements[i].row 
                >> elements[i].col 
                >> elements[i].value;
        }
    }
    
    void display() {
        cout << "Row\tCol\tValue\n";
        for(int i = 0; i < nonZero; i++) {
            cout << elements[i].row << "\t" 
                 << elements[i].col << "\t" 
                 << elements[i].value << endl;
        }
    }
    
    // Get element at (r, c)
    int get(int r, int c) {
        for(int i = 0; i < nonZero; i++) {
            if(elements[i].row == r && elements[i].col == c)
                return elements[i].value;
        }
        return 0;  // Not found means zero
    }
};
```

### Example 2: Addition of Sparse Matrices
```cpp
SparseMatrix add(SparseMatrix &A, SparseMatrix &B) {
    if(A.rows != B.rows || A.cols != B.cols) {
        throw "Matrices must be same size";
    }
    
    SparseMatrix result(A.rows, A.cols, A.nonZero + B.nonZero);
    int i = 0, j = 0, k = 0;
    
    while(i < A.nonZero && j < B.nonZero) {
        if(A.elements[i].row < B.elements[j].row) {
            result.elements[k++] = A.elements[i++];
        }
        else if(A.elements[i].row > B.elements[j].row) {
            result.elements[k++] = B.elements[j++];
        }
        else {  // Same row
            if(A.elements[i].col < B.elements[j].col) {
                result.elements[k++] = A.elements[i++];
            }
            else if(A.elements[i].col > B.elements[j].col) {
                result.elements[k++] = B.elements[j++];
            }
            else {  // Same position
                int sum = A.elements[i].value + B.elements[j].value;
                if(sum != 0) {
                    result.elements[k].row = A.elements[i].row;
                    result.elements[k].col = A.elements[i].col;
                    result.elements[k].value = sum;
                    k++;
                }
                i++; j++;
            }
        }
    }
    
    // Copy remaining elements
    while(i < A.nonZero) result.elements[k++] = A.elements[i++];
    while(j < B.nonZero) result.elements[k++] = B.elements[j++];
    
    result.nonZero = k;
    return result;
}
```

### Example 3: Transpose
```cpp
SparseMatrix transpose(SparseMatrix &A) {
    SparseMatrix result(A.cols, A.rows, A.nonZero);
    
    // Simple method - swap row and col
    for(int i = 0; i < A.nonZero; i++) {
        result.elements[i].row = A.elements[i].col;
        result.elements[i].col = A.elements[i].row;
        result.elements[i].value = A.elements[i].value;
    }
    
    // Sort by row, then col
    sort(result.elements, result.elements + result.nonZero,
         [](Element a, Element b) {
             if(a.row != b.row) return a.row < b.row;
             return a.col < b.col;
         });
    
    return result;
}
```

## 8. Applications of Sparse Matrices

### 1. **Graph Representation**
- Adjacency matrices for graphs
- Social networks (millions of users, few connections each)

### 2. **Scientific Computing**
- Finite element analysis
- Circuit simulation
- Computational fluid dynamics

### 3. **Machine Learning**
- Feature matrices (many zero features)
- Document-term matrices (text mining)
- Recommendation systems (user-item matrices)

### 4. **Image Processing**
- Image compression
- Edge detection matrices

### 5. **Database Systems**
- Sparse data tables
- Indexing structures

## 9. Lecturer Notes

* **Analogy:** Like a classroom attendance sheet:
  - Dense: Record everyone every day (lots of redundancy)
  - Sparse: Only record who was absent (saves space)

* **Teaching Tip:** Show memory calculations comparing dense vs. sparse for large matrix (e.g., 1000×1000 with 0.1% non-zero).

* **Common Mistake:** Students forget to handle the case where sum becomes zero in addition.

## 10. Exam-Oriented Highlights

* **V. Imp:** Know how to convert between dense and sparse representations.
* **V. Imp:** Understand space complexity: Dense O(m×n), Sparse O(k) where k = non-zero elements.
* **Q:** When is sparse representation not beneficial?
  **A:** When sparsity < 50% or matrix is very small—overhead not worth it.
* **Q:** Advantage of CSR over triplet?
  **A:** Faster row access, better for row-wise operations, more compact storage.

## 11. Space and Time Analysis

### Space Complexity

**Dense Matrix:**
```
Space = m × n × sizeof(element)
```

**Sparse Matrix (Triplet):**
```
Space = (k + 1) × 3 × sizeof(int)
where k = number of non-zero elements
```

**Benefit when:**
```
(k + 1) × 3 < m × n
k < (m × n - 3) / 3
```

### Time Complexity

| Operation | Dense | Sparse (Triplet) | Sparse (CSR) |
|:----------|:------|:-----------------|:-------------|
| **Access (i,j)** | O(1) | O(k) | O(row elements) |
| **Add** | O(m×n) | O(k₁ + k₂) | Complex |
| **Transpose** | O(m×n) | O(k log k) | O(k) |
| **Multiply** | O(m×n×p) | O(k₁ × k₂) | Optimized |

## 12. Key Takeaways

1. ✅ Sparse matrix = mostly zero elements (>50%)
2. ✅ Only store non-zero elements to save space
3. ✅ Triplet = simple (row, col, value) representation
4. ✅ CSR/CSC = compressed formats for efficiency
5. ✅ Trade-off: Space saved vs. access time
6. ✅ Essential for large-scale applications
7. ✅ Choose representation based on operations needed

## 13. Summary

Sparse matrices are matrices with predominantly zero elements. Storing them in standard 2D array format wastes memory. Sparse matrix representations (Triplet, CSR, CSC, Linked List) store only non-zero elements, significantly reducing space requirements. The choice of representation depends on the operations to be performed—triplet for simplicity, CSR for row operations, CSC for column operations, and linked lists for dynamic modifications. Sparse matrices are crucial in graph theory, scientific computing, and machine learning applications.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 08: Arrays and Applications](Chapter_08_Arrays_and_Applications.md) | [🏠 Table of Contents](../../README.md) | [Next: Chapter 10: Linked Lists ➡️](../Module_04_Linear_Data_Structures/Chapter_10_Linked_Lists.md)

</div>
