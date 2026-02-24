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

### Hash Function Security Properties
- **Pre-image Resistance (One-way)**: Given hash h, computationally infeasible to find message m where H(m) = h; protects password hashing
- **Second Pre-image Resistance**: Given message m1, infeasible to find m2 ≠ m1 where H(m1) = H(m2); prevents signature forgery
- **Collision Resistance**: Infeasible to find any two messages m1, m2 where H(m1) = H(m2); required for digital signatures
- **Avalanche Effect**: Small change in input causes significant change in output; 1-bit input change → 50% output bits flip

### Hash Functions Comparison
| Algorithm | Output Size | Security | Speed | Use Case |
|-----------|-------------|----------|-------|----------|
| MD5 | 128 bits | BROKEN | Very Fast | Legacy checksums only |
| SHA-1 | 160 bits | BROKEN | Fast | Git commits (collision found 2017) |
| SHA-256 | 256 bits | Secure | Moderate | General purpose, Bitcoin |
| SHA-3 | 256/512 bits | Secure | Moderate | Modern standard, Keccak |
| BLAKE2 | 256/512 bits | Secure | Very Fast | File integrity, password hashing |

### HMAC Implementation Details
- **Construction**: HMAC(K,M) = H((K ⊕ opad) || H((K ⊕ ipad) || M))
  - K = secret key (padded to block size)
  - opad = 0x5c repeated (outer padding)
  - ipad = 0x36 repeated (inner padding)
- **Security**: Secure even if underlying hash has weaknesses (not collision-resistant)
- **Applications**: API request signing (AWS Signature v4), JWT tokens, cookie integrity
- **HMAC-SHA256 Example**:
  ```
  Key: "secret"
  Message: "The quick brown fox jumps over the lazy dog"
  HMAC: f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8
  ```

### Digital Signatures vs HMAC
| Feature | HMAC | Digital Signature |
|---------|------|-------------------|
| Key Type | Symmetric (shared secret) | Asymmetric (private/public) |
| Non-repudiation | No (both parties can generate) | Yes (only private key holder) |
| Speed | Fast | Slow (10-100x slower) |
| Key Distribution | Requires secure channel | Public key can be shared openly |
| Use Case | API authentication, message integrity | Contracts, certificates, software signing |

### Password Storage Evolution
- **1990s**: Plain text passwords (catastrophic if leaked)
- **Early 2000s**: MD5/SHA-1 hashing (rainbow table attacks)
- **2010s**: Salted hashes (unique salt per password)
- **Current Best Practice**: Argon2id/bcrypt with high cost factor
  ```
  Plain: password123
  MD5: 482c811da5d5b4bc6d497ffa98491e38 (WEAK)
  bcrypt: $2b$12$KIXl.u7V9qgKVVq9rIpjsO7BXW7Y8YbV9... (SECURE)
  ```

### Multi-Factor Authentication (MFA) Implementation
- **Factors**:
  1. **Knowledge**: Password, PIN, security questions
  2. **Possession**: Phone, hardware token (YubiKey), smart card
  3. **Inherence**: Fingerprint, face, iris, voice
  4. **Location**: GPS coordinates, IP address
  5. **Behavior**: Typing pattern, mouse movements

- **MFA Effectiveness**: Blocks 99.9% of automated attacks (Microsoft 2019 study)
- **Adaptive/Risk-based MFA**: Challenge based on context (new device, unusual location, high-risk transaction)

### WebAuthn/FIDO2 Deep Dive
- **Architecture**: 
  - User (browser) ↔ Relying Party (website) ↔ Authenticator (YubiKey/TouchID)
- **Registration**: Generate key pair; public key stored on server; private key stays on device
- **Authentication**: Server sends challenge → device signs with private key → server verifies with public key
- **Benefits**: Phishing-resistant (domain-bound); no shared secrets; supports biometrics
- **Browser Support**: Chrome, Firefox, Safari, Edge (widely supported)

### Session Management Vulnerabilities
- **Session Hijacking**: Attacker steals session token (XSS, network sniffing); mitigate: HTTPS, httpOnly cookies
- **Session Fixation**: Attacker sets victim's session ID; mitigate: regenerate session ID on login
- **Cross-Site Request Forgery (CSRF)**: Authenticated user tricked into unwanted action; mitigate: anti-CSRF tokens
- **Session Timeout**: Balance security vs usability; idle timeout (15-30 min), absolute timeout (8-12 hours)

### JWT (JSON Web Token) Security
- **Structure**: Header.Payload.Signature (Base64URL encoded)
  ```json
  Header: {"alg":"RS256","typ":"JWT"}
  Payload: {"sub":"1234","name":"John","iat":1516239022,"exp":1516242622}
  Signature: RS256(base64(header) + "." + base64(payload), privateKey)
  ```
