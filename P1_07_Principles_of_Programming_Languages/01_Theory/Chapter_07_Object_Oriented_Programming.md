# Chapter 7: Object-Oriented Programming

## Core OOP Concepts

Object-oriented programming organizes software around **objects** — encapsulations of data and behavior.

### Four Pillars of OOP

| Pillar | Description | Benefit |
|---|---|---|
| **Abstraction** | Expose essential features, hide implementation details | Manage complexity |
| **Encapsulation** | Bundle data + methods; restrict direct access to internals | Protect invariants |
| **Inheritance** | Create new classes from existing ones, reusing structure and behavior | Code reuse, hierarchy |
| **Polymorphism** | Same interface, different implementations | Extensibility, flexibility |

---

## Encapsulation and Access Control

| Access Level | C++ | Java | Meaning |
|---|---|---|---|
| `private` | Class only | Class only | Most restrictive |
| `protected` | Class + derived classes | Class + derived + same package | Inheritance access |
| Default (no keyword) | — | Same package only | Package-private (Java) |
| `public` | Everyone | Everyone | Least restrictive |

```
┌──────────────────────────────────┐
│         Class Account            │
│  ┌────────── private ──────────┐ │
│  │  balance: double            │ │
│  │  accountNumber: string      │ │
│  └─────────────────────────────┘ │
│  ┌────────── public ───────────┐ │
│  │  deposit(amount)            │ │
│  │  withdraw(amount)           │ │
│  │  getBalance(): double       │ │
│  └─────────────────────────────┘ │
└──────────────────────────────────┘
```

---

## Inheritance

### Types of Inheritance

| Type | Description | Diagram | Supported In |
|---|---|---|---|
| **Single** | One parent class | A → B | All OOP languages |
| **Multiple** | Multiple parent classes | A, B → C | C++, Python |
| **Multilevel** | Chain of inheritance | A → B → C | All |
| **Hierarchical** | One parent, many children | A → B, C, D | All |
| **Hybrid** | Combination of above | — | C++, Python |

### The Diamond Problem (Multiple Inheritance)

```
        [A]
       /   \
     [B]   [C]
       \   /
        [D]
```

If both B and C inherit from A, D gets two copies of A's members. **Resolution:**

| Language | Solution |
|---|---|
| C++ | Virtual inheritance (`class B : virtual public A`) |
| Python | Method Resolution Order (MRO) using C3 linearization |
| Java | No multiple class inheritance; uses interfaces instead |
| C# | Same as Java — single class inheritance + interfaces |

### Method Overriding vs. Overloading

| Feature | Overriding | Overloading |
|---|---|---|
| Definition | Subclass provides new implementation for inherited method | Same name, different parameter lists in same class |
| Binding | Dynamic (runtime — virtual dispatch) | Static (compile time — based on parameter types) |
| Inheritance | Requires parent-child relationship | No inheritance required |
| Signature | Same name, same parameters | Same name, different parameters |
| Return type | Same (or covariant in Java) | Can differ |

---

## Polymorphism

### Types of Polymorphism

```
Polymorphism
├── Ad-hoc Polymorphism
│   ├── Overloading (same name, different signatures)
│   └── Coercion (implicit type conversion)
└── Universal Polymorphism
    ├── Subtype (inheritance-based — virtual methods)
    └── Parametric (generics/templates)
```

### Dynamic Dispatch (Virtual Methods)

```
class Shape {
    virtual void draw() { ... }  // C++
};
class Circle : public Shape {
    void draw() override { ... }
};
class Square : public Shape {
    void draw() override { ... }
};

Shape* s = new Circle();
s->draw();  // Calls Circle::draw() at RUNTIME (dynamic dispatch)
```

### Virtual Method Table (vtable)

```
Circle object:        vtable for Circle:
┌──────────────┐     ┌──────────────────┐
│ vptr ────────────→  │ draw → Circle::draw │
├──────────────┤     ├──────────────────┤
│ radius       │     │ area → Circle::area │
└──────────────┘     └──────────────────┘

Square object:        vtable for Square:
┌──────────────┐     ┌──────────────────┐
│ vptr ────────────→  │ draw → Square::draw │
├──────────────┤     ├──────────────────┤
│ side         │     │ area → Square::area │
└──────────────┘     └──────────────────┘
```

Each class has one vtable shared by all instances. Each object has a hidden `vptr` pointing to its class's vtable. Method call goes through vtable → enables runtime polymorphism.

---

## Abstract Classes and Interfaces

| Feature | Abstract Class | Interface (Java) |
|---|---|---|
| Instantiable | No | No |
| Can have concrete methods | Yes | Yes (Java 8+ default methods) |
| Can have fields | Yes | Only constants (`static final`) |
| Can have constructors | Yes | No |
| Multiple inheritance | No (Java), Yes (C++) | Yes (implement multiple interfaces) |
| Purpose | Partial implementation + contract | Pure contract (capability) |

---

## Generics (Parametric Polymorphism)

| Language | Syntax | Implementation |
|---|---|---|
| Java | `List<T>` | Type erasure (generic info removed at runtime) |
| C++ | `template<typename T>` | Code generation (separate code per type instantiation) |
| C# | `List<T>` | Reification (generic info retained at runtime) |
| Rust | `Vec<T>` | Monomorphization (like C++) |

```java
// Java generic
public class Stack<T> {
    private T[] elements;
    public void push(T item) { ... }
    public T pop() { ... }
}
Stack<Integer> intStack = new Stack<>();
Stack<String>  strStack = new Stack<>();
```

---

## OOP in C++ vs. Java

| Feature | C++ | Java |
|---|---|---|
| Memory management | Manual (`new`/`delete`) + smart pointers | Garbage collected |
| Multiple inheritance | Classes | Interfaces only |
| Virtual by default | No (must say `virtual`) | Yes (all methods virtual) |
| Operator overloading | Yes | No |
| Generics | Templates (compile-time) | Generics (type erasure) |
| Pointers | Yes (raw and smart) | References only (no pointer arithmetic) |
| Compilation | Native code | Bytecode (JVM) |
| Header files | Yes (`.h` + `.cpp`) | No (single `.java` file) |
| Destructor | Yes (deterministic) | `finalize()` (deprecated; not deterministic) |
| Friend functions | Yes | No |

---

## SOLID Principles

| Principle | Name | Description |
|---|---|---|
| **S** | Single Responsibility | A class should have only one reason to change |
| **O** | Open/Closed | Open for extension, closed for modification |
| **L** | Liskov Substitution | Subtype objects should be substitutable for base type objects |
| **I** | Interface Segregation | Prefer many specific interfaces over one general-purpose interface |
| **D** | Dependency Inversion | Depend on abstractions, not on concretions |
