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

## Exam Tips
- Contrast paradigms with examples and trade-offs
- Explain static vs dynamic vs strong vs weak typing clearly
- Draw the compilation pipeline and name each phase

## Practice Questions
1. Compare imperative, functional, and logic paradigms with language examples.
2. Distinguish static vs dynamic typing and strong vs weak typing.
3. Outline compilation stages from source to machine code.
4. Explain operational vs denotational semantics with a simple expression.
5. Discuss pros/cons of garbage collection versus manual memory management.
