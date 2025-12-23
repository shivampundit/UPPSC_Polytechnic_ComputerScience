# Chapter 13: Searching and Sorting

## 1. Chapter Objective
To understand fundamental searching and sorting algorithms, their time complexities, and applications in organizing and retrieving data efficiently.

## 2. Syllabus Coverage
* **Topic:** Searching and Sorting Algorithms
* **Module:** 05 (Algorithms and Advanced Structures)

## 3. Conceptual Introduction
Searching and sorting are fundamental operations in computer science. Searching finds specific elements in a dataset, while sorting arranges elements in a particular order to facilitate faster operations.

* **The Big Picture:** Almost every application involves searching and sorting—from Google search to organizing files, from database queries to recommendation systems.
* **Real-World Analogy:** Think of a library: sorting is like organizing books alphabetically (making them easy to find), and searching is like finding a specific book using the catalog system.

## 4. Core Theory Explanation

### A. Searching Algorithms

**1. Linear Search (Sequential Search)**

**Concept:** Check each element sequentially until the target is found or the end is reached.

```cpp
int linearSearch(int arr[], int n, int key) {
    for (int i = 0; i < n; i++) {
        if (arr[i] == key) {
            return i;  // Found at index i
        }
    }
    return -1;  // Not found
}
```

**Time Complexity:**
- Best Case: O(1) - element at first position
- Average Case: O(n) - element in middle
- Worst Case: O(n) - element at end or not present

**Space Complexity:** O(1)

**Advantages:**
- Works on unsorted arrays
- Simple to implement
- No preprocessing required

**Disadvantages:**
- Slow for large datasets
- Not efficient

**2. Binary Search**

**Concept:** Divide and conquer approach for sorted arrays. Compare target with middle element and eliminate half of the search space.

**Prerequisites:** Array must be sorted

```cpp
int binarySearch(int arr[], int left, int right, int key) {
    while (left <= right) {
        int mid = left + (right - left) / 2;  // Avoid overflow
        
        if (arr[mid] == key) {
            return mid;  // Found
        }
        
        if (arr[mid] < key) {
            left = mid + 1;  // Search right half
        } else {
            right = mid - 1;  // Search left half
        }
    }
    return -1;  // Not found
}
```

**Recursive Implementation:**
```cpp
int binarySearchRecursive(int arr[], int left, int right, int key) {
    if (left > right) {
        return -1;
    }
    
    int mid = left + (right - left) / 2;
    
    if (arr[mid] == key) {
        return mid;
    }
    
    if (arr[mid] < key) {
        return binarySearchRecursive(arr, mid + 1, right, key);
    }
    
    return binarySearchRecursive(arr, left, mid - 1, key);
}
```

**Time Complexity:**
- Best Case: O(1) - element at middle
- Average Case: O(log n)
- Worst Case: O(log n)

**Space Complexity:** 
- Iterative: O(1)
- Recursive: O(log n) - call stack

### B. Sorting Algorithms

**1. Bubble Sort**

**Concept:** Repeatedly swap adjacent elements if they're in wrong order. Largest element "bubbles up" to the end.

```cpp
void bubbleSort(int arr[], int n) {
    for (int i = 0; i < n - 1; i++) {
        bool swapped = false;
        
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                swap(arr[j], arr[j + 1]);
                swapped = true;
            }
        }
        
        // Optimization: if no swap, array is sorted
        if (!swapped) {
            break;
        }
    }
}
```

**Time Complexity:**
- Best Case: O(n) - already sorted
- Average Case: O(n²)
- Worst Case: O(n²) - reverse sorted

**Space Complexity:** O(1)

**Stable:** Yes (equal elements maintain order)

**2. Selection Sort**

**Concept:** Find the minimum element and swap it with the first unsorted element. Repeat for remaining array.

```cpp
void selectionSort(int arr[], int n) {
    for (int i = 0; i < n - 1; i++) {
        int minIndex = i;
        
        // Find minimum in remaining array
        for (int j = i + 1; j < n; j++) {
            if (arr[j] < arr[minIndex]) {
                minIndex = j;
            }
        }
        
        // Swap minimum with first unsorted element
        if (minIndex != i) {
            swap(arr[i], arr[minIndex]);
        }
    }
}
```

**Time Complexity:**
- Best Case: O(n²)
- Average Case: O(n²)
- Worst Case: O(n²)

**Space Complexity:** O(1)

**Stable:** No

**3. Insertion Sort**

**Concept:** Build sorted array one element at a time by inserting each element into its correct position.

```cpp
void insertionSort(int arr[], int n) {
    for (int i = 1; i < n; i++) {
        int key = arr[i];
        int j = i - 1;
        
        // Shift elements greater than key to right
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }
        
        arr[j + 1] = key;
    }
}
```

