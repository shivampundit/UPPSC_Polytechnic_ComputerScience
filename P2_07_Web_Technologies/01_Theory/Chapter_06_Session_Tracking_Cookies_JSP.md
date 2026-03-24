# Chapter 6: Session Tracking, Cookies, and JSP

## Session Tracking

HTTP is stateless — the server does not remember previous requests. Session tracking mechanisms maintain state across multiple requests from the same client.

### Session Tracking Techniques

| Technique | Description | Pros | Cons |
|---|---|---|---|
| **Cookies** | Small data stored in client browser | Automatic with each request | User can disable; size limit (~4 KB) |
| **URL Rewriting** | Session ID appended to URL | Works without cookies | Ugly URLs; breaks on copy/paste |
| **Hidden Form Fields** | Session data in hidden input fields | Simple | Only works with forms |
| **HttpSession** | Server-side session object | Secure, flexible, large data | Server memory consumption |

---

## Cookies

A cookie is a small piece of data sent by server, stored by browser, and included in subsequent requests to the same server.

### Cookie Properties

| Property | Description |
|---|---|
| **Name** | Cookie identifier |
| **Value** | Cookie data |
| **Domain** | Domain the cookie belongs to |
| **Path** | URL path scope |
| **Max-Age / Expires** | Lifetime (session cookie if not set) |
| **Secure** | Send only over HTTPS |
| **HttpOnly** | Inaccessible to JavaScript (prevents XSS theft) |
| **SameSite** | Cross-site request control (Strict, Lax, None) |

### Cookie Types

| Type | Lifetime | Use |
|---|---|---|
| **Session cookie** | Until browser closes | Temporary session data |
| **Persistent cookie** | Until expiration date | Remember preferences, login |

### Cookie in Servlets

**Setting a cookie:**
```java
Cookie cookie = new Cookie("username", "john");
cookie.setMaxAge(60 * 60 * 24);  // 1 day in seconds
cookie.setHttpOnly(true);
cookie.setSecure(true);
response.addCookie(cookie);
```

**Reading cookies:**
```java
Cookie[] cookies = request.getCookies();
if (cookies != null) {
    for (Cookie c : cookies) {
        if ("username".equals(c.getName())) {
            String user = c.getValue();
        }
    }
}
```

**Deleting a cookie:**
```java
Cookie cookie = new Cookie("username", "");
cookie.setMaxAge(0);  // Zero age = delete
response.addCookie(cookie);
```

---

## HttpSession

Server-side session management. The container creates a unique session ID (typically stored in a JSESSIONID cookie).

### HttpSession Methods

| Method | Description |
|---|---|
| `request.getSession()` | Get session (create if none) |
| `request.getSession(false)` | Get session (return null if none) |
| `session.setAttribute(name, value)` | Store data |
| `session.getAttribute(name)` | Retrieve data |
| `session.removeAttribute(name)` | Remove data |
| `session.invalidate()` | Destroy session (logout) |
| `session.setMaxInactiveInterval(sec)` | Set timeout |
| `session.getId()` | Get session ID |

### Session Example — Login Flow

```java
// Login servlet
protected void doPost(HttpServletRequest req, HttpServletResponse res) {
    String user = req.getParameter("username");
    if (authenticate(user, req.getParameter("password"))) {
        HttpSession session = req.getSession();
        session.setAttribute("user", user);
        res.sendRedirect("dashboard");
    }
}

// Dashboard servlet — check authentication
protected void doGet(HttpServletRequest req, HttpServletResponse res) {
    HttpSession session = req.getSession(false);
    if (session == null || session.getAttribute("user") == null) {
        res.sendRedirect("login.html");
        return;
    }
    String user = (String) session.getAttribute("user");
    // Render dashboard
}

// Logout servlet
protected void doGet(HttpServletRequest req, HttpServletResponse res) {
    HttpSession session = req.getSession(false);
    if (session != null) session.invalidate();
    res.sendRedirect("login.html");
}
```

---

## Java Server Pages (JSP)

JSP simplifies servlet development by allowing Java code to be embedded in HTML. The container converts JSP to a servlet automatically.

### JSP Lifecycle

```
.jsp file → [Translation] → .java servlet → [Compilation] → .class → [Execution]
            (first request)                                    (subsequent requests
                                                                use cached class)
```

### JSP Elements

| Element | Syntax | Purpose |
|---|---|---|
| **Directive** | `<%@ directive %>` | Page-level settings |
| **Declaration** | `<%! ... %>` | Declare variables and methods (instance level) |
| **Scriptlet** | `<% ... %>` | Java code executed for each request |
| **Expression** | `<%= ... %>` | Evaluate and output to response |
| **Comment** | `<%-- ... --%>` | JSP comment (not sent to client) |

### JSP Directives

| Directive | Example | Purpose |
|---|---|---|
| **page** | `<%@ page contentType="text/html" import="java.util.*" %>` | Page settings |
| **include** | `<%@ include file="header.jsp" %>` | Static include at translation time |
| **taglib** | `<%@ taglib uri="..." prefix="c" %>` | Use custom tag libraries |

### JSP Example

```jsp
<%@ page contentType="text/html" %>
<html>
<body>
    <h1>Welcome, <%= request.getParameter("name") %></h1>
    
    <%
        java.util.Date now = new java.util.Date();
    %>
    <p>Current time: <%= now %></p>
    
    <% 
        String[] items = {"Java", "Python", "C++"};
        for (String item : items) {
    %>
        <li><%= item %></li>
    <% } %>
</body>
</html>
```

### JSP Implicit Objects

| Object | Type | Description |
|---|---|---|
| **request** | HttpServletRequest | Client request |
| **response** | HttpServletResponse | Server response |
| **session** | HttpSession | Client session |
| **application** | ServletContext | Application-wide data |
| **out** | JspWriter | Output stream |
| **config** | ServletConfig | Servlet configuration |
| **pageContext** | PageContext | Access to all scopes |
| **page** | Object | The servlet instance (this) |
| **exception** | Throwable | Error page exception |

### JSP Scopes

| Scope | Object | Lifetime |
|---|---|---|
| **Page** | pageContext | Current page only |
| **Request** | request | Current request (including forwards) |
| **Session** | session | User's session |
| **Application** | application | Entire web application |

### JSP vs. Servlets

| Feature | JSP | Servlet |
|---|---|---|
| Syntax | HTML with embedded Java | Pure Java class |
| Purpose | Presentation (view) | Logic (controller) |
| Development | Easier for designers | Better for business logic |
| Compilation | Auto-compiled by container | Manually compiled |
| MVC role | View | Controller |

### Expression Language (EL) and JSTL

Modern JSP avoids scriptlets in favor of EL and JSTL:

```jsp
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>

<h1>Welcome, ${param.name}</h1>
<p>Session user: ${sessionScope.user}</p>

<c:forEach var="item" items="${itemList}">
    <li>${item.name} - $${item.price}</li>
</c:forEach>

<c:if test="${user.role == 'admin'}">
    <a href="admin.jsp">Admin Panel</a>
</c:if>
```
