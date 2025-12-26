# Chapter 06: Data Abstraction & Encapsulation — MCQs

**Q1.** Encapsulation primarily provides:
A. Code generation  
B. Information hiding via access control  
C. Faster parsing  
D. Memory compaction

Correct Answer: B  
Explanation: Restricts direct access to internal state.

**Q2.** Composition over inheritance is preferred because:
A. It ensures faster execution always  
B. It avoids fragile base class problems and tight coupling  
C. It eliminates polymorphism  
D. It removes encapsulation

Correct Answer: B  
Explanation: Promotes flexible reuse and decoupling.

**Q3.** Interface vs abstract class:
A. Interface = concrete; abstract = no methods  
B. Interface = contract only; abstract = partial implementation  
C. Both identical  
D. Abstract classes have no fields

Correct Answer: B  
Explanation: Interfaces define behavior; abstract classes can share code.

**Q4.** Dynamic dispatch selects:
A. Method at compile time  
B. Variable at parse time  
C. Method implementation at runtime based on receiver type  
D. Memory allocator

Correct Answer: C  
Explanation: Enables polymorphic behavior.

**Q5.** Access modifiers (e.g., private) help:
A. GC performance  
B. Parse table generation  
C. Limit external visibility of members  
D. Increase binary size

Correct Answer: C  
Explanation: Control exposure of class internals.

**Q6.** A data abstraction is:
A. Raw memory layout of objects  
B. A defined interface hiding representation  
C. VM instruction set  
D. A parsing technique

Correct Answer: B  
Explanation: Separates interface from implementation.

**Q7.** Multiple inheritance drawbacks include:
A. Diamond problem ambiguities  
B. No dynamic dispatch  
C. Lack of encapsulation  
D. No polymorphism

Correct Answer: A  
Explanation: Resolving method conflicts can be complex.

**Q8.** SOLID’s LSP emphasizes:
A. Subtypes must be substitutable for their base types  
B. Avoid using interfaces  
C. Prefer dynamic typing  
D. Use global variables

Correct Answer: A  
Explanation: Behavioral substitutability requirement.

**Q9.** A getter/setter pair exists to:
A. Break encapsulation  
B. Provide controlled access to fields  
C. Speed up parsing  
D. Replace polymorphism

Correct Answer: B  
Explanation: Encapsulate field access with invariants.

**Q10.** A mixin/trait enables:
A. Deep inheritance only  
B. Code reuse without classic inheritance hierarchy  
C. No encapsulation  
D. Static typing removal

Correct Answer: B  
Explanation: Share behavior compositionally.

**Q11.** Encapsulation boundaries are enforced by:
A. Linker  
B. Language access control and module systems  
C. CPU microcode  
D. GC

Correct Answer: B  
Explanation: Access modifiers and modules restrict visibility.

**Q12.** Abstract Data Type (ADT) specifications include:
A. Implementation details  
B. Operations and their axioms/contracts  
C. Byte layout  
D. Register allocation

Correct Answer: B  
Explanation: ADTs define what operations mean, not how.

**Q13.** Information hiding reduces:
A. Coupling and increases maintainability  
B. Polymorphism  
C. Type safety  
D. Performance always

Correct Answer: A  
Explanation: Fewer exposed details → fewer dependencies.

**Q14.** In languages with properties, invariants should be enforced in:
A. Callers  
B. Setters  
C. Getters  
D. VM

Correct Answer: B  
Explanation: Validate state on mutation.

**Q15.** Subtype substitutability fails when:
A. Precondition is weakened and postcondition strengthened  
B. Preconditions are strengthened or postconditions weakened  
C. Invariants hold  
D. Methods are final

Correct Answer: B  
Explanation: Violates LSP; clients may break.

**Q16.** Open/closed principle suggests modules be:
A. Open for modification  
B. Open for extension, closed for modification  
C. Closed for extension  
D. Always final

Correct Answer: B  
Explanation: Extend without editing stable code.

**Q17.** Encapsulation can be broken by:
A. Returning mutable internal references  
B. Using private fields  
C. Defensive copying  
D. Immutability

Correct Answer: A  
Explanation: Exposes internal state directly.

**Q18.** Traits resolve conflicts via:
A. Random choice  
B. Explicit composition rules or linearization  
C. Overloading only  
D. Global flags

Correct Answer: B  
Explanation: Language defines conflict resolution strategies.

**Q19.** Modules/packages primarily provide:
A. Dynamic dispatch  
B. Namespaces and deployment encapsulation  
C. Tail calls  
D. SSA

Correct Answer: B  
Explanation: Control visibility/imports and packaging.

**Q20.** Data hiding in C achieved by:
A. public fields in structs  
B. Opaque pointers with functions as accessors  
C. Preprocessor only  
D. Inline assembly

Correct Answer: B  
Explanation: Expose header APIs; hide struct in .c file.
