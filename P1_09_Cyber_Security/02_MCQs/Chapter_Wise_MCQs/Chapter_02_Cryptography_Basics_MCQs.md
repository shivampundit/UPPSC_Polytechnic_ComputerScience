# Chapter 02: Cryptography Basics — MCQs

1) Kerckhoffs’s principle asserts:
- A. Security should rely on secret algorithms
- B. Security should rely on secret keys; algorithms can be public
- C. Keys and algorithms must both be secret
- D. Hashes must be reversible
- Answer: B — Public algorithms with secret keys.

2) A secure hash function property:
- A. Easy collision finding
- B. Preimage resistance and collision resistance
- C. Reversible mapping
- D. Requires a key
- Answer: B — One-way; hard to find same-output pairs.

3) MAC provides:
- A. Confidentiality only
- B. Integrity and authenticity with a shared key
- C. Non-repudiation
- D. Key exchange
- Answer: B — HMAC is common.

4) AES is a:
- A. Stream cipher
- B. Block cipher
- C. Public-key algorithm
- D. Hash function
- Answer: B — Symmetric block cipher.

5) PKI includes:
- A. Certificates, CAs, trust chains, revocation mechanisms
- B. Only symmetric keys
- C. Only hashes
- D. Only DH
- Answer: A — X.509-based infrastructure.

6) Confusion and diffusion aim to:
- A. Make ciphers faster
- B. Obfuscate key–ciphertext relationships and spread influence
- C. Reduce key size
- D. Improve hashing speed
- Answer: B — Shannon’s properties for security.

7) CSPRNG is needed because:
- A. Pseudorandomness is bad
- B. Cryptographic randomness must be unpredictable and unbiased
- C. Keys can be reused safely
- D. Nonces can repeat
- Answer: B — Secure key/nonces generation.

8) RSA typically used for:
- A. Bulk data encryption
- B. Key exchange and signatures (small messages)
- C. Hashing
- D. MACs
- Answer: B — Expensive; use symmetric for bulk data.

9) ECC advantage vs RSA:
- A. Larger keys
- B. Smaller keys for equivalent security, faster operations
- C. Simpler math
- D. No need for randomness
- Answer: B — Efficiency benefits.

10) OCSP is used for:
- A. Online certificate status checking (revocation)
- B. Key generation
- C. Hash validation
- D. MAC computation
- Answer: A — Live revocation verification.
