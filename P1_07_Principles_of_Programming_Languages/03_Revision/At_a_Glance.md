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

## Advanced Summary

### Parsing Algorithm Comparison
| Algorithm | Type | Complexity | Left Recursion | Ambiguity |
|-----------|------|------------|----------------|-----------|
| LL(k) | Top-down | O(n) | ✗ | ✗ |
| LR(k)/LALR | Bottom-up | O(n) | ✓ | ✗ |
| Earley | General CFG | O(n³) worst | ✓ | ✓ |
| GLR | Bottom-up | O(n³) worst | ✓ | ✓ |
| PEG | Top-down | O(n) | ✓ | ✗ (ordered) |

### Type System Features
- **Gradual typing**: Optional annotations; casts at boundaries (TypeScript)
- **Dependent types**: Types depend on values; proofs as programs (Agda, Coq, Idris)
- **Refinement types**: Predicates constrain values {x: int | x > 0}
- **Effect types**: Track side effects (IO, state, exceptions)
- **Substructural**: Linear (use once), Affine (≤1), Relevant (≥1)

### GC Comparison
| Type | Pros | Cons | Use Case |
|------|------|------|----------|
| Mark-Sweep | Simple | Fragmentation, pause | General |
| Copying | Fast alloc, no frag | 2× memory | Young gen |
| Generational | Fast minor GC | Write barriers | JVM, .NET |
| Reference Counting | Immediate | Cycles, overhead | Python, Swift (with cycle collector) |
| Concurrent | Low pause | Complex barriers | Server apps |

### Concurrency Model Comparison
| Model | Communication | State | Scalability | Example |
|-------|---------------|-------|-------------|---------|
| Threads + Locks | Shared memory | Mutable | Moderate | Java, C++ |
| Actors | Messages | Isolated | High | Erlang, Akka |
| CSP/Channels | Messages | Shared/isolated | High | Go |
| Async/await | Callbacks/promises | Shared | Very high (I/O) | JS, Python, C# |
| STM | Shared (transactional) | Mutable | Moderate | Haskell, Clojure |

### Lambda Calculus Essentials
- **Combinators**: S, K, I basis; Y for recursion
- **Church numerals**: 0 = λf.λx.x; succ = λn.λf.λx.f (n f x)
- **Church booleans**: true = λx.λy.x; false = λx.λy.y
- **Reduction strategies**: Normal order (outermost); Applicative order (innermost)

### Monad Hierarchy
```
Functor (fmap)
  ↓
Applicative (pure, <*>)
  ↓
Monad (return, >>=)
```

### SOLID Quick Reference
1. **SRP**: One reason to change
2. **OCP**: Open for extension, closed for modification
3. **LSP**: Subtypes substitutable for base types
4. **ISP**: Many specific interfaces > one general
5. **DIP**: Depend on abstractions, not concretions
