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


### Dependency Management & Software Bill of Materials (SBOM)
- **SCA Tools**: Snyk, Dependabot, OWASP Dependency-Check, Black Duck
- **SBOM**: Inventory of components (name, version, license, dependencies); formats: SPDX, CycloneDX
- **Transitive Dependencies**: Indirect dependencies (A depends on B, B depends on vulnerable C)
- **Auto-Updates**: Renovate, Dependabot; automated PR creation
- **Vulnerability Databases**: NVD (National Vulnerability Database), GitHub Advisory Database
- **License Compliance**: GPL, MIT, Apache; ensure compatibility

### Container Security Best Practices
- **Base Images**: Use minimal (Alpine, Distroless); avoid latest tag; pin versions
- **Image Scanning**: Trivy, Clair, Anchore; scan in CI/CD; block high/critical vulnerabilities
- **Non-Root User**: Run containers as non-root (USER directive in Dockerfile)
- **Read-Only Filesystem**: `--read-only` flag; mount volumes for writable paths
- **Resource Limits**: CPU/memory limits prevent DoS
- **Secrets Management**: Never in Dockerfile/image; use Kubernetes secrets, Vault
- **Network Policies**: Kubernetes network policies; deny-by-default; allow specific communication

### Kubernetes Security
- **RBAC**: Role-Based Access Control; least privilege; namespaces isolation
- **Pod Security Standards**: Baseline (minimal restrictions), Restricted (hardened)
- **Admission Controllers**: Validate/mutate resources; OPA (Open Policy Agent) Gatekeeper
- **Secrets Management**: Encrypt at rest; external secrets (Vault, AWS Secrets Manager)
- **Network Policies**: Control pod-to-pod traffic; Calico, Cilium
- **Service Mesh**: Istio, Linkerd; mTLS between services; traffic policies

### CI/CD Security Pipeline
**Security Gates**
1. **Commit Stage**:
   - Secrets scanning (GitGuardian, TruffleHog)
   - Pre-commit hooks (detect sensitive data)
   
2. **Build Stage**:
   - SAST (Static Analysis): SonarQube, Checkmarx, Semgrep
   - SCA (Dependency Scan): Snyk, OWASP Dependency-Check
   - Container image scan: Trivy, Aqua
   
3. **Test Stage**:
   - DAST (Dynamic Analysis): OWASP ZAP, Burp Suite API
   - IAST (Interactive): Contrast Security, Seeker
   
4. **Deploy Stage**:
   - Configuration validation: Terraform plan, CloudFormation drift
   - Infrastructure scanning: Checkov, tfsec (IaC security)
   - Runtime protection: RASP (Runtime Application Self-Protection)

**Breaking the Build**
- Critical vulnerabilities: Block deployment
- High vulnerabilities: Warning + manual approval
- Medium/Low: Log for remediation backlog

### API Security Best Practices (OWASP API Security Top 10)

**A01: Broken Object Level Authorization (BOLA/IDOR)**
- **Problem**: User can access another user's objects (e.g., `/api/users/123/orders` → change to 124)
- **Mitigation**: Verify user owns object; use UUIDs instead of sequential IDs; implement authorization checks

**A02: Broken Authentication**
- **Problem**: Weak password policies, no rate limiting, predictable tokens
- **Mitigation**: MFA, strong password requirements, rate limiting, JWT best practices

**A03: Broken Object Property Level Authorization**
- **Problem**: Mass assignment; user can modify fields they shouldn't (e.g., `isAdmin` in profile update)
- **Mitigation**: Whitelist allowed fields; use DTOs; separate read/write models

**A04: Unrestricted Resource Consumption**
- **Problem**: No rate limiting, timeout, pagination
- **Mitigation**: Rate limiting (per-user/IP), pagination (max 100 items), timeout (30s), size limits

**A05: Broken Function Level Authorization**
- **Problem**: Regular user can call admin functions
- **Mitigation**: Check authorization for every endpoint; deny-by-default; RBAC/ABAC

**A06: Unrestricted Access to Sensitive Business Flows**
- **Problem**: Automated attacks on booking, purchasing, voting
- **Mitigation**: CAPTCHA, device fingerprinting, anomaly detection, rate limiting

**A07: Server Side Request Forgery (SSRF)**
- **Problem**: API makes requests to attacker-controlled URLs (access internal resources)
- **Mitigation**: Whitelist URLs, disable redirects, network segmentation, validate URL scheme

**A08: Security Misconfiguration**
- **Problem**: Default credentials, verbose errors, CORS misconfiguration
- **Mitigation**: Secure defaults, disable debugging in production, restrict CORS origins

**A09: Improper Inventory Management**
- **Problem**: Shadow APIs, outdated API versions, missing documentation
- **Mitigation**: API gateway, versioning strategy, deprecation policy, documentation

**A10: Unsafe Consumption of APIs**
- **Problem**: Trust third-party APIs without validation
- **Mitigation**: Validate responses, timeout, TLS for external calls, least privilege for API keys

### GraphQL Security
- **Introspection**: Disable in production (leaks schema)
- **Query Complexity**: Limit depth, node count (prevent expensive queries)
- **Batching Attacks**: Limit batch size (prevent brute-force)
- **Authorization**: Field-level authorization; not just query-level
- **N+1 Problem**: Use DataLoader; batch/cache database queries
- **Example Attack**: Deeply nested query consuming resources
  ```graphql
  query {
    users {
      posts { comments { author { posts { comments { ... } } } } }
    }
  }
  ```

