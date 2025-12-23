# Chapter 15: Trees

## 1. Chapter Objective
To understand tree data structures, their properties, types, traversal methods, and applications in hierarchical data organization.

## 2. Syllabus Coverage
* **Topic:** Trees
* **Module:** 05 (Algorithms and Advanced Structures)

## 3. Conceptual Introduction
A tree is a hierarchical, non-linear data structure consisting of nodes connected by edges, with one node designated as the root and all other nodes organized in parent-child relationships.

* **The Big Picture:** Trees model hierarchical relationships naturally—file systems, organizational charts, family trees, and decision trees all use tree structures.
* **Real-World Analogy:** A family tree shows generations (root = ancestor, branches = descendants), or a file system (root directory containing folders and files).

## 4. Core Theory Explanation

### A. Tree Fundamentals

**Definition:** A tree is a connected acyclic graph with:
- One special node called the **root**
- Every other node connected by exactly one path from root
- No cycles

**Basic Terminology:**

| Term | Definition |
| :--- | :--- |
| **Root** | The topmost node with no parent |
| **Parent** | A node that has children |
| **Child** | A node descended from a parent |
| **Leaf (Terminal)** | A node with no children |
| **Internal Node** | A node with at least one child |
| **Sibling** | Nodes with the same parent |
| **Ancestor** | All nodes on path from root to a node |
| **Descendant** | All nodes in subtrees of a node |
| **Subtree** | A tree formed by a node and its descendants |
| **Degree** | Number of children of a node |
| **Edge** | Connection between two nodes |

### B. Tree Properties

**1. Height of Tree:**
- Length of longest path from root to leaf
- Root at level 0
- Height of empty tree = -1, single node = 0

**2. Depth/Level of Node:**
- Number of edges from root to that node
- Root is at depth/level 0

**3. Height of Node:**
- Length of longest path from that node to a leaf
- Leaf nodes have height 0

**4. Degree of Tree:**
- Maximum degree of any node in the tree

**Tree Formulas:**
```
If tree has n nodes and e edges:
    e = n - 1  (always)

Maximum nodes at level L:
    2^L  (for binary tree)

Maximum nodes in tree of height h:
    2^(h+1) - 1  (for binary tree)

Minimum height for n nodes:
    ⌈log₂(n+1)⌉ - 1
```

### C. Types of Trees

**1. General Tree:**
- No restriction on number of children
- Each node can have any number of children

```
        A
       /│\
      B C D
     /│  │
    E F  G
```

**2. Binary Tree:**
- Each node has at most 2 children (left and right)
- Most common tree type

```
        A
       / \
      B   C
     / \
    D   E
```

**3. Full Binary Tree:**
- Every node has either 0 or 2 children
- No node has exactly 1 child

```
        A
       / \
      B   C
     / \
    D   E
```

**4. Complete Binary Tree:**
- All levels completely filled except possibly the last
- Last level filled from left to right

```
        A
       / \
      B   C
     / \ /
    D  E F
```

**5. Perfect Binary Tree:**
- All internal nodes have 2 children
- All leaves at same level

```
        A
       / \
      B   C
     / \ / \
    D  E F  G
```

**6. Skewed Binary Tree:**
- All nodes have only left children (left-skewed) or only right children (right-skewed)
- Degenerates to linked list

```
Left Skewed:    Right Skewed:
    A               A
   /                 \
  B                   B
 /                     \
C                       C
```

### D. Tree Representations

**Method 1: Array Representation (for Complete Binary Tree)**

```cpp
// For node at index i:
// Left child: 2*i + 1
// Right child: 2*i + 2
// Parent: (i-1)/2

int tree[MAX];

// Example:
//        A(0)
//       /    \
//     B(1)   C(2)
//    /  \    /
//  D(3) E(4) F(5)

// Array: [A, B, C, D, E, F]
```

**Method 2: Linked Representation**

```cpp
struct TreeNode {
    int data;
    TreeNode* left;
    TreeNode* right;
    
    TreeNode(int val) {
        data = val;
        left = right = NULL;
    }
};
```

### E. Tree Traversals

**1. Inorder Traversal (Left-Root-Right)**

```cpp
void inorder(TreeNode* root) {
    if (root == NULL) return;
    
    inorder(root->left);      // Visit left subtree
    cout << root->data << " "; // Visit root
    inorder(root->right);     // Visit right subtree
}

// For BST: gives sorted order
```

**2. Preorder Traversal (Root-Left-Right)**

```cpp
void preorder(TreeNode* root) {
    if (root == NULL) return;
    
    cout << root->data << " "; // Visit root
    preorder(root->left);      // Visit left subtree
    preorder(root->right);     // Visit right subtree
}

// Used to create copy of tree
```

