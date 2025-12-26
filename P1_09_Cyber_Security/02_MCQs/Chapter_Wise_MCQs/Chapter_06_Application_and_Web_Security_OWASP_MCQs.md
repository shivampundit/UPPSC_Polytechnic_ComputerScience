# Chapter 06: Application & Web Security (OWASP) — MCQs

1) Prevent SQL injection by:
- A. Escaping only
- B. Parameterized queries/prepared statements
- C. Client‑side validation
- D. String concatenation
- Answer: B — Use bind parameters.

2) XSS mitigation includes:
- A. Output encoding and Content Security Policy
- B. Only input validation
- C. Disabling TLS
- D. Using MD5
- Answer: A — Encode output and set CSP.

3) CSRF defense commonly uses:
- A. Long passwords
- B. Synchronizer tokens and SameSite cookies
- C. HTTP only
- D. Client‑side JS
- Answer: B — Per‑request tokens and cookie flags.

4) Sensitive data exposure reduces via:
- A. Plain HTTP
- B. Strong TLS, secure storage (encryption), and minimal retention
- C. Hiding endpoints
- D. Obfuscation only
- Answer: B — Protect at rest and in transit.

5) Authentication weaknesses include:
- A. Strong password policies
- B. Default credentials, weak password storage, missing MFA
- C. TLS versions
- D. CSP headers
- Answer: B — Common auth pitfalls.

6) Insecure deserialization can cause:
- A. SQL errors only
- B. RCE if attacker controls serialized data
- C. Better performance
- D. Stronger TLS
- Answer: B — Validate/whitelist types, use safe formats.

7) SSRF attacks target:
- A. Internal services via server‑side requests
- B. Browser only
- C. DNS caching
- D. Client‑side scripts
- Answer: A — Restrict outbound requests and metadata endpoints.

8) Rate limiting helps against:
- A. DoS/brute force by controlling request frequency
- B. SQL injection
- C. XSS
- D. CSRF
- Answer: A — Protect resources.

9) SAST vs DAST:
- A. SAST = dynamic; DAST = static
- B. SAST = static code analysis; DAST = dynamic runtime testing
- C. Both dynamic
- D. Both static
- Answer: B — Complementary testing approaches.

10) Secure headers include:
- A. X‑Frame‑Options, X‑Content‑Type‑Options, Referrer‑Policy, HSTS
- B. Only Content‑Length
- C. ETag
- D. Server
- Answer: A — Harden browser behavior.

**Q11.** OWASP Top 10 2021 #1 is:
- A. XSS
- B. Broken Access Control (IDOR, missing function-level checks)
- C. Logging failures
- D. Injection
- **Correct Answer:** B  
- **Explanation:** Access control flaws most prevalent; enforce checks on every request.

**Q12.** SQL Injection mitigation:
- A. Only input filtering
- B. Parameterized queries/prepared statements; ORM; least privilege DB accounts
- C. No prevention
- D. Only client-side validation
- **Correct Answer:** B  
- **Explanation:** Prepared statements separate code from data; prevent injection.

**Q13.** CSP (Content Security Policy) directive script-src 'self':
- A. Allows all scripts
- B. Only allows scripts from same origin; blocks inline scripts
- C. No restrictions
- D. Only external scripts
- **Correct Answer:** B  
- **Explanation:** CSP restricts script sources to prevent XSS.

**Q14.** CSRF (Cross-Site Request Forgery) defense:
- A. No defenses exist
- B. Anti-CSRF tokens, SameSite cookies (Strict/Lax), verify Origin/Referer
- C. Only HTTPS
- D. Only rate limiting
- **Correct Answer:** B  
- **Explanation:** CSRF defenses ensure requests originate from legitimate user actions.

**Q15.** SAST (Static Application Security Testing):
- A. Tests running app
- B. Analyzes source code for vulnerabilities without execution
- C. Only manual review
- D. No automation
- **Correct Answer:** B  
- **Explanation:** SAST finds bugs early in SDLC; tools: SonarQube, Checkmarx.

**Q16.** DAST (Dynamic Application Security Testing):
- A. Analyzes source code
- B. Tests running application; black-box approach; finds runtime issues
- C. No testing
- D. Only code review
- **Correct Answer:** B  
- **Explanation:** DAST simulates attacks on live app; tools: OWASP ZAP, Burp Suite.

**Q17.** SCA (Software Composition Analysis):
- A. No dependency tracking
- B. Scans open-source/third-party dependencies for known vulnerabilities
- C. Only code quality
- D. No automation
- **Correct Answer:** B  
- **Explanation:** SCA identifies vulnerable libraries; tools: Snyk, Dependabot, Black Duck.

**Q18.** API rate limiting purpose:
- A. Slow down all requests
- B. Prevent abuse/DoS; enforce quotas per user/key; return 429 Too Many Requests
- C. No benefit
- D. Only for internal APIs
- **Correct Answer:** B  
- **Explanation:** Rate limiting protects API availability and prevents resource exhaustion.

**Q19.** SSRF (Server-Side Request Forgery) attack:
- A. Client-side only
- B. Attacker makes server request internal/external resources; access cloud metadata, internal services
- C. No risk
- D. Only XSS
- **Correct Answer:** B  
- **Explanation:** SSRF exploits server to access restricted resources; mitigate via URL whitelisting.

**Q20.** Security headers: HSTS (Strict-Transport-Security):
- A. Optional HTTP
- B. Enforces HTTPS; max-age; includeSubDomains; preload; prevents downgrade
- C. Disables TLS
- D. No benefit
- **Correct Answer:** B  
- **Explanation:** HSTS protects against SSL stripping and enforces encrypted connections.
