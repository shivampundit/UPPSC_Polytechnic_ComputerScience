# Chapter 7: Security Policies and Governance

## Security Policies

A security policy is a formal document defining an organization's approach to information security — what is protected, who is responsible, and what is acceptable.

### Policy Hierarchy

```
┌─────────────────────────────┐
│   Corporate Security Policy  │  ← High-level strategic direction
├─────────────────────────────┤
│     Issue-Specific Policies  │  ← Email, Internet, BYOD policies
├─────────────────────────────┤
│   Standards & Baselines      │  ← Mandatory requirements (e.g., password length ≥ 12)
├─────────────────────────────┤
│      Guidelines              │  ← Recommended practices
├─────────────────────────────┤
│      Procedures              │  ← Step-by-step instructions
└─────────────────────────────┘
```

### Types of Security Policies

| Policy | Scope | Content |
|---|---|---|
| **Acceptable Use Policy (AUP)** | All users | Permitted and prohibited uses of IT resources |
| **Password Policy** | All users | Length, complexity, rotation, storage requirements |
| **Email Policy** | Email users | Acceptable email use, attachment handling, encryption |
| **Internet/WWW Policy** | All users | Web browsing rules, prohibited sites, content filtering |
| **Remote Access Policy** | Remote workers | VPN requirements, device security, MFA |
| **BYOD Policy** | Personal device users | MDM requirements, acceptable apps, data separation |
| **Incident Response Policy** | IR team, all staff | Reporting procedures, escalation, forensics |
| **Data Classification Policy** | Data handlers | Classification levels (Public, Internal, Confidential, Restricted) |
| **Change Management Policy** | IT staff | Procedures for system changes, approval workflows |
| **Backup Policy** | IT operations | Backup frequency, retention, testing, offsite storage |

### Policy Development Process

```
1. Identify requirements (legal, regulatory, business)
2. Draft policy → stakeholder review
3. Approval by management
4. Communication and training
5. Implementation and enforcement
6. Regular review and update (annually or after incidents)
```

### Publishing and Notification

| Requirement | Description |
|---|---|
| **Distribution** | All affected personnel must have access to policies |
| **Acknowledgment** | Users sign/digitally acknowledge understanding |
| **Training** | Security awareness training covering key policies |
| **Accessibility** | Policies posted on intranet, referenced in onboarding |
| **Version control** | Track changes, maintain revision history |

---

## Information Security Governance

### Framework Components

| Component | Description |
|---|---|
| **Strategy** | Align security with business objectives |
| **Policies** | Define rules and expectations |
| **Organization** | Assign roles — CISO, security team, data owners |
| **Risk management** | Identify, assess, treat risks |
| **Compliance** | Meet legal and regulatory requirements |
| **Metrics** | Measure effectiveness of security program |

### Risk Management Process

```
1. Risk Identification → list assets, threats, vulnerabilities
2. Risk Assessment → likelihood × impact scoring
3. Risk Treatment → mitigate, accept, transfer, avoid
4. Risk Monitoring → continuous review, update risk register
```

### Security Architecture and Design

| Principle | Description |
|---|---|
| **Defense in depth** | Multiple layers of security controls |
| **Least privilege** | Minimum access necessary for the job |
| **Separation of duties** | No single person has complete control |
| **Fail-safe defaults** | Default to deny access |
| **Open design** | Security should not depend on secrecy of mechanism |
| **Complete mediation** | Every access checked against access control |

---

## Incident Response

### Incident Response Phases

```
1. Preparation    → IR plan, team, tools, training
2. Detection      → Monitoring, alerts, user reports
3. Containment    → Isolate affected systems (short-term / long-term)
4. Eradication    → Remove root cause (malware, vulnerability)
5. Recovery       → Restore systems, verify integrity
6. Lessons Learned→ Post-incident review, update procedures
```

### Incident Severity Levels

| Level | Description | Response Time |
|---|---|---|
| **Critical** | Data breach, ransomware, complete system down | Immediate |
| **High** | Targeted attack, significant service degradation | < 1 hour |
| **Medium** | Malware on single system, policy violation | < 4 hours |
| **Low** | Failed login attempts, spam increase | Next business day |

---

## Evolving Technology Security

### Mobile Security

| Threat | Countermeasure |
|---|---|
| Lost/stolen device | Remote wipe, device encryption |
| Malicious apps | App store vetting, MDM |
| Unsecured Wi-Fi | VPN, certificate-based auth |
| Jailbreaking/Rooting | Detection and compliance enforcement |

### Cloud Security

| Concern | Countermeasure |
|---|---|
| Data sovereignty | Know where data is stored; choose region |
| Shared responsibility | Understand provider vs. customer responsibilities |
| Access control | IAM, MFA, encryption keys management |
| Compliance | Verify cloud provider certifications (SOC 2, ISO 27001) |

**Shared Responsibility Model:**

| Component | IaaS | PaaS | SaaS |
|---|---|---|---|
| Data | Customer | Customer | Customer |
| Application | Customer | Customer | Provider |
| OS | Customer | Provider | Provider |
| Network | Provider | Provider | Provider |
| Physical | Provider | Provider | Provider |

### Supply Chain Security

| Risk | Countermeasure |
|---|---|
| Compromised vendor software | Software composition analysis, vendor assessment |
| Hardware supply chain tampering | Trusted suppliers, integrity checks |
| Third-party API risks | API security testing, rate limiting |
