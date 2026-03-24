# Quick Revision Notes: Web Technologies

## 1. Web Fundamentals & HTTP

### Web Architecture
```
Client (Browser) ←→ HTTP ←→ Web Server ←→ Application Server ←→ Database
```

### HTTP (HyperText Transfer Protocol)
- **Stateless:** Each request independent
- **Request-Response:** Client requests, server responds
- **Port:** 80 (HTTP), 443 (HTTPS)

### HTTP Methods
| Method | Purpose | Idempotent | Safe |
|--------|---------|------------|------|
| **GET** | Retrieve resource | Yes | Yes |
| **POST** | Submit data, create resource | No | No |
| **PUT** | Update/replace resource | Yes | No |
| **DELETE** | Delete resource | Yes | No |
| **HEAD** | GET without body (metadata only) | Yes | Yes |
| **OPTIONS** | Query supported methods | Yes | Yes |
| **PATCH** | Partial update | No | No |

### HTTP Status Codes
| Code | Meaning | Examples |
|------|---------|----------|
| **1xx** | Informational | 100 Continue, 101 Switching Protocols |
| **2xx** | Success | 200 OK, 201 Created, 204 No Content |
| **3xx** | Redirection | 301 Moved Permanently, 302 Found, 304 Not Modified |
| **4xx** | Client Error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found |
| **5xx** | Server Error | 500 Internal Server Error, 503 Service Unavailable |

### HTTP Headers
- **Request:** Host, User-Agent, Accept, Cookie, Authorization
- **Response:** Content-Type, Content-Length, Set-Cookie, Location, Cache-Control

### HTTPS (HTTP Secure)
- **Encryption:** SSL/TLS
- **Port:** 443
- **Certificate:** Verifies server identity
- **Handshake:** Establish secure channel

### Other Protocols
| Protocol | Port | Purpose |
|----------|------|---------|
| **FTP** | 21 | File transfer |
| **SMTP** | 25 | Send email |
| **POP3** | 110 | Retrieve email (download & delete) |
| **IMAP** | 143 | Retrieve email (sync with server) |
| **DNS** | 53 | Domain name resolution |
| **SSH** | 22 | Secure remote access |

---

## 2. Client-Server Architecture

### N-Tier Architecture
| Tier | Responsibility | Technologies |
|------|----------------|--------------|
| **1-Tier** | All in one (client = server) | Desktop apps |
| **2-Tier** | Client + Server | Desktop app + Database |
| **3-Tier** | Presentation + Business + Data | Web app (Browser + App Server + DB) |
| **N-Tier** | Multiple layers | Microservices, distributed systems |

### 3-Tier Web Architecture
```
┌──────────────┐
│ Presentation │ ← HTML, CSS, JavaScript (Browser)
├──────────────┤
│   Business   │ ← Servlets, JSP, EJB (Application Server)
├──────────────┤
│     Data     │ ← JDBC, SQL (Database Server)
└──────────────┘
```

### Client-Side Technologies
- **HTML:** Structure
- **CSS:** Styling
- **JavaScript:** Behavior, interactivity
- **AJAX:** Asynchronous requests (without page reload)

### Server-Side Technologies
- **Java:** Servlets, JSP, EJB
- **PHP:** Server-side scripting
- **.NET:** ASP.NET, C#
- **Node.js:** JavaScript on server
- **Python:** Django, Flask

---

## 3. HTML & CSS

### HTML Document Structure
```html
<!DOCTYPE html>
<html>
<head>
    <title>Page Title</title>
    <meta charset="UTF-8">
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>Heading</h1>
    <p>Paragraph</p>
    <script src="script.js"></script>
</body>
</html>
```

### Common HTML Tags
| Tag | Purpose | Example |
|-----|---------|---------|
| `<div>` | Block container | `<div>Content</div>` |
| `<span>` | Inline container | `<span>Text</span>` |
| `<a>` | Hyperlink | `<a href="url">Link</a>` |
| `<img>` | Image | `<img src="pic.jpg" alt="Pic">` |
| `<form>` | Form | `<form action="submit.jsp">` |
| `<input>` | Input field | `<input type="text" name="username">` |
| `<table>` | Table | `<table><tr><td>Cell</td></tr></table>` |

