# Chapter 17: Hashing and B+ Trees

## 1. Chapter Objective
To understand hashing techniques for constant-time data access and B+ trees for efficient database indexing and range queries.

## 2. Syllabus Coverage
* **Topic:** Hashing and B+ Trees
* **Module:** 05 (Algorithms and Advanced Structures)

## 3. Conceptual Introduction
Hashing provides O(1) average-case access to data by computing an index from keys, while B+ trees offer balanced, disk-friendly structures for databases with efficient range queries.

* **The Big Picture:** Hashing powers hash tables (dictionaries, sets) used everywhere from password storage to caching. B+ trees are the backbone of modern databases.
* **Real-World Analogy:** Hashing is like a phone book where you instantly jump to a name's location. B+ trees are like an organized filing cabinet with multiple drawers and folders.

## 4. Core Theory Explanation

### A. Hashing Fundamentals

**Definition:** Hashing is a technique to map data of arbitrary size to fixed-size values (hash codes) used as indices into an array (hash table).

**Components:**
1. **Hash Function:** Converts key to index
2. **Hash Table:** Array storing key-value pairs
3. **Collision Resolution:** Handles multiple keys mapping to same index

**Hash Function Properties:**
- **Deterministic:** Same key always produces same hash
- **Uniform Distribution:** Minimizes collisions
- **Fast Computation:** O(1) time
- **Minimize Collisions:** Reduce keys mapping to same index

### B. Hash Functions

**1. Division Method:**
```cpp
int hashFunction(int key, int tableSize) {
    return key % tableSize;
}
// Best when tableSize is prime
```

**2. Multiplication Method:**
```cpp
int hashFunction(int key, int tableSize) {
    const double A = 0.6180339887; // (√5 - 1) / 2
    double temp = key * A;
    temp = temp - floor(temp);
    return (int)(tableSize * temp);
}
```

**3. String Hashing:**
```cpp
int hashString(string key, int tableSize) {
    int hash = 0;
    for (char c : key) {
        hash = (hash * 31 + c) % tableSize;
    }
    return hash;
}
```

### C. Collision Resolution

**Method 1: Chaining (Closed Addressing)**

Each hash table slot contains a linked list of all elements that hash to that index.

```cpp
class HashTable {
private:
    static const int TABLE_SIZE = 10;
    list<pair<int, int>> table[TABLE_SIZE];  // list of (key, value) pairs
    
    int hashFunction(int key) {
        return key % TABLE_SIZE;
    }
    
public:
    void insert(int key, int value) {
        int index = hashFunction(key);
        
        // Check if key exists, update value
        for (auto& pair : table[index]) {
            if (pair.first == key) {
                pair.second = value;
                return;
            }
        }
        
        // Key not found, insert new pair
        table[index].push_back({key, value});
    }
    
    int search(int key) {
        int index = hashFunction(key);
        
        for (auto& pair : table[index]) {
            if (pair.first == key) {
                return pair.second;
            }
        }
        
        return -1;  // Not found
    }
    
    void remove(int key) {
        int index = hashFunction(key);
        
        table[index].remove_if([key](const pair<int, int>& p) {
            return p.first == key;
        });
    }
};
```

**Advantages:**
- Simple implementation
- Never fills up (limited only by memory)
- Less sensitive to hash function

**Disadvantages:**
- Extra memory for pointers
- Cache performance suffers
- Worst case O(n) if all keys hash to same index

**Method 2: Open Addressing**

All elements stored in hash table itself. When collision occurs, probe for next empty slot.

**Linear Probing:**
```cpp
class HashTableLinear {
private:
    static const int TABLE_SIZE = 10;
    int table[TABLE_SIZE];
    bool occupied[TABLE_SIZE];
    
    int hashFunction(int key) {
        return key % TABLE_SIZE;
    }
    
public:
    HashTableLinear() {
        for (int i = 0; i < TABLE_SIZE; i++) {
            occupied[i] = false;
        }
    }
    
    void insert(int key) {
        int index = hashFunction(key);
        int i = 0;
        
        // Linear probing: try index, index+1, index+2, ...
        while (occupied[(index + i) % TABLE_SIZE]) {
            if (table[(index + i) % TABLE_SIZE] == key) {
                return;  // Already exists
            }
            i++;
            if (i == TABLE_SIZE) {
                cout << "Table full!" << endl;
                return;
            }
        }
        
        table[(index + i) % TABLE_SIZE] = key;
        occupied[(index + i) % TABLE_SIZE] = true;
    }
    
    bool search(int key) {
        int index = hashFunction(key);
        int i = 0;
        
        while (occupied[(index + i) % TABLE_SIZE]) {
            if (table[(index + i) % TABLE_SIZE] == key) {
                return true;
            }
            i++;
            if (i == TABLE_SIZE) break;
        }
        
        return false;
    }
};
```

