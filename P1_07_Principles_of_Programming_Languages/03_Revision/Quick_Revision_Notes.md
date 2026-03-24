# Quick Revision Notes: Principles of Programming Languages

## 1. Introduction & Programming Paradigms

### Why Study Programming Languages?
1. **Better problem-solving:** Choose right language for task
2. **Increased expressiveness:** Know different ways to express solutions
3. **Improved background:** Understand language features
4. **Language evaluation:** Compare and select languages
5. **Design insights:** Appreciate design trade-offs

### Language Domains
| Domain | Requirements | Examples |
|--------|--------------|----------|
| **Scientific** | Fast arithmetic, arrays | Fortran, MATLAB |
| **Business** | Reports, decimal arithmetic, files | COBOL, SQL |
| **AI** | Symbol manipulation, pattern matching | Lisp, Prolog |
| **Systems** | Low-level access, efficiency | C, Rust |
| **Web** | Markup, scripting, asynchronous | HTML, JavaScript, PHP |

### Programming Paradigms
| Paradigm | Key Concept | Control Flow | Examples |
|----------|-------------|--------------|----------|
| **Imperative** | Sequence of commands, state change | Explicit (statements) | C, Pascal, Python |
| **Object-Oriented** | Objects with data + methods | Message passing | Java, C++, Smalltalk |
| **Functional** | Functions as first-class, immutable data | Function application | Haskell, Lisp, ML |
| **Logic** | Facts + rules, declarative queries | Inference engine | Prolog, Datalog |
| **Concurrent** | Parallel execution, synchronization | Concurrent processes | Erlang, Go |

### Language Evaluation Criteria
- **Readability:** Easy to read and understand
- **Writability:** Easy to write programs
- **Reliability:** Behaves consistently, type checking
- **Cost:** Training, writing, compiling, executing, maintaining
- **Portability:** Runs on different platforms
- **Generality:** Wide range of applications
- **Well-definedness:** Complete, precise specification

---

## 2. Syntax, Semantics & Grammars

### Syntax vs Semantics
- **Syntax:** Form/structure (grammatical rules)
- **Semantics:** Meaning (what it does)
- **Example:** `x = y + z`
  - Syntax: Variable = Variable + Variable
  - Semantics: Add values of y and z, store in x

### BNF (Backus-Naur Form)
```
<program> ::= <stmt_list>
<stmt_list> ::= <stmt> | <stmt> ; <stmt_list>
<stmt> ::= <assign> | <if> | <while>
<assign> ::= <id> = <expr>
<expr> ::= <term> | <expr> + <term>
<term> ::= <factor> | <term> * <factor>
<factor> ::= <id> | <number> | ( <expr> )
```

### Parse Trees & Derivations
- **Parse Tree:** Graphical representation of derivation
- **Leftmost Derivation:** Expand leftmost non-terminal first
- **Rightmost Derivation:** Expand rightmost non-terminal first

### Ambiguity
**Problem:** Multiple parse trees for same sentence
```
E ::= E + E | E * E | id
Sentence: id + id * id

Tree 1: (id + id) * id  [WRONG: + has higher precedence]
Tree 2: id + (id * id)  [CORRECT: * has higher precedence]
```

**Solutions:**
1. **Rewrite grammar** (operator precedence, associativity)
2. **Disambiguation rules** (precedence declarations)

---

## 3. Names, Binding & Type Systems

### Names (Identifiers)
- **Design issues:** Case sensitivity, length limit, special characters
- **Reserved words:** Cannot be used as identifiers (keywords)
- **Naming conventions:** camelCase, snake_case, PascalCase

### Variables
**Attributes:**
- **Name:** Identifier
- **Address (L-value):** Memory location
- **Value (R-value):** Contents of memory location
- **Type:** Set of values and operations
- **Lifetime:** Time variable exists in memory
- **Scope:** Region where variable visible

### Binding
**Definition:** Association between entity and attribute

**Binding Time:**
| Time | Example |
|------|---------|
| **Language design** | Operator symbols (+, -, *) |
| **Language implementation** | int range: -2^31 to 2^31-1 |
| **Compile time** | Type of variable (static typing) |
| **Link time** | Address of external library function |
| **Load time** | C static variable address |
| **Runtime** | Variable value, dynamic type (Python) |

### Type Checking
- **Static Typing:** Type checked at compile time (C, Java)
  - **Pros:** Catch errors early, faster execution
  - **Cons:** Less flexible, more verbose
- **Dynamic Typing:** Type checked at runtime (Python, JavaScript)
  - **Pros:** Flexible, concise code
  - **Cons:** Runtime errors, slower
