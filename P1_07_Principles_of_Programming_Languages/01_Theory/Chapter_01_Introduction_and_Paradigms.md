# Chapter 01: Introduction & Paradigms

## Objectives
- Understand goals of programming languages and design trade-offs
- Recognize major paradigms: imperative, object-oriented, functional, logic, concurrent, scripting
- Grasp syntax vs semantics, compilation vs interpretation, and language implementation strategies

## Theory
### Why Study Programming Languages?
- Expressiveness: Choosing the right abstractions improves clarity and maintainability
- Safety & Reliability: Type systems, memory management, and runtime checks prevent errors
- Performance & Productivity: Balance optimization with developer velocity
- Interoperability & Ecosystem: Runtime, libraries, tooling influence suitability for tasks

### Language Design Dimensions
- Syntax: BNF/EBNF, tokens, precedence, associativity, reserved words
- Semantics: Operational (execution rules), Denotational (mathematical meaning), Axiomatic (Hoare logic)
- Type System: Static vs dynamic, strong vs weak, inference, polymorphism
- Memory Model: Manual vs garbage collection, stack vs heap, references vs values
- Execution Model: Compiled (AOT), interpreted, JIT, bytecode VMs
- Concurrency: Threads, async/await, message passing, transactional memory

### Paradigms Overview
- Imperative/Procedural: State + statements (C, Pascal); control structures and procedures
- Object-Oriented: Encapsulation, inheritance, polymorphism (Java, C++, C#)
- Functional: Pure functions, immutability, higher-order functions (Haskell, OCaml, F#)
- Logic: Declarative rules, unification, backtracking (Prolog)
- Concurrent/Distributed: Actors, CSP, message queues (Erlang, Go)
- Scripting/Glue: Rapid development, dynamic typing (Python, JavaScript, Ruby)

### Implementation Strategies
- Frontend: Lexing → Parsing → AST → Semantic analysis (scopes, types)
- Backend: IR → Optimization → Code generation; or interpreter that walks AST
- Runtime: Memory management (GC), exception handling, concurrency, standard library

## Key Terms
- Syntax, Semantics, Pragmatics
- Paradigm, Abstraction, Modularity
- Type System, Polymorphism, Inference
- Compilation, Interpretation, JIT, VM

## Quick Revision
- Paradigm defines how problems are modeled and solved
- Syntax ≠ Semantics; grammar specifies form, semantics give meaning
- Static typing catches errors early; dynamic typing favors flexibility
- GC eases memory; manual control can be faster but riskier

## Advanced Topics

### Gradual Typing
- Combines static and dynamic with optional annotations; TypeScript, Typed Racket
- Casts at boundaries; soundness vs completeness trade-offs

### Multi-Paradigm Language Design
- C++, Scala, Swift blend OOP + FP + imperative
- Interoperability: FFI (Foreign Function Interface), JNI, P/Invoke

### Intermediate Representations
- SSA (Static Single Assignment): every variable assigned once; phi nodes at joins
- CPS (Continuation-Passing Style): explicit control flow via continuations
- ANF (A-Normal Form): named intermediate results for simpler analysis

### JIT Compilation
- Tiered compilation: interpreter → baseline JIT → optimizing JIT
- Profiling-guided optimization (PGO): hot paths, inlining, devirtualization
- Deoptimization: speculative assumptions invalidated, fall back to interpreter

### Language Safety & Security
- Memory safety: bounds checking, no dangling pointers
- Type safety: well-typed programs don't get stuck (progress + preservation)
- Information flow: track taint, prevent leaks

### Domain-Specific Languages (DSLs)
- Internal (embedded): leverage host language syntax/types
- External: custom parser; full control but more infrastructure
- Examples: SQL, regex, Verilog, VHDL; modern: Halide, TensorFlow graph IR
