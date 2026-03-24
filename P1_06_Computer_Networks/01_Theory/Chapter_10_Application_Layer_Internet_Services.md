# Chapter 10: Application Layer and Internet Services

## Application Layer Protocols

The application layer provides network services directly to end users and applications.

### Client-Server vs. Peer-to-Peer

| Model | Description | Examples |
|---|---|---|
| **Client-Server** | Server always on; clients request services | Web, email, DNS |
| **P2P** | Peers both provide and consume services | BitTorrent, IPFS |
| **Hybrid** | Central index + P2P data transfer | Napster (original) |

---

## DNS (Domain Name System)

Translates human-readable domain names to IP addresses.

### DNS Hierarchy

```
            . (root)
           / | \
       .com .org .in
       /        \
   google.com   iitk.ac.in
   /     \           |
  www   mail       www
```

### DNS Record Types

| Type | Purpose | Example |
|---|---|---|
| A | IPv4 address | example.com → 93.184.216.34 |
| AAAA | IPv6 address | example.com → 2606:2800:220:1::248 |
| CNAME | Canonical name (alias) | www.example.com → example.com |
| MX | Mail exchange server | example.com → mail.example.com |
| NS | Name server | example.com → ns1.example.com |
| PTR | Reverse lookup (IP → name) | 34.216.184.93 → example.com |
| SOA | Start of authority | Zone metadata |
| TXT | Text records | SPF, DKIM verification |

### DNS Resolution

```
Iterative:
  Client → Local DNS → Root → TLD (.com) → Authoritative → answer

Recursive:
  Client → Local DNS (which queries on behalf of client through the hierarchy)
```

---

## HTTP (HyperText Transfer Protocol)

| Feature | HTTP/1.0 | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|---|
| Connections | Non-persistent (1 req/conn) | Persistent (keep-alive) | Multiplexed streams | Multiplexed over QUIC (UDP) |
| Head-of-line blocking | N/A | Yes (pipelining) | No (stream level) | No (no TCP HOL) |
| Header compression | No | No | HPACK | QPACK |
| Server push | No | No | Yes | Yes |

### HTTP Methods

| Method | Purpose | Idempotent |
|---|---|---|
| GET | Retrieve resource | Yes |
| POST | Submit data | No |
| PUT | Replace resource | Yes |
| DELETE | Remove resource | Yes |
| HEAD | GET without body | Yes |
| PATCH | Partial update | No |
| OPTIONS | Supported methods | Yes |

### HTTP Status Codes

| Code | Category | Examples |
|---|---|---|
| 1xx | Informational | 100 Continue |
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirection | 301 Moved Permanently, 304 Not Modified |
| 4xx | Client Error | 400 Bad Request, 403 Forbidden, 404 Not Found |
| 5xx | Server Error | 500 Internal Server Error, 503 Service Unavailable |

---

## FTP (File Transfer Protocol)

```
Client                           Server
  |                                |
  |── Control connection ────────→| Port 21 (commands/responses)
  |                                |
  |←─ Data connection ───────────→| Port 20 (active) or random (passive)
  |   (file transfer)             |
```

| Mode | Data Connection Initiated By |
|---|---|
| **Active** | Server connects to client (client opens port) |
| **Passive** | Client connects to server (server opens port) |

### TFTP (Trivial FTP)

| Feature | FTP | TFTP |
|---|---|---|
| Transport | TCP | UDP |
| Authentication | Yes (username/password) | No |
| Functionality | Full (dir listing, rename, etc.) | Only read/write |
| Port | 21 (control), 20 (data) | 69 |
| Use | General file transfer | Booting diskless devices, firmware updates |

---

## Electronic Mail

### Architecture

```
Sender's UA → Sender's MTA → [Internet SMTP] → Receiver's MTA → Receiver's UA
                                                                    ↑
                                                         POP3/IMAP retrieval
```

| Component | Description |
|---|---|
| **UA** (User Agent) | Email client (Outlook, Gmail web) |
| **MTA** (Mail Transfer Agent) | Server that routes email (Postfix, Sendmail) |
| **SMTP** | Protocol for sending email (port 25/587) |
| **POP3** | Download and delete from server (port 110) |
| **IMAP** | Access mail on server, sync across devices (port 143) |

### SMTP vs. POP3 vs. IMAP

| Feature | SMTP | POP3 | IMAP |
|---|---|---|---|
| Direction | Push (send) | Pull (retrieve) | Pull (retrieve) |
| Storage | Relays to next server | Downloads to client | Keeps on server |
| Multiple devices | N/A | Problematic | Supported |
| Folders | N/A | No server folders | Server-side folders |

### MIME (Multipurpose Internet Mail Extensions)

Extends email beyond plain ASCII text:

| Header | Purpose | Example |
|---|---|---|
| Content-Type | Media type | text/html, image/jpeg, multipart/mixed |
| Content-Transfer-Encoding | Encoding for binary data | base64, quoted-printable |
| Content-Disposition | Inline or attachment | attachment; filename="doc.pdf" |

---

## Virtual Terminals (Telnet and SSH)

| Feature | Telnet | SSH |
|---|---|---|
| Port | 23 | 22 |
| Encryption | None (plaintext) | Encrypted (all traffic) |
| Authentication | Password (plaintext) | Password, public key, certificates |
| Use | Legacy, local testing | Secure remote access (standard) |

### NVT (Network Virtual Terminal)

Telnet uses an NVT as an abstraction — a standard representation that both client and server translate to/from their local terminal format.

---

## Other Application Services

| Service | Protocol | Port | Description |
|---|---|---|---|
| **Web** | HTTP/HTTPS | 80/443 | World Wide Web |
| **DNS** | DNS | 53 | Name resolution |
| **DHCP** | DHCP | 67/68 | Dynamic IP assignment |
| **SNMP** | SNMP | 161/162 | Network management and monitoring |
| **NTP** | NTP | 123 | Time synchronization |
| **LDAP** | LDAP | 389 | Directory services |

---

## Internet and Public Networks

| Network | Description |
|---|---|
| **Internet** | Global interconnection of networks using TCP/IP |
| **Intranet** | Private network within an organization (uses Internet protocols) |
| **Extranet** | Extension of intranet to authorized external users (VPN, partners) |

## Peer-to-Peer Networks

### Overlay Network Types

| Type | Lookup | Example |
|---|---|---|
| **Centralized index** | Central server tracks file locations | Napster |
| **Flooding (unstructured)** | Query forwarded to neighbors | Gnutella |
| **Distributed Hash Table (DHT)** | Hash-based routing ($O(\log n)$ hops) | Chord, Kademlia (BitTorrent) |

### BitTorrent Concepts

| Term | Definition |
|---|---|
| **Torrent** | Group of peers sharing a file |
| **Tracker** | Server that tracks peers in a torrent |
| **Seeder** | Peer with complete file |
| **Leecher** | Peer downloading (and uploading partial) |
| **Piece** | File divided into equal-size pieces (typically 256 KB) |
| **Tit-for-tat** | Upload to peers who upload to you (incentive mechanism) |
