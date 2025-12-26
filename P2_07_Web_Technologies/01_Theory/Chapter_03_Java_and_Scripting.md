# Chapter 03: Java and Scripting

## Objectives
- Apply Java backend patterns (servlet container, threading, data access).
- Use modern JavaScript (ES6+) for DOM, async, modules, and Web APIs.
- Explain browser event loop, CORS, and secure client–server interactions.

## Theory

### Core Java (Backend)

#### Servlet Container and Threading
- **Model**: Servlet instances shared; one thread per request from pool (Tomcat default: 200 threads).
- **Thread safety**: Avoid instance variables; use local vars or `ThreadLocal`; synchronize shared resources carefully.
- **Example race condition**:
```java
class CounterServlet extends HttpServlet {
    private int count = 0; // SHARED MUTABLE STATE
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) {
        count++; // RACE CONDITION
        resp.getWriter().write("Count: " + count);
    }
}
```
- **Fix**: Use `AtomicInteger` or local variables; or `synchronized` (reduces concurrency).

#### Data Access and JDBC
- **JDBC flow**: `DriverManager.getConnection(url, user, pass)` → `PreparedStatement` (prevents SQL injection) → `executeQuery()/executeUpdate()` → `ResultSet` → close resources.
- **Connection pooling**: HikariCP, Apache DBCP; reuse connections; config: max pool size, timeout, idle timeout.
- **ORM (JPA/Hibernate)**: Entity mapping (`@Entity`, `@Id`), relationships (`@OneToMany`, `@ManyToOne`), JPQL/Criteria API.
- **Transactions**: ACID properties; isolation levels: READ_UNCOMMITTED, READ_COMMITTED, REPEATABLE_READ, SERIALIZABLE.
  - `@Transactional` in Spring; rollback on unchecked exceptions.
- **N+1 problem**: Eager fetch or join fetch to avoid per-item queries.

#### Security
- **Authentication**: Sessions (server state + cookie) or JWT (stateless token).
- **Password hashing**: bcrypt (cost factor 10-12), argon2 (memory-hard); never plain MD5/SHA1.
- **Authorization**: Role-based (`@PreAuthorize("hasRole('ADMIN')")`), permission-based (fine-grained).
- **Input validation**: Sanitize inputs; use Bean Validation (`@NotNull`, `@Size`, `@Pattern`).

#### Frameworks
- **Spring MVC/Boot**: `@RestController`, `@GetMapping("/users")`, `@RequestBody`, `@PathVariable`; DI with `@Autowired`.
- **Exception handling**: `@ExceptionHandler`, `@ControllerAdvice` for global error responses.
- **Example**:
```java
@RestController
@RequestMapping("/api/books")
public class BookController {
    @Autowired private BookService bookService;
    
    @GetMapping("/{id}")
    public ResponseEntity<Book> getBook(@PathVariable Long id) {
        return bookService.findById(id)
            .map(ResponseEntity::ok)
            .orElse(ResponseEntity.notFound().build());
    }
}
```

### JavaScript (Client-side Scripting)

#### Language Fundamentals
- **Types**: Primitives (string, number, boolean, null, undefined, symbol, bigint), objects.
- **Equality**: `==` (coercion), `===` (strict); always prefer `===`.
- **Variables**: `var` (function-scoped, hoisted), `let/const` (block-scoped); prefer `const`.
- **Arrow functions**: `(x) => x * 2`; lexical `this` (inherits from enclosing scope).
- **Closures**: Function retains access to outer variables:
```javascript
function makeCounter() {
    let count = 0;
    return () => ++count; // closure over count
}
const counter = makeCounter();
console.log(counter()); // 1
console.log(counter()); // 2
```
- **Prototypes**: Inheritance via `__proto__` chain; `Object.create()`, ES6 classes (`class`, `extends`).

#### Modules (ESM)
- **Syntax**: `export const x = 10;`, `import { x } from './module.js';`, `export default MyClass;`.
- **Dynamic imports**: `const mod = await import('./module.js');` for code-splitting.
- **Bundling**: Webpack/Vite resolve imports, bundle dependencies, tree-shake unused exports.

#### DOM Manipulation & Events
- **Selection**: `document.getElementById()`, `querySelector('.class')`, `querySelectorAll('div')`.
- **Creation**: `document.createElement('li')`, `textContent`, `appendChild()`.
- **Event phases**: Capturing (root→target) → Target → Bubbling (target→root); `addEventListener(type, fn, {capture: true})`.
- **Delegation**: Attach listener to parent; check `event.target`:
```javascript
document.getElementById('list').addEventListener('click', (e) => {
    if (e.target.tagName === 'LI') {
        console.log('Clicked:', e.target.textContent);
    }
});
```
- **Options**: `{once: true}`, `{passive: true}` (for scroll listeners, prevents blocking).

