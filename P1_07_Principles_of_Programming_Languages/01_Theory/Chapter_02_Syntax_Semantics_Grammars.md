# Chapter 2: Syntax, Semantics, and Grammars

## Language Description

A programming language is fully described by its **syntax** (form/structure) and **semantics** (meaning).

| Aspect | Question | Formal Tool |
|---|---|---|
| **Syntax** | What strings are valid programs? | BNF, EBNF, context-free grammars |
| **Semantics** | What do valid programs mean? | Operational, denotational, axiomatic semantics |
| **Pragmatics** | How is the language used in practice? | Idioms, conventions, style guides |

---

## Syntactic Structure

### Lexical Structure (Tokens)

The lexical analyzer (scanner) converts character streams into tokens:

| Token Category | Examples |
|---|---|
| Keywords | `if`, `while`, `class`, `return` |
| Identifiers | `count`, `myFunction`, `student_name` |
| Literals | `42`, `3.14`, `"hello"`, `true` |
| Operators | `+`, `-`, `*`, `==`, `&&` |
| Delimiters | `(`, `)`, `{`, `}`, `;`, `,` |
| Comments | `// line comment`, `/* block */` |

### Context-Free Grammars (CFGs)

A CFG is defined by a 4-tuple: $G = (V_N, V_T, P, S)$

| Component | Description | Example |
|---|---|---|
| $V_N$ (Non-terminals) | Syntactic categories | `<expr>`, `<stmt>`, `<program>` |
| $V_T$ (Terminals) | Tokens from the lexer | `if`, `+`, `id`, `num` |
| $P$ (Productions) | Rewriting rules | `<expr> → <expr> + <term>` |
| $S$ (Start symbol) | The top-level non-terminal | `<program>` |

---

## BNF (Backus-Naur Form)

Notation for writing context-free grammars:

```
<expr>   → <expr> + <term> | <expr> - <term> | <term>
<term>   → <term> * <factor> | <term> / <factor> | <factor>
<factor> → ( <expr> ) | id | num
```

**Metasymbols:** `→` (is defined as), `|` (or), `< >` (non-terminal delimiters)

### EBNF (Extended BNF)

Adds shorthand notations:

| EBNF Notation | Meaning | BNF Equivalent |
|---|---|---|
| `{ X }` | Zero or more repetitions of X | Recursive production |
| `[ X ]` | Optional (zero or one X) | X or ε |
| `( X \| Y )` | Grouping with choice | Separate productions |

**BNF version:**
```
<expr> → <expr> + <term> | <term>
```

**EBNF version:**
```
<expr> → <term> { + <term> }
```

---

## Parse Trees and Derivations

A **parse tree** shows the syntactic structure of a string according to a grammar.

For the expression `id + id * id` with the grammar above:

```
           <expr>
          /  |  \
      <expr> +  <term>
        |      /  |  \
     <term> <term> * <factor>
        |      |        |
    <factor> <factor>   id
        |      |
       id     id
```

### Leftmost vs. Rightmost Derivation

**Leftmost:** Always expand the leftmost non-terminal first.
**Rightmost:** Always expand the rightmost non-terminal first.

Both produce the same parse tree for unambiguous grammars.

### Ambiguity

A grammar is **ambiguous** if some string has more than one parse tree.

Classic example of the **dangling else**:
```
<stmt> → if <expr> then <stmt>
       | if <expr> then <stmt> else <stmt>
```

For `if E1 then if E2 then S1 else S2`, the `else` can associate with either `if`.

**Resolution:** Rule that `else` matches the nearest unmatched `then` (most languages), or use explicit delimiters (`end if`).

---

## Operator Precedence and Associativity

```
Precedence (highest to lowest):
  1. ()                     — parentheses
  2. unary -, !, ~          — unary operators        (right-to-left)
  3. *, /, %                — multiplicative         (left-to-right)
  4. +, -                   — additive               (left-to-right)
  5. <, <=, >, >=           — relational             (left-to-right)
  6. ==, !=                 — equality               (left-to-right)
  7. &&                     — logical AND            (left-to-right)
  8. ||                     — logical OR             (left-to-right)
  9. =, +=, -=, *=          — assignment             (right-to-left)
```

Precedence is encoded in grammar by using separate non-terminals per level.

---

## Language Translation Issues

### Stages in Translation

```
Source Code → [Lexer] → Tokens → [Parser] → Parse Tree → [Semantic Analyzer]
→ Annotated Tree → [Intermediate Code Gen] → IR → [Optimizer] → Optimized IR
→ [Code Generator] → Target Machine Code
```

| Stage | Input | Output | Errors Detected |
|---|---|---|---|
| **Lexical Analysis** | Character stream | Token stream | Invalid characters, malformed literals |
| **Syntax Analysis** | Token stream | Parse tree/AST | Syntax errors (mismatched brackets, etc.) |
| **Semantic Analysis** | AST | Annotated AST | Type errors, undeclared variables |
| **IR Generation** | Annotated AST | Intermediate code (3-address, etc.) | — |
| **Optimization** | IR | Optimized IR | — |
| **Code Generation** | Optimized IR | Target code | — |

### Compiler vs. Interpreter

| Feature | Compiler | Interpreter |
|---|---|---|
| Translation | Entire program at once | Statement by statement |
| Execution speed | Fast (native code) | Slow (overhead per statement) |
| Error reporting | All errors at compile time | Error at point of execution |
| Debugging | Harder (optimized code) | Easier (direct correspondence) |
| Portability | Platform-specific output | Source is portable |
| Examples | GCC (C), javac (Java) | CPython, Ruby MRI |

### Just-In-Time (JIT) Compilation

Hybrid approach: interpret bytecode initially, compile frequently-executed paths ("hot spots") to native code at runtime.

```
Source → Compiler → Bytecode → VM (interprets) → JIT Compiler → Native Code
                                    ↑                              │
                                    └── Hot path detected ─────────┘
```

Used by: JVM (HotSpot), .NET CLR, V8 (JavaScript), PyPy.

---

## Formal Semantics

### Operational Semantics

Defines meaning by describing execution on a machine (abstract or concrete).

- **Natural (big-step):** Maps expression directly to final value: `⟨E, σ⟩ ⇓ v`
- **Structural (small-step):** Shows each computation step: `⟨E, σ⟩ → ⟨E', σ'⟩`

### Denotational Semantics

Maps syntactic constructs to mathematical objects (functions, domains).

Example: `M(x + y) = M(x) +_ℤ M(y)` where M is the meaning function.

### Axiomatic Semantics

Based on logical assertions (preconditions and postconditions).

**Hoare Triple:** $\{P\}\ S\ \{Q\}$
- $P$: precondition (what must hold before $S$)
- $S$: statement
- $Q$: postcondition (what holds after $S$)

**Example:** $\{x = 5\}\ x := x + 1\ \{x = 6\}$

**Weakest precondition:** The least restrictive precondition that guarantees the postcondition.

| Statement Type | Weakest Precondition Rule |
|---|---|
| Assignment `x := E` | $wp(x := E, Q) = Q[x/E]$ (substitute E for x in Q) |
| Sequence `S1; S2` | $wp(S1; S2, Q) = wp(S1, wp(S2, Q))$ |
| Selection | $wp(\text{if B then S1 else S2}, Q) = (B \wedge wp(S1,Q)) \vee (\neg B \wedge wp(S2,Q))$ |