**3. Postorder Traversal (Left-Right-Root)**

```cpp
void postorder(TreeNode* root) {
    if (root == NULL) return;
    
    postorder(root->left);     // Visit left subtree
    postorder(root->right);    // Visit right subtree
    cout << root->data << " "; // Visit root
}

// Used to delete tree
```

**4. Level-Order Traversal (BFS)**

```cpp
void levelOrder(TreeNode* root) {
    if (root == NULL) return;
    
    queue<TreeNode*> q;
    q.push(root);
    
    while (!q.empty()) {
        TreeNode* node = q.front();
        q.pop();
        cout << node->data << " ";
        
        if (node->left) q.push(node->left);
        if (node->right) q.push(node->right);
    }
}
```

**Time Complexity:** All traversals are O(n)
**Space Complexity:** O(h) for recursive (call stack), O(w) for level-order (queue)
where h = height, w = maximum width

### F. Tree Operations

**1. Insert Node:**
```cpp
TreeNode* insertNode(TreeNode* root, int val) {
    if (root == NULL) {
        return new TreeNode(val);
    }
    
    // Insert in level-order fashion
    queue<TreeNode*> q;
    q.push(root);
    
    while (!q.empty()) {
        TreeNode* temp = q.front();
        q.pop();
        
        if (temp->left == NULL) {
            temp->left = new TreeNode(val);
            return root;
        } else {
            q.push(temp->left);
        }
        
        if (temp->right == NULL) {
            temp->right = new TreeNode(val);
            return root;
        } else {
            q.push(temp->right);
        }
    }
    return root;
}
```

**2. Count Nodes:**
```cpp
int countNodes(TreeNode* root) {
    if (root == NULL) return 0;
    return 1 + countNodes(root->left) + countNodes(root->right);
}
// Time: O(n)
```

**3. Find Height:**
```cpp
int height(TreeNode* root) {
    if (root == NULL) return -1;  // Or 0, depending on convention
    
    int leftHeight = height(root->left);
    int rightHeight = height(root->right);
    
    return 1 + max(leftHeight, rightHeight);
}
// Time: O(n)
```

**4. Find Depth:**
```cpp
int findDepth(TreeNode* root, TreeNode* node, int depth = 0) {
    if (root == NULL) return -1;
    if (root == node) return depth;
    
    int leftDepth = findDepth(root->left, node, depth + 1);
    if (leftDepth != -1) return leftDepth;
    
    return findDepth(root->right, node, depth + 1);
}
```

**5. Count Leaves:**
```cpp
int countLeaves(TreeNode* root) {
    if (root == NULL) return 0;
    if (root->left == NULL && root->right == NULL) return 1;
    
    return countLeaves(root->left) + countLeaves(root->right);
}
// Time: O(n)
```

## 5. Definitions & Key Terminology

| Term | Definition |
| :--- | :--- |
| **Tree** | Hierarchical data structure with root and parent-child relationships. |
| **Root** | The topmost node with no parent. |
| **Leaf** | A node with no children (terminal node). |
| **Height** | Length of longest path from root to leaf. |
| **Depth** | Number of edges from root to a specific node. |
| **Degree** | Number of children of a node. |
| **Binary Tree** | Tree where each node has at most 2 children. |
| **Traversal** | Process of visiting all nodes in a specific order. |

## 6. Visual Learning 🎨

### 📊 Diagram 1: Binary Tree Structure

```
                    1 (Root)
                   / \
                  /   \
                 2     3
                / \   / \
               4   5 6   7 (Leaves)
              /
             8

Terminology:
- Root: 1
- Internal nodes: 1, 2, 3, 4
- Leaf nodes: 5, 6, 7, 8
- Height: 3
- Node 4's children: 8
- Siblings: (2,3), (4,5), (6,7)
```

### 📊 Diagram 2: Tree Traversals

```
Tree:
        1
       / \
      2   3
     / \
    4   5

Inorder (LRo):   4 2 5 1 3
Preorder (RoLR): 1 2 4 5 3
Postorder (LRRo): 4 5 2 3 1
Level-order:     1 2 3 4 5
```

### 📊 Diagram 3: Types of Binary Trees

```
Full Binary Tree:       Complete Binary Tree:
        A                       A
       / \                     / \
      B   C                   B   C
     / \                     / \ /
    D   E                   D  E F

Perfect Binary Tree:    Skewed Tree:
        A                   A
       / \                   \
      B   C                   B
     / \ / \                   \
    D  E F  G                   C
```

### 📊 Table 1: Tree Types Comparison

