# Chapter 4: Parsing Techniques

## Top-Down vs. Bottom-Up Parsing

| Feature | Top-Down | Bottom-Up |
|---|---|---|
| Direction | Start symbol → input string | Input string → start symbol |
| Tree construction | Root to leaves | Leaves to root |
| Derivation | Leftmost derivation | Reverse of rightmost derivation |
| Grammar restrictions | No left recursion; LL grammars | Handles larger class; LR grammars |
| Examples | Recursive descent, LL(1) | SLR, LALR, CLR (LR(1)) |

---

## Top-Down Parsing

### Recursive Descent Parser

Each non-terminal becomes a function. The function body implements the production rules.

For grammar: $E \to TE'$, $E' \to +TE' \mid \epsilon$, $T \to FT'$, $T' \to *FT' \mid \epsilon$, $F \to (E) \mid id$

```
function E():
    T(); E_prime()

function E_prime():
    if lookahead == '+':
        match('+'); T(); E_prime()
    else:
        // ε production (do nothing)

function T():
    F(); T_prime()

function T_prime():
    if lookahead == '*':
        match('*'); F(); T_prime()
    else:
        // ε production

function F():
    if lookahead == '(':
        match('('); E(); match(')')
    else if lookahead == 'id':
        match('id')
    else:
        error()
```

### LL(1) Parsing

**LL(1):** Left-to-right scan, Leftmost derivation, 1 token lookahead.

**LL(1) Parsing Table Construction:**
For each production $A \to \alpha$:
1. For each terminal $a \in FIRST(\alpha)$: add $A \to \alpha$ to $M[A, a]$
2. If $\epsilon \in FIRST(\alpha)$: for each $b \in FOLLOW(A)$: add $A \to \alpha$ to $M[A, b]$

### LL(1) Parsing Table (Expression Grammar)

| | id | + | * | ( | ) | $ |
|---|---|---|---|---|---|---|
| $E$ | $E \to TE'$ | | | $E \to TE'$ | | |
| $E'$ | | $E' \to +TE'$ | | | $E' \to \epsilon$ | $E' \to \epsilon$ |
| $T$ | $T \to FT'$ | | | $T \to FT'$ | | |
| $T'$ | | $T' \to \epsilon$ | $T' \to *FT'$ | | $T' \to \epsilon$ | $T' \to \epsilon$ |
| $F$ | $F \to id$ | | | $F \to (E)$ | | |

### LL(1) Parsing Trace for `id + id * id`

| Stack | Input | Action |
|---|---|---|
| `$E` | `id + id * id $` | $E \to TE'$ |
| `$E'T` | `id + id * id $` | $T \to FT'$ |
| `$E'T'F` | `id + id * id $` | $F \to id$ |
| `$E'T'id` | `id + id * id $` | match `id` |
| `$E'T'` | `+ id * id $` | $T' \to \epsilon$ |
| `$E'` | `+ id * id $` | $E' \to +TE'$ |
| `$E'T+` | `+ id * id $` | match `+` |
| `$E'T` | `id * id $` | $T \to FT'$ |
| `$E'T'F` | `id * id $` | $F \to id$ |
| `$E'T'id` | `id * id $` | match `id` |
| `$E'T'` | `* id $` | $T' \to *FT'$ |
| `$E'T'F*` | `* id $` | match `*` |
| `$E'T'F` | `id $` | $F \to id$ |
| `$E'T'id` | `id $` | match `id` |
| `$E'T'` | `$` | $T' \to \epsilon$ |
| `$E'` | `$` | $E' \to \epsilon$ |
| `$` | `$` | **Accept** |

---

## Bottom-Up Parsing (Shift-Reduce)

### Core Operations

| Operation | Description |
|---|---|
| **Shift** | Push next input token onto the stack |
| **Reduce** | Replace top of stack (a handle) with the LHS non-terminal |
| **Accept** | Parsing complete — start symbol on stack, input consumed |
| **Error** | No valid action available |

### Handle

