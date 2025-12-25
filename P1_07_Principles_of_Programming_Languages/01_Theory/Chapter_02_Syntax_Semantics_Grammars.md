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

## Exam Tips
- Write small BNF snippets for expressions and statements
- Explain LL vs LR with pros/cons and typical use cases
- Show a Hoare triple proof for a simple assignment or loop

## Practice Questions
1. Define a CFG for arithmetic expressions with +, -, *, / and parentheses.
2. Explain how precedence and associativity are enforced in parsing.
3. Describe differences between LL and LR parsing with examples.
4. Provide operational semantics for evaluating a conditional expression.
5. Use Hoare logic to show correctness of a swap routine.
