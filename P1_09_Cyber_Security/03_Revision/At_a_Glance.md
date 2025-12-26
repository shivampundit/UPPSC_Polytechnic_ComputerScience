# At a Glance

## Security Foundations
**CIA**: Confidentiality + Integrity + Availability | **AAA**: Authentication + Authorization + Accounting  
**Zero Trust**: Verify explicitly, least privilege, assume breach | **Defense-in-Depth**: Layered controls

## Crypto Quick Reference
| Algorithm | Type | Use Case | Key Size |
|-----------|------|----------|----------|
| **AES-256-GCM** | Symmetric AEAD | Encryption + Auth | 256-bit |
| **ChaCha20-Poly1305** | Symmetric AEAD | Software-efficient | 256-bit |
| **RSA** | Asymmetric | Encryption, Signatures | 2048-4096 |
| **ECDSA/Ed25519** | Asymmetric | Signatures | 256-bit (equiv 3072 RSA) |
| **X25519** | Asymmetric | Key Exchange | 256-bit |
| **SHA-256** | Hash | Integrity | 256-bit output |
| **Argon2id** | KDF | Password hashing | Configurable memory/time |

**TLS 1.3**: 0-RTT, PFS mandatory (ECDHE), no RC4/3DES/MD5  
**PKI**: Root CA → Intermediate CA → End-Entity; OCSP for revocation

## Authentication Summary
- **MFA**: WebAuthn/FIDO2 (best; phishing-resistant) > TOTP (good) > Push (good) > SMS (weak)
- **OAuth 2.0**: Authorization; flows (Auth Code+PKCE, Client Credentials)
- **OIDC**: Authentication on OAuth2; ID token (JWT)
- **JWT**: Header.Payload.Signature; validate sig, exp, aud; reject alg=none
- **Session**: Regenerate ID after login; httpOnly+Secure+SameSite cookies; short expiry (15min access, 7d refresh)

## OWASP Top 10 2021 at a Glance
1. **A01**: Broken Access Control → Enforce checks every request  
2. **A02**: Cryptographic Failures → TLS 1.2+, encrypt at rest  
3. **A03**: Injection → Prepared statements, input validation  
4. **A04**: Insecure Design → Threat modeling (STRIDE)  
5. **A05**: Security Misconfiguration → Harden, generic errors  
6. **A06**: Vulnerable Components → SCA (Snyk), SBOM  
7. **A07**: Auth Failures → MFA, rate limiting, Argon2  
8. **A08**: Integrity Failures → Code signing, secure CI/CD  
9. **A09**: Logging Failures → SIEM, audit trail  
10. **A10**: SSRF → Whitelist URLs, network segmentation  

**XSS Defense**: CSP `script-src 'self'` + output encoding  
**CSRF Defense**: Anti-CSRF tokens + SameSite cookies (Strict/Lax)

## Network Security Matrix
| Technology | Purpose | Key Features |
|------------|---------|-------------|
| **NGFW** | Perimeter | L7 inspection, SSL decrypt, app/user awareness, IPS |
| **IDS/IPS** | Detection/Prevention | Signature, anomaly, behavioral; IPS blocks inline |
| **SIEM** | Monitoring | Log aggregation, correlation, UEBA, SOAR playbooks |
| **IPsec** | VPN | IKEv2 + ESP; site-to-site; encryption + integrity |
| **WireGuard** | VPN | ChaCha20-Poly1305, Curve25519; fast, simple |
| **WPA3** | Wi-Fi | SAE (vs PSK); forward secrecy; prevents offline attacks |
| **802.1X** | NAC | Port-based auth; Supplicant → Authenticator → RADIUS |

**Segmentation**: VLANs < Micro-segmentation (workload-level; zero trust)

## Malware & Response
**Ransomware**: Encrypt + extort; double extortion (exfil+encrypt) | **Mitigation**: Offline backups, patch, EDR  
**Fileless**: Memory-only; LOLBins (PowerShell) | **Detection**: Behavioral analysis, EDR  
**APT**: State-sponsored; long dwell; multi-stage | **Defense**: EDR, segmentation, threat intel  
**Kill Chain**: Recon → Weaponization → Delivery → Exploit → Install → C2 → Actions  
**MITRE ATT&CK**: Tactics (why) → Techniques (how) → Procedures (specific)

## Vulnerability Management
**CVSS v3.1**: 0.0-10.0 (None/Low/Med/High/Critical); Base + Temporal + Environmental  
**Prioritize**: CVSS + EPSS (exploit probability) + asset criticality  
**Patch Cadence**: Critical (immediate), High (7d), Medium (30d)  
**EDR**: Continuous monitoring, behavioral analysis, forensics, auto-isolate

## Hardening Checklist
- **Windows**: Credential Guard, AppLocker, BitLocker, Secure Boot, ASLR/DEP
- **Linux**: SELinux/AppArmor, iptables, LUKS, file permissions, disable unused services
- **General**: Least privilege, patch management, host firewall, CIS Benchmarks (L1/L2)

## Incident Response (NIST SP 800-61)
1. **Preparation**: IR plan, playbooks, tools, training  
2. **Detection & Analysis**: Triage, scope, IOCs  
3. **Containment, Eradication & Recovery**: Isolate, remove malware, restore  
4. **Post-Incident**: Lessons learned, root cause, update playbooks  

**Forensics**: Order of volatility (RAM > Disk > Logs); chain of custody; write blocker

## Risk & Compliance Formulas
- **ALE** = SLE × ARO (Annual Loss Expectancy = Single Loss × Annual Rate)  
- **RTO**: Recovery Time Objective (downtime tolerance)  
- **RPO**: Recovery Point Objective (data loss tolerance)  
- **CVSS**: Base (0-10) + Temporal (exploit available?) + Environmental (org context)  

**Compliance**: GDPR (72h breach notify), HIPAA (PHI), PCI-DSS (12 req), SOC 2 (Type I/II)  
**Frameworks**: NIST CSF (5 functions), ISO 27001 (ISMS), CIS Controls (18 prioritized)

## Critical Formulas & Concepts
```
Crypto:
- AES-GCM: unique nonce per encryption (reuse = catastrophic)
- HMAC = H((K ⊕ opad) || H((K ⊕ ipad) || M))
- Argon2: tune for 0.5-1s login delay
- Birthday attack: ~2^(n/2) for n-bit hash collision

Network:
- Channels = N(N−1)/2 for N people
- WPA3: SAE + forward secrecy
- IPsec: IKEv2 (Phase 1 IKE SA, Phase 2 IPsec SA) + ESP

Risk:
- ALE = SLE × ARO
- Risk = Likelihood × Impact
- CVSS: 0.0 (None), 0.1-3.9 (Low), 4.0-6.9 (Med), 7.0-8.9 (High), 9.0-10.0 (Critical)

Incident Response:
- MTTD: Mean Time To Detect
- MTTR: Mean Time To Respond
- RTO vs RPO: Time vs Data
```

## Exam Quick Tips
- CIA vs AAA: principles vs operations
- Symmetric (AES) fast; Asymmetric (RSA/ECC) for key exchange
- HMAC needs shared key; Digital Signature uses private key (non-repudiation)
- SAST (code) vs DAST (running app) vs SCA (dependencies)
- IDS alerts; IPS blocks
- WPA3 > WPA2; TOTP > SMS OTP
- Prepared statements prevent SQL injection
- MFA significantly reduces account takeover
- Zero Trust: context-aware, continuous verification
- MITRE ATT&CK: real-world adversary TTPs

