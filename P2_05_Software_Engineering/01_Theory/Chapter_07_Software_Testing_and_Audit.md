# Chapter 07: Software Testing and Audit

## Objectives
- Distinguish testing activities from audits and process assessments.
- Conduct software audits and compliance checks.

## Theory

### Software Testing (Recap)
- Execute software to find defects; includes unit/integration/system/UAT; automation and regression testing.

### Software Audit
- Independent examination of processes, artifacts, and compliance with standards.
- Types: product audit (deliverables), process audit (method adherence), compliance audit (standards/regulatory), project audit (management, risk, schedule).
- Activities: plan audit → collect evidence → analyze → report findings → follow-up actions.

### Measurements & Evidence
- Checklists, sampling, document reviews, interviews, tool outputs (build logs, test reports), configuration baselines.

### Compliance & Governance
- Standards/policies: coding standards, QA policies, security requirements; regulatory (where applicable).
- Risk management: identify, assess, mitigate; audit findings feed back into risk registers.

## Key Terms
- Audit, Compliance, Evidence, Baseline, Governance, Risk.

## Quick Revision
- Testing finds defects; audits ensure process and compliance.
- Audits produce findings and corrective action plans.

## Advanced Topics

### Software Auditing Practices
- **Types of Audits:** Process audits (CMMI, ISO compliance), product audits (code quality, security), compliance audits (regulatory).
- **Audit Phases:** Planning (scope, criteria), execution (evidence collection, interviews), reporting (findings, recommendations), follow-up (corrective actions).
- **Audit Evidence:** Documents, test results, code reviews, logs, interviews; must be verifiable and traceable.
- **Audit Standards:** ISO 19011 (auditing guidelines), IEEE 1028 (software reviews and audits).

### Security Testing and Auditing
- **SAST (Static):** Analyze source code for vulnerabilities; tools like SonarQube, Checkmarx.
- **DAST (Dynamic):** Test running applications; tools like OWASP ZAP, Burp Suite.
- **Penetration Testing:** Simulate attacks; identify exploitable vulnerabilities.
- **Security Audits:** Verify compliance with security policies, standards (PCI DSS, HIPAA, GDPR).

### Compliance and Governance
- **Regulatory Compliance:** Industry-specific regulations (healthcare HIPAA, finance SOX, data GDPR).
- **Software Licensing:** Open-source compliance (GPL, MIT, Apache); license scanning tools.
- **Data Privacy:** Anonymization, pseudonymization, consent management, right to be forgotten.
- **Audit Trails:** Immutable logs for accountability; who, what, when, where.

### Continuous Compliance
- **Compliance as Code:** Automate compliance checks in CI/CD; policy as code (OPA, Sentinel).
- **DevSecOps Audits:** Security integrated in pipeline; automated vulnerability scanning, dependency checks.
- **Governance Frameworks:** COBIT, ITIL for IT governance; align IT with business objectives.
