# Chapter 3: Names, Binding, and Type Systems

## Names and Identifiers

| Concept | Description |
|---|---|
| **Name** | A string of characters used to identify an entity |
| **Identifier** | A name for a variable, function, type, module, etc. |
| **Keyword** | An identifier with special meaning (may be overridden in some languages) |
| **Reserved word** | A keyword that cannot be used as an identifier |

### Naming Conventions Across Languages

| Language | Variable | Constant | Class | Function |
|---|---|---|---|---|
| Java | `camelCase` | `UPPER_SNAKE` | `PascalCase` | `camelCase` |
| Python | `snake_case` | `UPPER_SNAKE` | `PascalCase` | `snake_case` |
| C | `snake_case` | `UPPER_SNAKE` | (struct) `snake_case` | `snake_case` |
| C# | `camelCase` | `PascalCase` | `PascalCase` | `PascalCase` |

---

## Binding

A **binding** is an association between an entity and an attribute (e.g., variable and its type, name and its address).

### Binding Times

| Binding Time | What Is Bound | Example |
|---|---|---|
| **Language design** | Operator meaning, control structures | `+` means addition for integers |
| **Language implementation** | Value range of int, float precision | `int` is 32 bits in this implementation |
| **Compile time** | Type of a variable (in static typing) | `int x;` binds x to type int |
| **Link time** | External references resolved | Library function addresses |
| **Load time** | Variable addresses in memory | Global variable gets an address |
| **Run time** | Variable values, dynamic types | `x = 42` binds x to value 42 |

**Early binding** (compile/link time) → more efficient, less flexible
**Late binding** (run time) → more flexible, less efficient

---

## Type Checking

### Static vs. Dynamic Typing

| Feature | Static Typing | Dynamic Typing |
|---|---|---|
| When checked | Compile time | Run time |
| Type declared | Explicitly (or inferred) | Implicitly |
| Error detection | Early (before execution) | Late (during execution) |
| Flexibility | Lower | Higher |
| Performance | Better (no runtime checks) | Worse (runtime type checking) |
| Languages | Java, C, C++, Haskell, Rust | Python, Ruby, JavaScript, Lisp |

### Strong vs. Weak Typing

| Feature | Strong Typing | Weak Typing |
|---|---|---|
| Implicit coercion | Minimal or none | Extensive |
| Type errors | Caught reliably | May go undetected |
| Examples | Haskell, Python, Java | C (pointer casts), JavaScript (`"5" + 3 = "53"`) |

**Type Coercion Examples:**

| Expression | Language | Result | Type |
|---|---|---|---|
| `5 + 2.0` | C/Java | `7.0` | Widening coercion (int → double) |
| `"5" + 3` | JavaScript | `"53"` | String coercion |
| `"5" + 3` | Python | **Error** | No implicit coercion |
| `"5" * 3` | Python | `"555"` | Repetition (defined, not coercion) |

### Type Inference

The compiler deduces types without explicit annotations:

```
Haskell:  factorial n = if n == 0 then 1 else n * factorial (n-1)
          -- inferred: factorial :: (Num a, Eq a) => a -> a

C++ auto: auto x = 42;       // inferred: int
          auto y = 3.14;     // inferred: double

Rust:     let x = vec![1, 2, 3];  // inferred: Vec<i32>
```

---

## Scope

**Scope** is the region of a program where a binding is active (visible).

### Static (Lexical) Scoping

Scope determined by the program text. A variable resolves to the nearest enclosing declaration.

```
┌── Global Scope ──────────────────────────┐
│  int x = 1;                              │
│  ┌── Function f() ───────────────────┐   │
│  │  int y = 2;                       │   │
│  │  ┌── Block ───────────────────┐   │   │
│  │  │  int z = 3;                │   │   │
│  │  │  // x visible (global)    │   │   │
│  │  │  // y visible (f's scope) │   │   │
│  │  │  // z visible (block)     │   │   │
│  │  └────────────────────────────┘   │   │
│  │  // z NOT visible here            │   │
│  └───────────────────────────────────┘   │
│  // y NOT visible here                   │
└──────────────────────────────────────────┘
```

**Used by:** Most modern languages (C, Java, Python, Haskell, Rust).

### Dynamic Scoping

