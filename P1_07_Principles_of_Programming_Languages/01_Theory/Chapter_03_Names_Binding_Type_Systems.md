# Chapter 03: Names, Binding & Type Systems

## Objectives
- Understand identifiers, bindings, scope, and lifetime
- Compare static vs dynamic typing; strong vs weak typing
- Learn polymorphism: parametric, subtype, ad-hoc; and type inference

## Theory
### Names & Bindings
- Identifier → entity (variable, function, type)
- Binding: association of name to entity; can occur at different times
- Binding Time: language design, compile, link, load, run-time

### Scope & Lifetime
- Static (lexical) scope: determined by program text; block structure
- Dynamic scope: determined by call chain; harder to reason about
- Lifetime: duration an entity exists (stack vs heap)

### Type Systems
- Static vs Dynamic: type checking at compile vs run-time
- Strong vs Weak: how strictly types are enforced/coerced
- Polymorphism:
  - Parametric: functions work for any type (generics)
  - Subtype: Liskov substitution; inheritance/interface-based
  - Ad-hoc: overloading or type-class-based
- Type Inference: deduce types automatically (Hindley–Milner)

### Safety & Soundness
- Progress & Preservation: well-typed programs don’t get stuck; types preserved during evaluation
- Null/reference safety: options/Maybe types; non-null types

## Key Terms
- Binding, Scope, Lifetime, Environment
- Static/Dynamic typing, Strong/Weak typing
- Polymorphism (parametric, subtype, ad-hoc), Type inference
- Soundness, Liskov substitution principle

## Quick Revision
- Lexical scope is predictable; dynamic scope depends on call stack
- Generics enable parametric polymorphism; interfaces/classes enable subtyping
- Hindley–Milner is common in functional languages for inference

## Exam Tips
- Illustrate scope with nested blocks and shadowing examples
- Distinguish polymorphism kinds with precise examples
- Define soundness (progress & preservation) succinctly

## Practice Questions
1. Differentiate scope vs lifetime with examples.
2. Explain strong vs weak typing with counter-examples.
3. Show parametric polymorphism using a generic function signature.
4. Describe Hindley–Milner inference on a simple function.
5. State and explain the Liskov substitution principle.
