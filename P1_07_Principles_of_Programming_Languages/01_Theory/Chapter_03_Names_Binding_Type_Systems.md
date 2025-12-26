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

## Advanced Topics

### Binding Time Spectrum
- Language design: operator precedence, reserved words
- Implementation: layout of stack frames, instruction set
- Compile: static type checking, constant folding
- Link: combining object files, resolving external symbols
- Load: virtual addresses, DLL loading
- Runtime: dynamic dispatch, late binding, reflection

### Advanced Type Systems
- **Substructural types**: Linear (exactly once), Affine (at most once), Relevant (at least once)
- **Dependent types**: types depend on values; proofs as programs (Agda, Coq, Idris)
- **Refinement types**: predicates constrain values (e.g., {x: int | x > 0})
- **Effect types**: track side effects (IO, state, exceptions) in signatures
- **Row polymorphism**: extensible records (OCaml variants, PureScript)

### Type Inference
- **Hindley–Milner (Algorithm W)**: let-polymorphism, principal types; decidable
- **Bidirectional type checking**: combines inference and checking modes
- **Local type inference**: require annotations at key points (Java generics, C# var)
- **Unification**: most general unifier (MGU), occurs check to prevent infinite types

### Gradual Typing
- Mix static/dynamic; unknown type (? or dynamic) at boundaries
- Casts inserted; blame tracking for debugging
- Compromises soundness for flexibility

### Ownership & Borrowing (Rust)
- Ownership: one owner, automatic drop
- Borrowing: shared (&T) or mutable (&mut T); lifetime annotations
- Borrow checker enforces aliasing XOR mutation

### Null Safety
- Option/Maybe types encode absence; no implicit null
- Non-nullable by default (Kotlin, Swift); opt-in nullability
- Null-object pattern or sentinel values as alternatives
