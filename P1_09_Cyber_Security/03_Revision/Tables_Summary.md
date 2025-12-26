# Tables Summary

## 1. Cryptographic Algorithm Comparison

| Algorithm | Type | Key Size | Speed | Use Case | Strength |
|-----------|------|----------|-------|----------|----------|
| **AES-128-GCM** | Symmetric AEAD | 128-bit | Very Fast | Bulk encryption | 2^128 operations |
| **AES-256-GCM** | Symmetric AEAD | 256-bit | Fast | High-security encryption | 2^256 operations |
| **ChaCha20-Poly1305** | Symmetric AEAD | 256-bit | Very Fast (SW) | Mobile/embedded | 2^256 operations |
| **3DES** | Symmetric | 112-bit eff | Slow | Legacy (deprecated) | Meet-in-middle attack |
| **RSA-2048** | Asymmetric | 2048-bit | Slow | Encryption, signatures | Factorization problem |
| **RSA-4096** | Asymmetric | 4096-bit | Very Slow | High-security | Factorization problem |
| **ECDSA P-256** | Asymmetric | 256-bit | Fast | Digital signatures | Discrete log (ECDLP) |
| **Ed25519** | Asymmetric | 256-bit | Very Fast | Signatures (preferred) | Twisted Edwards curve |
| **X25519** | Asymmetric | 256-bit | Very Fast | Key exchange (DH) | Curve25519 ECDH |
| **SHA-1** | Hash | — | Fast | Deprecated (collisions) | 2^80 collision attacks |
| **SHA-256** | Hash | — | Fast | Integrity, digital sigs | 2^128 collision resistance |
| **SHA-3-256** | Hash | — | Fast | Alternative to SHA-2 | Sponge construction |
| **bcrypt** | KDF | — | Slow (tunable) | Password hashing (legacy) | Blowfish-based |
| **Argon2id** | KDF | — | Slow (tunable) | Password hashing (best) | Memory-hard, GPU-resist |

## 2. TLS/SSL Versions

| Version | Year | Status | Key Features | Vulnerabilities |
|---------|------|--------|--------------|-----------------|
| **SSL 2.0** | 1995 | **Deprecated** | Original | Multiple fatal flaws (DROWN) |
| **SSL 3.0** | 1996 | **Deprecated** | Improved SSL2 | POODLE attack |
| **TLS 1.0** | 1999 | **Deprecated** | SSL successor | BEAST, CRIME attacks |
| **TLS 1.1** | 2006 | **Deprecated** | IV improvements | Weak compared to 1.2+ |
| **TLS 1.2** | 2008 | Acceptable | AEAD, SHA-256, flexible | Depends on cipher config |
| **TLS 1.3** | 2018 | **Recommended** | 0-RTT, PFS mandatory, removed weak ciphers | Minimal attack surface |

## 3. Authentication Methods Comparison

| Method | Security Level | Phishing Resistant | Cost | Usability | Examples |
|--------|----------------|-------------------|------|-----------|----------|
| **Password** | Low | No | Free | Easy | — |
| **Password + Complexity** | Low-Medium | No | Free | Medium | 12+ chars, symbols |
| **SMS OTP** | Medium | No (SIM swap) | Low | Easy | Text message codes |
| **TOTP (Authenticator App)** | High | No | Free | Medium | Google Authenticator |
| **Push Notification** | High | Partial | Low | Easy | Duo Mobile, MS Auth |
| **WebAuthn/FIDO2** | Very High | **Yes** | Medium | Easy | YubiKey, TouchID |
| **Smart Card** | Very High | Yes | High | Medium | PIV/CAC cards |
| **Biometric** | High | Partial | Medium | Easy | Fingerprint, Face ID |

## 4. OAuth 2.0 vs SAML vs OIDC

| Feature | OAuth 2.0 | SAML 2.0 | OpenID Connect |
|---------|-----------|----------|----------------|
| **Purpose** | **Authorization** | Authentication + Auth | **Authentication** |
| **Data Format** | JSON (tokens) | XML (assertions) | JSON (JWT) |
| **Use Case** | API access delegation | Enterprise SSO | Consumer SSO + API |
| **Token Type** | Access Token, Refresh | SAML Assertion | ID Token + Access Token |
| **Mobile-Friendly** | Yes | No (verbose XML) | Yes |
| **Complexity** | Medium | High | Medium |
| **Example** | Google APIs access | Corporate SSO (ADFS) | "Sign in with Google" |

