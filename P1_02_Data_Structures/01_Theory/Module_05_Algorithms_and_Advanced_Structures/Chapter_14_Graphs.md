# Chapter 14: Graphs

## 1. Chapter Objective
To understand graph data structures, their representations, traversal algorithms, and applications in modeling complex relationships and networks.

## 2. Syllabus Coverage
* **Topic:** Graphs
* **Module:** 05 (Algorithms and Advanced Structures)

## 3. Conceptual Introduction
A graph is a non-linear data structure consisting of vertices (nodes) connected by edges. Graphs model relationships and connections in real-world systems.

* **The Big Picture:** Graphs are everywhere—social networks, road maps, the internet, molecular structures, and recommendation systems all use graph representations.
* **Real-World Analogy:** A social network is a graph: people are vertices, friendships are edges connecting them. Facebook's "friend of a friend" feature uses graph traversal.

## 4. Core Theory Explanation

### A. Graph Fundamentals

**Definition:** A graph G = (V, E) consists of:
- **V:** Set of vertices (nodes)
- **E:** Set of edges connecting vertices

**Basic Terminology:**

| Term | Definition |
| :--- | :--- |
| **Vertex (Node)** | A fundamental unit representing an entity |
| **Edge** | A connection between two vertices |
| **Adjacent Vertices** | Vertices connected by an edge |
| **Degree** | Number of edges connected to a vertex |
| **Path** | Sequence of vertices connected by edges |
| **Cycle** | Path that starts and ends at the same vertex |
| **Connected Graph** | Path exists between every pair of vertices |

### B. Types of Graphs

