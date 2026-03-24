# Chapter 3: Syntax Analysis — Context-Free Grammars

## Context-Free Grammars (CFGs)

A CFG is defined as $G = (V, T, P, S)$:

| Component | Description | Example |
|---|---|---|
| $V$ | Set of non-terminals | $\{E, T, F\}$ |
| $T$ | Set of terminals | $\{+, *, (, ), id\}$ |
| $P$ | Set of productions | $E \to E+T \mid T$ |
| $S$ | Start symbol | $E$ |

### Expression Grammar (Standard)

```
E → E + T | T
T → T * F | F
F → ( E ) | id
```

This encodes: `*` has higher precedence than `+`; both are left-associative.

---

## Derivations

A **derivation** replaces a non-terminal with the right side of one of its productions.

### Leftmost Derivation

Always expand the leftmost non-terminal:

For input `id + id * id`:
```
E ⇒ E + T ⇒ T + T ⇒ F + T ⇒ id + T ⇒ id + T * F ⇒ id + F * F ⇒ id + id * F ⇒ id + id * id
```

### Rightmost Derivation (Canonical)

Always expand the rightmost non-terminal:
```
E ⇒ E + T ⇒ E + T * F ⇒ E + T * id ⇒ E + F * id ⇒ E + id * id ⇒ T + id * id ⇒ F + id * id ⇒ id + id * id
```

---

## Parse Trees

A parse tree graphically represents a derivation:

```
For id + id * id:

           E
         / | \
        E  +  T
        |    / | \
        T   T  *  F
        |   |     |
        F   F    id
        |   |
       id  id
```

The parse tree shows that `id * id` is grouped first (lower in the tree), reflecting operator precedence.

---

## Ambiguity

A grammar is **ambiguous** if some string has two or more different parse trees.

### Ambiguous Expression Grammar

```
E → E + E | E * E | ( E ) | id
```

For `id + id * id`, two parse trees exist:

```
Tree 1 (+ first):        Tree 2 (* first):
      E                        E
    / | \                    / | \
   E  +  E                 E  *  E
   |    / | \             / | \    |
  id   E  *  E          E  +  E  id
       |     |          |     |
      id    id         id    id
```

**Resolution:** Rewrite grammar with separate non-terminals per precedence level (as in the standard expression grammar above).

### Dangling Else Ambiguity

```
S → if E then S
  | if E then S else S
  | other
```

The string `if E then if E then S else S` has two parse trees. **Resolution:** "Match else with nearest unmatched then" rule, or explicit grammar rewriting.

---

## Capabilities and Limitations of CFGs

### What CFGs Can Express

| Capability | Example |
|---|---|
| Balanced parentheses | $S \to (S) \mid SS \mid \epsilon$ |
| Nested structures | If-then-else, blocks, function calls |
| Operator precedence | Multi-level grammar |
| Recursive definitions | $L \to L, id \mid id$ |

### What CFGs Cannot Express

| Limitation | Example | Why |
|---|---|---|
| Declare-before-use | Variable must be declared before use | Requires symbol table (context-sensitive) |
| Type matching | Parameters must match formal types | Needs semantic checks |
| $\{a^n b^n c^n\}$ | Three matched counts | Context-sensitive language |

These require **semantic analysis** beyond context-free parsing.

---

## BNF and EBNF Notation

| BNF | EBNF | Meaning |
|---|---|---|
| $A \to \alpha \mid \beta$ | $A \to \alpha \mid \beta$ | Alternation |
| (recursive) | $\{ \alpha \}$ | Repetition (zero or more) |
| (recursive with $\epsilon$) | $[ \alpha ]$ | Optional (zero or one) |

**BNF:**
```
<stmt_list> → <stmt> | <stmt_list> ; <stmt>
```

**EBNF:**
```
<stmt_list> → <stmt> { ; <stmt> }
```

---

## Grammar Transformations

### Eliminating Left Recursion

A grammar $A \to A\alpha \mid \beta$ is **left recursive** (problematic for top-down parsers).

**Transformation:**
```
A → Aα | β    becomes    A  → β A'
                          A' → α A' | ε
```

**Example:**
```
E → E + T | T    becomes    E  → T E'
                             E' → + T E' | ε
T → T * F | F    becomes    T  → F T'
                             T' → * F T' | ε
F → ( E ) | id              F  → ( E ) | id
```

### Left Factoring

When two productions share a common prefix:

```
S → if E then S else S | if E then S

After left factoring:
S  → if E then S S'
S' → else S | ε
```

---

## FIRST and FOLLOW Sets

Essential for constructing predictive parsing tables.

### FIRST(α)

Set of terminals that can begin strings derived from $\alpha$. If $\alpha \Rightarrow^* \epsilon$, then $\epsilon \in FIRST(\alpha)$.

**Rules:**
1. If $X$ is terminal: $FIRST(X) = \{X\}$
2. If $X \to \epsilon$: add $\epsilon$ to $FIRST(X)$
3. If $X \to Y_1 Y_2 ... Y_k$: add $FIRST(Y_1)$ (minus $\epsilon$); if $\epsilon \in FIRST(Y_1)$, add $FIRST(Y_2)$ (minus $\epsilon$), and so on

### FOLLOW(A)

Set of terminals that can appear immediately to the right of non-terminal $A$.

**Rules:**
1. $\$ \in FOLLOW(S)$ where $S$ is start symbol
2. If $A \to \alpha B \beta$: add $FIRST(\beta) - \{\epsilon\}$ to $FOLLOW(B)$
3. If $A \to \alpha B$ or $A \to \alpha B \beta$ where $\epsilon \in FIRST(\beta)$: add $FOLLOW(A)$ to $FOLLOW(B)$

### Worked Example

Grammar: $E \to TE'$, $E' \to +TE' \mid \epsilon$, $T \to FT'$, $T' \to *FT' \mid \epsilon$, $F \to (E) \mid id$

| Non-terminal | FIRST | FOLLOW |
|---|---|---|
| $E$ | $\{(, id\}$ | $\{\$, )\}$ |
| $E'$ | $\{+, \epsilon\}$ | $\{\$, )\}$ |
| $T$ | $\{(, id\}$ | $\{+, \$, )\}$ |
| $T'$ | $\{*, \epsilon\}$ | $\{+, \$, )\}$ |
| $F$ | $\{(, id\}$ | $\{*, +, \$, )\}$ |

---

## Chomsky Hierarchy

| Type | Grammar | Automaton | Languages |
|---|---|---|---|
| **Type 0** | Unrestricted | Turing machine | Recursively enumerable |
| **Type 1** | Context-sensitive ($|\alpha| \leq |\beta|$) | Linear-bounded automaton | Context-sensitive |
| **Type 2** | Context-free ($A \to \alpha$) | Pushdown automaton | Context-free |
| **Type 3** | Regular ($A \to aB$ or $A \to a$) | Finite automaton | Regular |

```
Regular ⊂ Context-Free ⊂ Context-Sensitive ⊂ Recursively Enumerable
```
