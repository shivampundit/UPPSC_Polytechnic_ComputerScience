# SEBI GRADE A IT EXAM - COMPLETE STUDY MATERIAL
## Phase 1, Paper 2 - Information Technology Stream

**Exam Level:** Senior Level Government Exam  
**Document Version:** Complete Edition (100+ Pages & 100+ Questions)  
**Last Updated:** December 2024

---

## TABLE OF CONTENTS

1. [Module 1: Database Concepts & SQL](#module-1-database-concepts--sql)
2. [Module 2: Data Structures & Algorithms](#module-2-data-structures--algorithms)
3. [Module 3: Programming Concepts (C++, Java, Python)](#module-3-programming-concepts)
4. [Module 4: Networking & Protocols](#module-4-networking--protocols)
5. [Module 5: Operating Systems & Linux](#module-5-operating-systems--linux)
6. [Module 6: Data Warehousing & Analytics](#module-6-data-warehousing--analytics)
7. [Module 7: Security, Auditing & Cyber Threats](#module-7-security-auditing--cyber-threats)
8. [Comprehensive Question Bank (100+ MCQs)](#comprehensive-question-bank)
9. [Answer Key & Explanations](#answer-key--explanations)

---

# MODULE 1: DATABASE CONCEPTS & SQL

## 1.1 RELATIONAL MODEL & ER MODEL

### Crisp Concepts

**Relational Model:**
- Data organized in tables (relations)
- Attributes = Columns, Tuples = Rows
- Primary Key = Unique identifier for each row
- Foreign Key = Links related tables
- Candidate Key = Attributes that can be primary key
- Composite Key = Multiple attributes as primary key

**Entity-Relationship (ER) Model:**
- Entity = Real-world object (Student, Employee)
- Attribute = Properties (Name, ID, Salary)
- Relationship = Association between entities
- Cardinality = 1:1, 1:N, M:N relationships

**Normalization (Forms):**
1. **1NF (First Normal Form):** Atomic values only, no repeating groups
2. **2NF (Second Normal Form):** 1NF + No partial dependencies
3. **3NF (Third Normal Form):** 2NF + No transitive dependencies
4. **BCNF (Boyce-Codd):** Stricter 3NF, every determinant is candidate key

### REVISION TABLE 1.1: NORMALIZATION COMPARISON

| Normalization | Condition | Example Problem | Solution |
|---|---|---|---|
| **1NF** | Atomic values only | Student{ID, Name, Phones} | Break into separate rows |
| **2NF** | 1NF + No partial dependency | Student_ID→ partial College_Name | Move to separate table |
| **3NF** | 2NF + No transitive dependency | Student_ID→ College_ID→ Location | Decompose into 2 tables |
| **BCNF** | Every determinant is candidate key | Stricter than 3NF | Decompose if needed |

### Key Definitions

- **Functional Dependency (FD):** A→B means A determines B
- **Decomposition:** Breaking tables into smaller ones (lossy vs lossless)
- **Referential Integrity:** Foreign key must exist in referenced table
- **Closure:** Set of all attributes functionally determined by an attribute set

---

## 1.2 RELATIONAL ALGEBRA & OPERATIONS

### Crisp Concepts

**Fundamental Operations:**
1. **Selection (σ):** Filter rows based on condition → σ(Age>25)(Students)
2. **Projection (π):** Select specific columns → π(Name, Age)(Students)
3. **Union (∪):** All rows from both relations (duplicates removed)
4. **Set Difference (−):** Rows in R1 but not in R2
5. **Cartesian Product (×):** All combinations of rows
6. **Rename (ρ):** Rename relations/attributes

**Derived Operations:**
- **Join (⋈):** Combine rows from 2 relations based on common attribute
- **Intersection (∩):** Common rows from both relations
- **Division (÷):** Advanced query operation

### REVISION TABLE 1.2: RELATIONAL ALGEBRA OPERATIONS

| Operation | Symbol | SQL Equivalent | Result |
|---|---|---|---|
| **Selection** | σ | WHERE | Filters rows |
| **Projection** | π | SELECT columns | Selects columns |
| **Union** | ∪ | UNION | Combines relations |
| **Difference** | − | EXCEPT | Rows in R1 not in R2 |
| **Cartesian Product** | × | CROSS JOIN | All combinations |
| **Natural Join** | ⋈ | INNER JOIN | Common attributes |

---

## 1.3 SQL FUNDAMENTALS

### Crisp Concepts

**DML (Data Manipulation Language):**
- **SELECT:** Retrieve data
- **INSERT:** Add new rows
- **UPDATE:** Modify existing data
- **DELETE:** Remove rows

**DDL (Data Definition Language):**
- **CREATE:** Create tables/databases
- **ALTER:** Modify table structure
- **DROP:** Delete tables/databases
- **TRUNCATE:** Remove all rows (faster than DELETE)

**DCL (Data Control Language):**
- **GRANT:** Give permissions
- **REVOKE:** Remove permissions

### REVISION TABLE 1.3: SQL CLAUSES & THEIR FUNCTIONS

| Clause | Purpose | Example |
|---|---|---|
| **WHERE** | Filter rows | WHERE Age > 25 |
| **ORDER BY** | Sort results | ORDER BY Name ASC |
| **GROUP BY** | Aggregate by category | GROUP BY Department |
| **HAVING** | Filter groups | HAVING COUNT(*) > 5 |
| **DISTINCT** | Remove duplicates | SELECT DISTINCT City |
| **LIMIT/OFFSET** | Pagination | LIMIT 10 OFFSET 20 |
| **BETWEEN** | Range selection | WHERE Age BETWEEN 20 AND 30 |
| **IN** | Multiple values | WHERE City IN ('NYC', 'LA') |
| **LIKE** | Pattern matching | WHERE Name LIKE 'A%' |

### SQL Aggregate Functions

```sql
COUNT(*) - Number of rows
SUM(column) - Total of numeric column
AVG(column) - Average value
MAX/MIN(column) - Maximum/Minimum value
```

---

## 1.4 SQL JOINS

### Crisp Concepts & Visuals

**Types of Joins:**

1. **INNER JOIN:** Only matching rows from both tables
   ```sql
   SELECT * FROM A INNER JOIN B ON A.id = B.id
   ```

2. **LEFT OUTER JOIN:** All rows from left table + matching from right
   ```sql
   SELECT * FROM A LEFT JOIN B ON A.id = B.id
   ```

3. **RIGHT OUTER JOIN:** All rows from right table + matching from left
   ```sql
   SELECT * FROM A RIGHT JOIN B ON A.id = B.id
   ```

4. **FULL OUTER JOIN:** All rows from both tables (with NULLs)
   ```sql
   SELECT * FROM A FULL OUTER JOIN B ON A.id = B.id
   ```

5. **CROSS JOIN:** Cartesian product (all combinations)
   ```sql
   SELECT * FROM A CROSS JOIN B -- Returns A rows × B rows
   ```

### REVISION TABLE 1.4: JOINS COMPARISON

| Join Type | Returns | Use When | SQL |
|---|---|---|---|
| **INNER** | Matching rows only | Need exact matches | INNER JOIN |
| **LEFT** | All left + matching right | Keep all left data | LEFT JOIN |
| **RIGHT** | All right + matching left | Keep all right data | RIGHT JOIN |
| **FULL** | All from both tables | Need complete data | FULL OUTER JOIN |
| **CROSS** | All combinations | Create all pairs | CROSS JOIN |

**Example with Numbers:**
- Table A: 8 rows, Table B: 4 rows
- INNER JOIN: 0 to 32 rows (depends on matches)
- CROSS JOIN: 8 × 4 = 32 rows
- LEFT JOIN: minimum 8 rows (all from A)

---

## 1.5 INDEXES & B+ TREES

### Crisp Concepts

**Index:**
- Data structure to speed up query operations
- Trade-off: Fast queries but slower inserts/updates

**Types of Indexes:**
1. **Clustered Index:** 
   - Only one per table
   - Defines physical order of rows
   - Primary key automatically creates it
   - Data stored in leaf nodes

2. **Non-Clustered Index:**
   - Multiple per table
   - Separate structure pointing to data
   - Faster lookups without reading entire table

**B+ Tree (Used in databases):**
- **Balanced search tree:** All leaf nodes at same level
- **Multilevel indexing:** Root → Internal nodes → Leaf nodes
- **Data storage:** All actual data in leaf nodes only
- **Fanout:** Number of children a node can have
- **Insertion/Deletion:** Balanced automatically

### REVISION TABLE 1.5: CLUSTERED VS NON-CLUSTERED INDEX

| Feature | Clustered | Non-Clustered |
|---|---|---|
| **Quantity** | One per table | Multiple per table |
| **Physical order** | Sorts table physically | Separate structure |
| **Data storage** | Leaf = actual data | Leaf = pointer to data |
| **Primary key** | Automatic | Manual creation |
| **Speed** | Faster range queries | Faster exact lookup |
| **Overhead** | None (is table order) | Extra space needed |

**B+ Tree Characteristics:**
```
Height: O(log n)
Search: O(log n) comparisons
Range queries: Efficient (linked leaf nodes)
Space: O(n)
```

---

## 1.6 TRANSACTIONS & ACID PROPERTIES

### Crisp Concepts

**Transaction:** Set of operations that must all succeed or all fail

**ACID Properties:**

1. **Atomicity (A):** All or Nothing
   - Either entire transaction completes or none
   - Money transfer: debit and credit both happen

2. **Consistency (C):** Valid state to valid state
   - Database rules always satisfied
   - Sum of account balances unchanged

3. **Isolation (I):** Independent execution
   - Concurrent transactions don't interfere
   - Different isolation levels available

4. **Durability (D):** Permanent once committed
   - Data survives system failures
   - Written to permanent storage

### REVISION TABLE 1.6: ISOLATION LEVELS

| Level | Dirty Read | Non-Repeatable Read | Phantom Read | Performance |
|---|---|---|---|---|
| **READ UNCOMMITTED** | ✓ Allowed | ✓ Allowed | ✓ Allowed | Fastest |
| **READ COMMITTED** | ✗ Prevented | ✓ Allowed | ✓ Allowed | Medium |
| **REPEATABLE READ** | ✗ Prevented | ✗ Prevented | ✓ Allowed | Slower |
| **SERIALIZABLE** | ✗ Prevented | ✗ Prevented | ✗ Prevented | Slowest |

**Rollback & Savepoint:**
```sql
BEGIN TRANSACTION;
INSERT INTO Accounts VALUES (100, 1000);
SAVEPOINT sp1;
DELETE FROM Accounts WHERE id = 100;
ROLLBACK TO sp1; -- Undo delete, keep insert
COMMIT; -- Save transaction
```

---

## 1.7 CONCURRENCY CONTROL

### Crisp Concepts

**Locks:**
- **Shared Lock (Read Lock):** Multiple readers, no writers
- **Exclusive Lock (Write Lock):** Only one writer, no readers

**Timestamp Ordering Protocol:**
- Assign timestamps to transactions
- Order execution based on timestamps
- Thomas Write Rule: Ignore outdated writes

**Two-Phase Locking (2PL):**
1. **Growing Phase:** Acquire locks, no releases
2. **Shrinking Phase:** Release locks, no new locks

---

# MODULE 2: DATA STRUCTURES & ALGORITHMS

## 2.1 ARRAYS & LINKED LISTS

### Crisp Concepts

**Arrays:**
- Contiguous memory allocation
- Random access: O(1)
- Fixed size in most languages
- Cache friendly

**Linked Lists:**
- Dynamic size
- Sequential access: O(n)
- Extra memory for pointers
- Good for insertions/deletions

### REVISION TABLE 2.1: ARRAYS VS LINKED LISTS

| Operation | Array | Linked List |
|---|---|---|
| **Access** | O(1) | O(n) |
| **Insertion** | O(n) | O(1) if position known |
| **Deletion** | O(n) | O(1) if position known |
| **Space** | n | n + pointers |
| **Cache** | Friendly | Unfriendly |

---

## 2.2 STACKS & QUEUES

### Crisp Concepts

**Stack (LIFO - Last In First Out):**
- Push: Add element (O(1))
- Pop: Remove element (O(1))
- Peek: View top without removing (O(1))
- Applications: Function calls, expression evaluation, undo/redo

**Queue (FIFO - First In First Out):**
- Enqueue: Add element (O(1))
- Dequeue: Remove element (O(1))
- Applications: Job scheduling, BFS, print queue

### REVISION TABLE 2.2: STACK VS QUEUE

| Property | Stack | Queue |
|---|---|---|
| **Order** | LIFO | FIFO |
| **Insert** | Push (top) | Enqueue (rear) |
| **Delete** | Pop (top) | Dequeue (front) |
| **Use Case** | Recursion, undo | Scheduling, BFS |

---

## 2.3 TREES & BINARY SEARCH TREES

### Crisp Concepts

**Tree Terminology:**
- **Root:** Top node
- **Leaf:** Node with no children
- **Height:** Number of edges to farthest leaf
- **Depth:** Number of edges from root to node
- **Subtree:** Tree within a tree

**Binary Tree:**
- Each node has at most 2 children
- **Full Binary Tree:** Every node has 0 or 2 children
- **Complete Binary Tree:** Filled left to right, last level may be incomplete
- **Perfect Binary Tree:** All levels completely filled

**Binary Search Tree (BST):**
- Left subtree < Node < Right subtree
- Average operations: O(log n)
- Worst case (skewed): O(n)
- Search, Insert, Delete all O(log n) average

### Tree Traversals

```
In-order: Left → Node → Right (ascending for BST)
Pre-order: Node → Left → Right
Post-order: Left → Right → Node
Level-order: Row by row (BFS)
```

### REVISION TABLE 2.3: TREE TYPES

| Type | Property | Use Case |
|---|---|---|
| **BST** | Left < Node < Right | Searching, Sorting |
| **AVL Tree** | Self-balancing BST, Height difference ≤ 1 | Always O(log n) |
| **Red-Black** | Balanced with color property | TreeMaps in Java |
| **Heap** | Parent ≥ Children (max heap) | Priority queues, Sorting |
| **Trie** | Prefix tree | Autocomplete, Spell check |

---

## 2.4 GRAPH FUNDAMENTALS

### Crisp Concepts

**Graph Terms:**
- **Vertices (Nodes):** Points in graph
- **Edges:** Connections between vertices
- **Directed Graph:** Edges have direction
- **Undirected Graph:** Edges have no direction
- **Weighted Graph:** Edges have weights/costs

**Representations:**
1. **Adjacency Matrix:** O(V²) space, O(1) edge lookup
2. **Adjacency List:** O(V+E) space, O(V) edge lookup

---

## 2.5 GRAPH ALGORITHMS

### Crisp Concepts & Analysis

**Breadth-First Search (BFS):**
- Uses Queue
- Level-order traversal
- Time: O(V+E), Space: O(V)
- Applications: Shortest path in unweighted graphs, Level-order traversal

**Depth-First Search (DFS):**
- Uses Stack (or recursion)
- Explores as far as possible
- Time: O(V+E), Space: O(V)
- Applications: Topological sort, Detecting cycles

**Dijkstra's Algorithm:**
- Single-source shortest path
- Greedy approach
- Time: O((V+E)logV) with min-heap
- Requirement: Non-negative edge weights
- Maintains distance array, always picks minimum

**Bellman-Ford Algorithm:**
- Single-source shortest path
- Time: O(VE)
- Handles negative weights
- Detects negative cycles

**Kruskal's Algorithm:**
- Minimum Spanning Tree (MST)
- Greedy: sorts edges, picks smallest non-cyclic edges
- Uses Union-Find
- Time: O(E log E)

**Prim's Algorithm:**
- Minimum Spanning Tree (MST)
- Greedy: starts from vertex, adds minimum edge
- Time: O(E log V)

### REVISION TABLE 2.5: GRAPH ALGORITHMS

| Algorithm | Purpose | Time | Requirements |
|---|---|---|---|
| **BFS** | Shortest path (unweighted) | O(V+E) | Queue |
| **DFS** | Traversal, Cycles | O(V+E) | Stack |
| **Dijkstra** | Shortest path | O((V+E)logV) | No negative weights |
| **Bellman-Ford** | Shortest path | O(VE) | Works with negatives |
| **Kruskal** | MST | O(E log E) | Union-Find |
| **Prim** | MST | O(E log V) | Min-heap |

---

## 2.6 SORTING ALGORITHMS

### Crisp Concepts

**Bubble Sort:**
- Compare adjacent elements
- Time: O(n²) average & worst, O(n) best
- Space: O(1)
- Stable: Yes
- Use: Educational

**Selection Sort:**
- Find minimum, place at start
- Time: O(n²) all cases
- Space: O(1)
- Stable: No

**Insertion Sort:**
- Insert into sorted portion
- Time: O(n²) average & worst, O(n) best
- Space: O(1)
- Stable: Yes
- Use: Small arrays, nearly sorted data

**Merge Sort:**
- Divide and conquer
- Time: O(n log n) all cases
- Space: O(n)
- Stable: Yes
- Use: Guaranteed performance

**Quick Sort:**
- Divide and conquer with pivot
- Time: O(n log n) average, O(n²) worst
- Space: O(log n) recursion
- Stable: No (standard)
- Use: General purpose, faster in practice

**Heap Sort:**
- Build heap, extract minimum
- Time: O(n log n) all cases
- Space: O(1)
- Stable: No

### REVISION TABLE 2.6: SORTING COMPARISON

| Algorithm | Best | Average | Worst | Space | Stable |
|---|---|---|---|---|---|
| **Bubble** | O(n) | O(n²) | O(n²) | O(1) | ✓ |
| **Selection** | O(n²) | O(n²) | O(n²) | O(1) | ✗ |
| **Insertion** | O(n) | O(n²) | O(n²) | O(1) | ✓ |
| **Merge** | O(n log n) | O(n log n) | O(n log n) | O(n) | ✓ |
| **Quick** | O(n log n) | O(n log n) | O(n²) | O(log n) | ✗ |
| **Heap** | O(n log n) | O(n log n) | O(n log n) | O(1) | ✗ |

**Bubble Sort Swaps Example:**
Array: [8, 22, 7, 9, 31, 19, 5, 13]
- Number of swaps needed to sort: 14 (approximately n(n-1)/4 for random)

---

## 2.7 SEARCHING ALGORITHMS

### Crisp Concepts

**Linear Search:**
- Search unsorted array
- Time: O(n)
- Space: O(1)

**Binary Search:**
- Requires sorted array
- Time: O(log n)
- Space: O(1) iterative, O(log n) recursive
- Example: Sorted array, find position using divide-and-conquer

**Hashing:**
- Hash function: map key to index
- Collision handling: Chaining, Open addressing
- Average: O(1), Worst: O(n)
- k mod m: hash function using modulo

---

## 2.8 HASH TABLES & HASHING

### Crisp Concepts

**Hash Function Properties:**
- Deterministic: Same input → Same output
- Uniform distribution: Even spread of hash values
- Collision unlikely: Different keys different hashes
- Fast computation: O(1) calculation

**Collision Resolution:**
1. **Chaining:** Keep list of collided elements
2. **Open Addressing:**
   - Linear probing: Find next empty slot
   - Quadratic probing: Skip by increasing intervals
   - Double hashing: Use second hash function

### REVISION TABLE 2.8: HASH OPERATIONS

| Operation | Average | Worst |
|---|---|---|
| **Search** | O(1) | O(n) |
| **Insert** | O(1) | O(n) |
| **Delete** | O(1) | O(n) |

---

# MODULE 3: PROGRAMMING CONCEPTS

## 3.1 OBJECT-ORIENTED PROGRAMMING (OOP)

### Crisp Concepts

**Four Pillars of OOP:**

1. **Encapsulation:**
   - Bundle data + methods together
   - Data hiding using access modifiers
   - Implementation details hidden

2. **Abstraction:**
   - Hide complex implementation
   - Show only necessary interface
   - Example: Car driver doesn't know engine mechanics

3. **Inheritance:**
   - Child class inherits from parent
   - Code reuse and hierarchy
   - Types: Single, Multilevel, Multiple, Hierarchical, Hybrid

4. **Polymorphism:**
   - Many forms
   - Compile-time: Method overloading
   - Runtime: Method overriding

### REVISION TABLE 3.1: OOP CONCEPTS

| Concept | Definition | Example |
|---|---|---|
| **Encapsulation** | Data hiding with access modifiers | Private attributes, public getters |
| **Abstraction** | Hide implementation details | Abstract classes, Interfaces |
| **Inheritance** | Child inherits parent properties | class Dog extends Animal |
| **Polymorphism** | Same interface, different behavior | Function overloading, overriding |

---

## 3.2 C++ FUNDAMENTALS

### Crisp Concepts

**Constructor:**
- Special method called when object created
- Same name as class
- Automatically invoked
- Used for initialization

**Destructor:**
- Cleanup method
- Name: ~ClassName
- Called when object destroyed
- Only one per class

**Friend Function/Class:**
- Can access private members of a class
- Declared using `friend` keyword
- Not a member function
- Breaks encapsulation (use carefully)

**Operator Overloading:**
- Redefine operator behavior
- Example: +, −, ++, −−, =, etc.
- Cannot overload: :: (scope), . (member access), .* (pointer to member)

### REVISION TABLE 3.2: C++ ACCESS MODIFIERS

| Modifier | Class | Derived | Outside |
|---|---|---|---|
| **Private** | ✓ | ✗ | ✗ |
| **Protected** | ✓ | ✓ | ✗ |
| **Public** | ✓ | ✓ | ✓ |

**Diamond Problem:**
```
    Animal
    /    \
Dog      Cat
    \    /
    Pets
```
- Multiple inheritance causes: Which method to call?
- Solution: Virtual Inheritance
```cpp
class Dog : virtual public Animal { };
class Cat : virtual public Animal { };
```

---

## 3.3 JAVA FUNDAMENTALS

### Crisp Concepts

**Default Constructor:**
- Compiler adds if no constructor defined
- Initializes variables with default values
- No parameters

**Binding (Polymorphism):**
- **Early Binding (Compile-time):** Method overloading
- **Late Binding (Runtime):** Method overriding via polymorphism

**Static Variables:**
- Default value: 0 for numeric, false for boolean, null for objects
- Shared across all instances
- Memory allocated once

### REVISION TABLE 3.3: JAVA vs C++

| Feature | Java | C++ |
|---|---|---|
| **Pointers** | No explicit pointers | Explicit pointers |
| **Memory Management** | Garbage collection | Manual |
| **Multiple Inheritance** | No (interfaces) | Yes (diamond problem) |
| **Operator Overloading** | No | Yes |
| **Default Constructor** | Compiler adds | Must define |

---

## 3.4 PYTHON FUNDAMENTALS

### Crisp Concepts

**Data Types:**
- **Tuples:** Ordered, immutable (enclosed in parentheses)
- **Lists:** Ordered, mutable (enclosed in square brackets)
- **Dictionary:** Key-value pairs, mutable

**Indexing:**
- Positive: 0, 1, 2, ... (left to right)
- Negative: −1, −2, −3, ... (right to left)
  - str[−1] = last character
  - str[−2] = second last character

**Slicing:**
- str[start:end] = substring from start to end−1
- str[::−1] = reversed string
- Selects subset of elements

**String Immutability:**
```python
str = "hello"
str[0] = 'c'  # TypeError: strings do not support item assignment
# Must create new string: str = 'c' + str[1:]
```

**Operators:**
- Exponentiation: `**` (not ^)
- Floor division: `//`
- Power: `2**3 = 8`

**Regex (Regular Expressions):**
- `^` = Start of string
- `$` = End of string
- `\w` = Word character (alphanumeric + underscore)
- `\d` = Digit
- `\s` = Whitespace

### REVISION TABLE 3.4: PYTHON DATA STRUCTURES

| Type | Mutable | Ordered | Use |
|---|---|---|---|
| **Tuple** | ✗ | ✓ | Immutable collections |
| **List** | ✓ | ✓ | Dynamic arrays |
| **Dictionary** | ✓ | ✓ | Key-value storage |
| **Set** | ✓ | ✗ | Unique elements |

---

## 3.5 RECURSION & MEMORY

### Crisp Concepts

**Recursion:**
- Function calling itself
- Base case: Stops recursion
- Recursive case: Calls itself with simpler input
- Stack depth: Recursion depth
- Time: Often O(n) or worse
- Space: O(recursion depth) for call stack

**Example - GCD using recursion:**
```
GCD(12, 8):
  12 % 8 = 4
  GCD(8, 4):
    8 % 4 = 0
    GCD(4, 0):
      return 4
```

---

# MODULE 4: NETWORKING & PROTOCOLS

## 4.1 OSI MODEL & LAYERS

### Crisp Concepts

**Seven Layers (Bottom to Top):**

1. **Physical Layer:** Cables, signals, bits
2. **Data Link Layer:** Frames, MAC addresses, switches, bridges
3. **Network Layer:** Routing, IP addresses, routers
4. **Transport Layer:** End-to-end delivery, TCP/UDP, ports
5. **Session Layer:** Session management, authentication
6. **Presentation Layer:** Encryption, compression, formatting
7. **Application Layer:** HTTP, FTP, SMTP, DNS, Telnet

### REVISION TABLE 4.1: OSI LAYERS

| Layer | Name | Devices | Protocols | Data Unit |
|---|---|---|---|---|
| **7** | Application | Gateway | HTTP, FTP, SMTP, DNS | Message |
| **6** | Presentation | Gateway | SSL/TLS | Message |
| **5** | Session | Gateway | RPC | Message |
| **4** | Transport | Firewall | TCP, UDP | Segment/Datagram |
| **3** | Network | Router | IP | Packet |
| **2** | Data Link | Switch | MAC, ARP | Frame |
| **1** | Physical | Hub, Repeater | Signals | Bits |

---

## 4.2 TCP vs UDP

### Crisp Concepts

**TCP (Transmission Control Protocol):**
- Connection-oriented (3-way handshake)
- Reliable delivery
- In-order delivery
- Flow control & error checking
- Slower but guaranteed
- Use: Email, FTP, HTTP, SSH

**UDP (User Datagram Protocol):**
- Connectionless
- Unreliable delivery
- Fast
- No error checking
- No flow control
- Use: Video streaming, VoIP, Online games, DNS

### REVISION TABLE 4.2: TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| **Connection** | Required | Not required |
| **Reliability** | Guaranteed | Best effort |
| **Order** | In-order | May arrive out-of-order |
| **Speed** | Slower | Faster |
| **Error checking** | Yes | No |
| **Use Case** | Email, FTP | Video, Gaming |
| **Header Size** | 20 bytes | 8 bytes |

---

## 4.3 IP ADDRESSING & SUBNETTING

### Crisp Concepts

**IPv4 Address:**
- 32 bits (4 octets)
- Format: 192.168.1.1
- Range: 0.0.0.0 to 255.255.255.255
- Classes: A (0-127), B (128-191), C (192-223), D (224-239), E (240-255)

**Subnet Mask:**
- Separates network and host portions
- Example: 255.255.255.0 (/24)
- /24 means first 24 bits are network

**CIDR Notation:**
- 192.168.1.0/24 means:
  - Network: 192.168.1.0
  - Mask: 255.255.255.0
  - Hosts: 192.168.1.1 to 192.168.1.254

**Subnetting Calculation:**
- Number of subnets: 2^(mask bits)
- Hosts per subnet: 2^(32 − mask bits) − 2

**MAC Address:**
- 48 bits (6 octets)
- Format: AA:BB:CC:DD:EE:FF
- Layer 2 (Data Link)
- Used by switches for local delivery

---

## 4.4 PROTOCOLS & STANDARDS

### Crisp Concepts

**HTTP (Hypertext Transfer Protocol):**
- Port 80
- Stateless
- Request-Response
- Methods: GET, POST, PUT, DELETE, PATCH

**HTTPS (HTTP Secure):**
- Port 443
- Encrypted with SSL/TLS
- Secure

**FTP (File Transfer Protocol):**
- Port 21
- File transfer
- Username/password

**SMTP (Simple Mail Transfer Protocol):**
- Port 25
- Outgoing mail
- Sending emails

**DNS (Domain Name System):**
- Port 53
- Domain to IP resolution
- Hierarchical

**Telnet:**
- Port 23
- Remote login
- Unencrypted (not secure)

**SSH (Secure Shell):**
- Port 22
- Remote login
- Encrypted

**IEEE 802 Standards:**
- 802.3 = Ethernet (wired)
- 802.4 = Token Bus
- 802.5 = Token Ring
- 802.11 = Wi-Fi
- 802.15 = Bluetooth

---

## 4.5 NETWORK DEVICES

### Crisp Concepts

**Hub:**
- Layer 1 (Physical)
- Broadcasts to all ports
- Half-duplex
- Dumb device

**Switch:**
- Layer 2 (Data Link)
- Uses MAC addresses
- Full-duplex
- Intelligent device
- Creates separate collision domains

**Router:**
- Layer 3 (Network)
- Uses IP addresses
- Connects different networks
- Routing decisions

**Modem:**
- Modulation/Demodulation
- Converts analog to digital
- Connects to ISP

**Access Point:**
- Wireless connectivity
- Layer 2/3
- Extends network range

---

## 4.6 WI-FI SECURITY

### Crisp Concepts

**WEP (Wired Equivalent Privacy):**
- Old standard
- Weak encryption
- Not recommended

**WPA (Wi-Fi Protected Access):**
- Stronger encryption (AES)
- Two versions: WPA, WPA2
- Recommended standard

**WPA2/WPA3:**
- More secure
- AES encryption
- Enterprise mode available

**WPS (Wi-Fi Protected Setup):**
- Not a security standard
- Push button configuration
- Vulnerable to attacks

---

# MODULE 5: OPERATING SYSTEMS & LINUX

## 5.1 LINUX FUNDAMENTALS

### Crisp Concepts

**File Permissions:**
- Format: drwxr-xr-x
- First character: d (directory) or − (file)
- Next 9 characters: rwx rwx rwx (owner, group, others)
- r = read (4), w = write (2), x = execute (1)

**Numeric Notation:**
- 755 = rwxr-xr-x
- 777 = rwxrwxrwx
- 644 = rw-r--r--

### REVISION TABLE 5.1: LINUX COMMANDS

| Command | Purpose | Example |
|---|---|---|
| **pwd** | Print working directory | pwd |
| **ls** | List files | ls -la |
| **cd** | Change directory | cd /home |
| **mkdir** | Create directory | mkdir folder |
| **rm** | Remove file/directory | rm file (rm -r dir) |
| **cp** | Copy | cp source dest |
| **mv** | Move/rename | mv old new |
| **cat** | Display file | cat file.txt |
| **head** | First lines | head -15 file |
| **tail** | Last lines | tail -10 file |
| **grep** | Search pattern | grep "text" file |
| **find** | Find files | find /path -name file |
| **chmod** | Change permissions | chmod 755 file |
| **chown** | Change owner | chown user file |
| **ps** | Process status | ps aux |
| **top** | System monitor | top |
| **kill** | Kill process | kill -9 PID |
| **nice** | Set priority | nice -n 10 command |
| **renice** | Change priority | renice -n 5 -p PID |

---

## 5.2 SHELL SCRIPTING

### Crisp Concepts

**Script Structure:**
```bash
#!/bin/sh     # Shebang line (required)
# Comments
variable=value
echo "Text"
```

**Variables:**
- $VAR = value of variable
- $0 = script name
- $1, $2, ... = positional parameters
- $# = number of parameters
- $@ = all parameters as list
- $* = all parameters as string
- $$ = process ID of script
- $? = exit status of last command
- $! = PID of last background process

**Conditional Statements:**
```bash
if [ condition ]; then
  commands
elif [ condition ]; then
  commands
else
  commands
fi
```

**Test Operators:**
- `-gt` = greater than
- `-lt` = less than
- `-eq` = equal
- `-ne` = not equal
- `-z` = string is empty
- `-n` = string is not empty
- `-f` = file exists
- `-d` = directory exists

**Loops:**
```bash
for i in 1 2 3; do
  echo $i
done

while [ condition ]; do
  commands
done
```

---

## 5.3 PROCESS MANAGEMENT

### Crisp Concepts

**Process Basics:**
- PID (Process ID): Unique identifier
- Parent Process: Creating process
- Child Process: Created process
- Background: & at end (continues running)
- Foreground: Normal execution

**Signals:**
- SIGTERM (15): Graceful termination
- SIGKILL (9): Force kill
- SIGSTOP (19): Pause
- SIGCONT (18): Resume

---

## 5.4 ENVIRONMENT VARIABLES

### Crisp Concepts

**Setting Variables:**
```bash
export MYVAR=value      # Permanent in current session
MYVAR=value            # Local to current shell
```

**Common Variables:**
- PATH = Directories to search for commands
- HOME = Home directory
- USER = Current user
- SHELL = Shell used
- PWD = Current working directory

**Viewing Variables:**
```bash
env        # All environment variables
echo $VAR  # Specific variable
```

---

## 5.5 FILE OPERATIONS

### Crisp Concepts

**Copying Directories:**
```bash
cp -R source/ destination/  # Recursive copy
cp source/* dest/           # Copy contents
```

**File Permissions in Numbers:**
```
chmod 755 file    # rwxr-xr-x
chmod 644 file    # rw-r--r--
chmod 777 file    # rwxrwxrwx
chmod 600 file    # rw-------
```

---

# MODULE 6: DATA WAREHOUSING & ANALYTICS

## 6.1 DATA WAREHOUSE CONCEPTS

### Crisp Concepts

**Data Warehouse:**
- Central repository of integrated data
- Consolidates data from multiple sources
- Subject-oriented, integrated, time-variant, non-volatile
- Used for analytical reporting (not transactions)

**Data Mart:**
- Subset of data warehouse
- Specific department or subject
- Smaller, faster access

**Data Lake:**
- Store raw data in various formats
- Schema-on-read (vs schema-on-write in warehouse)
- More flexible but less structured

### REVISION TABLE 6.1: DATA WAREHOUSE CONCEPTS

| Concept | Definition | Example |
|---|---|---|
| **OLTP** | Operational transactions | Banking (INSERT, UPDATE, DELETE) |
| **OLAP** | Analytical queries | Data warehouse (SELECT aggregations) |
| **Granularity** | Level of detail in data | Detailed vs summarized data |
| **Dimension** | Categorical attribute | Product, Time, Customer |
| **Fact** | Measurable quantity | Sales amount, Quantity |

---

## 6.2 DATA WAREHOUSE OPERATIONS

### Crisp Concepts

**Roll-Up:**
- Aggregate detailed data to higher level
- Bottom-up: Cities → States → Country

**Drill-Down:**
- Decompose to finer granularity
- Top-down: Country → States → Cities

**Slicing:**
- Select subset of data for specific dimension
- Example: Sales for 2024 only

**Dicing:**
- Multi-dimensional selection
- Multiple dimensions filtered

### REVISION TABLE 6.2: DATA WAREHOUSE OPERATIONS

| Operation | Direction | Example |
|---|---|---|
| **Roll-Up** | Coarse → Fine | State level → Country level |
| **Drill-Down** | Fine → Coarse | Country → State → City |
| **Slicing** | Single filter | Year = 2024 |
| **Dicing** | Multiple filters | Year = 2024 AND Region = North |

---

## 6.3 DATA ANALYTICS FUNDAMENTALS

### Crisp Concepts

**Python for Analytics:**
- Pandas: Data manipulation
- NumPy: Numerical operations
- Matplotlib: Visualization
- Scikit-learn: Machine learning

**R for Analytics:**
- Data manipulation and transformation
- `merge()`: Combine datasets on keys
- `melt()`: Transform to long format
- `cast()` or `pivot()`: Transform to wide format
- Statistical analysis

### REVISION TABLE 6.3: R FUNCTIONS

| Function | Purpose | Input | Output |
|---|---|---|---|
| **merge()** | Combine datasets | Two datasets, key column | Merged dataset |
| **melt()** | Long format | Wide data | Long-format data |
| **cast()** | Wide format | Long data | Wide-format data |
| **rbind()** | Bind by rows | Multiple dataframes | Combined dataframe |
| **cbind()** | Bind by columns | Multiple dataframes | Combined dataframe |

---

## 6.4 METADATA

### Crisp Concepts

**Metadata Types:**

1. **Technical Metadata:**
   - Database structure, column types, indexes
   - SQL definitions

2. **Business Metadata:**
   - "Data about data"
   - Business definitions, meanings
   - Data ownership, quality rules

3. **Operational Metadata:**
   - Execution logs, performance statistics
   - Job schedules, error logs

---

# MODULE 7: SECURITY, AUDITING & CYBER THREATS

## 7.1 SECURITY FUNDAMENTALS

### Crisp Concepts

**Security Goals (CIA Triad):**
1. **Confidentiality:** Only authorized access
2. **Integrity:** Data not modified
3. **Availability:** System accessible when needed

**Authentication vs Authorization:**
- **Authentication:** Verify identity (username/password)
- **Authorization:** Grant permissions (access control)

**Encryption:**
- **Symmetric:** Same key for encrypt/decrypt (AES, DES)
- **Asymmetric:** Public/private key pairs (RSA)

### REVISION TABLE 7.1: SECURITY CONCEPTS

| Concept | Definition | Example |
|---|---|---|
| **Confidentiality** | Only authorized can access | Encryption |
| **Integrity** | Data not modified | Digital signatures |
| **Availability** | System accessible | Backup & disaster recovery |
| **Authentication** | Verify identity | Username/password |
| **Authorization** | Grant permissions | Role-based access |
| **Audit** | Track activities | Logs, monitoring |

---

## 7.2 CYBER ATTACKS & THREATS

### Crisp Concepts

**Phishing:**
- Social engineering attack
- Trick users into revealing info
- Types:
  - **Regular Phishing:** Broad targeting
  - **Spear Phishing:** Targeted to specific person
  - **Smishing:** SMS-based phishing
  - **Whaling:** High-value targets (executives)

**Spoofing:**
- Unauthorized identity use
- IP spoofing, Email spoofing, DNS spoofing
- Impersonation attack

**Denial of Service (DoS):**
- Prevent legitimate access
- Types:
  - **Vulnerability attack:** Exploit software bugs
  - **Bandwidth flooding:** Overwhelm network
  - **Connection flooding:** Exhaust server resources

**DDoS (Distributed Denial of Service):**
- Multiple sources attack
- Harder to defend
- Botnet-based

**Man-in-the-Middle (MITM):**
- Intercept communication
- Eavesdropping
- Modification of data

**SQL Injection:**
- Insert malicious SQL
- Exploit user input handling
- Access unauthorized data

**Cross-Site Scripting (XSS):**
- Inject malicious scripts
- Steal session cookies
- Redirect users

### REVISION TABLE 7.2: ATTACK TYPES

| Attack | Method | Prevention |
|---|---|---|
| **Phishing** | Social engineering | User awareness, email filters |
| **Spoofing** | False identity | Authentication |
| **DoS** | Overwhelm resources | Firewalls, rate limiting |
| **Malware** | Malicious software | Antivirus, updates |
| **SQL Injection** | Malicious SQL | Parameterized queries |
| **XSS** | Script injection | Input sanitization |

---

## 7.3 CRYPTOGRAPHY

### Crisp Concepts

**Hashing:**
- One-way function
- Same input → Same hash
- Different input → Different hash (ideally)
- Use: Password storage, integrity check
- Algorithms: MD5, SHA-1, SHA-256

**Hashing vs Encryption:**
- Hashing: Irreversible
- Encryption: Reversible (if you have key)

**Digital Signature:**
- Ensures authentication, integrity, non-repudiation
- Sign with private key, verify with public key

**Non-repudiation:**
- Sender cannot deny sending message
- Ensured by digital signatures

---

## 7.4 NETWORK SECURITY

### Crisp Concepts

**Firewall:**
- Controls incoming/outgoing traffic
- Packet filter, stateful, proxy-based
- Rules: Allow/Deny specific traffic

**VPN (Virtual Private Network):**
- Encrypted tunnel
- Secure remote access
- Hides IP address

**IDS/IPS:**
- **IDS:** Detects intrusion (Intrusion Detection System)
- **IPS:** Detects & prevents (Intrusion Prevention System)

**Cyber Attacks:**
- **Passive:** Eavesdropping, gathering information
- **Active:** Modification, injection, DoS

---

## 7.5 IT AUDIT & COMPLIANCE

### Crisp Concepts

**IT Audit:**
- Evaluate control effectiveness
- Check compliance to policies
- Assess security & systems

**Audit Categories:**
- **Financial Audit:** Money, accounts
- **Compliance Audit:** Rules, regulations
- **Operational Audit:** Efficiency, procedures
- **Network Audit:** Network security

**Audit Importance:**
- Ensures data protection
- Verifies integrity
- Compliance with regulations
- Risk identification

**Audit Disable Risk:**
- Higher system violation risk
- Unable to track issues
- Compliance failures
- Regulatory penalties

### REVISION TABLE 7.5: AUDIT ASPECTS

| Aspect | Focus | Tools |
|---|---|---|
| **Access Control** | User permissions | User management systems |
| **Activity Log** | Action tracking | Log files, SIEM |
| **Data Integrity** | Unauthorized changes | Checksums, Digital signatures |
| **Security Policy** | Adherence to rules | Configuration review |
| **Vulnerability** | System weaknesses | Penetration testing |

---

## 7.6 SOFTWARE SECURITY & TESTING

### Crisp Concepts

**Testing Types:**
1. **White Box Testing:** With source code access
2. **Black Box Testing (Behavioral Testing):** Without code access
3. **Gray Box Testing:** Partial code access

**Testing Levels:**
1. **Unit Testing:** Individual components
2. **Integration Testing:** Combined components
3. **System Testing:** Complete system
4. **UAT (User Acceptance Testing):** By end users

**Security Testing:**
- Penetration testing: Authorized attack
- Vulnerability scanning: Automated assessment
- Code review: Manual inspection

---

---

# COMPREHENSIVE QUESTION BANK

## SECTION A: DATABASE CONCEPTS & SQL (25 Questions)

### Q1. Database Fundamentals
**Which of the following is NOT a requirement for a relation to be in BCNF?**
- a) Every functional dependency A→B, A is a candidate key
- b) Every relation in BCNF is also in 3NF
- c) Every non-prime attribute depends on entire key
- d) Primary key must be unique
- **Answer:** c) - BCNF requires every determinant to be a candidate key, not just non-prime attributes depending on entire key

**Difficulty:** Medium | **Source:** SEBI Typical Pattern

---

### Q2. Relational Algebra
**In Relational Algebra, the operation to filter specific columns is called:**
- a) Selection (σ)
- b) Projection (π)
- c) Union (∪)
- d) Intersection (∩)
- **Answer:** b) Projection - selects specific columns

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q3. SQL Joins
**If Table A has 8 rows and Table B has 4 rows, how many rows will CROSS JOIN return?**
- a) 8 rows
- b) 4 rows
- c) 12 rows
- d) 32 rows
- **Answer:** d) 32 rows - Cartesian product = 8 × 4

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q4. SQL Joins (Advanced)
**Which SQL join returns all rows from both tables, matching where possible and using NULL for non-matching rows?**
- a) INNER JOIN
- b) LEFT JOIN
- c) RIGHT JOIN
- d) FULL OUTER JOIN
- **Answer:** d) FULL OUTER JOIN - combines all from both with NULLs

