# Principles of Programming Languages — Diagram Descriptions Summary

Activation Record (Stack Frame)
- Show call stack: top has current frame with parameters, locals, return address.
- Include static link (to lexically enclosing frame) and dynamic link (to caller’s frame).
- Illustrate recursion: multiple frames of the same function stacked.

Closure & Lexical Scope Capture
- Depict a nested function capturing free variables from its defining scope.
- Closure object = code pointer + environment (captured bindings on heap).
- Call site uses captured values even after outer scope returns.

LL vs LR Parsing States
- LL: predictive descent; functions per nonterminal, decision via lookahead.
- LR: automaton with shift/reduce actions; parse stack + state table.
- Highlight left recursion handling: LR ok; LL refactor.

Dynamic Dispatch (Polymorphism)
- Base class reference points to derived object.
- Virtual method table (vtable) lookup selects implementation at runtime.
- Show overridden method resolved by dynamic type of receiver.

Actor Model Message Flow
- Actors with inbox queues; send() enqueues messages, process sequentially.
- Isolation: no shared state; failures contained; illustrate supervision tree.

Memory Model & GC Generations
- Heap divided into young (nursery) and old generations.
- Arrows from roots (stack/globals) to objects; write barriers on pointers from old→young.
- GC cycles: minor collection (nursery), promotion, major collection (tenured).

Hoare Logic & Loop Invariant
- Diagram: precondition {P} → loop with invariant I maintained → postcondition {Q}.
- Show three proof obligations: initialization (P ⇒ I), maintenance (I preserved), termination (I ∧ exit ⇒ Q).