Scope determined by the **calling sequence** at runtime, not by textual nesting.

```
x = 1

function f():      function g():
  print(x)           x = 10
                      f()     // prints 10 with dynamic scoping
                              // prints 1 with lexical scoping
```

| Aspect | Static Scoping | Dynamic Scoping |
|---|---|---|
| Resolution | Based on textual structure | Based on call stack |
| Readability | Better — can determine scope by reading code | Worse — depends on runtime call chain |
| Efficiency | Better — resolved at compile time | Worse — resolved at run time |
| Used by | C, Java, Python, Haskell | Early Lisps, Perl (with `local`), Bash, some macros |

---

## Scope Rules

### Block Scope

Variables declared inside a block are only visible within that block and nested blocks.

```c
{
    int x = 10;
    {
        int y = 20;
        // x and y visible
    }
    // only x visible; y is out of scope
}
```

### Function Scope

Variables declared in a function are visible throughout the entire function (e.g., JavaScript's `var`).

### Module/File Scope

Variables declared at file level (e.g., `static` in C) are visible within the file but not externally.

### Nested Subprogram Scope (ALGOL-like)

Languages like Pascal and Ada allow nested function/procedure declarations. Inner functions can access variables of enclosing functions.

---

## Lifetime and Garbage Collection

**Lifetime** is the time during which a variable is bound to a memory location.

### Variable Categories by Lifetime

| Category | Lifetime | Storage | Example |
|---|---|---|---|
| **Static** | Entire program execution | Fixed data segment | C `static` variables, global variables |
| **Stack-dynamic** | From declaration to block exit | Stack (activation record) | Local variables in C, Java |
| **Explicit heap-dynamic** | Created/destroyed by programmer | Heap | C `malloc`/`free`, C++ `new`/`delete` |
| **Implicit heap-dynamic** | Created/destroyed automatically | Heap | Python/JavaScript objects, Java arrays |

### Garbage Collection

Automatic reclamation of heap memory no longer reachable.

| Algorithm | Description | Pros | Cons |
|---|---|---|---|
| **Reference counting** | Each object tracks number of references; freed when count = 0 | Immediate reclamation | Cannot handle circular references; overhead per assignment |
| **Mark-and-sweep** | Mark all reachable objects from roots; sweep unmarked | Handles cycles | Pauses execution ("stop-the-world") |
| **Mark-and-compact** | Mark-and-sweep + move surviving objects together | Eliminates fragmentation | More expensive than mark-and-sweep |
| **Generational** | Divide heap into generations; collect young generation frequently | Most objects die young (generational hypothesis) | Complex implementation |
| **Incremental/Concurrent** | Collect gradually alongside program execution | Reduced pause times | Complex; potential missed objects |

### Generational GC

```
┌───────────────────────────────────────────────────┐
│  Generation 0 (Young/Eden)                        │
│  - New objects allocated here                     │
│  - Collected frequently                           │
│  - Survivors promoted to Gen 1                    │
├───────────────────────────────────────────────────┤
│  Generation 1 (Tenured/Old)                       │
│  - Long-lived objects                             │
│  - Collected less frequently                      │
├───────────────────────────────────────────────────┤
│  Generation 2 (Permanent/Metaspace)               │
│  - Very long-lived objects (class metadata, etc.) │
│  - Rarely collected                               │
└───────────────────────────────────────────────────┘
```

### Memory Management Comparison

| Language | Management | Mechanism |
|---|---|---|
| C | Manual | `malloc`/`free` |
| C++ | Manual + RAII | `new`/`delete`, smart pointers, destructors |
| Java | Automatic | Generational GC (G1, ZGC, Shenandoah) |
| Python | Automatic | Reference counting + cycle-detecting GC |
| Rust | Automatic (no GC) | Ownership system + borrow checker |
| Go | Automatic | Concurrent tri-color mark-and-sweep |

### Dangling References and Memory Leaks

| Problem | Description | Prevention |
|---|---|---|
| **Dangling pointer** | Pointer to freed memory — accessing it is undefined behavior | Smart pointers, GC, Rust's borrow checker |
| **Memory leak** | Allocated memory never freed | GC, RAII, careful manual management |
| **Double free** | Freeing the same memory twice — heap corruption | Smart pointers, ownership semantics |