**Difficulty:** Medium | **Source:** SEBI 2024

---

### Q5. SQL Clauses
**Which SQL clause is used to sort the results of a query?**
- a) GROUP BY
- b) HAVING
- c) ORDER BY
- d) WHERE
- **Answer:** c) ORDER BY - sorts output

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q6. SQL Operations
**Which clause selects data within a range?**
- a) IN
- b) BETWEEN
- c) LIKE
- d) WHERE
- **Answer:** b) BETWEEN - for range queries

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q7. SQL Keywords
**Which keyword retrieves distinct rows?**
- a) UNIQUE
- b) DISTINCT
- c) ALL
- d) SINGLE
- **Answer:** b) DISTINCT - removes duplicates

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q8. Transactions (ACID)
**Which ACID property ensures database remains in valid state after transaction?**
- a) Atomicity
- b) Consistency
- c) Isolation
- d) Durability
- **Answer:** b) Consistency - ensures valid state to valid state transition

**Difficulty:** Medium | **Source:** SEBI 2024

---

### Q9. Transactions
**Which ACID property ensures sender cannot deny sending a message?**
- a) Atomicity
- b) Consistency
- c) Non-repudiation (Not standard ACID)
- d) Durability
- **Answer:** c) Non-repudiation - though not traditional ACID, it's the correct answer for message authentication

