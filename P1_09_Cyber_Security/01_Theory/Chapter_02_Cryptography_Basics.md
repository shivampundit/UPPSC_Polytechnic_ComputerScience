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

### Classical Cryptography Deep Dive
- **Substitution Ciphers**:
  - **Caesar Cipher**: Shift by n positions (e.g., ROT13); 26 possible keys; trivially broken
  - **Monoalphabetic Substitution**: Each letter maps to another; 26! permutations but vulnerable to frequency analysis
  - **Polyalphabetic (Vigenère)**: Multiple Caesar shifts using keyword; repeating key pattern exploitable by Kasiski test
  - **Playfair Cipher**: Digraph substitution using 5×5 matrix; improved security but still breakable
  
- **Transposition Ciphers**:
  - **Rail Fence**: Write diagonally, read horizontally; simple pattern
  - **Columnar Transposition**: Write in columns, read in key order; breakable with known/chosen plaintext
  
- **Historical Devices**:
  - **Enigma Machine**: Rotor-based; daily settings; broken by Bletchley Park (Turing, Welchman); cribs and bombes
  - **One-Time Pad (OTP)**: Provably secure (Shannon); impractical (key = message length, never reuse)

### Modern Symmetric Cryptography Details
- **Block Ciphers Structure**:
  - **Feistel Network**: DES structure; split input; multiple rounds; same function for encryption/decryption
  - **Substitution-Permutation Network (SPN)**: AES structure; substitution boxes (S-boxes), permutation boxes (P-boxes)
  - **Key Schedule**: Derive round keys from master key; adds confusion
  
- **DES (Data Encryption Standard)**:
  - 56-bit key (64-bit with parity); 16 rounds; insecure (brute-forceable in hours)
  - 3DES: Apply DES three times; EDE (Encrypt-Decrypt-Encrypt) with 2 or 3 keys; deprecated
  
- **AES (Advanced Encryption Standard - Rijndael)**:
  - Key sizes: 128, 192, 256 bits; 10, 12, 14 rounds respectively
  - Operations: SubBytes (S-box), ShiftRows, MixColumns, AddRoundKey
  - Proven secure; no practical attacks on full AES
  - Hardware support (AES-NI) in modern CPUs for speed
  
- **Stream Ciphers**:
  - **RC4**: Once popular (WEP, early TLS); now broken; biases in keystream
  - **ChaCha20**: Modern; ARX (Add-Rotate-XOR) design; software-efficient; used in TLS 1.3
  - **Salsa20**: Predecessor to ChaCha20; eSTREAM portfolio

### Randomness and Entropy
- **True Random Number Generators (TRNG)**:
  - Hardware-based; thermal noise, quantum phenomena, radioactive decay
  - Examples: Intel RDRAND, /dev/random (Linux, blocks if entropy pool low)
  
- **Pseudo-Random Number Generators (PRNG)**:
  - Deterministic algorithm; seed determines output
  - Not cryptographically secure; predictable if state known
  
- **Cryptographically Secure PRNG (CSPRNG)**:
  - Unpredictable even if internal state partially known
  - Examples: /dev/urandom, Fortuna, HMAC-DRBG, Hash-DRBG
  - Requirements: pass next-bit test, withstand state compromise extension
  
- **Entropy Collection**:
  - System events: keyboard/mouse timing, disk I/O, network packets
  - Importance in key generation: weak entropy → weak keys
  - Example attack: Debian OpenSSL bug (2006-2008); predictable PRNG → only 32,768 possible SSH keys

### Digital Certificates and Trust Models
- **Certificate Contents**:
  - Version, Serial Number, Signature Algorithm
  - Issuer DN (Distinguished Name), Subject DN
  - Subject Public Key Info (algorithm, key)
  - Validity period (Not Before, Not After)
  - Extensions (v3): Subject Alternative Name, Key Usage, Extended Key Usage, CRL Distribution Points
  
- **Certificate Chains**:
  - Root CA → Intermediate CA(s) → End-Entity Certificate
  - Path validation: check signatures, validity dates, revocation status
  - Trust anchors: browsers ship with ~150 root CA certificates
  
- **Certificate Revocation**:
  - **CRL (Certificate Revocation List)**: Signed list of revoked cert serial numbers; published periodically; can grow large
  - **OCSP (Online Certificate Status Protocol)**: Real-time query to CA; responds Good/Revoked/Unknown; privacy concern (CA knows which sites you visit)
  - **OCSP Stapling**: Server queries OCSP, caches signed response, includes in TLS handshake; privacy-preserving
  - **CRLSet/OneCRL**: Browser-maintained small lists of critical revocations
  
- **Alternative Trust Models**:
  - **Web of Trust (PGP/GPG)**: Decentralized; users sign each other's keys; trust transitivity
  - **Certificate Transparency (CT)**: Public append-only logs; monitors for misissued certs; required for Extended Validation (EV) certs
  - **DANE (DNS-Based Authentication of Named Entities)**: TLSA records in DNSSEC; bind cert to domain name

