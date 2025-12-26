# Chapter 05: Subprograms, Parameters & Scope — MCQs

**Q1.** An activation record typically contains:
A. Source code  
B. Parameters, locals, return address, links  
C. Heap allocator state only  
D. VM bytecode

Correct Answer: B  
Explanation: Stack frame metadata for calls.

**Q2.** Passing by value-result means:
A. Copy-in only  
B. Copy-out only  
C. Copy-in then copy-out  
D. Reference aliasing

Correct Answer: C  
Explanation: Combines input and output semantics.

**Q3.** Passing by name is evaluated in:
A. Callee’s lexical environment  
B. Caller’s environment at each use  
C. VM global scope  
D. Heap

Correct Answer: B  
Explanation: Textual substitution-like, evaluated at use.

**Q4.** A closure captures:
A. Dynamic scoping only  
B. The lexical environment for later use  
C. Only parameters  
D. No variables

Correct Answer: B  
Explanation: Supports higher-order functions.

**Q5.** Static link in a stack frame points to:
A. Caller’s frame if same nesting level  
B. Lexically enclosing frame  
C. Heap base  
D. Global environment

Correct Answer: B  
Explanation: Enables access to non-local variables.

**Q6.** Overloading refers to:
A. Multiple functions with same name but different signatures  
B. Runtime polymorphism only  
C. Memory overcommit  
D. Exception nesting

Correct Answer: A  
Explanation: Resolved at compile time.

**Q7.** Varargs enable:
A. Multiple return values only  
B. Variable number of arguments  
C. No type safety  
D. Dynamic dispatch

Correct Answer: B  
Explanation: E.g., functions accepting any count of args.

**Q8.** Generic subprograms provide:
A. Parametric polymorphism (type parameters)  
B. Dynamic typing  
C. VM-specific optimizations  
D. Stack-less execution

Correct Answer: A  
Explanation: Templates/generics.

**Q9.** Recursion uses:
A. Heap instead of stack  
B. Stack frames; tail calls may reuse frames  
C. No memory  
D. Data segment only

Correct Answer: B  
Explanation: Standard call stack behavior.

**Q10.** A dynamic link in a frame points to:
A. Enclosing lexical frame  
B. Caller’s frame  
C. Callee’s frame  
D. Global frame

Correct Answer: B  
Explanation: Supports stack unwinding during returns.

**Q11.** Lexical (static) scoping resolves names by:
A. Call stack order  
B. Source code nesting at compile time  
C. Runtime dynamic links only  
D. Global table only

Correct Answer: B  
Explanation: Based on lexical structure of program text.

**Q12.** Dynamic scoping resolves names by:
A. Lexical nesting  
B. Traversing caller chain at runtime  
C. Module imports  
D. Type inference

Correct Answer: B  
Explanation: Looks up through dynamic call chain.

**Q13.** Closures typically allocate captured environment on:
A. Stack  
B. Heap  
C. Register file  
D. ROM

Correct Answer: B  
Explanation: Needs lifetime beyond stack frame.

**Q14.** Default arguments are bound:
A. At call site only  
B. At definition (language-specific; beware of mutable defaults)  
C. At link time  
D. Never

Correct Answer: B  
Explanation: Many languages evaluate defaults at definition.

**Q15.** Multiple return values are implemented via:
A. Only tuples  
B. Tuples/structs or registers/ABI conventions  
C. Globals  
D. Exceptions

Correct Answer: B  
Explanation: Language/ABI dependent mechanisms.

**Q16.** Re-entrancy requires that functions:
A. Use global mutable state  
B. Avoid global mutable state or guard it  
C. Never allocate  
D. Be tail-recursive

Correct Answer: B  
Explanation: Re-entrant code can be safely interrupted/re-entered.

**Q17.** Overriding differs from overloading by:
A. Compile-time vs runtime dispatch  
B. Same signature in subtype vs different signatures  
C. Parameter count change only  
D. Return type only

Correct Answer: B  
Explanation: Overriding replaces behavior in subclass; dynamic dispatch.

**Q18.** Name mangling is used to:
A. Obfuscate binaries  
B. Encode function signatures for linking  
C. Compress code  
D. Encrypt symbols

Correct Answer: B  
Explanation: Enables overloading across languages/linkers.

**Q19.** Tail-call optimization is essential for:
A. CPS-transformed code and deep recursion  
B. Stack growth  
C. Heap compaction  
D. SSA

Correct Answer: A  
Explanation: Prevents stack overflow for tail-recursive loops.

**Q20.** Variance annotations control:
A. GC pauses  
B. Subtyping of parameterized types (covariance/contravariance)  
C. Parsing precedence  
D. Register allocation

Correct Answer: B  
Explanation: Determines substitutability relationships.