**Time Complexity:**
- Best Case: O(n) - already sorted
- Average Case: O(n²)
- Worst Case: O(n²) - reverse sorted

**Space Complexity:** O(1)

**Stable:** Yes

**Use Case:** Good for small or nearly sorted arrays

**4. Merge Sort**

**Concept:** Divide array into halves, recursively sort them, then merge the sorted halves.

```cpp
void merge(int arr[], int left, int mid, int right) {
    int n1 = mid - left + 1;
    int n2 = right - mid;
    
    int* L = new int[n1];
    int* R = new int[n2];
    
    // Copy data to temp arrays
    for (int i = 0; i < n1; i++)
        L[i] = arr[left + i];
    for (int j = 0; j < n2; j++)
        R[j] = arr[mid + 1 + j];
    
    // Merge temp arrays back
    int i = 0, j = 0, k = left;
    
    while (i < n1 && j < n2) {
        if (L[i] <= R[j]) {
            arr[k++] = L[i++];
        } else {
            arr[k++] = R[j++];
        }
    }
    
    // Copy remaining elements
    while (i < n1) {
        arr[k++] = L[i++];
    }
    while (j < n2) {
        arr[k++] = R[j++];
    }
    
    delete[] L;
    delete[] R;
}

void mergeSort(int arr[], int left, int right) {
    if (left < right) {
        int mid = left + (right - left) / 2;
        
        mergeSort(arr, left, mid);
        mergeSort(arr, mid + 1, right);
        
        merge(arr, left, mid, right);
    }
}
```

**Time Complexity:**
- Best Case: O(n log n)
- Average Case: O(n log n)
- Worst Case: O(n log n)

**Space Complexity:** O(n) - requires extra space

**Stable:** Yes

**5. Quick Sort**

**Concept:** Choose a pivot, partition array so elements smaller than pivot are on left, larger on right. Recursively sort partitions.

```cpp
int partition(int arr[], int low, int high) {
    int pivot = arr[high];  // Choose last element as pivot
    int i = low - 1;
    
    for (int j = low; j < high; j++) {
        if (arr[j] < pivot) {
            i++;
            swap(arr[i], arr[j]);
        }
    }
    
    swap(arr[i + 1], arr[high]);
    return i + 1;
}

void quickSort(int arr[], int low, int high) {
    if (low < high) {
        int pi = partition(arr, low, high);
        
        quickSort(arr, low, pi - 1);
        quickSort(arr, pi + 1, high);
    }
}
```

**Time Complexity:**
- Best Case: O(n log n) - balanced partitions
- Average Case: O(n log n)
- Worst Case: O(n²) - already sorted (poor pivot)

**Space Complexity:** O(log n) - call stack

**Stable:** No (can be made stable with modifications)

**6. Heap Sort**

**Concept:** Build a max heap, then repeatedly extract the maximum element and rebuild the heap.

```cpp
void heapify(int arr[], int n, int i) {
    int largest = i;
    int left = 2 * i + 1;
    int right = 2 * i + 2;
    
    if (left < n && arr[left] > arr[largest])
        largest = left;
    
    if (right < n && arr[right] > arr[largest])
        largest = right;
    
    if (largest != i) {
        swap(arr[i], arr[largest]);
        heapify(arr, n, largest);
    }
}

void heapSort(int arr[], int n) {
    // Build max heap
    for (int i = n / 2 - 1; i >= 0; i--) {
        heapify(arr, n, i);
    }
    
    // Extract elements from heap one by one
    for (int i = n - 1; i > 0; i--) {
        swap(arr[0], arr[i]);
        heapify(arr, i, 0);
    }
}
```

**Time Complexity:**
- Best Case: O(n log n)
- Average Case: O(n log n)
- Worst Case: O(n log n)

**Space Complexity:** O(1)

**Stable:** No

## 5. Definitions & Key Terminology

| Term | Definition |
| :--- | :--- |
| **Searching** | Process of finding a specific element in a collection of data. |
| **Sorting** | Process of arranging elements in a specific order (ascending/descending). |
| **Stable Sort** | A sort that preserves the relative order of equal elements. |
| **In-place Sort** | A sort that requires O(1) extra space (constant memory). |
| **Comparison Sort** | A sort that compares elements to determine order. |
| **Divide and Conquer** | Algorithm design paradigm: divide problem, solve subproblems, combine. |
| **Pivot** | Element used to partition the array in quicksort. |
| **Time Complexity** | Measure of algorithm's running time as input size grows. |

## 6. Visual Learning 🎨

### 📊 Diagram 1: Binary Search Visualization

