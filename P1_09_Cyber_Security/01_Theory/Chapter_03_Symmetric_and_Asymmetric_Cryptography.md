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

## Advanced Topics

### TLS/SSL Deep Dive
- **TLS 1.3 Improvements**: 0-RTT handshake; removed legacy ciphers (RC4, 3DES, MD5/SHA-1 signatures); mandatory Perfect Forward Secrecy (PFS); encrypted Server Hello
- **Cipher Suites**: TLS_AES_256_GCM_SHA384; order of preference; server vs client preference
- **Certificate Pinning**: hard-code expected cert/public key; prevents CA compromise; HPKP (deprecated) → Expect-CT
- **SNI (Server Name Indication)**: virtual hosting; reveals hostname in cleartext (ESNI/ECH in draft)

### Authenticated Encryption Advanced
- **GCM (Galois/Counter Mode)**: CTR for encryption + GMAC for authentication; nonce reuse catastrophic (breaks authentication)
- **ChaCha20-Poly1305**: stream cipher + MAC; software-efficient; IETF standard (RFC 8439); used in TLS 1.3, WireGuard
- **Nonce-Misuse Resistance**: AES-GCM-SIV, XChaCha20-Poly1305; tolerate nonce reuse (degraded security but not catastrophic)
- **Associated Data (AD)**: authenticated but not encrypted (e.g., packet headers)

### Elliptic Curve Cryptography Details
- **Curves**: NIST P-256/P-384 (widely supported), Curve25519 (fast, safe), secp256k1 (Bitcoin)
- **X25519 (ECDH)**: key exchange; Montgomery curve; constant-time; side-channel resistant
- **Ed25519 (EdDSA)**: signatures; deterministic nonce; no hash collisions; batch verification
- **Curve selection**: avoid weak curves (secp256r1 controversy); prefer Curve25519/448

### Diffie-Hellman & Forward Secrecy
- **Ephemeral DH (DHE/ECDHE)**: new key pair each session; past sessions safe if long-term key compromised
- **Static DH**: reuses server key; no forward secrecy; deprecated in TLS 1.3
- **MITM Prevention**: authenticate DH exchange via certificates/signatures

### RSA Vulnerabilities & Mitigations
- **Padding**: PKCS#1 v1.5 (vulnerable to Bleichenbacher attack) → OAEP (Optimal Asymmetric Encryption Padding)
- **Signature Padding**: PSS (Probabilistic Signature Scheme) preferred
- **Side-Channel Attacks**: timing attacks on modular exponentiation; constant-time implementations; blinding
- **Key Size Evolution**: 1024-bit deprecated; 2048-bit minimum; 3072-4096-bit for long-term

### Post-Quantum Cryptography (PQC)
- **Threat**: Shor's algorithm breaks RSA/ECC/DH on quantum computers
- **NIST PQC Standards (2024)**: Kyber (lattice-based KEM), Dilithium (lattice-based signatures), SPHINCS+ (hash-based signatures)
- **Hybrid Approaches**: combine classical (ECC) + PQC; transition strategy
- **Timeline**: NIST recommends migration by 2030; browsers/TLS experimenting now

### Key Exchange Protocols
- **SIGMA (Basis for IKEv2)**: signed DH; identity protection
- **Noise Protocol Framework**: customizable handshake patterns; used in WireGuard
- **SPAKE2**: password-authenticated key exchange (PAKE); resistant to dictionary attacks
- **SRP (Secure Remote Password)**: zero-knowledge proof-based; never sends password

### Implementation Pitfalls
- **Timing Attacks**: variable-time operations leak key bits; use constant-time primitives
- **Random Number Generation**: weak RNG breaks crypto; seed entropy properly; /dev/urandom, CryptGenRandom
- **Nonce/IV Reuse**: GCM nonce reuse → authentication forgery; CTR IV reuse → plaintext XOR leakage
- **Downgrade Attacks**: POODLE, FREAK, Logjam; mitigate with TLS_FALLBACK_SCSV, disable old protocols

