
# Chapter 04: Parsing Techniques

## Introduction

Parsing techniques are methods used by compilers to analyze the syntactic structure of source code. The two main categories are top-down and bottom-up parsing.

## Top-Down Parsing

Top-down parsers start from the start symbol and try to derive the input string by applying production rules.

### Recursive Descent Parsing
- Uses a set of recursive procedures to process the input.
- Simple to implement but not suitable for all grammars (e.g., left-recursive grammars).

### LL Parsing
- Reads input from Left to right, constructs a Leftmost derivation.
- LL(1) parsers use one lookahead symbol.

## Bottom-Up Parsing

Bottom-up parsers start from the input symbols and try to construct the parse tree up to the start symbol.

### Shift-Reduce Parsing
- Uses a stack to shift input symbols and reduce them to non-terminals.

### LR Parsing
- Reads input Left to right, constructs a Rightmost derivation in reverse.
- Handles a larger class of grammars than LL parsers.

#### Types of LR Parsers:
1. **Simple LR (SLR):** Simplest form, uses follow sets for reductions.
2. **Look-Ahead LR (LALR):** More powerful, used in many parser generators (e.g., YACC).
3. **Canonical LR:** Most powerful, but complex and rarely used in practice.

## Error Handling in Parsing

Parsers must detect and recover from syntax errors. Common strategies include:
- Panic mode recovery
- Phrase-level recovery
- Error productions

## Summary Table

| Technique         | Description                                 |
|-------------------|---------------------------------------------|
| Recursive Descent | Top-down, uses recursive procedures         |
| LL(1)             | Top-down, one lookahead, leftmost derivation|
| LR                | Bottom-up, rightmost derivation in reverse  |
| SLR               | Simple LR, uses follow sets                 |
| LALR              | Look-Ahead LR, practical and widely used    |

---
**Key Points:**
- Top-down and bottom-up are the two main parsing approaches.
- LL and LR parsers are widely used in compiler construction.
- Error handling is essential for robust parsing.

## Advanced Topics

### Modern LL Parsing Variants
- **LL(k):** Uses k tokens of lookahead; more powerful but complex.
- **LL(*):** Adaptive lookahead (ANTLR); uses regular lookahead for decisions.
- **Predictive Parsing:** Uses FIRST and FOLLOW sets to construct parsing tables.

### LR Parsing in Depth
- **Item Sets:** Core concept in LR parsing; track parser state.
- **Action-Goto Tables:** Drive LR parsers; generated from grammar.
- **Conflicts:** Shift-reduce and reduce-reduce conflicts indicate grammar ambiguities.

### Generalized Parsing
- **GLR (Generalized LR):** Handles ambiguous grammars; maintains multiple parse stacks in parallel.
- **Earley Parser:** Handles any context-free grammar; useful for natural language processing.
- **CYK Algorithm:** Bottom-up parsing for grammars in Chomsky Normal Form.

### Operator Precedence Parsing
- Specialized for expression grammars; uses precedence relations between operators.
- Simpler than general LR but limited in applicability.

### Error Recovery Techniques in Detail
- **Panic Mode:** Skip to synchronizing tokens (semicolon, closing brace).
- **Error Productions:** Add explicit error-handling rules to grammar.
- **Burke-Fisher Recovery:** Insert/delete/replace tokens to find nearest correct parse.
- **Minimum Distance Correction:** Find minimal edit distance to valid input.

### Parsing Performance
- **Linear Time Parsing:** Most practical parsers (LL, LR) run in O(n) time.
- **Parser Combinators:** Functional programming approach; compose small parsers into larger ones.
- **Parallel Parsing:** Split input and parse sections concurrently (speculative parsing).