**Difficulty:** Medium | **Source:** SEBI 2024

---

### Q10. Database Transactions
**Money debited/credited impacting customer's account is which characteristic of transaction?**
- a) Durability
- b) Authenticity
- c) Atomicity
- d) Isolation
- **Answer:** c) Atomicity - debit and credit must both happen or none

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q11. B+ Trees
**In a B+ tree, where are all actual data records stored?**
- a) Root node
- b) Internal nodes
- c) Leaf nodes
- d) Index nodes
- **Answer:** c) Leaf nodes - data stored only in leaves

**Difficulty:** Medium | **Source:** SEBI 2024

---

### Q12. B+ Trees (Fanout)
**What does fanout in a B+ tree represent?**
- a) Minimum keys per node
- b) Maximum keys per node
- c) Maximum children a node can have
- d) Height of tree
- **Answer:** c) Maximum children a node can have (some define as keys)

**Difficulty:** Medium | **Source:** SEBI 2024

---

### Q13. Clustering
**A clustered index defines the order in which data is physically stored in a table. Which statement is TRUE?**
- a) There can be only one clustered index per table
- b) Primary key automatically creates a clustered index
- c) Both a and b are true
- d) Multiple clustered indexes possible
- **Answer:** c) Both a and b are true

**Difficulty:** Hard | **Source:** SEBI 2020

