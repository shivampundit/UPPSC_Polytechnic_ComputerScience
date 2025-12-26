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

## Advanced Quick Reference

### Parsing Complexity
- LL(k): O(n) top-down; no left recursion
- LR(k)/LALR(1): O(n) bottom-up; yacc/bison standard
- Earley: O(n³) general CFG; O(n) for LR-like grammars
- GLR: handles ambiguity; parallel parses

### Type Systems
- Substructural: Linear (use exactly once), Affine (≤1), Relevant (≥1)
- Dependent: types depend on values (Agda, Coq)
- Refinement: predicates constrain values {x: int | x > 0}
- Effect: track side effects in signatures

### Garbage Collection
- Mark-Sweep: trace + reclaim; fragmentation
- Copying: semispace; fast bump allocation; 2× memory
- Generational: nursery + tenured; write barriers; minor GC frequent
- Concurrent: tri-color marking; read/write barriers

### Concurrency Patterns
- Lock-free: CAS loops; some thread progresses
- Wait-free: all threads progress (rare)
- ABA problem: version tags or hazard pointers
- RCU (Read-Copy-Update): readers lockless; writers copy-update
- Work-stealing: idle threads steal from busy queues

### Lambda Calculus
- Beta-reduction: (λx. e) v → e[v/x]
- Y combinator: Y f = f (Y f); enables recursion
- Church encodings: booleans, numbers as functions

### Monad Laws
- Left identity: return a >>= f ≡ f a
- Right identity: m >>= return ≡ m
- Associativity: (m >>= f) >>= g ≡ m >>= (\x -> f x >>= g)

### Ownership (Rust)
- One owner; automatic drop
- Shared (&T) xor mutable (&mut T) borrows
- Borrow checker prevents aliasing + mutation

### Prolog Techniques
- Difference lists: O(1) append
- Cut (!): green (optimization) vs red (semantic)
- Tabling: memoize goals; XSB/SWI
- CLP(FD): constraint propagation + labeling

## Common Pitfalls

1. **Left recursion in LL parsers**: Must eliminate or use LR
2. **Occurs check omission**: Can create infinite types in unification
3. **Unchecked downcasts**: Violate type safety; prefer pattern matching
4. **Space leaks in lazy evaluation**: Force strictness with seq/bang patterns
5. **Deadlock via lock ordering**: Impose global resource order
6. **Red cuts in Prolog**: Change semantics; prefer green cuts or if-then-else
7. **Exceptions for control flow**: Anti-pattern; use Result/Either types
8. **Forgetting write barriers in GC**: Old→young pointers must be tracked
9. **ABA in lock-free structures**: Use version counters or hazard pointers
10. **Non-tail recursion in strict languages**: Stack overflow; convert to tail or iteration
