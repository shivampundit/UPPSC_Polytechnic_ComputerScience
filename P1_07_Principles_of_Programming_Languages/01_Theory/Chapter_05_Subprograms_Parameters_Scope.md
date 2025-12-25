# Chapter 05: Subprograms, Parameters & Scope

## Objectives
- Understand procedures/functions, closures, and activation records
- Compare parameter passing modes: by value, reference, result, name
- Study scope, linkage, and overloading

## Theory
### Subprograms
- Procedures vs Functions: side effects vs pure return
- Activation Record (Stack Frame): parameters, locals, return address, dynamic/static links
- Closures: capture lexical environment; enable higher-order functions

### Parameter Passing Modes
- By Value: copy-in; callee cannot affect caller’s variable
- By Reference: aliasing to caller’s variable; side effects possible
- By Result: copy-out on return
- By Value-Result: copy-in and copy-out
- By Name: textual substitution-like; evaluated in caller’s context

### Scope & Linkage
- Static scope and nested functions; lexical binding
- Overloading & Default arguments; varargs
- Generic subprograms (templates) and specialization

## Key Terms
- Activation record, Static link, Dynamic link
- Closure, Higher-order function
- Parameter passing modes, Aliasing

## Quick Revision
- Closures enable functions that remember their environment
- Value-result combines input and output semantics
- Activation records manage call stack metadata and locals

## Exam Tips
- Draw a stack frame and label its components
- Use examples to show differences among passing modes
- Explain closures with a nested-function example

## Practice Questions
1. Illustrate an activation record for a recursive call.
2. Compare by value vs by reference with side-effect examples.
3. Explain by name with a scenario and its pitfalls.
4. Show how closures capture variables in lexical scope.
5. Discuss generic functions and type specialization benefits.
