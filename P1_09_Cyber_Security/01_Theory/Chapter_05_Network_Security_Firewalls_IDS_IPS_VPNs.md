# Chapter 05: Network Security (Firewalls/IDS/IPS/VPNs)

## Objectives
- Understand network defense components and architectures
- Learn firewall types, IDS/IPS, and VPN technologies
- Apply segmentation and access control best practices

## Theory
### Firewalls
- Packet Filtering: stateless rules; simple but limited
- Stateful Inspection: tracks connections; better context
- NGFW: application-aware, user identity, SSL inspection, IPS features
- NAT, Port Forwarding; DMZ design; egress filtering

### IDS/IPS
- IDS: detect malicious patterns (signature/behavior/anomaly)
- IPS: inline prevention; tuning to reduce false positives
- SIEM: log aggregation, correlation, alerting; SOC operations

### VPNs
- IPsec: site-to-site or remote; ESP/AH; IKEv2; strong crypto suites
- SSL/TLS VPN: remote access via application tunnels
- Split tunneling vs full; posture checks

### Wireless & Network Access
- Wi‑Fi: WPA3, SAE; disable WEP/WPA
- NAC: 802.1X, RADIUS; posture-based access control
- Segmentation: VLANs, microsegmentation, zero trust network access

## Key Terms
- Stateful, NGFW, DMZ, Egress filtering
- IDS, IPS, SIEM, SOC, IOCs
- IPsec, IKEv2, ESP/AH, SSL VPN, WPA3, 802.1X

## Quick Revision
- NGFWs add app/user awareness; IPS prevents inline
- IPsec vs SSL VPNs suit different scenarios
- Segmentation limits blast radius and lateral movement

## Advanced Topics

### Next-Gen Firewall (NGFW) Deep Dive
- **Layer 7 Inspection**: application-layer filtering (HTTP, DNS, FTP); block specific apps (BitTorrent, TikTok) vs port-based blocking
- **SSL/TLS Inspection (Decryption)**: MITM proxy; decrypt → inspect → re-encrypt; privacy/legal concerns; breaks certificate pinning
- **User/Group-Based Policies**: integrate with AD/LDAP; policies follow user, not just IP
- **Threat Intelligence Feeds**: dynamic block lists (malicious IPs, domains); cloud-based sandboxing (Palo Alto WildFire, Cisco Talos)
- **Vendors**: Palo Alto, Fortinet, Checkpoint, Cisco Firepower

### Intrusion Detection/Prevention Systems (IDS/IPS) Advanced
- **Detection Methods**: Signature (pattern matching; fast but misses zero-days), Anomaly (baseline behavior; ML-based; high false positives), Behavior (protocol analysis; detects misuse)
- **Deployment**: Network-based (NIDS/NIPS; span port/tap), Host-based (HIDS; agents on endpoints)
- **Tuning**: reduce false positives (alert fatigue); whitelist benign traffic; custom signatures; risk-based prioritization
- **Evasion Techniques**: fragmentation, encoding, encryption (TLS), polymorphic payloads; mitigations via protocol normalization, deep packet inspection
- **Open Source**: Snort, Suricata, Zeek (formerly Bro)

### SIEM (Security Information & Event Management)
- **Functions**: log aggregation, normalization, correlation, alerting, dashboards, compliance reporting
- **Correlation Rules**: detect multi-stage attacks (e.g., failed login → privilege escalation → data exfiltration)
- **UEBA (User & Entity Behavior Analytics)**: ML for anomaly detection (unusual login times, data access patterns)
- **SOAR (Security Orchestration, Automation & Response)**: playbooks for automated response (isolate host, block IP)
- **Vendors**: Splunk, IBM QRadar, ArcSight, Elastic SIEM

### IPsec & VPN Protocols Advanced
- **IPsec Components**: IKEv2 (key exchange), ESP (encryption + integrity), AH (authentication only; deprecated)
- **IKEv2 Phases**: Phase 1 (IKE SA establishment; DH exchange, auth), Phase 2 (IPsec SA; Child SA for data)
- **Cipher Suites**: IKE: AES-GCM, DH group 14+; ESP: AES-256-GCM, SHA-256
- **Split Tunneling**: only corp traffic via VPN; internet direct; reduces load but allows local threats
- **SSL VPN (TLS VPN)**: clientless (web portal) or client-based (OpenVPN, Cisco AnyConnect); Layer 7; firewall-friendly (TCP 443)
- **WireGuard**: modern VPN; kernel-level; Noise protocol; ChaCha20-Poly1305; fast; simple configuration; peer-to-peer

### Wireless Security Deep Dive
- **WPA3 (Wi-Fi Protected Access 3)**: SAE (Simultaneous Authentication of Equals) replaces PSK; forward secrecy; prevents offline dictionary attacks
- **WPA3-Enterprise**: 192-bit security mode; CNSA Suite (NSA); GCMP-256, HMAC-SHA-384
- **Evil Twin Attacks**: rogue AP mimics legit SSID; mitigation via certificate-based auth (802.1X)
- **Rogue AP Detection**: wireless IDS/IPS; RF scanning; validate MACs against whitelist

### Network Access Control (NAC) & 802.1X
- **802.1X**: port-based authentication; Supplicant (client) → Authenticator (switch/AP) → Authentication Server (RADIUS)
- **EAP Methods**: EAP-TLS (certificates), EAP-TTLS, PEAP (username/password in TLS tunnel)
- **Posture Assessment**: check antivirus, patches, firewall; quarantine non-compliant devices; remediation VLAN
- **Dynamic VLANs**: assign VLAN based on user/device; RADIUS returns VLAN ID

### Network Segmentation & Micro-Segmentation
- **Traditional Segmentation**: VLANs; flat-ish east-west traffic; firewall between VLANs
- **Micro-Segmentation**: software-defined policies; zero trust model; workload-level isolation; NSX, ACI, Cisco Tetration
- **DMZ (Demilitarized Zone)**: exposed services (web, email); firewall rules: internet → DMZ (limited), DMZ → internal (restricted)
- **Jump Box (Bastion Host)**: hardened; single entry point for admin access; MFA, logging

### Advanced Threats & Defenses
- **DDoS Mitigation**: rate limiting, traffic scrubbing (Cloudflare, Akamai), Anycast, blackhole routing
- **DNS Security**: DNSSEC (signed records), DNS filtering (block malicious domains), DoH/DoT (encrypted DNS)
- **BGP Hijacking**: RPKI (Resource Public Key Infrastructure) validates route origins
- **East-West Traffic Inspection**: traditional firewalls inspect north-south; micro-segmentation addresses lateral movement

