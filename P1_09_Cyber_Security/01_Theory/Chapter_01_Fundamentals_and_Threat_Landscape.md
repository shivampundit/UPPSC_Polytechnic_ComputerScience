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

### Information Systems and Development
- **Types of Information Systems**:
  - **TPS (Transaction Processing Systems)**: Handle daily transactions (e.g., ATM, POS systems); require high availability and data integrity
  - **MIS (Management Information Systems)**: Support tactical decisions with reports and dashboards; aggregated data
  - **DSS (Decision Support Systems)**: Analytical tools for strategic decisions; what-if analysis, simulations
  - **EIS (Executive Information Systems)**: High-level summaries for executives; KPIs, trends, competitive intelligence
  - **ESS (Expert Systems)**: AI-based reasoning; rule engines for specialized domains (medical diagnosis, financial analysis)
  
- **System Development Lifecycle (SDLC) Security**:
  - **Planning**: Risk assessment, security requirements gathering, compliance mapping
  - **Design**: Threat modeling (STRIDE, DREAD), secure architecture patterns, data flow diagrams
  - **Development**: Secure coding standards (OWASP), code reviews, static analysis (SAST)
  - **Testing**: Security testing (DAST, penetration testing), vulnerability scanning
  - **Deployment**: Hardening, configuration management, security baselines
  - **Maintenance**: Patch management, monitoring, incident response, periodic audits

### Information Security Need and Evolution
- **Historical Context**: Early networks (ARPANET) had minimal security; trust-based model
- **Modern Threats**: Ransomware (WannaCry, NotPetya), APTs (Stuxnet, Flame), Nation-state attacks
- **Business Impact**:
  - **Financial**: Average data breach cost $4.45M (IBM 2023); ransomware payments, regulatory fines
  - **Reputational**: Customer trust loss; brand damage (Equifax breach affected 147M people)
  - **Operational**: Downtime costs; Colonial Pipeline shutdown caused fuel shortage
  - **Legal**: GDPR fines up to 4% revenue or €20M; class-action lawsuits

### Information Assurance (IA)
- **Definition**: Measures that protect and defend information and information systems
- **Five Pillars**:
  1. **Integrity**: Data accuracy, consistency; prevent unauthorized modification
  2. **Availability**: Systems accessible when needed; uptime targets (99.9%, 99.99%)
  3. **Authentication**: Verify identity; MFA, biometrics, certificates
  4. **Confidentiality**: Protect sensitive data; encryption, access controls
  5. **Non-repudiation**: Prove actions occurred; digital signatures, audit logs

### Security Risk Analysis Methods
- **Qualitative Analysis**:
  - **Risk Matrix**: Likelihood (Low/Med/High) × Impact (Low/Med/High) = Risk Score
  - **FAIR (Factor Analysis of Information Risk)**: Structured taxonomy; loss event frequency, loss magnitude
  - **Scenario-based**: Develop attack scenarios; estimate probability and impact
  - **Delphi Method**: Expert consensus; iterative questionnaires

- **Quantitative Analysis**:
  - **ALE (Annual Loss Expectancy)**: ALE = SLE × ARO
    - SLE (Single Loss Expectancy): Cost of single incident
    - ARO (Annual Rate of Occurrence): Frequency per year
    - Example: SLE=$50,000, ARO=0.1 → ALE=$5,000
  - **ROI on Security Controls**: (ALE before - ALE after - Cost of control) / Cost of control
  - **Monte Carlo Simulation**: Run thousands of scenarios; probability distributions

