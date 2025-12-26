# Chapter 02: Syntax, Semantics & Grammars

## Objectives
- Learn formal specification of syntax using BNF/EBNF
- Understand lexical analysis vs parsing, parse trees, and ambiguity
- Differentiate operational, denotational, and axiomatic semantics

## Theory
### Lexical Structure
- Tokens: identifiers, keywords, literals, operators, punctuation
- Regular languages: specified via regex; recognized by DFAs/NFAs
- Lexer: groups characters into tokens, handles whitespace/comments

### Grammar & Parsing
- Context-Free Grammar (CFG): productions, terminals, non-terminals, start symbol
- BNF/EBNF: concise grammar notation; EBNF adds repetition/option constructs
- Derivations & Parse Trees: show structure; ambiguity if multiple trees exist
- Parsing Techniques: LL(k) (top-down), LR(k) (bottom-up), recursive descent, operator-precedence
- Precedence & Associativity: disambiguate expressions; use grammar or parser rules

### Semantics
- Operational: meaning via abstract machine steps (small/big-step semantics)
- Denotational: map language constructs to mathematical objects/functions
- Axiomatic: Hoare triples {P} C {Q} for reasoning about correctness

### Attributes & Semantic Analysis
- Attribute Grammars: decorate parse trees with types/scopes
- Name Resolution: symbol tables, scopes (static/dynamic), shadowing
- Type Checking: ensure operations are valid for operand types

## Key Terms
- Token, Lexer, Parser, CFG, BNF/EBNF
- LL/LR parsing, Ambiguity, Precedence, Associativity
- Operational/Denotational/Axiomatic semantics, Hoare logic

## Quick Revision
- Lexer handles regex-like tokens; parser builds AST from CFG
- Ambiguity → multiple parse trees; fix via grammar refactoring
- Hoare logic proves partial/total correctness using pre/postconditions

## Advanced Topics

### Parsing Algorithms Deep Dive
- **LL(k)**: Top-down, left-to-right, k lookahead; recursive descent friendly; cannot handle left recursion
- **LR(k)**: Bottom-up, shift-reduce; handles left recursion; larger class of grammars
- **LALR(1)**: Lookahead LR; common in yacc/bison
- **Earley Parser**: handles any CFG; O(n³) worst, O(n²) unambiguous, O(n) for LR grammars
- **GLR (Generalized LR)**: handles ambiguity by pursuing multiple parses in parallel
- **PEG (Parsing Expression Grammars)**: ordered choice; no ambiguity but can be less expressive

### Error Recovery in Parsing
- Panic mode: skip tokens until synchronization point
- Phrase-level recovery: insert/delete/replace single token
- Error productions: grammar explicitly models common mistakes

### Semantic Actions & Attribute Grammars
- **Synthesized attributes**: computed bottom-up (e.g., expression value)
- **Inherited attributes**: passed top-down (e.g., symbol table)
- **S-attributed**: synthesized only; L-attributed: subset allowing one-pass translation

### Formal Semantics Deep Dive
- **Structural Operational Semantics (SOS)**: big-step vs small-step reduction rules
- **Denotational Semantics**: map syntax to mathematical domains (Scott domains, cpos)
- **Axiomatic Semantics**: Hoare logic, weakest preconditions, loop invariants, total correctness (termination)
- **Action Semantics**: hybrid approach with actions/facets

### Advanced Grammar Transformations
- Left-factoring: eliminate common prefixes for LL parsing
- Left-recursion elimination: convert to right recursion or iteration
- Ambiguity resolution: precedence declarations, grammar rewriting