- **Vulnerabilities**:
  - **Algorithm None Attack**: Change "alg":"RS256" to "alg":"none" → signature bypass
  - **Key Confusion**: Server uses public key to verify HMAC signature
  - **Weak Secret**: Brute-force HMAC key if short/weak
  - **Missing Expiration**: Token valid indefinitely
- **Best Practices**: 
  - Short expiry (15 min access token, 7 day refresh token)
  - Validate signature, algorithm, issuer, audience, expiration
  - Store in httpOnly cookies or secure memory (not localStorage)
  - Implement token revocation/blacklist for logout

### Certificate-Based Authentication Advanced
- **PKI Components**: CA (Certificate Authority), RA (Registration Authority), CRL (Certificate Revocation List), OCSP (Online Certificate Status Protocol)
- **Certificate Validation**: 
  1. Check expiration date
  2. Verify signature chain to trusted CA
  3. Check revocation status (CRL/OCSP)
  4. Validate domain/subject
- **mTLS (Mutual TLS)**: Both client and server present certificates; common in microservices, IoT, APIs
- **Smart Card Authentication**: Physical token with embedded certificate; PIN + certificate for two-factor; used in government/military

### Indian Government Context
- **Aadhaar Authentication**: 
  - Biometric (fingerprint/iris) + demographic authentication
  - UIDAI's eKYC services use digital signatures
  - 2-factor authentication mandated for sensitive transactions
- **Digital Signature Certificates (DSC)**:
  - Legal validity under IT Act 2000 Section 3
  - Controller of Certifying Authorities (CCA) regulates CAs
  - Classes: Class 1 (email), Class 2 (individuals), Class 3 (business/e-tendering)
- **e-Sign Service**: 
  - Aadhaar-based digital signature
  - Legally valid equivalent to physical signature
  - Used in IT returns, company registration
- **IT Act 2000 Provisions**:
  - Section 3: Validity of electronic records and digital signatures
  - Section 4: Legal recognition of digital signatures
  - Section 35: Certifying Authorities to be licensed

### Authentication Protocols for Government Systems
- **SAML 2.0 in e-Governance**: 
  - Single Sign-On for government portals
  - UMANG app uses SAML for unified authentication
  - DigiLocker integrates with SAML-based identity providers
- **OAuth 2.0 in Digital India**: 
  - Aadhaar Authentication API uses OAuth 2.0
  - GSTN (GST Network) API authentication
  - IndiaStack APIs leverage OAuth
- **Kerberos in Government Networks**: 
  - Used in Windows Active Directory deployments
  - NIC (National Informatics Centre) network authentication
  - Vulnerable to Kerberoasting (offline ticket cracking)

### Password Policy Best Practices (Per CERT-In Guidelines)
- **Minimum Length**: 12+ characters (14+ for privileged accounts)
- **Complexity**: Mix of uppercase, lowercase, numbers, special characters
- **Password Age**: Change every 90 days (60 days for admins)
- **History**: Remember last 12 passwords
- **Account Lockout**: 5 failed attempts → 30 min lockout
- **Multi-Factor**: Mandatory for admin accounts, recommended for users
- **Common Passwords**: Block dictionary words, common patterns (Password123, Admin@123)

### Secure Password Storage Code Example (Conceptual)
```python
import bcrypt

# Password hashing during registration
password = "MySecureP@ss2024"
salt = bcrypt.gensalt(rounds=12)  # Cost factor 12 = 2^12 iterations
hashed = bcrypt.hashpw(password.encode(), salt)
# Store hashed in database

# Password verification during login
input_password = "MySecureP@ss2024"
if bcrypt.checkpw(input_password.encode(), hashed):
    print("Login successful")
else:
    print("Invalid password")
```

### Advanced Authentication Scenarios
- **Federated Identity Management**: 
  - Cross-organization authentication (university consortium, healthcare networks)
  - Trust relationships between identity providers
  - Azure AD B2B, Google Workspace federation
- **Passwordless Authentication**: 
  - FIDO2/WebAuthn eliminates passwords entirely
  - Magic links (email-based authentication)
  - Passkeys (Apple, Google) sync across devices
  - Reduces credential theft, phishing, password reuse
- **Context-Aware Authentication**: 
  - Device fingerprint (OS, browser, screen resolution)
  - Geolocation (country, city, IP reputation)
  - Time of access (unusual hours)
  - Risk score determines authentication strength

### File Integrity Monitoring (FIM)
- **Use Cases**: Detect unauthorized file modifications (malware, insider threats)
- **Tools**: Tripwire, AIDE (Advanced Intrusion Detection Environment), OSSEC
- **Implementation**: 
  1. Create baseline hash database of critical files
  2. Periodically scan and compare hashes
  3. Alert on mismatches
