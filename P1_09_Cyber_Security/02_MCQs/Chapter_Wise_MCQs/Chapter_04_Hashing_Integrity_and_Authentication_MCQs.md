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
