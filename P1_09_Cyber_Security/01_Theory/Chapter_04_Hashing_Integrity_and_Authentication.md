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

## Advanced Topics

### Password Storage Best Practices
- **Password Hashing Functions (PHFs)**: Argon2 (winner of Password Hashing Competition 2015), bcrypt (Blowfish-based), scrypt (memory-hard)
- **Argon2 Variants**: Argon2d (data-dependent; GPU-resistant), Argon2i (data-independent; side-channel resistant), Argon2id (hybrid; recommended)
- **Parameters**: Cost factor (iterations), memory size, parallelism; tune for 0.5-1 sec login delay
- **Pepper**: secret key stored separately (not in DB); adds layer if DB compromised
- **Salt Requirements**: unique per password; ≥16 bytes random; prevents rainbow tables

### Authentication Protocols Deep Dive
- **Kerberos**: ticket-based; KDC (Key Distribution Center) = AS (Authentication Server) + TGS (Ticket Granting Server); mutual auth; single sign-on; vulnerable to Kerberoasting (offline cracking of service tickets)
- **OAuth 2.0 Flows**: Authorization Code (server-side apps), Implicit (deprecated; SPA), Client Credentials (machine-to-machine), PKCE (Proof Key for Code Exchange; mobile/SPA)
- **OIDC (OpenID Connect)**: authentication layer on OAuth2; ID token (JWT) + UserInfo endpoint; scopes: openid, profile, email
- **SAML 2.0**: XML-based; IdP → SP; SSO for enterprise; assertions signed/encrypted; bindings: HTTP-POST, HTTP-Redirect

### Multi-Factor Authentication (MFA) Methods
- **TOTP (Time-based OTP)**: RFC 6238; 30-sec window; Google Authenticator, Authy; shared secret; vulnerable to phishing if code stolen
- **HOTP (HMAC-based OTP)**: counter-based; less common
- **Push Notifications**: approve login on trusted device; Duo, Microsoft Authenticator; better UX
- **WebAuthn/FIDO2**: hardware tokens (YubiKey), platform authenticators (TouchID/FaceID); phishing-resistant; public-key crypto; no shared secrets
- **SMS OTP**: weakest MFA; SIM swapping, SS7 attacks; discouraged by NIST

### Session Management Advanced
- **JWT (JSON Web Tokens)**: Base64(header).Base64(payload).signature; stateless; verify signature with public key/secret
- **JWT Vulnerabilities**: alg=none bypass, weak signing key, no expiration, token replay
- **Best Practices**: short expiry (15 min access, 7-day refresh), HTTPS-only, secure storage (httpOnly cookies or memory), refresh token rotation, revocation list
- **Session Fixation**: attacker sets session ID; mitigate by regenerating ID after login
- **CSRF (Cross-Site Request Forgery)**: anti-CSRF tokens (synchronizer token, double-submit cookie), SameSite cookies (Strict/Lax)

### HMAC & Signature Schemes Deep Dive
- **HMAC Construction**: HMAC(K,M) = H((K ⊕ opad) || H((K ⊕ ipad) || M)); nested hashes
- **Timing-Safe Comparison**: constant-time equality check; prevents timing attacks on HMAC verification
- **ECDSA**: (r,s) signature; deterministic nonce (RFC 6979) prevents nonce reuse attacks; batch verification for efficiency
- **EdDSA (Ed25519)**: deterministic; cofactorless; no hash collisions; 64-byte signature; widely adopted (SSH, Signal, Tor)

### Advanced Identity & Access Management (IAM)
- **Zero Trust Identity**: verify every request; context-aware (device, location, behavior); continuous authentication
- **Passwordless Auth**: FIDO2/WebAuthn, magic links, passkeys (Apple/Google); eliminate password as attack vector
- **SSO (Single Sign-On)**: SAML, OIDC, Kerberos; reduces password fatigue; but single point of failure if compromised
- **Federated Identity**: trust between domains; IdP (identity provider) + SP (service provider); Azure AD, Okta, Auth0

### Certificate-Based Authentication
- **Client Certificates (mTLS)**: mutual TLS; both client and server present certs; common in APIs, microservices
- **Smart Cards**: physical token with embedded cert; PKI-based; CAC (Common Access Card) for US DoD
- **Certificate Lifecycle**: enrollment, renewal, revocation (CRL/OCSP), archival

### Biometric Authentication
- **Types**: fingerprint, facial recognition, iris scan, voice, behavioral (typing pattern, gait)
- **False Accept Rate (FAR)** vs **False Reject Rate (FRR)**: tradeoff; adjust threshold
- **Liveness Detection**: prevent spoofing (photo, mask); challenge-response, depth sensing
- **Privacy**: store templates (hashed/encrypted), not raw biometrics; GDPR considerations

