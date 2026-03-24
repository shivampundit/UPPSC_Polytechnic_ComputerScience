# Chapter 6: Symbol Tables and Runtime Administration

## Symbol Table Purpose

The symbol table stores information about identifiers encountered during compilation — names, types, scopes, memory locations. It is accessed in every compiler phase.

### Information Stored

| Attribute | For Variables | For Functions | For Types |
|---|---|---|---|
| Name | ✓ | ✓ | ✓ |
| Type | Data type | Return type | Type definition |
| Scope/Level | Nesting depth | Nesting depth | Scope |
| Memory offset | Stack/global offset | — | Size |
| Size | bytes | — | Total size |
| Parameters | — | Count, types, modes | — |
| Line declared | ✓ | ✓ | ✓ |

---

## Symbol Table Organization

### Data Structures

| Structure | Lookup | Insert | Delete | Space | Best For |
|---|---|---|---|---|---|
| **Linear list** | $O(n)$ | $O(1)$ | $O(n)$ | $O(n)$ | Small programs, simple compilers |
| **Sorted list** (binary search) | $O(\log n)$ | $O(n)$ | $O(n)$ | $O(n)$ | Infrequent insertions |
| **Binary search tree** | $O(\log n)$ avg | $O(\log n)$ avg | $O(\log n)$ avg | $O(n)$ | Balanced workloads |
| **Hash table** | $O(1)$ avg | $O(1)$ avg | $O(1)$ avg | $O(n)$ | **Most compilers (standard choice)** |

### Hash Table Implementation

```
Hash function: h(name) = (Σ char_values) mod table_size

Collision resolution:
  - Open addressing (linear probing, quadratic probing)
  - Chaining (linked lists at each bucket)
```

---

## Scope Handling

### Block-Structured Scope

Each scope (block, function, class) has its own symbol table. Tables are linked in a scope chain.

```
  Global Table          ← outermost scope
    ├── x: int
    ├── f: function
    │     └── f's Local Table     ← function scope
    │           ├── y: float
    │           ├── g: function
    │           │     └── g's Local Table  ← nested scope
    │           │           └── z: int
    │           └── {block}
    │                 └── Block Table
    │                       └── temp: int
    └── main: function
          └── main's Local Table
```

### Name Lookup

Search the **current** symbol table first, then follow the scope chain (parent pointers) outward. The first match found is the binding in effect (inner scope hides outer).

### Scope Operations

| Operation | Action |
|---|---|
| **Enter scope** | Create new symbol table, push onto scope stack |
| **Declare name** | Insert into current table (error if duplicate in same scope) |
| **Look up name** | Search current table, then parent tables along scope chain |
| **Exit scope** | Pop current table from scope stack (may destroy or archive) |

---

## Runtime Storage Organization

### Memory Layout

```
    ┌─────────────────┐ High address
    │      Stack      │ ← grows downward
    │        ↓        │
    │                 │
    │    Free space   │
    │                 │
    │        ↑        │
    │      Heap       │ ← grows upward
    ├─────────────────┤
    │   Static Data   │ ← global/static variables
    ├─────────────────┤
    │    Code (Text)  │ ← compiled instructions
    └─────────────────┘ Low address
```

### Storage Allocation Strategies

| Strategy | Stored In | Lifetime | Languages |
|---|---|---|---|
| **Static allocation** | Static area | Entire program | Fortran 77, global vars in C |
| **Stack allocation** | Stack | Procedure invocation | C, Java (local vars), Pascal |
| **Heap allocation** | Heap | Until freed or GC'd | Java objects, C malloc, Python |

---

## Activation Records (Stack Frames)

Each function call creates an activation record on the stack.

### Activation Record Layout

```
    ┌───────────────────┐ ← High address (caller's frame)
    │  Actual parameters │  (pushed by caller)
    ├───────────────────┤
    │  Return value      │  (space for return)
    ├───────────────────┤
    │  Control link      │  ← pointer to caller's frame (dynamic link)
    ├───────────────────┤
    │  Access link       │  ← pointer to enclosing scope's frame (static link)
    ├───────────────────┤
    │  Saved registers   │  (caller/callee saved)
    ├───────────────────┤
    │  Local variables   │  (declared in function)
    ├───────────────────┤
    │  Temporaries       │  (compiler-generated)
    └───────────────────┘ ← SP (stack pointer), low address
```

### Control Link vs. Access Link

| Link | Also Called | Points To | Purpose |
|---|---|---|---|
| **Control link** | Dynamic link | Caller's activation record | Restoring stack on return |
| **Access link** | Static link | Enclosing scope's activation record | Accessing non-local variables in nested functions |

---

## Calling Sequence

### Call and Return Steps

| Phase | Caller Actions | Callee Actions |
|---|---|---|
| **Before call** | Evaluate and push arguments; save registers; push return address; jump to callee | — |
| **On entry** | — | Save old FP; set FP = SP; allocate locals (SP -= size); save callee-saved registers |
| **On return** | — | Place return value; restore registers; SP = FP; restore old FP; jump to return address |
| **After return** | Pop arguments; retrieve return value; restore caller-saved registers | — |

---

## Parameter Passing Implementation

| Method | Implementation | What Callee Receives |
|---|---|---|
| **Call by value** | Copy actual value to stack | Local copy |
| **Call by reference** | Push address of actual | Pointer to original |
| **Call by value-result** | Copy in on call, copy out on return | Local copy (written back) |
| **Call by name** | Pass thunk (closure for argument expression) | Function to evaluate argument |

---

## Access to Non-Local Data

### Static (Lexical) Scoping

For nested functions accessing variables in enclosing scopes:

**Static Chain (Access Links):**
- Each frame has an access link pointing to the frame of the lexically enclosing function
- To access a variable at nesting depth $d_{var}$ from current depth $d_{cur}$: follow $d_{cur} - d_{var}$ access links

**Display Array:**
- Array `display[0..max_depth]` where `display[i]` = pointer to the active AR at nesting level `i`
- Access variable at level `i`: use `display[i]` + offset
- Faster than static chains ($O(1)$ vs $O(depth)$), but must update display on call/return

| Method | Access Time | Space | Maintenance |
|---|---|---|---|
| Static chain | $O(nesting\_difference)$ | 1 pointer per AR | Simple |
| Display | $O(1)$ | Array of max depth | Save/restore on call/return |

---

## Heap Management

### Allocation Strategies

| Strategy | Description | Fragmentation |
|---|---|---|
| **First fit** | Use first block that fits | External |
| **Best fit** | Use smallest block that fits | External (small fragments) |
| **Worst fit** | Use largest block | External |
| **Buddy system** | Split power-of-2 blocks | Internal (up to 50%) |

### Garbage Collection Algorithms

| Algorithm | Approach | Pros | Cons |
|---|---|---|---|
| **Reference counting** | Track pointer count per object | Immediate reclamation | Cannot handle cycles |
| **Mark-and-sweep** | Mark reachable, sweep unmarked | Handles cycles | Stop-the-world pauses |
| **Mark-and-compact** | Mark then compact live objects | No fragmentation | Expensive moving |
| **Copying (Cheney's)** | Copy live objects to new space | Fast allocation (bump pointer) | Halves available memory |
| **Generational** | Separate young/old generations | Fast minor collections | Complex implementation |
