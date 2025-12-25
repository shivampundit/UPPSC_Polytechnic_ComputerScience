# Principles of Programming Languages — At a Glance

- Paradigms: Imperative (state), OOP (encapsulation/inheritance/polymorphism), Functional (pure/immutable/HOFs), Logic (facts/rules/unification/backtracking).
- Syntax vs Semantics: BNF/EBNF + CFGs for form; operational/denotational/axiomatic for meaning.
- Parsing: LL (top-down) vs LR (bottom-up); precedence/associativity for expressions; attribute grammars add types/scopes.
- Types: Static vs dynamic; strong vs weak; polymorphism (parametric/subtype/ad-hoc); inference (Hindley–Milner).
- Subprograms: Activation records (params/locals/return addr/links); closures capture lexical environment; parameter modes (value, reference, result, value-result, name).
- Control: Short-circuiting; recursion and tail-call optimization; continuations/coroutines; pattern matching.
- OOP Essentials: Composition over inheritance; interfaces vs abstract classes; dynamic dispatch; SOLID (SRP, OCP, LSP, ISP, DIP).
- Functional Essentials: Lambda calculus basics; ADTs + pattern matching; type classes; monads (Maybe/Either/IO).
- Logic Essentials: Horn clauses; SLD resolution; cuts; negation-as-failure caveats.
- Memory & GC: mark-sweep, copying, generational, ref counting; trade-offs: pauses/fragmentation/throughput.
- Concurrency: threads/locks (races, deadlocks), actors, async/await; happens-before, fences/volatiles.
- Exceptions: checked vs unchecked; try/catch/finally; RAII/try-with-resources; avoid using exceptions for normal control flow.

High-Yield Nuggets
- Deadlock: mutual exclusion + hold-and-wait + no preemption + circular wait → break one (e.g., impose resource order).
- LSP: Subtypes must honor base-type contracts; no surprising behavior changes.
- Tail recursion: optimizable when recursive call is last action.
- Hoare Triple: {P} C {Q} with invariants for loops.