#### Asynchronous Programming
- **Callbacks**: `setTimeout(() => {...}, 1000)`; callback hell.
- **Promises**: `new Promise((resolve, reject) => {...})`, `.then()`, `.catch()`, `.finally()`.
- **Async/await**:
```javascript
async function fetchData() {
    try {
        const res = await fetch('/api/data');
        const json = await res.json();
        return json;
    } catch (err) {
        console.error(err);
    }
}
```
- **Combinators**: `Promise.all([p1, p2])` (fail-fast), `Promise.race()` (first settled), `Promise.any()` (first fulfilled), `Promise.allSettled()` (wait all, no fail-fast).

#### Fetch API and CORS
- **Fetch**:
```javascript
fetch('/api/users', {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({name: 'Alice'})
})
.then(res => res.json())
.then(data => console.log(data));
```
- **CORS**: Browser enforces same-origin; simple requests (GET/POST with standard headers) allowed; others need preflight.
  - Preflight: `OPTIONS` request; server responds with `Access-Control-Allow-*`.
  - Credentials: `fetch(url, {credentials: 'include'})` + server `Access-Control-Allow-Credentials: true`.

#### Web APIs
- **Storage**: `localStorage.setItem('key', 'value')`, `getItem()`, `removeItem()`; persists across sessions; `sessionStorage` clears on close; 5-10MB limit.
- **Geolocation**: `navigator.geolocation.getCurrentPosition(success, error)`.
- **Canvas**: `<canvas>` + `getContext('2d')` for drawing; `getImageData()`, `putImageData()`.
- **IntersectionObserver**: Lazy-load images, infinite scroll; callback when element enters viewport.
- **History API**: `history.pushState()`, `popstate` event for SPAs without page reloads.

### Event Loop and Performance

#### Event Loop Mechanics
- **Call stack**: Executes functions; synchronous.
- **Task queue (macrotasks)**: setTimeout, setInterval, I/O callbacks, UI rendering.
- **Microtask queue**: Promises (`.then`), `queueMicrotask()`, `MutationObserver`.
- **Execution order**: Call stack → drain microtasks → one macrotask → drain microtasks → render (if needed) → repeat.
- **Example**:
```javascript
console.log('1');
setTimeout(() => console.log('2'), 0); // macrotask
Promise.resolve().then(() => console.log('3')); // microtask
console.log('4');
// Output: 1, 4, 3, 2
```

#### Performance Best Practices
- **Layout thrashing**: Avoid interleaved read/write of layout properties:
```javascript
// Bad: forces multiple layouts
for (let i = 0; i < 100; i++) {
    const h = el.offsetHeight; // read
    el.style.height = (h + 10) + 'px'; // write
}
// Good: batch reads, then writes
const heights = [...els].map(el => el.offsetHeight);
heights.forEach((h, i) => els[i].style.height = (h + 10) + 'px');
```
- **requestAnimationFrame**: Sync with browser repaint (~60fps = 16.67ms frame budget); use for animations.
- **Debounce/Throttle**:
  - Debounce: Execute after N ms of inactivity (e.g., search input).
  - Throttle: Execute at most once per N ms (e.g., scroll listener).
```javascript
function debounce(fn, delay) {
    let timer;
    return (...args) => {
        clearTimeout(timer);
        timer = setTimeout(() => fn(...args), delay);
    };
}
```

### Networking Essentials
- HTTP methods, status, auth (Basic/Bearer), cookies; caching headers.
- Same-Origin Policy; CORS preflight (OPTIONS) and server headers; CSRF vs CORS distinction.

## Key Terms
- Servlet container, Thread safety, JDBC, JPA, DI, DOM, Event loop, Promise, Fetch, CORS.

## Quick Revision
- Java: thread-safe handlers, pooled DB connections, DI.
- JS: async/await around fetch; delegate events; mind the event loop.

## Exam Tips
- Show servlet thread-per-request and a race condition example; fix with local vars.
- Demonstrate event delegation vs direct binding for dynamic lists.

## Practice Questions
1. Implement a thread-safe servlet counter using `AtomicInteger`; explain why instance variables cause races.
2. Write a Spring Boot REST endpoint `GET /api/users?page=0&size=20` with pagination using `Pageable`; include error handling for invalid page numbers.
3. Create a JS function to fetch `/api/products` and render as `<li>` items with event delegation for click; handle errors and show loading state.
4. Explain the event loop with this code: `console.log('A'); Promise.resolve().then(() => console.log('B')); setTimeout(() => console.log('C'), 0); console.log('D');` — predict output and justify order.
5. Implement a CORS-enabled endpoint in Java (Spring) that allows `POST` from `https://app.example.com` with `Authorization` header; show both preflight and actual request handling.
6. Write a debounced search input handler in JS that calls `/api/search?q=...` only after 300ms of inactivity; cancel pending requests if input changes.