```
Array: [2, 5, 8, 12, 16, 23, 38, 45, 56, 67, 78]
Search for 23:

Step 1: mid = 38
[2, 5, 8, 12, 16] | 23 | [38, 45, 56, 67, 78]
                    ↑
                 target < mid, search left

Step 2: mid = 16
[2, 5, 8, 12] | 16 | [23]
                      ↑
                  target > mid, search right

Step 3: mid = 23
[23]
 ↑
Found!
```

### 📊 Diagram 2: Bubble Sort Pass

```
Pass 1:
[5, 2, 8, 1, 9]
[2, 5, 8, 1, 9]  (5 and 2 swapped)
[2, 5, 1, 8, 9]  (8 and 1 swapped)
[2, 5, 1, 8, 9]  (8 and 9 no swap)

Pass 2:
[2, 1, 5, 8, 9]  (5 and 1 swapped)
...continues...
```

### 📊 Table 1: Sorting Algorithm Comparison

| Algorithm | Best | Average | Worst | Space | Stable | In-Place |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Bubble Sort** | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes |
| **Selection Sort** | O(n²) | O(n²) | O(n²) | O(1) | No | Yes |
| **Insertion Sort** | O(n) | O(n²) | O(n²) | O(1) | Yes | Yes |
| **Merge Sort** | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes | No |
| **Quick Sort** | O(n log n) | O(n log n) | O(n²) | O(log n) | No | Yes |
| **Heap Sort** | O(n log n) | O(n log n) | O(n log n) | O(1) | No | Yes |

### 📊 Table 2: When to Use Which Algorithm

| Use Case | Best Algorithm | Reason |
| :--- | :--- | :--- |
| **Small dataset (< 50)** | Insertion Sort | Simple, low overhead |
| **Nearly sorted data** | Insertion Sort | O(n) best case |
| **Large dataset, stable** | Merge Sort | Guaranteed O(n log n), stable |
| **Large dataset, fast** | Quick Sort | Average O(n log n), in-place |
| **Guaranteed O(n log n)** | Heap Sort | No worst-case O(n²) |
| **Limited memory** | Heap Sort | O(1) space |
| **Educational purposes** | Bubble Sort | Easy to understand |

## 7. Code Examples

### Complete Searching and Sorting Demo

```cpp
#include <iostream>
using namespace std;

// Linear Search
int linearSearch(int arr[], int n, int key) {
    for (int i = 0; i < n; i++) {
        if (arr[i] == key)
            return i;
    }
    return -1;
}

// Binary Search
int binarySearch(int arr[], int n, int key) {
    int left = 0, right = n - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (arr[mid] == key)
            return mid;
        
        if (arr[mid] < key)
            left = mid + 1;
        else
            right = mid - 1;
    }
    return -1;
}

// Quick Sort
int partition(int arr[], int low, int high) {
    int pivot = arr[high];
    int i = low - 1;
    
    for (int j = low; j < high; j++) {
        if (arr[j] < pivot) {
            i++;
            swap(arr[i], arr[j]);
        }
    }
    swap(arr[i + 1], arr[high]);
    return i + 1;
}

void quickSort(int arr[], int low, int high) {
    if (low < high) {
        int pi = partition(arr, low, high);
        quickSort(arr, low, pi - 1);
        quickSort(arr, pi + 1, high);
    }
}

// Utility function
void printArray(int arr[], int n) {
    for (int i = 0; i < n; i++) {
        cout << arr[i] << " ";
    }
    cout << endl;
}

int main() {
    int arr[] = {64, 34, 25, 12, 22, 11, 90};
    int n = sizeof(arr) / sizeof(arr[0]);
    
    cout << "Original array: ";
    printArray(arr, n);
    
    // Sort using Quick Sort
    quickSort(arr, 0, n - 1);
    cout << "Sorted array: ";
    printArray(arr, n);
    
    // Binary Search
    int key = 25;
    int result = binarySearch(arr, n, key);
    
    if (result != -1) {
        cout << "Element " << key << " found at index " << result << endl;
    } else {
        cout << "Element not found" << endl;
    }
    
    return 0;
}
```

## 8. Applications

### Real-World Applications:

1. **Database Systems:**
   - Indexing and searching records
   - Sorting query results
   - Join operations

2. **Search Engines:**
   - Ranking and sorting search results
   - Autocomplete suggestions
   - Page rank algorithms

3. **Operating Systems:**
   - Process scheduling (priority sorting)
   - File system organization
   - Memory management

4. **E-commerce:**
   - Product sorting (price, rating, popularity)
   - Search functionality
   - Recommendation systems

5. **Social Media:**
   - Feed sorting (chronological, relevance)
   - Friend suggestions
   - Content recommendations

6. **Data Analysis:**
   - Statistical computations (median, percentiles)
   - Data preprocessing
   - Outlier detection

7. **Gaming:**
   - Leaderboard sorting
   - Pathfinding algorithms
   - AI decision making

