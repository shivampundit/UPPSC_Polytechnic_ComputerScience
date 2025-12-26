# Chapter 06: Application & Web Security (OWASP)

## Objectives
- Understand common web application risks and mitigations
- Apply secure coding practices aligned with OWASP Top 10
- Integrate security in SDLC and DevSecOps pipelines

## Theory
### OWASP Top Risks (examples)
- Injection (SQL/NoSQL/OS): use parameterized queries; input validation
- Broken Authentication: MFA, secure session mgmt, password policies
- Sensitive Data Exposure: encryption in transit (TLS) and at rest
- XML External Entities (XXE): secure parser configs, disable external entities
- Broken Access Control: enforce server-side checks; least privilege
- Security Misconfiguration: secure defaults, patching, minimal services
- XSS: output encoding, CSP, input validation
- Insecure Deserialization: validate data, avoid unsafe deserializers
- Using Vulnerable Components: inventory, SCA, patch management
- Insufficient Logging & Monitoring: centralized logs, alerts, audit trails

### Secure SDLC & DevSecOps
- Shift-left security: threat modeling, static/dynamic analysis, code reviews
- CI/CD: security gates, dependency scanning, secret detection
- Secure configuration: secrets management, vaults, KMS

### API Security
- Authentication/Authorization: OAuth2/OIDC, JWT best practices
- Rate limiting, input validation, error handling; schema validation

## Key Terms
- OWASP Top 10, CSP, SCA
- Threat modeling, SAST/DAST, Secrets management
- OAuth2/OIDC, JWT, Rate limiting

## Quick Revision
- Validate inputs, encode outputs; prefer prepared statements
- Log meaningful events; monitor and alert on anomalies
- Integrate security checks into CI/CD early

## Advanced Topics

### OWASP Top 10 2021 Deep Dive
**A01:2021 – Broken Access Control**: Insecure Direct Object References (IDOR), missing function-level checks, privilege escalation; **Mitigations**: enforce access checks on every request, deny-by-default, attribute-based access control (ABAC)

**A02:2021 – Cryptographic Failures** (formerly Sensitive Data Exposure): weak crypto, hardcoded secrets, unencrypted data at rest/transit; **Mitigations**: TLS 1.2+, encrypt sensitive data (AES-256), secrets management (Vault, KMS)

**A03:2021 – Injection**: SQL, NoSQL, OS command, LDAP, XPath; **Mitigations**: parameterized queries/prepared statements, ORM frameworks, input validation (whitelist), escaping

**A04:2021 – Insecure Design**: threat modeling absent, security not in requirements; **Mitigations**: security champions, threat modeling (STRIDE, PASTA), abuse cases, secure design patterns

**A05:2021 – Security Misconfiguration**: default credentials, verbose errors, unpatched systems; **Mitigations**: hardening guides (CIS Benchmarks), automate config, disable unnecessary features, error handling (generic messages)

**A06:2021 – Vulnerable & Outdated Components**: outdated libraries, transitive dependencies; **Mitigations**: SCA tools (Snyk, Dependabot, WhiteSource), SBOM (Software Bill of Materials), auto-updates

**A07:2021 – Identification & Authentication Failures**: credential stuffing, weak passwords, session fixation; **Mitigations**: MFA, rate limiting, secure password storage (Argon2), session timeout/rotation

**A08:2021 – Software & Data Integrity Failures**: unsigned updates, insecure CI/CD, deserialization; **Mitigations**: code signing, pipeline security, avoid pickle/serialize user input

**A09:2021 – Security Logging & Monitoring Failures**: no audit trail, insufficient logging; **Mitigations**: centralized logging (SIEM), log security events (auth, access control), tamper-proof logs, alerting

**A10:2021 – Server-Side Request Forgery (SSRF)**: attacker makes server request internal resources; **Mitigations**: whitelist URLs, disable redirects, network segmentation

### Cross-Site Scripting (XSS) Advanced
- **Reflected XSS**: payload in URL/form; reflected in response; **Mitigation**: input validation, output encoding (HTML entities)
- **Stored XSS**: payload persisted (DB, file); executes for all users; **Mitigation**: sanitize inputs, CSP
- **DOM-based XSS**: client-side script manipulates DOM; **Mitigation**: safe DOM APIs, avoid innerHTML
- **CSP (Content Security Policy)**: HTTP header restricts resource loading; `default-src 'self'; script-src 'self' https://trusted.cdn.com`; prevents inline scripts
- **XSS Filters**: browser built-in (deprecated); server-side WAF (ModSecurity)

