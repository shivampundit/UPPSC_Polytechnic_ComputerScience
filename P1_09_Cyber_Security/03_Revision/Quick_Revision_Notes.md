# Quick Revision Notes: Cyber Security

## 1. Information Security Fundamentals

### What is Information Security?
**Protection of information and information systems** from unauthorized access, use, disclosure, disruption, modification, or destruction

### Information Security Goals (CIA Triad + Extended)
```
       Confidentiality
            /  \
           /    \
     Integrity--Availability
```

| Goal | Description | Example Threat | Protection |
|------|-------------|----------------|------------|
| **Confidentiality** | Only authorized access | Eavesdropping, theft | Encryption, access control |
| **Integrity** | Data accuracy, consistency | Tampering, corruption | Hashing, digital signatures |
| **Availability** | Resources accessible when needed | DoS attacks, hardware failure | Redundancy, backups |
| **Authentication** | Verify identity | Impersonation | Passwords, biometrics |
| **Non-repudiation** | Cannot deny action | False denial | Digital signatures, logs |
| **Authorization** | Determine access rights | Privilege escalation | Access control lists |

### Information System Types
| Type | Description | Examples |
|------|-------------|----------|
| **TPS (Transaction Processing)** | Day-to-day operations | Banking, order processing |
| **MIS (Management Information)** | Reports for managers | Sales reports, inventory |
| **DSS (Decision Support)** | Support complex decisions | Forecasting, "what-if" analysis |
| **EIS (Executive Information)** | Strategic information for executives | Dashboards, KPIs |
| **ES (Expert System)** | AI-based problem solving | Medical diagnosis, loan approval |

### Threat Landscape

#### Threat Actors
| Actor | Motivation | Sophistication | Examples |
|-------|------------|----------------|----------|
| **Hacktivists** | Political/social cause | Medium | Anonymous, WikiLeaks |
| **Cybercriminals** | Financial gain | Medium-High | Ransomware gangs |
| **Nation-States** | Espionage, warfare | Very High | APT groups (APT28, APT29) |
| **Insiders** | Revenge, greed | Varies | Disgruntled employees |
| **Script Kiddies** | Curiosity, fame | Low | Using pre-made tools |

#### Threat Types
- **Malware:** Viruses, worms, trojans, ransomware
- **Phishing:** Social engineering via fake emails
- **DDoS:** Overwhelm with traffic
- **SQL Injection:** Exploit database vulnerabilities
- **Zero-Day:** Unknown vulnerabilities
- **Advanced Persistent Threat (APT):** Long-term targeted attack

### Defense in Depth (Layered Security)
```
┌─────────────────────────────────┐
│ Policies, Procedures, Awareness │ ← Security Culture
├─────────────────────────────────┤
│      Physical Security          │ ← Guards, locks, CCTV
├─────────────────────────────────┤
│      Perimeter Defense          │ ← Firewalls, IDS/IPS
├─────────────────────────────────┤
│      Network Security           │ ← VPN, segmentation
├─────────────────────────────────┤
│      Host Security              │ ← Antivirus, patches
├─────────────────────────────────┤
│      Application Security       │ ← Code review, input validation
├─────────────────────────────────┤
│      Data Security              │ ← Encryption, access control
└─────────────────────────────────┘
```

### Risk Management
```
Risk = Threat × Vulnerability × Impact

Risk Assessment Process:
1. Identify Assets
2. Identify Threats
3. Identify Vulnerabilities
4. Assess Likelihood & Impact
5. Calculate Risk Exposure
6. Prioritize Risks
7. Select Controls
8. Monitor & Review
```

**Risk Treatment:**
- **Accept:** Acknowledge, do nothing (low risk)
- **Avoid:** Eliminate activity causing risk
- **Mitigate:** Reduce likelihood/impact (controls)
- **Transfer:** Insurance, outsourcing

---

## 2. Cryptography & Encryption

### Cryptography Basics
**Plaintext → Encryption (with Key) → Ciphertext → Decryption (with Key) → Plaintext**

### Kerckhoffs' Principle
**Security should rely on key secrecy, not algorithm secrecy**
- Algorithm can be public (peer-reviewed, trusted)
- Only key must be secret

### Cipher Types

#### Substitution Ciphers
**Replace each character** with another

