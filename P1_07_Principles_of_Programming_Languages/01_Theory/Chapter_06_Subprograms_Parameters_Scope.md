# Chapter 6: Subprograms, Parameters, and Scope

## Subprogram Fundamentals

A **subprogram** (function/procedure) is a named block of code that can be invoked (called) from other parts of the program. It provides abstraction, reuse, and modularity.

### Design Issues

| Issue | Options |
|---|---|
| Are local variables static or stack-dynamic? | Static (C `static`) vs. stack-dynamic (default in most languages) |
| Can subprograms be nested? | Yes (Pascal, Ada, Python) vs. No (C) |
| Can subprograms be passed as parameters? | Yes (functional languages, C function pointers, Java lambdas) |
| Can subprograms be returned from functions? | Yes (closures in Python, JavaScript, Haskell) |
| Are subprograms overloaded? | Yes (Java, C++ — multiple definitions with different signatures) |
| Are subprograms generic? | Yes (C++ templates, Java generics) |
| Is operator overloading allowed? | Yes (C++, Python `__add__`) vs. No (Java) |

### Functions vs. Procedures

| Aspect | Function | Procedure |
|---|---|---|
| Returns a value | Yes | No (or returns void) |
| Used in expressions | Yes (`y = f(x) + 1`) | No — standalone statement |
| Side effects | Should not have (ideally) | May have |

---

## Parameter Passing Mechanisms

### Comparison of Mechanisms

| Mechanism | Direction | Formal Parameter | Actual Parameter | Languages |
|---|---|---|---|---|
| **Pass by value** | In | Copy of actual | Any expression | C, Java (primitives) |
| **Pass by result** | Out | No initial value; copied back on return | Must be a variable | Ada (`out`) |
| **Pass by value-result** | In-Out | Copy in; copy back on return | Must be a variable | Ada (`in out`), Fortran |
| **Pass by reference** | In-Out | Alias (pointer to actual) | Must be a variable | C++ (`&`), Fortran, Pascal `var` |
| **Pass by name** | Delayed evaluation | Textual substitution | Any expression | ALGOL 60 (historical) |

### How Each Mechanism Works

```
Pass by VALUE:               Pass by REFERENCE:
┌────────┐  copy  ┌────────┐  ┌────────┐  alias  ┌────────┐
│Actual: 5│ ───→  │Formal: 5│  │Actual: 5│ ◄─────  │Formal  │
└────────┘        └────────┘  └────────┘          └────────┘
Changes to formal     Changes to formal are
do NOT affect actual  IMMEDIATELY visible in actual

Pass by VALUE-RESULT:
┌────────┐  copy in  ┌────────┐  copy out  ┌────────┐
│Actual: 5│ ───────→ │Formal: 5│ ────────→ │Actual: 8│
└────────┘           └─→ 8 ──┘            └────────┘
Copy on call; copy back on return
```

### Pass by Value-Result vs. Reference: Difference

```
int a = 5;
void f(int x) {   // x is the formal parameter
    x = x + 1;
    a = a * 2;     // modifies global a
    x = x + 1;
}
f(a);

Value-result: x starts as 5 → x=6 → a becomes 10 → x=7 → copy back: a=7
Reference:    x IS a → x=6 (a=6) → a=12 → x=13 (a=13) → a=13
```

---

## Semantics of Call and Return

### Call Sequence

```
1. Evaluate actual parameters (left-to-right in Java, unspecified in C)
2. Allocate activation record on stack
3. Copy/bind parameters to formal parameters
4. Save caller's return address and registers
5. Transfer control to callee (jump to function entry)
```

### Return Sequence

```
1. Copy back value-result parameters (if applicable)
2. Compute return value (if function)
3. Restore caller's registers
4. Deallocate activation record
5. Transfer control back to caller (jump to return address)
```

---

## Implementing Subprograms

### Activation Records (Stack Frames)

Each function invocation creates an activation record on the runtime stack:

```
┌───────────────────────────┐  ← Stack top
│  Local variables          │
├───────────────────────────┤
│  Saved registers          │
├───────────────────────────┤
│  Dynamic link (to caller) │
├───────────────────────────┤
│  Static link (to lexical  │
│  parent — for nested fns) │
├───────────────────────────┤
│  Return address           │
├───────────────────────────┤
│  Parameters               │
└───────────────────────────┘  ← Frame pointer
```

### Stack-Dynamic Local Variables

Local variables are allocated in the activation record. Created when function is called; destroyed when it returns. This enables **recursion** — each call gets its own set of locals.

```
Call chain: main() → f(3) → f(2) → f(1)

Stack:
┌──────────────┐
│ f(1): n=1    │  ← top
├──────────────┤
│ f(2): n=2    │
├──────────────┤
│ f(3): n=3    │
├──────────────┤
│ main()       │  ← bottom
└──────────────┘
```

---

## Nested Subprograms and Static Chains

Languages with nested functions (Pascal, Ada, Python) need a way to access variables of enclosing scopes.

### Static Chain

Each activation record contains a **static link** pointing to the activation record of its lexical parent.

```
procedure Main is
    x : Integer := 1;
    procedure A is
        y : Integer := 2;
        procedure B is
            z : Integer := 3;
            -- B can access z (local), y (A's scope), x (Main's scope)
        begin ... end B;
    begin ... end A;
begin ... end Main;

Stack with static links:
┌────────────────────┐
│ B: z=3             │
│ static link ──────────→ A's AR
│ dynamic link ─────────→ A's AR
├────────────────────┤
│ A: y=2             │
│ static link ──────────→ Main's AR
│ dynamic link ─────────→ Main's AR
├────────────────────┤
│ Main: x=1          │
└────────────────────┘
```

To access a variable at static depth $d$ levels up, follow the static chain $d$ times.

### Display (Alternative to Static Chain)

An array of pointers to the activation records at each nesting depth. Access is $O(1)$ instead of $O(d)$ for static chains, but updating the display on calls/returns has constant overhead.

---

## Dynamic Scoping Implementation

With dynamic scoping, variable lookup follows the **dynamic link** (call chain) rather than the static link.

| Method | Description |
|---|---|
| **Deep access** | Search the call stack from top to bottom for the variable | Simple but slow — $O(n)$ per access |
| **Shallow access** | Each variable name has a stack of bindings; push on entry, pop on exit | Fast access — $O(1)$ per access |

---

## Closures

A **closure** is a function bundled with its referencing environment (the variables from enclosing scopes that it accesses).

```python
def make_counter():
    count = 0                    # free variable
    def increment():
        nonlocal count
        count += 1
        return count
    return increment             # closure: increment + count

c = make_counter()
c()  # → 1
c()  # → 2
c()  # → 3   (count persists in the closure)
```

Closures require heap allocation of the captured variables (they outlive the creating function's activation record).

---

## Coroutines

A coroutine is a subprogram that can **suspend** its execution and later **resume** from where it left off.

```
Coroutine A:         Coroutine B:
  A1                   B1
  A2                   B2
  yield ──────→        B3
                       yield ──────→
  A3 (resumes)         
  yield ──────→
                       B4 (resumes)
```

Unlike threads, coroutines use **cooperative** multitasking — they explicitly yield control.

| Feature | Subroutine | Coroutine | Thread |
|---|---|---|---|
| Suspend/resume | No (runs to completion) | Yes (yield) | Yes (preemptive) |
| State retention | Lost on return | Preserved across yields | Preserved |
| Scheduling | Caller-callee | Cooperative | OS scheduler |
| Concurrency | None | Simulated | Real |