### Cross-Site Request Forgery (CSRF) & Defenses
- **Attack**: victim authenticated; attacker tricks into malicious request (e.g., transfer funds)
- **Mitigations**: Anti-CSRF tokens (synchronizer token pattern; random per-session), SameSite cookies (Strict/Lax), Double Submit Cookie, check Referer/Origin headers

### SQL Injection Deep Dive
- **Types**: Union-based, Boolean-based blind, Time-based blind, Out-of-band (DNS exfiltration)
- **Exploitation**: enumerate tables (information_schema), extract data, modify data, execute OS commands (xp_cmdshell in MSSQL)
- **Mitigations**: Prepared statements (parameterized queries), ORM (but watch for dynamic queries), least privilege DB accounts, input validation (allowlist), WAF

### API Security Best Practices
- **Authentication**: OAuth 2.0 (machine-to-machine: Client Credentials), API keys (rotate, HTTPS-only), mTLS
- **Authorization**: JWT (validate signature, expiration, audience, issuer), scopes/permissions, RBAC/ABAC
- **Rate Limiting**: prevent abuse/DoS; per-user quotas; 429 Too Many Requests; sliding window
- **Input Validation**: schema validation (JSON Schema, OpenAPI), reject unexpected fields, size limits
- **Error Handling**: generic messages; don't leak stack traces/DB errors
- **OWASP API Security Top 10**: Broken Object Level Authorization, Broken Authentication, Excessive Data Exposure, Lack of Resources & Rate Limiting, Broken Function Level Authorization

### Secure SDLC & DevSecOps Pipeline
- **Threat Modeling**: early design phase; STRIDE (Spoofing, Tampering, Repudiation, Info Disclosure, DoS, Elevation), PASTA, attack trees
- **SAST (Static Application Security Testing)**: source code analysis; SonarQube, Checkmarx, Semgrep; CI integration; catch vulnerabilities pre-commit
- **DAST (Dynamic Application Security Testing)**: running app; OWASP ZAP, Burp Suite; finds runtime issues (auth, session)
- **SCA (Software Composition Analysis)**: dependency scanning; Snyk, Dependabot, Black Duck
- **Secrets Scanning**: GitGuardian, TruffleHog; prevent hardcoded keys/passwords in repos
- **Security Gates in CI/CD**: block build if critical vulns; SAST/SCA/DAST in pipeline; security testing in staging

### Content Security Policy (CSP) Advanced
- **Directives**: default-src (fallback), script-src, style-src, img-src, connect-src (XHR/WebSocket), frame-ancestors (clickjacking prevention)
- **Nonce-based**: `script-src 'nonce-random123'`; allows specific inline scripts
- **Report-Only Mode**: CSP-Report-Only header; monitor violations before enforcement
- **Bypasses**: JSONP endpoints, whitelisted CDNs hosting old libraries; mitigation via strict policies

### Secure Coding Practices
- **Input Validation**: whitelist acceptable patterns (regex); reject by default; canonicalization (resolve ../, URL encoding)
- **Output Encoding**: context-aware (HTML, URL, JS, CSS); libraries (OWASP Java Encoder, DOMPurify)
- **Error Handling**: log detailed errors server-side; generic messages to user; avoid stack traces in responses
- **Least Privilege**: app runs as low-privilege user; DB accounts have minimal permissions; containerization (non-root)
- **Secure Defaults**: deny-by-default access control; opt-in features; fail securely (e.g., timeout → deny access)

### Security Headers
- **Strict-Transport-Security (HSTS)**: enforce HTTPS; `max-age=31536000; includeSubDomains; preload`
- **X-Content-Type-Options**: nosniff; prevents MIME sniffing
- **X-Frame-Options**: DENY/SAMEORIGIN; clickjacking protection
- **X-XSS-Protection**: deprecated; CSP preferred
- **Referrer-Policy**: control Referer header (no-referrer, strict-origin-when-cross-origin)
- **Permissions-Policy (formerly Feature-Policy)**: control browser features (geolocation, camera)

