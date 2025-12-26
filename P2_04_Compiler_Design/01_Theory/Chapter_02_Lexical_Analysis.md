
# Chapter 02: Lexical Analysis

## Introduction

Lexical analysis is the first phase of a compiler. It reads the source code as a stream of characters and groups them into meaningful sequences called tokens. The component that performs lexical analysis is known as the **lexer** or **scanner**.

## Finite State Machines (FSM)

A **Finite State Machine (FSM)** is a mathematical model of computation used to design both computer programs and sequential logic circuits. It consists of a finite number of states, transitions between those states, and actions.

### Types of FSM:
- **Deterministic Finite Automaton (DFA):** For each state and input symbol, there is exactly one transition.
- **Non-deterministic Finite Automaton (NFA):** For a state and input symbol, there can be multiple possible transitions.

FSMs are used in lexical analysis to recognize patterns such as keywords, identifiers, and numbers.

## Regular Expressions

**Regular expressions** are algebraic formulas used to describe patterns in strings. They are used to specify the lexical structure of tokens in programming languages.

### Examples:
- Identifier: `[a-zA-Z_][a-zA-Z0-9_]*`
- Integer: `[0-9]+`
- Whitespace: `[ \t\n]+`

Regular expressions can be converted into NFAs, which can then be converted into DFAs for efficient pattern matching.

## Applications to Lexical Analysis

The main applications of FSMs and regular expressions in lexical analysis are:

1. **Token Recognition:** Identifying keywords, operators, identifiers, literals, etc.
2. **Skipping Whitespace and Comments:** Ignoring irrelevant characters.
3. **Error Reporting:** Detecting invalid tokens and reporting lexical errors.

### Example: Tokenizing a Statement
For the statement `int x = 10;`, the lexer produces tokens: `int`, `identifier(x)`, `=`, `number(10)`, `;`

## Optimization of DFA-based Pattern Matchers

DFAs are preferred for lexical analysis because they provide fast, deterministic pattern matching. However, large DFAs can be optimized:

1. **State Minimization:** Merge equivalent states to reduce the number of states.
2. **Table Compression:** Use techniques to compress the transition table for space efficiency.
3. **Direct Code Generation:** Generate efficient code for DFA transitions to speed up matching.

### Example: State Minimization
If two states behave identically for all possible inputs, they can be merged into a single state, reducing the DFA's size.

## Summary Table

| Concept                | Description                                      |
|------------------------|--------------------------------------------------|
| FSM                    | Model for recognizing patterns                   |
| Regular Expression     | Pattern description for tokens                   |
| DFA                    | Efficient, deterministic automaton for matching  |
| NFA                    | Flexible, non-deterministic automaton            |
| State Minimization     | Reduces DFA size by merging equivalent states    |

---
**Key Points:**
- Lexical analysis uses FSMs and regular expressions to identify tokens.
- DFAs are optimized for speed and space in real-world lexers.

## Advanced Topics

### Lexer Generators and Tools
- **Lex/Flex:** Tools that generate lexical analyzers from regular expression specifications; widely used in Unix/Linux environments.
- **Hand-Written Lexers:** For performance-critical applications, hand-coded lexers can be faster and more flexible than generated ones.

### Unicode and Multibyte Character Handling
- Modern lexers must handle UTF-8, UTF-16, and other multibyte encodings.
- **Grapheme Clusters:** Treating combined characters (e.g., emojis, accented letters) as single tokens.
- **Normalization:** Ensuring equivalent representations (e.g., é as single character vs. e + combining accent) are treated consistently.

### Context-Sensitive Lexing
- Some languages require context to tokenize correctly (e.g., distinguishing `>>` as right shift vs. two closing angle brackets in C++ templates).
- **Lexical Feedback:** Parser provides context to lexer for disambiguation.

### Performance Optimizations
- **Direct-Coded DFA:** Generate efficient C/assembly code directly from DFA transitions; eliminates table lookups.
- **Buffering Strategies:** Double buffering, sentinel characters for efficient input reading.
- **SIMD Instructions:** Use vector instructions (SSE, AVX) for parallel character classification and scanning.

### Error Handling in Lexing
- **Error Reporting:** Provide precise line/column numbers and helpful messages for invalid tokens.
- **Recovery:** Skip invalid characters and continue tokenizing to report multiple errors.

### Tokenization Challenges
- **Nested Comments:** Require stack-based tracking (not regular).
- **String Interpolation:** Embedded expressions within strings (complex state management).
- **Macro Expansion:** Preprocessor directives expand before lexing (C/C++).
