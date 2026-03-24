# Chapter 2: Core Java and Networking

## Core Java Overview

Java is a platform-independent, object-oriented programming language. "Write once, run anywhere" via the JVM.

### Java Platform Architecture

```
Java Source (.java)
       │
   [javac compiler]
       │
Java Bytecode (.class)
       │
   [JVM (Java Virtual Machine)]
       │
   Native Machine Code
```

### Key Java Features

| Feature | Description |
|---|---|
| **Platform independent** | Bytecode runs on any JVM |
| **Object-oriented** | Classes, inheritance, polymorphism, encapsulation |
| **Strongly typed** | Compile-time type checking |
| **Automatic memory management** | Garbage collection |
| **Multithreaded** | Built-in Thread support |
| **Exception handling** | try-catch-finally, checked/unchecked exceptions |
| **Rich API** | Collections, I/O, networking, JDBC built-in |

### Java Data Types

| Type | Size | Range |
|---|---|---|
| byte | 1 byte | -128 to 127 |
| short | 2 bytes | -32,768 to 32,767 |
| int | 4 bytes | -2³¹ to 2³¹-1 |
| long | 8 bytes | -2⁶³ to 2⁶³-1 |
| float | 4 bytes | ~7 decimal digits |
| double | 8 bytes | ~15 decimal digits |
| char | 2 bytes | Unicode (0 to 65,535) |
| boolean | 1 bit | true or false |

### OOP in Java

| Concept | Java Implementation |
|---|---|
| **Encapsulation** | Private fields + public getters/setters |
| **Inheritance** | `extends` (single class), `implements` (multiple interfaces) |
| **Polymorphism** | Method overloading (compile-time), overriding (runtime) |
| **Abstraction** | Abstract classes and interfaces |

### Java Collections Framework

| Interface | Implementations | Description |
|---|---|---|
| **List** | ArrayList, LinkedList, Vector | Ordered, allows duplicates |
| **Set** | HashSet, TreeSet, LinkedHashSet | No duplicates |
| **Map** | HashMap, TreeMap, LinkedHashMap | Key-value pairs |
| **Queue** | PriorityQueue, ArrayDeque | FIFO ordering |

---

## Java Networking

### Network Programming with Sockets

```
Server                              Client
┌──────────────────┐         ┌──────────────────┐
│ ServerSocket(port)│         │                  │
│   .accept()  ────│←────────│Socket(host, port)│
│      │           │         │                  │
│   Socket ←──────────TCP────│→ Socket          │
│   InputStream    │         │  OutputStream    │
│   OutputStream   │         │  InputStream     │
└──────────────────┘         └──────────────────┘
```

### TCP Socket Programming

**Server side (simplified):**
```java
ServerSocket server = new ServerSocket(8080);
Socket client = server.accept();  // blocks until connection
BufferedReader in = new BufferedReader(
    new InputStreamReader(client.getInputStream()));
PrintWriter out = new PrintWriter(
    client.getOutputStream(), true);
String message = in.readLine();
out.println("Response: " + message);
client.close();
server.close();
```

**Client side (simplified):**
```java
Socket socket = new Socket("localhost", 8080);
PrintWriter out = new PrintWriter(
    socket.getOutputStream(), true);
BufferedReader in = new BufferedReader(
    new InputStreamReader(socket.getInputStream()));
out.println("Hello Server");
String response = in.readLine();
socket.close();
```

### UDP vs. TCP in Java

| Feature | TCP (Socket) | UDP (DatagramSocket) |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable, ordered | Best-effort |
| Java classes | Socket, ServerSocket | DatagramSocket, DatagramPacket |
| Use case | HTTP, FTP, email | DNS, streaming, gaming |

### URL Class

```java
URL url = new URL("https://example.com/page?q=test");
url.getProtocol();  // "https"
url.getHost();       // "example.com"
url.getPath();       // "/page"
url.getQuery();      // "q=test"

// Read content
URLConnection conn = url.openConnection();
BufferedReader reader = new BufferedReader(
    new InputStreamReader(conn.getInputStream()));
```

---

## Scripting Languages

### JavaScript Fundamentals

| Feature | Description |
|---|---|
| Type | Interpreted, dynamically typed |
| Runs on | Browser (client-side) and server (Node.js) |
| DOM manipulation | Access and modify HTML elements |
| Events | onclick, onload, onsubmit, etc. |
| AJAX | Asynchronous requests without page reload |

### Client-Side vs. Server-Side Scripting

| Aspect | Client-Side | Server-Side |
|---|---|---|
| Execution | Browser | Server |
| Languages | JavaScript, TypeScript | Java, PHP, Python, Node.js |
| Purpose | UI interaction, validation | Business logic, database access |
| Security | Source visible to user | Source hidden from user |
| Example | Form validation, animations | Authentication, data processing |