- **Strong Typing:** Type errors always detected (Java, Haskell)
- **Weak Typing:** Some type errors undetected (C, JavaScript)

### Type Compatibility
- **Name Equivalence:** Same type name (Pascal)
- **Structural Equivalence:** Same structure (C, ML)

### Scope
- **Static (Lexical) Scope:** Determined by program text
  - Search: Local → Enclosing blocks → Global
- **Dynamic Scope:** Determined by call sequence (rare)
  - Search: Local → Caller → Caller's caller → ...

### Lifetime
```
Static   ──────────────────────────  (entire program)
Stack    ────────╮         ╭─────   (function call)
Heap     ──╮            ╭──────────  (explicit alloc/dealloc)
```

### Garbage Collection
- **Reference Counting:** Count references, free when 0
  - **Problem:** Circular references
- **Mark-and-Sweep:** Mark reachable, sweep unmarked
- **Copying GC:** Copy live objects to new space
- **Generational GC:** Separate young/old objects

---

## 4. Data Types

### Primitive Types
| Type | Values | Operations | Size (typical) |
|------|--------|------------|----------------|
| **Integer** | ..., -2, -1, 0, 1, 2, ... | +, -, *, /, % | 4 bytes |
| **Float** | Approximation of reals | +, -, *, / | 4/8 bytes |
| **Boolean** | true, false | &&, \|\|, ! | 1 byte |
| **Character** | 'a', 'b', ..., '0', '1', ... | Comparison | 1 byte (ASCII), 2/4 (Unicode) |

### Strings
- **Design issues:** Primitive or array? Mutable or immutable?
- **Java:** Immutable (String), mutable (StringBuilder)
- **Python:** Immutable
- **C:** Array of char, null-terminated

**Operations:** Concatenation, substring, length, comparison

### Arrays
- **Fixed-size:** Compile-time allocation (C static arrays)
- **Dynamic:** Runtime allocation (C malloc, Java new)

**Multi-dimensional:**
- **Row-major:** C, Java (last index varies fastest)
- **Column-major:** Fortran (first index varies fastest)

**Array slicing:** Python `a[start:end:step]`

### Associative Arrays (Dictionaries/Maps)
- **Key-value pairs:** Unordered collection
- **Languages:** Python dict, Perl hash, Java HashMap
- **Example:** `ages = {"Alice": 30, "Bob": 25}`

### Records (Structs)
```c
struct Point {
    int x;
    int y;
};
```
- **Access:** Dot notation `point.x`

### Pointers & References
- **Pointer:** Variable that holds memory address
  - **C:** `int *ptr = &x;` (explicit, dangerous)
- **Reference:** Alias for another variable
  - **C++:** `int &ref = x;` (safer than pointer)
  - **Java:** All objects accessed via references

**Dangling pointer:** Points to deallocated memory
**Memory leak:** Allocated memory never deallocated

---

## 5. Expressions, Statements & Control Structures

### Expressions
**Operators:** Arithmetic, relational, logical, bitwise
**Evaluation order:**
1. **Precedence:** `*` before `+`
2. **Associativity:** `a - b - c` = `(a - b) - c` (left-to-right)
3. **Parentheses:** Override default order

**Short-circuit evaluation:**
```
a && b: If a false, don't evaluate b
a || b: If a true, don't evaluate b
```
**Use:** Avoid errors: `ptr != NULL && ptr->value > 0`

### Assignment
- **Simple:** `x = expr`
- **Compound:** `x += expr` ≡ `x = x + expr`
- **Multiple:** `a = b = c = 0` (right-to-left)

### Control Structures

#### Selection
```
if (condition)
    statement
else if (condition2)
    statement2
else
    statement3
```

**Switch/Case:**
```
switch (expr) {
    case value1: ...; break;
    case value2: ...; break;
    default: ...;
}
```

#### Iteration

| Loop | Test | Use When |
|------|------|----------|
| **while** | Pre-test | May not execute at all |
| **do-while** | Post-test | Execute at least once |
| **for** | Counter-controlled | Known iterations |
| **for-each** | Collection traversal | Iterate all elements |

```c
while (condition) { ... }
do { ... } while (condition);
for (init; condition; update) { ... }
for (item : collection) { ... }  // Java, C++
```

**Unconditional branching:**
- **goto:** Jump to label (avoid!)
- **break:** Exit loop/switch
- **continue:** Skip to next iteration
- **return:** Exit function

