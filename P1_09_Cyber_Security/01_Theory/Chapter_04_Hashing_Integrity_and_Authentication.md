# Chapter 04: Hashing, Integrity & Authentication

## Objectives
- Understand secure hashing and integrity mechanisms
- Learn MACs, digital signatures, and password storage best practices
- Recognize authentication methods including MFA

## Theory
### Hashing & Integrity
- Hash Functions: SHA-256, SHA-3; collision resistance, preimage resistance
- File Integrity: checksums vs cryptographic hashes; integrity verification

### MACs & Digital Signatures
- HMAC: integrity + authenticity with shared secret
- Digital Signatures: RSA/ECDSA; authenticity + non-repudiation with private keys
- Certificates bind identities; signature verification in PKI

### Passwords & Authentication
- Secure Storage: salt + KDF (PBKDF2, bcrypt, scrypt, Argon2); avoid plain hashes
- Authentication Factors: knowledge, possession, inherence; MFA improves security
- Auth Protocols: Kerberos, OAuth 2.0/OIDC, SAML; session tokens and lifetimes

### Session Security
- Secure cookies, SameSite, HttpOnly; regenerate session IDs after privilege elevation
- Prevent fixation; enforce timeouts; logout invalidates sessions

## Key Terms
- HMAC, RSA/ECDSA, PBKDF2, bcrypt, scrypt, Argon2
- OAuth2/OIDC, SAML, Kerberos, MFA
- HttpOnly, SameSite, Session fixation

## Quick Revision
- MACs need shared secrets; signatures use asymmetric keys
- Always salt and KDF passwords; never store raw hashes
- MFA significantly reduces account takeover risk

## Exam Tips
- Compare HMAC vs digital signatures with use-cases
- Outline secure password storage pipeline
- Explain OAuth2/OIDC roles and token types briefly

## Practice Questions
1. Design a password storage scheme for a web app.
2. Explain differences among OAuth2, OIDC, and SAML.
3. Show how HMAC ensures integrity and authenticity.
4. Discuss cookie flags and secure session practices.
5. Describe Kerberos high-level workflow.