- **Critical Files to Monitor**: 
  - System binaries (/bin, /sbin)
  - Configuration files (/etc)
  - Web application files
  - Database files
- **FIM in Compliance**: PCI-DSS Requirement 11.5, NIST 800-53 SI-7

## Indian Standards and Regulations

### IT Act 2000 - Digital Signatures
- **Section 3**: Electronic records and digital signatures have legal validity
- **Section 3A**: E-governance - electronic filing, issue, receipt of documents
- **Section 4**: Legal recognition of digital signatures
- **Section 5**: Legal recognition of electronic records
- **Section 35**: Certifying Authorities must be licensed by CCA
- **Section 73**: Penalty for breach of confidentiality (₹1 lakh + imprisonment)

### Controller of Certifying Authorities (CCA) Guidelines
- **Licensed CAs in India**: e-Mudhra, Sify, TCS, NIC, IDRBT, etc.
- **Certificate Standards**: X.509 v3 format
- **Key Lengths**: Minimum 2048-bit RSA (4096-bit recommended)
- **Validity Period**: Max 2 years for Class 3 certificates
- **Audit Requirements**: Annual STQC/CERT-In audits

### Reserve Bank of India (RBI) Authentication Guidelines
- **Two-Factor Authentication (2FA)**: Mandatory for online transactions
- **Additional Factor of Authentication (AFA)**: For card-not-present transactions
- **Dynamic Password**: OTP valid for single transaction
- **Secure Transmission**: TLS 1.2+ for payment gateways
- **Transaction Alerts**: SMS/email for all financial transactions

### UIDAI Aadhaar Authentication
- **Authentication Factors**: 
  - Demographic (name, age, gender, address)
  - Biometric (fingerprint 1:N match, iris scan)
  - OTP (one-time PIN sent to registered mobile)
- **Authentication Accuracy**: 
  - Fingerprint: 98%+ success rate
  - Iris: 99%+ success rate
  - OTP: 100% (if mobile accessible)
- **Security Measures**: 
  - 2048-bit encryption for data in transit
  - Biometric templates stored in encrypted form
  - Vault architecture for secure storage
  - No biometric data shared with requesting entities

## Exam-Oriented Topics

### Hash Function Calculations
**Problem 1**: Calculate SHA-256 hash of "UPPSC2024" (conceptual, actual hash: `8f7e...`)
- Input: UPPSC2024
- SHA-256 Process: Padding → Message scheduling → Compression (64 rounds) → Final hash
- Output: 256-bit hexadecimal string (64 characters)

**Problem 2**: Birthday Attack Probability
- For hash with n-bit output, collision probability ≈ 50% after 2^(n/2) hashes
- SHA-256 (256-bit): Safe against birthday attacks (2^128 operations infeasible)
- MD5 (128-bit): Vulnerable (2^64 operations feasible)

### HMAC Calculations
**Problem**: Generate HMAC-SHA256 for message "EXAM" with key "SECRET"
```
1. Pad key to block size (512 bits for SHA-256)
2. K ⊕ ipad = key XORed with 0x36363636...
3. K ⊕ opad = key XORed with 0x5c5c5c5c...
4. Inner hash: H((K ⊕ ipad) || message)
5. Outer hash: H((K ⊕ opad) || inner_hash)
```

### Password Cracking Time Calculations
**Problem**: 8-character password, alphanumeric (62 characters), 1 billion attempts/sec
- Total combinations: 62^8 = 2.18 × 10^14
- Time to crack: 218 trillion / 1 billion = 218,000 seconds ≈ 2.5 days
- With bcrypt (cost 12): 2^12 = 4096 iterations per password
- Time with bcrypt: 2.5 days × 4096 ≈ 28 years

### Digital Signature Verification Steps
1. Obtain sender's public key (from certificate)
2. Extract signature and message from signed document
3. Decrypt signature using public key → Hash1
4. Compute hash of message → Hash2
5. Compare Hash1 and Hash2
6. If match: Signature valid (authenticity + integrity)

## Practice Questions for UPPSC Exam

### Question 1: Hash Function Properties (5 marks)
**Q**: Explain the three essential properties of cryptographic hash functions with examples. Why is MD5 no longer recommended?

**Answer**: 
The three essential properties are:
1. **Pre-image Resistance (One-way)**: Given hash output h, it should be computationally infeasible to find input m where H(m) = h. Example: Given hash "5d41402a...", cannot easily find that input was "hello".

2. **Second Pre-image Resistance**: Given input m1, should be infeasible to find different input m2 where H(m1) = H(m2). Protects against forgery - attacker cannot find alternate document with same hash.

