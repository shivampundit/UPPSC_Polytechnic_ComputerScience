# Chapter 05: Subprograms, Parameters & Scope

## Objectives
- Understand procedures/functions, closures, and activation records
- Compare parameter passing modes: by value, reference, result, name
- Study scope, linkage, and overloading

## Theory
### Subprograms
- Procedures vs Functions: side effects vs pure return
- Activation Record (Stack Frame): parameters, locals, return address, dynamic/static links
- Closures: capture lexical environment; enable higher-order functions

### Parameter Passing Modes
- By Value: copy-in; callee cannot affect caller’s variable
- By Reference: aliasing to caller’s variable; side effects possible
- By Result: copy-out on return
- By Value-Result: copy-in and copy-out
- By Name: textual substitution-like; evaluated in caller’s context

### Scope & Linkage
- Static scope and nested functions; lexical binding
- Overloading & Default arguments; varargs
- Generic subprograms (templates) and specialization

## Key Terms
- Activation record, Static link, Dynamic link
- Closure, Higher-order function
- Parameter passing modes, Aliasing

## Quick Revision
- Closures enable functions that remember their environment
- Value-result combines input and output semantics
- Activation records manage call stack metadata and locals

## Advanced Topics

### Activation Record Layout
- **Components**: return address, dynamic link (caller's frame), static link (lexical parent), parameters, local variables, temporaries
- **Calling conventions**: caller-saved vs callee-saved registers; argument order (left-to-right, right-to-left)
- **Stack vs heap allocation**: stack for scoped locals; heap for upward funargs (closures)

### Closures & First-Class Functions
- **Flat closure**: copy all captured variables
- **Shared closure**: pointer to environment; risk of mutation
- **Funarg problem**: downward (pass function down call chain) vs upward (return function)
- **Lambda lifting**: transform closures to top-level functions with explicit environment parameter

### Parameter Passing Modes Detailed
- **By value**: copy; safe; may be expensive for large structures
- **By reference**: alias; efficient; aliasing complicates reasoning
- **By result (out)**: uninitialized on entry, written on exit
- **By value-result (copy-in/copy-out)**: both directions; avoids aliasing pitfalls of by-reference
- **By name (call-by-name)**: substitute text/thunk; lazy, rare (Algol 60); Jensen's device
- **By need**: call-by-name + memoization

### Overloading & Polymorphism
- **Ad-hoc polymorphism (overloading)**: same name, different implementations by signature
- **Parametric polymorphism (generics)**: one definition for many types; type erasure (Java) vs monomorphization (C++/Rust)
- **Type classes (Haskell)**: constrained parametric polymorphism; dictionary passing at runtime

### Tail Call Optimization (TCO)
- Tail call: last action is call; no need to preserve caller frame
- Reuse frame: constant stack depth; essential for functional languages
- Tail recursion modulo cons (TRMC): limited form allowing one constructor after recursive call

### Higher-Order Functions & Combinators
- **Map, filter, reduce/fold**: classic HOFs
- **Function composition (∘)**: `(f ∘ g)(x) = f(g(x))`
- **Currying**: transform `f(x, y)` into `f(x)(y)`; partial application
- **Combinators**: Y (fixed-point), S, K, I; basis for lambda calculus implementations
