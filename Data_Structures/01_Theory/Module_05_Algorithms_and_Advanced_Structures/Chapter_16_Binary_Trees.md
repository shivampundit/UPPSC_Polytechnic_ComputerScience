# Chapter 16: Binary Trees and Applications

## 1. Chapter Objective
To understand Binary Search Trees (BST), their properties, operations, and applications in efficient searching and data organization.

## 2. Syllabus Coverage
* **Topic:** Binary Trees and Applications
* **Module:** 05 (Algorithms and Advanced Structures)

## 3. Conceptual Introduction
A Binary Search Tree (BST) is a special binary tree where for each node, all values in the left subtree are smaller and all values in the right subtree are larger, enabling efficient searching.

* **The Big Picture:** BSTs combine the efficiency of binary search with the flexibility of linked structures, providing O(log n) average-case operations.
* **Real-World Analogy:** A library organized by call numbers—go left for smaller numbers, right for larger ones. Finding a book becomes much faster than linear search.

## 4. Core Theory Explanation

### A. Binary Search Tree (BST) Properties

**BST Property:** For every node N:
- All values in N's left subtree < N's value
- All values in N's right subtree > N's value
- Both left and right subtrees are also BSTs

```
Valid BST:          Invalid BST:
      8                  8
     / \                / \
    3   10             3   10
   / \    \           / \    \
  1   6   14         1   12   14  ← 12 should be right of 8
     / \                / \
    4   7              4   7
```

**Key Insight:** Inorder traversal of BST gives sorted sequence!

### B. BST Operations

**1. Search Operation**

```cpp
TreeNode* search(TreeNode* root, int key) {
    // Base cases: root is null or key found
    if (root == NULL || root->data == key) {
        return root;
    }
    
    // Key is smaller, search left subtree
    if (key < root->data) {
        return search(root->left, key);
    }
    
    // Key is larger, search right subtree
    return search(root->right, key);
}

// Iterative version
TreeNode* searchIterative(TreeNode* root, int key) {
    while (root != NULL && root->data != key) {
        if (key < root->data) {
            root = root->left;
        } else {
            root = root->right;
        }
    }
    return root;
}
```

**Time Complexity:**
- Best/Average: O(log n) - balanced tree
- Worst: O(n) - skewed tree (like linked list)

**Space Complexity:**
- Recursive: O(h) - call stack
- Iterative: O(1)

**2. Insertion Operation**

```cpp
TreeNode* insert(TreeNode* root, int key) {
    // If tree empty, return new node
    if (root == NULL) {
        return new TreeNode(key);
    }
    
    // Otherwise, recur down the tree
    if (key < root->data) {
        root->left = insert(root->left, key);
    } else if (key > root->data) {
        root->right = insert(root->right, key);
    }
    // Duplicate keys not allowed, return unchanged
    
    return root;
}

// Iterative version
TreeNode* insertIterative(TreeNode* root, int key) {
    TreeNode* newNode = new TreeNode(key);
    
    if (root == NULL) {
        return newNode;
    }
    
    TreeNode* current = root;
    TreeNode* parent = NULL;
    
    while (current != NULL) {
        parent = current;
        if (key < current->data) {
            current = current->left;
        } else {
            current = current->right;
        }
    }
    
    if (key < parent->data) {
        parent->left = newNode;
    } else {
        parent->right = newNode;
    }
    
    return root;
}
```

**Time Complexity:** O(h) where h is height
**Space Complexity:** Recursive O(h), Iterative O(1)

**3. Deletion Operation**

Deletion has three cases:

**Case 1: Node is a Leaf**
- Simply remove it

**Case 2: Node has One Child**
- Replace node with its child

**Case 3: Node has Two Children**
- Find inorder successor (smallest in right subtree)
- Replace node's value with successor's value
- Delete successor

```cpp
TreeNode* findMin(TreeNode* node) {
    while (node->left != NULL) {
        node = node->left;
    }
    return node;
}

TreeNode* deleteNode(TreeNode* root, int key) {
    if (root == NULL) {
        return root;
    }
    
    // Find the node to delete
    if (key < root->data) {
        root->left = deleteNode(root->left, key);
    } else if (key > root->data) {
        root->right = deleteNode(root->right, key);
    } else {
        // Node found, perform deletion
        
        // Case 1 & 2: Node with 0 or 1 child
        if (root->left == NULL) {
            TreeNode* temp = root->right;
            delete root;
            return temp;
        } else if (root->right == NULL) {
            TreeNode* temp = root->left;
            delete root;
            return temp;
        }
        
        // Case 3: Node with 2 children
        // Get inorder successor (smallest in right subtree)
        TreeNode* temp = findMin(root->right);
        
        // Copy successor's value to this node
        root->data = temp->data;
        
        // Delete the successor
        root->right = deleteNode(root->right, temp->data);
    }
    
    return root;
}
```

