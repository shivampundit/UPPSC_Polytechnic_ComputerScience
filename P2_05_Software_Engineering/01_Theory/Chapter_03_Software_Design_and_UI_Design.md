# Chapter 3: Software Design and User Interface Design

## Software Design Fundamentals

Software design transforms the requirements specification into a blueprint for construction. It operates at multiple levels of abstraction:

```
Architectural Design  →  High-Level Design  →  Detailed Design  →  Implementation
(system structure)      (module interfaces)    (algorithms, data)   (code)
```

### Design Principles

| Principle | Description |
|---|---|
| **Abstraction** | Focus on essential aspects, suppress details. Procedural abstraction (function), data abstraction (ADT), control abstraction (event loop) |
| **Modularity** | Divide system into discrete, manageable modules |
| **Information hiding** | Each module hides its internal design decisions (Parnas, 1972) |
| **Separation of concerns** | Each module addresses a separate concern |
| **Coupling** | Degree of interdependence between modules — minimize it |
| **Cohesion** | Degree to which elements within a module belong together — maximize it |
| **Refinement** | Stepwise elaboration of detail (Wirth's top-down approach) |
| **Refactoring** | Restructure without changing external behavior |

---

## Coupling and Cohesion

### Coupling Spectrum (Best to Worst)

| Type | Description | Example |
|---|---|---|
| **Data coupling** | Modules share data through parameters | `calculateTax(income)` |
| **Stamp coupling** | Modules share a composite data structure | Passing an entire record when only one field is needed |
| **Control coupling** | One module passes a control flag to another | `print(data, formatFlag)` |
| **External coupling** | Modules share externally imposed protocol | Two modules both depend on a specific file format |
| **Common coupling** | Modules share global data | Multiple modules read/write a global variable |
| **Content coupling** | One module directly modifies another's internals | Module A changes Module B's local variable |

```
Data ──→ Stamp ──→ Control ──→ External ──→ Common ──→ Content
(BEST)                                                  (WORST)
Low coupling ─────────────────────────────→ High coupling
```

### Cohesion Spectrum (Best to Worst)

| Type | Description | Example |
|---|---|---|
| **Functional** | All elements contribute to a single well-defined task | `computeSquareRoot()` |
| **Sequential** | Output of one element is input to the next | Read → validate → process |
| **Communicational** | Elements operate on the same data set | Functions that all access the same record |
| **Procedural** | Elements are related by order of execution | Login procedure steps |
| **Temporal** | Elements are related by timing | Initialization module |
| **Logical** | Elements perform similar operations selected by input | Generic I/O module handling all device types |
| **Coincidental** | Elements have no meaningful relationship | Utility grab-bag module |

```
Functional ──→ Sequential ──→ Communicational ──→ Procedural ──→ Temporal ──→ Logical ──→ Coincidental
(BEST)                                                                                    (WORST)
High cohesion ────────────────────────────────────────────────────→ Low cohesion
```

---

## Architectural Design

### Common Architectural Styles

| Style | Structure | Best For |
|---|---|---|
| **Layered** | Hierarchical layers, each using services of layer below | OS, network protocols |
| **Client-Server** | Server provides services; clients request them | Web apps, databases |
| **Pipe-and-Filter** | Data flows through sequence of processing elements | Compilers, Unix commands |
| **Repository** | Central data store accessed by multiple subsystems | IDEs, database systems |
| **Event-Driven** | Components communicate through events/messages | GUIs, real-time systems |
| **Microservices** | Independent, small services communicating via APIs | Large-scale web applications |
| **MVC** | Model-View-Controller separation | Interactive applications |

### Layered Architecture Example

```
┌─────────────────────────────────────┐
│         Presentation Layer          │  ← User interface
├─────────────────────────────────────┤
│         Application Layer           │  ← Business logic
├─────────────────────────────────────┤
│          Domain Layer               │  ← Domain rules, entities
├─────────────────────────────────────┤
│        Infrastructure Layer         │  ← Database, external APIs
└─────────────────────────────────────┘
```

### Pipe-and-Filter Architecture

```
Input → [Filter A] → pipe → [Filter B] → pipe → [Filter C] → Output

Example (compiler):
Source → [Lexer] → tokens → [Parser] → AST → [Code Gen] → machine code
```

---

## Detailed Design: Structure Charts

A structure chart shows the hierarchical organization of modules and data/control flow between them.

```
                    Main
                   / | \
                  /  |  \
               Get  Process  Display
              Input  Data    Results
              / \      |
           Read  Validate  Calculate
           File  Input     Average
```

**Symbols:** Rectangle = module, Arrow = call, Circle on arrow = data, Filled circle = control flag.

**Fan-in:** Number of modules that call a given module (high fan-in = good reuse).
**Fan-out:** Number of modules called by a given module (high fan-out suggests the module is doing too much).

---

## Design Patterns

Reusable solutions to common design problems (Gang of Four, 1994).

### Creational Patterns

| Pattern | Intent | Example |
|---|---|---|
| Singleton | Ensure only one instance | Database connection pool |
| Factory Method | Defer instantiation to subclasses | Document creator for different formats |
| Abstract Factory | Create families of related objects | Cross-platform UI toolkit |
| Builder | Construct complex objects step-by-step | SQL query builder |
| Prototype | Clone existing objects | Copying configured objects |

### Structural Patterns

| Pattern | Intent | Example |
|---|---|---|
| Adapter | Make incompatible interfaces compatible | Legacy system wrapper |
| Facade | Simplified interface to a complex subsystem | API gateway |
| Decorator | Add responsibilities dynamically | Stream buffering layers |
| Proxy | Control access to an object | Remote proxy, lazy loading |
| Composite | Tree structure for part-whole hierarchies | File system (files and folders) |

### Behavioral Patterns

| Pattern | Intent | Example |
|---|---|---|
| Observer | One-to-many notification | Event listeners, MVC |
| Strategy | Interchangeable algorithms | Sorting algorithm selection |
| Command | Encapsulate a request as an object | Undo/redo system |
| Iterator | Sequential access without exposing internals | Collection traversal |
| State | Change behavior based on internal state | TCP connection states |

---

## User Interface Design

### UI Design Principles (Shneiderman's Eight Golden Rules)

| Rule | Description |
|---|---|
| 1. Strive for consistency | Similar actions should have similar sequences |
| 2. Cater to universal usability | Accommodate novices and experts (shortcuts, progressive disclosure) |
| 3. Offer informative feedback | Every action should produce visible system response |
| 4. Design dialogues to yield closure | Sequences of actions should have clear beginning, middle, end |
| 5. Prevent errors | Design to minimize user errors; allow easy recovery |
| 6. Permit easy reversal of actions | Users should be able to undo operations |
| 7. Keep users in control | Users initiate actions, not the system |
| 8. Reduce short-term memory load | Don't require users to remember information across screens |

### Nielsen's Usability Heuristics

1. Visibility of system status
2. Match between system and real world
3. User control and freedom
4. Consistency and standards
5. Error prevention
6. Recognition rather than recall
7. Flexibility and efficiency of use
8. Aesthetic and minimalist design
9. Help users recognize, diagnose, and recover from errors
10. Help and documentation

### Interface Types

| Type | Characteristics | Suited For |
|---|---|---|
| Command-line (CLI) | Text commands, powerful, steep learning curve | Expert users, scripting, servers |
| Menu-based | Hierarchical menus, guided navigation | Users with limited training |
| Form-based | Data entry fields with validation | Data-intensive applications |
| Direct manipulation (GUI) | Visual objects, drag-and-drop | General-purpose applications |
| Natural language | Voice/text in natural language | Accessibility, smart assistants |
| Gesture-based | Touch, motion | Mobile, AR/VR |

### UI Design Process

```
User Analysis → Task Analysis → UI Prototype → Evaluation → Refinement
                                      ↑                          │
                                      └──────────────────────────┘
                                          (iterate until usable)
```

### Accessibility (WCAG Principles — POUR)

| Principle | Meaning |
|---|---|
| **Perceivable** | Content available to all senses (alt text, captions) |
| **Operable** | All functions accessible via keyboard, sufficient time |
| **Understandable** | Readable text, predictable behavior, error assistance |
| **Robust** | Compatible with current and future assistive technologies |

---

## Design Documentation

A Software Design Document (SDD) typically follows IEEE 1016 structure:

1. Introduction (purpose, scope)
2. Design considerations (assumptions, constraints, goals)
3. Architectural design (component diagram, deployment diagram)
4. Detailed design (class diagrams, sequence diagrams, state diagrams)
5. Interface design (UI mockups, API specifications)
6. Data design (database schema, data dictionary)
