# Chapter 04: Hashing, Integrity & Authentication — MCQs

1) Which property is essential for a cryptographic hash?
- A. Reversibility
- B. Collision resistance
- C. Requires a secret key
- D. Deterministic randomness
- Answer: B — Hard to find two inputs with same output.

2) HMAC provides:
- A. Integrity only
- B. Integrity and authenticity with a shared key
- C. Confidentiality
- D. Non-repudiation
- Answer: B — MAC with hash and secret.

3) Password storage best practice uses:
- A. Plain hashes like SHA-1
- B. Fast hash functions
- C. Slow, salted KDFs (bcrypt/scrypt/Argon2)
- D. Symmetric encryption
- Answer: C — Resist brute force by cost and salt.

4) Salts in password hashing:
- A. Must be secret
- B. Prevent rainbow table attacks by making hashes unique
- C. Reduce computation cost
- D. Replace passwords
- Answer: B — Unique per credential, stored with hash.

5) Challenge–response authentication prevents:
- A. Eavesdropping
- B. Replay attacks by using nonces
- C. Malware
- D. DoS
- Answer: B — Fresh challenge each time.

6) Multi-factor authentication (MFA) uses:
- A. Multiple passwords
- B. Two or more of: something you know/have/are
- C. Only biometrics
- D. Only tokens
- Answer: B — Combine factors for stronger auth.

7) Digital signatures provide:
- A. Confidentiality
- B. Integrity, authenticity, and non-repudiation
- C. Availability
- D. Anonymity
- Answer: B — Verified origin, tamper detection.

8) A secure session cookie should be:
- A. HttpOnly, Secure, SameSite
- B. Plaintext, AnySite
- C. Writable by JS always
- D. No attributes
- Answer: A — Reduce XSS/CSRF risk.

9) Account lockout policy helps against:
- A. SQL injection
- B. Brute-force login attempts
- C. XSS
- D. CSRF
- Answer: B — Limit repeated failed logins.

10) Time-based OTPs (TOTP) rely on:
- A. Public-key cryptography
- B. Shared secret + time counter
- C. Hash collisions
- D. Certificates
- Answer: B — Generate codes from secret and time.

**Q11.** Argon2 password hashing advantages:
- A. Fast and insecure
- B. Memory-hard; GPU-resistant; configurable cost (time, memory, parallelism); winner PHC 2015
- C. No salt
- D. Deprecated
- **Correct Answer:** B  
- **Explanation:** Argon2 designed to resist brute-force on modern hardware (GPUs, ASICs).

**Q12.** WebAuthn/FIDO2 authentication:
- A. Password-based
- B. Phishing-resistant; public-key crypto; hardware tokens (YubiKey) or biometrics
- C. SMS OTP
- D. Weak MFA
- **Correct Answer:** B  
- **Explanation:** WebAuthn eliminates shared secrets; strong authentication standard.

**Q13.** OAuth 2.0 Authorization Code flow with PKCE:
- A. For server-side only
- B. For mobile/SPA; Proof Key for Code Exchange prevents authorization code interception
- C. No security
- D. Deprecated
- **Correct Answer:** B  
- **Explanation:** PKCE (RFC 7636) secures OAuth for public clients without client secret.

**Q14.** OIDC (OpenID Connect) adds to OAuth 2.0:
- A. Nothing
- B. Authentication layer; ID token (JWT) with user claims; UserInfo endpoint
- C. Only authorization
- D. Slower performance
- **Correct Answer:** B  
- **Explanation:** OIDC extends OAuth 2.0 with identity/authentication capabilities.

**Q15.** JWT (JSON Web Token) signature algorithms:
- A. No signing
- B. HS256 (HMAC-SHA256 symmetric), RS256 (RSA-SHA256 asymmetric), ES256 (ECDSA)
- C. Only plaintext
- D. MD5
- **Correct Answer:** B  
- **Explanation:** JWTs signed to prevent tampering; verify signature before trusting claims.

**Q16.** JWT vulnerability: alg=none bypass:
- A. Not a real issue
- B. Attacker sets alg=none; if not validated, signature check skipped
- C. Recommended practice
- D. No impact
- **Correct Answer:** B  
- **Explanation:** Always validate algorithm field and reject alg=none.

**Q17.** Session fixation attack:
- A. User chooses session ID
- B. Attacker sets victim's session ID before login; gains access after victim authenticates
- C. No threat
- D. Only affects cookies
- **Correct Answer:** B  
- **Explanation:** Mitigate by regenerating session ID after authentication.

**Q18.** CSRF token (synchronizer token pattern):
- A. Optional security
- B. Random token in form/session; server validates; prevents cross-site request forgery
- C. Only for APIs
- D. No benefit
- **Correct Answer:** B  
- **Explanation:** CSRF tokens ensure requests originate from legitimate user actions.

**Q19.** Kerberos ticket types:
- A. Only one ticket
- B. TGT (Ticket Granting Ticket) from AS; Service Ticket from TGS
- C. No tickets
- D. Passwords only
- **Correct Answer:** B  
- **Explanation:** Kerberos uses tickets for SSO; TGT enables service ticket requests.

**Q20.** Biometric authentication FAR vs FRR:
- A. No tradeoff
- B. False Accept Rate vs False Reject Rate; adjust threshold for security vs usability
- C. Both always zero
- D. Only one metric
- **Correct Answer:** B  
- **Explanation:** Biometric systems balance false accepts (security risk) vs false rejects (UX impact).