| Type | Property | Example Use |
| :--- | :--- | :--- |
| **Binary Tree** | ≤2 children per node | Expression trees |
| **Full Binary Tree** | 0 or 2 children | Decision trees |
| **Complete Binary Tree** | All levels full except last | Heap implementation |
| **Perfect Binary Tree** | All leaves at same level | Tournament trees |
| **BST** | Left < Root < Right | Searching, sorting |

### 📊 Table 2: Traversal Methods

| Traversal | Order | Use Case |
| :--- | :--- | :--- |
| **Inorder** | Left-Root-Right | Get sorted order from BST |
| **Preorder** | Root-Left-Right | Create copy of tree, prefix notation |
| **Postorder** | Left-Right-Root | Delete tree, postfix notation |
| **Level-order** | Level by level | BFS, level-wise operations |

## 7. Code Examples

### Complete Binary Tree Implementation

```cpp
#include <iostream>
#include <queue>
using namespace std;

struct TreeNode {
    int data;
    TreeNode *left, *right;
    
    TreeNode(int val) {
        data = val;
        left = right = NULL;
    }
};

class BinaryTree {
private:
    TreeNode* root;
    
    void inorderUtil(TreeNode* node) {
        if (node == NULL) return;
        inorderUtil(node->left);
        cout << node->data << " ";
        inorderUtil(node->right);
    }
    
    void preorderUtil(TreeNode* node) {
        if (node == NULL) return;
        cout << node->data << " ";
        preorderUtil(node->left);
        preorderUtil(node->right);
    }
    
    void postorderUtil(TreeNode* node) {
        if (node == NULL) return;
        postorderUtil(node->left);
        postorderUtil(node->right);
        cout << node->data << " ";
    }
    
    int heightUtil(TreeNode* node) {
        if (node == NULL) return -1;
        return 1 + max(heightUtil(node->left), heightUtil(node->right));
    }
    
public:
    BinaryTree() {
        root = NULL;
    }
    
    void insert(int val) {
        TreeNode* newNode = new TreeNode(val);
        
        if (root == NULL) {
            root = newNode;
            return;
        }
        
        queue<TreeNode*> q;
        q.push(root);
        
        while (!q.empty()) {
            TreeNode* temp = q.front();
            q.pop();
            
            if (temp->left == NULL) {
                temp->left = newNode;
                return;
            } else {
                q.push(temp->left);
            }
            
            if (temp->right == NULL) {
                temp->right = newNode;
                return;
            } else {
                q.push(temp->right);
            }
        }
    }
    
    void inorder() {
        cout << "Inorder: ";
        inorderUtil(root);
        cout << endl;
    }
    
    void preorder() {
        cout << "Preorder: ";
        preorderUtil(root);
        cout << endl;
    }
    
    void postorder() {
        cout << "Postorder: ";
        postorderUtil(root);
        cout << endl;
    }
    
    void levelOrder() {
        if (root == NULL) return;
        
        cout << "Level-order: ";
        queue<TreeNode*> q;
        q.push(root);
        
        while (!q.empty()) {
            TreeNode* node = q.front();
            q.pop();
            cout << node->data << " ";
            
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
        cout << endl;
    }
    
    int height() {
        return heightUtil(root);
    }
};

int main() {
    BinaryTree tree;
    
    tree.insert(1);
    tree.insert(2);
    tree.insert(3);
    tree.insert(4);
    tree.insert(5);
    
    tree.inorder();      // 4 2 5 1 3
    tree.preorder();     // 1 2 4 5 3
    tree.postorder();    // 4 5 2 3 1
    tree.levelOrder();   // 1 2 3 4 5
    
    cout << "Height: " << tree.height() << endl;  // 2
    
    return 0;
}
```

## 8. Applications

### Real-World Applications of Trees:

1. **File Systems:**
   - Directory structure (root directory, subdirectories, files)
   - Hierarchical organization

2. **Database Indexing:**
   - B-trees and B+ trees for efficient data retrieval
   - Index structures

3. **Compilers:**
   - Abstract Syntax Trees (AST)
   - Parse trees for code analysis

4. **Artificial Intelligence:**
   - Decision trees for classification
   - Game trees (chess, tic-tac-toe)
   - Minimax algorithm

5. **HTML/XML Parsing:**
   - DOM (Document Object Model) tree
   - XML document structure

6. **Expression Evaluation:**
   - Expression trees for arithmetic expressions
   - Operator precedence

7. **Organization Charts:**
   - Company hierarchy
   - Reporting structure

## 9. Lecturer Notes 💡

### Teaching Tips:

**1. Start Visual:**
- Draw family tree analogy
- Use physical examples (organizational chart)
- Show root, branches, leaves clearly

**2. Build Intuition:**
- Recursive nature of trees
- Each subtree is also a tree
- Base case: empty tree or leaf

**3. Common Mistakes:**
- Confusing height and depth
- Off-by-one errors in height calculation
- Forgetting NULL checks in recursion

**4. Teaching Progression:**
- Basic terminology first
- Simple tree operations
- Traversals with examples
- Applications and advanced concepts

**5. Practice Exercises:**
- Draw trees from descriptions
- Trace traversals on paper
- Calculate height and depth
- Convert between representations

## 10. Exam-Oriented Highlights ⭐

### Most Important Topics for Exams:

1. **Tree Terminology** ⭐⭐⭐
   - Root, leaf, height, depth, degree
   - Very frequently asked definitions

2. **Tree Traversals** ⭐⭐⭐
   - Inorder, preorder, postorder, level-order
   - Most common coding questions

3. **Types of Trees** ⭐⭐⭐
   - Binary, full, complete, perfect
   - Differences and properties

4. **Tree Properties and Formulas** ⭐⭐
   - Height, number of nodes, leaves
   - Mathematical relationships

5. **Applications** ⭐⭐
   - Real-world uses
   - When to use trees

### Expected Question Patterns:

**Theoretical:**
- Define tree and its types
- Explain traversal methods
- Difference between height and depth
- Properties of binary trees

**Numerical:**
- Trace traversals on given tree
- Calculate height, depth, nodes
- Draw tree from traversal
- Find leaves and internal nodes

**Coding:**
- Implement tree traversals
- Calculate height/depth
- Count nodes/leaves
- Insert nodes

## 11. Common Problems and Solutions

**Problem 1:** Check if two trees are identical.

```cpp
bool isIdentical(TreeNode* t1, TreeNode* t2) {
    if (t1 == NULL && t2 == NULL)
        return true;
    
    if (t1 == NULL || t2 == NULL)
        return false;
    
    return (t1->data == t2->data) &&
           isIdentical(t1->left, t2->left) &&
           isIdentical(t1->right, t2->right);
}
// Time: O(n)
```

**Problem 2:** Find diameter (longest path between any two nodes).

```cpp
int diameterUtil(TreeNode* root, int& diameter) {
    if (root == NULL) return 0;
    
    int leftHeight = diameterUtil(root->left, diameter);
    int rightHeight = diameterUtil(root->right, diameter);
    
    diameter = max(diameter, leftHeight + rightHeight);
    
    return 1 + max(leftHeight, rightHeight);
}

int diameter(TreeNode* root) {
    int d = 0;
    diameterUtil(root, d);
    return d;
}
```

**Problem 3:** Check if tree is balanced (heights differ by ≤1).

```cpp
int checkBalance(TreeNode* root, bool& balanced) {
    if (root == NULL) return 0;
    
    int leftHeight = checkBalance(root->left, balanced);
    int rightHeight = checkBalance(root->right, balanced);
    
    if (abs(leftHeight - rightHeight) > 1)
        balanced = false;
    
    return 1 + max(leftHeight, rightHeight);
}

bool isBalanced(TreeNode* root) {
    bool balanced = true;
    checkBalance(root, balanced);
    return balanced;
}
```

## 12. Key Takeaways

1. ✅ Trees are hierarchical structures with root and parent-child relationships
2. ✅ Binary trees have at most 2 children per node
3. ✅ Four main traversals: inorder, preorder, postorder, level-order
4. ✅ Height = longest path from root to leaf; all traversals are O(n)
5. ✅ Complete binary trees can be efficiently stored in arrays
6. ✅ Trees model hierarchical data: file systems, organizations, XML/HTML
7. ✅ Understanding recursion is key to working with trees

## 13. Summary

Trees are hierarchical, non-linear data structures consisting of nodes connected by edges, with one root node and parent-child relationships throughout. Binary trees, where each node has at most two children, are the most common type and can be full, complete, or perfect based on their structure. Four fundamental traversal methods—inorder (left-root-right), preorder (root-left-right), postorder (left-right-root), and level-order (breadth-first)—allow systematic node visitation, each with O(n) time complexity. Trees excel at modeling hierarchical relationships and are essential in file systems, databases, compilers, and decision-making systems. Understanding tree properties, operations, and traversals is fundamental to advanced data structures.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 14: Graphs](Chapter_14_Graphs.md) | [🏠 Table of Contents](../../../README.md) | [Next: Chapter 16: Binary Trees and Applications ➡️](Chapter_16_Binary_Trees.md)

</div>