**Time Complexity:** O(h)
**Space Complexity:** O(h) - recursion

### C. BST Validation

**Check if Binary Tree is BST:**

```cpp
bool isBSTUtil(TreeNode* node, int min, int max) {
    // Empty tree is BST
    if (node == NULL) {
        return true;
    }
    
    // Check BST property
    if (node->data <= min || node->data >= max) {
        return false;
    }
    
    // Check recursively for left and right subtrees
    return isBSTUtil(node->left, min, node->data) &&
           isBSTUtil(node->right, node->data, max);
}

bool isBST(TreeNode* root) {
    return isBSTUtil(root, INT_MIN, INT_MAX);
}
```

**Using Inorder Traversal:**
```cpp
bool isBSTInorder(TreeNode* root) {
    vector<int> inorder;
    inorderTraversal(root, inorder);
    
    // Check if inorder is sorted
    for (int i = 1; i < inorder.size(); i++) {
        if (inorder[i] <= inorder[i-1]) {
            return false;
        }
    }
    return true;
}
```

### D. Advanced BST Operations

**1. Find Minimum and Maximum:**

```cpp
TreeNode* findMin(TreeNode* root) {
    if (root == NULL) return NULL;
    
    while (root->left != NULL) {
        root = root->left;
    }
    return root;
}

TreeNode* findMax(TreeNode* root) {
    if (root == NULL) return NULL;
    
    while (root->right != NULL) {
        root = root->right;
    }
    return root;
}
```

**2. Find Inorder Successor:**

```cpp
TreeNode* inorderSuccessor(TreeNode* root, TreeNode* node) {
    // If right subtree exists, successor is leftmost in right subtree
    if (node->right != NULL) {
        return findMin(node->right);
    }
    
    // Otherwise, successor is ancestor
    TreeNode* successor = NULL;
    while (root != NULL) {
        if (node->data < root->data) {
            successor = root;
            root = root->left;
        } else if (node->data > root->data) {
            root = root->right;
        } else {
            break;
        }
    }
    return successor;
}
```

**3. Find Kth Smallest Element:**

```cpp
void kthSmallestUtil(TreeNode* root, int k, int& count, int& result) {
    if (root == NULL || count >= k) return;
    
    // Inorder traversal
    kthSmallestUtil(root->left, k, count, result);
    
    count++;
    if (count == k) {
        result = root->data;
        return;
    }
    
    kthSmallestUtil(root->right, k, count, result);
}

int kthSmallest(TreeNode* root, int k) {
    int count = 0, result = -1;
    kthSmallestUtil(root, k, count, result);
    return result;
}
```

### E. Balanced BST - AVL Trees (Brief Introduction)

**Problem with BST:** Can become skewed (O(n) operations)

**Solution: Self-Balancing Trees**
- AVL Trees
- Red-Black Trees
- B-Trees

**AVL Tree Property:**
- Height difference between left and right subtrees ≤ 1 for all nodes
- Maintains O(log n) operations through rotations

```
Imbalanced BST:     Balanced AVL:
    1                   2
     \                 / \
      2               1   3
       \
        3

Operations:
BST: O(n) worst     AVL: O(log n) guaranteed
```

## 5. Definitions & Key Terminology

| Term | Definition |
| :--- | :--- |
| **BST** | Binary tree where left < root < right for all nodes. |
| **Inorder Successor** | Next larger element in BST (next in inorder traversal). |
| **Inorder Predecessor** | Previous smaller element in BST. |
| **Balanced Tree** | Tree where heights of left and right subtrees differ by at most 1. |
| **AVL Tree** | Self-balancing BST maintaining balance through rotations. |
| **Skewed Tree** | Degenerate tree resembling linked list (worst case for BST). |
| **Height-Balanced** | Difference in heights of left and right subtrees ≤ 1. |

## 6. Visual Learning 🎨

### 📊 Diagram 1: BST Operations

```
Initial BST:        After Insert(7):    After Delete(8):
      8                   8                   9
     / \                 / \                 / \
    3   10              3   10              3   10
   / \    \            / \    \            / \    \
  1   6   14          1   6   14          1   6   14
     / \                 / \                 / \
    4   7               4   7               4   7

Search(6):          Find Min:           Find Max:
Follow: 8→3→6       Follow: 8→3→1       Follow: 8→10→14
Found at depth 2    Minimum = 1         Maximum = 14
```

### 📊 Diagram 2: BST Deletion Cases