**Quadratic Probing:**
- Try index, index+1², index+2², index+3², ...
- Reduces clustering

**Double Hashing:**
- Use second hash function for probe step
- `h(k, i) = (h1(k) + i * h2(k)) % TABLE_SIZE`

### D. Load Factor and Performance

**Load Factor (α):**
```
α = n / m
where n = number of elements
      m = table size
```

**Performance:**
- **Chaining:**
  - Average search: O(1 + α)
  - Keep α < 1 for good performance
  
- **Open Addressing:**
  - Average search: O(1 / (1 - α))
  - Keep α < 0.7 for good performance

**Rehashing:**
When load factor exceeds threshold, create larger table and rehash all elements.

```cpp
void rehash() {
    int oldSize = TABLE_SIZE;
    int newSize = TABLE_SIZE * 2;
    
    // Create new table
    list<pair<int, int>>* newTable = new list<pair<int, int>>[newSize];
    
    // Rehash all elements
    for (int i = 0; i < oldSize; i++) {
        for (auto& pair : table[i]) {
            int newIndex = pair.first % newSize;
            newTable[newIndex].push_back(pair);
        }
    }
    
    delete[] table;
    table = newTable;
    TABLE_SIZE = newSize;
}
```

## 5. B+ Trees

### A. B+ Tree Fundamentals

**Definition:** A B+ tree is a self-balancing tree data structure optimized for disk-based storage with all data stored in leaf nodes.

**Properties:**
1. All leaves at same level
2. Internal nodes contain only keys (no data)
3. Leaf nodes contain keys and data
4. Leaf nodes linked (for range queries)
5. Each node has at most m children (order m)
6. Each node (except root) has at least ⌈m/2⌉ children

**Why B+ Trees?**
- **Disk-Friendly:** Minimize disk I/O operations
- **Range Queries:** Linked leaves enable efficient range scans
- **Balanced:** All operations O(log n)
- **High Fanout:** Shallow trees reduce disk accesses

### B. B+ Tree Structure

```
Example B+ Tree (order 3):

Internal Nodes:        [20, 50]
                      /    |    \
                    /      |      \
         [10]      [30, 40]      [60, 70]
         /  \      /   |   \      /   |   \
Leaf:  [5,10]→[20,25]→[30,35,40]→[50,55]→[60,65]→[70,75]
                          ↑
                    Linked for range queries
```

**Node Structure:**
```cpp
const int ORDER = 3;

struct BPlusNode {
    bool isLeaf;
    int keys[ORDER];
    int numKeys;
    
    // For internal nodes
    BPlusNode* children[ORDER + 1];
    
    // For leaf nodes
    int values[ORDER];
    BPlusNode* next;  // Link to next leaf
    
    BPlusNode(bool leaf) {
        isLeaf = leaf;
        numKeys = 0;
        next = NULL;
        for (int i = 0; i <= ORDER; i++) {
            children[i] = NULL;
        }
    }
};
```

### C. B+ Tree Operations

**1. Search:**
```cpp
int search(BPlusNode* root, int key) {
    BPlusNode* current = root;
    
    // Traverse to leaf
    while (!current->isLeaf) {
        int i = 0;
        while (i < current->numKeys && key >= current->keys[i]) {
            i++;
        }
        current = current->children[i];
    }
    
    // Search in leaf node
    for (int i = 0; i < current->numKeys; i++) {
        if (current->keys[i] == key) {
            return current->values[i];
        }
    }
    
    return -1;  // Not found
}
```

**Time Complexity:** O(log n)

