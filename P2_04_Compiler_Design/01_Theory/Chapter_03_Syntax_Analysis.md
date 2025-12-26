
# Chapter 03: Syntax Analysis

## Introduction

Syntax analysis, or parsing, is the process of analyzing a sequence of tokens to determine its grammatical structure according to a given formal grammar. The output is typically a parse tree or syntax tree.

## Formal Grammars

A **formal grammar** is a set of rules for generating strings in a language. Grammars are used to define the syntax of programming languages.

### Backus-Naur Form (BNF)
BNF is a notation for expressing the grammar of a language in terms of production rules.

**Example:**
```
<expr> ::= <expr> + <term> | <term>
<term> ::= <term> * <factor> | <factor>
<factor> ::= ( <expr> ) | number
```

## Ambiguity in Grammars

A grammar is **ambiguous** if there exists a string that can have more than one parse tree (i.e., more than one leftmost or rightmost derivation).

**Example:** The classic dangling else problem in if-else statements.

## YACC (Yet Another Compiler Compiler)

YACC is a tool used to generate parsers. It takes a formal grammar as input and produces source code for a parser, typically in C.

## Context-Free Grammars (CFG)

A **context-free grammar** is a formal grammar where every production rule is of the form:
```
A → α
```
where A is a non-terminal and α is a string of terminals and/or non-terminals.

### Derivation
Derivation is the process of applying production rules to generate strings from the start symbol.

### Parse Trees
A **parse tree** is a tree representation of the syntactic structure of a string according to a grammar.

**Example:**
For the expression `3 + 4 * 5`, the parse tree shows the hierarchical structure of operations.

## Capabilities of CFG

Context-free grammars can describe:
- Nested structures (e.g., parentheses, blocks)
- Arithmetic expressions
- Most programming language constructs

However, CFGs cannot describe context-sensitive features like variable declarations before use.

## Summary Table

| Concept         | Description                                      |
|-----------------|--------------------------------------------------|
| BNF             | Notation for writing grammar rules               |
| Ambiguity       | Multiple parse trees for the same string         |
| YACC            | Tool for generating parsers                      |
| CFG             | Grammar with single non-terminal on LHS          |
| Parse Tree      | Tree showing syntactic structure                 |

---
**Key Points:**
- Syntax analysis checks the structure of code using grammars.
- BNF and CFGs are fundamental for language definition.
- Ambiguity must be avoided for deterministic parsing.

## Advanced Topics

### Parser Generators and Tooling
- **Bison/YACC:** Generate LALR parsers from grammar specifications; widely used in production compilers.
- **ANTLR:** Modern LL(*) parser generator supporting multiple target languages; provides rich error reporting and tree construction.
- **Hand-Written Parsers:** Recursive descent parsers are common in production compilers (Clang uses hand-written parser for C++).

### Ambiguity Resolution Techniques
- **Precedence and Associativity:** Operator precedence rules resolve expression ambiguities (e.g., `2 + 3 * 4`).
- **Longest Match:** Prefer longer token matches (e.g., `<=` over `<` and `=`).
- **Context-Sensitive Parsing:** Use symbol table lookups to distinguish between types and variables.

### Error Recovery and Diagnostics
- **Error Messages:** Modern compilers provide rich, actionable error messages with code snippets and fix suggestions.
- **Error Cascading:** Avoid reporting spurious errors caused by a single mistake.
- **Incremental Parsing:** Update parse tree incrementally as code changes (IDEs, language servers).

### Extended BNF (EBNF)
- Adds convenience operators: `{ }` (repetition), `[ ]` (optional), `|` (alternation).
- More concise grammar specifications.

### Packrat Parsing (PEG)
- **Parsing Expression Grammars (PEGs):** Alternative to CFGs; ordered choice (first match wins), no ambiguity by design.
- **Packrat Parsing:** Memoization-based parsing for PEGs; guarantees linear time but high memory usage.

### Abstract Syntax Trees (AST) vs. Parse Trees
- **Parse Tree:** Detailed tree showing all grammar derivations.
- **AST:** Simplified tree capturing program structure; omits syntactic details (parentheses, punctuation).
- Compilers typically build ASTs for semantic analysis and code generation.

### Grammar Transformations
- **Left Recursion Elimination:** Transform left-recursive grammars for top-down parsers.
- **Left Factoring:** Remove common prefixes to enable LL(1) parsing.