### CSS Selectors
```css
/* Element */
p { color: blue; }

/* Class */
.highlight { background: yellow; }

/* ID */
#header { font-size: 24px; }

/* Attribute */
input[type="text"] { border: 1px solid; }

/* Pseudo-class */
a:hover { color: red; }
```

### CSS Box Model
```
┌─────────────────────────────┐
│        Margin (transparent)  │
│  ┌───────────────────────┐  │
│  │    Border             │  │
│  │  ┌─────────────────┐  │  │
│  │  │   Padding       │  │  │
│  │  │  ┌───────────┐  │  │  │
│  │  │  │  Content  │  │  │  │
│  │  │  └───────────┘  │  │  │
│  │  └─────────────────┘  │  │
│  └───────────────────────┘  │
└─────────────────────────────┘
```

### CSS Layout
- **Display:** block, inline, inline-block, flex, grid
- **Position:** static, relative, absolute, fixed, sticky
- **Float:** left, right
- **Flexbox:** 1D layout (row or column)
- **Grid:** 2D layout (rows and columns)

---

## 4. JavaScript & DOM

### JavaScript Basics
```javascript
// Variables
let x = 10;
const PI = 3.14;

// Functions
function add(a, b) {
    return a + b;
}

// Arrow function
const multiply = (a, b) => a * b;

// Objects
const person = {
    name: "John",
    age: 30,
    greet() { return "Hello!"; }
};

// Arrays
const numbers = [1, 2, 3, 4, 5];
numbers.map(n => n * 2);  // [2, 4, 6, 8, 10]
```

### DOM (Document Object Model)
- **Tree structure** representing HTML document
- **Manipulate** HTML/CSS dynamically

```javascript
// Select elements
document.getElementById("myId");
document.querySelector(".myClass");
document.querySelectorAll("p");

// Modify content
element.innerHTML = "<b>Bold</b>";
element.textContent = "Text only";

// Modify attributes
element.setAttribute("class", "active");
element.style.color = "red";

// Events
element.addEventListener("click", function() {
    alert("Clicked!");
});
```

### Event Handling
```javascript
// Inline
<button onclick="handleClick()">Click</button>

// DOM property
element.onclick = function() { ... };

// Event listener (best practice)
element.addEventListener("click", function(event) {
    event.preventDefault();  // Prevent default action
    // Handle click
});
```

### AJAX (Asynchronous JavaScript and XML)
```javascript
// Fetch API (modern)
fetch("api/data")
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error(error));

// XMLHttpRequest (older)
const xhr = new XMLHttpRequest();
xhr.open("GET", "api/data");
xhr.onload = function() {
    if (xhr.status === 200) {
        const data = JSON.parse(xhr.responseText);
    }
};
xhr.send();
```

---

## 5. XML & DOM/SAX

### XML (eXtensible Markup Language)
- **Self-descriptive** data format
- **Tree structure** with tags
- **Case-sensitive**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bookstore>
    <book category="web">
        <title>Learning XML</title>
        <author>John Doe</author>
        <price>29.99</price>
    </book>