## 5. Firewall Types

| Type | Layer | Features | Pros | Cons | Use Case |
|------|-------|----------|------|------|----------|
| **Packet Filtering** | L3-L4 | IP/port rules | Fast, simple | No context awareness | Basic perimeter |
| **Stateful Inspection** | L3-L4 | Connection tracking | Faster than proxy | Limited app visibility | Most networks |
| **Proxy Firewall** | L7 | Full packet inspection | Deep inspection | Slow, CPU-intensive | High-security |
| **NGFW** | L2-L7 | App/user awareness, IPS, SSL decrypt, threat intel | Comprehensive | Expensive, complex | Modern enterprise |
| **WAF** | L7 | HTTP/HTTPS only | OWASP Top 10 protection | Web apps only | Web servers |

## 6. IDS vs IPS

| Feature | IDS (Intrusion Detection) | IPS (Intrusion Prevention) |
|---------|---------------------------|---------------------------|
| **Deployment** | **Passive** (span port, tap) | **Inline** (between segments) |
| **Action** | Alert only | Block + Alert |
| **Risk** | No service disruption | False positive blocks traffic |
| **Response Time** | Post-event | Real-time |
| **Use Case** | Monitoring, forensics | Active defense |
| **Examples** | Snort (IDS mode), Suricata | Snort (IPS mode), Palo Alto IPS |

## 7. VPN Comparison

| Feature | IPsec | SSL/TLS VPN | WireGuard |
|---------|-------|-------------|-----------|
| **Layer** | L3 (network) | L4-L7 (transport/app) | L3 (network) |
| **Protocol** | ESP (50), AH (51), IKE (UDP 500) | TCP 443 | UDP 51820 |
| **Encryption** | AES, 3DES | AES-GCM | ChaCha20-Poly1305 |
| **Auth** | Certs, PSK | Certs, username/pwd | Curve25519 keys |
| **Use Case** | Site-to-site, remote access | Remote access (clientless) | Fast, simple tunnels |
| **Complexity** | High (many options) | Medium | Low (minimal config) |
| **Performance** | Good | Medium (SSL overhead) | Excellent (lean code) |

## 8. OWASP Top 10 2021 with Mitigations

| Rank | Vulnerability | Attack Example | Mitigation |
|------|---------------|----------------|------------|
| **A01** | Broken Access Control | IDOR, privilege escalation | Enforce server-side checks, deny by default |
| **A02** | Cryptographic Failures | Exposed passwords, weak TLS | TLS 1.2+, encrypt at rest (AES-256), no hardcoded secrets |
| **A03** | Injection | SQL, NoSQL, OS command | Prepared statements, input validation (whitelist), WAF |
| **A04** | Insecure Design | No threat modeling | STRIDE, security requirements, abuse cases |
| **A05** | Security Misconfiguration | Default creds, verbose errors | Harden (CIS), generic errors, automated scanning |
| **A06** | Vulnerable Components | Log4Shell, outdated libs | SCA (Snyk, Dependabot), SBOM, patch ASAP |
| **A07** | Auth Failures | Credential stuffing, weak pwd | MFA, Argon2, rate limiting, breach monitoring |
| **A08** | Integrity Failures | Unsigned updates, insecure CI/CD | Code signing, secure pipelines, SRI |
| **A09** | Logging Failures | No audit trail | SIEM, log security events (auth, access), retention |
| **A10** | SSRF | Server requests internal IPs | Whitelist URLs, network segmentation, deny private IPs |

## 9. Malware Types & Defenses

| Malware Type | Behavior | Defense |
|--------------|----------|---------|
| **Virus** | Self-replicating code attached to files | AV signatures, hashing, EDR |
| **Worm** | Self-propagating over network | Network segmentation, patching, IPS |
| **Trojan** | Masquerades as legitimate software | Code signing verification, sandbox testing |
| **Ransomware** | Encrypts files + demands payment | Offline backups (3-2-1 rule), EDR, patching |
| **Spyware** | Steals data (keyloggers, screen capture) | EDR behavioral analysis, privilege reduction |
| **Rootkit** | Hides malware via OS manipulation | Boot-level scanning, UEFI Secure Boot, EDR |
| **Fileless** | Memory-resident (PowerShell, WMI) | EDR, PowerShell logging/constraints, app control |
| **APT** | Long-term targeted attack | Threat intel, segmentation, SIEM correlation, EDR |

