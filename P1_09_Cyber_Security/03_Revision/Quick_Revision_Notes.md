# Quick Revision Notes

## Core Security Principles
- **CIA Triad**: Confidentiality (encryption, access control), Integrity (hashing, MACs), Availability (redundancy, DDoS mitigation)
- **AAA**: Authentication (who are you?), Authorization (what can you do?), Accounting (what did you do?)
- **Defense-in-Depth**: Multiple overlapping layers (perimeter, network, host, app, data)
- **Zero Trust**: Never trust, always verify; context-aware access; assume breach
- **Least Privilege**: Minimal necessary permissions; reduce attack surface

## Cryptography Essentials
- **Symmetric**: AES-256-GCM (AEAD; nonce never reuse), ChaCha20-Poly1305 (software-efficient)
- **Asymmetric**: RSA 2048+ (OAEP padding), ECC (Curve25519: X25519 key exchange, Ed25519 signatures)
- **Hashing**: SHA-256/SHA-3 (collision-resistant); HMAC (integrity+auth with shared key)
- **Passwords**: Argon2id (memory-hard, GPU-resistant) + unique salt per user; never plaintext
- **TLS 1.3**: 0-RTT, mandatory PFS (ECDHE), removed weak ciphers (RC4, 3DES), encrypted Server Hello
- **PKI**: X.509 certs; trust chain (Root CA → Intermediate → End-Entity); revocation (OCSP > CRL)

## Authentication & Identity
- **MFA**: TOTP (time-based OTP; 30s window), Push notifications, **WebAuthn/FIDO2** (phishing-resistant; YubiKey)
- **OAuth 2.0**: Authorization framework; flows (Authorization Code + PKCE for mobile/SPA, Client Credentials for M2M)
- **OIDC**: Authentication layer on OAuth2; ID token (JWT) + UserInfo endpoint
- **JWT**: Header.Payload.Signature (Base64); validate signature, expiration, audience; **alg=none** bypass vulnerability
- **Kerberos**: Ticket-based SSO; TGT from AS, Service Ticket from TGS; Kerberoasting (offline crack service tickets)

## Network Security
- **Firewalls**: Packet filtering (stateless) < Stateful inspection < **NGFW** (Layer 7, app/user awareness, SSL decrypt, IPS)
- **IDS/IPS**: IDS (passive alerts), IPS (inline blocking); detection methods (signature, anomaly, behavioral)
- **SIEM**: Log aggregation, correlation rules, UEBA (ML anomaly detection), SOAR (automated playbooks)
- **VPN**: **IPsec** (IKEv2 + ESP; site-to-site/remote), SSL VPN (Layer 7; clientless/client-based), **WireGuard** (Noise, ChaCha20-Poly1305)
- **Wi-Fi**: **WPA3** (SAE replaces PSK; forward secrecy); 802.1X (port-based NAC; EAP-TLS certs, PEAP pwd)
- **Segmentation**: VLANs (network layer), **Micro-segmentation** (workload-level; zero trust; NSX/ACI)

## Application Security (OWASP Top 10 2021)
1. **Broken Access Control**: IDOR, missing function checks; enforce checks on every request
2. **Cryptographic Failures**: Weak crypto, hardcoded secrets; use TLS 1.2+, encrypt at rest (AES-256)
3. **Injection**: SQL, NoSQL, OS command; use **parameterized queries/prepared statements**, input validation (whitelist)
4. **Insecure Design**: No threat modeling; use STRIDE, security requirements
5. **Security Misconfiguration**: Default creds, verbose errors; harden (CIS Benchmarks), generic error messages
6. **Vulnerable Components**: Outdated libraries; **SCA tools** (Snyk, Dependabot), SBOM
7. **Auth Failures**: Credential stuffing, weak passwords; MFA, rate limiting, Argon2
8. **Integrity Failures**: Unsigned updates, insecure CI/CD; code signing, pipeline security
9. **Logging Failures**: No audit trail; centralized logging (SIEM), log security events
10. **SSRF**: Server requests internal resources; whitelist URLs, network segmentation