**Caesar Cipher:** Shift by k positions
```
Plaintext:  HELLO
Key: 3
Ciphertext: KHOOR

Decrypt: Shift back by 3
```
**Weakness:** Only 25 possible keys, easy brute-force

**Monoalphabetic:** Random substitution (26! keys)
**Weakness:** Frequency analysis (E, T, A most common in English)

**Polyalphabetic (Vigenère):** Multiple Caesar ciphers
```
Plaintext:  ATTACKATDAWN
Key:        LEMONLEMONLE
Ciphertext: LXFOPVEFRNHR
```
**Weakness:** Kasiski examination, index of coincidence

#### Transposition Ciphers
**Rearrange character order** (scramble)
- Columnar transposition
- Rail fence cipher

### Modern Cryptography

#### Symmetric Encryption (Secret Key)
**Same key for encryption and decryption**

| Algorithm | Key Size | Block Size | Notes |
|-----------|----------|------------|-------|
| **DES** | 56-bit | 64-bit | Obsolete (broken) |
| **3DES** | 168-bit | 64-bit | Slow, legacy |
| **AES** | 128/192/256-bit | 128-bit | Current standard |
| **Blowfish** | 32-448 bit | 64-bit | Fast, license-free |
| **ChaCha20** | 256-bit | Stream | Modern, fast |

**Pros:** Fast, efficient
**Cons:** Key distribution problem (how to share key securely?)

#### Block Cipher Modes
| Mode | Description | Parallel? | IV Required? | Use Case |
|------|-------------|-----------|--------------|----------|
| **ECB** | Each block encrypted independently | Yes (Enc/Dec) | No | Never use (patterns visible) |
| **CBC** | Each block XORed with previous ciphertext | Dec only | Yes | General purpose |
| **CFB** | Convert block cipher to stream cipher | Dec only | Yes | Real-time |
| **OFB** | Generate keystream, XOR with plaintext | Yes | Yes | Error propagation limited |
| **CTR** | Counter mode, parallel | Yes (Enc/Dec) | Yes (nonce) | High performance, random access |
| **GCM** | Counter + authentication (AEAD) | Yes | Yes | Modern (TLS 1.3) |

#### Asymmetric Encryption (Public Key)
**Public key encrypts, private key decrypts** (or vice versa for signatures)

**RSA Algorithm:**
1. **Key Generation:**
   - Choose large primes $p, q$
   - Compute $n = p \times q$
   - Compute $\phi(n) = (p-1)(q-1)$
   - Choose $e$ (public exponent): $1 < e < \phi(n)$, $\gcd(e, \phi(n)) = 1$ (commonly 65537)
   - Compute $d$ (private exponent): $d \times e \equiv 1 \pmod{\phi(n)}$
   - **Public key:** $(e, n)$, **Private key:** $(d, n)$

2. **Encryption:** $C = M^e \bmod n$
3. **Decryption:** $M = C^d \bmod n$

**Example (small numbers):**
- $p=7, q=11$ → $n=77, \phi(n)=60$
- $e=13$ (coprime to 60)
- $d=37$ (since $13 \times 37 = 481 = 8 \times 60 + 1$)
- Encrypt $M=10$: $C = 10^{13} \bmod 77 = 43$
- Decrypt $C=43$: $M = 43^{37} \bmod 77 = 10$ ✓

**Other Asymmetric Algorithms:**
- **Diffie-Hellman:** Key exchange (not encryption)
- **ECC (Elliptic Curve):** Smaller keys (256-bit ECC ≈ 3072-bit RSA)
- **ElGamal:** Based on discrete logarithm

**Pros:** Solves key distribution, enables digital signatures
**Cons:** Slow (1000× slower than symmetric), limited message size

### Hybrid Encryption (Best Practice)
1. Generate random symmetric key (session key)
2. Encrypt data with session key (fast)
3. Encrypt session key with recipient's public key (small)
4. Send encrypted data + encrypted session key

---

## 3. Hashing & Digital Signatures

### Hash Functions
**One-way function:** Message → Fixed-size digest
```
h("Hello") = 185f8db32271fe25f561a6fc938b2e26...
```

**Properties:**
1. **Deterministic:** Same input → same output
2. **Fast:** Quick to compute
3. **One-way:** Cannot reverse (find input from hash)
4. **Collision-resistant:** Hard to find $x \neq y$ where $h(x) = h(y)$
5. **Avalanche effect:** Small input change → large hash change

