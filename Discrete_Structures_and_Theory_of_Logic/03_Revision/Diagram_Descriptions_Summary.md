# Diagram Descriptions Summary

## Set Theory Diagrams

### Venn Diagram - Union (A ∪ B)
```
Two overlapping circles labeled A and B:
- Shade the entire area covered by both circles
- This represents all elements in A or B or both
```

### Venn Diagram - Intersection (A ∩ B)
```
Two overlapping circles labeled A and B:
- Shade only the overlapping region
- This represents elements common to both A and B
```

### Venn Diagram - Difference (A - B)
```
Two overlapping circles labeled A and B:
- Shade only the part of A that doesn't overlap with B
- Elements in A but not in B
```

## Relation Diagrams

### Reflexive Relation
```
Graph with vertices {1, 2, 3}
- Each vertex has a self-loop (arrow pointing back to itself)
- Shows every element is related to itself
```

### Symmetric Relation
```
Graph with vertices {1, 2, 3}
- If arrow from 1 to 2, also arrow from 2 to 1
- Bidirectional arrows show symmetry
```

### Transitive Relation
```
Graph with vertices {1, 2, 3}
- Arrow from 1 to 2, arrow from 2 to 3
- Therefore must have arrow from 1 to 3 (transitivity)
```

## Function Type Diagrams

### Injective (One-to-One) Function
```
Set A: {1, 2, 3}
Set B: {a, b, c, d}
Arrows: 1→a, 2→b, 3→c
- Different inputs go to different outputs
- Element d not mapped (okay for injective)
```

### Surjective (Onto) Function
```
Set A: {1, 2, 3, 4}
Set B: {a, b, c}
Arrows: 1→a, 2→b, 3→c, 4→a
- Every element in B is hit by at least one arrow from A
```

### Bijective Function
```
Set A: {1, 2, 3}
Set B: {a, b, c}
Arrows: 1→a, 2→b, 3→c
- Perfect one-to-one pairing between sets
```

## Tree Diagrams

### Binary Tree Structure
```
      A (root)
     / \\
    B   C
   / \\
  D   E (leaves)
  
- A is root (no parent)
- D and E are leaves (no children)
- Height: 2 (longest path from root to leaf)
```

### Binary Search Tree (BST)
```
      15
     /  \\
    10   20
   /  \\   \\
  5   12   25
  
- Left subtree values < root < right subtree values
- Inorder traversal gives sorted sequence: 5,10,12,15,20,25
```

## Graph Diagrams

### Undirected Graph
```
  1 --- 2
  |     |
  3 --- 4
  
- Edges have no direction
- Bidirectional connections
```

### Directed Graph (Digraph)
```
  1 → 2
  ↑   ↓
  3 ← 4
  
- Edges have direction
- One-way connections
```

### Weighted Graph
```
    5
  1 --- 2
3 |     | 7
  3 --- 4
    2
  
- Edges have weights/costs
- Used in shortest path problems
```

## Lattice Diagrams

### Diamond Lattice
```
       1
      / \\
     a   b
      \\ /
       0
       
- Smallest non-trivial lattice
- a∨b = 1 (join), a∧b = 0 (meet)
```

### Hasse Diagram (Divisors of 12)
```
      12
     /  \\
    6    4
   / \\  /
  3   2
   \\ /
    1
    
- Represents partial order
- Higher elements divide by lower elements
```

---

[🏠 Back to Main](../README.md)