A **handle** of a right-sentential form is a substring that matches the RHS of a production and whose reduction to the LHS represents a step in the reverse of a rightmost derivation.

---

## LR Parsing

**LR(k):** Left-to-right scan, Rightmost derivation (in reverse), k tokens of lookahead.

### LR Parsing Algorithm

```
Stack: [state₀]   Input: a₁ a₂ ... aₙ $

repeat:
    let s = top of stack, a = current input
    if action[s, a] = shift t:
        push a, push t
        advance input
    else if action[s, a] = reduce A → β:
        pop 2×|β| symbols (states and symbols)
        let s' = new top of stack
        push A, push goto[s', A]
    else if action[s, a] = accept:
        return success
    else:
        error()
```

### Types of LR Parsers

| Parser | Items | Lookahead | Table Size | Power |
|---|---|---|---|---|
| **SLR(1)** | LR(0) items | Uses FOLLOW sets | Smallest | Handles fewest grammars |
| **LALR(1)** | LR(1) items (merged) | Precise lookahead (merged) | Medium | Most practical (Yacc uses this) |
| **CLR(1)** (Canonical LR) | LR(1) items | Full LR(1) lookahead | Largest | Most powerful |

### LR(0) Items

An **item** is a production with a dot indicating parsing progress:

For $A \to XYZ$:
- $A \to .XYZ$ (about to see XYZ)
- $A \to X.YZ$ (seen X, expecting YZ)
- $A \to XY.Z$ (seen XY, expecting Z)
- $A \to XYZ.$ (complete — ready to reduce)

### SLR Table Construction

1. Augment grammar: add $S' \to S$
2. Compute **canonical collection of LR(0) item sets** using closure and goto
3. Build ACTION and GOTO tables:
   - Item $A \to \alpha .a \beta$, $a$ is terminal → ACTION[state, a] = shift
   - Item $A \to \alpha.$ → ACTION[state, b] = reduce for all $b \in FOLLOW(A)$
   - Item $S' \to S.$ → ACTION[state, $] = accept
   - GOTO[state, A] = state reached by goto on non-terminal A

### Conflicts

| Conflict | Description | Resolution |
|---|---|---|
| **Shift-Reduce** | Both shift and reduce are valid | SLR → may resolve by checking FOLLOW; LALR and CLR resolve more |
| **Reduce-Reduce** | Two different reductions are valid | Indicates grammar needs reimplementation or more powerful parser |

---

## YACC (Yet Another Compiler-Compiler)

YACC generates an LALR(1) parser from a grammar specification.

### YACC Specification Structure

```yacc
%{
/* C declarations */
#include <stdio.h>
%}

%token NUM ID
%left '+' '-'
%left '*' '/'

%%

expr : expr '+' expr    { $$ = $1 + $3; }
     | expr '*' expr    { $$ = $1 * $3; }
     | '(' expr ')'    { $$ = $2; }
     | NUM              { $$ = $1; }
     ;

%%

/* C code: main(), yyerror() */
```

**Precedence/associativity declarations** resolve shift-reduce conflicts:
- `%left '+' '-'` → left-associative, same precedence
- `%right '='` → right-associative
- `%nonassoc '<'` → non-associative

---

## Parser Comparison

| Parser | Grammar Class | Implementation | Use Case |
|---|---|---|---|
| Recursive descent | LL(1) | Hand-coded | Small languages, educational |
| LL(1) table-driven | LL(1) | Table + stack | Generated parsers |
| SLR(1) | SLR(1) ⊂ LR(1) | Table + stack | Simple cases |
| LALR(1) | LALR(1) ⊂ LR(1) | Table + stack | Yacc/Bison — most practical |
| CLR(1) | Full LR(1) | Table + stack | Most powerful but large tables |
| Earley | All CFGs | Dynamic programming | Ambiguous grammars, NLP |
| CYK | All CFGs | Dynamic programming | Theoretical, NLP |

```
Grammar class hierarchy:
LL(1) ⊂ SLR(1) ⊂ LALR(1) ⊂ CLR(1) ⊂ Unambiguous CFG ⊂ CFG
```