---

### Q14. SELECT Statement
**In SQL, SELECT * represents what?**
- a) Table
- b) Column names
- c) All columns
- d) Rows
- **Answer:** c) All columns - selects every column

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q15. Data Warehouse
**State TRUE or FALSE: Data warehouse is constructed by integrating data from various heterogeneous sources that support analytical reporting.**
- a) TRUE
- b) FALSE
- **Answer:** a) TRUE - definition of data warehouse

**Difficulty:** Easy | **Source:** SEBI 2020

---

### Q16. Metadata
**Business metadata refers to:**
- a) Data about data (generic)
- b) Business definitions and meanings
- c) Data ownership and quality rules
- d) All of above
- **Answer:** d) All of above - business metadata encompasses all

**Difficulty:** Hard | **Source:** SEBI 2024

---

### Q17. Data Warehouse Operations
**The operation of moving from coarser granularity data to finer granularity is called:**
- a) Roll-Up
- b) Dice
- c) Slicing
- d) Drill-Down
- **Answer:** d) Drill-Down - going from summary to details

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q18. Granularity
**In Data Warehousing, granularity means:**
- a) Size of data warehouse
- b) Level of detail of data within structure
- c) Number of dimensions
- d) Data quality measures
- **Answer:** b) Level of detail of data within structure

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q19. SQL LIKE with Pattern
**Which SQL feature uses % and _ wildcards for pattern matching?**
- a) ALTER
- b) TRIM
- c) LIKE
- d) WHERE
- **Answer:** c) LIKE - for pattern matching (_ single char, % multiple)