**2. Range Query:**
```cpp
void rangeQuery(BPlusNode* root, int start, int end) {
    BPlusNode* leaf = findLeaf(root, start);
    
    // Traverse linked leaves
    while (leaf != NULL) {
        for (int i = 0; i < leaf->numKeys; i++) {
            if (leaf->keys[i] >= start && leaf->keys[i] <= end) {
                cout << leaf->keys[i] << " ";
            }
            if (leaf->keys[i] > end) return;
        }
        leaf = leaf->next;
    }
}
```

**3. Insert and Delete:**
- Similar to B-trees but simpler
- Internal nodes updated after leaf modifications
- Splitting/merging occurs at leaf level
- All data remains in leaves

### D. B+ Trees vs Other Structures

**B+ Tree Advantages:**
- **Shallow height:** O(log_m n) where m is high
- **Range queries:** Efficient via linked leaves
- **Sequential access:** Fast full scan
- **Predictable performance:** Always balanced

**Disadvantages:**
- More complex implementation
- Higher memory overhead
- Overkill for in-memory operations

## 6. Definitions & Key Terminology

| Term | Definition |
| :--- | :--- |
| **Hash Function** | Function mapping keys to array indices. |
| **Collision** | Two keys mapping to the same hash table index. |
| **Chaining** | Collision resolution using linked lists at each index. |
| **Open Addressing** | Collision resolution by finding another empty slot. |
| **Load Factor** | Ratio of elements to table size (n/m). |
| **Rehashing** | Creating larger table and rehashing all elements. |
| **B+ Tree** | Balanced tree with data in leaves and internal routing. |
| **Order** | Maximum number of children per node in B+ tree. |

## 7. Visual Learning 🎨

### 📊 Diagram 1: Hash Table with Chaining

```
Hash Table (size 7):
Index  Chain
  0 → [7] → [14] → [21] → NULL
  1 → NULL
  2 → [9] → [16] → NULL
  3 → [3] → [10] → NULL
  4 → NULL
  5 → [5] → [12] → NULL
  6 → NULL

Insert 8: hash(8) = 8 % 7 = 1
  1 → [8] → NULL
```

### 📊 Diagram 2: Linear Probing

```
Hash Table (size 7):
Insert sequence: 7, 14, 21, 5

Step 1: Insert 7
[7][_][_][_][_][_][_]
 ↑ hash(7) = 0

Step 2: Insert 14
[7][14][_][_][_][_][_]
    ↑ hash(14) = 0, collision, probe to 1

Step 3: Insert 21
[7][14][21][_][_][_][_]
       ↑ hash(21) = 0, probe to 1 (full), probe to 2

Step 4: Insert 5
[7][14][21][_][_][5][_]
                  ↑ hash(5) = 5
```

### 📊 Table 1: Collision Resolution Comparison

| Feature | Chaining | Open Addressing |
| :--- | :--- | :--- |
| **Space** | Extra for pointers | Within table |
| **Cache** | Poor (scattered) | Better (contiguous) |
| **Load Factor** | Can exceed 1 | Must stay < 1 |
| **Deletion** | Easy | Complex (need markers) |
| **Clustering** | None | Linear probing suffers |
| **Best For** | Unknown size | Known size |

### 📊 Table 2: Data Structure Comparison

| Operation | Hash Table | BST | B+ Tree |
| :--- | :--- | :--- | :--- |
| **Search** | O(1) avg | O(log n) avg | O(log n) |
| **Insert** | O(1) avg | O(log n) avg | O(log n) |
| **Delete** | O(1) avg | O(log n) avg | O(log n) |
| **Range Query** | O(n) | O(k + log n) | O(k + log n) |
| **Ordered** | No | Yes | Yes |
| **Best For** | Exact match | In-memory | Disk-based |

## 8. Code Examples

### Complete Hash Table with Chaining

