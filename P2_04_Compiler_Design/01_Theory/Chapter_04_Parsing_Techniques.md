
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
