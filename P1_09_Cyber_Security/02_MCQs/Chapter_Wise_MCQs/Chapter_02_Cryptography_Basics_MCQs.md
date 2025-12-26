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

**Q11.** Perfect secrecy (Shannon) is achieved by:
- A. Any cipher
- B. One-Time Pad (OTP) with key ≥ message length, truly random, used once
- C. MD5 hashing
- D. Short keys
- **Correct Answer:** B  
- **Explanation:** OTP provides perfect secrecy but impractical due to key length requirement.

**Q12.** IND-CPA security means:
- A. No security
- B. Indistinguishability under chosen-plaintext attack; ciphertext reveals nothing
- C. Weak encryption
- D. Only authentication
- **Correct Answer:** B  
- **Explanation:** IND-CPA is a security notion where adversary can't distinguish encryptions even with chosen plaintexts.

**Q13.** Post-Quantum Cryptography (PQC) addresses:
- A. Classical computers only
- B. Quantum computers breaking RSA/ECC via Shor's algorithm
- C. Faster hashing
- D. No threat
- **Correct Answer:** B  
- **Explanation:** PQC (lattice-based, hash-based) resists quantum attacks; NIST standardizing Kyber, Dilithium.

**Q14.** NIST PQC standards (2024) include:
- A. Only RSA
- B. Kyber (lattice KEM), Dilithium (lattice signatures), SPHINCS+ (hash signatures)
- C. No standards
- D. Only AES
- **Correct Answer:** B  
- **Explanation:** NIST selected PQC algorithms for migration before quantum computers mature.

**Q15.** Birthday attack on hash functions:
- A. Requires 2^n trials for n-bit hash
- B. Requires ~√(2^n) = 2^(n/2) trials for collision
- C. Impossible
- D. No probability
- **Correct Answer:** B  
- **Explanation:** Birthday paradox reduces collision complexity; why 128-bit hashes deprecated.

**Q16.** HMAC provides:
- A. Only confidentiality
- B. Integrity + Authenticity with shared key
- C. Encryption
- D. No security
- **Correct Answer:** B  
- **Explanation:** HMAC = keyed hash; verifies message integrity and sender authenticity.

**Q17.** Certificate Transparency (CT) logs:
- A. Hide certificates
- B. Public append-only logs of all issued certificates; detect rogue certs
- C. Only for revocation
- D. No benefit
- **Correct Answer:** B  
- **Explanation:** CT enables monitoring for misissued certificates; detects CA compromises.

**Q18.** Let's Encrypt provides:
- A. Paid certificates only
- B. Free automated CA; ACME protocol; 90-day certs
- C. No automation
- D. Only manual certs
- **Correct Answer:** B  
- **Explanation:** Let's Encrypt democratized TLS via free, automated certificate issuance.

**Q19.** Padding oracle attack exploits:
- A. Strong encryption
- B. CBC mode; error messages reveal decryption status
- C. AES-GCM
- D. No vulnerability
- **Correct Answer:** B  
- **Explanation:** Padding oracle (BEAST, POODLE) leverages timing/error differences to decrypt.

**Q20.** CSPRNG (Cryptographically Secure PRNG) requirements:
- A. Predictable output
- B. Unpredictable; pass statistical tests; proper entropy seeding
- C. No randomness
- D. Simple linear congruence
- **Correct Answer:** B  
- **Explanation:** CSPRNGs essential for keys, nonces; use /dev/urandom, CryptGenRandom.
