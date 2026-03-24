# Chapter 2: Lexical Analysis

## Role of the Lexical Analyzer

The lexer (scanner) reads the source character stream and groups characters into **tokens** — the meaningful units of the language.

```
Source: if (count >= 10) total = 0;

Tokens: <IF> <LPAREN> <ID,"count"> <GE> <NUM,10> <RPAREN> <ID,"total"> <ASSIGN> <NUM,0> <SEMI>
```

### Token, Pattern, Lexeme

| Term | Definition | Example |
|---|---|---|
| **Token** | Category name | `ID`, `NUM`, `IF`, `RELOP` |
| **Pattern** | Rule describing token's form | `[a-zA-Z_][a-zA-Z0-9_]*` for ID |
| **Lexeme** | Actual character string matched | `count`, `10`, `if` |

---

## Regular Expressions

Regular expressions define patterns for tokens.

### Operations

| Operation | Notation | Meaning | Example |
|---|---|---|---|
| **Concatenation** | $ab$ | $a$ followed by $b$ | `ab` matches "ab" |
| **Alternation** | $a \| b$ | $a$ or $b$ | `a\|b` matches "a" or "b" |
| **Kleene closure** | $a^*$ | Zero or more $a$'s | `a*` matches "", "a", "aa", ... |
| **Positive closure** | $a^+$ | One or more $a$'s | `a+` matches "a", "aa", ... |
| **Optional** | $a?$ | Zero or one $a$ | `a?` matches "" or "a" |

### Common Token Patterns

| Token | Regular Expression |
|---|---|
| Identifier | `letter(letter\|digit)*` |
| Integer | `digit+` |
| Float | `digit+.digit+` |
| Relational operator | `< \| > \| <= \| >= \| == \| !=` |
| String literal | `"[^"]*"` |
| Whitespace (skip) | `[ \t\n]+` |

---

## Finite Automata

### Nondeterministic Finite Automaton (NFA)

$NFA = (Q, \Sigma, \delta, q_0, F)$

| Component | Description |
|---|---|
| $Q$ | Finite set of states |
| $\Sigma$ | Input alphabet |
| $\delta$ | Transition function: $Q \times (\Sigma \cup \{\epsilon\}) \to 2^Q$ (set of states) |
| $q_0$ | Start state |
| $F$ | Set of accepting states |

**NFA for** `(a|b)*abb`:

```
      ε    a     ε     ε    a     b     b
→(0)──→(1)──→(2)──→(3)──→(4)──→(5)──→(6)──→((7))
  │         ↑    │         ↑
  │    ε    │    │    ε    │
  └──→(8)──→(9)──┘         │
        b    ↑              │
             └──────────────┘
                    ε
```

**Key NFA properties:** Multiple transitions for same input, ε-transitions allowed, can be in multiple states simultaneously.

### Deterministic Finite Automaton (DFA)

$DFA = (Q, \Sigma, \delta, q_0, F)$

Same as NFA but:
- No ε-transitions
- Exactly **one** transition per (state, input) pair
- $\delta: Q \times \Sigma \to Q$

**DFA for** `(a|b)*abb`:

```
       a          b          b
→{0} ──→ {1} ──→ {2} ──→ (({3}))
  │↺a      │↺a     │        │
  │b       │b      │a       │a
  └←───────┴←──────┘←───────┘
```

| State | a | b |
|---|---|---|
| →{0} | {1} | {0} |
| {1} | {1} | {2} |
| {2} | {1} | {3} |
| *{3} | {1} | {0} |

---

## NFA to DFA Conversion (Subset Construction)

**Algorithm:**
1. Compute ε-closure of NFA start state → initial DFA state
2. For each DFA state and input symbol: compute ε-closure of move → new DFA state
3. Repeat until no new states

### ε-closure

ε-closure(S) = set of NFA states reachable from state set S via ε-transitions only.

### Worked Example

NFA: Start = {0}, accepting = {3}, for regex `a(b|c)*`

| DFA State | NFA States | On 'a' | On 'b' | On 'c' |
|---|---|---|---|---|
| A (start) | {0} | B | — | — |
| B (accept) | {1,2,3} | — | B | B |

---

## DFA Optimization (Minimization)

Minimize number of states using **partition refinement** (Hopcroft's algorithm):

1. Initial partition: {accepting states}, {non-accepting states}
2. For each partition group and input symbol: if transitions lead to different groups → split
3. Repeat until no more splits

| Before | After Minimization |
|---|---|
| States that behave identically merged | Minimum-state DFA |
| Potentially exponential states | Often much smaller |

---

## Implementation of Lexical Analyzers

### Table-Driven Scanner

```
DFA Transition Table:
          a    b    c    ...  other
state 0 [ 1,   0,   0,  ...  error ]
state 1 [ 1,   2,   0,  ...  accept]
state 2 [ 1,   2,   3,  ...  error ]
...

Algorithm:
state = start_state
while (c = next_char()):
    state = table[state][c]
    if state == accept:
        emit token
    if state == error:
        report error or retry
```

### Handling Keywords

| Approach | Description |
|---|---|
| Reserved words in table | Separate DFA states for each keyword (large DFA) |
| Reserved word table (preferred) | Recognize as identifier first; look up in keyword table; if found → keyword token |

### Multiple Pattern Matching

Lex/Flex rules resolve conflicts:
1. **Longest match:** Prefer longer lexeme
2. **Rule priority:** Among equal-length matches, prefer earlier rule

---

## Lex Specification

```
%{
/* C declarations */
%}

/* Definitions */
digit   [0-9]
letter  [a-zA-Z_]

%%

/* Rules */
"if"            { return IF; }
"while"         { return WHILE; }
{letter}({letter}|{digit})*  { return ID; }
{digit}+        { return NUM; }
[ \t\n]         { /* skip whitespace */ }
.               { return yytext[0]; }

%%

/* User subroutines */
```

---

## Regular Expressions vs. Context-Free Grammars

| Feature | Regular Expressions | CFGs |
|---|---|---|
| Recognized by | Finite automata | Pushdown automata |
| Expressive power | Regular languages | Context-free languages |
| Can count | No (can't match $a^n b^n$) | Yes |
| Nesting | Cannot handle balanced nesting | Can handle |
| Used for | Tokens (identifiers, numbers) | Syntax (expressions, statements) |

Every regular language is context-free, but not vice versa.