- **XSS**: Reflected, Stored, DOM-based; **CSP** (Content Security Policy: `script-src 'self'`), output encoding
- **CSRF**: Anti-CSRF tokens (synchronizer pattern), **SameSite cookies** (Strict/Lax), verify Origin/Referer
- **SAST**: Static code analysis (SonarQube, Checkmarx); early in SDLC
- **DAST**: Dynamic testing on running app (OWASP ZAP, Burp Suite); runtime issues

## Malware & Threats
- **Ransomware**: Encrypt files + demand payment; **double extortion** (exfiltrate + encrypt); mitigation: offline backups, patching, EDR
- **Fileless Malware**: Memory-resident; LOLBins (PowerShell, WMI); detected via behavioral analysis
- **APT**: State-sponsored; long dwell time; multi-stage; examples: Lazarus, APT29
- **IOCs**: File hashes, IPs/domains, registry keys; **MITRE ATT&CK** (Tactics → Techniques → Procedures)
- **Kill Chain**: Recon → Weaponization → Delivery → Exploitation → Installation → C2 → Actions

## Vulnerability Management
- **CVSS v3.1**: 0.0-10.0 (None/Low/Medium/High/Critical); Base + Temporal + Environmental scores
- **Prioritization**: CVSS + EPSS (Exploit Prediction) + asset criticality + threat intel
- **Patch Management**: Critical (immediate), High (7 days), Medium (30 days); test dev → staging → prod
- **EDR**: Endpoint Detection & Response; continuous monitoring, behavioral analysis, forensics, auto-response (isolate host)

## OS Hardening
- **Principles**: Least privilege, disable unnecessary services, patching, host firewall, ASLR/DEP
- **Windows**: Credential Guard (isolate LSASS), AppLocker/WDAC (whitelisting), BitLocker (FDE), Secure Boot
- **Linux**: SELinux/AppArmor (MAC), iptables/nftables, LUKS (disk encryption), file permissions (chmod)
- **CIS Benchmarks**: Secure config baselines; Level 1 (basic), Level 2 (defense-in-depth)

## Incident Response & Governance
- **NIST SP 800-61 Phases**: Preparation → Detection & Analysis → Containment, Eradication & Recovery → Post-Incident (lessons learned)
- **Forensics**: Order of volatility (RAM > Disk > Logs); **chain of custody** (document who/when/why); write blocker
- **BCP/DR**: **RTO** (Recovery Time Objective; downtime tolerance), **RPO** (Recovery Point Objective; data loss tolerance)
- **Risk**: **ALE** = SLE × ARO (Quantitative); Risk matrix (Qualitative); Treatment (avoid, mitigate, transfer, accept)
- **Compliance**: **GDPR** (72h breach notification, right to erasure), **HIPAA** (PHI protection), **PCI-DSS** (12 requirements for card data), **SOC 2** (Type I design, Type II effectiveness)
- **Frameworks**: NIST CSF (Identify → Protect → Detect → Respond → Recover), ISO 27001 (ISMS certification), CIS Controls (18 prioritized actions)

## Advanced Concepts
- **Post-Quantum Crypto**: NIST standards (Kyber, Dilithium, SPHINCS+); resist Shor's algorithm
- **Certificate Transparency**: Public logs detect rogue certs
- **MITRE ATT&CK**: Threat modeling framework; Tactics → Techniques (T1003 credential dumping)
- **Red/Blue/Purple Team**: Red (offensive), Blue (defensive), Purple (collaboration)
- **STRIDE**: Threat modeling (Spoofing, Tampering, Repudiation, Info Disclosure, DoS, Elevation)
- **Security Headers**: HSTS (enforce HTTPS), CSP (restrict resources), X-Frame-Options (clickjacking)

## Common Pitfalls & Quick Fixes
- **GCM nonce reuse** → Catastrophic; use XChaCha20-Poly1305 (nonce-misuse resistant)
- **JWT alg=none** → Always validate algorithm field
- **SQL Injection** → Prepared statements, never string concatenation
- **Session fixation** → Regenerate session ID after login
- **Default credentials** → Force change on first login
- **Missing MFA** → Enable for all privileged accounts
- **No logging** → Centralized SIEM with retention policy
- **Unpatched systems** → Automate patch management
- **Weak passwords** → Enforce complexity + Argon2 + MFA