## 10. CVSS v3.1 Severity Ratings

| CVSS Score | Severity | Priority | Typical SLA |
|------------|----------|----------|-------------|
| **0.0** | None | Informational | No action |
| **0.1 - 3.9** | Low | P3 | 90 days |
| **4.0 - 6.9** | Medium | P2 | 30 days |
| **7.0 - 8.9** | High | P1 | 7 days |
| **9.0 - 10.0** | Critical | P0 | Immediate (24-48h) |

**CVSS Components**:  
- **Base**: Exploitability (AV, AC, PR, UI) + Impact (C, I, A)  
- **Temporal**: Exploit code maturity, remediation level, report confidence  
- **Environmental**: Org-specific (modified base + CR, IR, AR)

## 11. Compliance Framework Comparison

| Framework | Scope | Mandatory? | Frequency | Focus |
|-----------|-------|------------|-----------|-------|
| **GDPR** | EU personal data | Yes (fines up to 4% revenue) | Ongoing | Privacy, consent, breach notification (72h) |
| **HIPAA** | US healthcare (PHI) | Yes (civil/criminal penalties) | Ongoing | Confidentiality, integrity, availability of PHI |
| **PCI-DSS** | Payment card data | Yes (by card brands) | Annual | Protect cardholder data (12 requirements, 6 goals) |
| **SOC 2 Type I** | Service orgs (US) | No (voluntary) | Point-in-time | Security control design (TSC: Security, Availability, PI, Conf, Privacy) |
| **SOC 2 Type II** | Service orgs (US) | No (voluntary) | 3-12 months | Operating effectiveness over time |
| **ISO 27001** | Any organization | No (voluntary cert) | 3-year cert cycle | ISMS (Information Security Management System), Annex A controls |
| **NIST CSF** | Any organization (US) | No (voluntary) | Ongoing | 5 functions (Identify, Protect, Detect, Respond, Recover) |
| **FedRAMP** | US federal cloud services | Yes (federal contracts) | Annual | Cloud security (Low/Moderate/High impact) |

## 12. Incident Response Phases (NIST SP 800-61)

| Phase | Activities | Key Outputs |
|-------|------------|-------------|
| **1. Preparation** | IR plan, playbooks, training, tools, stakeholder contacts | IR plan, communication templates, tool inventory |
| **2. Detection & Analysis** | Triage alerts, scope incident, collect IOCs, determine severity | Incident severity, IOCs, scope assessment |
| **3. Containment, Eradication & Recovery** | Isolate affected systems, remove malware, restore from backups, patch vulnerabilities | Contained systems, eradicated threats, restored services |
| **4. Post-Incident** | Lessons learned meeting, root cause analysis, update playbooks, evidence retention | Post-mortem report, updated IR procedures, policy changes |

## 13. BCP/DR Metrics

| Metric | Definition | Example Target | Measurement |
|--------|------------|----------------|-------------|
| **RTO** | Recovery Time Objective (downtime tolerance) | 4 hours | Time from incident to service restoration |
| **RPO** | Recovery Point Objective (data loss tolerance) | 15 minutes | Time between last backup and incident |
| **MTTR** | Mean Time To Recover | 2 hours | Average time to restore service |
| **MTTD** | Mean Time To Detect | 30 minutes | Average time to detect incident |
| **WRT** | Work Recovery Time | 1 hour | Time to resume normal operations after service restore |

## 14. Risk Assessment Methods

| Method | Type | Approach | Output | Use Case |
|--------|------|----------|--------|----------|
| **Quantitative** | Numerical | ALE = SLE × ARO | Dollar values | Cost-benefit analysis, ROI |
| **Qualitative** | Descriptive | Risk matrix (Likelihood × Impact) | High/Med/Low | Quick assessment, non-financial |
| **Delphi** | Consensus | Expert panel anonymously iterates | Consensus estimate | Uncertain scenarios |
| **Bowtie** | Visual | Threat → Event → Consequence | Diagram showing barriers | Complex risk scenarios |
| **Monte Carlo** | Simulation | Probabilistic modeling (1000+ runs) | Probability distribution | Schedule/cost risk |

**Risk Treatment**: **Avoid** (eliminate), **Mitigate** (reduce), **Transfer** (insurance), **Accept** (acknowledge)