```cpp
#include <iostream>
#include <list>
#include <vector>
using namespace std;

class HashMap {
private:
    int TABLE_SIZE;
    list<pair<int, string>>* table;
    
    int hashFunction(int key) {
        return key % TABLE_SIZE;
    }
    
public:
    HashMap(int size) {
        TABLE_SIZE = size;
        table = new list<pair<int, string>>[TABLE_SIZE];
    }
    
    void insert(int key, string value) {
        int index = hashFunction(key);
        
        // Check if key exists
        for (auto& pair : table[index]) {
            if (pair.first == key) {
                pair.second = value;
                return;
            }
        }
        
        // Insert new
        table[index].push_back({key, value});
    }
    
    string search(int key) {
        int index = hashFunction(key);
        
        for (auto& pair : table[index]) {
            if (pair.first == key) {
                return pair.second;
            }
        }
        
        return "Not found";
    }
    
    void remove(int key) {
        int index = hashFunction(key);
        
        for (auto it = table[index].begin(); it != table[index].end(); it++) {
            if (it->first == key) {
                table[index].erase(it);
                return;
            }
        }
    }
    
    void display() {
        for (int i = 0; i < TABLE_SIZE; i++) {
            cout << i << ": ";
            for (auto& pair : table[i]) {
                cout << "[" << pair.first << ":" << pair.second << "] ";
            }
            cout << endl;
        }
    }
};

int main() {
    HashMap map(7);
    
    map.insert(1, "One");
    map.insert(8, "Eight");
    map.insert(15, "Fifteen");
    map.insert(2, "Two");
    
    map.display();
    
    cout << "Search 8: " << map.search(8) << endl;
    
    map.remove(8);
    cout << "After removing 8:" << endl;
    map.display();
    
    return 0;
}
```

## 9. Applications

### Real-World Applications:

**Hashing:**
1. **Databases:** Fast record lookup
2. **Caching:** Web caching, memoization
3. **Password Storage:** Secure hashing (SHA, bcrypt)
4. **Blockchain:** Hash pointers in blocks
5. **Compilers:** Symbol tables
6. **Network:** Router tables, DNS

**B+ Trees:**
1. **Databases:** Primary indexing (MySQL, PostgreSQL)
2. **File Systems:** File allocation tables
3. **Big Data:** Indexing large datasets
4. **Range Queries:** Log analysis, time-series data

## 10. Lecturer Notes 💡

### Teaching Tips:

**1. Hash Functions:**
- Show bad hash functions causing collisions
- Demonstrate good distribution
- Use simple examples (student IDs)

**2. Collision Resolution:**
- Draw pictures for chaining
- Trace linear probing step-by-step
- Emphasize when each method is better

**3. B+ Trees:**
- Compare to file cabinets
- Show disk access advantage
- Draw complete insertion example

**4. Common Mistakes:**
- Choosing poor table size
- Not handling collisions properly
- Confusing B-tree with B+ tree

## 11. Exam-Oriented Highlights ⭐

### Most Important Topics:

1. **Hash Functions and Collisions** ⭐⭐⭐
2. **Chaining vs Open Addressing** ⭐⭐⭐
3. **Load Factor** ⭐⭐
4. **B+ Tree Properties** ⭐⭐
5. **Applications** ⭐⭐

### Expected Questions:

**Theoretical:**
- Define hashing and collision
- Explain collision resolution methods
- Advantages of B+ trees
- Hash table vs BST

**Numerical:**
- Insert into hash table (trace)
- Calculate load factor
- Show B+ tree operations

**Coding:**
- Implement hash table
- Write hash function
- Search in hash table

## 12. Key Takeaways

1. ✅ Hashing provides O(1) average-case operations
2. ✅ Good hash function distributes keys uniformly
3. ✅ Chaining and open addressing handle collisions
4. ✅ Load factor affects performance significantly
5. ✅ B+ trees excel at disk-based operations
6. ✅ B+ trees enable efficient range queries
7. ✅ Choice depends on access patterns and storage

## 13. Summary

Hashing maps keys to indices for O(1) average-case access in hash tables, with collision resolution via chaining (linked lists at each index) or open addressing (probing for empty slots). Performance depends on load factor and hash function quality. B+ trees are balanced, disk-optimized structures with all data in linked leaf nodes, providing O(log n) operations and efficient range queries. They're fundamental to database indexing. While hash tables excel at exact-match lookups, B+ trees handle range queries and maintain order. Understanding both structures is essential for efficient data storage and retrieval in modern systems.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 16: Binary Trees and Applications](Chapter_16_Binary_Trees.md) | [🏠 Table of Contents](../../../README.md)

</div>
