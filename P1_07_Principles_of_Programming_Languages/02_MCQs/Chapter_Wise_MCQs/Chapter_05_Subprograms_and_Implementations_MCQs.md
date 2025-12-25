# Chapter 05: Subprograms, Parameters & Scope — MCQs

1) An activation record typically contains:
- A. Source code
- B. Parameters, locals, return address, links
- C. Heap allocator state only
- D. VM bytecode
- Answer: B — Stack frame metadata for calls.

2) Passing by value-result means:
- A. Copy-in only
- B. Copy-out only
- C. Copy-in then copy-out
- D. Reference aliasing
- Answer: C — Combines input and output semantics.

3) Passing by name is evaluated in:
- A. Callee’s lexical environment
- B. Caller’s environment at each use
- C. VM global scope
- D. Heap
- Answer: B — Textual substitution-like, evaluated at use.

4) A closure captures:
- A. Dynamic scoping only
- B. The lexical environment for later use
- C. Only parameters
- D. No variables
- Answer: B — Supports higher-order functions.

5) Static link in a stack frame points to:
- A. Caller’s frame if same nesting level
- B. Lexically enclosing frame
- C. Heap base
- D. Global environment
- Answer: B — Enables access to non-local variables.

6) Overloading refers to:
- A. Multiple functions with same name but different signatures
- B. Runtime polymorphism only
- C. Memory overcommit
- D. Exception nesting
- Answer: A — Resolved at compile time.

7) Varargs enable:
- A. Multiple return values only
- B. Variable number of arguments
- C. No type safety
- D. Dynamic dispatch
- Answer: B — E.g., functions accepting any count of args.

8) Generic subprograms provide:
- A. Parametric polymorphism (type parameters)
- B. Dynamic typing
- C. VM-specific optimizations
- D. Stack-less execution
- Answer: A — Templates/generics.

9) Recursion uses:
- A. Heap instead of stack
- B. Stack frames; tail calls may reuse frames
- C. No memory
- D. Data segment only
- Answer: B — Standard call stack behavior.

10) A dynamic link in a frame points to:
- A. Enclosing lexical frame
- B. Caller’s frame
- C. Callee’s frame
- D. Global frame
- Answer: B — Supports stack unwinding during returns.