3. **Collision Resistance**: Should be infeasible to find any two inputs m1, m2 where H(m1) = H(m2). Critical for digital signatures.

**MD5 Not Recommended**: MD5 (128-bit) is broken - practical collision attacks demonstrated in 2004. Attackers can create two different documents with same MD5 hash, enabling forgery. Replaced by SHA-256 (256-bit) which remains secure.

### Question 2: HMAC vs Digital Signatures (5 marks)
**Q**: Compare HMAC and Digital Signatures. When would you use each in a government e-governance application?

**Answer**:
| Aspect | HMAC | Digital Signature |
|--------|------|-------------------|
| Key Type | Symmetric (shared secret) | Asymmetric (public/private) |
| Speed | Fast | Slow (RSA 100x slower) |
| Non-repudiation | No | Yes |
| Key Management | Complex (secure sharing) | Easier (public key distribution) |

**Use Cases**:
- **HMAC**: API authentication between trusted government systems (e.g., GSTN API calls). Fast, both parties trust each other, no legal disputes.
- **Digital Signatures**: E-tendering, digital contracts, certificates. Requires non-repudiation - only signer with private key could have signed. Legally valid under IT Act 2000 Section 3.

### Question 3: Password Storage (7 marks)
**Q**: Design a secure password storage system for a government employee portal. Include hashing algorithm, salt usage, and cost factor recommendations.

**Answer**:
**Recommended Approach**:
1. **Algorithm**: bcrypt or Argon2id (winner of Password Hashing Competition 2015)
2. **Salt**: 16-byte cryptographically random salt, unique per user
3. **Cost Factor**: bcrypt cost=12 (4096 iterations) for 0.5-1 sec delay
4. **Implementation**:
   ```
   User Registration:
   - Generate random salt (16 bytes)
   - Hash = bcrypt(password, salt, cost=12)
   - Store: username, salt, hash in database
   
   User Login:
   - Retrieve salt and stored hash for username
   - Compute hash = bcrypt(input_password, salt, cost=12)
   - Compare computed hash with stored hash (constant-time comparison)
   ```

5. **Additional Security**:
   - **Pepper**: Secret key stored separately (not in DB), adds extra layer
   - **Account Lockout**: 5 failed attempts → 30 min lockout
   - **MFA**: Mandatory for admin accounts

**Why This Works**: Even if database compromised, attackers cannot reverse bcrypt hashes (computationally infeasible). Unique salts prevent rainbow table attacks. High cost factor makes brute-force extremely slow.

### Question 4: Multi-Factor Authentication (6 marks)
**Q**: A bank wants to implement MFA for internet banking. Design a 2FA system using: (a) Something you know, (b) Something you have. Include fallback mechanisms.

**Answer**:
**Primary 2FA Design**:
1. **Factor 1 - Knowledge**: 
   - Password (12+ characters, complexity requirements)
   - Stored as bcrypt hash with salt

2. **Factor 2 - Possession**: 
   - TOTP (Time-based OTP) using authenticator app (Google Authenticator, Microsoft Authenticator)
   - 6-digit code, 30-second validity window
   - Shared secret stored encrypted in database
   - Algorithm: TOTP = HOTP(K, T) where T = (Current Time - T0) / Time Step

**Fallback Mechanisms**:
1. **SMS OTP**: If authenticator unavailable (weaker, SIM swap risk)
2. **Backup Codes**: 10 single-use codes generated during enrollment
3. **Recovery Email**: Secondary email for account recovery
4. **Branch Verification**: In-person identity verification for locked accounts

**RBI Compliance**: Meets RBI's AFA (Additional Factor of Authentication) guidelines for online transactions.

### Question 5: Digital Signature Certificate (8 marks)
**Q**: Explain the Digital Signature Certificate (DSC) framework in India under IT Act 2000. How does a Class 3 certificate differ from Class 2?

**Answer**:
**DSC Framework Under IT Act 2000**:
- **Legal Authority**: Section 35 - Controller of Certifying Authorities (CCA) licenses CAs
- **Validity**: Section 4 - Digital signatures legally recognized
- **Certifying Authorities**: e-Mudhra, Sify, TCS, NIC (CCA-licensed)

**Certificate Classes**:
| Aspect | Class 2 | Class 3 |
|--------|---------|---------|
| **Identity Verification** | Basic (PAN, Aadhaar) | Stringent (physical presence) |
| **Use Case** | Individual filings, emails | E-tendering, business contracts |
| **Key Length** | 2048-bit RSA minimum | 2048-bit RSA (4096 recommended) |
| **Validity** | Up to 2 years | Up to 2 years |
| **Cost** | ₹500-1000/year | ₹2000-5000/year |
| **Assurance Level** | Medium | High |

