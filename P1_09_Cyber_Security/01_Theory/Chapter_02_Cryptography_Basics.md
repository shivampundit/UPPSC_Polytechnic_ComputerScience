# Chapter 02: Cryptography Basics

## Objectives
- Learn cryptography goals and basic building blocks
- Distinguish classical vs modern cryptography and Kerckhoffs’s principle
- Understand primitives: symmetric/asymmetric, hash, MAC, randomness

## Theory
### Goals & Concepts
- Confidentiality, Integrity, Authenticity, Non-repudiation
- Kerckhoffs’s Principle: system security should rely on key secrecy, not algorithm secrecy
- Confusion & Diffusion (Shannon): obfuscate relationships; spread influence across ciphertext

### Classical vs Modern
- Classical: substitution/transposition (Caesar, Vigenère) — insecure today
- Modern: block/stream ciphers, public-key crypto; formal security models

### Primitives
- Symmetric: AES (block), ChaCha20 (stream)
- Asymmetric: RSA, Diffie–Hellman, ECC (keys derived from hard math problems)
- Hash: SHA-2, SHA-3; properties: preimage resistance, second-preimage, collision resistance
- MAC: HMAC; integrity + authenticity with shared key
- Randomness: CSPRNGs; importance of entropy and secure key generation

### PKI Overview
- Certificates, CAs, trust chains; X.509; revocation (CRL/OCSP)

## Key Terms
- Kerckhoffs, Confusion/Diffusion, CSPRNG
- AES, RSA, ECC, DH, HMAC, SHA-2/SHA-3
- PKI, CA, Certificate, OCSP

## Quick Revision
- Rely on strong, public algorithms and secret keys
- Hashes for integrity; MACs add authenticity
- PKI enables scalable trust via certificates and CAs

## Advanced Topics

### Cryptographic Security Models
- **Perfect Secrecy (Shannon)**: ciphertext reveals no information about plaintext; OTP (One-Time Pad) achieves this but impractical (key = message length)
- **Computational Security**: infeasible to break with current resources; time-bound security
- **Security Notions**: IND-CPA (indistinguishability under chosen-plaintext), IND-CCA (chosen-ciphertext), EUF-CMA (existential unforgeability under chosen-message)
- **Provable Security**: reduce algorithm's security to hard problem (e.g., RSA → factoring)

### Modern Cipher Modes & Authenticated Encryption
- **Block Cipher Modes**: ECB (insecure; pattern leakage), CBC (requires IV; padding oracle vulnerability), CTR (parallel; IV reuse breaks security), GCM (AEAD: authenticated encryption with associated data)
- **AEAD Benefits**: GCM, CCM, ChaCha20-Poly1305; single primitive for confidentiality + integrity; prevents tampering
- **Nonce Importance**: never reuse with same key; counter or random; nonce-misuse resistant (AES-SIV)

### Public-Key Cryptography Deep Dive
- **RSA**: Based on factoring; key sizes 2048-4096 bits; OAEP padding for encryption; PSS for signatures; vulnerable to timing attacks if not implemented carefully
- **Diffie-Hellman**: discrete log problem; ephemeral DH (forward secrecy); vulnerable to MITM (needs authentication)
- **ECC (Elliptic Curve)**: smaller keys (256-bit ECC ~ 3072-bit RSA); ECDH, ECDSA; curves: P-256, Curve25519 (Ed25519 for signatures, X25519 for key exchange)
- **Post-Quantum Cryptography**: NIST standardizing lattice-based (Kyber, Dilithium), hash-based, code-based schemes; preparing for quantum computers (Shor's algorithm breaks RSA/ECC)

### Hash Functions & Collision Resistance
- **Properties**: Preimage (given h, hard to find m s.t. H(m)=h), Second Preimage (given m1, hard to find m2≠m1 s.t. H(m1)=H(m2)), Collision (hard to find any m1≠m2 s.t. H(m1)=H(m2))
- **Birthday Attack**: √(2^n) trials for collision on n-bit hash; 2^64 for 128-bit hash
- **SHA Family**: SHA-1 (160-bit; broken), SHA-2 (224/256/384/512-bit; widely used), SHA-3 (Keccak sponge construction; backup for SHA-2)
- **Applications**: HMAC (keyed hash), password hashing (bcrypt, Argon2 with salt + iterations), Merkle trees (blockchain)

### Digital Signatures & Non-Repudiation
- **RSA Signature**: sign = (hash)^d mod n; verify = (signature)^e mod n == hash; PSS padding
- **ECDSA**: smaller signatures; r,s values; k (nonce) reuse breaks private key (Sony PS3 hack)
- **EdDSA (Ed25519)**: deterministic nonce; fast; immune to timing/side-channel attacks
- **Blind Signatures**: signer doesn't see message; e-cash, voting

### Key Management & Entropy
- **Key Generation**: CSPRNG (Cryptographically Secure Pseudo-Random Number Generator); /dev/urandom (Linux), CryptGenRandom (Windows)
- **Entropy Sources**: hardware RNG, environmental noise, user input timing
- **Key Derivation**: PBKDF2, scrypt, Argon2; derive keys from passwords; salt + iterations slow brute-force
- **Key Rotation**: periodic key change; limits exposure if key compromised
- **HSM (Hardware Security Module)**: tamper-resistant; stores keys; performs crypto operations; FIPS 140-2/3 certified

### PKI & Certificate Management
- **X.509 Certificate**: Subject, Issuer, Public Key, Validity, Signature; v3 extensions (SAN, Key Usage)
- **Trust Chain**: Root CA (self-signed) → Intermediate CA → End-Entity Cert; browsers ship with root CA list
- **Revocation**: CRL (Certificate Revocation List; static, large), OCSP (Online Certificate Status Protocol; query CA), OCSP Stapling (server provides timestamped response)
- **Certificate Transparency**: public logs of all certificates; detect rogue/misissued certs
- **Let's Encrypt**: free automated CA; ACME protocol; short-lived certs (90 days)

### Cryptographic Attacks
- **Brute Force**: try all keys; exponential time; key length determines resistance
- **Cryptanalysis**: differential (analyze input-output pairs), linear (linear approximations), side-channel (timing, power, EM)
- **Padding Oracle**: CBC mode; error messages leak decryption status (BEAST, POODLE attacks on TLS)
- **Downgrade Attacks**: force weaker ciphers (FREAK, Logjam); mitigated by TLS 1.3 removing old ciphers