### Indian Context & Regulations
- **IT Act 2000, Section 43**: Unauthorized access; damages; compensation
- **IT Act 2000, Section 66**: Hacking; imprisonment + fine
- **IT (Intermediary Guidelines) Rules 2021**: Content moderation, traceability, grievance redressal
- **Personal Data Protection Bill (PDPR)**: Similar to GDPR; consent, data localization, penalties
- **RBI Guidelines**: Payment security, two-factor authentication, fraud monitoring
- **CERT-In Directions (2022)**: Incident reporting (6 hours), log retention (180 days), KYC for VPN providers

## Exam Tips for Government Exams
- **OWASP Top 10**: Memorize 2021 list; know mitigation for each
- **SQL Injection**: Always use prepared statements/parameterized queries
- **XSS Types**: Reflected (URL), Stored (DB), DOM-based (client-side)
- **CSRF vs XSS**: CSRF uses victim's auth; XSS executes attacker's code
- **CSP**: Content-Security-Policy header; script-src, default-src
- **Security Headers**: HSTS, X-Frame-Options, X-Content-Type-Options
- **API Security**: Rate limiting, input validation, authentication/authorization
- **SDLC**: Shift-left security; SAST/DAST/SCA in CI/CD

## Practice Questions for Government Exams

1. **SQL Injection Mitigation**: Rewrite vulnerable code to use prepared statements (Java/Python/PHP).
   ```python
   # Vulnerable
   query = "SELECT * FROM users WHERE username='" + username + "'"
   
   # Secure (parameterized)
   query = "SELECT * FROM users WHERE username=?"
   cursor.execute(query, (username,))
   ```

2. **XSS Defense**: HTML form accepts user comment. Show output encoding to prevent XSS.
   ```python
   import html
   safe_comment = html.escape(user_comment)  # < becomes &lt;
   ```

3. **CSRF Token**: Implement CSRF protection in form submission. Show token generation, embedding, and validation.
   - Server: Generate token, store in session
   - Form: Include hidden field `<input type="hidden" name="csrf_token" value="...">`
   - Validation: Compare submitted token with session token

4. **CSP Header**: Write CSP header to allow scripts only from same origin and cdn.example.com; block inline scripts.
   ```
   Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.example.com; object-src 'none'
   ```

5. **JWT Validation**: List steps to validate JWT token.
   1. Check signature (verify with public key/secret)
   2. Check expiration (exp > current_time)
   3. Check issuer (iss matches expected)
   4. Check audience (aud contains client_id)
   5. Check not-before (nbf < current_time)

6. **IDOR Prevention**: API endpoint `/api/orders/{orderId}` vulnerable to IDOR. How to fix?
   - Query: `SELECT * FROM orders WHERE id=? AND user_id=?`
   - Check: Verify logged-in user owns the order

7. **Rate Limiting**: Design rate limiting for login endpoint (5 attempts per 5 minutes per IP).
   - Redis: Store counter per IP; increment on attempt; expire after 5 minutes
   - Check: If counter > 5, return 429 Too Many Requests

8. **Dependency Vulnerability**: npm audit shows critical vulnerability in package X. Steps to remediate?
   1. Check if exploitable in your usage
   2. npm audit fix (auto-update)
   3. If no fix available, find alternative package or apply workaround
   4. Update SBOM; document risk acceptance if no fix

9. **Container Security**: Dockerfile uses `FROM ubuntu:latest` and runs as root. List 3 security improvements.
   - Use specific version: `FROM ubuntu:22.04`
   - Add non-root user: `RUN useradd -m appuser` then `USER appuser`
   - Scan image: `trivy image myapp:latest`

10. **OWASP Top 10 Classification**: Classify these vulnerabilities:
    - User can change `user_id` in POST body to access other accounts: **A01 Broken Object Level Authorization (BOLA)**
    - No limit on API requests; attacker floods endpoint: **A04 Unrestricted Resource Consumption**
    - Application shows database error with table name: **A05 Security Misconfiguration**

11. **Indian IT Act**: Web application defaced; attacker modified content. Which IT Act section applies?
    - **Section 43(b)**: Unauthorized download, copying, extraction of data
    - **Section 66**: Hacking; imprisonment up to 3 years

12. **CERT-In Reporting**: Security vulnerability discovered in web application affecting user data. What are CERT-In obligations?
    - Report within 6 hours of awareness
    - Maintain logs for 180 days (rolling)
    - Include: vulnerability details, affected systems, impact, mitigation

13. **Secure SDLC**: Map security activities to SDLC phases.
    - **Requirements**: Security requirements, compliance mapping
    - **Design**: Threat modeling (STRIDE), secure architecture
    - **Development**: Secure coding, code review, SAST
    - **Testing**: DAST, penetration testing, security testing
    - **Deployment**: Hardening, configuration management
    - **Maintenance**: Patching, monitoring, incident response

14. **API Authentication**: Design authentication for public REST API. Include rate limiting.
    - **Method**: API keys (header: `X-API-Key`)
    - **Storage**: Hash in database (like password)
    - **Rate Limiting**: 1000 requests/hour per API key
    - **Rotation**: Support multiple keys; allow rotation without downtime

15. **GraphQL Query Depth**: Prevent expensive nested queries. Set max depth to 5 levels.
    ```javascript
    const depthLimit = require('graphql-depth-limit');
    const server = new ApolloServer({
      schema,
      validationRules: [depthLimit(5)]
    });
    ```
