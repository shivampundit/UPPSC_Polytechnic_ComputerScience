# Chapter 9: Logic Programming and Concurrency

## Logic Programming

Logic programming is based on formal logic. Programs consist of **facts** and **rules**; computation is performed by logical inference (proving queries).

### Prolog Fundamentals

| Component | Description | Example |
|---|---|---|
| **Fact** | Unconditional assertion | `parent(tom, bob).` |
| **Rule** | Conditional assertion | `grandparent(X, Z) :- parent(X, Y), parent(Y, Z).` |
| **Query** | Question to the system | `?- grandparent(tom, ann).` |
| **Variable** | Starts with uppercase | `X`, `Y`, `Person` |
| **Atom** | Lowercase identifier or quoted string | `tom`, `'New York'` |
| **Term** | Atom, number, variable, or compound | `parent(tom, bob)` |

### Prolog Knowledge Base Example

```prolog
% Facts
parent(tom, bob).
parent(tom, liz).
parent(bob, ann).
parent(bob, pat).
female(liz).
female(ann).
male(tom).
male(bob).
male(pat).

% Rules
father(X, Y) :- parent(X, Y), male(X).
mother(X, Y) :- parent(X, Y), female(X).
grandparent(X, Z) :- parent(X, Y), parent(Y, Z).
sibling(X, Y) :- parent(Z, X), parent(Z, Y), X \= Y.
```

---

## Unification and Resolution

### Unification

**Unification** finds substitutions that make two terms identical.

