# Chapter 03: Symmetric & Asymmetric Cryptography

## Objectives
- Understand symmetric ciphers and modes of operation
- Learn asymmetric algorithms and key exchange fundamentals
- Recognize key management and common pitfalls

## Theory
### Symmetric Cryptography
- Block Ciphers: AES-128/192/256
- Modes: ECB (do not use), CBC (IV; padding; vulnerable to padding oracles), CTR (stream-like), GCM (AEAD: confidentiality + integrity)
- Stream Ciphers: ChaCha20; fast and suitable for constrained devices
- Key Management: generation, storage (HSM), rotation, distribution

### Asymmetric Cryptography
- RSA: encryption/signature; depends on integer factorization hardness
- Diffie–Hellman: key agreement; ephemeral DH for forward secrecy
- ECC: ECDSA, ECDH; shorter keys, better performance
- Certificates and TLS: server auth via certs; client auth optional

### Pitfalls & Best Practices
- Avoid weak modes (ECB); use AEAD (GCM/ChaCha20-Poly1305)
- Use strong randomness; unique nonces/IVs per encryption
- Prefer forward secrecy (ECDHE) in protocols
- Validate certificates and hostname; check revocation when applicable

## Key Terms
- AES, GCM, CTR, Padding oracle
- RSA, DH, ECC, ECDSA, ECDH, Forward secrecy
- HSM, Nonce, IV, AEAD

## Quick Revision
- AEAD modes provide authenticity + confidentiality
- Forward secrecy protects past sessions if keys leak
- ECC achieves equivalent security with smaller keys

## Exam Tips
- Draw TLS handshake highlighting ECDHE and certificate validation
- Compare CBC vs GCM in terms of security properties
- Explain RSA vs ECC trade-offs

## Practice Questions
1. Choose appropriate cipher/mode for secure messaging and justify.
2. Explain forward secrecy and how ECDHE achieves it.
3. Describe padding oracle attacks and mitigations.
4. Compare RSA and ECC in performance and key sizes.
5. Outline key rotation policy and storage recommendations.