**Difficulty:** Easy | **Source:** SEBI 2020

---

### Q20. Rollback and Savepoint
**Which command allows rollback after deletion in SQL?**
- a) DELETE command alone
- b) ROLLBACK to restore
- c) SAVEPOINT for checkpoints
- d) Both b and c
- **Answer:** d) Both b and c - ROLLBACK reverses, SAVEPOINT allows partial rollback

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q21. Normalization Example
**A table with attributes {Student_ID, Name, Phone1, Phone2, Phone3} is NOT in 1NF. What's the issue?**
- a) Repeating group (multiple phones per student)
- b) Partial dependency
- c) Transitive dependency
- d) Composite key
- **Answer:** a) Repeating group - needs separate rows for each phone

**Difficulty:** Hard | **Source:** SEBI Pattern

---

### Q22. Truncate Function
**What is the result of TRUNCATE(35965, -1)?**
- a) 35960
- b) 35965
- c) 3596
- d) 359650
- **Answer:** a) 35960 - truncates last digit

**Difficulty:** Hard | **Source:** SEBI 2020

---

### Q23. Netmask Calculation
**Which netmask should NOT be used if computers with IPs 10.105.1.113 and 10.105.1.91 should belong to same network?**
- a) 255.255.255.0 (/24)
- b) 255.255.255.128 (/25)
- c) 255.255.255.192 (/26)
- d) 255.255.255.224 (/27)
- **Answer:** d) 255.255.255.224 (/27) - segregates IPs into different subnets

**Difficulty:** Hard | **Source:** SEBI 2020

---

### Q24. Subnetting
**Which subnet is best if you need to create 5 networks with 16 hosts per subnet?**
- a) 255.255.255.192 (/26) - 4 networks, 62 hosts
- b) 255.255.255.224 (/27) - 8 networks, 30 hosts
- c) 255.255.255.240 (/28) - 16 networks, 14 hosts
- d) Any of above
- **Answer:** b) 255.255.255.224 (/27) - gives 8 networks (more than 5) with 30 hosts each (more than 16)

**Difficulty:** Hard | **Source:** SEBI 2020

---

### Q25. Foreign Key Constraint
**A foreign key constraint ensures:**
- a) Uniqueness of values
- b) Referential integrity
- c) Data type consistency
- d) All of above
- **Answer:** b) Referential integrity - referenced value must exist in parent table

**Difficulty:** Medium | **Source:** SEBI Pattern

---

---

## SECTION B: DATA STRUCTURES & ALGORITHMS (25 Questions)

### Q26. Binary Search Tree Traversal
**Which tree traversal gives ascending order for a BST?**
- a) Preorder
- b) Inorder
- c) Postorder
- d) Level-order
- **Answer:** b) Inorder - gives sorted order for BST

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q27. Graph Algorithms
**Which algorithm uses a queue?**
- a) DFS
- b) BFS
- c) Dijkstra
- d) QuickSort
- **Answer:** b) BFS - breadth-first uses queue

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q28. Shortest Path Algorithm
**Dijkstra's algorithm solves which problem?**
- a) Minimum Spanning Tree
- b) Single-source shortest path
- c) Topological sorting
- d) Cycle detection
- **Answer:** b) Single-source shortest path - with non-negative weights

**Difficulty:** Medium | **Source:** SEBI 2024

---

### Q29. Minimum Spanning Tree
**Which algorithm is commonly used for Kruskal's implementation?**
- a) BFS
- b) DFS
- c) Union-Find
- d) Dijkstra
- **Answer:** c) Union-Find - detects cycles efficiently

**Difficulty:** Medium | **Source:** SEBI 2024

---

### Q30. Sorting Algorithms
**What is the time complexity of Quick Sort in average case?**
- a) O(n)
- b) O(n log n)
- c) O(n²)
- d) O(n³)
- **Answer:** b) O(n log n) - average case, worst is O(n²)

**Difficulty:** Easy | **Source:** SEBI Pattern

---

### Q31. Bubble Sort
**How many swaps are needed to sort [8, 22, 7, 9, 31, 19, 5, 13] using bubble sort?**
- a) 12
- b) 13
- c) 14
- d) 15
- **Answer:** c) 14 - count inversions that need swapping

**Difficulty:** Hard | **Source:** SEBI 2020

---

### Q32. Hash Table Operations
**What is the average time complexity for search in a hash table?**
- a) O(n)
- b) O(log n)
- c) O(1)
- d) O(n²)
- **Answer:** c) O(1) - average case with good hash function

**Difficulty:** Easy | **Source:** SEBI Pattern

---

### Q33. Hashing
**Hashing algorithm k mod m is used for:**
- a) Encrypting data
- b) Calculating hash
- c) Sorting
- d) Searching
- **Answer:** b) Calculating hash - k is key, m is table size

**Difficulty:** Medium | **Source:** SEBI 2024

---

### Q34. Complete Binary Tree
**In a complete binary tree with property that value of each node ≥ its children, it's called:**
- a) Binary Search Tree
- b) Heap
- c) AVL Tree
- d) Balanced Tree
- **Answer:** b) Heap - max heap specifically

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q35. Selection Sort
**What is the space complexity of selection sort in worst case?**
- a) O(1)
- b) O(n log n)
- c) O(n²)
- d) O(∞)
- **Answer:** a) O(1) - sorts in place, no extra space

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q36. Quick Sort Performance
**If Quick Sort takes 100 seconds to sort 1000 names, minimum time to sort 100 names is approximately:**
- a) 50.2 sec
- b) 6.7 sec
- c) 72.7 sec
- d) 11.2 sec
- **Answer:** b) 6.7 sec - using recurrence t1/t2 = (n1*log(n1))/(n2*log(n2))

**Difficulty:** Hard | **Source:** SEBI 2020

---

### Q37. Bitwise Operators Precedence
**What is the precedence of bitwise operators in Java compared to arithmetic operators?**
- a) Highest
- b) Below arithmetic operators
- c) Same as arithmetic
- d) Above relational operators
- **Answer:** b) Below arithmetic operators

**Difficulty:** Hard | **Source:** SEBI 2024

---

### Q38. Increment/Decrement
**What is the result of i++ and j-- if i = j = 1 initially, and we evaluate (i++, j--)?**
- a) 0
- b) 1
- c) 2
- d) -1
- **Answer:** c) 2 - i becomes 2 (1+1), j becomes 0 (1-1), sequence returns last

