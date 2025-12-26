# Chapter 01: Fundamentals & Threat Landscape

## Objectives
- Understand core security principles (CIA triad, AAA) and defense-in-depth
- Identify common threats, vulnerabilities, and risks
- Recognize frameworks and modern approaches (Zero Trust)

## Theory
### Principles & Goals
- CIA Triad: Confidentiality, Integrity, Availability
- AAA: Authentication, Authorization, Accounting (auditing)
- Defense-in-Depth: multiple layers of controls across people, process, technology
- Least Privilege, Need-to-Know, Separation of Duties

### Threats, Vulnerabilities, Risk
- Threat: potential cause of unwanted incident (malware, phishing, DoS)
- Vulnerability: weakness exploitable by a threat (unpatched software, misconfigurations)
- Risk: likelihood × impact; manage via avoidance, mitigation, transfer, acceptance

### Attack Surface & Vectors
- Network (scanning, exploitation), Application (injection, XSS), Human (social engineering), Physical
- Supply chain risks; third-party dependencies; shadow IT

### Frameworks & Approaches
- NIST CSF, ISO/IEC 27001: controls and management systems
- Zero Trust: verify explicitly, least privilege, assume breach; continuous monitoring
- Security Architecture: segmentation, hardened baselines, secure defaults

## Key Terms
- CIA, AAA, Defense-in-Depth, Least Privilege
- Threat, Vulnerability, Risk, Attack surface
- NIST CSF, ISO 27001, Zero Trust

## Quick Revision
- CIA and AAA are foundational
- Risk = likelihood × impact; pick appropriate response strategy
- Zero Trust reduces lateral movement by verifying each access

## Advanced Topics

### MITRE ATT&CK Framework
- **Structure**: Tactics (Why? e.g., Initial Access, Execution, Persistence) → Techniques (How? e.g., Phishing, PowerShell) → Procedures (specific implementations)
- **Usage**: Threat modeling; gap analysis; adversary emulation (red team); detection engineering
- **Matrix**: Enterprise (Windows, Linux, macOS, Cloud), Mobile, ICS
- **Example**: Tactic = Credential Access; Technique = T1003 OS Credential Dumping (LSASS, SAM)

### Threat Intelligence & Cyber Kill Chain
- **Kill Chain (Lockheed Martin)**: Recon → Weaponization → Delivery → Exploitation → Installation → C2 → Actions on Objectives
- **Threat Intel Types**: Strategic (long-term trends), Tactical (TTPs), Operational (campaigns), Technical (IoCs)
- **Threat Feeds**: STIX/TAXII protocols; sharing indicators (IPs, hashes, domains)
- **APT (Advanced Persistent Threat)**: state-sponsored; long dwell time; multi-stage attacks

### Zero Trust Architecture Deep Dive
- **Core Principles**: Never trust, always verify; assume breach; least privilege access
- **Pillars**: Identity (MFA, IAM), Devices (EDR, posture checks), Network (micro-segmentation), Applications (ZTNA), Data (DLP, encryption)
- **SDP (Software Defined Perimeter)**: hide infrastructure; authenticate before network access
- **BeyondCorp (Google)**: context-aware access; device inventory; continuous verification

### Defense Models
- **Defense-in-Depth**: Perimeter (firewall) → Network (IDS/IPS) → Host (antivirus, HIDS) → Application (WAF) → Data (encryption) → Policies (awareness)
- **Assume Breach Model**: focus on detection & response vs prevention; lateral movement detection; honeypots
- **Security by Design**: threat modeling in SDLC; secure coding; security gates in CI/CD

### Risk Management Deep Dive
- **Quantitative Risk**: ALE (Annual Loss Expectancy) = SLE (Single Loss Expectancy) × ARO (Annual Rate of Occurrence)
- **Qualitative**: Risk matrix (5×5 grid); heat maps; prioritization
- **Risk Treatment**: Avoid (eliminate activity), Reduce (controls), Transfer (insurance/outsource), Accept (document)
- **Residual Risk**: risk remaining after controls; must be accepted by management

### Security Frameworks Comparison
- **NIST CSF**: Identify → Protect → Detect → Respond → Recover; outcome-driven
- **ISO 27001**: ISMS certification; Annex A controls; PDCA cycle; audits
- **CIS Controls**: 18 prioritized actions (v8); implementation groups (IG1/IG2/IG3)
- **NIST 800-53**: federal controls; categorize systems by impact; 20 control families

### Compliance & Regulations
- **GDPR**: EU data protection; consent, right to erasure, breach notification (72h)
- **HIPAA**: US healthcare; PHI protection; encryption, access controls
- **PCI-DSS**: payment card data; 12 requirements (firewalls, encryption, monitoring)
- **SOC 2**: trust principles (security, availability, confidentiality); Type I (design) vs Type II (effectiveness)

### Attack Vectors Advanced
- **Supply Chain Attacks**: SolarWinds (malicious update); compromised dependencies (npm/PyPI); hardware implants
- **Shadow IT**: unauthorized SaaS/cloud usage; bypasses security controls; CASB solutions
- **Insider Threats**: malicious (sabotage, data theft) vs negligent (phishing victim); UEBA (User Behavior Analytics) for detection
- **Social Engineering**: Pretexting (fake identity), Baiting (malicious USB), Quid Pro Quo (fake tech support), Tailgating (physical)

