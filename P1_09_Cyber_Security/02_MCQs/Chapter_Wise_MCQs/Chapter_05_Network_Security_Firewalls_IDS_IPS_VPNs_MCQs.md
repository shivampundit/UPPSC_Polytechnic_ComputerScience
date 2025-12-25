# Chapter 05: Network Security — Firewalls, IDS/IPS, VPNs — MCQs

1) A stateful firewall tracks:
- A. Only IP headers
- B. Connection state (flows) to allow/deny packets
- C. MAC addresses only
- D. TLS certificates
- Answer: B — Decision based on established connections.

2) NGFW adds:
- A. L7 inspection, application awareness, user/ID controls
- B. Only NAT
- C. Only packet filtering
- D. Only WAF features
- Answer: A — Beyond classic L3/L4 rules.

3) IDS vs IPS difference:
- A. IDS blocks; IPS monitors
- B. IDS monitors/alerts; IPS can block/inline
- C. Both are firewalls
- D. Both are VPNs
- Answer: B — IPS enforces.

4) DMZ purpose:
- A. Internal secure segment only
- B. Isolated segment to host public‑facing services
- C. Wireless network
- D. Backup zone
- Answer: B — Limit exposure of internal network.

5) IPSec modes:
- A. Tunnel and transport
- B. CBC and GCM
- C. Client and server
- D. NAT and PAT
- Answer: A — Encapsulation styles.

6) IKE in IPSec negotiates:
- A. Routing tables
- B. Security associations, keys, and parameters
- C. TLS ciphers
- D. DNS records
- Answer: B — Key exchange for IPSec.

7) SSL VPN is commonly used for:
- A. Site‑to‑site only
- B. Remote access via TLS over HTTPS
- C. NAT traversal only
- D. DMZ isolation
- Answer: B — User‑level VPN via browser/agent.

8) Split tunneling means:
- A. All traffic goes through VPN
- B. Some traffic uses VPN while other goes direct to internet
- C. No encryption
- D. Two VPNs simultaneously
- Answer: B — Balance performance/security.

9) WAF primarily protects against:
- A. L3 routing
- B. Web application attacks (SQLi, XSS)
- C. IPSec issues
- D. ARP spoofing
- Answer: B — HTTP layer protections.

10) Network segmentation reduces:
- A. Lateral movement by isolating sensitive systems
- B. Encryption strength
- C. Authentication needs
- D. Logging
- Answer: A — Contain breaches.