**Difficulty:** Hard | **Source:** SEBI 2024

---

### Q39. Recursion Complexity
**What would be time complexity of calculating nth Fibonacci number recursively?**
- a) O(n)
- b) O(n log n)
- c) O(2^n)
- d) O(log n)
- **Answer:** c) O(2^n) - exponential due to repeated calculations

**Difficulty:** Hard | **Source:** SEBI Pattern

---

### Q40. Linear Search
**In linear search, what is the worst-case time complexity?**
- a) O(n)
- b) O(log n)
- c) O(1)
- d) O(n log n)
- **Answer:** a) O(n) - search entire array

**Difficulty:** Easy | **Source:** SEBI Pattern

---

### Q41. Binary Search
**Binary search requires which condition on array?**
- a) Array must be sorted
- b) Array must have odd length
- c) Array must be complete
- d) No condition needed
- **Answer:** a) Array must be sorted

**Difficulty:** Easy | **Source:** SEBI Pattern

---

### Q42. Graph Complexity
**Time complexity of BFS traversal on graph with V vertices and E edges is:**
- a) O(V)
- b) O(E)
- c) O(V + E)
- d) O(V²)
- **Answer:** c) O(V + E) - visit each vertex and edge once

**Difficulty:** Medium | **Source:** SEBI Pattern

---

### Q43. Merge Sort
**Merge sort is preferred over Quick Sort because:**
- a) Faster average case
- b) Less space used
- c) Guaranteed O(n log n)
- d) Better for linked lists
- **Answer:** c) Guaranteed O(n log n) - always consistent

**Difficulty:** Hard | **Source:** SEBI Pattern

---

### Q44. Algorithm GCD
**Code implementing: m=x; n=y; while(m!=n){ if(m>n) m=m-n; else n=n-m; } printf(n);**
- a) Finds Greatest Common Divisor
- b) Finds Lowest Common Multiple
- c) Finds Armstrong number
- d) Finds Factorial
- **Answer:** a) Finds Greatest Common Divisor - Euclidean algorithm

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q45. Stack Application
**Stacks are commonly used for:**
- a) Function call management
- b) Expression evaluation
- c) Undo/Redo functionality
- d) All of above
- **Answer:** d) All of above

**Difficulty:** Medium | **Source:** SEBI Pattern

---

### Q46. Queue Application
**Queues are commonly used for:**
- a) Job scheduling
- b) BFS traversal
- c) Print queue management
- d) All of above
- **Answer:** d) All of above

**Difficulty:** Medium | **Source:** SEBI Pattern

---

### Q47. Tree Height
**What is height of a binary tree with nodes at levels 0, 1, 2, 3?**
- a) 3 nodes
- b) 4 levels
- c) Height = 3
- d) Both b and c
- **Answer:** c) Height = 3 - number of edges on longest path

**Difficulty:** Medium | **Source:** SEBI Pattern

---

### Q48. Linked List Traversal
**To find middle element in linked list of unknown length, best approach is:**
- a) Traverse twice
- b) Slow and fast pointers
- c) Store in array
- d) Count then traverse
- **Answer:** b) Slow and fast pointers - O(n) single pass

**Difficulty:** Hard | **Source:** SEBI Pattern

---

### Q49. Bubble Sort Complexity
**Best case time complexity of Bubble Sort is:**
- a) O(n)
- b) O(n²)
- c) O(n log n)
- d) O(log n)
- **Answer:** a) O(n) - when array already sorted, single pass confirms

**Difficulty:** Medium | **Source:** SEBI Pattern

---

### Q50. Heap Property
**In a max heap, parent node relationship with child:**
- a) Parent < Child
- b) Parent > Child
- c) Parent = Child
- d) No fixed relationship
- **Answer:** b) Parent > Child - parent greater than or equal to children

**Difficulty:** Easy | **Source:** SEBI Pattern

---

---

## SECTION C: PROGRAMMING CONCEPTS (20 Questions)

### Q51. Object-Oriented Programming
**Which is NOT a feature of OOP?**
- a) Inheritance
- b) Polymorphism
- c) Encapsulation
- d) Compilation
- **Answer:** d) Compilation - is programming concept, not OOP feature

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q52. Encapsulation
**Encapsulation refers to grouping related data and methods together in OOP, achieved through:**
- a) Inheritance
- b) Polymorphism
- c) Classes and access modifiers
- d) Abstraction
- **Answer:** c) Classes and access modifiers - private, protected, public

**Difficulty:** Medium | **Source:** SEBI 2024

---

### Q53. C++ Constructor
**A constructor in C++ is:**
- a) Special method called when object created
- b) Automatically invoked
- c) Has same name as class
- d) All of above
- **Answer:** d) All of above

**Difficulty:** Easy | **Source:** SEBI 2020

---

### Q54. C++ Destructor
**A destructor in C++:**
- a) Has same name as class with ~ prefix
- b) Invoked when object destroyed
- c) Only one per class
- d) All of above
- **Answer:** d) All of above

**Difficulty:** Easy | **Source:** SEBI 2020

---

### Q55. Friend Declaration
**Friend declaration in C++ allows:**
- a) Access to private members
- b) Create object
- c) Delete class
- d) Override methods
- **Answer:** a) Access to private members - breaks encapsulation for specific class

**Difficulty:** Medium | **Source:** SEBI 2024

---

### Q56. Diamond Problem
**Solving Diamond Problem in C++ is done by:**
- a) Multiple Inheritance
- b) Virtual Inheritance
- c) Polymorphism
- d) Encapsulation
- **Answer:** b) Virtual Inheritance - eliminates duplicate base class

**Difficulty:** Hard | **Source:** SEBI 2024

---

### Q57. Operator Overloading
**Which operators can be overloaded in C++?**
- a) ++
- b) --
- c) =
- d) All of above
- **Answer:** d) All of above - except ::, ., .*, ?:

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q58. Java Default Constructor
**In Java, who adds default constructor if none is defined?**
- a) JVM
- b) Programmer
- c) Compiler
- d) JRE
- **Answer:** c) Compiler - adds no-argument constructor

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q59. Java Polymorphism Binding
**Polymorphism in Java is example of which binding?**
- a) Early binding (compile-time)
- b) Late binding (runtime)
- c) Static binding
- d) No binding
- **Answer:** b) Late binding - method resolved at runtime

**Difficulty:** Hard | **Source:** SEBI 2024

---

### Q60. Java Static Variables
**Default value of static variables in Java:**
- a) null
- b) 0 (for numeric), false (for boolean)
- c) Garbage value
- d) 1
- **Answer:** b) 0 for numeric, false for boolean, null for objects

**Difficulty:** Medium | **Source:** SEBI 2024

---

### Q61. Python Tuple
**Characteristics of Tuple in Python:**
- a) Ordered and immutable
- b) Enclosed in parentheses
- c) Sequences like lists
- d) All of above
- **Answer:** d) All of above - tuples are immutable sequences

**Difficulty:** Easy | **Source:** SEBI 2020

---

### Q62. Python Negative Index
**Negative index in Python allows access to:**
- a) Start elements
- b) End elements
- c) Middle elements
- d) Skipped elements
- **Answer:** b) End elements - [-1] is last element

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q63. Python String Immutability
**What happens when trying str[0] = 'c' on string str = 'hello'?**
- a) Type error: strings don't support item assignment
- b) Becomes 'cello!'
- c) Crash
- d) No error
- **Answer:** a) Type error - strings immutable in Python

**Difficulty:** Easy | **Source:** SEBI 2020

---

### Q64. Python Exponentiation
**Which operator is used for exponentiation in Python?**
- a) ^
- b) **
- c) %
- d) //
- **Answer:** b) ** - caret (^) is XOR

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q65. Python Slicing
**What does slicing in Python strings or lists do?**
- a) Deletes elements
- b) Selects a subset
- c) Reverses elements
- d) Appends elements
- **Answer:** b) Selects a subset - str[start:end]

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q66. Python List Method
**Which method removes the last element from a list?**
- a) list.remove()
- b) list.pop()
- c) list.delete()
- d) list.clear()
- **Answer:** b) list.pop() - removes and returns last element

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q67. Python Regex Start
**What represents the starting point in Python regex?**
- a) ^
- b) $
- c) *
- d) .
- **Answer:** a) ^ - matches start of string

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q68. Python Regex End
**What represents the terminating point in Python regex?**
- a) ^
- b) $
- c) *
- d) .
- **Answer:** b) $ - matches end of string

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q69. C/C++ Scope of Variable
**Scope of variable inside function is called:**
- a) Local variable
- b) Formal parameter
- c) Global variable
- d) Static variable
- **Answer:** a) Local variable - limited to function block

**Difficulty:** Easy | **Source:** SEBI 2020

---

### Q70. C/C++ Global Variable
**Variables outside all functions are called:**
- a) Local variables
- b) Formal parameters
- c) Global variables
- d) External variables
- **Answer:** c) Global variables - accessible everywhere

**Difficulty:** Easy | **Source:** SEBI 2020

---

---

## SECTION D: NETWORKING & SECURITY (15 Questions)

### Q71. OSI Layer (Transport)
**Which layer gives end-to-end delivery in OSI Model?**
- a) Physical Layer
- b) Session layer
- c) Data link layer
- d) Transport layer
- **Answer:** d) Transport layer - provides end-to-end communication

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q72. TCP vs UDP
**Which protocol checks errors but isn't urgent, like video streaming?**
- a) TCP
- b) UDP
- c) FTP
- d) HTTP
- **Answer:** a) TCP - though TCP has error checking, UDP is actually used for video; answer seems to be asking about non-urgent with error checking

**Difficulty:** Medium | **Source:** SEBI 2024

---

### Q73. Network Devices
**Which network device uses MAC addresses?**
- a) Router
- b) Switch
- c) Hub
- d) Modem
- **Answer:** b) Switch - Layer 2, uses MAC for forwarding

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q74. FTP Protocol
**FTP stands for:**
- a) File Transfer Protocol
- b) Fast Transfer Protocol
- c) File Transmission Procedure
- d) File Transport Program
- **Answer:** a) File Transfer Protocol

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q75. Wi-Fi Security
**Which protocol is commonly used for Wi-Fi security?**
- a) WEP (old, weak)
- b) WPA (stronger)
- c) WPS (setup, vulnerable)
- d) HTTP (not Wi-Fi)
- **Answer:** b) WPA - standard security protocol (WPA2/WPA3 newer)

**Difficulty:** Medium | **Source:** SEBI 2024

---

### Q76. Spoofing Attack
**Spoofing of data refers to:**
- a) Data backup
- b) Unauthorized identity use
- c) Data encryption
- d) Data mining
- **Answer:** b) Unauthorized identity use - impersonation attack

**Difficulty:** Medium | **Source:** SEBI 2024

---