</bookstore>
```

### XML vs HTML
| Property | XML | HTML |
|----------|-----|------|
| **Purpose** | Data transport/storage | Display data |
| **Tags** | User-defined | Predefined |
| **Case** | Case-sensitive | Case-insensitive |
| **Closing tags** | Mandatory | Optional (some) |
| **Attributes** | Must be quoted | Quotes optional |

### DTD (Document Type Definition)
```xml
<!DOCTYPE bookstore [
    <!ELEMENT bookstore (book+)>
    <!ELEMENT book (title, author, price)>
    <!ELEMENT title (#PCDATA)>
    <!ELEMENT author (#PCDATA)>
    <!ELEMENT price (#PCDATA)>
    <!ATTLIST book category CDATA #REQUIRED>
]>
```

### XML Schema (XSD)
- **More powerful** than DTD
- **Data types, namespaces, constraints**
```xml
<xs:element name="price" type="xs:decimal"/>
```

### DOM (Document Object Model) - XML Parsing
- **Tree in memory:** Entire document loaded
- **Random access:** Navigate anywhere
- **Modifiable:** Can change structure
- **Memory intensive:** Large documents problematic

```java
DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
DocumentBuilder builder = factory.newDocumentBuilder();
Document doc = builder.parse("books.xml");
NodeList books = doc.getElementsByTagName("book");
```

### SAX (Simple API for XML) - XML Parsing
- **Event-driven:** Callbacks as elements encountered
- **Sequential access:** One pass through document
- **Read-only:** Cannot modify
- **Memory efficient:** Large documents OK

```java
SAXParserFactory factory = SAXParserFactory.newInstance();
SAXParser parser = factory.newSAXParser();
parser.parse("books.xml", new DefaultHandler() {
    public void startElement(...) { ... }
    public void endElement(...) { ... }
    public void characters(...) { ... }
});
```

### DOM vs SAX
| Property | DOM | SAX |
|----------|-----|-----|
| **Memory** | High (tree in memory) | Low (event-driven) |
| **Access** | Random (navigate anywhere) | Sequential (one pass) |
| **Modification** | Yes | No |
| **Speed** | Slower (load entire doc) | Faster (parse as read) |
| **Use Case** | Small docs, need modification | Large docs, read-only |

---

## 6. Core Java for Web

### Java Platform
```
┌────────────────────────────┐
│  Java Applications         │
├────────────────────────────┤
│  Java API (Standard Lib)   │
├────────────────────────────┤
│  JVM (Java Virtual Machine)│
├────────────────────────────┤
│  Operating System          │
└────────────────────────────┘
```

### Java Basics
```java
// Class
public class Person {
    private String name;
    private int age;
    
    // Constructor
    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    // Getter/Setter
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
}

// Inheritance
public class Student extends Person {
    private String studentId;
    
    public Student(String name, int age, String studentId) {
        super(name, age);
        this.studentId = studentId;
    }
}
```

### Java Collections
| Interface | Implementation | Ordered | Duplicates | Use Case |
|-----------|----------------|---------|------------|----------|
| **List** | ArrayList, LinkedList | Yes | Yes | Ordered collection |
| **Set** | HashSet, TreeSet | No (Hash), Yes (Tree) | No | Unique elements |
| **Map** | HashMap, TreeMap | No | Keys: No, Values: Yes | Key-value pairs |
| **Queue** | LinkedList, PriorityQueue | Yes | Yes | FIFO/Priority |

### Exception Handling
```java
try {
    int result = 10 / 0;
} catch (ArithmeticException e) {
    System.out.println("Division by zero");
} finally {
    // Always executes
}
```

### Java Networking (Socket Programming)
```java
// TCP Server
ServerSocket server = new ServerSocket(8080);
Socket client = server.accept();
BufferedReader in = new BufferedReader(new InputStreamReader(client.getInputStream()));
PrintWriter out = new PrintWriter(client.getOutputStream(), true);

// TCP Client
Socket socket = new Socket("localhost", 8080);
BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
```

---

## 7. JDBC & Database Connectivity

### JDBC Architecture
```
Java Application → JDBC API → JDBC Driver Manager → JDBC Driver → Database
```

### JDBC Driver Types
| Type | Description | Use Case |
|------|-------------|----------|
| **Type 1** | JDBC-ODBC Bridge | Legacy |
| **Type 2** | Native-API Driver | Requires native libs |
| **Type 3** | Network Protocol Driver | Middleware server |
| **Type 4** | Pure Java Driver | Best (no platform dependency) |

### JDBC Steps
```java
// 1. Load driver
Class.forName("com.mysql.cj.jdbc.Driver");

// 2. Establish connection
Connection conn = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/mydb", "user", "pass");

// 3. Create statement
Statement stmt = conn.createStatement();

// 4. Execute query
ResultSet rs = stmt.executeQuery("SELECT * FROM users");

// 5. Process results
while (rs.next()) {
    String name = rs.getString("name");
    int age = rs.getInt("age");
}

// 6. Close resources
rs.close();
stmt.close();
conn.close();
```

### Statement Types
| Type | Purpose | SQL Injection Safe |
|------|---------|-------------------|
| **Statement** | Simple SQL | No |
| **PreparedStatement** | Precompiled, parameterized | Yes |
| **CallableStatement** | Stored procedures | Yes |

### PreparedStatement (Best Practice)
```java
String sql = "SELECT * FROM users WHERE username=? AND password=?";
PreparedStatement pstmt = conn.prepareStatement(sql);
pstmt.setString(1, username);
pstmt.setString(2, password);
ResultSet rs = pstmt.executeQuery();
```

### Transaction Management
```java
conn.setAutoCommit(false);  // Start transaction
try {
    // Multiple operations
    stmt.executeUpdate("UPDATE account SET balance = balance - 100 WHERE id=1");
    stmt.executeUpdate("UPDATE account SET balance = balance + 100 WHERE id=2");
    conn.commit();  // Commit transaction
} catch (SQLException e) {
    conn.rollback();  // Rollback on error
}
```

---

## 8. Servlets & JSP

### Servlet Lifecycle
```
1. Load class (once)
2. Create instance (once)
3. init() - Initialize (once)
4. service() - Handle requests (multiple times)
   ├─ doGet()
   └─ doPost()
5. destroy() - Cleanup (once)
```

### Servlet Example
```java
@WebServlet("/hello")
public class HelloServlet extends HttpServlet {
    protected void doGet(HttpServletRequest request, 
                         HttpServletResponse response) 
            throws ServletException, IOException {
        response.setContentType("text/html");
        PrintWriter out = response.getWriter();
        out.println("<h1>Hello, World!</h1>");
    }
}
```

### GET vs POST
| Property | GET | POST |
|----------|-----|------|
| **Data in URL** | Yes (query string) | No (request body) |
| **Bookmarkable** | Yes | No |
| **Cached** | Yes | No |
| **Size limit** | Yes (~2KB) | No (large data OK) |
| **Secure** | No (visible in URL) | More secure |
| **Idempotent** | Yes | No |
| **Use** | Retrieve data | Submit data, modify server |

### Request/Response Objects
```java
// Request
String param = request.getParameter("username");
String header = request.getHeader("User-Agent");
HttpSession session = request.getSession();
Cookie[] cookies = request.getCookies();

// Response
response.setContentType("text/html");
response.setStatus(HttpServletResponse.SC_OK);
response.sendRedirect("success.jsp");
response.addCookie(new Cookie("user", "john"));
```

### RequestDispatcher (Forward vs Redirect)
```java
// Forward (server-side, same request, URL unchanged)
RequestDispatcher rd = request.getRequestDispatcher("success.jsp");
rd.forward(request, response);

// Redirect (client-side, new request, URL changes)
response.sendRedirect("success.jsp");
```

| Property | Forward | Redirect |
|----------|---------|----------|
| **Where** | Server-side | Client-side |
| **URL** | Unchanged | Changes |
| **Request** | Same | New |
| **Speed** | Faster | Slower |
| **Use** | Internal navigation | External URL, after POST |

---

## 9. Session Tracking & Cookies

### Why Session Tracking?
**HTTP is stateless** → Need to maintain state across requests

### Session Tracking Techniques
| Technique | Mechanism | Pros | Cons |
|-----------|-----------|------|------|
| **Cookies** | Small data stored on client | Easy, persistent | Security risk, user can disable |
| **Hidden Fields** | `<input type="hidden">` | Simple | Only works with forms |
| **URL Rewriting** | Append session ID to URL | Works when cookies disabled | Ugly URLs, security risk |
| **HttpSession** | Server-side session object | Secure, easy | Server memory |

### Cookies
```java
// Create cookie
Cookie cookie = new Cookie("username", "john");
cookie.setMaxAge(3600);  // 1 hour
response.addCookie(cookie);

// Read cookies
Cookie[] cookies = request.getCookies();
for (Cookie c : cookies) {
    if (c.getName().equals("username")) {
        String username = c.getValue();
    }
}

// Delete cookie
Cookie cookie = new Cookie("username", "");
cookie.setMaxAge(0);
response.addCookie(cookie);
```

### HttpSession
```java
// Get/create session
HttpSession session = request.getSession();

// Store data
session.setAttribute("user", userObject);

// Retrieve data
User user = (User) session.getAttribute("user");

// Remove data
session.removeAttribute("user");

// Invalidate session (logout)
session.invalidate();

// Set timeout (in seconds)
session.setMaxInactiveInterval(1800);  // 30 minutes
```

---

## 10. JavaServer Pages (JSP)

### JSP Lifecycle
```
1. Translation: .jsp → .java (servlet)
2. Compilation: .java → .class
3. Loading: Load class
4. Instantiation: Create instance
5. Initialization: jspInit()
6. Request Processing: _jspService()
7. Destruction: jspDestroy()
```

### JSP Elements
| Element | Syntax | Purpose |
|---------|--------|---------|
| **Scriptlet** | `<% code %>` | Java code |
| **Expression** | `<%= value %>` | Output value |
| **Declaration** | `<%! declaration %>` | Declare variables/methods |
| **Directive** | `<%@ directive %>` | Page-level settings |
| **Comment** | `<%-- comment --%>` | JSP comment |

### JSP Directives
```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" %>
<%@ include file="header.jsp" %>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
```

### JSP Implicit Objects
| Object | Type | Description |
|--------|------|-------------|
| **request** | HttpServletRequest | Client request |
| **response** | HttpServletResponse | Server response |
| **out** | JspWriter | Output stream |
| **session** | HttpSession | Session data |
| **application** | ServletContext | Application-wide data |
| **config** | ServletConfig | Servlet configuration |
| **pageContext** | PageContext | Page scope access |
| **page** | Object | Current JSP object |
| **exception** | Throwable | Exception (error pages) |

### JSP Scopes
| Scope | Objects | Lifetime |
|-------|---------|----------|
| **page** | pageContext | Single page request |
| **request** | request | Single request (includes forwards) |
| **session** | session | User session |
| **application** | application | Entire application |

### EL (Expression Language)
```jsp
${user.name}           <!-- Get property -->
${param.username}      <!-- Request parameter -->
${sessionScope.user}   <!-- Session attribute -->
${10 + 20}            <!-- Arithmetic -->
${user != null}       <!-- Comparison -->
```

### JSTL (JSP Standard Tag Library)
```jsp
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>

<!-- Conditional -->
<c:if test="${user != null}">
    Welcome, ${user.name}
</c:if>

<!-- Iteration -->
<c:forEach var="item" items="${list}">
    ${item}
</c:forEach>

<!-- Variable -->
<c:set var="message" value="Hello" />
<c:out value="${message}" />
```

---

## Quick Reference

### HTTP Request Structure
```
POST /login HTTP/1.1
Host: example.com
Content-Type: application/x-www-form-urlencoded
Cookie: sessionid=abc123

username=john&password=secret
```

### HTTP Response Structure
```
HTTP/1.1 200 OK
Content-Type: text/html
Set-Cookie: sessionid=abc123; Path=/
Content-Length: 1234

<html>...</html>
```

### Servlet vs JSP
| Feature | Servlet | JSP |
|---------|---------|-----|
| **Type** | Java class | HTML + Java |
| **Compilation** | Manually | Automatic (container) |
| **Best for** | Business logic | Presentation |
| **Modification** | Recompile & redeploy | Auto-reload (dev mode) |

---

## Exam Tips
- ✅ **HTTP Methods:** Know GET vs POST differences, when to use each
- ✅ **Status Codes:** Memorize common codes (200, 404, 500)
- ✅ **DOM vs SAX:** Memory, access, use cases
- ✅ **JDBC Steps:** 6-step process (load, connect, create, execute, process, close)
- ✅ **Servlet Lifecycle:** init() → service() → destroy()
- ✅ **Forward vs Redirect:** Server vs client, URL change, request object
- ✅ **Session Tracking:** 4 techniques, pros/cons of each
- ✅ **JSP Scopes:** page < request < session < application
- ✅ **PreparedStatement:** Always use for security (SQL injection prevention)

---

**Key Takeaway:** Web Technologies = **HTTP + HTML/CSS/JS + Server-Side (Servlets/JSP) + Database (JDBC)**
- Client: HTML structure, CSS style, JavaScript behavior
- Server: Servlets (business logic), JSP (presentation)
- Database: JDBC connectivity, SQL queries
- Session: Cookies, HttpSession for state management
