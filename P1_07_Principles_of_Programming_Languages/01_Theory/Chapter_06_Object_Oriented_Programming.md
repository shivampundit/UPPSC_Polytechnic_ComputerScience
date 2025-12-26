# Chapter 06: Object-Oriented Programming

## Objectives
- Understand OOP pillars: encapsulation, inheritance, polymorphism
- Learn class design, interfaces, composition vs inheritance
- Grasp dynamic dispatch, method overriding, and access control

## Theory
### OOP Foundations
- Classes & Objects: state (fields) + behavior (methods)
- Encapsulation: information hiding via access modifiers
- Inheritance: reuse and extension; single vs multiple; interface-based
- Polymorphism: subtype substitutability; dynamic dispatch

### Design Considerations
- Composition over Inheritance: flexible reuse, avoids fragile base class
- Interfaces & Abstract Classes: contracts vs partial implementations
- SOLID Principles: SRP, OCP, LSP, ISP, DIP
- Error Handling & Exceptions in OOP: invariants, fail-fast

### Advanced Topics
- Mixins/Traits: share behavior without deep inheritance
- Generics: type-safe collections/utilities
- Reflection & Metaprogramming: dynamic behavior; consider safety/perf

## Key Terms
- Encapsulation, Inheritance, Polymorphism
- Composition, Interfaces, Abstract classes, SOLID

## Quick Revision
- Prefer composition to avoid tight coupling
- Dynamic dispatch enables runtime method selection
- Interfaces define contracts; abstract classes share base logic

## Advanced Topics

### Dynamic Dispatch Mechanisms
- **Virtual table (vtable)**: array of function pointers; index by method slot
- **Interface table (itable)**: map interface methods to implementation
- **Inline caching**: speculative optimization; check type, call direct if match
- **Devirtualization**: static analysis or PGO determine exact type, inline call

### SOLID Principles Deep Dive
- **Single Responsibility Principle (SRP)**: class has one reason to change
- **Open/Closed Principle (OCP)**: open for extension, closed for modification (via inheritance/composition)
- **Liskov Substitution Principle (LSP)**: subtypes must honor base contracts; contravariant inputs, covariant outputs
- **Interface Segregation Principle (ISP)**: many specific interfaces > one general
- **Dependency Inversion Principle (DIP)**: depend on abstractions, not concretions

### Multiple Inheritance & Diamond Problem
- **Diamond problem**: ambiguity when same base inherited via two paths
- **Solutions**: virtual inheritance (C++), interfaces (Java/C#), linearization (C3 MRO in Python), traits (Scala/Rust)
- **Traits**: composable units of behavior; no state (or minimal); resolved at compile time

### Generics & Variance
- **Invariance**: `List<Dog>` ≠ `List<Animal>`
- **Covariance**: if Dog <: Animal, then `Producer<Dog>` <: `Producer<Animal>`; safe for read-only (out in C#)
- **Contravariance**: `Consumer<Animal>` <: `Consumer<Dog>`; safe for write-only (in in C#)
- **Wildcards (Java)**: `? extends T` (covariant), `? super T` (contravariant)

### Reflection & Metaprogramming
- **Reflection**: inspect types/members at runtime; invoke methods dynamically
- **Use cases**: serialization, ORMs, dependency injection, plugin systems
- **Trade-offs**: flexibility vs performance, type safety, security
- **Annotations/Attributes**: metadata for declarative configuration

### Design Patterns (Selected)
- **Creational**: Singleton, Factory, Builder, Prototype
- **Structural**: Adapter, Decorator, Proxy, Composite, Facade
- **Behavioral**: Strategy, Observer, Command, Iterator, Visitor, Template Method
- **Concurrency**: Active Object, Monitor, Reactor

### Aspect-Oriented Programming (AOP)
- **Cross-cutting concerns**: logging, security, transactions
- **Join points**: points in execution (method call, field access)
- **Pointcuts**: select join points
- **Advice**: code to run (before, after, around)
- **Weaving**: compile-time, load-time, or runtime
