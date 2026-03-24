# Chapter 9: Session, Presentation Layer, and Security

## Session Layer

### Design Issues

| Issue | Description |
|---|---|
| **Dialog control** | Manage turn-taking in communication (full-duplex, half-duplex, simplex) |
| **Synchronization** | Insert checkpoints in data stream for recovery |
| **Session management** | Establish, maintain, and terminate sessions |
| **Token management** | Control which side can perform certain operations |

### Dialog Types

| Type | Description | Example |
|---|---|---|
| **Simplex** | One-way only | Broadcast TV |
| **Half-duplex** | Both ways, but one at a time | Walkie-talkie |
| **Full-duplex** | Both ways simultaneously | Telephone, TCP |

### Synchronization and Checkpoints

```
Data stream:    ──────[CP1]──────[CP2]──────[CP3]──────
                                      ↑
                                  Failure here
Recovery: restart from CP2 (not from beginning)

Types:
  Major sync point: both sides agree, no recovery past it
  Minor sync point: intermediate, can be rolled back
```

### Remote Procedure Call (RPC)

Allows a program to execute a procedure on a remote machine as if it were local.

```
1. Client calls client stub (local procedure call)
2. Client stub marshals parameters into message
3. Message sent to server via network
4. Server stub unmarshals parameters
5. Server executes actual procedure
6. Result marshalled and sent back
7. Client stub unmarshals result and returns to caller

Client              Network             Server
┌───────────┐                      ┌───────────┐
│ Client    │                      │ Server    │
│ program   │                      │ procedure │
├───────────┤                      ├───────────┤
│ Client    │  ←── message ──→     │ Server    │
│ stub      │     exchange         │ stub      │
├───────────┤                      ├───────────┤
│ Transport │  ←── network ──→     │ Transport │
└───────────┘                      └───────────┘
```

| Issue | Description |
|---|---|
| **Marshalling** | Converting parameters to byte stream (serialization) |
| **Parameter passing** | By value (copy), not by reference (pointers meaningless across machines) |
| **Failure handling** | Network failure, server crash — at-least-once, at-most-once, exactly-once semantics |
| **Binding** | How client finds server (name service, directory) |

---

## Presentation Layer

### Design Issues

| Function | Description |
|---|---|
| **Data representation** | Converting between different data formats (ASCII ↔ EBCDIC, big-endian ↔ little-endian) |
| **Data compression** | Reducing data size for transmission |
| **Encryption/Decryption** | Ensuring data confidentiality |

### Data Compression Techniques

| Type | Method | Description | Ratio |
|---|---|---|---|
| **Lossless** | Run-Length Encoding | Replace repeated sequences with count+value | Variable |
| **Lossless** | Huffman Coding | Variable-length codes based on frequency | 40–60% |
| **Lossless** | LZW | Dictionary-based compression | 40–60% |
| **Lossless** | Deflate (zlib) | LZ77 + Huffman | 50–70% |
| **Lossy** | JPEG | DCT-based image compression | 10:1 – 50:1 |
| **Lossy** | MPEG | Video with I/P/B frames, motion compensation | 50:1 – 200:1 |
| **Lossy** | MP3 | Perceptual audio coding | 10:1 – 12:1 |

---

## Cryptography

### Goals of Network Security

| Goal | Description |
|---|---|
| **Confidentiality** | Only authorized parties can read data |
| **Integrity** | Data has not been altered in transit |
| **Authentication** | Verify identity of communicating parties |
| **Non-repudiation** | Sender cannot deny sending the message |

### Encryption Types

| Type | Key | Speed | Key Distribution | Examples |
|---|---|---|---|---|
| **Symmetric** | Same key for encrypt/decrypt | Fast | Must share key securely | DES, 3DES, AES, Blowfish |
| **Asymmetric** | Public key (encrypt) + Private key (decrypt) | Slow | Public key freely distributed | RSA, ECC, Diffie-Hellman |
| **Hybrid** | Asymmetric to exchange symmetric key | Both | Practical | TLS/SSL, PGP |

### Symmetric Ciphers

| Cipher | Key Size | Block Size | Status |
|---|---|---|---|
| **DES** | 56 bits | 64 bits | Insecure (brute-forceable) |
| **3DES** | 168 bits (effective 112) | 64 bits | Legacy |
| **AES** | 128/192/256 bits | 128 bits | Current standard |
| **Blowfish** | 32–448 bits | 64 bits | Alternative |

### Asymmetric Encryption (RSA)

```
Key Generation:
  1. Choose two large primes p, q
  2. n = p × q
  3. φ(n) = (p-1)(q-1)
  4. Choose e: 1 < e < φ(n), gcd(e, φ(n)) = 1
  5. Compute d: e × d ≡ 1 (mod φ(n))
  Public key: (e, n)    Private key: (d, n)

Encryption: C = M^e mod n
Decryption: M = C^d mod n
```

### Digital Signatures

```
1. Sender computes hash of message: H(M)
2. Sender encrypts hash with private key: Sig = H(M)^d mod n
3. Sender sends (M, Sig)
4. Receiver decrypts Sig with sender's public key: H' = Sig^e mod n
5. Receiver computes H(M) independently
6. If H' = H(M), signature is valid → authenticity + integrity
```

### Hash Functions

| Algorithm | Output | Status |
|---|---|---|
| MD5 | 128 bits | Broken (collision attacks) |
| SHA-1 | 160 bits | Deprecated |
| SHA-256 | 256 bits | Current standard |
| SHA-3 | 256/512 bits | Latest standard |

---

## SSL/TLS

Provides security at the transport layer.

```
TLS Handshake:
  Client                          Server
    |── ClientHello ──────────────→|  (supported ciphers, random)
    |←─ ServerHello ───────────────|  (chosen cipher, random)
    |←─ Certificate ───────────────|  (server's public key)
    |←─ ServerHelloDone ──────────│
    |── ClientKeyExchange ────────→|  (pre-master secret encrypted with server's public key)
    |── ChangeCipherSpec ─────────→|
    |── Finished ─────────────────→|
    |←─ ChangeCipherSpec ──────────|
    |←─ Finished ──────────────────|
    |                               |
    |── Encrypted data ←──────────→|
```

### TCP Window Management and Security

The TCP **window** field (16 bits, extendable via Window Scale option) controls flow:

| Window Scale | Effective Window |
|---|---|
| 0 (no scaling) | Up to 65,535 bytes |
| 7 (factor 128) | Up to ~8 MB |
| 14 (maximum) | Up to ~1 GB |

Large windows essential for high-bandwidth, high-latency paths (bandwidth-delay product).
