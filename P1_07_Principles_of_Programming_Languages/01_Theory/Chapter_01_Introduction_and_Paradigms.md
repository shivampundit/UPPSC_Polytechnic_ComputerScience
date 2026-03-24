# Chapter 1: Introduction and Programming Paradigms

## Role of Programming Languages

A programming language is a formal notation for specifying computations. Languages serve as the communication medium between humans and machines, but their design profoundly affects how programmers **think** about problems.

### Evaluation Criteria for Languages

| Criterion | Description | Example |
|---|---|---|
| **Readability** | Ease of reading and understanding programs | Python's enforced indentation > Perl's terse syntax |
| **Writability** | Ease of creating programs in the domain | MATLAB for matrix operations > C |
| **Reliability** | Conformance to specifications under all conditions | Ada's strong typing enhances reliability |
| **Cost** | Training, writing, compiling, executing, maintaining | Java's portability reduces deployment cost |
| **Orthogonality** | Small set of primitives combinable in uniform ways | Every data type usable as parameter, return, etc. |
| **Simplicity** | Small number of basic constructs | BASIC was simple; C++ is complex |
| **Expressiveness** | Ability to express computations conveniently | List comprehensions in Python |

### Factors Affecting Readability

| Factor | Good Example | Poor Example |
|---|---|---|
| Identifiers | `calculateMonthlyPayment()` | `cMP()` |
| Reserved words | `while ... end while` | `while ... }` nested deeply |
| Operator overloading | `+` for numbers and string concatenation | `<<` for bit shift and I/O (C++) |

---

## Programming Paradigms

### Overview

| Paradigm | Core Idea | Languages | Unit of Abstraction |
|---|---|---|---|
| **Imperative** | Step-by-step commands changing state | C, Fortran, Pascal | Statements |
| **Object-Oriented** | Objects encapsulating state + behavior | Java, C++, Python | Classes/Objects |
| **Functional** | Functions as first-class values, no side effects | Haskell, Lisp, ML, Erlang | Functions |
| **Logic** | Declare facts and rules; engine derives answers | Prolog, Datalog | Predicates |
| **Scripting** | Rapid development, dynamic typing, glue code | Python, Ruby, Perl, JavaScript | Scripts |
| **Concurrent** | Multiple threads/processes executing simultaneously | Erlang, Go, Ada | Processes/Channels |
| **Event-Driven** | Respond to events/signals | JavaScript (browser), Visual Basic | Event handlers |

### Paradigm Comparison

```
                Declarative ──────────── Imperative
                (what to do)             (how to do)
               ╱          ╲            ╱          ╲
         Functional     Logic    Procedural    Object-Oriented
         (Haskell)     (Prolog)    (C)         (Java, C++)
```

### Imperative Paradigm

- Based on von Neumann architecture: memory (variables) + processor (statements)
- Computation = sequence of state changes
- Central concepts: variables, assignment, iteration

### Object-Oriented Paradigm

- Organizes around **objects** that combine data (attributes) and behavior (methods)
- Key principles: **Encapsulation**, **Inheritance**, **Polymorphism**, **Abstraction**
- Supports modeling of real-world entities

### Functional Paradigm

- Based on mathematical functions: **same inputs always produce same outputs**
- No side effects, no mutable state
- Key concepts: recursion, higher-order functions, lazy evaluation
- Enables easier reasoning, testing, and parallelization

### Logic Paradigm

- Programs are sets of logical assertions (facts + rules)
- Execution = proving queries using logical inference
- Built-in search (backtracking) and unification

---

## Programming Environments

A programming environment includes all tools supporting the development process.

| Component | Description | Examples |
|---|---|---|
| **Editor** | Source code editing with syntax highlighting | VS Code, vim, Emacs |
| **Compiler/Interpreter** | Language translation | GCC, javac, CPython |
| **Debugger** | Step through code, inspect state | GDB, Chrome DevTools |
| **Build system** | Automate compilation and linking | Make, Gradle, CMake |
| **Version control** | Track changes over time | Git, SVN |
| **IDE** | Integrated suite of all the above | IntelliJ, Visual Studio, Eclipse |
| **Profiler** | Performance analysis | Valgrind, JProfiler |
| **Testing framework** | Automated test execution | JUnit, pytest, GoogleTest |

### IDE vs. Command-Line Development

| Aspect | IDE | Command-Line |
|---|---|---|
| Learning curve | Moderate (GUI) | Steeper (must learn tools) |
| Productivity | Higher for large projects | Higher for quick edits/scripts |
| Customization | Plugin-based | Fully configurable |
| Resource usage | Higher (GUI, indexing) | Lower |
| Debugging | Integrated visual debugger | Separate debugger tools |

---

## Language Categories by Implementation

| Method | Description | Examples | Trade-off |
|---|---|---|---|
| **Compiled** | Translated to machine code before execution | C, C++, Rust, Go | Fast execution; slow compilation; platform-specific |
| **Interpreted** | Executed statement by statement | Python, Ruby, PHP | Slow execution; fast development; portable |
| **Hybrid** | Compiled to intermediate code, then interpreted/JIT | Java (bytecode→JVM), C# (IL→CLR) | Balance of speed and portability |

```
Compiled:     Source → Compiler → Machine Code → Execute (fast)
Interpreted:  Source → Interpreter → Execute (slow but flexible)
Hybrid:       Source → Compiler → Bytecode → JIT/VM → Execute (balanced)
```

---

## Language Genealogy (Major Influences)

```
Fortran (1957) ──→ ALGOL 60 ──→ Pascal ──→ Ada
                         │           └──→ Modula-2
                         ├──→ SIMULA 67 ──→ Smalltalk ──→ Objective-C
                         │        └──→ C++ ──→ Java ──→ C#
                         │                        └──→ Kotlin
                         └──→ C (1972) ──→ C++ (1983)
Lisp (1958) ──→ Scheme ──→ Clojure
       └──→ ML ──→ Haskell
              └──→ OCaml ──→ F#
              └──→ Scala
Prolog (1972) ──→ Datalog
BASIC (1964) ──→ Visual Basic ──→ VB.NET
```

---

## Multi-Paradigm Languages

Most modern languages support multiple paradigms:

| Language | Paradigms Supported |
|---|---|
| Python | Imperative, OO, Functional, Scripting |
| C++ | Imperative, OO, Generic, Functional (C++11+) |
| Scala | OO, Functional |
| JavaScript | Imperative, OO (prototype), Functional, Event-driven |
| Kotlin | OO, Functional |
| Rust | Imperative, Functional, Concurrent |