```
Case 1 - Leaf Node:
Delete 4:
    8               8
   / \             / \
  3   10    →     3   10
 / \              /
1   4            1

Case 2 - One Child:
Delete 10:
    8               8
   / \             / \
  3   10    →     3   14
     /  \
    12  14

Case 3 - Two Children:
Delete 8:
    8               9        (Replace 8 with
   / \             / \        inorder successor)
  3   10    →     3   10
     /  \            /  \
    9   14          12  14
```

### 📊 Table 1: BST vs General Binary Tree

| Feature | General Binary Tree | Binary Search Tree |
| :--- | :--- | :--- |
| **Property** | None | Left < Root < Right |
| **Search** | O(n) | O(log n) average, O(n) worst |
| **Insert** | O(1) at known position | O(log n) average |
| **Delete** | O(1) if node known | O(log n) average |
| **Inorder** | Any order | Sorted order |
| **Use Case** | Hierarchies | Searching, sorting |

### 📊 Table 2: BST Time Complexity

| Operation | Average Case | Worst Case (Skewed) | Best Case |
| :--- | :--- | :--- | :--- |
| **Search** | O(log n) | O(n) | O(1) |
| **Insert** | O(log n) | O(n) | O(1) |
| **Delete** | O(log n) | O(n) | O(1) |
| **Find Min/Max** | O(log n) | O(n) | O(1) |
| **Inorder Traversal** | O(n) | O(n) | O(n) |

## 7. Code Examples

### Complete BST Implementation

```cpp
#include <iostream>
using namespace std;

struct TreeNode {
    int data;
    TreeNode *left, *right;
    
    TreeNode(int val) {
        data = val;
        left = right = NULL;
    }
};

class BST {
private:
    TreeNode* root;
    
    TreeNode* insertUtil(TreeNode* node, int key) {
        if (node == NULL) {
            return new TreeNode(key);
        }
        
        if (key < node->data) {
            node->left = insertUtil(node->left, key);
        } else if (key > node->data) {
            node->right = insertUtil(node->right, key);
        }
        
        return node;
    }
    
    TreeNode* findMin(TreeNode* node) {
        while (node->left != NULL) {
            node = node->left;
        }
        return node;
    }
    
    TreeNode* deleteUtil(TreeNode* node, int key) {
        if (node == NULL) return node;
        
        if (key < node->data) {
            node->left = deleteUtil(node->left, key);
        } else if (key > node->data) {
            node->right = deleteUtil(node->right, key);
        } else {
            // Node found
            if (node->left == NULL) {
                TreeNode* temp = node->right;
                delete node;
                return temp;
            } else if (node->right == NULL) {
                TreeNode* temp = node->left;
                delete node;
                return temp;
            }
            
            // Two children
            TreeNode* temp = findMin(node->right);
            node->data = temp->data;
            node->right = deleteUtil(node->right, temp->data);
        }
        return node;
    }
    
    void inorderUtil(TreeNode* node) {
        if (node == NULL) return;
        inorderUtil(node->left);
        cout << node->data << " ";
        inorderUtil(node->right);
    }
    
public:
    BST() {
        root = NULL;
    }
    
    void insert(int key) {
        root = insertUtil(root, key);
    }
    
    void remove(int key) {
        root = deleteUtil(root, key);
    }
    
    bool search(int key) {
        TreeNode* current = root;
        while (current != NULL) {
            if (key == current->data) return true;
            if (key < current->data) current = current->left;
            else current = current->right;
        }
        return false;
    }
    
    void inorder() {
        cout << "Inorder: ";
        inorderUtil(root);
        cout << endl;
    }
};

int main() {
    BST tree;
    
    tree.insert(50);
    tree.insert(30);
    tree.insert(70);
    tree.insert(20);
    tree.insert(40);
    tree.insert(60);
    tree.insert(80);
    
    tree.inorder();  // 20 30 40 50 60 70 80
    
    cout << "Search 40: " << (tree.search(40) ? "Found" : "Not found") << endl;
    
    tree.remove(50);
    tree.inorder();  // 20 30 40 60 70 80
    
    return 0;
}
```

## 8. Applications

### Real-World Applications of BST:

1. **Database Indexing:**
   - Fast record lookup
   - Range queries
   - Database engines use B-trees (variant of BST)

2. **File Systems:**
   - Directory organization
   - Fast file lookup

3. **Autocomplete Systems:**
   - Search suggestions
   - Dictionary implementations
   - Spell checkers

4. **Priority Queues:**
   - Task scheduling
   - Event management

5. **Symbol Tables in Compilers:**
   - Variable name lookup
   - Scope management

6. **Network Routing:**
   - IP address lookup
   - Routing table organization

7. **Game Development:**
   - Scene graphs
   - Collision detection

## 9. Lecturer Notes 💡

### Teaching Tips:

**1. Visual Demonstration:**
- Always draw BST during insertion/deletion
- Show BST property at each step
- Use colors to highlight paths

