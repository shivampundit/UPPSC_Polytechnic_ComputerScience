# Chapter 1: Introduction, Protocols, and Client-Server Computing

## Web Development Overview

The World Wide Web is a system of interlinked hypertext documents accessed via the Internet using web browsers.

### Web Architecture

```
Client (Browser)                         Server
┌──────────────┐    HTTP Request     ┌──────────────────┐
│  HTML/CSS/JS │──────────────────→ │  Web Server       │
│  Rendering   │                     │  (Apache, Nginx)  │
│  Engine      │←────────────────── │                    │
└──────────────┘    HTTP Response    │  ┌──────────────┐ │
                   (HTML, JSON,      │  │ App Server   │ │
                    images, etc.)    │  │(Tomcat, Node)│ │
                                     │  └──────┬───────┘ │
                                     │         │         │
                                     │  ┌──────↓───────┐ │
                                     │  │  Database     │ │
                                     │  └──────────────┘ │
                                     └──────────────────┘
```

### Web Development Strategies

| Strategy | Description |
|---|---|
| **Static websites** | Pre-built HTML pages; content doesn't change dynamically |
| **Dynamic websites** | Content generated at runtime (server-side processing) |
| **Single Page Application (SPA)** | Client-side rendering; server provides API (JSON) |
| **Progressive Web App (PWA)** | Web app with native-app-like features (offline, push notifications) |
| **Responsive design** | Adapts layout to screen size (CSS media queries) |

---

## Protocols Governing the Web

### HTTP (HyperText Transfer Protocol)

| Feature | Value |
|---|---|
| Port | 80 (HTTP), 443 (HTTPS) |
| Transport | TCP |
| Model | Request-response, stateless |
| Versions | HTTP/1.0, HTTP/1.1 (persistent), HTTP/2 (multiplexed), HTTP/3 (QUIC/UDP) |

### HTTP Request Structure

```
GET /index.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/5.0
Accept: text/html
Connection: keep-alive
```

### HTTP Methods

| Method | Purpose | Body | Idempotent | Safe |
|---|---|---|---|---|
| GET | Retrieve resource | No | Yes | Yes |
| POST | Submit data | Yes | No | No |
| PUT | Replace resource | Yes | Yes | No |
| DELETE | Remove resource | Optional | Yes | No |
| HEAD | GET without body | No | Yes | Yes |
| PATCH | Partial update | Yes | No | No |
| OPTIONS | Supported methods | No | Yes | Yes |

### HTTP Status Codes

| Code | Category | Common Codes |
|---|---|---|
| 1xx | Informational | 100 Continue |
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirection | 301 Moved Permanently, 302 Found, 304 Not Modified |
| 4xx | Client Error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found |
| 5xx | Server Error | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable |

### Other Web Protocols

| Protocol | Port | Purpose |
|---|---|---|
| **HTTPS** | 443 | HTTP over TLS (encrypted) |
| **FTP** | 21 | File transfer |
| **SMTP** | 25/587 | Send email |
| **POP3** | 110 | Retrieve email (download to client) |
| **IMAP** | 143 | Access email on server |
| **DNS** | 53 | Domain name resolution |
| **WebSocket** | 80/443 | Full-duplex over single TCP connection |

---

## Internet Services and Tools

| Service | Description |
|---|---|
| **WWW** | Hypertext information system using HTTP |
| **Email** | Electronic messaging (SMTP, POP3, IMAP) |
| **FTP** | File upload/download between client and server |
| **DNS** | Translates domain names to IP addresses |
| **Telnet/SSH** | Remote terminal access |
| **DHCP** | Automatic IP assignment |
| **Streaming** | Real-time audio/video delivery (RTSP, HLS) |

---

## Client-Server Computing

### Architecture

```
    ┌──────────┐   Request   ┌──────────┐
    │  Client  │────────────→│  Server  │
    │ (Browser,│             │ (Web,    │
    │  Mobile  │←────────────│  App, DB │
    │  App)    │   Response  │  Server) │
    └──────────┘             └──────────┘
```

### Multi-Tier Architecture

| Tier | Component | Responsibility |
|---|---|---|
| **Tier 1 (Presentation)** | Client/Browser | User interface, rendering |
| **Tier 2 (Logic)** | Application Server | Business logic processing |
| **Tier 3 (Data)** | Database Server | Data storage and retrieval |

### Client-Server vs. Peer-to-Peer

| Feature | Client-Server | P2P |
|---|---|---|
| Central server | Yes | No |
| Scalability | Server bottleneck | Inherently scalable |
| Administration | Centralized | Decentralized |
| Security | Easier to manage | Harder |
| Examples | Web, Email, Banking | BitTorrent, Blockchain |

---

## Web Page Design Fundamentals

### HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Page Title</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>...</header>
    <main>...</main>
    <footer>...</footer>
    <script src="app.js"></script>
</body>
</html>
```

### CSS Box Model

```
┌──────────────────────────────────────┐
│ Margin                               │
│  ┌──────────────────────────────┐    │
│  │ Border                       │    │
│  │  ┌──────────────────────┐    │    │
│  │  │ Padding              │    │    │
│  │  │  ┌──────────────┐    │    │    │
│  │  │  │  Content      │    │    │    │
│  │  │  └──────────────┘    │    │    │
│  │  └──────────────────────┘    │    │
│  └──────────────────────────────┘    │
└──────────────────────────────────────┘
```

### CSS Layout Techniques

| Technique | Use |
|---|---|
| **Flexbox** | One-dimensional layout (row or column) |
| **Grid** | Two-dimensional layout (rows and columns) |
| **Positioning** | Relative, absolute, fixed, sticky |
| **Float** | Text wrapping around elements (legacy) |
