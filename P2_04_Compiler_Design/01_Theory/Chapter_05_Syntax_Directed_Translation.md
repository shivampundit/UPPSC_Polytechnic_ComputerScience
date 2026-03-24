# Chapter 5: Syntax-Directed Translation

## Syntax-Directed Definitions (SDDs)

An SDD associates **attributes** with grammar symbols and **semantic rules** with productions. Attributes are computed during parsing.

### Attribute Types

| Type | Computed From | Flow | Example |
|---|---|---|---|
| **Synthesized** | Children's attributes | Bottom-up (leaves → root) | Type of expression, computed value |
| **Inherited** | Parent's and siblings' attributes | Top-down (root → leaves) | Type information passed to children |

### S-Attributed vs. L-Attributed SDDs

| Class | Attributes | Evaluation Order | Parser |
|---|---|---|---|
| **S-attributed** | Only synthesized | Any bottom-up traversal | LR parsers |
| **L-attributed** | Synthesized + inherited (from left siblings/parent only) | Left-to-right depth-first | LL parsers, translation schemes |

Every S-attributed SDD is also L-attributed.

---

## Annotated Parse Tree Example

Grammar with synthesized attribute `val`:

| Production | Semantic Rule |
|---|---|
| $E \to E_1 + T$ | $E.val = E_1.val + T.val$ |
| $E \to T$ | $E.val = T.val$ |
| $T \to T_1 * F$ | $T.val = T_1.val \times F.val$ |
| $T \to F$ | $T.val = F.val$ |
| $F \to (E)$ | $F.val = E.val$ |
| $F \to num$ | $F.val = num.lexval$ |

For input `3 + 5 * 2`:

```
           E {val=13}
         / | \
    E{3}  +  T{10}
     |      / | \
    T{3}  T{5} * F{2}
     |     |      |
    F{3}  F{5}   num{2}
     |     |
   num{3} num{5}
```

---

## Syntax-Directed Translation Schemes (SDTs)

SDTs embed **semantic actions** (C code fragments) within productions.

### Postfix Translation Schemes (S-attributed)

Actions placed at the end of productions — naturally evaluated during bottom-up parsing.

```
E → E₁ + T    { print('+') }
E → T
T → T₁ * F    { print('*') }
T → F
F → num        { print(num.val) }
```

For `3 + 5 * 2`: output = `3 5 2 * +` (postfix notation)

### Translation During Parsing

| Parser Type | SDT Evaluation |
|---|---|
| Bottom-up (LR) | Execute actions when reducing (at end of production) |
| Top-down (LL) | Can execute actions at any point in production |

---

## Three-Address Code (TAC)

Intermediate representation where each instruction has at most three addresses (operands + result).

### TAC Forms

| Form | Example | Description |
|---|---|---|
| Assignment | `x = y op z` | Binary operation |
| Copy | `x = y` | Simple assignment |
| Unary | `x = op y` | Unary operation |
| Unconditional jump | `goto L` | Jump to label |
| Conditional jump | `if x relop y goto L` | Conditional branch |
| Indexed access | `x = y[i]` | Array element access |
| Address/Pointer | `x = &y`, `x = *y`, `*x = y` | Address operations |
| Procedure call | `param x`, `call p, n` | Function call with n params |

### Translation Example

Source: `a = b * -c + b * -c`

```
t1 = minus c
t2 = b * t1
t3 = minus c
t4 = b * t3
t5 = t2 + t4
a  = t5
```

### TAC Representations

| Representation | Description |
|---|---|
| **Quadruple** | (operator, arg1, arg2, result) — four fields |
| **Triple** | (operator, arg1, arg2) — result is the triple's index |
| **Indirect triple** | Array of pointers to triples — allows reordering |

### Quadruples vs. Triples

| | Quadruples | Triples |
|---|---|---|
| For `a = b * -c + b * -c` | | |
| (0) | (uminus, c, -, t1) | (0) (uminus, c, -) |
| (1) | (*, b, t1, t2) | (1) (*, b, (0)) |
| (2) | (uminus, c, -, t3) | (2) (uminus, c, -) |
| (3) | (*, b, t3, t4) | (3) (*, b, (2)) |
| (4) | (+, t2, t4, t5) | (4) (+, (1), (3)) |
| (5) | (=, t5, -, a) | (5) (=, a, (4)) |

---

## Type Checking

### Type Expressions

| Constructor | Meaning | Example |
|---|---|---|
| Basic types | `int`, `float`, `char`, `bool` | — |
| Array | `array(size, type)` | `array(10, int)` |
| Product | `type₁ × type₂` | Parameter list |
| Function | `domain → range` | `int × int → int` |
| Pointer | `pointer(type)` | `pointer(int)` |
| Record | `record((field₁, type₁), ...)` | Struct type |

### Type Checking Rules

| Expression | Type Rule |
|---|---|
| `x + y` | If type(x) = type(y) = int, then type(x+y) = int; if either is float, result is float |
| `a[i]` | If type(a) = array(n, T) and type(i) = int, then type(a[i]) = T |
| `f(x)` | If type(f) = S → T and type(x) = S, then type(f(x)) = T |
| `*p` | If type(p) = pointer(T), then type(*p) = T |

### Coercion (Widening) Rules

```
Hierarchy: char → int → float → double

Widening: automatic (safe)
Narrowing: requires explicit cast (potential data loss)
```

---

## Translation of Control Flow

### Boolean Expressions (Short-Circuit)

Using jumps instead of computing boolean values:

For `if (a < b && c > d) S1 else S2`:

```
    if a < b goto L1
    goto L_false
L1: if c > d goto L_true
    goto L_false
L_true:
    <code for S1>
    goto L_next
L_false:
    <code for S2>
L_next:
```

### While Loop Translation

For `while (E) S`:

```
L_begin:
    <evaluate E>
    if E is false goto L_after
    <code for S>
    goto L_begin
L_after:
```

### Backpatching

Technique for generating jump instructions without knowing target addresses yet:
1. Generate jump with empty target
2. Keep list of such incomplete jumps
3. When target address is known, fill in (backpatch) all jumps in the list
