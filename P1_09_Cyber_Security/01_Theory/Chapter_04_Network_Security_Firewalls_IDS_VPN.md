# Chapter 4: Network Security — Firewalls, IDS/IPS, VPNs

## Firewall

A firewall monitors and controls network traffic based on predefined security rules, acting as a barrier between trusted and untrusted networks.

### Firewall Types

| Type | Layer | Function | Pros | Cons |
|---|---|---|---|---|
| **Packet filter** | Network (3) | Filter by source/dest IP, port, protocol | Fast, simple | No state, no deep inspection |
| **Stateful inspection** | Transport (4) | Track connection state (SYN, ESTABLISHED) | Context-aware | More resource-intensive |
| **Application gateway (proxy)** | Application (7) | Inspect application-layer data | Deep inspection | Slower, per-application config |
| **Circuit-level gateway** | Session (5) | Validate TCP handshake | Low overhead | No content inspection |
| **Next-gen firewall (NGFW)** | All | DPI + IPS + application awareness | Comprehensive | Expensive, complex |

### Firewall Architecture

```
Internet ──→ [Screening Router] ──→ [DMZ] ──→ [Internal Firewall] ──→ Internal Network
                  (packet filter)      │
                                  [Web Server]
                                  [Mail Server]
                                  [DNS Server]

DMZ = Demilitarized Zone: hosts public-facing servers
      protected from both Internet and internal network
```

### Firewall Rule Example

| Rule | Source IP | Dest IP | Port | Protocol | Action |
|---|---|---|---|---|---|
| 1 | Any | 10.0.0.5 | 80 | TCP | Allow |
| 2 | Any | 10.0.0.5 | 443 | TCP | Allow |
| 3 | 10.0.0.0/24 | Any | Any | Any | Allow |
| 4 | Any | Any | Any | Any | **Deny** (default) |

Rules evaluated top-to-bottom; first match applies. **Default deny** is best practice.

---

## Intrusion Detection and Prevention

### IDS (Intrusion Detection System)

Monitors traffic and alerts on suspicious activity. **Does not block** — passive.

### IPS (Intrusion Prevention System)

Monitors and **actively blocks** malicious traffic — inline.

### Detection Methods

| Method | Description | Pros | Cons |
|---|---|---|---|
| **Signature-based** | Match against known attack patterns | Low false positives | Cannot detect unknown (zero-day) attacks |
| **Anomaly-based** | Detect deviations from normal behavior baseline | Detects novel attacks | Higher false positive rate |
| **Stateful protocol analysis** | Compare against expected protocol behavior | Catches protocol violations | Resource intensive |

### IDS Placement

| Type | Monitors | Example |
|---|---|---|
| **NIDS** (Network-based) | Network traffic at key points | Snort, Suricata |
| **HIDS** (Host-based) | System logs, file integrity, processes | OSSEC, Tripwire |

### IDS vs. IPS vs. Firewall

| Feature | Firewall | IDS | IPS |
|---|---|---|---|
| Action | Block/allow by rules | Alert only | Alert and block |
| Position | Inline (gateway) | Passive (tap/span) | Inline |
| Inspection depth | L3-L7 (varies) | Deep packet | Deep packet |
| Response | Preventive | Detective | Preventive + Detective |

---

## Access Control

### Access Control Models

| Model | Description | Example |
|---|---|---|
| **DAC** (Discretionary) | Owner decides who can access | Unix file permissions |
| **MAC** (Mandatory) | System enforces labels (clearance levels) | Military: Top Secret > Secret > Confidential |
| **RBAC** (Role-Based) | Permissions assigned to roles, users assigned roles | Enterprise: Admin, Manager, User roles |
| **ABAC** (Attribute-Based) | Policies based on user/resource/environment attributes | "All managers in HR can access payroll during business hours" |

### Access Control Matrix

|  | File A | File B | Printer |
|---|---|---|---|
| **Alice** | Read, Write | Read | Print |
| **Bob** | Read | Read, Write | — |
| **Charlie** | — | Read | Print |

Implementations: **ACLs** (column-based: per-resource) or **Capability lists** (row-based: per-user).

---

## VPN (Virtual Private Network)

Creates a secure, encrypted tunnel over a public network.

```
Remote User                                  Corporate Network
┌─────────┐    Encrypted Tunnel (VPN)    ┌─────────────────┐
│  Client  │◄══════════════════════════►│  VPN Gateway    │
│ (VPN SW) │    Over public Internet     │ (VPN Server)    │
└─────────┘                              └────────┬────────┘
                                                  │
                                          Internal Resources
```

### VPN Types

| Type | Connection | Use |
|---|---|---|
| **Remote access** | User to network | Employee working from home |
| **Site-to-site** | Network to network | Branch office to HQ |
| **SSL/TLS VPN** | Browser-based, application-level | Web portal access |

### VPN Protocols

| Protocol | Layer | Security | Description |
|---|---|---|---|
| **IPsec** | Network (3) | Strong | AH (authentication) + ESP (encryption + auth) |
| **L2TP/IPsec** | Data Link (2) + IPsec | Strong | L2TP tunneling + IPsec encryption |
| **OpenVPN** | Application | Strong | Uses SSL/TLS, open source |
| **PPTP** | Data Link (2) | Weak | Outdated, known vulnerabilities |
| **WireGuard** | Network (3) | Strong | Modern, fast, minimal codebase |

### IPsec Modes

| Mode | Protection | Header |
|---|---|---|
| **Transport** | Encrypts only payload (original IP header visible) | Between hosts |
| **Tunnel** | Encrypts entire original packet (new IP header added) | Between gateways (site-to-site) |

---

## CCTV and Physical Intrusion Detection

| Measure | Description |
|---|---|
| **CCTV** | Video surveillance for monitoring and deterrence |
| **Motion detectors** | Infrared, microwave, or ultrasonic sensors |
| **Access badges** | RFID/smart cards for physical entry |
| **Biometric locks** | Fingerprint, retina scanners at entry points |
| **Mantraps** | Double-door entry with authentication between doors |
| **Environmental controls** | Fire suppression, temperature monitoring, flood detection |