### Hash Algorithms
| Algorithm | Output Size | Status |
|-----------|-------------|--------|
| **MD5** | 128-bit | Broken (collisions found) |
| **SHA-1** | 160-bit | Deprecated (collisions possible) |
| **SHA-256** | 256-bit | Secure (Bitcoin, TLS) |
| **SHA-3** | 224/256/384/512-bit | Latest standard |
| **BLAKE2** | Variable | Fast, modern |

**Uses:**
- **Password storage:** Store $h(password)$, not password
- **Data integrity:** Verify file unchanged (checksums)
- **Digital signatures:** Sign hash, not entire document
- **Blockchain:** Link blocks via hashes

### Digital Signatures
**Prove authenticity and integrity** using asymmetric crypto

**Process:**
1. **Sign:** Hash message, encrypt hash with private key → signature
2. **Verify:** Decrypt signature with public key → hash1; Hash received message → hash2; Compare hash1 == hash2

```
Sender:
  Message → Hash → Encrypt with private key → Signature
  Send: Message + Signature

Receiver:
  Signature → Decrypt with public key → Hash1
  Message → Hash → Hash2
  If Hash1 == Hash2: Authentic ✓
```

**Properties:**
- **Authentication:** Proves sender identity
- **Integrity:** Detects tampering
- **Non-repudiation:** Sender cannot deny

### PKI (Public Key Infrastructure)
**Framework for managing digital certificates**

