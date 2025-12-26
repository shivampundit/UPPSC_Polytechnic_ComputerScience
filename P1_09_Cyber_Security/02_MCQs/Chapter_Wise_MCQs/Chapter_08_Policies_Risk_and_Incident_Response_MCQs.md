# Chapter 08: Policies, Risk & Incident Response — MCQs

1) Security policies define:
- A. Only hardware specs
- B. Rules, standards, and procedures governing security practices
- C. TLS ciphers
- D. Hash functions
- Answer: B — Organizational directives.

2) Incident response phases:
- A. Detect, ignore, blame, forget
- B. Preparation, detection/analysis, containment, eradication, recovery, lessons learned
- C. Planning only
- D. Patching only
- Answer: B — Standard lifecycle.

3) Chain of custody is important for:
- A. Budget tracking
- B. Maintaining integrity of evidence for legal proceedings
- C. TLS pinning
- D. Password resets
- Answer: B — Document evidence handling.

4) BCP vs DR:
- A. BCP keeps business running; DR restores IT after disruption
- B. DR is unrelated
- C. Both identical
- D. BCP is only backups
- Answer: A — Complementary continuity strategies.

5) RTO and RPO mean:
- A. Recovery Time Objective and Recovery Point Objective
- B. Random Test Output and Random Point Output
- C. Runtime and Readonly
- D. Risk Time and Risk Point
- Answer: A — Time to restore and acceptable data loss.

6) SIEM aggregates:
- A. Budgets
- B. Logs/events for correlation and alerting
- C. Passwords
- D. Certificates
- Answer: B — Centralized detection.

7) Playbooks are:
- A. Finance docs
- B. Step‑by‑step procedures for handling specific incidents
- C. Hash algorithms
- D. TLS configs
- Answer: B — Repeatable response plans.

8) Risk treatment options include:
- A. Avoid, mitigate, transfer, accept
- B. Hash, encrypt, sign, MAC
- C. Allow, deny, drop
- D. Compile, link, run
- Answer: A — Standard strategies.

9) Data classification helps:
- A. Route traffic
- B. Apply appropriate controls based on sensitivity (public/internal/confidential/restricted)
- C. Generate TLS certs
- D. Build apps
- Answer: B — Tailor controls to data category.

10) Post‑incident lessons learned aim to:
- A. Assign blame only
- B. Improve processes/controls and prevent recurrence
- C. Delete logs
- D. Hide issues
- Answer: B — Continuous improvement.

**Q11.** RTO (Recovery Time Objective):
- A. Data loss amount
- B. Target time to restore service after incident
- C. Backup frequency
- D. No time limit
- **Correct Answer:** B  
- **Explanation:** RTO defines acceptable downtime for business continuity planning.

**Q12.** RPO (Recovery Point Objective):
- A. Recovery time
- B. Acceptable data loss (time between last backup and incident)
- C. No data loss
- D. Backup type
- **Correct Answer:** B  
- **Explanation:** RPO determines backup frequency and data protection strategy.

**Q13.** NIST SP 800-61 Incident Response phases:
- A. Only detection
- B. Preparation → Detection & Analysis → Containment, Eradication & Recovery → Post-Incident
- C. No structure
- D. Only recovery
- **Correct Answer:** B  
- **Explanation:** NIST provides structured IR framework for handling security incidents.

**Q14.** Chain of custody in forensics:
- A. No documentation
- B. Document who handled evidence, when, why; maintain integrity for legal admissibility
- C. Optional
- D. Only for prosecution
- **Correct Answer:** B  
- **Explanation:** Proper chain of custody ensures evidence validity in legal proceedings.

**Q15.** GDPR right to erasure (right to be forgotten):
- A. No user rights
- B. Users can request deletion of personal data under certain conditions
- C. Only for companies
- D. No compliance needed
- **Correct Answer:** B  
- **Explanation:** GDPR grants data subjects control over personal information.

**Q16.** PCI-DSS applies to:
- A. All websites
- B. Organizations that store, process, or transmit payment card data
- C. Only banks
- D. No one
- **Correct Answer:** B  
- **Explanation:** PCI-DSS mandates security controls for protecting cardholder data.

**Q17.** SOC 2 Type II report:
- A. Point-in-time assessment
- B. Effectiveness of controls over period (typically 12 months)
- C. No time period
- D. Only design
- **Correct Answer:** B  
- **Explanation:** Type II evaluates operational effectiveness; Type I only design.

**Q18.** Quantitative risk: ALE (Annual Loss Expectancy):
- A. No calculation
- B. SLE (Single Loss Expectancy) × ARO (Annual Rate of Occurrence)
- C. Only qualitative
- D. Random number
- **Correct Answer:** B  
- **Explanation:** ALE quantifies expected annual loss from risk for cost-benefit analysis.

**Q19.** Red Team vs Blue Team:
- A. Both offensive
- B. Red (offensive; simulate attacks) vs Blue (defensive; detect/respond)
- C. No difference
- D. Only blue exists
- **Correct Answer:** B  
- **Explanation:** Red/Blue team exercises test and improve security defenses.

**Q20.** STRIDE threat modeling:
- A. Only spoofing
- B. Spoofing, Tampering, Repudiation, Info Disclosure, Denial of Service, Elevation of Privilege
- C. No categories
- D. Only Microsoft
- **Correct Answer:** B  
- **Explanation:** STRIDE framework systematically identifies threats during design phase.
