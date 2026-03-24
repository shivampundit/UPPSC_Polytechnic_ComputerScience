# Chapter 1: Information Systems, Security Fundamentals, and Threat Landscape

## Information Systems

### Definition and Components

An information system (IS) collects, processes, stores, and distributes information to support decision-making, coordination, and control.

| Component | Description |
|---|---|
| **Hardware** | Physical devices — servers, computers, network equipment |
| **Software** | Applications and OS |
| **Data** | Raw facts stored in databases |
| **People** | Users, administrators, developers |
| **Processes** | Business procedures and workflows |
| **Network** | Communication infrastructure |

### Types of Information Systems

| Type | Purpose | Users |
|---|---|---|
| **TPS** (Transaction Processing) | Record daily transactions | Operational staff |
| **MIS** (Management Information) | Summarize and report data | Middle management |
| **DSS** (Decision Support) | Model and analyze data for decisions | Managers |
| **EIS** (Executive Information) | Strategic dashboards | Senior executives |
| **KMS** (Knowledge Management) | Capture and share organizational knowledge | All levels |
| **ERP** (Enterprise Resource Planning) | Integrate all business functions | Organization-wide |

---

## Information Security

### CIA Triad

```
          Confidentiality
              /\
             /  \
            /    \
           /  CIA \
          /________\
   Integrity     Availability
```

| Principle | Goal | Threat Example |
|---|---|---|
| **Confidentiality** | Only authorized access to information | Data breach, eavesdropping |
| **Integrity** | Data is accurate and unaltered | Tampering, man-in-the-middle |
| **Availability** | Systems accessible when needed | DDoS attack, hardware failure |

### Extended Security Properties

| Property | Description |
|---|---|
| **Authentication** | Verify identity of users/systems |
| **Authorization** | Grant appropriate access levels |
| **Non-repudiation** | Prevent denial of actions (digital signatures) |
| **Accountability** | Actions traceable to responsible entity (audit trails) |

---

## Threats to Information Systems

### Threat Classification

| Category | Examples |
|---|---|
| **Natural** | Floods, earthquakes, fire, power failure |
| **Human (intentional)** | Hacking, malware, social engineering, insider threats |
| **Human (unintentional)** | Misconfiguration, accidental deletion, weak passwords |
| **Technical** | Hardware failure, software bugs, network outages |

### Attack Types

| Attack | Description | Layer |
|---|---|---|
| **Passive** | Eavesdropping, traffic analysis (no modification) | Network |
| **Active** | Modification, fabrication, interruption, replay | Network |
| **Social engineering** | Phishing, pretexting, baiting, tailgating | Human |
| **Insider threat** | Malicious or negligent employee | Organizational |
| **APT** | Advanced Persistent Threat — long-term targeted attack | All |

---

## Information Assurance

Measures to protect and defend information systems by ensuring confidentiality, integrity, availability, authentication, and non-repudiation.

### Defense in Depth

```
┌──────────────────────────────────────┐
│ Layer 1: Physical Security           │ (guards, locks, CCTV)
│  ┌──────────────────────────────┐    │
│  │ Layer 2: Perimeter Security  │    │ (firewalls, DMZ)
│  │  ┌──────────────────────┐    │    │
│  │  │ Layer 3: Network     │    │    │ (IDS/IPS, segmentation)
│  │  │  ┌──────────────┐    │    │    │
│  │  │  │ Layer 4: Host│    │    │    │ (antivirus, patching)
│  │  │  │ ┌──────────┐ │    │    │    │
│  │  │  │ │Layer 5:  │ │    │    │    │
│  │  │  │ │Application│ │    │    │    │ (input validation, auth)
│  │  │  │ │┌────────┐│ │    │    │    │
│  │  │  │ ││Layer 6:││ │    │    │    │
│  │  │  │ ││  Data  ││ │    │    │    │ (encryption, backup)
```

---

## Security Risk Analysis

### Risk Terminology

| Term | Definition |
|---|---|
| **Asset** | Anything of value (data, hardware, reputation) |
| **Threat** | Potential cause of harm |
| **Vulnerability** | Weakness that can be exploited |
| **Risk** | Probability of threat exploiting vulnerability × impact |
| **Control/Countermeasure** | Safeguard to reduce risk |

### Risk Formula

$$Risk = Threat \times Vulnerability \times Impact$$

### Risk Assessment Process

```
1. Asset identification → What needs protection?
2. Threat identification → What can go wrong?
3. Vulnerability assessment → What weaknesses exist?
4. Impact analysis → What is the damage if exploited?
5. Risk evaluation → Prioritize by likelihood × impact
6. Risk treatment → Accept, mitigate, transfer, or avoid
```

### Risk Treatment Strategies

| Strategy | Description | Example |
|---|---|---|
| **Avoid** | Eliminate the risk | Don't store sensitive data |
| **Mitigate** | Reduce likelihood or impact | Install firewall, encrypt data |
| **Transfer** | Shift risk to third party | Cyber insurance, outsource |
| **Accept** | Acknowledge and monitor | Low-impact, low-probability risks |
