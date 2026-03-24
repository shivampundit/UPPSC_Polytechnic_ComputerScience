# Chapter 5: Expressions, Statements, and Control Structures

## Arithmetic Expressions

### Operator Evaluation Order

Determined by: **precedence** → **associativity** → **parentheses** (override both).

| Precedence Level | Operators | Associativity |
|---|---|---|
| Highest | `()` (parentheses) | — |
| | Unary `-`, `!`, `~` | Right-to-left |
| | `*`, `/`, `%` | Left-to-right |
| | `+`, `-` | Left-to-right |
| | `<`, `<=`, `>`, `>=` | Left-to-right |
| | `==`, `!=` | Left-to-right |
| | `&&` | Left-to-right |
| | `\|\|` | Left-to-right |
| Lowest | `=`, `+=`, `-=` | Right-to-left |

### Side Effects in Expressions

A **side effect** occurs when a function modifies some state beyond its return value.

```
Problem: a = 10; b = a + f(a)
If f(a) modifies a (say, sets a = 20), then:
  - Left-to-right: a + f(a) = 10 + f(10)
  - Right-to-left: f(a) + a = f(10) + 20
  Different results depending on evaluation order!
```

**Solution:** Functional languages prohibit side effects. Imperative languages leave it as undefined behavior (C) or define strict left-to-right ordering (Java).

---

## Overloaded Operators

An operator is **overloaded** when it has multiple meanings depending on operand types.

| Operator | For Integers | For Floats | For Strings | For Objects |
|---|---|---|---|---|
| `+` | Addition | Addition | Concatenation (Java) | User-defined (C++) |
| `*` | Multiplication | Multiplication | Repetition (Python) | User-defined (C++) |
| `==` | Value comparison | Value comparison | Reference compare (Java) | `equals()` (Java) |

**User-defined overloading** (C++): Allows defining operator behavior for custom types.
**Concerns:** Can improve readability (complex number `+`) or harm it (non-intuitive overloads).

---

## Type Conversions

### Implicit Conversions (Coercions)

| Conversion | Direction | Languages | Risk |
|---|---|---|---|
| **Widening** | Smaller → larger type | Most languages | Low (usually safe) |
| **Narrowing** | Larger → smaller type | C (implicit), Java (needs cast) | High (data loss possible) |

**Widening promotion hierarchy (C/Java):**
```
byte → short → int → long → float → double
char → int
```

### Explicit Conversions (Casts)

```
C:      (int) 3.14          → 3 (truncates)
Java:   (int) 3.14          → 3
Python: int(3.14)            → 3
C++:    static_cast<int>(3.14) → 3
```

### Mixed-Mode Expressions

When operands are of different types, one is coerced:

```
int a = 5;  double b = 2.0;
a + b → 5.0 + 2.0 = 7.0  (a widened to double)
```

### Mixed-Mode Assignment

```c
int x;
double y = 3.14;
x = y;        // C: implicit narrowing → x = 3 (silent data loss!)
x = (int) y;  // Explicit cast — clear intent
```

---

## Relational and Boolean Expressions

| Type | Operators | Result Type |
|---|---|---|
| Relational | `<`, `<=`, `>`, `>=`, `==`, `!=` | Boolean (or int in C) |
| Boolean | `&&`, `\|\|`, `!` | Boolean |

### Short-Circuit Evaluation

Only evaluate the second operand if needed:

```
(a != 0) && (b / a > 5)
```

With short-circuit: If `a == 0`, the second operand `b / a` is **never evaluated** — avoids division by zero.

| Language | Short-Circuit Operators | Non-Short-Circuit |
|---|---|---|
| C/C++/Java | `&&`, `\|\|` | `&`, `\|` (bitwise and non-short-circuit logical in Java) |
| Python | `and`, `or` | — |
| Ada | `and then`, `or else` | `and`, `or` |

---

## Assignment Statements

| Feature | Description | Example |
|---|---|---|
| Simple assignment | `x = expr` | `x = 5` |
| Compound assignment | `x op= expr` ≡ `x = x op expr` | `x += 3` |
| Parallel assignment | Multiple simultaneous assignments | Python: `a, b = b, a` |
| Conditional assignment | Assign based on condition | C: `x = (a > b) ? a : b` |
| Chained assignment | Multiple targets, one value | `a = b = c = 0` |

### L-values vs. R-values

| Concept | Meaning | Example |
|---|---|---|
| **L-value** | Expression that refers to a memory location (can appear on left of `=`) | Variable `x`, array element `a[i]` |
| **R-value** | Expression that produces a value (can appear on right of `=`) | Literal `42`, expression `x + 1` |

---

## Control Structures

### Selection Statements

**if-then-else:**
```
if (condition)
    statement1       // executed if condition is true
else
    statement2       // executed if condition is false
```

**Multi-way selection:**

| Construct | Languages | Notes |
|---|---|---|
| `if-elsif-else` | Ada, Python (`elif`), Ruby | Clean chaining |
| `switch/case` | C, Java, C++ | Fall-through (C) or not (Java 14+ switch expressions) |
| Pattern matching | Haskell, Rust, Scala | Most powerful — matches structure |

### Guarded Statements (Dijkstra's Guarded Commands)

```
if  B1 → S1
□   B2 → S2
□   B3 → S3
fi
```

All true guards are candidates; one is chosen non-deterministically. If no guard is true → abort. Encourages thinking about all cases.

### Iteration Statements

| Type | Syntax (Generic) | Control |
|---|---|---|
| **Counter-controlled** | `for i = 1 to n do S` | Fixed number of iterations |
| **Condition-controlled** (pre-test) | `while (B) do S` | Test before body; may execute 0 times |
| **Condition-controlled** (post-test) | `do S while (B)` | Test after body; executes at least once |
| **Iterator-based** | `for x in collection do S` | Iterate over collection elements |
| **Infinite** | `loop S end loop` | Explicitly exit with `break`/`exit` |

### Branching

| Statement | Purpose | Language |
|---|---|---|
| `break` | Exit the innermost loop | C, Java, Python, Rust |
| `continue` | Skip to next iteration | C, Java, Python |
| `goto` | Jump to labeled statement | C (discouraged), Fortran |
| `return` | Exit function, optionally with value | All |
| `exit` | Exit named loop (Ada) | Ada |

**Dijkstra's argument against goto (1968):** "Go To Statement Considered Harmful" — unstructured jumps create "spaghetti code" that is difficult to reason about, test, and maintain. Structured programming (sequence, selection, iteration) suffices for any computation.

---

## Short-Circuit vs. Eager Evaluation Summary

| Aspect | Short-Circuit | Eager (Non-Short-Circuit) |
|---|---|---|
| Second operand | Skipped if result determined | Always evaluated |
| Safety | Prevents errors (null check, division by zero) | May cause runtime errors |
| Side effects | Second operand's side effects may not execute | All side effects occur |
| Performance | Potentially faster | Potentially slower |