## 9. Lecturer Notes 💡

### Teaching Tips:

**1. Visual Demonstrations:**
- Use colored cards or blocks for sorting
- Physically demonstrate swaps
- Show binary search by dividing students

**2. Build Intuition:**
- Start with real-world examples
- Relate to everyday sorting tasks
- Use analogies (library, deck of cards)

**3. Common Mistakes:**
- Off-by-one errors in binary search
- Forgetting base case in recursion
- Not considering edge cases

**4. Teaching Progression:**
- Linear search → Binary search
- Bubble sort → Selection → Insertion
- Then advanced: Merge, Quick, Heap

**5. Emphasis Points:**
- Why sorting helps searching (O(n log n) + O(log n) < O(n) for multiple searches)
- Trade-offs: time vs. space, stable vs. fast
- When to use which algorithm

## 10. Exam-Oriented Highlights ⭐

### Most Important Topics for Exams:

1. **Time Complexity Analysis** ⭐⭐⭐
   - Big O notation for all algorithms
   - Best, average, worst cases
   - Very frequently asked

2. **Binary Search** ⭐⭐⭐
   - Algorithm and implementation
   - When it can/cannot be used
   - Common exam question

3. **Quick Sort and Merge Sort** ⭐⭐⭐
   - Divide and conquer approach
   - Recursive implementation
   - Partitioning logic

4. **Sorting Algorithm Comparison** ⭐⭐
   - Stable vs. unstable
   - In-place vs. not
   - Time/space trade-offs

5. **Applications** ⭐⭐
   - Real-world use cases
   - When to use which algorithm

### Expected Question Patterns:

**Theoretical:**
- Explain binary search algorithm
- Compare sorting algorithms
- Define stability in sorting
- Advantages of merge sort over quick sort

**Numerical:**
- Trace binary search steps
- Show bubble sort passes
- Count comparisons/swaps
- Determine time complexity

**Coding:**
- Implement binary search
- Write merge sort
- Modify quick sort for descending order

## 11. Common Problems and Solutions

**Problem 1:** Find first and last position of element in sorted array.

```cpp
int findFirst(int arr[], int n, int key) {
    int left = 0, right = n - 1, result = -1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (arr[mid] == key) {
            result = mid;
            right = mid - 1;  // Continue searching left
        } else if (arr[mid] < key) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    return result;
}
// Time: O(log n)
```

**Problem 2:** Count inversions in array (number of swaps in bubble sort).

```cpp
int countInversions(int arr[], int n) {
    int count = 0;
    for (int i = 0; i < n - 1; i++) {
        for (int j = i + 1; j < n; j++) {
            if (arr[i] > arr[j]) {
                count++;
            }
        }
    }
    return count;
}
// Time: O(n²), can be optimized to O(n log n) using merge sort
```

**Problem 3:** Find kth smallest element (using quick select).

```cpp
int quickSelect(int arr[], int left, int right, int k) {
    if (left == right)
        return arr[left];
    
    int pivotIndex = partition(arr, left, right);
    
    if (k == pivotIndex)
        return arr[k];
    else if (k < pivotIndex)
        return quickSelect(arr, left, pivotIndex - 1, k);
    else
        return quickSelect(arr, pivotIndex + 1, right, k);
}
// Average: O(n), Worst: O(n²)
```

## 12. Key Takeaways

1. ✅ Linear search: O(n), works on any array; Binary search: O(log n), requires sorted array
2. ✅ Simple sorts (bubble, selection, insertion): O(n²), good for small/nearly sorted data
3. ✅ Advanced sorts (merge, quick, heap): O(n log n), efficient for large datasets
4. ✅ Merge sort is stable and guaranteed O(n log n) but needs O(n) space
5. ✅ Quick sort is fastest on average but has O(n²) worst case
6. ✅ Heap sort guarantees O(n log n) with O(1) space
7. ✅ Choice depends on data size, memory constraints, and stability requirements

## 13. Summary

Searching and sorting are fundamental operations in computer science. Linear search works on any array with O(n) complexity, while binary search achieves O(log n) on sorted arrays. Sorting algorithms range from simple O(n²) methods like bubble, selection, and insertion sort (suitable for small datasets) to efficient O(n log n) algorithms like merge sort (stable, requires extra space), quick sort (fast average case, in-place), and heap sort (guaranteed performance, in-place). The choice of algorithm depends on dataset size, memory constraints, stability requirements, and whether data is nearly sorted. Understanding these algorithms and their trade-offs is crucial for efficient data processing.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 12: Queues](../../Module_04_Linear_Data_Structures/Chapter_12_Queues.md) | [🏠 Table of Contents](../../../README.md) | [Next: Chapter 14: Graphs ➡️](Chapter_14_Graphs.md)

</div>
