# Chapter 03: Symmetric & Asymmetric Cryptography — MCQs

1) ECB mode should be avoided because:
- A. It is too slow
- B. It reveals patterns due to identical block encryption
- C. It requires padding
- D. It uses IVs
- Answer: B — Deterministic per block leaks structure.

2) GCM provides:
- A. Confidentiality only
- B. Integrity only
- C. Authenticated encryption (confidentiality + integrity)
- D. Key exchange
- Answer: C — AEAD mode.

3) Forward secrecy is achieved via:
- A. Static RSA keys only
- B. Ephemeral Diffie–Hellman (ECDHE/DHE) per session
- C. Long-term symmetric keys
- D. Hash functions
- Answer: B — Compromise of long-term keys doesn’t expose past sessions.

4) Proper IV/nonce usage requires:
- A. Reusing nonces for convenience
- B. Unique nonces per encryption; random/CTR-safe generation
- C. Hardcoding IVs
- D. No IVs in CBC
- Answer: B — Reuse breaks security for many modes.

5) RSA vs ECC trade-off:
- A. RSA always faster
- B. ECC achieves equivalent security with smaller keys and often better performance
- C. ECC is deprecated
- D. RSA uses less CPU
- Answer: B — Efficiency with modern curves.

6) Padding oracle attacks target:
- A. CTR mode
- B. CBC with improper error handling
- C. GCM only
- D. MACs
- Answer: B — Leaks validity of padding across requests.

7) TLS client authentication uses:
- A. Server certificates only
- B. Client certificates to authenticate the client to server
- C. MACs only
- D. No certificates
- Answer: B — Mutual TLS for client identity.

8) HSMs are used to:
- A. Store keys securely and perform crypto operations in tamper-resistant hardware
- B. Replace TLS
- C. Provide hashing only
- D. Avoid randomness
- Answer: A — Hardware-backed key protection.

9) ChaCha20-Poly1305 is preferred because:
- A. It’s slower than AES-GCM
- B. It’s robust on devices without AES acceleration and provides AEAD
- C. It uses RSA
- D. It requires CBC
- Answer: B — Fast on general CPUs; secure AEAD.

10) Certificate validation must include:
- A. Only expiration check
- B. Chain of trust, signature validation, validity period, hostname match, and revocation checks (where applicable)
- C. Only hostname
- D. Only issuer name
- Answer: B — Comprehensive validation.
