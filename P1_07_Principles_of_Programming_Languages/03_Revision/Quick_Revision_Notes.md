# Principles of Programming Languages — Quick Revision Notes

- Paradigms: Imperative (state + statements), OOP (encapsulation/inheritance/polymorphism), Functional (pure functions, immutability, HOFs), Logic (facts/rules, unification, backtracking).
- Syntax vs Semantics: Syntax via BNF/EBNF and CFGs; semantics via operational (machine steps), denotational (math meaning), axiomatic (Hoare logic).
- Lexing/Parsing: Tokens by regex; parsers via LL (top-down) and LR (bottom-up); precedence/associativity disambiguate expressions; attribute grammars add types/scopes.
- Types: Static vs dynamic; strong vs weak; polymorphism (parametric/generics, subtype/LSP, ad-hoc/overloading or type classes); inference (Hindley–Milner).
- Names & Bindings: Binding times (design/compile/link/load/run), scope (lexical vs dynamic), lifetime (stack vs heap).
- Expressions & Control: Short-circuiting; evaluation order and side effects; selection (if/switch), iteration (for/while), recursion and tail-call optimization; continuations/coroutines; pattern matching.
- Subprograms: Procedures/functions, activation records (params/locals/return addr/links), closures capturing lexical environment; parameter modes (value, reference, result, value-result, name).
- OOP: Composition over inheritance; interfaces vs abstract classes; dynamic dispatch; SOLID (SRP, OCP, LSP, ISP, DIP); traits/mixins; encapsulation via access modifiers.
- Functional: Lambda calculus basics; laziness; ADTs and pattern matching; type classes; monads for effects (Maybe/Either/IO).
- Logic: Horn clauses; SLD resolution; unification; backtracking; Prolog idioms (cuts, recursion, negation-as-failure caveats).
- Memory Management: Manual vs GC; GC types (mark-sweep, copying, generational, ref counting); trade-offs (pause/throughput/fragmentation).
- Concurrency: Threads (locks, races, deadlocks), message passing/actors, async/await; memory visibility (happens-before, fences/volatiles); transactional memory.
- Exceptions: Checked vs unchecked; try/catch/finally; RAII/try-with-resources; avoid exceptions for routine control flow; log actionable context.

High-Yield Formulas & Rules
- Deadlock prevention: Break circular wait via resource ordering; or avoid hold-and-wait.
- Tail recursion: Optimizable when final action is the recursive call.
- LSP: Derived types must preserve base type behavioral contracts.

Exam Tips
- Draw the compilation pipeline clearly and label each phase.
- Compare typing systems with precise examples and trade-offs.
- Use small code snippets to illustrate closures, pattern matching, and dynamic dispatch.