**1. Directed Graph (Digraph):**
- Edges have direction (arrows)
- Edge (u, v) ≠ Edge (v, u)
- Example: Twitter follows (A follows B doesn't mean B follows A)

```
    A ───→ B
    ↓      ↓
    C ←─── D
```

**2. Undirected Graph:**
- Edges have no direction
- Edge (u, v) = Edge (v, u)
- Example: Facebook friendships (symmetric)

```
    A ──── B
    │      │
    C ──── D
```

**3. Weighted Graph:**
- Each edge has an associated weight/cost
- Example: Road networks (distances), flight routes (costs)

```
    A ─5─ B
    │     │
    3     2
    │     │
    C ─4─ D
```

**4. Unweighted Graph:**
- All edges have equal weight (or weight = 1)

**5. Cyclic vs. Acyclic:**
- **Cyclic:** Contains at least one cycle
- **Acyclic:** No cycles (DAG = Directed Acyclic Graph)

**6. Connected vs. Disconnected:**
- **Connected:** Path exists between all vertex pairs
- **Disconnected:** At least one vertex unreachable from others

### C. Graph Representation

**Method 1: Adjacency Matrix**

2D array where matrix[i][j] = 1 if edge exists between vertex i and j.

```cpp
// For graph with n vertices
int adjMatrix[n][n];

// Initialize
for (int i = 0; i < n; i++) {
    for (int j = 0; j < n; j++) {
        adjMatrix[i][j] = 0;
    }
}

// Add edge between u and v
void addEdge(int u, int v) {
    adjMatrix[u][v] = 1;
    adjMatrix[v][u] = 1;  // For undirected graph
}

// Check if edge exists
bool hasEdge(int u, int v) {
    return adjMatrix[u][v] == 1;
}
```

**Characteristics:**
- Space: O(V²)
- Edge lookup: O(1)
- Add edge: O(1)
- Get all neighbors: O(V)
- Good for dense graphs

**Example:**
```
Graph:      A─B     Adjacency Matrix:
            │ │         A  B  C  D
            C─D       A[0  1  1  0]
                      B[1  0  0  1]
                      C[1  0  0  1]
                      D[0  1  1  0]
```

**Method 2: Adjacency List**

Array of lists. Each vertex has a list of its neighbors.

```cpp
#include <vector>
#include <list>
using namespace std;

class Graph {
private:
    int V;  // Number of vertices
    vector<list<int>> adj;  // Adjacency lists
    
public:
    Graph(int V) {
        this->V = V;
        adj.resize(V);
    }
    
    void addEdge(int u, int v) {
        adj[u].push_back(v);
        adj[v].push_back(u);  // For undirected graph
    }
    
    void printGraph() {
        for (int v = 0; v < V; v++) {
            cout << "Vertex " << v << ": ";
            for (int neighbor : adj[v]) {
                cout << neighbor << " ";
            }
            cout << endl;
        }
    }
};
```

**Characteristics:**
- Space: O(V + E)
- Edge lookup: O(degree)
- Add edge: O(1)
- Get all neighbors: O(degree)
- Good for sparse graphs

**Example:**
```
Graph:      A─B     Adjacency List:
            │ │     A → [B, C]
            C─D     B → [A, D]
                    C → [A, D]
                    D → [B, C]
```

### D. Graph Traversal Algorithms

**1. Breadth-First Search (BFS)**

**Concept:** Explore neighbors level by level using a queue.

**Algorithm:**
1. Start from source vertex
2. Mark it visited and enqueue
3. While queue not empty:
   - Dequeue vertex
   - Visit all unvisited neighbors
   - Mark them visited and enqueue

```cpp
void BFS(int start) {
    vector<bool> visited(V, false);
    queue<int> q;
    
    visited[start] = true;
    q.push(start);
    
    cout << "BFS Traversal: ";
    while (!q.empty()) {
        int vertex = q.front();
        q.pop();
        cout << vertex << " ";
        
        for (int neighbor : adj[vertex]) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                q.push(neighbor);
            }
        }
    }
    cout << endl;
}
```

**Time Complexity:** O(V + E)
**Space Complexity:** O(V)

**Applications:**
- Shortest path in unweighted graph
- Level-order traversal
- Finding connected components
- Social network analysis (friend suggestions)

**2. Depth-First Search (DFS)**

**Concept:** Explore as deep as possible before backtracking, using a stack (or recursion).

**Algorithm:**
1. Start from source vertex
2. Mark it visited
3. Recursively visit all unvisited neighbors

```cpp
void DFSUtil(int v, vector<bool>& visited) {
    visited[v] = true;
    cout << v << " ";
    
    for (int neighbor : adj[v]) {
        if (!visited[neighbor]) {
            DFSUtil(neighbor, visited);
        }
    }
}

void DFS(int start) {
    vector<bool> visited(V, false);
    cout << "DFS Traversal: ";
    DFSUtil(start, visited);
    cout << endl;
}
```

**Time Complexity:** O(V + E)
**Space Complexity:** O(V) - recursion stack

**Applications:**
- Cycle detection
- Topological sorting
- Path finding
- Maze solving
- Connected components

### E. Advanced Graph Algorithms

**1. Cycle Detection in Undirected Graph (DFS-based)**

```cpp
bool isCyclicUtil(int v, vector<bool>& visited, int parent) {
    visited[v] = true;
    
    for (int neighbor : adj[v]) {
        if (!visited[neighbor]) {
            if (isCyclicUtil(neighbor, visited, v))
                return true;
        }
        else if (neighbor != parent) {
            return true;  // Cycle detected
        }
    }
    return false;
}

bool isCyclic() {
    vector<bool> visited(V, false);
    
    for (int i = 0; i < V; i++) {
        if (!visited[i]) {
            if (isCyclicUtil(i, visited, -1))
                return true;
        }
    }
    return false;
}
```

**2. Connected Components**

```cpp
void DFSForComponents(int v, vector<bool>& visited) {
    visited[v] = true;
    cout << v << " ";
    
    for (int neighbor : adj[v]) {
        if (!visited[neighbor]) {
            DFSForComponents(neighbor, visited);
        }
    }
}

void connectedComponents() {
    vector<bool> visited(V, false);
    int count = 0;
    
    for (int v = 0; v < V; v++) {
        if (!visited[v]) {
            cout << "Component " << ++count << ": ";
            DFSForComponents(v, visited);
            cout << endl;
        }
    }
}
```

## 5. Definitions & Key Terminology

| Term | Definition |
| :--- | :--- |
| **Graph** | Non-linear data structure with vertices and edges. |
| **Vertex** | A node in the graph representing an entity. |
| **Edge** | A connection between two vertices. |
| **Degree** | Number of edges connected to a vertex. |
| **In-degree** | Number of incoming edges (directed graph). |
| **Out-degree** | Number of outgoing edges (directed graph). |
| **Path** | Sequence of vertices where each adjacent pair is connected by an edge. |
| **Cycle** | Path that starts and ends at the same vertex. |
| **Connected** | Every vertex is reachable from every other vertex. |
| **DAG** | Directed Acyclic Graph (no cycles). |

## 6. Visual Learning 🎨

### 📊 Diagram 1: Graph Types

```
Undirected Graph:        Directed Graph:
    A ──── B               A ───→ B
    │      │               ↓      ↓
    C ──── D               C ←─── D

Weighted Graph:          Cyclic Graph:
    A ─5─ B                A ──── B
    │     │                │ ↖    │
    3     2                C ──── D
    │     │                (A-C-D-B-A forms cycle)
    C ─4─ D
```

### 📊 Diagram 2: BFS vs DFS Traversal

```
Graph:
        1
       /│\
      2 3 4
     /│   │
    5 6   7

BFS from 1: 1 → 2 → 3 → 4 → 5 → 6 → 7
(Level by level)

DFS from 1: 1 → 2 → 5 → 6 → 3 → 4 → 7
(Deep first, then backtrack)
```

### 📊 Table 1: Adjacency Matrix vs Adjacency List

| Feature | Adjacency Matrix | Adjacency List |
| :--- | :--- | :--- |
| **Space** | O(V²) | O(V + E) |
| **Check Edge** | O(1) | O(degree) |
| **Add Edge** | O(1) | O(1) |
| **List Neighbors** | O(V) | O(degree) |
| **Best For** | Dense graphs | Sparse graphs |
| **Memory Waste** | High for sparse | Low |

### 📊 Table 2: BFS vs DFS

| Feature | BFS | DFS |
| :--- | :--- | :--- |
| **Data Structure** | Queue | Stack/Recursion |
| **Order** | Level by level | Deep first |
| **Time** | O(V + E) | O(V + E) |
| **Space** | O(V) | O(V) |
| **Shortest Path** | Yes (unweighted) | No |
| **Applications** | Level traversal, shortest path | Cycle detection, topological sort |

## 7. Code Examples

### Complete Graph Implementation

```cpp
#include <iostream>
#include <vector>
#include <queue>
#include <list>
using namespace std;

class Graph {
private:
    int V;
    vector<list<int>> adj;
    
    void DFSUtil(int v, vector<bool>& visited) {
        visited[v] = true;
        cout << v << " ";
        
        for (int neighbor : adj[v]) {
            if (!visited[neighbor]) {
                DFSUtil(neighbor, visited);
            }
        }
    }
    
public:
    Graph(int V) {
        this->V = V;
        adj.resize(V);
    }
    
    void addEdge(int u, int v) {
        adj[u].push_back(v);
        adj[v].push_back(u);  // Undirected
    }
    
    void BFS(int start) {
        vector<bool> visited(V, false);
        queue<int> q;
        
        visited[start] = true;
        q.push(start);
        
        cout << "BFS: ";
        while (!q.empty()) {
            int v = q.front();
            q.pop();
            cout << v << " ";
            
            for (int neighbor : adj[v]) {
                if (!visited[neighbor]) {
                    visited[neighbor] = true;
                    q.push(neighbor);
                }
            }
        }
        cout << endl;
    }
    
    void DFS(int start) {
        vector<bool> visited(V, false);
        cout << "DFS: ";
        DFSUtil(start, visited);
        cout << endl;
    }
    
    void printGraph() {
        for (int v = 0; v < V; v++) {
            cout << v << " → ";
            for (int neighbor : adj[v]) {
                cout << neighbor << " ";
            }
            cout << endl;
        }
    }
};

int main() {
    Graph g(5);
    
    g.addEdge(0, 1);
    g.addEdge(0, 2);
    g.addEdge(1, 3);
    g.addEdge(1, 4);
    g.addEdge(2, 4);
    
    cout << "Graph Adjacency List:" << endl;
    g.printGraph();
    cout << endl;
    
    g.BFS(0);  // BFS: 0 1 2 3 4
    g.DFS(0);  // DFS: 0 1 3 4 2
    
    return 0;
}
```

## 8. Applications

### Real-World Applications of Graphs:

1. **Social Networks:**
   - Friend recommendations (BFS)
   - Influence analysis
   - Community detection

2. **Maps and Navigation:**
   - Google Maps (shortest path)
   - GPS navigation
   - Route optimization

3. **Web:**
   - PageRank algorithm (Google)
   - Web crawler
   - Link analysis

4. **Biology:**
   - Protein interaction networks
   - Phylogenetic trees
   - Genome assembly

5. **Computer Networks:**
   - Network topology
   - Routing protocols
   - Network flow

6. **Compilers:**
   - Control flow graphs
   - Dependency graphs
   - Optimization

7. **Recommendation Systems:**
   - Product recommendations
   - Movie/music suggestions
   - Collaborative filtering

## 9. Lecturer Notes 💡

### Teaching Tips:

**1. Start Simple:**
- Begin with small graphs (4-5 vertices)
- Use familiar examples (friends, cities)
- Draw on board step by step

**2. Visual Learning:**
- Always draw graphs when explaining
- Use colors for visited/unvisited nodes
- Animate BFS/DFS traversals

**3. Common Mistakes:**
- Forgetting to mark nodes visited
- Incorrect base case in recursion
- Mixing up BFS (queue) and DFS (stack)

**4. Relate to Trees:**
- Trees are special graphs (acyclic, connected)
- Tree traversals are graph traversals
- Help students see connections

**5. Practice Problems:**
- Find path between two nodes
- Detect cycles
- Count connected components
- Find shortest path

## 10. Exam-Oriented Highlights ⭐

### Most Important Topics for Exams:

1. **Graph Terminology** ⭐⭐⭐
   - Vertex, edge, degree, path, cycle
   - Types of graphs
   - Very frequently asked

2. **Graph Representations** ⭐⭐⭐
   - Adjacency matrix vs. list
   - Space/time trade-offs
   - Common exam question

3. **BFS and DFS** ⭐⭐⭐
   - Algorithms and implementations
   - Traversal order
   - Applications

4. **Cycle Detection** ⭐⭐
   - Algorithm using DFS
   - Implementation

5. **Applications** ⭐⭐
   - Real-world examples
   - Which algorithm for which problem

### Expected Question Patterns:

**Theoretical:**
- Define graph and its types
- Explain BFS algorithm
- Difference between BFS and DFS
- Applications of graphs

**Numerical:**
- Draw adjacency matrix/list for given graph
- Trace BFS/DFS traversal
- Find shortest path
- Detect cycles

**Coding:**
- Implement graph using adjacency list
- Write BFS/DFS code
- Check if graph is connected

## 11. Common Problems and Solutions

**Problem 1:** Find shortest path in unweighted graph (BFS).

```cpp
int shortestPath(int src, int dest) {
    if (src == dest) return 0;
    
    vector<bool> visited(V, false);
    vector<int> distance(V, 0);
    queue<int> q;
    
    visited[src] = true;
    q.push(src);
    
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        
        for (int v : adj[u]) {
            if (!visited[v]) {
                visited[v] = true;
                distance[v] = distance[u] + 1;
                q.push(v);
                
                if (v == dest)
                    return distance[dest];
            }
        }
    }
    return -1;  // No path
}
```

**Problem 2:** Check if graph is bipartite (2-colorable).

```cpp
bool isBipartite(int src) {
    vector<int> color(V, -1);
    queue<int> q;
    
    color[src] = 0;
    q.push(src);
    
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        
        for (int v : adj[u]) {
            if (color[v] == -1) {
                color[v] = 1 - color[u];
                q.push(v);
            } else if (color[v] == color[u]) {
                return false;
            }
        }
    }
    return true;
}
```

**Problem 3:** Find all paths between two vertices.

```cpp
void findAllPathsUtil(int u, int dest, vector<bool>& visited, 
                      vector<int>& path, vector<vector<int>>& allPaths) {
    visited[u] = true;
    path.push_back(u);
    
    if (u == dest) {
        allPaths.push_back(path);
    } else {
        for (int v : adj[u]) {
            if (!visited[v]) {
                findAllPathsUtil(v, dest, visited, path, allPaths);
            }
        }
    }
    
    path.pop_back();
    visited[u] = false;
}
```

## 12. Key Takeaways

1. ✅ Graphs represent relationships: vertices (entities) and edges (connections)
2. ✅ Two main representations: adjacency matrix (O(V²)) and adjacency list (O(V+E))
3. ✅ BFS uses queue, explores level by level, finds shortest path in unweighted graphs
4. ✅ DFS uses stack/recursion, goes deep first, useful for cycle detection
5. ✅ Both BFS and DFS have O(V + E) time complexity
6. ✅ Graphs model real-world networks: social, transportation, web, biological
7. ✅ Choice of representation depends on graph density and operations needed

## 13. Summary

Graphs are powerful non-linear data structures consisting of vertices connected by edges, modeling complex relationships in real-world systems. They can be directed or undirected, weighted or unweighted, and are represented using adjacency matrices (good for dense graphs) or adjacency lists (efficient for sparse graphs). Two fundamental traversal algorithms—BFS (breadth-first, using queue) and DFS (depth-first, using stack/recursion)—both run in O(V + E) time and enable various graph operations like shortest path finding, cycle detection, and connectivity checking. Graphs are essential in social networks, navigation systems, web search, and countless other applications.

---

## 📚 Navigation

<div align="center">

[⬅️ Previous: Chapter 13: Searching and Sorting](Chapter_13_Searching_and_Sorting.md) | [🏠 Table of Contents](../../../README.md) | [Next: Chapter 15: Trees ➡️](Chapter_15_Trees.md)

</div>