**Workflow**:
1. **Application**: Submit identity proof to CA
2. **Verification**: Class 2 - document verification; Class 3 - physical presence required
3. **Key Generation**: CA generates key pair (or user generates and submits CSR)
4. **Certificate Issuance**: CA signs certificate with its private key
5. **Usage**: User signs documents with private key; verifiers check with public key

**Applications**: 
- Class 2: Income tax e-filing, MCA filings
- Class 3: E-procurement (GeM), e-tendering, foreign trade (DGFT)

### Question 6: Session Management (6 marks)
**Q**: Explain session fixation and session hijacking attacks. How can a web application prevent these attacks?

**Answer**:
**Session Fixation Attack**:
- **How**: Attacker sets victim's session ID to known value (e.g., http://bank.com?sessionid=ATTACKER123). Victim logs in with that session ID. Attacker now has authenticated session.
- **Prevention**: 
  - Regenerate session ID after successful login
  - Never accept session IDs from URL parameters
  - Set session ID only via httpOnly cookies

**Session Hijacking Attack**:
- **How**: Attacker steals valid session token (via XSS, network sniffing, malware) and impersonates user.
- **Prevention**:
  - **HTTPS Only**: Encrypt all traffic (prevents network sniffing)
  - **httpOnly Cookies**: JavaScript cannot access session cookie (prevents XSS theft)
  - **Secure Flag**: Cookie sent only over HTTPS
  - **SameSite Attribute**: Prevents CSRF attacks (SameSite=Strict or Lax)
  - **Short Timeout**: Idle timeout (15 min), absolute timeout (12 hours)
  - **IP Binding**: Validate IP address doesn't change mid-session
  - **User-Agent Binding**: Validate browser fingerprint

**Implementation**:
```
Set-Cookie: sessionid=abc123; HttpOnly; Secure; SameSite=Strict; Max-Age=900
```

### Question 7: Aadhaar Authentication (7 marks)
**Q**: UIDAI's Aadhaar system uses multiple authentication factors. Explain the three types of authentication available and their accuracy rates. Why is OTP-based authentication considered more reliable than biometric in some scenarios?

**Answer**:
**Three Types of Aadhaar Authentication**:

1. **Demographic Authentication**: 
   - Factors: Name, Age, Gender, Address
   - Accuracy: 60-70% (variations in name spelling, address changes)
   - Use: Low-assurance scenarios (scholarship eligibility check)

2. **Biometric Authentication**:
   - **Fingerprint**: 1:N match against database
     - Accuracy: 98%+ (degraded for manual laborers)
     - 10 fingerprints enrolled per person
   - **Iris Scan**: Higher accuracy
     - Accuracy: 99%+ 
     - Both eyes enrolled
   - Challenges: Poor quality fingerprints (laborers, elderly), iris scanners costly

3. **OTP-based Authentication**:
   - 6-digit OTP sent to registered mobile number
   - Validity: 30 minutes
   - Accuracy: 100% (if mobile accessible)

**Why OTP More Reliable in Some Scenarios**:
1. **Physical Condition**: Manual laborers may have degraded fingerprints
2. **Environmental Factors**: Dusty/wet conditions affect fingerprint scanners
3. **Device Availability**: OTP works on basic mobile phones, biometric needs specialized scanners
4. **Remote Authentication**: OTP works remotely, biometric requires physical presence
5. **Infrastructure**: Mobile network available everywhere, biometric scanners not ubiquitous

**Security**: 
- Biometric templates stored encrypted, never shared with service providers
- OTP encrypted in transit (TLS 1.2+)
- 2048-bit PKI encryption for authentication data

### Question 8: JWT Security (8 marks)
**Q**: JSON Web Tokens (JWT) are widely used in APIs. Explain JWT structure and three major vulnerabilities. How would you secure JWT implementation for a government API?

**Answer**:
**JWT Structure**: Header.Payload.Signature (Base64URL encoded)

**Example**:
```
Header: {"alg":"RS256","typ":"JWT"}
Payload: {"sub":"user123","role":"admin","iat":1516239022,"exp":1516242622}
Signature: RS256(base64(header) + "." + base64(payload), privateKey)
```

**Three Major Vulnerabilities**:

1. **Algorithm None Attack**:
   - Attacker changes "alg":"RS256" to "alg":"none"
   - Removes signature, server accepts without verification
   - **Fix**: Whitelist allowed algorithms, reject "none"

2. **Key Confusion Attack**:
   - JWT signed with HMAC using public key as secret
   - Server uses same public key to verify, accepts forged token
   - **Fix**: Strict algorithm verification, separate keys for HMAC vs RSA

3. **Missing Expiration**:
   - Token without "exp" claim valid indefinitely
   - Stolen token usable forever
   - **Fix**: Always set short expiration (15 min access, 7 days refresh)

