# Chapter 10: Application Layer & Internet Services

## 1. Chapter Objective
Cover major Internet application protocols and services: DNS, HTTP/HTTPS, email (SMTP/IMAP/POP3), file transfer (FTP/SFTP), DHCP, SNMP, NTP, and common architectures (client–server, CDN, caching, REST vs gRPC, P2P). Include virtual terminals (Telnet/SSH), cookies/session management, and core web security headers.

## 2. Naming & Resolution: DNS
- **Role:** Map human‑readable names to IP addresses; hierarchical (root → TLD → domain).
- **Records:** `A/AAAA` (IPv4/IPv6), `CNAME` (alias), `MX` (mail), `NS` (delegation), `TXT` (SPF/verification), `SRV` (service)
- **Resolution flow:** Stub → recursive resolver → iterative queries to authoritative servers.
- **Caching:** TTL reduces query load; negative caching for NXDOMAIN.
- **Anycast:** Global resolvers announced from many locations for low latency.
- **Security:** DNSSEC signs records to prevent tampering; DoT/DoH encrypts queries.

## 3. Web: HTTP/HTTPS
- **HTTP/1.1:** Text protocol; methods (GET/POST/PUT/DELETE), status codes (2xx/3xx/4xx/5xx), headers, persistent connections.
- **HTTP/2:** Binary framing, multiplexing streams, header compression (HPACK), server push.
- **HTTP/3 (QUIC):** Runs over UDP; improved loss recovery and connection migration.
- **HTTPS (TLS):** Encrypts HTTP; certificates validate servers; HSTS enforces secure transport.
- **Caching:** `Cache-Control`, `ETag`, `Last-Modified`; CDN edge caches reduce latency.
- **Sessions & Cookies:** `Set-Cookie` (Secure/HttpOnly/SameSite), session IDs, CSRF tokens.
- **Security headers:** `Content-Security-Policy`, `X-Frame-Options`, `Referrer-Policy`, `Strict-Transport-Security`.
- **APIs:** REST (JSON over HTTP), gRPC (HTTP/2 + Protobuf), WebSockets (bidirectional).

## 4. Email: SMTP, IMAP, POP3
- **SMTP (send):** MTA to MTA; ports 25 (server), 587 (submission with auth), 465 (implicit TLS legacy).
- **IMAP (receive):** Server‑side folders; sync across devices; port 143/993 (TLS).
- **POP3 (receive):** Download‑and‑delete model; port 110/995 (TLS).
- **Security/anti‑abuse:** SPF (TXT), DKIM (sign messages), DMARC (policy), STARTTLS/mTLS where needed.

## 5. File Transfer: FTP/SFTP/HTTP
- **FTP:** Control (port 21) + data; active vs passive; not secure by default (use FTPS for TLS).
- **SFTP:** SSH‑based secure file transfer (port 22); distinct from FTPS.
- **HTTP download:** Common for content delivery; supports caching and resumable downloads.

## 6. Host Configuration: DHCP
- **DHCPv4:** DORA (Discover → Offer → Request → ACK); assigns IP/mask/gateway/DNS.
- **DHCPv6:** Solicit → Advertise → Request → Reply; can deliver prefixes and options; complements SLAAC.
- **Reservations:** Bind MAC to fixed lease for servers/printers.

## 7. Management & Time: SNMP & NTP
- **SNMP:** Manage devices via MIB OIDs; operations `GET/SET/TRAP/INFORM`; v3 adds auth/privacy.
- **NTP/PTP:** Synchronize clocks; NTP hierarchy (stratum); critical for logs, TLS, Kerberos.

## 8. Virtual Terminals & Remote Access
- **Telnet:** Cleartext; legacy; avoid on secure networks.
- **SSH:** Secure remote login, port forwarding, key‑based auth; enables SFTP and tunnels.
- **Remote desktops:** RDP/VNC; secure with gateways and TLS.

## 9. Architectures & Patterns
- **Client–server:** Common web/app model; load balancers distribute requests.
- **CDN:** Edge caching; anycast routing; origin shield; reduces latency and origin load.
- **Caching layers:** Browser → CDN → reverse proxy (NGINX, Varnish) → app; controlled via headers.
- **Microservices:** Service mesh (mTLS, telemetry, retries/backoff); API gateways.
- **P2P:** BitTorrent/DHT; peers share data; incentivized swarms; NAT traversal considerations.

## 10. Application‑Layer Security Essentials
- **TLS everywhere:** Encrypt in transit; validate certificates; prefer TLS 1.3.
- **Auth:** OAuth2/OIDC for web APIs; JWT tokens with short lifetimes and rotation.
- **Input validation:** Prevent injection; use parameterized queries; sanitize outputs.
- **CSRF/XSS protection:** SameSite cookies; CSP; anti‑CSRF tokens.
- **Rate limiting & quotas:** Protect APIs from abuse; apply per‑client limits.

## 11. Example Walkthroughs
- **Web app behind CDN:** Client → DNS resolves to CDN edge → edge enforces TLS/HSTS and caches static content → origin behind reverse proxy serves dynamic pages; CSP and SameSite cookies mitigate XSS/CSRF.
- **Email delivery:** Client submits via SMTP (587) with STARTTLS; outbound MTA signs with DKIM; recipient server validates SPF/DKIM and DMARC policy before inbox placement.
- **DHCP/NTP boot:** Host requests IP via DHCP, obtains gateway/DNS; NTP syncs time; apps rely on correct time for TLS/kerberos tokens.

## 12. Key Terms
- **DNSSEC, DoT/DoH, HTTP/2, HTTP/3, HSTS, CSP, SPF/DKIM/DMARC, FTP/FTPS/SFTP, DHCPv4/v6, SNMPv3, NTP, CDN, REST, gRPC, WebSocket, JWT**

## 13. Quick Revision
- DNS records and resolution; security (DNSSEC, DoT/DoH).
- HTTP evolution (1.1 → 2 → 3) and security headers.
- Email protocols and anti‑spoofing measures.
- DHCP for config; SNMP/NTP for ops; SSH for secure remote access.
- Caching/CDN patterns; REST vs gRPC.

## 14. Exam Tips
- Draw DNS query flow and identify where caching occurs.
- Compare HTTP/2 vs HTTP/3 transport differences and benefits.
- Explain SPF/DKIM/DMARC roles in preventing email spoofing.
- Show DORA steps with the key DHCP options delivered.
- Describe how CDNs reduce origin load and improve latency (headers involved).

## 15. Practice Questions
1. Given a domain using DNSSEC and a CDN, explain resolution and caching behavior for `www.example.com` with 300s TTL and ETag‑based caching.
2. Enumerate HTTP security headers for a public web app and justify each.
3. Design an email setup enforcing SPF/DKIM/DMARC; outline failure handling and reporting.
4. Contrast SFTP vs FTPS in terms of control/data channels, certificates/keys, and firewall friendliness.
5. Propose an API design choice (REST vs gRPC) for a low‑latency service and explain transport implications (HTTP/2/3).