### Cryptographic Standards and Compliance
- **FIPS 140-2/3 (Federal Information Processing Standards)**:
  - Levels 1-4 (1=software, 4=physical protection)
  - Approved algorithms (AES, SHA-2, RSA, ECDSA); mandates for US government
  - Hardware Security Modules (HSMs) must be FIPS certified
  
- **NIST Recommendations**:
  - Key lengths: symmetric ≥128-bit, RSA ≥2048-bit, ECC ≥256-bit
  - Transitioning to SHA-256+ (SHA-1 deprecated)
  - Post-Quantum Cryptography standardization (Kyber, Dilithium, SPHINCS+)
  
- **Common Criteria (ISO/IEC 15408)**:
  - Evaluation Assurance Levels (EAL1-EAL7); EAL4+ typical for commercial products
  - Protection Profiles define security requirements for product categories
  
- **PCI-DSS Cryptography Requirements**:
  - Encrypt cardholder data in transit (TLS 1.2+) and at rest
  - Strong cryptography defined: minimum key lengths, approved algorithms
  - Key management: generation, distribution, storage, rotation, destruction

### Government Exam Perspective
- **Indian Standards**:
  - **Controller of Certifying Authorities (CCA)**: Under IT Act 2000; licenses CAs
  - **Digital Signature Certificates (DSC)**: Class 1 (email), Class 2 (business), Class 3 (e-commerce, e-tendering)
  - **e-Mudhra, Sify, NCode**: Licensed CAs in India
  
- **Key Management in Government**:
  - **Centralized Key Management**: For large organizations; HSMs in data centers
  - **Key Escrow**: Third party holds keys for recovery; controversial (privacy vs law enforcement)
  - **Split Knowledge**: Multiple parties required to reconstruct key; M-of-N schemes
  
- **Cryptography Applications in India**:
  - **DigiLocker**: Document storage; digital signatures for verification
  - **e-Sign**: Aadhaar-based; online signing without physical DSC
  - **BHIM/UPI**: Payment authentication; PKI-based certificates
  - **GST Portal**: Digital signatures for returns; certificate-based authentication

## Exam Tips for Government Exams
- **Algorithm Selection**: Memorize recommended key sizes (AES-256, RSA-2048, SHA-256)
- **Terminology**: Distinguish preimage vs collision resistance; symmetric vs asymmetric uses
- **Standards**: Know FIPS 140-2 levels, Common Criteria EALs, IT Act 2000 DSC classes
- **Calculations**: RSA toy examples (small primes); understand modular arithmetic
- **Attack Types**: Classify attacks (cryptanalytic vs implementation vs side-channel)
- **Indian Context**: CCA role, licensed CAs, e-Sign, DigiLocker applications

## Practice Questions for Government Exams
1. **RSA Toy Example**: p=5, q=11, message m=9. Calculate n, φ(n), choose e, find d, encrypt m, decrypt.
   - n = 5×11 = 55, φ(n) = 4×10 = 40
   - e = 3 (coprime with 40)
   - d = e⁻¹ mod φ(n) = 27 (since 3×27 mod 40 = 1)
   - c = m^e mod n = 9³ mod 55 = 729 mod 55 = 14
   - m' = c^d mod n = 14²⁷ mod 55 = 9 ✓

2. **Hash Collision**: Why is finding collisions in 128-bit hash easier than finding preimages? Calculate approximate attacks required.
   - Birthday paradox: ~2^64 attempts for collision vs 2^128 for preimage
   
3. **Certificate Validation**: List the steps a browser performs to validate an HTTPS certificate chain. Include signature verification, validity dates, hostname matching, and revocation checking.

4. **Compare Modes**: Fill the table comparing ECB, CBC, CTR, GCM modes on: parallelization, IV/nonce requirements, padding needs, authentication.

5. **FIPS 140-2**: An organization needs FIPS 140-2 Level 3 compliance for HSM. What physical security features are required that Level 2 doesn't mandate?

6. **IT Act 2000**: Explain the difference between Class 2 and Class 3 Digital Signature Certificates. Which would be used for e-tendering by a government contractor?

7. **Key Strength**: A system uses 3DES (112-bit effective) for encryption. Calculate equivalent RSA key size for comparable security. Should the system migrate? To what?

8. **HMAC Construction**: Given HMAC-SHA256(key="secret", message="hello"), explain the double-hash construction. Why is this more secure than simple SHA256(key||message)?

9. **Post-Quantum**: List three NIST-selected post-quantum algorithms. Which problem is Kyber based on? Why are organizations starting migration now?

10. **Indian PKI**: A bank wants to implement digital signatures for loan approvals. Design the PKI architecture: CA hierarchy, certificate classes, key storage (HSM), validity periods, revocation mechanism.