**Secure JWT Implementation for Government API**:

1. **Algorithm**: RS256 (asymmetric) or HS256 (symmetric with strong secret)
   - RS256 preferred (public key distribution easier)
   - 2048-bit RSA minimum (4096-bit recommended)

2. **Claims**:
   ```json
   {
     "iss": "https://api.gov.in",  // Issuer
     "sub": "employee-id-123",      // Subject
     "aud": "https://portal.gov.in", // Audience
     "exp": 1516242622,             // Expiration (15 min)
     "iat": 1516239022,             // Issued at
     "jti": "uuid-here",            // JWT ID (prevent replay)
     "role": "officer"              // Custom claims
   }
   ```

3. **Security Measures**:
   - **Short Expiry**: 15-minute access token, 7-day refresh token
   - **HTTPS Only**: Never send JWT over unencrypted connection
   - **Secure Storage**: httpOnly cookies (not localStorage - XSS vulnerable)
   - **Validation**: Verify signature, issuer, audience, expiration, not-before
   - **Revocation**: Maintain blacklist of revoked tokens (Redis cache)
   - **Refresh Token Rotation**: Issue new refresh token on each use
   - **Rate Limiting**: Prevent token brute-force attacks

4. **Compliance**:
   - Audit logging of token issuance/usage
   - Encryption of sensitive claims
   - Key rotation every 6-12 months

### Question 9: File Integrity Monitoring (6 marks)
**Q**: A government data center wants to implement File Integrity Monitoring (FIM) for critical servers. Explain the FIM process and list 5 critical directories/files to monitor on a Linux web server.

**Answer**:
**FIM Process**:

1. **Baseline Creation**:
   - Scan all critical files and create cryptographic hashes (SHA-256)
   - Store hash database in secure location
   - Record metadata: permissions, owner, timestamps

2. **Periodic Scanning**:
   - Re-scan files at regular intervals (hourly/daily)
   - Compute current hashes
   - Compare with baseline

3. **Alerting**:
   - Detect mismatches (file modified, added, deleted)
   - Generate alerts to SIEM/SOC
   - Investigate unauthorized changes

4. **Update Baseline**:
   - After legitimate changes (patches, configs), update baseline
   - Requires approval workflow

**5 Critical Directories/Files to Monitor**:

1. **/bin, /sbin, /usr/bin, /usr/sbin**: System binaries
   - Malware often replaces legitimate binaries (rootkits)
   - Monitor: ls, ps, netstat, ssh, sudo

2. **/etc**: Configuration files
   - /etc/passwd, /etc/shadow (user accounts)
   - /etc/sudoers (privilege escalation)
   - /etc/ssh/sshd_config (SSH backdoors)

3. **/var/www/html**: Web application files
   - Detect web shell uploads
   - Modified PHP/JavaScript files
   - Defaced index.html

4. **/root, /home/*/.ssh**: User directories
   - Unauthorized SSH keys (authorized_keys)
   - Bash history tampering

5. **/lib, /lib64**: System libraries
   - Shared library injection attacks
   - Monitor: libc, libssl

**Tools**: Tripwire, AIDE, OSSEC, Wazuh

**Compliance**: Required for PCI-DSS Requirement 11.5, NIST 800-53 SI-7 (Software, Firmware, and Information Integrity)

### Question 10: Certificate Validation (7 marks)
**Q**: When a user visits https://www.incometax.gov.in, the browser validates the server's SSL/TLS certificate. Explain the 5-step validation process. What happens if validation fails at any step?

**Answer**:
**5-Step Certificate Validation Process**:

1. **Check Expiration Date**:
   - Certificate has "Valid From" and "Valid To" dates
   - Current date must be within validity period
   - Typical validity: 1 year (reduced from 2 years in 2020)
   - **Failure**: "Your connection is not private - NET::ERR_CERT_DATE_INVALID"

2. **Verify Domain Name**:
   - Certificate's Common Name (CN) or Subject Alternative Name (SAN) must match requested domain
   - Check: CN=*.incometax.gov.in or SAN=www.incometax.gov.in
   - Wildcard certificates: *.gov.in covers www.gov.in, api.gov.in but not sub.domain.gov.in
   - **Failure**: "Certificate name mismatch - NET::ERR_CERT_COMMON_NAME_INVALID"

3. **Verify Certificate Chain**:
   - Server certificate → Intermediate CA → Root CA
   - Each certificate signed by its parent's private key
   - Root CA must be in browser's trusted store (Mozilla/Microsoft/Apple trust stores)
   - Example chain: www.incometax.gov.in → DigiCert SHA2 Secure Server CA → DigiCert Global Root CA
   - **Failure**: "Authority invalid - NET::ERR_CERT_AUTHORITY_INVALID"

