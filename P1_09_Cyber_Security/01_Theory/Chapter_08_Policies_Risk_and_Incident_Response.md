# Chapter 08: Policies, Risk & Incident Response

## Objectives
- Establish security governance: policies, standards, procedures
- Perform risk assessments and plan BCP/DR
- Execute incident response and basic forensics

## Theory
### Governance & Compliance
- Policy (what), Standard (constraints), Procedure (how), Guideline (recommended)
- Frameworks: ISO 27001, NIST SP 800 series; regulatory: GDPR, HIPAA, PCI DSS
- Asset classification; data handling; access control policies

### Risk Management
- Identify assets, threats, vulnerabilities; assess likelihood/impact
- Risk treatment: avoid, mitigate, transfer, accept; residual risk
- Business Impact Analysis (BIA); RTO/RPO for DR planning

### BCP/DR
- Continuity: redundant systems, backups, failover; testing plans
- DR: recovery sites (cold/warm/hot), restoration procedures

### Incident Response
- Phases: Preparation → Identification → Containment → Eradication → Recovery → Lessons Learned
- Playbooks; communication; evidence handling; chain of custody
- Logging/Monitoring: centralized logs, retention, SIEM, alerts

### Forensics Basics
- Acquire → Preserve → Analyze → Report; legal considerations

## Key Terms
- Policy, Standard, Procedure, Guideline
- BIA, RTO, RPO, Residual risk
- IR phases, Chain of custody, SIEM

## Quick Revision
- Clear policies drive consistent security practices
- BIA informs BCP/DR objectives (RTO/RPO)
- IR phases structure response and post-incident learning

## Advanced Topics

### Security Governance & Policy Hierarchy
- **Policy**: high-level; what must be done (e.g., "Encrypt sensitive data"); board-approved
- **Standard**: specific mandatory requirements (e.g., "Use AES-256"); technical details
- **Procedure**: step-by-step how-to (e.g., "Key rotation procedure"); operational
- **Guideline**: recommended practices; flexible
- **Common Policies**: Acceptable Use Policy (AUP), Data Classification, Access Control, Incident Response, BCP/DR, Change Management

### Risk Assessment Methodologies
- **Quantitative**: ALE = SLE × ARO; SLE (Single Loss Expectancy) = Asset Value × Exposure Factor; ARO (Annualized Rate of Occurrence); dollar-based decisions
- **Qualitative**: Risk = Likelihood × Impact (1-5 scale); heat maps; subjective but faster
- **FAIR (Factor Analysis of Information Risk)**: quantitative framework; decompose risk into frequency and magnitude; Monte Carlo simulations
- **ISO 31000**: risk management principles; iterative process (identify, analyze, evaluate, treat, monitor)

### Business Impact Analysis (BIA) & BCP/DR
- **BIA Process**: identify critical business functions, dependencies, impact over time (financial, operational, reputational), determine MTD (Maximum Tolerable Downtime)
- **RTO (Recovery Time Objective)**: target time to restore service post-incident
- **RPO (Recovery Point Objective)**: acceptable data loss (time between last backup and incident)
- **Recovery Strategies**: Hot site (< 4h; expensive), Warm site (days; moderate cost), Cold site (weeks; cheap), Cloud DR (elastic, geo-redundant)
- **Backup Strategies**: Full + Incremental/Differential; 3-2-1 rule (3 copies, 2 media types, 1 offsite); test restores regularly

### Incident Response Deep Dive
- **NIST SP 800-61 Phases**: Preparation → Detection & Analysis → Containment, Eradication & Recovery → Post-Incident Activity
- **Preparation**: IR plan, playbooks, tools (SIEM, EDR, forensics), training, comms plan, legal counsel
- **Detection & Analysis**: triage alerts; determine scope; indicators (IOCs, TTPs); false positive filtering
- **Containment**: short-term (isolate infected host), long-term (patch, rebuild); preserve evidence
- **Eradication**: remove malware, close vulnerabilities, revoke compromised creds
- **Recovery**: restore from clean backups, monitor for re-infection, gradual return to normal ops
- **Post-Incident**: lessons learned, root cause analysis, update playbooks, report to stakeholders/regulators

