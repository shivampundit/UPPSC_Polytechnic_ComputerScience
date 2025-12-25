
# Chapter 06: Symbol Tables and Runtime

## Symbol Tables

A **symbol table** is a data structure used by a compiler to keep track of identifiers (such as variable names, function names, objects, etc.) and their associated information (type, scope, memory location, etc.).

### Operations on Symbol Tables
- **Insertion:** Add a new identifier and its attributes.
- **Lookup:** Find the attributes of an identifier.
- **Modification:** Update the attributes of an identifier.
- **Deletion:** Remove an identifier (rare in most languages).

### Implementation
Common implementations include hash tables, linked lists, and trees. Hash tables are preferred for fast lookup.

### Example Entry
| Name   | Type   | Scope   | Address |
|--------|--------|---------|---------|
| x      | int    | local   | 1000    |
| sum    | float  | global  | 2000    |

## Run-Time Administration

The **run-time environment** manages memory and resources needed during program execution. Key components include:

### Activation Records (Stack Frames)
- Store information about active subroutines/functions.
- Contains return address, parameters, local variables, and control links.

### Memory Allocation
- **Static Allocation:** Memory for data objects is allocated at compile time.
- **Stack Allocation:** Memory is allocated/deallocated in a last-in, first-out manner (for function calls).
- **Heap Allocation:** Memory is allocated/deallocated dynamically at runtime (for objects, dynamic arrays).

### Scope and Lifetime
- **Scope:** The region of the program where a variable can be accessed.
- **Lifetime:** The duration for which a variable exists in memory.

## Summary Table

| Concept         | Description                                      |
|-----------------|--------------------------------------------------|
| Symbol Table    | Tracks identifiers and their attributes           |
| Activation Record | Stores function call information                |
| Static Allocation | Memory allocated at compile time                |
| Stack Allocation  | Memory for function calls (LIFO)                |
| Heap Allocation   | Dynamic memory allocation at runtime            |

---
**Key Points:**
- Symbol tables are essential for semantic analysis and code generation.
- Run-time administration ensures correct memory and resource management during execution.
