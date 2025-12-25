# Principles of Programming Languages — Tables Summary

Syntax vs Semantics vs Pragmatics
- Syntax: Form/structure (tokens, grammar, precedence).
- Semantics: Meaning/behavior (operational, denotational, axiomatic).
- Pragmatics: Practical usage (style, libraries, performance, tooling).

LL vs LR Parsing
- LL (top-down): Predictive; simpler to handwrite; struggles with left recursion.
- LR (bottom-up): More powerful; handles left recursion; parser generators common.
- Use LL for simple grammars; LR for industrial-strength languages.

Parameter Passing Modes
- By Value: copy-in; safe, no aliasing; can be expensive for large values.
- By Reference: alias to caller; side effects possible; efficient for large objects.
- By Result: copy-out only; output parameters; watch uninitialized reads.
- By Value-Result: copy-in + copy-out; semantics depend on evaluation order.
- By Name: evaluated in caller’s context at use; powerful but can be surprising.

Typing Systems
- Static vs Dynamic: compile-time checking vs run-time checking.
- Strong vs Weak: strict enforcement vs permissive coercions.
- Inference: deduce types (e.g., Hindley–Milner), reduce annotations.

Polymorphism
- Parametric: functions/types generic over any type (generics).
- Subtype: inheritance/interface-based substitutability (LSP).
- Ad-hoc: overloading/type classes with constrained implementations.

Paradigms Overview
- OOP: encapsulation, inheritance, polymorphism; composition over inheritance.
- Functional: pure functions, immutability, HOFs, ADTs, monads.
- Logic: facts/rules; unification; backtracking; declarative.

GC Strategies
- Mark-Sweep: traces reachable; simple; fragmentation possible.
- Copying: fast allocation; compacts; doubles memory regions.
- Generational: nursery + tenured; assumes young die young; write barriers.
- Reference Counting: simple; cycles need assistance.

Concurrency Models
- Threads + Locks: shared memory; risks: data races, deadlocks.
- Actors/Message Passing: isolated state; communicate via messages.
- Async/Await: structured I/O concurrency; cooperative scheduling.

Exceptions
- Checked: compiler enforces declaration/handling (Java-style).
- Unchecked: runtime only; for programming errors (e.g., NullPointer).
- Cleanup: RAII (deterministic) vs try-with-resources/finally.