### Guarded Commands (Dijkstra)
```
if B1 -> S1
[] B2 -> S2
[] B3 -> S3
fi
```
- Non-deterministic choice if multiple guards true
- Error if all guards false

---

## 6. Subprograms & Parameter Passing

### Subprogram Components
- **Header:** Name, parameters, return type
- **Body:** Declarations + statements
- **Call:** Invocation with arguments

### Parameter Passing Mechanisms

| Mechanism | Direction | Implementation | Use |
|-----------|-----------|----------------|-----|
| **Call-by-Value** | In | Copy value | Default (C, Java for primitives) |
| **Call-by-Reference** | In/Out | Pass address | Modify caller's variable (C++ &) |
| **Call-by-Value-Result** | In/Out | Copy in/out | Concurrent programs (Ada) |
| **Call-by-Name** | In | Substitute expression | Lazy evaluation (Algol 60) |

**Example:**
```cpp
void swap(int &a, int &b) {  // Call-by-reference
    int temp = a; a = b; b = temp;
}
```

### Positional vs Named Parameters
```python
# Positional
func(10, 20, 30)

# Named (keyword arguments)
func(x=10, y=20, z=30)
func(x=10, z=30, y=20)  # Order doesn't matter
```

### Default Parameters
```cpp
void display(string msg, int count = 1) {
    for (int i = 0; i < count; i++) cout << msg;
}
display("Hi");          // count = 1
display("Hi", 3);       // count = 3
```

### Variable Number of Parameters
```c
int sum(int count, ...) {
    va_list args;
    va_start(args, count);
    int total = 0;
    for (int i = 0; i < count; i++)
        total += va_arg(args, int);
    va_end(args);
    return total;
}
```

### Overloading
**Same name, different signatures** (parameter types)
```java
int add(int a, int b) { return a + b; }
double add(double a, double b) { return a + b; }
```

### First-Class Functions
**Functions as values:** Can be assigned, passed, returned
```python
def apply(func, x):
    return func(x)

square = lambda x: x * x
apply(square, 5)  # Returns 25
```

### Closures
**Function + captured environment**
```javascript
function makeCounter() {
    let count = 0;
    return function() {
        return ++count;
    };
}
const counter = makeCounter();
counter();  // 1
counter();  // 2
```

---

## 7. Object-Oriented Programming

### OOP Principles
1. **Encapsulation:** Bundle data + methods, hide internals
2. **Abstraction:** Show only essential features
3. **Inheritance:** Derive new class from existing
4. **Polymorphism:** Same interface, different implementations

### Classes & Objects
```java
class Person {
    private String name;  // Data
    private int age;
    
    public Person(String name, int age) {  // Constructor
        this.name = name;
        this.age = age;
    }
    
    public void greet() {  // Method
        System.out.println("Hello, I'm " + name);
    }
}

Person p = new Person("Alice", 30);  // Object
```

### Inheritance
```java
class Student extends Person {
    private String studentId;
    
    public Student(String name, int age, String id) {
        super(name, age);  // Call parent constructor
        this.studentId = id;
    }
}
```

**Types:**
- **Single:** Class extends one parent (Java)
- **Multiple:** Class extends multiple parents (C++, Python)
  - **Diamond problem:** Ambiguity if same method in multiple parents

### Polymorphism

#### Static (Compile-time) Polymorphism
- **Overloading:** Same name, different signatures

#### Dynamic (Runtime) Polymorphism
- **Overriding:** Subclass redefines parent method
- **Virtual functions:** Late binding (C++ virtual, Java default)

```java
class Animal { void sound() { System.out.println("..."); } }
class Dog extends Animal { void sound() { System.out.println("Bark"); } }
Animal a = new Dog();
a.sound();  // "Bark" (dynamic dispatch)
```

### Abstraction
- **Abstract class:** Cannot instantiate, may have abstract methods
- **Interface:** Pure abstract (Java), contract for classes

---

## 8. Functional Programming

### Key Concepts
1. **Pure functions:** No side effects, same input → same output
2. **Immutable data:** Cannot change after creation
3. **First-class functions:** Functions as values
4. **Higher-order functions:** Take/return functions
5. **Recursion:** Primary control structure

### Lambda Expressions
```python
# Named function
def square(x):
    return x * x

# Lambda (anonymous)
lambda x: x * x
```

### Higher-Order Functions
```python
# map: Apply function to each element
map(lambda x: x*2, [1, 2, 3])  # [2, 4, 6]

# filter: Keep elements satisfying predicate
filter(lambda x: x > 0, [-1, 0, 1, 2])  # [1, 2]

# reduce: Combine elements
reduce(lambda acc, x: acc + x, [1, 2, 3, 4])  # 10
```

