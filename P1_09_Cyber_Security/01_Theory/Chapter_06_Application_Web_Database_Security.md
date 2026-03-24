# Chapter 6: Application, Web, and Database Security

## Application Security

### Secure Development Lifecycle (SDL)

```
Requirements → Design → Implementation → Testing → Deployment → Maintenance
     ↓            ↓           ↓              ↓          ↓            ↓
  Security    Threat       Secure         Security    Security    Patch
  requirements modeling    coding         testing     config      management
              (STRIDE)    standards      (DAST/SAST)  hardening   incident
                                                                  response
```

---

## Web Application Security

### OWASP Top 10 (Key Vulnerabilities)

| Rank | Vulnerability | Description | Mitigation |
|---|---|---|---|
| 1 | **Broken Access Control** | Users act beyond intended permissions | Enforce server-side access checks, deny by default |
| 2 | **Cryptographic Failures** | Sensitive data exposed (weak encryption, plain text) | Use strong encryption (AES-256), TLS, hash passwords |
| 3 | **Injection** | SQL, OS, LDAP injection via untrusted input | Parameterized queries, input validation, ORM |
| 4 | **Insecure Design** | Missing security architecture | Threat modeling, secure design patterns |
| 5 | **Security Misconfiguration** | Default credentials, unnecessary features enabled | Hardening, automated config checks |
| 6 | **Vulnerable Components** | Using outdated libraries with known CVEs | Dependency scanning, patching |
| 7 | **Auth Failures** | Broken authentication/session management | MFA, strong session management |
| 8 | **Integrity Failures** | Software updates, CI/CD without integrity checks | Code signing, SRI, verified pipelines |
| 9 | **Logging/Monitoring Failures** | Insufficient audit trails | Centralized logging, alerting, SIEM |
| 10 | **SSRF** | Server makes requests to unintended locations | Validate URLs, deny-by-default for outbound |

### SQL Injection

```
Vulnerable query:
  "SELECT * FROM users WHERE name = '" + user_input + "'"

Attack input:
  ' OR '1'='1' --

Resulting query:
  SELECT * FROM users WHERE name = '' OR '1'='1' --'
  → Returns all users!

Prevention:
  - Parameterized queries (prepared statements)
  - Input validation
  - Least-privilege database accounts
  - WAF (Web Application Firewall)
```

### Cross-Site Scripting (XSS)

| Type | Description | Example |
|---|---|---|
| **Stored (Persistent)** | Malicious script stored in database, served to other users | Forum post with `<script>` tag |
| **Reflected** | Script in URL parameter reflected back immediately | Phishing link with script in query string |
| **DOM-based** | Script manipulates DOM on client side | Client-side JavaScript parsing URL fragment |

**Prevention:** Output encoding, Content Security Policy (CSP), input sanitization.

### Cross-Site Request Forgery (CSRF)

Attacker tricks authenticated user's browser into making unintended requests.

**Prevention:** CSRF tokens, SameSite cookies, re-authentication for sensitive actions.

---

## Database Security

| Threat | Countermeasure |
|---|---|
| SQL injection | Parameterized queries, stored procedures |
| Unauthorized access | Strong authentication, RBAC |
| Data breach | Encryption at rest (TDE) and in transit (TLS) |
| Privilege escalation | Principle of least privilege |
| Audit bypass | Database activity monitoring, audit logs |

### Database Security Mechanisms

| Mechanism | Description |
|---|---|
| **Authentication** | Database user credentials, integrated OS auth |
| **Authorization (GRANT/REVOKE)** | SQL-level access control on tables, columns, procedures |
| **Views** | Restrict visible data to authorized subsets |
| **Encryption** | Transparent Data Encryption (TDE), column-level encryption |
| **Auditing** | Track and log database operations |
| **Backup encryption** | Encrypt backups to prevent offline theft |

---

## Email Security

### Email Threats

| Threat | Description |
|---|---|
| **Spam** | Unsolicited bulk email |
| **Phishing** | Deceptive email to steal credentials |
| **Spear phishing** | Targeted phishing against specific individuals |
| **Email spoofing** | Forged sender address |
| **Malware attachments** | Infected files in email |
| **BEC** | Business Email Compromise — impersonating executives |

### Email Security Protocols

| Protocol | Function |
|---|---|
| **SPF** (Sender Policy Framework) | DNS record specifying authorized mail servers for a domain |
| **DKIM** (DomainKeys Identified Mail) | Cryptographic signature proving email was sent by authorized server |
| **DMARC** | Policy framework combining SPF + DKIM; specifies handling of failures |
| **S/MIME** | End-to-end encryption and signing for email content |
| **PGP/GPG** | End-to-end encryption using web of trust |
| **TLS (STARTTLS)** | Encrypts email in transit between servers |

---

## Internet Security

### Secure Protocols

| Insecure | Secure Alternative | Enhancement |
|---|---|---|
| HTTP | HTTPS (HTTP + TLS) | Encryption, server authentication |
| FTP | SFTP / FTPS | Encrypted file transfer |
| Telnet | SSH | Encrypted remote access |
| DNS | DNSSEC / DoH / DoT | Authentication of DNS responses |
| SMTP | SMTP + STARTTLS | Encrypted email relay |

---

## Developing Secure Information Systems

### Secure SDLC Phases

| Phase | Security Activity |
|---|---|
| Requirements | Identify security requirements, abuse cases |
| Design | Threat modeling (STRIDE), security architecture |
| Implementation | Secure coding standards, code review, SAST |
| Testing | Penetration testing, DAST, fuzz testing |
| Deployment | Security configuration, hardening checklist |
| Maintenance | Patch management, vulnerability scanning, incident response |

### STRIDE Threat Model

| Threat | Property Violated | Example |
|---|---|---|
| **S**poofing | Authentication | Fake login page |
| **T**ampering | Integrity | Modifying data in transit |
| **R**epudiation | Non-repudiation | Denying an action |
| **I**nformation Disclosure | Confidentiality | Data leak |
| **D**enial of Service | Availability | DDoS attack |
| **E**levation of Privilege | Authorization | Gaining admin access |
