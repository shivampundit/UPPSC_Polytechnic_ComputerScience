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

## Exam Tips
- Draw a secure network with DMZ, NGFW, IDS/IPS, VPN
- Explain IPsec components (IKEv2, ESP/AH) at a high level
- Discuss false positives/negatives and tuning

## Practice Questions
1. Propose a firewall rule set and justify choices.
2. Compare IDS vs IPS and SIEM’s role.
3. Explain WPA3 improvements over WPA2.
4. Design segmentation strategy for multi-tier app.
5. Outline site-to-site IPsec configuration considerations.