### Immutability
```haskell
-- Haskell: All data immutable
x = 10
x = 20  -- Error: Cannot reassign

-- "Modify" by creating new value
list = [1, 2, 3]
newList = 0 : list  -- [0, 1, 2, 3] (prepend, original unchanged)
```

### Recursion vs Iteration
```python
# Factorial: Recursive
def fact(n):
    return 1 if n == 0 else n * fact(n-1)

# Factorial: Iterative
def fact_iter(n):
    result = 1
    for i in range(1, n+1):
        result *= i
    return result
```

**Tail recursion:** Recursive call is last operation (can be optimized to iteration)

---

## 9. Logic & Concurrent Programming

### Logic Programming (Prolog)
**Declarative:** Specify what, not how

**Components:**
1. **Facts:** `parent(tom, bob).`
2. **Rules:** `ancestor(X, Y) :- parent(X, Y).`
3. **Queries:** `?- ancestor(tom, bob).`

**Inference:** Backward chaining (start from goal, find facts)

**Example:**
```prolog
% Facts
male(john).
male(bob).
parent(john, bob).

% Rules
father(X, Y) :- parent(X, Y), male(X).

% Query
?- father(john, bob).  % Yes
```

### Concurrent Programming
**Concurrency:** Multiple tasks in progress (may not be simultaneous)
**Parallelism:** Multiple tasks executing simultaneously (requires multiple cores)

### Synchronization
- **Race condition:** Multiple threads access shared data, outcome depends on timing
- **Critical section:** Code accessing shared resource
- **Mutual exclusion:** Only one thread in critical section

### Synchronization Mechanisms
| Mechanism | Description | Example |
|-----------|-------------|---------|
| **Semaphore** | Counter, wait/signal operations | Binary (mutex), Counting |
| **Monitor** | Encapsulated shared data + procedures | Java synchronized |
| **Lock** | Explicit acquire/release | Java Lock, C++ mutex |
| **Message Passing** | No shared memory, send/receive messages | Erlang, Go channels |

### Deadlock
**Four conditions (must all hold):**
1. Mutual exclusion
2. Hold and wait
3. No preemption
4. Circular wait

**Prevention:** Eliminate one condition (e.g., request all resources at once)

---

## Quick Reference Tables

### Paradigm Comparison
| Feature | Imperative | OOP | Functional | Logic |
|---------|------------|-----|------------|-------|
| **State** | Mutable | Mutable (objects) | Immutable | Declarative |
| **Control** | Explicit (loops) | Methods | Recursion | Inference |
| **Abstraction** | Procedures | Objects | Functions | Relations |
| **Example** | C | Java | Haskell | Prolog |

### Parameter Passing Summary
| Mechanism | Modify Original? | Efficiency | Use |
|-----------|------------------|------------|-----|
| **Value** | No | Copy overhead | Small data |
| **Reference** | Yes | Efficient | Large data, modification |
| **Value-Result** | Yes (after call) | Copy overhead | Concurrent |
| **Name** | Complex | Inefficient | Lazy evaluation |

### Type System Characteristics
| Language | Static/Dynamic | Strong/Weak |
|----------|----------------|-------------|
| **C** | Static | Weak |
| **Java** | Static | Strong |
| **Python** | Dynamic | Strong |
| **JavaScript** | Dynamic | Weak |
| **Haskell** | Static | Strong |

---

## Exam Tips
- ✅ **Paradigms:** Know key features and representative languages
- ✅ **BNF:** Read and write grammar rules, identify ambiguity
- ✅ **Scope:** Distinguish static vs dynamic scope with call chain examples
- ✅ **Binding time:** Identify when each attribute is bound
- ✅ **Type systems:** Static vs dynamic, strong vs weak (know examples)
- ✅ **Parameter passing:** Call-by-value vs call-by-reference (draw diagrams)
- ✅ **OOP:** Four principles (encapsulation, abstraction, inheritance, polymorphism)
- ✅ **Functional:** Pure functions, immutability, higher-order functions
- ✅ **Recursion:** Write both recursive and iterative versions
- ✅ **Concurrency:** Race conditions, deadlock conditions

--- **Key Takeaway:** PL = **Paradigms + Syntax/Semantics + Types + Abstraction + Control**
- Understand trade-offs between different language designs
- Each paradigm solves problems differently
- Type systems catch errors at different times
- Scope and lifetime determine variable accessibility
- Functions/procedures are fundamental abstraction mechanisms
