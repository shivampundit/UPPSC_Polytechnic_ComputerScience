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
