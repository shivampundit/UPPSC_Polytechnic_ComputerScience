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

## Advanced Topics

### Expression Evaluation Strategies
- **Eager (strict)**: evaluate arguments before function call (C, Java)
- **Lazy (non-strict)**: delay evaluation until needed; thunks (Haskell)
- **Call-by-need**: lazy + memoization; evaluate once, cache result

### Operator Overloading & User-Defined Operators
- C++: overload via member/friend functions; constrained by arity/precedence
- Haskell: define custom infix operators with fixity declarations
- Trade-off: flexibility vs readability (can obscure semantics)

### Pattern Matching Deep Dive
- **Exhaustiveness checking**: compiler ensures all cases covered
- **Guards**: additional boolean conditions on patterns
- **As-patterns**: bind whole and parts (e.g., `x@(Cons y ys)`)
- **Nested patterns**: destructure deeply in one clause
- **Active patterns (F#)**: custom extractors for richer matching

### Control Abstractions
- **First-class continuations**: call/cc (call-with-current-continuation); enables complex control (exceptions, backtracking, coroutines)
- **Delimited continuations**: shift/reset; more disciplined than call/cc
- **Algebraic effects & handlers**: generalization of exceptions for effects like state, nondeterminism

### Generators & Iterators
- **Generators (Python, JS)**: yield keyword; suspension points
- **Iterators**: protocol for traversal (next, hasNext)
- **Coroutines (C++20, Kotlin)**: suspend/resume; async without callbacks

### Exception Handling Design
- **Checked vs Unchecked**: Java checked forces declaration; C# only unchecked
- **Result types (Rust, Haskell Either)**: explicit error in type; no implicit control flow
- **Panic vs recoverable errors**: unwind stack vs return error value
- **Finally/defer/RAII**: ensure cleanup regardless of exception
