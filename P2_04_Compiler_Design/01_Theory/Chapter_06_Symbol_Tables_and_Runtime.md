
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

## Advanced Topics

### Symbol Table Implementation Techniques
- **Hash Tables:** Fast average-case lookup (O(1)); handle collisions with chaining or open addressing.
- **Binary Search Trees:** Ordered symbol storage; useful for range queries.
- **Scope Trees:** Hierarchical structure mirrors lexical scoping; parent pointers for nested scopes.
- **Persistent Data Structures:** Immutable symbol tables for functional languages; enable efficient backtracking.

### Name Resolution and Scoping
- **Lexical Scoping:** Variable binding determined by code structure (most common).
- **Dynamic Scoping:** Variable binding determined by runtime call stack (Lisp, Perl).
- **Block Scoping:** Variables declared within blocks have limited scope (C++, JavaScript `let`).
- **Module Systems:** Namespaces, packages, and modules organize symbols hierarchically.

### Advanced Runtime Environments
- **Closures:** Functions capturing their lexical environment; require heap-allocated activation records.
- **Tail Call Optimization:** Reuse activation records for tail-recursive calls; enable unbounded recursion.
- **Garbage Collection:** Automatic memory management for heap-allocated objects; techniques include mark-sweep, copying, and generational collection.

### Calling Conventions
- **Stack-Based Calling:** Parameters and return address pushed onto stack; standard in most languages.
- **Register-Based Calling:** Pass parameters in registers for speed; limited by register count.
- **Calling Standards:** Platform-specific conventions (cdecl, stdcall, fastcall) ensure ABI compatibility.

### Memory Layout and Management
- **Code Segment:** Read-only executable code.
- **Data Segment:** Global and static variables; initialized data (.data) and uninitialized (.bss).
- **Stack:** Function calls, local variables; grows downward.
- **Heap:** Dynamic allocation; grows upward; managed by allocator (malloc/free, new/delete).

### Advanced Memory Management
- **Memory Pools:** Pre-allocate chunks for fast allocation/deallocation.
- **Reference Counting:** Track object references; deallocate when count reaches zero (Python, Swift).
- **Escape Analysis:** Determine if objects can be stack-allocated instead of heap-allocated.
- **Regions/Arenas:** Group allocations; deallocate entire region at once.