**Components:**
- **CA (Certificate Authority):** Issues certificates (e.g., DigiCert, Let's Encrypt)
- **RA (Registration Authority):** Verifies identity before CA issues cert
- **Certificate:** Binds public key to identity (name, email, domain)
- **CRL (Certificate Revocation List):** Invalid certificates
- **OCSP (Online Certificate Status Protocol):** Real-time validity check

**X.509 Certificate Contents:**
- Version, Serial number
- Signature algorithm
- Issuer (CA name)
- Validity period (not before/after)
- Subject (owner name)
- Subject public key
- CA's digital signature

**Certificate Chain:** Root CA → Intermediate CA → End-entity certificate

### Authentication Factors
| Factor | Type | Examples |
|--------|------|----------|
| **Something you know** | Knowledge | Password, PIN, security questions |
| **Something you have** | Possession | Smart card, OTP token, phone |
| **Something you are** | Biometric | Fingerprint, iris, face |
| **Somewhere you are** | Location | GPS, IP geolocation |
| **Something you do** | Behavioral | Typing pattern, gait |

**Multi-Factor Authentication (MFA):** Two or more different factor types (e.g., password + OTP)

---

## 4. Network Security: Firewalls, IDS, VPN

### Firewalls
**Barrier between trusted and untrusted networks**

#### Firewall Types
| Type | OSI Layer | Inspection | Performance | Security |
|------|-----------|------------|-------------|----------|
| **Packet Filter** | 3-4 (Network/Transport) | Headers only | Fast | Basic |
| **Stateful Inspection** | 3-4 | Headers + connection state | Good | Better |
| **Application (Proxy)** | 7 (Application) | Full payload | Slow | Best |
| **Next-Gen (NGFW)** | All | Deep packet inspection, IPS | Good | Advanced |
| **WAF (Web App Firewall)** | 7 | HTTP/HTTPS traffic | Good | Web-specific |

#### Firewall Rules Example
```
Rule | Source    | Dest      | Port | Protocol | Action
-----|-----------|-----------|------|----------|-------
1    | Any       | 10.0.0.5  | 80   | TCP      | ALLOW
2    | 10.0.0.0/24| Any      | Any  | Any      | ALLOW
3    | Any       | Any       | Any  | Any      | DENY
```
**Default Policy:** Usually DENY (whitelist approach)

#### Firewall Architecture
- **Screened Subnet (DMZ):**
  ```
  Internet → Firewall1 → DMZ (web server) → Firewall2 → Internal Network
  ```
  - DMZ: Public-facing servers (isolated from internal network)

### Intrusion Detection/Prevention Systems

#### IDS (Intrusion Detection System)
**Monitors traffic, alerts on suspicious activity** (passive)

**Detection Methods:**
1. **Signature-based:** Match known attack patterns
   - **Pros:** Low false positives
   - **Cons:** Cannot detect new attacks (zero-days)
2. **Anomaly-based:** Detect deviations from normal behavior
   - **Pros:** Can detect unknown attacks
   - **Cons:** High false positives

**Types:**
- **NIDS (Network IDS):** Monitor network traffic (e.g., Snort, Suricata)
- **HIDS (Host IDS):** Monitor single host (e.g., OSSEC, Tripwire)

#### IPS (Intrusion Prevention System)
**IDS + Actively blocks attacks** (inline, active)

| Feature | IDS | IPS | Firewall |
|---------|-----|-----|----------|
| **Position** | Out-of-band (monitor) | Inline (block) | Inline (allow/deny) |
| **Action** | Alert only | Block malicious | Allow whitelisted |
| **Focus** | Detect attacks | Prevent attacks | AccessControl |

### VPN (Virtual Private Network)
**Encrypted tunnel** over public network (Internet)

**Types:**
| Type | Use Case | Encryption | Protocols |
|------|----------|------------|-----------|
| **Remote Access VPN** | Employee → Corporate LAN | End-to-site | SSL/TLS (OpenVPN), IPsec |
| **Site-to-Site VPN** | Office A ↔ Office B | Site-to-site | IPsec, MPLS |
| **SSL VPN** | Browser-based access | Application-level | TLS |

**IPsec (IP Security):**
- **AH (Authentication Header):** Integrity + authentication (no encryption)
- **ESP (Encapsulating Security Payload):** Encryption + integrity + authentication
- **Modes:**
  - **Transport:** Encrypt payload only (end-to-end)
  - **Tunnel:** Encrypt entire IP packet (gateway-to-gateway)

**Protocols:**
- **IKE (Internet Key Exchange):** Negotiate keys, establish SA (Security Association)

### Access Control Models
| Model | Description | Example |
|-------|-------------|---------|
| **DAC (Discretionary)** | Owner controls access | Unix file permissions (chmod) |
| **MAC (Mandatory)** | System enforces policy (labels) | Military classifications (Top Secret, Secret) |
| **RBAC (Role-Based)** | Access based on job role | Admin, Manager, User |
| **ABAC (Attribute-Based)** | Access based on attributes | Time, location, clearance level |

**Access Control Matrix:**
```
        | File1 | File2 | Printer |
--------|-------|-------|---------|
Alice   | RW    | R     | W       |
Bob     | R     | RW    | -       |
```

---

## 5. Malware & Network Attacks

### Malware Classification
| Type | Behavior | Spread | Example |
|------|----------|--------|---------|
| **Virus** | Attaches to files, needs user action | Via files | Melissa, ILOVEYOU |
| **Worm** | Self-replicating, no user action | Network | Conficker, Code Red |
| **Trojan** | Disguised as legitimate, backdoor | Social engineering | Zeus, Emotet |
| **Ransomware** | Encrypts files, demands payment | Worm/Trojan hybrid | WannaCry, Petya |
| **Spyware** | Monitors activity, steals data | Bundled software | Keyloggers |
| **Adware** | Displays unwanted ads | Bundled software | Browser hijackers |
| **Rootkit** | Hides presence, deep system access | Privilege escalation | Sony BMG rootkit |
| **Bot/Botnet** | Controlled remotely (C&C server) | Worms | Mirai (IoT) |
| **Logic Bomb** | Triggers on condition (date, event) | Planted by insider | Friday 13th virus |
| **Fileless Malware** | Runs in memory, no disk traces | Exploits | PowerShell scripts |

### Virus Types
- **File Infector:** Infects executables (.exe, .com)
- **Boot Sector:** Infects MBR, runs at boot
- **Macro:** Infects documents (Word, Excel macros)
- **Polymorphic:** Changes code signature (evade detection)
- **Metamorphic:** Rewrites itself completely
- **Multipartite:** Infects multiple places (files + boot sector)
- **Stealth:** Hides modifications (intercepts system calls)

### Network Attacks

#### DoS/DDoS (Denial of Service)
**Overwhelm target** with traffic/requests → unavailable

| Attack | Method | Mitigation |
|--------|--------|------------|
| **SYN Flood** | Half-open TCP connections (exhaust server resources) | SYN cookies, rate limiting |
| **UDP Flood** | Send massive UDP packets | Rate limiting, firewall |
| **HTTP Flood** | Legitimate-looking HTTP requests | Rate limiting, CAPTCHA, CDN |
| **Amplification** | Spoofed source, small request → large response (DNS, NTP) | Disable recursion, BCP38 |
| **Slowloris** | Keep connections open (slow headers) | Connection timeout, reverse proxy |

**DDoS:** Distributed (botnet of thousands/millions of compromised devices)

**Defenses:**
- Rate limiting, traffic filtering
- CDN (Content Delivery Network): Absorb traffic (Cloudflare, Akazon)
- Anycast: Distribute traffic across multiple servers

#### Spoofing Attacks
- **IP Spoofing:** Fake source IP address
- **ARP Spoofing:** Fake MAC address (MITM on LAN)
- **DNS Spoofing (Cache Poisoning):** Fake DNS responses → redirect to malicious site
- **Email Spoofing:** Fake sender address

#### Man-in-the-Middle (MITM)
**Intercept communication** between two parties
- **ARP Spoofing:** Redirect traffic through attacker
- **SSL Stripping:** Downgrade HTTPS to HTTP
- **Evil Twin:** Fake Wi-Fi access point

**Defenses:** HTTPS everywhere, certificate pinning, HSTS

#### Other Attacks
- **SQL Injection:** Exploit database query (input validation failure)
- **XSS (Cross-Site Scripting):** Inject malicious scripts into web pages
- **Password Attacks:** Brute force, dictionary, rainbow tables
- **Session Hijacking:** Steal session cookies
- **Phishing:** Social engineering via fake emails/websites

---

## 6. Application & Database Security

### OWASP Top 10 (Web App Vulnerabilities)
| Rank | Vulnerability | Description | Prevention |
|------|---------------|-------------|------------|
| 1 | **Broken Access Control** | Users access unauthorized resources | Enforce least privilege, deny by default |
| 2 | **Cryptographic Failures** | Weak/missing encryption | Use strong algorithms (AES, TLS 1.3) |
| 3 | **Injection** | SQL, OS command, LDAP injection | Parameterized queries, input validation |
| 4 | **Insecure Design** | Flawed architecture | Threat modeling, secure design patterns |
| 5 | **Security Misconfiguration** | Default passwords, verbose errors | Harden configs, disable unused features |
| 6 | **Vulnerable Components** | Outdated libraries | Update dependencies, vulnerability scanning |
| 7 | **ID & Auth Failures** | Weak passwords, session management | MFA, secure session handling |
| 8 | **Software & Data Integrity** | Insecure CI/CD, unsigned updates | Code signing, integrity checks |
| 9 | **Logging & Monitoring Failures** | Insufficient logs | Comprehensive logging, real-time alerts |
| 10 | **Server-Side Request Forgery** | Server makes unauthorized requests | Whitelist allowed URLs, input validation |

### SQL Injection
**Exploit:** Untrusted input in SQL queries
```sql
-- Vulnerable code:
query = "SELECT * FROM users WHERE username='" + user + "' AND password='" + pass + "'"

-- Attack input:
user = "admin' --"
pass = "anything"

-- Resulting query:
SELECT * FROM users WHERE username='admin' -- ' AND password='anything'
                                        ↑ Comment out rest
-- Login as admin without password!
```

**Prevention:**
1. **Parameterized Queries (Prepared Statements):**
   ```java
   PreparedStatement pstmt = conn.prepareStatement("SELECT * FROM users WHERE username=? AND password=?");
   pstmt.setString(1, user);
   pstmt.setString(2, pass);
   ```
2. **Stored Procedures** (if properly implemented)
3. **Input Validation:** Whitelist allowed characters
4. **Least Privilege:** Database user has minimal permissions

### Cross-Site Scripting (XSS)
**Inject malicious scripts** into web pages viewed by others

**Types:**
- **Stored XSS:** Malicious script saved in database (e.g., comment field)
- **Reflected XSS:** Script in URL, reflected back (via error message)
- **DOM-based XSS:** Client-side script manipulation

**Example:**
```html
<!-- Vulnerable: Display user input without escaping -->
<div>Welcome, <%= username %></div>

<!-- Attack input: -->
username = <script>alert(document.cookie)</script>

<!-- Result: JavaScript executes in victim's browser -->
```

**Prevention:**
- **Output encoding:** Escape HTML special characters (`< > " ' &`)
- **Content Security Policy (CSP):** Restrict script sources
- **HTTPOnly cookies:** JavaScript cannot access cookies

### Database Security
- **Authentication:** Strong passwords, MFA
- **Authorization:** Least privilege (grant only necessary permissions)
- **Encryption:**
  - **At rest:** Encrypt database files (TDE - Transparent Data Encryption)
  - **In transit:** SSL/TLS connections
- **Auditing:** Log all access, changes
- **Backup:** Regular, encrypted, offsite
- **SQL Injection Prevention:** Parameterized queries
- **Database Firewall:** Filter malicious queries

---

## 7. Security Policies & Governance

### Security Policy Hierarchy
```
     Security Policy (High-level objectives)
            ↓
     Standards (Mandatory rules)
            ↓
     Guidelines (Recommendations)
            ↓
     Procedures (Step-by-step instructions)
```

### Types of Security Policies
| Type | Purpose | Example |
|------|---------|---------|
| **Acceptable Use Policy (AUP)** | Define proper computer/network use | No personal use, no illegal downloads |
| **Password Policy** | Password requirements | 12+ chars, complexity, 90 days expiry |
| **Access Control Policy** | Who can access what | Role-based access, principle of least privilege|
| **Data Classification Policy** | Categorize data sensitivity | Public, Internal, Confidential, Secret |
| **Incident Response Policy** | Handle security breaches | Report within 2 hours, escalation procedures |
| **Backup & Recovery Policy** | Data protection | Daily backups, 3-2-1 rule |
| **Email & Communication Policy** | Acceptable email use | No forwarding confidential info |
| **BYOD (Bring Your Own Device) Policy** | Personal device use at work | MDM enrolled, company has wipe rights |
| **Remote Access Policy** | VPN use, secure connections | VPN required, no public Wi-Fi without VPN |
| **Change Management Policy** | Approve/control changes | CAB approval needed |

### Information Security Governance
**Framework for directing and controlling security**

**Components:**
1. **Leadership:** CISO (Chief Information Security Officer), security team
2. **Strategy:** Align security with business objectives
3. **Risk Management:** Identify, assess, treat risks
4. **Policies & Standards:** Define rules and requirements
5. **Metrics:** Measure security performance (KPIs)
6. **Compliance:** Meet legal/regulatory requirements
7. **Awareness & Training:** Educate users

### Incident Response Process
```
1. Preparation
   ↓
2. Identification (Detect & analyze)
   ↓
3. Containment (Stop spread)
   ↓
4. Eradication (Remove threat)
   ↓
5. Recovery (Restore services)
   ↓
6. Lessons Learned (Post-mortem)
```

**Incident Severity Levels:**
- **Critical:** System-wide outage, data breach
- **High:** Significant impact, multiple users
- **Medium:** Limited impact, workaround available
- **Low:** Minor issue, no immediate impact

---

## 8. Cyber Laws & Standards

### IT Act 2000 (India) - Key Provisions
| Section | Topic | Description |
|---------|-------|-------------|
| **43** | Penalty for damage to computer systems | Up to ₹1 crore compensation |
| **65** | Tampering with computer source documents | Up to 3 years + fine |
| **66** | Computer-related offences | Hacking - up to 3 years + ₹5 lakh fine |
| **66A** | Offensive messages | Repealed by Supreme Court (2015) |
| **66B** | Receiving stolen computer/communication device | Up to 3 years + ₹1 lakh fine |
| **66C** | Identity theft | Up to 3 years + ₹1 lakh fine |
| **66D** | Cheating using computer resources | Up to 3 years + ₹1 lakh fine |
| **66E** | Privacy violation (capturing/publishing images) | Up to 3 years + ₹2 lakh fine |
| **66F** | Cyber terrorism | Life imprisonment |
| **67** | Publishing obscene material | Up to 5 years + ₹10 lakh fine |
| **67A** | Sexually explicit material | Up to 7 years + ₹10 lakh fine |
| **67B** | Child pornography | Up to 7 years + ₹10 lakh fine |
| **72** | Breach of confidentiality/privacy | Up to 2 years + ₹1 lakh fine |

### International Standards & Frameworks

#### ISO 27000 Family (Information Security)
| Standard | Title | Purpose |
|----------|-------|---------|
| **ISO 27001** | ISMS Requirements | Certification (implement ISMS) |
| **ISO 27002** | Code of Practice | 93 security controls (guidance) |
| **ISO 27003** | ISMS Implementation | How to implement ISO 27001 |
| **ISO 27004** | Monitoring & Measurement | Security metrics |
| **ISO 27005** | Risk Management | Risk assessment methodology |

**ISMS (Information Security Management System):** Systematic approach to managing sensitive information

**PDCA Cycle:**
```
Plan → Do → Check → Act (repeat)
```

#### Other Frameworks
- **NIST Cybersecurity Framework:** Identify → Protect → Detect → Respond → Recover
- **COBIT (Control Objectives for IT):** IT governance and management
- **PCI DSS:** Payment Card Industry Data Security Standard (credit card security)
- **GDPR:** General Data Protection Regulation (EU data privacy)
- **HIPAA:** Health Insurance Portability and Accountability Act (US healthcare data)

### Intellectual Property Rights (IPR)
| Type | Protection | Duration (India) | Example |
|------|------------|------------------|---------|
| **Copyright** | Original works (books, software, music) | Lifetime + 60 years | Microsoft Windows source code |
| **Patent** | Inventions (process, product) | 20 years | RSA encryption algorithm |
| **Trademark** | Brand identity (logo, name) | 10 years (renewable) | Apple logo |
| **Trade Secret** | Confidential business info | Indefinite (until revealed) | Coca-Cola formula |

**Software Licensing:**
- **Proprietary:** Pay for use, no source code (Microsoft Office)
- **Freeware:** Free, no source code (Adobe Reader)
- **Shareware:** Try before buy (WinRAR)
- **Open Source:** Free, source code available (Linux, Apache)

**Semiconductor Integrated Circuits Layout-Design Act, 2000:** Protect IC layouts (10 years)

---

## Quick Reference

### Encryption Key Sizes (Security Levels)
| Security Level | Symmetric | RSA/DSA | ECC |
|----------------|-----------|---------|-----|
| **Low (80-bit)** | 80-bit | 1024-bit | 160-bit |
| **Medium (128-bit)** | 128-bit | 3072-bit | 256-bit |
| **High (256-bit)** | 256-bit | 15360-bit | 512-bit |

### Password Strength
- **Weak:** < 8 chars, no variety
- **Medium:** 8-12 chars, mixed case + numbers
- **Strong:** 12+ chars, mixed case + numbers + symbols
- **Best Practice:** 15+ chars, passphrase (e.g., "Correct Horse Battery Staple")

### Backup 3-2-1 Rule
- **3** copies of data
- **2** different media types
- **1** offsite copy

---

## Exam Tips
- ✅ **CIA Triad:** Confidentiality, Integrity, Availability (know examples for each)
- ✅ **Cryptography:** Memorize key sizes (AES 128/256, RSA 2048/4096)
- ✅ **RSA:** Know key generation steps, able to compute with small numbers
- ✅ **Hash Algorithms:** SHA-256 current standard, MD5/SHA-1 deprecated
- ✅ **Firewall Types:** Packet filter (fast, basic) vs Application (slow, secure)
- ✅ **IDS vs IPS:** Detection (passive) vs Prevention (active)
- ✅ **VPN:** IPsec (site-to-site) vs SSL VPN (remote access)
- ✅ **Malware:** Virus (needs host) vs Worm (self-replicating)
- ✅ **SQL Injection:** Know attack example and prevention (parameterized queries)
- ✅ **IT Act 2000:** Memorize key sections (66 = hacking, 66C = identity theft, 66F = cyber terrorism)
- ✅ **ISO 27001:** ISMS certification standard, PDCA cycle

---

**Key Takeaway:** Cyber Security = **Confidentiality + Integrity + Availability + Defense in Depth**
- Cryptography: Protect data (encryption, hashing, signatures)
- Network: Firewalls, IDS/IPS, VPN (perimeter defense)
- Application: Secure coding (prevent injection, XSS)
- Policies: Define rules, governance, incident response
- Laws: Compliance (IT Act 2000, ISO 27001, GDPR)
- People: Weakest link → Awareness training is critical!
