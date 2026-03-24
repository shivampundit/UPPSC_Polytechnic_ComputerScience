# Chapter 5: Servlets

## Servlet Overview

A Java Servlet is a server-side Java component that handles HTTP requests and generates responses. Servlets run inside a **Servlet Container** (e.g., Apache Tomcat).

### Servlet Architecture

```
Browser                    Web Server + Servlet Container
┌──────────┐              ┌──────────────────────────────┐
│  Client  │──HTTP Req──→│                              │
│ (Browser)│              │  Servlet Container (Tomcat)  │
│          │←─HTTP Res──│                              │
└──────────┘              │  ┌────────────────┐         │
                          │  │   Servlet       │         │
                          │  │  doGet()        │←──→ DB  │
                          │  │  doPost()       │         │
                          │  └────────────────┘         │
                          └──────────────────────────────┘
```

### Servlet Lifecycle

```
1. Loading    → Container loads servlet class
2. Instantiation → Container creates servlet instance
3. init()     → Called once; initialization (config, DB connections)
4. service()  → Called for each request → dispatches to doGet()/doPost()
5. destroy()  → Called once before removal; cleanup resources
```

| Method | Called | Purpose |
|---|---|---|
| `init(ServletConfig)` | Once (first request or startup) | Initialize servlet |
| `service(request, response)` | Every request | Dispatch to doGet/doPost |
| `doGet(request, response)` | For GET requests | Handle GET |
| `doPost(request, response)` | For POST requests | Handle POST |
| `destroy()` | Once (shutdown) | Release resources |

---

## Handling HTTP GET and POST Requests

### GET Request

```java
protected void doGet(HttpServletRequest request,
                     HttpServletResponse response)
        throws ServletException, IOException {
    
    String name = request.getParameter("name");
    
    response.setContentType("text/html");
    PrintWriter out = response.getWriter();
    out.println("<html><body>");
    out.println("<h1>Hello, " + escapeHtml(name) + "</h1>");
    out.println("</body></html>");
}
```

### POST Request

```java
protected void doPost(HttpServletRequest request,
                      HttpServletResponse response)
        throws ServletException, IOException {
    
    String username = request.getParameter("username");
    String password = request.getParameter("password");
    
    // Process login (validate against DB)
    if (authenticate(username, password)) {
        response.sendRedirect("dashboard");
    } else {
        response.sendError(HttpServletResponse.SC_UNAUTHORIZED);
    }
}
```

### GET vs. POST

| Feature | GET | POST |
|---|---|---|
| Data location | URL query string | Request body |
| Visibility | Parameters visible in URL | Parameters hidden |
| Data limit | URL length limit (~2KB) | No practical limit |
| Caching | Can be cached, bookmarked | Not cached |
| Idempotent | Yes | No |
| Use | Retrieving data | Submitting forms, uploading |

---

## Servlet Configuration

### web.xml (Deployment Descriptor)

```xml
<web-app>
    <servlet>
        <servlet-name>MyServlet</servlet-name>
        <servlet-class>com.example.MyServlet</servlet-class>
        <init-param>
            <param-name>dbUrl</param-name>
            <param-value>jdbc:mysql://localhost/mydb</param-value>
        </init-param>
    </servlet>
    <servlet-mapping>
        <servlet-name>MyServlet</servlet-name>
        <url-pattern>/hello</url-pattern>
    </servlet-mapping>
</web-app>
```

### Annotation-Based (Servlet 3.0+)

```java
@WebServlet("/hello")
public class MyServlet extends HttpServlet { ... }
```

---

## Redirecting Requests to Other Resources

### RequestDispatcher (Server-Side Forward)

Control transferred to another resource on the server. URL in browser does not change.

```java
RequestDispatcher rd = request.getRequestDispatcher("/other-servlet");
rd.forward(request, response);  // Forward (URL unchanged)
rd.include(request, response);  // Include output of other resource
```

### sendRedirect (Client-Side Redirect)

Sends HTTP 302 response; browser makes new request. URL changes in browser.

```java
response.sendRedirect("https://example.com/newpage");
```

### Forward vs. Redirect

| Feature | Forward | Redirect |
|---|---|---|
| Mechanism | Server-side | Client-side (new HTTP request) |
| URL change | No | Yes |
| Request/Response | Same objects | New objects |
| Speed | Faster (no network round-trip) | Slower |
| Scope | Same web application | Any URL |
| Use | Internal routing | After POST (POST-Redirect-GET), external URLs |

---

## Request and Response Objects

### HttpServletRequest Methods

| Method | Returns |
|---|---|
| `getParameter(name)` | Form parameter value |
| `getParameterValues(name)` | Array (checkboxes, multi-select) |
| `getAttribute(name)` | Request-scope attribute |
| `getSession()` | Associated HttpSession |
| `getHeader(name)` | HTTP header value |
| `getMethod()` | HTTP method (GET, POST) |
| `getRequestURI()` | Request URI path |
| `getCookies()` | Array of Cookie objects |

### HttpServletResponse Methods

| Method | Purpose |
|---|---|
| `setContentType(type)` | Set MIME type (text/html, application/json) |
| `getWriter()` | Get PrintWriter for text output |
| `getOutputStream()` | Get OutputStream for binary output |
| `sendRedirect(url)` | Redirect client |
| `sendError(code)` | Send HTTP error |
| `addCookie(cookie)` | Add cookie to response |
| `setHeader(name, value)` | Set HTTP header |
| `setStatus(code)` | Set response status code |

---

## Servlet Filters

Intercept requests/responses for preprocessing (logging, authentication, compression).

```java
@WebFilter("/*")
public class LogFilter implements Filter {
    public void doFilter(ServletRequest req, ServletResponse res,
                        FilterChain chain)
            throws IOException, ServletException {
        // Pre-processing
        System.out.println("Request from: " + req.getRemoteAddr());
        chain.doFilter(req, res);  // Pass to next filter or servlet
        // Post-processing
    }
}
```
