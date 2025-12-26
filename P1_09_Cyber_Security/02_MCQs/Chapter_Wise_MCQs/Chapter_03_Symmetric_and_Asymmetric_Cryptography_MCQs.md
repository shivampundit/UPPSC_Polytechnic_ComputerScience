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

**Q11.** TLS 1.3 improvements over 1.2:
- A. Slower handshakes
- B. 0-RTT; removed weak ciphers (RC4, 3DES); mandatory PFS; encrypted Server Hello
- C. No changes
- D. Less security
- **Correct Answer:** B  
- **Explanation:** TLS 1.3 streamlines handshake and removes legacy cryptography.

**Q12.** GCM (Galois/Counter Mode) nonce reuse:
- A. No problem
- B. Catastrophic; breaks authentication; leaks key material
- C. Slightly weaker
- D. Recommended
- **Correct Answer:** B  
- **Explanation:** GCM requires unique nonces per encryption; reuse allows forgery.

**Q13.** ChaCha20-Poly1305 is:
- A. Block cipher
- B. Stream cipher (ChaCha20) + MAC (Poly1305); AEAD; software-efficient
- C. Hash function
- D. Key exchange
- **Correct Answer:** B  
- **Explanation:** ChaCha20-Poly1305 used in TLS 1.3, WireGuard; fast on CPUs without AES-NI.

**Q14.** Curve25519 advantages:
- A. Slow and complex
- B. Fast, safe (no timing attacks), 128-bit security; X25519 (ECDH), Ed25519 (EdDSA)
- C. Deprecated
- D. Weak security
- **Correct Answer:** B  
- **Explanation:** Curve25519 designed for performance and security; widely adopted.

**Q15.** Ephemeral Diffie-Hellman (DHE/ECDHE) provides:
- A. No forward secrecy
- B. Perfect Forward Secrecy (PFS); new keys each session; past sessions safe if long-term key leaks
- C. Reuses keys
- D. Slower than static
- **Correct Answer:** B  
- **Explanation:** Ephemeral keys ensure past session confidentiality even if server compromised.

**Q16.** RSA OAEP padding:
- A. Deprecated
- B. Optimal Asymmetric Encryption Padding; prevents chosen-ciphertext attacks (vs PKCS#1 v1.5)
- C. No security
- D. Only for signatures
- **Correct Answer:** B  
- **Explanation:** OAEP addresses vulnerabilities in older RSA padding (Bleichenbacher attack).

**Q17.** Certificate pinning:
- A. Removes security
- B. Hard-codes expected cert/public key; prevents CA compromise/MITM
- C. Only for HTTP
- D. No benefit
- **Correct Answer:** B  
- **Explanation:** Pinning mitigates rogue CA risk but complicates key rotation.

**Q18.** WireGuard VPN uses:
- A. Legacy ciphers
- B. ChaCha20-Poly1305, Curve25519, Noise protocol; fast, simple
- C. No encryption
- D. Complex config
- **Correct Answer:** B  
- **Explanation:** WireGuard modern VPN with minimal attack surface and strong crypto.

**Q19.** Nonce-misuse resistant AEAD:
- A. GCM
- B. AES-GCM-SIV, XChaCha20-Poly1305; tolerate nonce reuse with degraded security
- C. No such schemes
- D. All AEADs
- **Correct Answer:** B  
- **Explanation:** Some AEADs designed to fail gracefully if nonce accidentally reused.

**Q20.** TLS cipher suite format (e.g., TLS_AES_256_GCM_SHA384):
- A. Random naming
- B. Protocol_Cipher_Mode_Hash; specifies all algorithms
- C. Only cipher name
- D. No structure
- **Correct Answer:** B  
- **Explanation:** Cipher suite defines key exchange, encryption, and integrity algorithms.
