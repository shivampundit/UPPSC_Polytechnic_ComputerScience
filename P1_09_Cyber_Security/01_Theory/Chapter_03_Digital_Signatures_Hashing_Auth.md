# Chapter 3: Digital Signatures, Hashing, and Authentication

## Hash Functions

A cryptographic hash function maps arbitrary-length input to a fixed-length output (digest).

### Properties

| Property | Description |
|---|---|
| **Deterministic** | Same input always produces same hash |
| **Fixed output** | Output length is constant regardless of input size |
| **Pre-image resistance** | Given $h$, infeasible to find $m$ such that $H(m) = h$ |
| **Second pre-image resistance** | Given $m_1$, infeasible to find $m_2 \neq m_1$ with $H(m_1) = H(m_2)$ |
| **Collision resistance** | Infeasible to find any $m_1 \neq m_2$ with $H(m_1) = H(m_2)$ |
| **Avalanche effect** | Small change in input → drastic change in output |

### Hash Algorithms

| Algorithm | Output Size | Block Size | Status |
|---|---|---|---|
| **MD5** | 128 bits | 512 bits | Broken (collision attacks) — do not use |
| **SHA-1** | 160 bits | 512 bits | Deprecated — collision demonstrated (2017) |
| **SHA-256** | 256 bits | 512 bits | Secure — widely used |
| **SHA-384** | 384 bits | 1024 bits | Secure |
| **SHA-512** | 512 bits | 1024 bits | Secure |
| **SHA-3** | 224/256/384/512 | Variable | Latest standard (Keccak) |

### Applications of Hashing

| Application | How Hash Is Used |
|---|---|
| **Data integrity** | Compare hash before and after to detect tampering |
| **Password storage** | Store hash of password, not plaintext (with salt) |
| **Digital signatures** | Sign hash of message (efficient — hash is small) |
| **HMAC** | Hash-based message authentication code |
| **Blockchain** | Chain blocks via hash of previous block |

---

## Digital Signatures

Provide authentication, integrity, and non-repudiation.

### Process

```
Signing:
  1. Sender computes hash of message: h = H(M)
  2. Sender encrypts hash with private key: Sig = h^d mod n
  3. Sender transmits (M, Sig)

Verification:
  1. Receiver decrypts Sig with sender's public key: h' = Sig^e mod n
  2. Receiver computes hash of received message: h = H(M)
  3. If h' == h → signature valid (authentic, unmodified)
```

```
                    ┌──────────┐
  Message ─────────→│  Hash    │───→ Hash
                    └──────────┘      │
                                      ↓
                              ┌──────────────┐
  Sender's Private Key ──────→│ Encrypt Hash │───→ Digital Signature
                              └──────────────┘
  
  Transmitted: Message + Digital Signature

  At Receiver:
  ┌──────────────────┐
  │ Decrypt Signature│←── Sender's Public Key
  │ → Hash'          │
  └────────┬─────────┘
           │
  Compare ←┤ If Hash' == Hash(Message) → Valid
           │
  ┌────────┴─────────┐
  │ Hash(Message)    │
  └──────────────────┘
```

### Digital Signature vs. Encryption

| Feature | Digital Signature | Encryption |
|---|---|---|
| Purpose | Authentication, integrity, non-repudiation | Confidentiality |
| Key used to create | Sender's **private** key | Receiver's **public** key |
| Key used to verify/decrypt | Sender's **public** key | Receiver's **private** key |

---

## Public Key Infrastructure (PKI)

### Components

| Component | Role |
|---|---|
| **Certificate Authority (CA)** | Issues and signs digital certificates |
| **Registration Authority (RA)** | Verifies identity before CA issues certificate |
| **Certificate** | Binds public key to identity (X.509 standard) |
| **CRL** | Certificate Revocation List — revoked certificates |
| **OCSP** | Online Certificate Status Protocol — real-time check |

### X.509 Certificate Contents

| Field | Description |
|---|---|
| Version | Certificate format version |
| Serial Number | Unique ID from CA |
| Signature Algorithm | Algorithm used to sign |
| Issuer | CA that issued the certificate |
| Validity Period | Not Before / Not After dates |
| Subject | Entity the certificate represents |
| Public Key | Subject's public key |
| Extensions | Key usage, subject alt names, etc. |
| Signature | CA's digital signature over the certificate |

---

## Authentication Mechanisms

### Authentication Factors

| Factor | Category | Examples |
|---|---|---|
| **Something you know** | Knowledge | Password, PIN, security question |
| **Something you have** | Possession | Smart card, OTP token, phone |
| **Something you are** | Biometric | Fingerprint, retina, face, voice |

**Multi-Factor Authentication (MFA):** Uses two or more different factors.

### Password Security

| Technique | Description |
|---|---|
| **Salting** | Add random value (salt) before hashing to prevent rainbow table attacks |
| **Key stretching** | Apply hash function thousands of times (bcrypt, PBKDF2, Argon2) |
| **Password policies** | Minimum length, complexity, expiry, lockout |

### Message Authentication Code (MAC)

```
HMAC construction:
  HMAC(K, M) = H((K ⊕ opad) || H((K ⊕ ipad) || M))

  K = secret key, M = message
  opad = outer padding, ipad = inner padding

Both sender and receiver share key K.
Sender sends: (M, HMAC(K, M))
Receiver recomputes HMAC and compares.
```

| Feature | MAC (HMAC) | Digital Signature |
|---|---|---|
| Key type | Symmetric (shared secret) | Asymmetric (private/public) |
| Non-repudiation | No (both parties share key) | Yes (only signer has private key) |
| Speed | Fast | Slower |
| Use | Integrity + authentication | Integrity + authentication + non-repudiation |
