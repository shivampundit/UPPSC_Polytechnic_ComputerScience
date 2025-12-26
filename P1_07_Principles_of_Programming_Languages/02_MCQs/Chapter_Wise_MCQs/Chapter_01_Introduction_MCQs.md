# Chapter 01: Introduction & Paradigms — MCQs

**Q1.** Which paradigm primarily emphasizes state changes through statements?
A. Functional  
B. Logic  
C. Imperative  
D. Declarative

Correct Answer: C  
Explanation: Imperative focuses on mutable state and commands.

**Q2.** Which best distinguishes syntax from semantics?
A. Syntax is meaning; semantics is form  
B. Syntax is form; semantics is meaning  
C. Both are meaning  
D. Both are form

Correct Answer: B  
Explanation: Syntax is surface structure; semantics is behavior/meaning.

**Q3.** A language running on a VM with bytecode compilation typically uses:
A. AOT only  
B. Interpretation only  
C. Hybrid compile + interpret/JIT  
D. No compilation

Correct Answer: C  
Explanation: Many modern languages use hybrid strategies.

**Q4.** Which pairing is correct?
A. Denotational semantics → machine steps  
B. Operational semantics → mathematical functions  
C. Axiomatic semantics → Hoare logic  
D. Axiomatic semantics → parser combinators

Correct Answer: C  
Explanation: Axiomatic uses Hoare triples for reasoning.

**Q5.** Strong typing generally implies:
A. No type conversions exist  
B. Operations respect declared types; invalid ops are disallowed  
C. Always static typing  
D. Always dynamic typing

Correct Answer: B  
Explanation: Strong typing restricts invalid type mixtures.

**Q6.** JIT compilation improves performance by:
A. Eliminating runtime entirely  
B. Compiling all code at install time  
C. Optimizing hot paths during execution  
D. Removing type checks

Correct Answer: C  
Explanation: JIT optimizes frequently executed paths.

**Q7.** A scripting language typically favors:
A. Heavy compile-time optimization  
B. Static typing with generics  
C. Rapid development and dynamic features  
D. No GC

Correct Answer: C  
Explanation: Emphasis on productivity and flexibility.

**Q8.** Which is not a core OOP pillar?
A. Encapsulation  
B. Inheritance  
C. Polymorphism  
D. Laziness

Correct Answer: D  
Explanation: Laziness is associated with functional languages.

**Q9.** Functional programming emphasizes:
A. Side-effectful procedures  
B. Pure functions and immutability  
C. Global shared state  
D. Inheritance hierarchies

Correct Answer: B  
Explanation: FP prefers purity and immutable data.

**Q10.** Logic programming relies on:
A. Procedural steps  
B. Declarative rules and unification  
C. Class inheritance  
D. Memory addresses

Correct Answer: B  
Explanation: Facts/rules; solver uses unification and backtracking.

**Q11.** Gradual typing combines:
A. Static + dynamic typing with opt-in annotations  
B. Strong + weak typing only  
C. Nominal + structural inheritance  
D. Duck typing with units of measure

Correct Answer: A  
Explanation: Gradual typing lets parts of a program be statically typed.

**Q12.** Referential transparency enables:
A. Global variables  
B. Equational reasoning and safe memoization  
C. Pointer arithmetic  
D. Runtime codegen only

Correct Answer: B  
Explanation: Expressions can be replaced by values without changing behavior.

**Q13.** A small-step operational semantics models:
A. Only final result  
B. Individual reduction steps of execution  
C. Compiler passes  
D. Parser states

Correct Answer: B  
Explanation: Small-step defines transitions between configurations.

**Q14.** Axiomatic Hoare triple {P} C {Q} states:
A. If Q then execute C  
B. If P holds, executing C ensures Q holds  
C. C implies P and Q  
D. P equals Q

Correct Answer: B  
Explanation: Precondition P, command C, postcondition Q.

**Q15.** Denotational semantics interprets programs as:
A. State machines  
B. Mathematical functions over domains  
C. Bytecode sequences  
D. Parse trees only

Correct Answer: B  
Explanation: It maps syntax to mathematical objects with compositionality.

**Q16.** Meta-circular interpreter is:
A. An interpreter written in a different language only  
B. An interpreter written in the same language it interprets  
C. A compiler optimizer  
D. A parser generator

Correct Answer: B  
Explanation: Helps specify semantics and bootstrap implementations.

**Q17.** Parametric polymorphism provides:
A. Overloading based on arity  
B. Generic functions/types independent of concrete types  
C. Dynamic casts only  
D. Subtype coercion

Correct Answer: B  
Explanation: Generics allow uniform code over type parameters.

**Q18.** Structural typing checks:
A. Names of types  
B. Shape/structure compatibility  
C. Package names  
D. Runtime tags only

Correct Answer: B  
Explanation: Compatibility is based on members rather than nominal names.

**Q19.** Multiple dispatch chooses method by:
A. Receiver type only  
B. Types of all arguments at runtime  
C. Compile-time templates only  
D. Return type

Correct Answer: B  
Explanation: Method selected by combination of argument types.

**Q20.** CPS (continuation-passing style) makes control explicit by:
A. Using goto  
B. Passing continuation functions as extra arguments  
C. Removing functions  
D. Inlining everything

Correct Answer: B  
Explanation: Continuations represent “rest of computation.”