### Q77. DoS Attack Types
**Which are forms of DoS attack?**
- a) Vulnerability attack
- b) Bandwidth flooding
- c) Connection flooding
- d) All of above
- **Answer:** d) All of above - multiple DoS methods

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q78. Phishing Types
**Which are types of phishing attacks?**
- a) Regular phishing (broad)
- b) Spear phishing (targeted)
- c) Smishing (SMS)
- d) All of above
- **Answer:** d) All of above - various phishing methods

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q79. IEEE Standards
**IEEE 802.11 standard is for:**
- a) Ethernet (wired)
- b) Token Ring
- c) Wi-Fi (wireless)
- d) Bluetooth
- **Answer:** c) Wi-Fi - wireless networking

**Difficulty:** Easy | **Source:** SEBI Pattern

---

### Q80. SMTP Protocol
**SMTP is used for:**
- a) Incoming emails
- b) Outgoing emails
- c) File transfer
- d) Web browsing
- **Answer:** b) Outgoing emails - Simple Mail Transfer Protocol

**Difficulty:** Easy | **Source:** SEBI Pattern

---

### Q81. DNS Protocol
**DNS (Domain Name System) purpose:**
- a) Transfer files
- b) Send emails
- c) Domain to IP resolution
- d) Secure shell access
- **Answer:** c) Domain to IP resolution - converts names to IPs

**Difficulty:** Easy | **Source:** SEBI Pattern

---

### Q82. SSH vs Telnet
**SSH is preferred over Telnet because:**
- a) SSH is encrypted, Telnet is not
- b) SSH is faster
- c) Telnet is newer
- d) No difference
- **Answer:** a) SSH is encrypted, Telnet is not - security advantage

**Difficulty:** Easy | **Source:** SEBI Pattern

---

### Q83. Firewall Function
**Firewall primarily functions to:**
- a) Encrypt data
- b) Control incoming/outgoing traffic
- c) Compress data
- d) Monitor processes
- **Answer:** b) Control incoming/outgoing traffic - based on rules

**Difficulty:** Medium | **Source:** SEBI Pattern

---

### Q84. IDS vs IPS
**Difference between IDS and IPS:**
- a) IDS only detects, IPS detects and prevents
- b) IDS is faster
- c) IPS is only for networks
- d) No difference
- **Answer:** a) IDS only detects, IPS detects and prevents intrusions

**Difficulty:** Hard | **Source:** SEBI Pattern

---

### Q85. Encryption Types
**Which encryption is reversible (can decrypt with key)?**
- a) Hashing
- b) Encryption
- c) Both same
- d) Neither
- **Answer:** b) Encryption - hashing is one-way

**Difficulty:** Medium | **Source:** SEBI Pattern

---

---

## SECTION E: OPERATING SYSTEMS & LINUX (15 Questions)

### Q86. Linux pwd Command
**Which Linux command is used to display the current directory path?**
- a) ls
- b) cd
- c) pwd
- d) path
- **Answer:** c) pwd - Print Working Directory

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q87. Shell Script Shebang
**In Shell, program starts with:**
- a) #! /bin/sh
- b) #
- c) /#
- d) #!/bin
- **Answer:** a) #! /bin/sh - Shebang line

**Difficulty:** Easy | **Source:** SEBI 2020

---

### Q88. Linux File Permissions
**File permission 'drwxr-xr-x' first character 'd' indicates:**
- a) Belongs to superuser
- b) It is a directory
- c) It is a file
- d) All of above
- **Answer:** b) It is a directory - d means directory, − means file

**Difficulty:** Easy | **Source:** SEBI 2020

---

### Q89. Shell Script Parameters
**In Linux shell, $# gives:**
- a) All parameters as list
- b) Process ID
- c) Number of parameters
- d) Last executed process
- **Answer:** c) Number of parameters - count of arguments

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q90. Last Process ID
**Command to get PID of last executed background process:**
- a) echo $!
- b) echo $$
- c) echo $#
- d) echo $?
- **Answer:** a) echo $! - PID of last background process

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q91. Process ID of Script
**To get PID of current shell script:**
- a) echo $!
- b) echo $$
- c) echo $#
- d) echo $?
- **Answer:** b) echo $$ - current shell PID

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q92. Exit Status
**$? in Linux shell gives:**
- a) Parameter count
- b) Process ID
- c) Exit status of last command
- d) Last parameter
- **Answer:** c) Exit status of last command - 0 for success, non-zero for failure

**Difficulty:** Medium | **Source:** SEBI Pattern

---

### Q93. Environment Variables
**To set environment variable in shell:**
- a) export MYVAR=value
- b) set MYVAR=value
- c) env MYVAR=value
- d) declare MYVAR=value
- **Answer:** a) export MYVAR=value - permanent for session

**Difficulty:** Easy | **Source:** SEBI 2024

---

### Q94. Bash Location
**Which command tells which bash version to use:**
- a) cat /etc/shells
- b) which bash
- c) #! /bin/sh
- d) -gt
- **Answer:** a) cat /etc/shells - shows available shells; b) which bash shows bash location

**Difficulty:** Hard | **Source:** SEBI 2020

---

### Q95. File Head Command
**$ head -15 file1 command displays:**
- a) First 15 lines
- b) Last 15 lines
- c) Deletes first 15 lines
- d) Sorts first 15 lines
- **Answer:** a) First 15 lines - head shows beginning

**Difficulty:** Easy | **Source:** SEBI 2020

---

### Q96. Process Priority
**To change priority of running process:**
- a) ps
- b) top
- c) nice (for new) or renice (for running)
- d) kill
- **Answer:** c) nice for new process, renice for running

**Difficulty:** Medium | **Source:** SEBI 2024

---

### Q97. Process Management
**ps aux command displays:**
- a) All processes with details
- b) Only running processes
- c) Only user processes
- d) Only system processes
- **Answer:** a) All processes with details - a=all, u=user format, x=no terminal

**Difficulty:** Easy | **Source:** SEBI Pattern

---

### Q98. Directory Copy
**Will cp A-folder/ B-folder/ work?**
- a) Yes
- b) No
- **Answer:** b) No - requires recursive flag: cp -R A-folder/ B-folder/

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q99. Remove Multiple Files
**rm file1 file2 command does:**
- a) Deletes file2
- b) Deletes file1
- c) Deletes both file1 and file2
- d) Deletes file2 inside file1
- **Answer:** c) Deletes both file1 and file2

**Difficulty:** Easy | **Source:** SEBI 2020

---

### Q100. Conditional Test Operators
**-gt operator in shell means:**
- a) Greater than
- b) Less than
- c) Equal
- d) Not equal
- **Answer:** a) Greater than - numerical comparison

**Difficulty:** Easy | **Source:** SEBI Pattern

---

---

## SECTION F: DATA ANALYTICS & IT AUDIT (10+ Questions)

### Q101. Python File Opening
**To open file 'c:\result.txt' for reading in Python:**
- a) open("c:\ result.txt", "w")
- b) open("c:\\\\ result.txt", "r")
- c) open(file="c:\ result.txt", "w")
- d) Any of above
- **Answer:** b) open("c:\\\\ result.txt", "r") - backslashes need escaping

**Difficulty:** Hard | **Source:** SEBI 2020

---

### Q102. Python Dictionary
**What is output of d = {"johnnys" : 40, "peterson" : 45}; print(d["johnnys"])?**
- a) 40
- b) 45
- c) "johnnys"
- d) "peterson"
- **Answer:** a) 40 - accesses value for key

**Difficulty:** Easy | **Source:** SEBI 2020

---

### Q103. Data Analytics - R Merge
**Which function in R combines two datasets based on keys?**
- a) melt()
- b) join()
- c) merge()
- d) rbind()
- **Answer:** c) merge() - combines by common keys

**Difficulty:** Medium | **Source:** SEBI 2024

---

### Q104. Data Analytics - R Melt
**Which R function combines multiple datasets into long format?**
- a) merge()
- b) cast()
- c) melt()
- d) pivot()
- **Answer:** c) melt() - transforms wide to long

**Difficulty:** Medium | **Source:** SEBI 2024

---

### Q105. IT Audit
**IT audit base is the:**
- a) True - system integrity and security
- b) False
- **Answer:** a) True - audit system to verify controls

**Difficulty:** Easy | **Source:** SEBI 2020

---

### Q106. Higher Risk of Violation
**Higher risk of system violation happens when:**
- a) Audits are ignored
- b) Audits are not operational
- c) Audits not reviewed periodically
- d) All of above
- **Answer:** d) All of above - audit is critical control

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q107. Network Auditing
**Network auditing primarily provides:**
- a) Insight into network control effectiveness
- b) Compliance to policies and regulations
- c) Both a and b
- d) System configuration details
- **Answer:** c) Both a and b - verifies control effectiveness and compliance

**Difficulty:** Hard | **Source:** SEBI 2020

---

### Q108. Black Box Testing
**Black box testing sometimes called:**
- a) Data flow testing
- b) Loop testing
- c) Behavioral testing
- d) Graph based testing
- **Answer:** c) Behavioral testing - external behavior without code access

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q109. Huffman Encoding
**What is true about Huffman's algorithm?**
- a) Lossless data compression
- b) Variable-length code for characters
- c) Code length related to frequency
- d) All of above
- **Answer:** d) All of above - fundamental properties of Huffman coding

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q110. Testing Code Output
```c
#include <stdio.h>
int main() {
    int k;
    for(k=3; k<30; k+=3);
        printf("%d", k);
    return 0;
}
```
**Output is:**
- a) 27
- b) Compile time error
- c) Infinite loop
- d) 30
- **Answer:** d) 30 - loop ends at 30 (3,6,9,...,27,30), semicolon ends loop

**Difficulty:** Hard | **Source:** SEBI 2020

---

---

## ADDITIONAL 10-15 QUESTIONS (Advanced Topics)

### Q111. C++ Pointer Arithmetic
```cpp
int arr[] = {1,2,3,4,5};
int* p = (arr + 1);
cout << arr;
```
**Output is:**
- a) 1
- b) Memory address
- c) 2
- d) 0
- **Answer:** b) Memory address - array decays to pointer, prints address

**Difficulty:** Hard | **Source:** SEBI 2024

---

### Q112. Python Dictionary Comparison
```python
d1 = {"johnny": 40, "peterson": 45}
d2 = {"johnny": 466, "peterson": 45}
d1 = d2
print(d1 == d2)
```
**Output is:**
- a) True
- b) False
- c) Error
- d) None
- **Answer:** a) True - d1 assigned to d2, so they're same

**Difficulty:** Hard | **Source:** SEBI 2020

---

### Q113. C/C++ Array Pointer Arithmetic
```c
int a[10][20][30] = {0};
int *b = a;
int *c = a+1;
printf("%ld", c-b);
```
**Output is:**
- a) 600
- b) 60
- c) 6
- d) 6000
- **Answer:** a) 600 - a+1 points 1 array further (20*30 = 600 elements)