| Term 1 | Term 2 | Unifier | Result |
|---|---|---|---|
| `X` | `tom` | `{X/tom}` | Success |
| `f(X, b)` | `f(a, Y)` | `{X/a, Y/b}` | Success |
| `f(X, X)` | `f(a, b)` | — | **Fail** (X can't be both a and b) |
| `f(X)` | `g(X)` | — | **Fail** (different functors) |

### Resolution (SLD)

Prolog uses **SLD resolution** (Selective Linear Definite clause):

```
Query: ?- grandparent(tom, ann).

1. Match: grandparent(X, Z) :- parent(X, Y), parent(Y, Z).
   Unify: {X/tom, Z/ann}
   New goals: parent(tom, Y), parent(Y, ann)

2. Match: parent(tom, bob). → {Y/bob}
   Remaining: parent(bob, ann)

3. Match: parent(bob, ann). → Success!
   Answer: Yes
```

### Backtracking

When a path fails, Prolog automatically **backtracks** to the last choice point and tries the next alternative.

```
Query: ?- parent(tom, X).

Try parent(tom, bob) → X = bob  ✓  (first solution)
Backtrack:
Try parent(tom, liz) → X = liz  ✓  (second solution)
No more matches → done
```

---

## Prolog Execution Model

```
         ?- goal
            │
      ┌─────┼─────┐
      │     │     │
   clause1 clause2 clause3
      │     │
   subgoals subgoals
      │
  ┌───┼───┐
  │   │   │
 ...  ... FAIL → backtrack to next clause
```

### Cut (!) — Control Backtracking

The **cut** (`!`) prevents backtracking past the point where it appears:

```prolog
max(X, Y, X) :- X >= Y, !.    % If X >= Y, commit to this clause
max(X, Y, Y).                  % Otherwise Y is max
```

| Type | Description |
|---|---|
| Green cut | Doesn't change program semantics — only improves efficiency |
| Red cut | Changes program semantics — removing it would give different results |

---

## Logic Programming Features

### Negation as Failure

Prolog implements negation as **failure to prove**:

```prolog
not_parent(X, Y) :- \+ parent(X, Y).
```

`\+ Goal` succeeds if `Goal` cannot be proved. This is **not** classical logical negation — it operates under the **Closed World Assumption** (anything not stated or derivable is false).

### Lists in Prolog

List notation: `[Head | Tail]` where Head is the first element, Tail is the rest.

```prolog
% Length of a list
length([], 0).
length([_|T], N) :- length(T, N1), N is N1 + 1.

% Append two lists
append([], L, L).
append([H|T], L, [H|R]) :- append(T, L, R).

% Member of a list
member(X, [X|_]).
member(X, [_|T]) :- member(X, T).
```

---

## Comparison: Logic vs. Other Paradigms

| Feature | Logic | Functional | Imperative |
|---|---|---|---|
| Program | Facts + Rules | Function definitions | Statements |
| Computation | Proof search | Expression evaluation | State changes |
| Control | Automatic (backtracking) | Recursion | Explicit (loops, conditionals) |
| Variables | Logical (unified once) | Immutable bindings | Mutable containers |
| Order | Declaration order matters for efficiency, not correctness (ideally) | Application order | Execution order |

---

## Concurrency and Event Handling

### Concurrency Concepts

| Concept | Description |
|---|---|
| **Process/Thread** | Independent unit of execution |
| **Shared memory** | Threads access common memory space |
| **Message passing** | Processes communicate by sending messages |
| **Synchronization** | Coordinating access to shared resources |
| **Race condition** | Outcome depends on timing of thread execution |
| **Deadlock** | Threads wait for each other indefinitely |

### Concurrency Models

| Model | Description | Languages |
|---|---|---|
| **Shared memory + locks** | Threads share memory; locks protect critical sections | Java, C, C++ (pthreads) |
| **Monitor** | Object with mutual exclusion built-in | Java `synchronized`, C# `lock` |
| **Message passing** | No shared state; communicate via messages | Erlang, Go (channels), Elixir |
| **Actor model** | Actors are independent entities communicating via async messages | Erlang, Akka (Scala) |
| **CSP** (Communicating Sequential Processes) | Processes communicate through typed channels | Go |
| **Software Transactional Memory** | Atomic transactions on shared memory | Haskell (STM), Clojure |

### Thread Synchronization Primitives

| Primitive | Description | Issue |
|---|---|---|
| **Mutex** | Mutual exclusion lock — only one thread at a time | Deadlock if misused |
| **Semaphore** | Counting lock — permits N concurrent accesses | Complex reasoning |
| **Condition variable** | Block until a condition becomes true | Spurious wakeup |
| **Read-write lock** | Multiple readers OR one writer | Writer starvation possible |

### Java Concurrency Example

```java
// Monitor-based synchronization
class BoundedBuffer {
    private int[] buffer;
    private int count = 0;
    
    public synchronized void put(int item) {
        while (count == buffer.length)
            wait();           // release lock and wait
        buffer[count++] = item;
        notifyAll();          // wake up waiting threads
    }
    
    public synchronized int get() {
        while (count == 0)
            wait();
        int item = buffer[--count];
        notifyAll();
        return item;
    }
}
```

### Go CSP-Style Concurrency

```go
// Goroutines communicate via channels
func producer(ch chan<- int) {
    for i := 0; i < 10; i++ {
        ch <- i    // send to channel
    }
    close(ch)
}

func consumer(ch <-chan int) {
    for val := range ch {    // receive from channel
        fmt.Println(val)
    }
}
```

---

## Event Handling

Event-driven programming organizes computation around **events** (user actions, messages, signals) and **handlers** (callbacks responding to events).

### Event Loop Model

```
┌─────────────────────────────────┐
│         Event Loop              │
│                                 │
│  Event Queue: [click, keypress, │
│                timer, ...]      │
│         │                       │
│         ▼                       │
│  Dequeue event → Find handler   │
│  → Execute handler → Repeat     │
│                                 │
└─────────────────────────────────┘
```

| Pattern | Description |  Language |
|---|---|---|
| Callback | Register a function to call when event occurs | JavaScript, C |
| Observer | Subject notifies all registered observers | Java, C# |
| Event emitter | Object emits named events; listeners respond | Node.js |
| Reactive streams | Asynchronous data streams with backpressure | RxJava, RxJS |

### Async/Await Pattern

```
Traditional callbacks:            Async/await:
fetchData(url, function(data) {   async function process() {
  process(data, function(result){     let data = await fetchData(url);
    display(result);                  let result = await process(data);
  });                                 display(result);
});                               }
```

Async/await makes asynchronous code look sequential while remaining non-blocking.
