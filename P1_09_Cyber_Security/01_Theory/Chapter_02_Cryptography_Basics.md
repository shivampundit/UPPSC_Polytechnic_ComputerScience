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

## Exam Tips
- Explain why Vigenère is insecure; show modern alternatives
- Compare symmetric vs asymmetric use-cases and performance
- Describe PKI trust chains and revocation methods

## Practice Questions
1. Define cryptographic goals and match primitives to each.
2. Explain Kerckhoffs’s principle with a practical example.
3. Contrast AES and RSA in usage and performance.
4. Describe properties of secure hash functions.
5. Outline PKI components and certificate validation.