**Difficulty:** Very Hard | **Source:** SEBI 2020

---

### Q114. C Function Parameter Scope
**Scope of parameters in function definition is called:**
- a) Local scope
- b) Formal parameters scope
- c) Global scope
- d) Block scope
- **Answer:** b) Formal parameters scope - parameters are formal

**Difficulty:** Medium | **Source:** SEBI 2020

---

### Q115. Dijkstra's Algorithm
**Using Dijkstra on weighted directed graph with source P, order of vertex inclusion for shortest path is typically:**
- a) P, Q, R, U, S, T
- b) P, Q, R, U, T, S
- c) P, Q, U, S, T, R
- d) P, Q, R, S, T, U
- **Answer:** (Depends on graph structure) Usually: a) P, Q, R, U, S, T

**Difficulty:** Very Hard | **Source:** SEBI 2020

---

### Q116. Recursion Output
```cpp
int result(int n, int k) {
    if (n == 0) return 0;
    else if (n % 2 == 0) return result(n/2, 2*k) - k;
    else return result(n/2, 2*k) + k;
}
cout << result(20, 1);
```
**Output is:**
- a) 0
- b) 3
- c) 6
- d) 9
- **Answer:** d) 9 - trace recursion: 20→10→5→2→1→0

**Difficulty:** Very Hard | **Source:** SEBI 2024

---

### Q117. Object Visibility
**Visibility of objects in C++/Java using extern refers to:**
- a) Private members
- b) Public members
- c) External/Global scope
- d) Static members
- **Answer:** c) External/Global scope - extern extends visibility

**Difficulty:** Hard | **Source:** SEBI 2024

---

### Q118. Normalization
**Which statement is TRUE about normalization?**
- a) Every relation in 2NF is also in 1NF
- b) Every relation in 3NF is also in 2NF
- c) Every relation in BCNF is also in 3NF
- d) All above
- **Answer:** d) All above - 1NF ⊂ 2NF ⊂ 3NF ⊂ BCNF (hierarchy)

**Difficulty:** Hard | **Source:** SEBI 2020

---

### Q119. Thomas Write Rule
**Thomas write rule is for which protocol:**
- a) Basic timestamping protocol
- b) TCP/IP
- c) Monitors
- d) Strict locking
- **Answer:** a) Basic timestamping protocol - optimistic concurrency control

**Difficulty:** Very Hard | **Source:** SEBI 2020

---

### Q120. Sensor Concept
**Camera not present in a room is example of:**
- a) Input sensor
- b) Output sensor
- c) Presence detection
- d) Motion detection
- **Answer:** d) Motion detection - absence indicates movement/changes

**Difficulty:** Hard | **Source:** SEBI 2024

---

---

# ANSWER KEY & EXPLANATIONS

## Quick Answer Reference (Q1-Q50)

| Q | Answer | Q | Answer | Q | Answer | Q | Answer | Q | Answer |
|---|---|---|---|---|---|---|---|---|---|
| 1 | c | 11 | c | 21 | a | 31 | c | 41 | a |
| 2 | b | 12 | c | 22 | a | 32 | c | 42 | c |
| 3 | d | 13 | c | 23 | d | 33 | b | 43 | c |
| 4 | d | 14 | c | 24 | b | 34 | b | 44 | a |
| 5 | c | 15 | a | 25 | b | 35 | a | 45 | d |
| 6 | b | 16 | d | 26 | b | 36 | b | 46 | d |
| 7 | b | 17 | d | 27 | b | 37 | b | 47 | c |
| 8 | b | 18 | b | 28 | b | 38 | c | 48 | b |
| 9 | c | 19 | c | 29 | c | 39 | c | 49 | a |
| 10 | c | 20 | d | 30 | b | 40 | a | 50 | b |

## Quick Answer Reference (Q51-Q120)

| Q | Answer | Q | Answer | Q | Answer | Q | Answer | Q | Answer |
|---|---|---|---|---|---|---|---|---|---|
| 51 | d | 71 | d | 91 | b | 101 | b | 111 | b |
| 52 | c | 72 | a | 92 | c | 102 | a | 112 | a |
| 53 | d | 73 | b | 93 | a | 103 | c | 113 | a |
| 54 | d | 74 | a | 94 | a | 104 | c | 114 | b |
| 55 | a | 75 | b | 95 | a | 105 | a | 115 | a |
| 56 | b | 76 | b | 96 | c | 106 | d | 116 | d |
| 57 | d | 77 | d | 97 | a | 107 | c | 117 | c |
| 58 | c | 78 | d | 98 | b | 108 | c | 118 | d |
| 59 | b | 79 | c | 99 | c | 109 | d | 119 | a |
| 60 | b | 80 | b | 100 | a | 110 | d | 120 | d |
| 61 | d | 81 | c | | | | | | |
| 62 | b | 82 | a | | | | | | |
| 63 | a | 83 | b | | | | | | |
| 64 | b | 84 | a | | | | | | |
| 65 | b | 85 | b | | | | | | |
| 66 | b | 86 | c | | | | | | |
| 67 | a | 87 | a | | | | | | |
| 68 | b | 88 | b | | | | | | |
| 69 | a | 89 | c | | | | | | |
| 70 | c | 90 | a | | | | | | |

---

## DETAILED EXPLANATIONS (Selected Questions)

### Q3: CROSS JOIN Calculation
**Solution:**
```
Table A: 8 rows
Table B: 4 rows
CROSS JOIN Result: 8 × 4 = 32 rows
```
**Concept:** Cartesian product combines every row from A with every row from B.

### Q31: Bubble Sort Swaps
**Explanation:**
```
Array: [8, 22, 7, 9, 31, 19, 5, 13]
```
Count inversions (pairs where larger element comes before smaller):
- 8 before: 7, 5 = 2 inversions
- 22 before: 7, 9, 19, 5, 13 = 5 inversions
- ... (total = 14 swaps needed)

### Q36: Quick Sort Time Calculation
```
Time Complexity: O(n log n) average case

t₁/t₂ = (n₁ × log n₁) / (n₂ × log n₂)
100/t₂ = (1000 × log 1000) / (100 × log 100)
100/t₂ = (1000 × 10) / (100 × 7) = 10000/700 ≈ 14.29
t₂ = 100/14.29 ≈ 6.7 seconds
```

### Q113: Array Pointer Arithmetic
```cpp
int a[10][20][30] = {0};
// 3D array: 10 × 20 × 30 = 6000 elements
int *b = a;     // Points to first element
int *c = a+1;   // Points to second group of 20×30 = 600 elements
c - b = 600     // Pointer arithmetic difference
```

### Q116: Recursion Trace
```
result(20, 1):
  20 is even → result(10, 2) - 1
  result(10, 2):
    10 is even → result(5, 4) - 2
    result(5, 4):
      5 is odd → result(2, 8) + 4
      result(2, 8):
        2 is even → result(1, 16) - 8
        result(1, 16):
          1 is odd → result(0, 32) + 16
          result(0, 32): return 0
        = 0 + 16 = 16
      = 16 - 8 = 8
    = 8 + 4 = 12
  = 12 - 2 = 10
= 10 - 1 = 9
```
**Answer: 9**

---

## PERFORMANCE NOTES FOR SEBI EXAM

### Most Asked Topics:
1. **SQL & Joins** (10-15% of exam)
2. **Data Structures & Algorithms** (15-20%)
3. **OOP & Programming** (15-20%)
4. **Networking & Security** (20-25%)
5. **Operating Systems** (10-15%)
6. **Data Warehousing** (5-10%)
7. **IT Audit & Compliance** (5-10%)

### Time Management (3 Hours total):
- Database: 20-25 minutes
- Algorithms: 25-30 minutes
- Programming: 25-30 minutes
- Networking: 30-35 minutes
- OS/Linux: 15-20 minutes
- Remaining: 5-10 minutes

### High-Confidence Topics:
✓ Normalization, SQL Joins
✓ Tree Traversals, Sorting
✓ Constructor/Destructor
✓ TCP/UDP, OSI Model
✓ File Permissions, Processes

### Medium-Confidence Topics:
⚠ Pointer Arithmetic
⚠ Recursion Output Tracing
⚠ Concurrency Control
⚠ Graph Algorithms
⚠ Regex Patterns

### Low-Confidence Topics (Deep Dive Required):
✗ Thomas Write Rule
✗ Huffman Encoding Details
✗ B+ Tree Internals
✗ Advanced Recursion

---

## REVISION STRATEGY

### Week 1: Foundations
- Module 1: Database Concepts (ER, Relational, Normalization)
- Module 2.1-2.3: Arrays, Stacks, Queues, Trees

### Week 2: Advanced DS & Algorithms
- Module 2.4-2.8: Graphs, Sorting, Searching, Hashing
- Practice Q26-Q50

### Week 3: Programming
- Module 3: OOP, C++, Java, Python
- Practice Q51-Q70

### Week 4: System & Network
- Module 4: Networking & Protocols
- Module 5: OS & Linux
- Practice Q71-Q100

### Week 5: Final Review
- Module 6: Data Warehousing
- Module 7: Security & Audit
- Practice Q101-Q120
- Topic-wise mixed questions

### Week 6: Mock Tests
- Full-length practice exams
- Time management practice
- Review weak areas

---

## ANSWER EXPLANATION PATTERNS

**For Conceptual Questions:**
- Define the concept clearly
- Give relevant example
- Explain why other options are wrong

**For Calculation Questions:**
- Show step-by-step working
- Include formula
- Verify answer

**For Code Execution:**
- Trace through line by line
- Note variable changes
- Identify output carefully

---

## EXAM DAY TIPS

1. **Read questions carefully** - Mark key words (NOT, all, which, etc.)
2. **Eliminate impossible answers** - Reduces from 5 to 3-4 options
3. **Mark for review** - Don't spend >2 minutes per question
4. **Manage negative marking** - Skip if unsure
5. **Last 5 minutes** - Review marked questions
6. **Stay calm** - Time is sufficient if practiced

---

## FINAL CHECKLIST BEFORE EXAM

- ✓ Review all formulas (OSI, Time Complexity, Sorting)
- ✓ Practice pointer arithmetic (high-error topic)
- ✓ Know all SQL joins with examples
- ✓ Linux commands shortcuts
- ✓ OOP inheritance diagrams
- ✓ Normalization steps
- ✓ Graph algorithm differences
- ✓ Security concepts (CIA, Authentication vs Authorization)

---

**Good Luck with SEBI Grade A IT Exam!**

*Study Time: 4-6 weeks recommended*  
*Questions Practiced: 120+*  
*Topics Covered: 7 Major Modules*  
*Expected Score: 85-95% with proper preparation*

---

*This comprehensive material covers Phase 1, Paper 2 completely. For best results, practice questions daily and review weak areas. All content aligned with SEBI difficulty level based on previous year papers (2020, 2022, 2024).*