# Chapter 05: Servlets and JSP

## Objectives
- Explain servlet container model, lifecycle, filters/listeners, and threading.
- Use JSP with EL/JSTL correctly; avoid scriptlets and mix concerns.
- Map MVC roles clearly (controller, view, model) and best practices.

## Theory

### Servlets

#### Lifecycle and Threading
- **Lifecycle**: `init(ServletConfig)` once → `service(HttpServletRequest, HttpServletResponse)` per request → `destroy()` on shutdown.
- **Threading**: Servlet instance shared; container creates thread per request; **must be thread-safe**.
- **Thread-safety example**:
```java
// UNSAFE: instance field
class BadServlet extends HttpServlet {
    private int counter; // shared, no synchronization
    protected void doGet(...) { counter++; } // RACE
}
// SAFE: local variable
class GoodServlet extends HttpServlet {
    protected void doGet(...) {
        int counter = 0; counter++; // thread-local
    }
}
```

#### Request and Response Objects
- **HttpServletRequest**: `getParameter("key")`, `getHeader("User-Agent")`, `getCookies()`, `getSession()`, `getInputStream()` (raw body), `getPart()` (multipart/form-data).
- **HttpServletResponse**: `setStatus(200)`, `setHeader("Cache-Control", "no-cache")`, `addCookie(new Cookie("token", "xyz"))`, `getWriter().write("Hello")`, `setContentType("application/json")`, `setCharacterEncoding("UTF-8")`.

#### Dispatcher Mechanisms
- **Forward**: `request.getRequestDispatcher("/view.jsp").forward(req, resp);` — server-side handoff; URL unchanged; request attributes preserved.
- **Redirect**: `response.sendRedirect("/success");` — client 302/303; new request; URL changes; no request attributes.
- **PRG (Post/Redirect/Get)**: After POST (mutation), redirect to GET (safe, cacheable); avoids resubmit on refresh.

#### Filters
- **Filter interface**: `init()`, `doFilter(ServletRequest, ServletResponse, FilterChain)`, `destroy()`.
- **Chain**: Multiple filters; `chain.doFilter(req, resp)` passes to next; order via `@WebFilter(urlPatterns="/*", dispatcherTypes=REQUEST)`.
- **Example** (authentication filter):
```java
public void doFilter(ServletRequest req, ServletResponse resp, FilterChain chain) {
    HttpServletRequest httpReq = (HttpServletRequest) req;
    HttpSession session = httpReq.getSession(false);
    if (session == null || session.getAttribute("user") == null) {
        ((HttpServletResponse)resp).sendRedirect("/login");
    } else {
        chain.doFilter(req, resp); // proceed
    }
}
```

#### Listeners
- **Types**: `ServletContextListener` (app lifecycle), `HttpSessionListener` (session create/destroy), `ServletRequestListener`, attribute listeners.
- **Example** (context listener for init):
```java
@WebListener
public class AppInitListener implements ServletContextListener {
    public void contextInitialized(ServletContextEvent event) {
        // load config, init resources
    }
    public void contextDestroyed(ServletContextEvent event) {
        // cleanup
    }
}
```

### JSP (JavaServer Pages)

#### Compilation and Implicit Objects
- **Compilation**: JSP → Java servlet class → bytecode; first request slower (compilation); then cached.
- **Implicit objects**: `request`, `response`, `session`, `application` (ServletContext), `out` (JspWriter), `pageContext`, `config` (ServletConfig), `page` (this), `exception` (error pages).

#### Expression Language (EL)
- **Syntax**: `${expression}` accesses scoped variables (page, request, session, application).
- **Example**: `${user.name}` → calls `user.getName()`; `${products[0].price}` → list/array access.
- **Operators**: arithmetic (`+`, `-`, `*`, `/`, `%`), logical (`&&`, `||`, `!`), relational (`==`, `!=`, `<`, `>`), empty (`${empty list}`).
- **Functions**: `${fn:length(list)}`, `${fn:toUpperCase(str)}`; import with `<%@ taglib prefix="fn" uri="http://java.sun.com/jsp/jstl/functions" %>`.

#### JSTL (JSP Standard Tag Library)
- **Core tags** (`<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>`):
  - `<c:out value="${user.name}" escapeXml="true"/>` — output with XSS escaping.
  - `<c:if test="${user.role == 'admin'}">Admin Panel</c:if>`.
  - `<c:choose><c:when test="${count > 10}">Many</c:when><c:otherwise>Few</c:otherwise></c:choose>`.
  - `<c:forEach items="${products}" var="p"><li>${p.name}</li></c:forEach>`.
  - `<c:set var="msg" value="Hello" scope="session"/>` — set scoped variable.
- **Formatting tags** (`fmt`): `<fmt:formatDate value="${date}" pattern="yyyy-MM-dd"/>`, `<fmt:message key="welcome"/>` (i18n).
- **Avoid JSTL SQL**: Mixes data access with view; use services/DAOs instead.

### MVC Pattern
- Controller (Servlet/Spring Controller) handles routing/business logic; validates input; orchestrates services.
- View (JSP/Thymeleaf) renders; keep presentational logic only.
- Model carries data; use DTOs to decouple domain from transport.

### Best Practices
- No scriptlets; prefer EL/taglibs; escape output to avoid XSS.
- Centralize error handling; use filters/interceptors.
- Internationalization (fmt); templates/layouts for reuse; static assets via CDNs with proper caching.

## Key Terms
- Servlet lifecycle, Threading, Filter, Listener, HttpServletRequest, PRG, JSP, JSTL, EL, MVC.

## Quick Revision
- doGet idempotent; doPost for mutations; set character encoding properly.
- Use PRG for form submissions; avoid scriptlets; escape EL.

## Exam Tips
- Draw servlet lifecycle + threading; annotate where filters/listeners trigger.
- Give cases for redirect vs forward; explain PRG.

## Practice Questions
1. Implement a servlet filter that logs request method, URI, and response status; ensure thread-safe logging; add request/response timing.
2. Create a JSP page using JSTL to display a paginated product list (products in request scope); show page numbers; escape output to prevent XSS.
3. Implement PRG pattern: servlet `POST /cart/add` adds item, redirects to `GET /cart`; ensure item persists in session; handle concurrent adds.
4. Write a `ServletContextListener` to initialize a database connection pool on app startup and close on shutdown; store pool in application scope.
5. Explain threading issue: servlet with instance field `List<String> logs`; concurrent requests add entries; show race condition and fix with `CopyOnWriteArrayList` or local variables.
6. Design MVC for login: servlet validates credentials, sets session user, redirects to dashboard; JSP displays user name from session; add CSRF token to login form.
