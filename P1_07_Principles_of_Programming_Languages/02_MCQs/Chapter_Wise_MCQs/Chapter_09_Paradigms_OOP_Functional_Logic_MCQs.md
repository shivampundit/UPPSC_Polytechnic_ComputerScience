# Chapter 09: Paradigms — OOP, Functional, Logic — MCQs

**Q1.** OOP supports code reuse primarily via:
A. Global variables  
B. Inheritance and composition  
C. Monads  
D. Backtracking

Correct Answer: B  
Explanation: Key reuse mechanisms in object-oriented design.

**Q2.** Functional programming discourages:
A. Recursion  
B. Side effects  
C. Higher-order functions  
D. Immutability

Correct Answer: B  
Explanation: Purity favors referential transparency.

**Q3.** Logic programming solves problems by:
A. Imperative loops  
B. Declarative rules and search (unification/backtracking)  
C. VM opcodes  
D. GC algorithms

Correct Answer: B  
Explanation: State facts/rules; solver finds proofs.

**Q4.** Dynamic dispatch is most associated with:
A. Functional  
B. Logic  
C. OOP  
D. Procedural only

Correct Answer: C  
Explanation: Runtime method selection based on receiver.

**Q5.** Type classes provide:
A. Subtype polymorphism  
B. Ad-hoc polymorphism in FP languages (constraints on types)  
C. Dynamic typing  
D. No polymorphism

Correct Answer: B  
Explanation: Haskell type classes define behavior for types.

**Q6.** Unification is:
A. Proving loop invariants  
B. Matching terms by finding substitutions  
C. Garbage collection phase  
D. JIT optimization

Correct Answer: B  
Explanation: Core to logic engines like Prolog.

**Q7.** Multiple inheritance issues are mitigated by:
A. Composition and interfaces/traits  
B. Global state  
C. Dynamic scope  
D. Reference counting

Correct Answer: A  
Explanation: Prefer composition; traits/mixins help reuse.

**Q8.** Monads primarily address:
A. VM design  
B. Structured side effects in FP  
C. Parsing speed  
D. Exception suppression

Correct Answer: B  
Explanation: Encapsulate effects like IO and state.

**Q9.** Backtracking ensures:
A. Deterministic dispatch  
B. Exploration of alternate derivations when a path fails  
C. Constant-time lookup  
D. No recursion

Correct Answer: B  
Explanation: Systematic search across possibilities.

**Q10.** Pattern matching is strongest in:
A. Purely procedural languages  
B. FP and modern OOP hybrids (match/switch)  
C. Assembly  
D. SQL

Correct Answer: B  
Explanation: Expressive deconstruction with guards.

**Q11.** Encapsulation in OOP primarily aims to:
A. Hide implementation details behind stable interfaces  
B. Eliminate inheritance  
C. Remove polymorphism  
D. Enable global variables

Correct Answer: A  
Explanation: Improves modularity and maintainability.

**Q12.** Persistent data structures in FP are:
A. Mutable in place  
B. Immutable with structural sharing  
C. Only arrays  
D. Always lazy

Correct Answer: B  
Explanation: Share unchanged parts to avoid copying.

**Q13.** Tail-call optimization (TCO) allows:
A. Faster parsing  
B. Recursion without growing the call stack  
C. Multiple dispatch  
D. Inheritance diamonds

Correct Answer: B  
Explanation: Tail calls reuse current frame.

**Q14.** SOLID’s “L” (Liskov Substitution) states:
A. Derived types must be usable wherever base types are expected  
B. Methods should be small  
C. Only single inheritance  
D. Prefer composition

Correct Answer: A  
Explanation: Behavioral substitutability requirement.

**Q15.** Functors and Applicatives generalize:
A. Polymorphism  
B. Mapping and effectful application in FP  
C. Dynamic typing  
D. Backtracking

Correct Answer: B  
Explanation: `map` for Functor; `<*>` for Applicative.

**Q16.** The Prolog cut (`!`) operator:
A. Inlines code  
B. Prunes backtracking choices  
C. Enables GC  
D. Declares types

Correct Answer: B  
Explanation: Controls search, improving performance.

**Q17.** Multiple dispatch (e.g., Julia) selects methods based on:
A. Receiver only  
B. All argument types  
C. Return type  
D. Module name

Correct Answer: B  
Explanation: Dispatch considers the full signature.

**Q18.** Referential transparency implies:
A. Expressions can be replaced by their values without changing behavior  
B. Dynamic scope  
C. Global state  
D. Type erasure

Correct Answer: A  
Explanation: Enables equational reasoning.

**Q19.** Object composition is preferred over inheritance when:
A. Is-a relationship is strong  
B. Has-a relationship and flexible reuse are desired  
C. Multiple inheritance is needed  
D. No polymorphism is allowed

Correct Answer: B  
Explanation: Composition avoids tight coupling of hierarchies.

**Q20.** Logic programming search strategy commonly uses:
A. Breadth-first only  
B. Depth-first with backtracking  
C. Random search  
D. Dijkstra’s algorithm

Correct Answer: B  
Explanation: DFS explores one branch, backtracks on failure.
