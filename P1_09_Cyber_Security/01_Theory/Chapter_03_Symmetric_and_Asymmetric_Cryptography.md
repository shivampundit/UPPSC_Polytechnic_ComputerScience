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

### Symmetric Cryptography Deep Dive

#### Block Cipher Modes Detailed Comparison

**ECB (Electronic Codebook) - DO NOT USE**
- Each block encrypted independently: C_i = E(K, P_i)
- Same plaintext block → same ciphertext block (pattern leakage)
- Famous example: ECB-encrypted penguin image reveals shape
- No IV needed; parallelizable; but fundamentally insecure
- Use case: NONE in modern systems

**CBC (Cipher Block Chaining)**
- C_i = E(K, P_i ⊕ C_{i-1}); C_0 = IV
- IV must be unpredictable (random); reuse leaks XOR of first blocks
- Requires padding (PKCS#7); padding oracle attacks (Vaudenay, BEAST, Lucky13)
- Decryption parallelizable; encryption sequential
- Still widely used (disk encryption, legacy systems) but being phased out

**CTR (Counter Mode)**
- C_i = P_i ⊕ E(K, IV || counter)
- Turns block cipher into stream cipher; no padding needed
- Parallelizable (encryption and decryption); random access
- IV (nonce) must NEVER repeat; nonce reuse → catastrophic: C1⊕C2 = P1⊕P2
- Use case: Disk encryption, network protocols (where authentication handled separately)

**GCM (Galois/Counter Mode) - RECOMMENDED**
- Combines CTR encryption + GMAC authentication
- AEAD: Authenticated Encryption with Associated Data
- Produces ciphertext + authentication tag (128-bit)
- Nonce: typically 96-bit; MUST be unique per (key, nonce) pair
- Nonce reuse is catastrophic: breaks authentication, enables forgery
- Very fast with hardware acceleration (AES-GCM, CLMUL); 10+ GB/s
- Use case: TLS 1.2+, IPsec, SSH, disk encryption (with different key per sector)

**XTS (XEX Tweakable Block Cipher with Ciphertext Stealing)**
- Designed for disk encryption; IEEE P1619 standard
- Tweak = sector number + block offset; prevents copy-paste attacks
- No authentication (performance; corruption detection via filesystem checksums)
- Used in: BitLocker, dm-crypt, FileVault 2

#### Stream Ciphers in Detail

**ChaCha20 (IETF RFC 8439)**
- 256-bit key, 96-bit nonce, 32-bit counter
- 20 rounds of ARX operations (Add-Rotate-XOR)
- Constant-time; no cache-timing vulnerabilities
- 3-4x faster than AES on platforms without AES-NI
- Combined with Poly1305 MAC for AEAD (ChaCha20-Poly1305)
- Used in: TLS 1.3, WireGuard VPN, mobile devices (better battery than AES)

**Salsa20 Family**
- Predecessor to ChaCha; 8, 12, or 20 rounds
- XSalsa20: extended 192-bit nonce
- Used in: NaCl/libsodium crypto library

**Security Considerations**
- Never reuse (key, nonce) pair: leaks keystream
- Counter overflow: 32-bit counter limits message size to 256 GB for ChaCha20
- Bit-flipping attacks: ciphertext manipulation changes plaintext predictably; AEAD prevents this

### Asymmetric Cryptography Advanced

#### RSA Implementation Details

**Key Generation**
1. Choose large primes p, q (≥1024 bits each for 2048-bit RSA)
2. n = p × q (modulus)
3. φ(n) = (p-1)(q-1) (Euler's totient)
4. Choose e (public exponent): typically 65537 (2^16+1); coprime with φ(n)
5. Compute d = e⁻¹ mod φ(n) (private exponent; Extended Euclidean Algorithm)
6. Public key: (n, e); Private key: (n, d) or (p, q, d, d_p, d_q, q_inv) for CRT optimization

**Encryption (PKCS#1 v1.5 vs OAEP)**
- **PKCS#1 v1.5**: Padding scheme; vulnerable to Bleichenbacher attack (1998)
  - Adaptive chosen-ciphertext attack; padding oracle reveals plaintext
  - Still used in legacy systems (TLS 1.0/1.1)
- **OAEP (Optimal Asymmetric Encryption Padding)**: Secure alternative
  - Uses two hash functions; provably secure (random oracle model)
  - Padding: OAEP(M) = MGF1(seed) ⊕ (M||hash) || seed ⊕ MGF1(M||hash)
  - Required for new systems; TLS 1.2+ with RSA key exchange

**Signature (PSS vs PKCS#1 v1.5)**
- **PKCS#1 v1.5 Signatures**: Widely deployed but has theoretical weaknesses
- **PSS (Probabilistic Signature Scheme)**: Provably secure; randomized padding
  - Preferred for new deployments
  - Used in: JWT (RS256), JOSE, modern certificates

**Performance Optimization**
- **Chinese Remainder Theorem (CRT)**: 3-4x faster decryption/signing
  - d_p = d mod (p-1), d_q = d mod (q-1)
  - m_p = c^{d_p} mod p, m_q = c^{d_q} mod q
  - Combine using q_inv = q⁻¹ mod p
- **Blinding**: Prevents timing attacks; randomize input before exponentiation

**Attacks on RSA**
- **Factoring n**: If attacker factors n → recovers p, q → computes d
  - GNFS (General Number Field Sieve): best known; 2048-bit safe for ~2030
- **Small e Attacks**: If e=3 and unpadded m³ < n → recover m by cube root
- **Timing Attacks**: Measure decryption time → infer d bits; mitigated by blinding
- **Coppersmith's Attack**: If partial bits of d known; can recover full d

#### Elliptic Curve Cryptography (ECC) Deep Dive

**Elliptic Curve Mathematics**
- Curve equation: y² = x³ + ax + b (short Weierstrass form)
- Point addition: geometric (line intersects curve at third point) or algebraic formulas
- Scalar multiplication: k·P = P + P + ... + P (k times); efficient via double-and-add
- Discrete Log Problem: Given P and Q=k·P, find k (intractable for large fields)

**Popular Curves**
- **secp256r1 (NIST P-256)**:
  - 256-bit; widely supported (TLS, Bitcoin wallets)
  - Controversy: NIST-selected constants; potential NSA backdoor (unproven)
- **secp256k1**:
  - Used in Bitcoin, Ethereum; a=0 simplifies computation
  - Koblitz curve; not NIST-standard
- **Curve25519 (X25519)**:
  - 255-bit prime field; Montgomery curve
  - Designed for ECDH; constant-time; side-channel resistant
  - Faster than P-256; safer parameter selection (nothing-up-my-sleeve)
  - Used in: Signal, WhatsApp, TLS 1.3
- **Ed25519 (EdDSA)**:
  - Edwards curve (birationally equivalent to Curve25519)
  - Deterministic signatures; 64-byte signature; 32-byte public key
  - Used in: SSH, GPG, Tor, Signal

**ECDH (Elliptic Curve Diffie-Hellman)**
- Alice: generates private a, computes public A = a·G
- Bob: generates private b, computes public B = b·G
- Shared secret: a·B = b·A = ab·G
- Apply KDF (e.g., HKDF) to derive symmetric keys
- Ephemeral ECDH: new (a,b) each session → perfect forward secrecy

**ECDSA (Elliptic Curve Digital Signature Algorithm)**
- Signature: (r, s) where r = (k·G)_x mod n, s = k⁻¹(H(m) + r·d) mod n
- k must be random and unique per signature; k reuse breaks private key d
  - Sony PS3 hack (2010): reused k → private key recovered
- Verification: u₁ = H(m)·s⁻¹, u₂ = r·s⁻¹; check u₁·G + u₂·Q == r
- Vulnerable to timing attacks if not constant-time

**EdDSA Advantages over ECDSA**
- Deterministic nonce: k = H(private_key_suffix || message); no randomness needed
- Immune to k reuse attacks
- Constant-time by design; side-channel resistant
- Collision-resistant hash (SHA-512) eliminates hash collision concerns
- Batch verification: verify multiple signatures efficiently

### Key Management Best Practices

**Key Generation**
- Use CSPRNG: /dev/urandom (Linux), CryptGenRandom (Windows), BCryptGenRandom
- Sufficient entropy: measure with /proc/sys/kernel/random/entropy_avail
- Key stretching for passwords: PBKDF2, bcrypt, scrypt, Argon2
- Hardware RNG: Intel RDRAND, TPM, HSM for high-security

**Key Storage**
- **Software**:
  - Encrypted keystores: PKCS#12 (.p12), Java KeyStore (.jks)
  - OS keychains: Windows DPAPI, macOS Keychain, Linux gnome-keyring
  - Avoid plaintext files; filesystem permissions (chmod 600)
- **Hardware**:
  - **TPM (Trusted Platform Module)**: On-chip; seal keys to PCR values; Windows BitLocker
  - **HSM (Hardware Security Module)**: Tamper-resistant; FIPS 140-2 Level 3+; Thales, Gemalto
  - **Secure Enclave**: Apple T2/M1; stores private keys; crypto operations inside enclave
  - **YubiKey/Smart Cards**: Personal HSM; PKCS#11 interface

**Key Rotation and Lifecycle**
- **Rotation Period**: 1-2 years for long-term keys; 90 days for TLS certificates (Let's Encrypt)
- **Versioning**: Support multiple key versions during rollover
- **Destruction**: Cryptographic erase (overwrite multiple times); HSM zeroization

**Key Distribution**
- **Manual**: Out-of-band verification (phone, in-person); fingerprint/hash comparison
- **Automated**: PKI (certificates), TOFU (Trust On First Use - SSH), key servers (PGP)
- **Key Encapsulation**: Wrap symmetric key with recipient's public key (hybrid encryption)

### Hybrid Encryption (Best Practice)

**Motivation**
- Asymmetric: slow, key size limits message size
- Symmetric: fast, unlimited message size
- Combine: use asymmetric to exchange symmetric key; encrypt data with symmetric

**TLS Handshake Example (TLS 1.3 simplified)**
1. Client → Server: ClientHello (supported ciphers, key share - ECDHE public key)
2. Server → Client: ServerHello (chosen cipher, key share), Certificate, CertificateVerify, Finished
3. Derive shared secret via ECDHE; apply HKDF → traffic keys
4. Encrypt application data with ChaCha20-Poly1305 or AES-GCM
5. Result: Perfect Forward Secrecy (ephemeral ECDHE), authenticated (certificate), fast bulk encryption (symmetric)

**PGP/GPG Hybrid**
- Generate random session key (256-bit AES key)
- Encrypt message with AES-256-CFB (or GCM)
- Encrypt session key with recipient's RSA/ECC public key (OAEP)
- Attach encrypted session key to encrypted message
- Recipient: decrypt session key with private key → decrypt message with session key

### Advanced Attack Scenarios

**Padding Oracle Attacks (CBC Mode)**
- Attacker manipulates ciphertext, observes error messages
- "Padding valid" vs "padding invalid" leaks information
- Iteratively recover plaintext byte-by-byte
- Real-world: BEAST (2011), Lucky13 (2013), POODLE (2014)
- Mitigation: Use AEAD (GCM), constant-time padding validation, encrypt-then-MAC

**Nonce Reuse Attacks**
- **CTR mode**: C₁⊕C₂ = (P₁⊕K)⊕(P₂⊕K) = P₁⊕P₂ (keystream cancels)
- **GCM**: Nonce reuse leaks authentication key H; attacker can forge tags
- Real-world: HTTPS certificates (duplicate serial+signature due to VM cloning)
- Mitigation: Generate nonces from counter (deterministic) or CSPRNG; never reuse

**Side-Channel Attacks**
- **Timing**: Measure execution time → infer key-dependent branches
  - RSA: varying exponentiation time reveals d bits
  - AES: cache-timing attacks on T-table lookups
  - Mitigation: Constant-time algorithms; blinding (RSA)
  
- **Power Analysis**: Measure power consumption during crypto operations
  - DPA (Differential Power Analysis): correlate power traces with key hypotheses
  - Used against smart cards, IoT devices
  - Mitigation: Hardware countermeasures (noise injection, balanced logic)
  
- **Electromagnetic (EM)**: Capture EM emissions
  - Non-invasive; can be done at distance
  - Mitigation: Shielding, randomization

**Fault Injection Attacks**
- Induce errors (voltage glitch, laser, clock manipulation)
- Differential Fault Analysis (DFA): compare correct vs faulty ciphertext
- Bellcore attack on RSA-CRT: single fault → factor n
- Mitigation: Redundant computation, error detection

### Government Exam Focus

**CGEIT/CISA Cryptography Topics**
- Key management lifecycle (generation, distribution, storage, rotation, destruction)
- Data classification and corresponding encryption requirements
- Compliance: PCI-DSS (protect cardholder data), HIPAA (PHI encryption), GDPR (encryption as safeguard)

**Indian Context**
- **IT Act 2000, Section 3**: Legal recognition of electronic records
- **IT Act 2000, Section 3A**: Electronic signature on documents
- **IT (Amendment) Act 2008**: Introduced electronic signatures (not just digital signatures)
- **CCA (Controller of Certifying Authorities)**: Regulates CAs; ensures compliance
- **Licensed CAs in India**: eMudhra, Sify, NCode, TCS, Capricorn; issue DSC
- **Classes of DSC**:
  - Class 1: Basic email identity; minimal verification
  - Class 2: Business transactions; identity verified against database
  - Class 3: E-commerce, e-tendering; in-person verification; highest assurance
- **Aadhaar-based e-Sign**: Simplified digital signing; OTP to Aadhaar mobile
- **Applications**: GST filing, MCA21 (company filings), e-procurement, income tax

## Exam Tips for Government Exams
- **Compare Modes**: Create table: ECB/CBC/CTR/GCM with properties (parallelizable, needs IV, padding, authenticated)
- **RSA Calculation**: Practice small examples (p=11, q=13, e=7); encrypt, decrypt, sign, verify
- **Attack Classification**: Cryptanalytic (mathematical) vs Implementation (side-channel) vs Protocol (MITM, downgrade)
- **Standards**: Memorize key sizes (AES-256, RSA-2048/3072, ECC-256); TLS 1.3 requirements
- **Indian Laws**: IT Act sections, DSC classes, CCA role, licensed CAs

## Practice Questions for Government Exams

1. **Mode Comparison**: Fill the table with ✓/✗:
   | Mode | Parallelizable (Enc) | Parallelizable (Dec) | Needs IV | Padding | Authenticated |
   |------|---------------------|---------------------|----------|---------|---------------|
   | ECB  | ?                   | ?                   | ?        | ?       | ?             |
   | CBC  | ?                   | ?                   | ?        | ?       | ?             |
   | CTR  | ?                   | ?                   | ?        | ?       | ?             |
   | GCM  | ?                   | ?                   | ?        | ?       | ?             |

2. **RSA Toy Problem**: Given p=17, q=19, e=5, message m=123:
   a) Calculate n, φ(n), d
   b) Encrypt: c = m^e mod n
   c) Decrypt: m' = c^d mod n
   d) If attacker factors n, show how to compute d

3. **ECDH Key Exchange**: Alice's private: a=6, Bob's private: b=15, Generator G on curve.
   - Alice computes A = 6G, Bob computes B = 15G
   - Show that shared secret is the same: a·B = b·A = 90G

4. **Nonce Reuse**: System encrypts two messages with AES-CTR using same (key, nonce):
   - C₁ = P₁ ⊕ KeyStream, C₂ = P₂ ⊕ KeyStream
   - Attacker has C₁, C₂, P₁. Show how to recover P₂.
   - Answer: C₁⊕C₂ = P₁⊕P₂ → P₂ = P₁⊕C₁⊕C₂

5. **Certificate Validation**: List steps to validate a TLS certificate chain:
   a) Check certificate dates (notBefore, notAfter)
   b) Verify signature of end-entity cert using intermediate CA public key
   c) Repeat up the chain to trusted root CA
   d) Check hostname matches Subject Alternative Name (SAN)
   e) Check revocation status (OCSP/CRL)
   f) Verify key usage extensions (e.g., Digital Signature, Key Encipherment)

