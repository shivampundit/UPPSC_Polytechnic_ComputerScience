# Chapter 05: E‑Commerce & Digital Signatures — MCQs

1) Digital signatures ensure:
- A. Confidentiality only
- B. Integrity, authenticity, and non‑repudiation
- C. Availability
- D. Anonymity
- Answer: B — Verifiable origin and integrity.

2) Common signature algorithms:
- A. AES and ChaCha20
- B. RSA and ECDSA
- C. SHA‑256 and SHA‑3
- D. HMAC and HKDF
- Answer: B — Public‑key signature schemes.

3) Non‑repudiation means:
- A. Sender cannot deny having sent the message
- B. Message cannot be read by others
- C. System never fails
- D. Hash cannot collide
- Answer: A — Binding identity to action.

4) SSL/TLS in e‑commerce primarily provides:
- A. Database encryption only
- B. Channel confidentiality and integrity; server authentication
- C. Non‑repudiation
- D. Password hashing
- Answer: B — Protects data in transit.

5) PCI DSS governs:
- A. Software licenses
- B. Cardholder data security and handling
- C. Network bandwidth allocation
- D. OS updates
- Answer: B — Payment card industry data security standard.

6) Tokenization in payments:
- A. Stores raw PAN everywhere
- B. Replaces sensitive card data with non‑sensitive tokens
- C. Is symmetric encryption
- D. Is hashing only
- Answer: B — Limits exposure.

7) 3‑D Secure (e.g., Verified by Visa) adds:
- A. Network encryption
- B. Card‑holder authentication step
- C. Database replication
- D. TLS version upgrade
- Answer: B — Additional auth during payment.

8) Certificate pinning helps to:
- A. Prevent XSS
- B. Detect MITM by binding to expected cert/key
- C. Stop SQL injection
- D. Block CSRF
- Answer: B — Trust only pinned identity.

9) Order of operations for signing:
- A. Encrypt then sign
- B. Hash then sign the digest
- C. Sign then hash
- D. MAC with RSA
- Answer: B — Signature over message digest.

10) OCSP stapling improves:
- A. Client performance and privacy for cert status checking
- B. Key generation
- C. Database scaling
- D. OTP codes
- Answer: A — Server sends signed status.