4. **Check Revocation Status**:
   - Certificate may be revoked (compromised private key, CA breach)
   - Two methods:
     - **CRL (Certificate Revocation List)**: Download list from CA, check serial number
     - **OCSP (Online Certificate Status Protocol)**: Real-time query to CA
   - OCSP Stapling: Server includes signed OCSP response (faster, privacy)
   - **Failure**: "Certificate revoked - NET::ERR_CERT_REVOKED"

5. **Verify Signature**:
   - Decrypt certificate signature using CA's public key
   - Compute hash of certificate content
   - Compare decrypted hash with computed hash
   - **Failure**: "Certificate signature invalid"

**Actions on Validation Failure**:
- Browser displays prominent warning (red screen)
- User can bypass (not recommended) with exception
- Automated systems should terminate connection
- Logs captured for security monitoring

**Additional Checks** (modern browsers):
- **Certificate Transparency (CT)**: Certificate logged in public CT logs
- **HSTS (HTTP Strict Transport Security)**: Enforce HTTPS, no fallback to HTTP
- **CAA Record**: DNS record specifies allowed CAs (prevents rogue certificates)

### Question 11: Bcrypt Cost Factor (5 marks)
**Q**: Explain bcrypt's cost factor. Calculate the time required to hash a password with cost factors 10, 12, and 14, given that cost 10 takes 100ms. Why not set cost to maximum value?

**Answer**:
**Bcrypt Cost Factor**:
- Cost factor n means 2^n iterations of hashing
- Higher cost = slower hashing = harder to brute-force
- Tuneable to keep up with hardware improvements

**Time Calculations**:
- Cost 10: 2^10 = 1,024 iterations → 100ms (given)
- Cost 12: 2^12 = 4,096 iterations → 100ms × 4 = 400ms
- Cost 14: 2^14 = 16,384 iterations → 100ms × 16 = 1,600ms = 1.6 seconds

**Formula**: Time(n) = Time(10) × 2^(n-10)

**Why Not Maximum Cost?**:
1. **User Experience**: Login delay > 2 seconds frustrates users
2. **DoS Risk**: Attacker floods login page with requests, server CPU exhausted
3. **Scalability**: High-traffic sites need faster authentication
4. **Diminishing Returns**: Cost 12-14 sufficient for current hardware

**Recommendations**:
- **Web Applications**: Cost 12 (400ms) - balances security and UX
- **Privileged Accounts**: Cost 14 (1.6s) - acceptable for admins
- **Re-evaluate Annually**: As CPUs get faster, increase cost factor

**Example Attack Time** (8-char alphanumeric password):
- Combinations: 62^8 ≈ 218 trillion
- At 1 billion attempts/sec: 2.5 days
- With bcrypt cost 12: 2.5 days × 4096 ≈ 28 years

### Question 12: TOTP Implementation (8 marks)
**Q**: Explain Time-based One-Time Password (TOTP) algorithm as used in Google Authenticator. Include formula, time window, and security considerations for government employee authentication.

**Answer**:
**TOTP Algorithm** (RFC 6238):

**Formula**: TOTP = HOTP(K, T)
where:
- K = shared secret (Base32-encoded, stored on server and authenticator app)
- T = (Current Unix Time - T0) / Time Step
- T0 = 0 (Unix epoch: 1970-01-01 00:00:00 UTC)
- Time Step = 30 seconds (standard)

**HOTP Formula**: HOTP(K, C) = Truncate(HMAC-SHA1(K, C))
- C = counter (for TOTP, C = T)
- HMAC-SHA1 produces 160-bit hash
- Truncate to 6-8 digit decimal number

**Step-by-Step Process**:

1. **Enrollment**:
   - Server generates random 160-bit secret key
   - Displays as QR code (otpauth://totp/GovPortal:user@gov.in?secret=BASE32SECRET&issuer=GovPortal)
   - User scans with authenticator app
   - App stores key securely

2. **Authentication**:
   - Current time: 1700000000 (Unix timestamp)
   - T = (1700000000 - 0) / 30 = 56666666
   - HMAC = HMAC-SHA1(secret_key, 56666666)
   - TOTP = Truncate(HMAC) → 6-digit code (e.g., 123456)
   - User enters code, server computes same value
   - Server accepts if match (within time window)

**Time Window Considerations**:
- **Current Window**: T (30 sec)
- **Previous Window**: T-1 (handles clock skew)
- **Next Window**: T+1 (handles network delay)
- Typically accept ±1 window (90 sec total validity)

**Security Considerations for Government Use**:

1. **Secret Generation**: 
   - Cryptographically random 160-bit (20-byte) secret
   - Unique per user
   - Never reuse or share

2. **Secure Storage**:
   - Server: Encrypt secret in database (AES-256)
   - App: Secure enclave (iOS Keychain, Android Keystore)

3. **Backup Codes**:
   - Generate 10 single-use codes during enrollment
   - User stores offline (printed, password manager)
   - If phone lost, use backup code + identity verification

4. **Throttling**:
   - Limit failed attempts (5 per 5 minutes)
   - Prevents brute-force (10^6 combinations)

5. **Clock Synchronization**:
   - Ensure server NTP-synced
   - Accept ±1 window for clock drift

6. **Phishing Resistance**: 
   - TOTP partially resistant (attacker needs real-time MITM)
   - FIDO2/WebAuthn fully phishing-resistant (upgrade path)

**Advantages Over SMS OTP**:
- No dependency on telecom network
- No SIM swap attacks
- No SS7 vulnerabilities
- Works offline

**Disadvantages**:
- Requires smartphone
- Secret sharing requires QR code or manual entry
- Lost phone = account lockout (mitigated by backup codes)

## Exam Tips and Tricks

### Key Formulas to Memorize
1. **Hash Properties**: Pre-image resistance, Second pre-image resistance, Collision resistance
2. **Birthday Attack**: 50% collision probability after 2^(n/2) hashes for n-bit hash
3. **HMAC Construction**: HMAC(K,M) = H((K ⊕ opad) || H((K ⊕ ipad) || M))
4. **TOTP**: TOTP = HOTP(K, (CurrentTime - T0) / TimeStep)
5. **Bcrypt Time**: Time(n) = Time(base) × 2^(n-base)

### Common Exam Patterns
1. **Compare and Contrast**: HMAC vs Digital Signatures, MD5 vs SHA-256, bcrypt vs Argon2
2. **Case Studies**: Aadhaar authentication, e-Sign service, DSC in e-tendering
3. **Security Analysis**: Identify vulnerabilities in password storage, session management, JWT
4. **Design Questions**: Design authentication system for government portal (MFA, password policy, session management)
5. **Calculations**: Password cracking time, TOTP window, hash collision probability

### Indian Context Topics
- **IT Act 2000**: Sections 3, 4, 5, 35 (digital signatures, electronic records)
- **CCA Guidelines**: DSC classes, CA licensing, certificate standards
- **RBI Guidelines**: 2FA/AFA for banking, transaction alerts, secure transmission
- **UIDAI Aadhaar**: Authentication types, accuracy rates, security architecture
- **CERT-In**: Password policy guidelines, incident reporting
- **Digital India**: e-Sign, DigiLocker, UMANG authentication

### Common Mistakes to Avoid
1. **MD5 for passwords**: Always use bcrypt/Argon2, not MD5/SHA-256
2. **No salt**: Salt mandatory, unique per password
3. **JWT in localStorage**: Use httpOnly cookies (XSS protection)
4. **Long JWT expiry**: Keep short (15 min), use refresh tokens
5. **Ignoring revocation**: Implement CRL/OCSP checking for certificates

### Quick Revision Checklist
- [ ] Hash functions: Properties, algorithms (MD5 broken, SHA-256 secure)
- [ ] HMAC: Symmetric, integrity + authenticity, faster than signatures
- [ ] Digital Signatures: Asymmetric, non-repudiation, legally valid (IT Act)
- [ ] Password Storage: bcrypt/Argon2 with salt, cost factor 12+
- [ ] MFA: Something you know + have + are, blocks 99.9% attacks
- [ ] Session Management: httpOnly, Secure, SameSite cookies, short timeout
- [ ] JWT: Validate signature, algorithm, expiration; short expiry
- [ ] TOTP: 30-sec window, HMAC-SHA1, phishing-resistant
- [ ] DSC: Class 2 (individuals), Class 3 (business), CCA regulates
- [ ] Aadhaar: Demographic (70%), Biometric (98%), OTP (100%)

### Time Management in Exam
- **2-mark questions**: 2-3 minutes (definition, brief explanation)
- **5-mark questions**: 6-7 minutes (comparison, process, example)
- **8-10 mark questions**: 12-15 minutes (detailed explanation, diagram, case study)
- **Numerical problems**: 5-7 minutes (show all steps, units)

### Answer Writing Tips
1. **Define terms**: Always start with definition
2. **Use diagrams**: Authentication flow, certificate chain, HMAC construction
3. **Provide examples**: Real-world (Aadhaar, e-Sign) and numerical
4. **Compare/contrast**: Use tables for clarity
5. **Conclude**: Summarize key points, mention compliance (IT Act, RBI)
6. **Indian context**: Mandatory for government exam - mention IT Act, CERT-In, CCA

---
**End of Chapter 04**

