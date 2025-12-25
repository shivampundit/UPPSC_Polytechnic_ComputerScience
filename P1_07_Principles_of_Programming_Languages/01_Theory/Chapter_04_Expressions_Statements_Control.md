# Chapter 04: Expressions, Statements & Control

## Objectives
- Master expression evaluation, operators, and short-circuiting
- Study statements: assignment, selection, iteration, exception handling
- Understand control abstractions: blocks, functions, continuations

## Theory
### Expressions
- Operands & Operators: precedence, associativity, overloading
- Short-circuit evaluation: &&, || avoid unnecessary computation
- Evaluation order: sequence points; side effects; purity

### Statements & Control Structures
- Assignment & Sequencing; compound statements (blocks)
- Selection: if, switch/case, pattern matching
- Iteration: for, while, do-while; iterators/generators
- Exceptions: try/catch/finally; checked vs unchecked
- Pattern Matching: destructuring and guards (functional/OOP hybrids)

### Advanced Control
- Recursion: base/recursive cases; tail recursion optimization
- Continuations: represent “rest of computation”; CPS
- Coroutines: cooperative multitasking; generators/async

## Key Terms
- Precedence, Associativity, Short-circuiting
- Pattern matching, Exceptions, Continuations, Coroutines

## Quick Revision
- Short-circuiting improves performance and safety (null checks)
- Pattern matching simplifies complex conditionals
- Tail recursion can be optimized to loops by compilers

## Exam Tips
- Be explicit about evaluation order and side effects
- Show examples of exceptions vs error codes
- Explain continuations/coroutines with simple flow diagrams

## Practice Questions
1. Demonstrate short-circuit evaluation preventing a null dereference.
2. Write and analyze a tail-recursive factorial and its loop equivalent.
3. Compare exceptions and return-code error handling.
4. Explain pattern matching with an example of variant/union types.
5. Describe continuations and a use-case for CPS.