- **Risk Treatment Strategies**:
  - **Avoidance**: Eliminate activity causing risk (e.g., don't store credit cards)
  - **Mitigation**: Implement controls to reduce likelihood or impact (firewalls, encryption)
  - **Transfer**: Shift risk to third party (cyber insurance, outsourcing)
  - **Acceptance**: Accept residual risk; document decision; management approval required

### Cyber Security Domains (CISSP/CEH Perspective)
- **Security and Risk Management**: Policies, compliance, BCP/DR
- **Asset Security**: Data classification, handling, destruction
- **Security Architecture and Engineering**: Secure design, cryptography
- **Communication and Network Security**: Protocols, firewalls, VPNs
- **Identity and Access Management (IAM)**: Authentication, authorization, provisioning
- **Security Assessment and Testing**: Audits, penetration testing, vulnerability scanning
- **Security Operations**: Monitoring, incident response, forensics
- **Software Development Security**: SDLC, secure coding, DevSecOps

### Emerging Threats and Trends
- **Cloud Security Challenges**: Shared responsibility model; misconfigured S3 buckets; container escape
- **IoT Vulnerabilities**: Weak default passwords; unpatched firmware; Mirai botnet
- **AI/ML in Security**: Threat detection, anomaly analysis; but also adversarial ML (poisoning, evasion)
- **5G Security**: Network slicing; edge computing; expanded attack surface
- **Quantum Computing Threat**: Post-quantum cryptography migration; harvest now, decrypt later attacks

### Government Exam Focus Areas
- **Indian IT Act 2000 and Amendments**: Cyber crimes, electronic governance, digital signatures
- **CERT-In (Indian Computer Emergency Response Team)**: Incident reporting, advisories
- **National Cyber Security Policy 2013**: Objectives, strategies, implementation
- **Information Technology (Reasonable Security Practices) Rules 2011**: Body Corporate obligations
- **ISO 27001 Implementation**: ISMS framework, risk treatment, audits
- **Critical Infrastructure Protection**: SCADA security, sectoral regulations

## Exam Tips for Government Exams
- **Memorize**: CIA, AAA triads; NIST CSF five functions; ISO 27001 PDCA cycle
- **Examples**: Real incidents (WannaCry, Equifax, Aadhaar leak) for case studies
- **Formulas**: ALE = SLE × ARO; always show calculation steps
- **Frameworks**: Compare NIST vs ISO 27001 vs CIS Controls; know key differences
- **Indian Context**: IT Act sections, CERT-In role, Digital India initiatives

## Practice Questions for Government Exams
1. **Calculate ALE**: Organization has laptops worth $1,500 each (100 laptops). Theft probability: 5 per year. Calculate ALE and justify $10,000 investment in laptop locks (reduces theft to 1/year).
   - Current ALE = $1,500 × 5 = $7,500
   - New ALE = $1,500 × 1 = $1,500
   - Savings = $7,500 - $1,500 = $6,000
   - ROI = ($6,000 - $10,000) / $10,000 = -40% (Not justified)

2. **Compare Frameworks**: Explain three differences between NIST CSF and ISO 27001. Which is mandatory for government organizations in India?
   
3. **Zero Trust Scenario**: Design a Zero Trust architecture for a bank's internal network with 500 employees accessing customer database. Include identity verification, network segmentation, and monitoring.

4. **Threat Classification**: Categorize the following as threat, vulnerability, or risk:
   - Unpatched Apache server (Vulnerability)
   - SQL injection attack (Threat)
   - 30% chance of data breach costing $1M (Risk)

5. **MITRE ATT&CK**: Attacker uses spear-phishing email with malicious attachment, executes PowerShell to download malware, and establishes C2 connection. Map to MITRE ATT&CK tactics and techniques.
   - Tactic: Initial Access → Technique: T1566 Phishing
   - Tactic: Execution → Technique: T1059.001 PowerShell
   - Tactic: Command and Control → Technique: T1071 Application Layer Protocol

6. **Risk Treatment**: Organization faces ransomware risk (ALE=$100,000). Compare these options:
   - Option A: Backup solution ($20,000/year; reduces ALE to $10,000)
   - Option B: Cyber insurance ($15,000/year; covers 80% of loss)
   - Option C: Do nothing (accept risk)
   Which option provides best ROI?

