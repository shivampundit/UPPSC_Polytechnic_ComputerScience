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

**Q11.** NGFW (Next-Generation Firewall) capabilities:
- A. Only packet filtering
- B. Layer 7 inspection; app/user awareness; SSL decryption; threat intelligence; IPS
- C. No stateful inspection
- D. Only port blocking
- **Correct Answer:** B  
- **Explanation:** NGFWs add context-aware controls beyond traditional port/IP filtering.

**Q12.** IDS vs IPS difference:
- A. IDS inline, IPS passive
- B. IDS passive monitoring/alerting; IPS inline blocking/prevention
- C. No difference
- D. IPS only logs
- **Correct Answer:** B  
- **Explanation:** IPS actively blocks threats; IDS detects and alerts without blocking.

**Q13.** SIEM (Security Information & Event Management) provides:
- A. Only firewall rules
- B. Log aggregation, correlation, alerting, dashboards, compliance reporting
- C. No monitoring
- D. Only storage
- **Correct Answer:** B  
- **Explanation:** SIEM centralizes security monitoring and threat detection across infrastructure.

**Q14.** IPsec components:
- A. Only encryption
- B. IKEv2 (key exchange), ESP (encryption+integrity), AH (auth only; deprecated)
- C. No authentication
- D. Only compression
- **Correct Answer:** B  
- **Explanation:** IPsec suite provides VPN confidentiality, integrity, and authentication.

**Q15.** WPA3 improvements over WPA2:
- A. Weaker security
- B. SAE (replaces PSK); forward secrecy; prevents offline dictionary attacks
- C. No changes
- D. Simpler passwords
- **Correct Answer:** B  
- **Explanation:** WPA3 addresses WPA2 weaknesses (KRACK, weak PSK).

**Q16.** 802.1X port-based authentication uses:
- A. No authentication
- B. Supplicant (client) → Authenticator (switch/AP) → RADIUS; EAP methods
- C. Only passwords
- D. No roles
- **Correct Answer:** B  
- **Explanation:** 802.1X provides network access control via centralized authentication.

**Q17.** Micro-segmentation:
- A. Traditional VLANs
- B. Software-defined workload-level isolation; zero trust; granular policies
- C. No segmentation
- D. Only physical networks
- **Correct Answer:** B  
- **Explanation:** Micro-segmentation limits lateral movement within data centers/clouds.

**Q18.** SOAR (Security Orchestration, Automation & Response):
- A. Manual only
- B. Automated playbooks for incident response; integrate tools; reduce MTTR
- C. No automation
- D. Only logging
- **Correct Answer:** B  
- **Explanation:** SOAR automates repetitive security tasks and orchestrates response workflows.

**Q19.** DMZ (Demilitarized Zone) purpose:
- A. No security benefit
- B. Isolate public-facing services; firewall rules limit DMZ → internal access
- C. Full internal access
- D. No firewalls
- **Correct Answer:** B  
- **Explanation:** DMZ adds defense layer between internet and internal network.

**Q20.** DNS security measures:
- A. No protections needed
- B. DNSSEC (signed records), DNS filtering (block malicious domains), DoH/DoT (encryption)
- C. Only caching
- D. No encryption
- **Correct Answer:** B  
- **Explanation:** DNS security prevents hijacking, spoofing, and data exfiltration.