**2. Build Understanding:**
- Start with simple search in array
- Show how BST improves search
- Explain why it's called "binary search" tree

**3. Common Mistakes:**
- Forgetting BST property during insertion
- Incorrect deletion of node with two children
- Not handling NULL cases

**4. Emphasis:**
- Inorder gives sorted output
- Average vs. worst case scenarios
- Importance of balanced trees

**5. Practice Problems:**
- Convert sorted array to BST
- Find kth smallest/largest
- Validate BST
- Find lowest common ancestor

## 10. Exam-Oriented Highlights ⭐

### Most Important Topics for Exams:

1. **BST Property and Validation** ⭐⭐⭐
   - Left < Root < Right
   - Check if tree is BST
   - Very frequently asked

2. **BST Operations** ⭐⭐⭐
   - Search, Insert, Delete
   - Implementation and complexity
   - Most common coding questions

3. **Inorder Traversal** ⭐⭐⭐
   - Gives sorted sequence
   - Used in many problems
   - Essential concept

4. **Deletion Cases** ⭐⭐
   - Leaf, one child, two children
   - Detailed explanation expected

5. **Time Complexity** ⭐⭐
   - Average: O(log n)
   - Worst: O(n) for skewed
   - Balanced vs. unbalanced

### Expected Question Patterns:

**Theoretical:**
- Define BST and its properties
- Explain deletion algorithm
- Advantages over binary tree
- Why inorder gives sorted order

**Numerical:**
- Construct BST from sequence
- Delete specific nodes
- Find inorder successor
- Trace search operation

**Coding:**
- Implement BST operations
- Validate BST
- Find kth smallest element
- Convert sorted array to BST

## 11. Common Problems and Solutions

**Problem 1:** Convert sorted array to balanced BST.

```cpp
TreeNode* sortedArrayToBST(int arr[], int start, int end) {
    if (start > end) return NULL;
    
    int mid = start + (end - start) / 2;
    TreeNode* root = new TreeNode(arr[mid]);
    
    root->left = sortedArrayToBST(arr, start, mid - 1);
    root->right = sortedArrayToBST(arr, mid + 1, end);
    
    return root;
}
// Time: O(n), Space: O(log n)
```

**Problem 2:** Find lowest common ancestor (LCA) in BST.

```cpp
TreeNode* LCA(TreeNode* root, int n1, int n2) {
    if (root == NULL) return NULL;
    
    // If both smaller, LCA in left subtree
    if (n1 < root->data && n2 < root->data) {
        return LCA(root->left, n1, n2);
    }
    
    // If both larger, LCA in right subtree
    if (n1 > root->data && n2 > root->data) {
        return LCA(root->right, n1, n2);
    }
    
    // Otherwise, current node is LCA
    return root;
}
// Time: O(h)
```

**Problem 3:** Find pair with given sum in BST.

```cpp
bool findPair(TreeNode* root, int sum) {
    vector<int> inorder;
    getInorder(root, inorder);
    
    // Two-pointer approach on sorted array
    int left = 0, right = inorder.size() - 1;
    
    while (left < right) {
        int currentSum = inorder[left] + inorder[right];
        
        if (currentSum == sum) {
            return true;
        } else if (currentSum < sum) {
            left++;
        } else {
            right--;
        }
    }
    return false;
}
// Time: O(n), Space: O(n)
```

## 12. Key Takeaways

1. ✅ BST maintains left < root < right property for all nodes
2. ✅ Inorder traversal of BST gives sorted sequence
3. ✅ Average case: O(log n) for search, insert, delete
4. ✅ Worst case: O(n) when tree becomes skewed (like linked list)
5. ✅ Deletion has three cases: leaf, one child, two children
6. ✅ Self-balancing variants (AVL, Red-Black) guarantee O(log n)
7. ✅ Essential for databases, file systems, and searching applications

## 13. Summary

Binary Search Trees are specialized binary trees that maintain the property that all left descendants are smaller and all right descendants are larger than each node. This ordering enables efficient O(log n) average-case operations for searching, insertion, and deletion, though worst-case performance degrades to O(n) for skewed trees. A key property is that inorder traversal produces a sorted sequence. BST operations include finding minimum/maximum, inorder successor/predecessor, and validating BST properties. Self-balancing variants like AVL trees maintain guaranteed O(log n) performance. BSTs are fundamental to database indexing, file systems, compilers, and many searching applications, making them essential data structures in computer science.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 15: Trees](Chapter_15_Trees.md) | [🏠 Table of Contents](../../../README.md) | [Next: Chapter 17: Hashing and B+ Trees ➡️](Chapter_17_Hashing_and_B_Plus_Trees.md)

</div>