6. **DSC in India**: A company wants to file GST returns electronically. Which class of Digital Signature Certificate is required? Who issues it? What verification is needed?
   - Answer: Class 2 or Class 3 DSC; issued by licensed CAs (eMudhra, Sify, etc.); requires identity verification against database (Class 2) or in-person (Class 3)

7. **Hybrid Encryption**: Design a system to securely email a 10 MB file to a recipient:
   a) Generate random 256-bit AES key
   b) Encrypt file with AES-256-GCM (fast, authenticated)
   c) Encrypt AES key with recipient's RSA-2048 public key (OAEP padding)
   d) Send encrypted file + encrypted AES key
   e) Recipient: decrypt AES key with RSA private key → decrypt file with AES

8. **Forward Secrecy**: Explain why TLS 1.3 removed static RSA key exchange. What advantage does ephemeral ECDHE provide?
   - Static RSA: compromise of server's private key allows decryption of all past sessions (if recorded)
   - Ephemeral ECDHE: new key pair each session; past sessions remain secure even if long-term key compromised

9. **Attack Scenario**: Web application uses CBC mode with PKCS#7 padding. Error messages differ for "padding invalid" vs "MAC invalid". How can attacker exploit this?
   - Padding oracle attack (Vaudenay): manipulate ciphertext, observe padding errors, recover plaintext byte-by-byte
   - Mitigation: Use AEAD (GCM), constant-time validation, encrypt-then-MAC

10. **Key Size Selection**: Organization needs 20-year security for encrypted data. Current compute power: 2^90 operations feasible. Select appropriate key sizes for AES, RSA, ECC.
    - AES: 256-bit (128-bit sufficient for 20 years, but 256-bit for margin)
    - RSA: 3072-bit (2048-bit borderline; 3072-bit safe to 2030)
    - ECC: 256-bit (equivalent to ~3072-bit RSA)

