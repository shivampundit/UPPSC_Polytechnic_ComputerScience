# Chapter 2: Cryptography Basics and Public Key Cryptography

## Cryptography Fundamentals

| Term | Definition |
|---|---|
| **Plaintext** | Original readable message |
| **Ciphertext** | Encrypted unreadable message |
| **Encryption** | Plaintext → Ciphertext using key |
| **Decryption** | Ciphertext → Plaintext using key |
| **Key** | Parameter controlling encryption/decryption |
| **Cipher** | Algorithm for encryption/decryption |

### Kerckhoffs' Principle

The security of a cryptosystem must depend only on the secrecy of the **key**, not the secrecy of the algorithm.

---

## Classical Ciphers

| Cipher | Type | Method |
|---|---|---|
| **Caesar cipher** | Substitution | Shift each letter by fixed amount (e.g., shift 3: A→D) |
| **Monoalphabetic** | Substitution | Random mapping of alphabet (26! possible keys) |
| **Polyalphabetic (Vigenère)** | Substitution | Multiple Caesar ciphers using keyword |
| **Playfair** | Substitution | 5×5 matrix, encrypts digrams |
| **Hill cipher** | Substitution | Matrix multiplication mod 26 |
| **Rail Fence** | Transposition | Write in zigzag rows, read row by row |
| **Columnar** | Transposition | Write in columns, read in key-specified order |

### Substitution vs. Transposition

| Feature | Substitution | Transposition |
|---|---|---|
| Operation | Replace characters | Rearrange characters |
| Character set | Changes | Same characters, different order |
| Frequency analysis | Vulnerable (monoalphabetic) | Characters retain original frequency |

---

## Symmetric Key Cryptography

Same key for encryption and decryption.

### Block vs. Stream Ciphers

| Feature | Block Cipher | Stream Cipher |
|---|---|---|
| Input | Fixed-size block (64/128 bits) | One bit/byte at a time |
| Speed | Moderate | Fast |
| Error propagation | Within block | Single bit |
| Examples | DES, AES, 3DES, Blowfish | RC4, ChaCha20, A5/1 |

### DES (Data Encryption Standard)

| Parameter | Value |
|---|---|
| Key size | 56 bits (+ 8 parity = 64 bits) |
| Block size | 64 bits |
| Rounds | 16 (Feistel structure) |
| Status | Insecure — broken by brute force |

### AES (Advanced Encryption Standard)

| Parameter | Value |
|---|---|
| Key sizes | 128, 192, or 256 bits |
| Block size | 128 bits |
| Rounds | 10 (128-bit), 12 (192-bit), 14 (256-bit) |
| Structure | Substitution-permutation network |
| Operations per round | SubBytes, ShiftRows, MixColumns, AddRoundKey |
| Status | Current standard, considered secure |

### Block Cipher Modes

| Mode | Description | Parallelizable | Error Propagation |
|---|---|---|---|
| **ECB** | Each block encrypted independently | Yes | None (within block) |
| **CBC** | Each block XORed with previous ciphertext | Decrypt only | Affects next block |
| **CFB** | Previous ciphertext feeds into cipher | Decrypt only | Affects next block |
| **OFB** | Keystream generated from cipher | No | Single bit |
| **CTR** | Counter encrypted to produce keystream | Yes | Single bit |

---

## Asymmetric (Public Key) Cryptography

Uses a **key pair**: public key (shared) and private key (secret).

```
Encryption: Ciphertext = Encrypt(Plaintext, Public_Key_receiver)
Decryption: Plaintext = Decrypt(Ciphertext, Private_Key_receiver)

Digital Signature: Signature = Sign(Hash, Private_Key_sender)
Verification:     Verify(Signature, Public_Key_sender)
```

### RSA Algorithm

```
Key Generation:
  1. Select two large primes: p, q
  2. Compute n = p × q
  3. Compute φ(n) = (p-1)(q-1)
  4. Choose e: 1 < e < φ(n), gcd(e, φ(n)) = 1
  5. Compute d = e⁻¹ mod φ(n)  [i.e., e×d ≡ 1 mod φ(n)]
  
  Public key: (e, n)    Private key: (d, n)

Encryption: C = M^e mod n
Decryption: M = C^d mod n
```

**Worked Example:**
```
p = 7, q = 11  →  n = 77, φ(n) = 60
Choose e = 13  (gcd(13,60) = 1)
d = 37         (13 × 37 = 481 = 8×60 + 1 ≡ 1 mod 60)

Public key: (13, 77)    Private key: (37, 77)

Encrypt M = 9:  C = 9^13 mod 77 = 58
Decrypt C = 58: M = 58^37 mod 77 = 9  ✓
```

### Diffie-Hellman Key Exchange

Allows two parties to establish a shared secret over an insecure channel.

```
Public: prime p, generator g

Alice: secret a          Bob: secret b
A = g^a mod p   ────→   
                ←────   B = g^b mod p
Shared secret:           Shared secret:
s = B^a mod p            s = A^b mod p
Both compute: s = g^(ab) mod p
```

### Symmetric vs. Asymmetric Comparison

| Feature | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared key | Key pair (public + private) |
| Speed | Fast (100–1000× faster) | Slow |
| Key distribution | Difficult (secure channel needed) | Easy (public key openly shared) |
| Key management | $\frac{n(n-1)}{2}$ keys for $n$ users | $2n$ keys for $n$ users |
| Use | Bulk data encryption | Key exchange, digital signatures, small data |
| Examples | AES, DES, 3DES | RSA, ECC, Diffie-Hellman |

### Elliptic Curve Cryptography (ECC)

- Based on elliptic curves over finite fields
- Same security as RSA with much smaller key sizes
- ECC 256-bit ≈ RSA 3072-bit security

| Key Size Comparison | ECC | RSA | Security Level |
|---|---|---|---|
| 160 bits | 160 | 1024 | 80-bit |
| 256 bits | 256 | 3072 | 128-bit |
| 384 bits | 384 | 7680 | 192-bit |