### Incident Response Playbooks
- **Ransomware Playbook**: isolate infected systems, identify ransomware variant, assess backup integrity, notify stakeholders, decide pay/no-pay, restore from backups, patch entry point
- **Data Breach Playbook**: identify compromised data (PII, PHI, PCI), contain breach, preserve evidence, legal notification (GDPR 72h), credit monitoring, forensics
- **DDoS Playbook**: confirm attack, activate DDoS mitigation (scrubbing service), reroute traffic, communicate with ISP/CDN
- **Insider Threat Playbook**: disable account, preserve logs/data, interview subject (HR/legal), forensics, legal action if warranted

### Digital Forensics Fundamentals
- **Order of Volatility**: Registers/Cache → RAM → Disk → Logs → Archives; collect most volatile first
- **Acquisition**: bit-by-bit copy (dd, FTK Imager); write blocker to prevent contamination; hash verification (MD5, SHA-256)
- **Chain of Custody**: document who handled evidence, when, why; maintain integrity for legal admissibility
- **Analysis Tools**: Autopsy, EnCase, Volatility (memory), Wireshark (network)
- **Legal Considerations**: preserve attorney-client privilege, avoid spoliation, comply with e-discovery rules

### Compliance & Regulatory Frameworks
- **GDPR (EU General Data Protection Regulation)**: consent, data minimization, right to erasure, breach notification (72h to DPA), DPO (Data Protection Officer), fines up to 4% revenue/€20M
- **HIPAA (Health Insurance Portability & Accountability Act)**: PHI protection; Security Rule (admin, physical, technical safeguards), Breach Notification Rule
- **PCI-DSS (Payment Card Industry Data Security Standard)**: 12 requirements (firewalls, encryption, access control, monitoring, testing); SAQ (Self-Assessment Questionnaire) for merchants
- **SOC 2**: trust principles (Security, Availability, Processing Integrity, Confidentiality, Privacy); Type I (design), Type II (effectiveness over time); auditor reports
- **ISO 27001**: ISMS certification; Annex A 114 controls; PDCA cycle; audits by certification body
- **NIST Cybersecurity Framework**: Identify, Protect, Detect, Respond, Recover; voluntary; risk-based

### Security Operations Center (SOC)
- **Tiers**: Tier 1 (alert triage, basic response), Tier 2 (in-depth analysis, escalation), Tier 3 (threat hunting, advanced forensics)
- **Metrics**: MTTD (Mean Time To Detect), MTTR (Mean Time To Respond), false positive rate, alert volume
- **Threat Intelligence**: tactical (IOCs), operational (campaigns), strategic (trends); TIP (Threat Intelligence Platform)
- **Security Orchestration & Automation (SOAR)**: automated playbooks (isolate host, block IP, create ticket); reduce analyst fatigue

### Tabletop Exercises & Red/Blue/Purple Team
- **Tabletop Exercise**: simulated incident; discuss response; no actual systems; identify gaps in IR plan
- **Red Team**: offensive; simulate adversary; test defenses; social engineering, exploitation, persistence
- **Blue Team**: defensive; monitor, detect, respond; improve defenses
- **Purple Team**: red + blue collaboration; improve detection/response based on red team TTPs

### Threat Modeling Frameworks
- **STRIDE (Microsoft)**: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege; map threats to DFD (Data Flow Diagram)
- **PASTA (Process for Attack Simulation & Threat Analysis)**: 7-stage risk-centric methodology; business objectives → technical scope → decomposition → threat analysis → vulnerability analysis → attack modeling → risk/impact analysis
- **Attack Trees**: root = attacker goal; branches = attack paths; leaves = actions; assign probabilities/costs

