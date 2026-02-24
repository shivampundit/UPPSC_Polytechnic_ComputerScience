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

### Firewall Technologies Comprehensive

**Packet Filtering Firewalls (First Generation)**
- **Operation**: Layer 3/4; filter based on IP addresses, ports, protocols
- **Rules**: 5-tuple (src IP, dst IP, src port, dst port, protocol)
- **Stateless**: Each packet evaluated independently; no context
- **Performance**: Fast (simple rule matching); hardware-accelerated
- **Limitations**: 
  - No application awareness (can't distinguish HTTP vs HTTPS content)
  - Vulnerable to IP spoofing, fragmentation attacks
  - Can't track connection state (difficult to allow return traffic)
- **Example Rule**: `iptables -A INPUT -s 192.168.1.0/24 -p tcp --dport 80 -j ACCEPT`
- **Use Case**: Edge routers, simple perimeter security

**Stateful Inspection Firewalls (Second Generation)**
- **Operation**: Track connection state; maintain state table
- **State Table**: Stores connection 5-tuple + state (NEW, ESTABLISHED, RELATED, INVALID)
- **Advantages**:
  - Allows related traffic automatically (FTP data channel, ICMP errors)
  - Prevents out-of-sequence packets, invalid flags
  - Reduces rule complexity (no need to explicitly allow return traffic)
- **Connection States**:
  - **NEW**: First packet of new connection
  - **ESTABLISHED**: Part of existing connection
  - **RELATED**: New connection related to existing (e.g., FTP data)
  - **INVALID**: Not matching any known connection
- **Example**: 
  - Outbound: Client initiates TCP to server:80; firewall tracks connection
  - Inbound: Server response allowed automatically (ESTABLISHED state)
- **Vendors**: Cisco ASA, pfSense, iptables (conntrack module)

**Application Layer/Next-Generation Firewalls (NGFW - Third Generation)**
- **Capabilities**:
  - **Deep Packet Inspection (DPI)**: Inspect application payloads (Layer 7)
  - **Application Identification**: Recognize apps regardless of port (Skype on port 443)
  - **User/Group Identity**: Integrate AD/LDAP; policies per user
  - **SSL/TLS Decryption**: MITM proxy; inspect encrypted traffic
  - **Intrusion Prevention (IPS)**: Inline threat blocking
  - **Threat Intelligence**: Dynamic feeds; reputation-based blocking
  - **Sandboxing**: Detonate files in isolated environment; detect zero-days

- **SSL/TLS Inspection Details**:
  - **Process**: Firewall presents own certificate; decrypts → inspects → re-encrypts
  - **Challenges**: 
    - Certificate trust (install firewall CA on clients)
    - Privacy concerns (inspect personal traffic)
    - Certificate pinning breaks (mobile apps)
    - Performance overhead (compute-intensive)
  - **Exemptions**: Banking, healthcare (HIPAA), certificate-pinned apps
  - **Legal**: Mandatory employee consent; some jurisdictions restrict

- **User-ID Integration**:
  - **Methods**: Agent on DCs, LDAP queries, RADIUS/TACACS, 802.1X, terminal services
  - **Benefits**: Policies follow users; nomadic workers
  - **Example**: "Marketing group can access social media; Finance blocked"

- **Vendors & Features**:
  - **Palo Alto**: App-ID, User-ID, Content-ID, WildFire (cloud sandboxing)
  - **Fortinet**: FortiGuard threat intel, SD-WAN integration
  - **Checkpoint**: Threat Emulation, Threat Extraction (sanitize files)
  - **Cisco Firepower**: Snort IPS, AMP (Advanced Malware Protection)

**DMZ (Demilitarized Zone) Design**
- **Purpose**: Segment public-facing services from internal network
- **Architecture**:
  - **Three-Legged**: Internet → Firewall → DMZ (web, email, DNS) | Internal Network
  - **Dual-Firewall**: Internet → External FW → DMZ → Internal FW → Internal Network
- **Rules**:
  - Internet → DMZ: Allow HTTP/HTTPS, SMTP, DNS (specific ports only)
  - DMZ → Internal: Deny most; allow only required (DB queries, authentication)
  - Internal → DMZ: Allow management, backups
  - DMZ → Internet: Deny (prevent compromised server from attacking externally)
- **Services in DMZ**: Web servers, mail relays, DNS secondaries, VPN concentrators, proxy servers
- **Hardening**: Minimal services, patched, monitored, no sensitive data

**Egress Filtering**
- **Purpose**: Control outbound traffic; prevent data exfiltration, C2 communication
- **Rules**:
  - Whitelist allowed destinations (business-critical SaaS)
  - Block unusual ports (IRC, Tor default ports)
  - Inspect DNS queries (detect DNS tunneling, DGA domains)
  - Monitor data volumes (sudden large uploads)
- **Techniques**:
  - Application control (block P2P, remote access tools)
  - URL filtering (categorize; block malware, anonymizers)
  - DLP (Data Loss Prevention) integration
- **Challenges**: Encrypted traffic (HTTPS), legitimate cloud services

### Intrusion Detection & Prevention Systems (IDS/IPS) Comprehensive

**IDS vs IPS Comparison**

| Aspect | IDS (Intrusion Detection) | IPS (Intrusion Prevention) |
|--------|---------------------------|---------------------------|
| Deployment | Passive (span port, tap) | Inline (bridge mode) |
| Action | Alert only | Block + Alert |
| Performance Impact | None (out-of-band) | Latency (in-line) |
| False Positive Risk | Low (alerts ignored) | High (blocks legit traffic) |
| Use Case | Monitoring, forensics | Active defense |

**Detection Methods Deep Dive**

**1. Signature-Based Detection**
- **Mechanism**: Pattern matching; rules database (Snort rules, YARA)
- **Snort Rule Example**:
  ```
  alert tcp any any -> 192.168.1.0/24 80 (msg:"SQL Injection Attempt"; content:"' OR '1'='1"; sid:1000001;)
  ```
- **Advantages**: Low false positives; fast; well-understood threats
- **Disadvantages**: Misses zero-days; requires constant updates; evasion via obfuscation
- **Evasion Techniques**:
  - Encoding (URL encoding, Unicode)
  - Fragmentation (split payload across packets)
  - Polymorphism (change attack signature while preserving function)
  - Encryption (TLS-encrypted attacks)

**2. Anomaly-Based Detection**
- **Mechanism**: Establish baseline behavior; alert on deviations
- **Baselines**: Network traffic patterns, protocol usage, bandwidth, connection rates
- **Methods**:
  - Statistical (mean, standard deviation; threshold-based)
  - Machine Learning (clustering, classification; models: Random Forest, Isolation Forest)
  - Deep Learning (RNNs for sequential traffic analysis)
- **Advantages**: Detects zero-days; novel attacks
- **Disadvantages**: High false positives (legitimate changes trigger alerts); training period required
- **Tuning**: Adjust sensitivity; whitelist known anomalies (patch Tuesday traffic spike)

**3. Behavioral/Protocol Analysis**
- **Mechanism**: Verify protocol compliance; detect misuse
- **Example**: HTTP request with SQL commands; DNS response with unusual length
- **Protocols Analyzed**: HTTP, DNS, SMTP, SMB, RDP
- **Advantages**: Detects protocol-level attacks (DNS tunneling, HTTP smuggling)
- **Example Detection**: DNS query for domain with high entropy (DGA - Domain Generation Algorithm)

**NIDS (Network IDS) vs HIDS (Host IDS)**

**Network-Based IDS (NIDS)**
- **Deployment**: Span port (mirror traffic), network tap, inline
- **Scope**: Monitors network segments; sees all traffic
- **Advantages**: Single sensor covers multiple hosts; undetectable to attacker
- **Disadvantages**: Blind to encrypted traffic (without decryption); misses host-level activity (file changes)
- **Tools**: Snort, Suricata, Zeek (Bro), Cisco Stealthwatch

**Host-Based IDS (HIDS)**
- **Deployment**: Agent on each host
- **Monitoring**: File integrity (checksums), log analysis, process monitoring, registry changes
- **Advantages**: Sees encrypted traffic (pre-encryption); detects local attacks
- **Disadvantages**: Resource overhead; per-host deployment; attacker can disable
- **Tools**: OSSEC, Wazuh, Tripwire, AIDE (Advanced Intrusion Detection Environment)
- **Example Detection**: Unauthorized file modification in /etc/passwd, new persistence mechanism (scheduled task)

**IPS Inline Deployment Modes**
- **Bridge Mode (Transparent)**: Layer 2; no IP address; invisible to network
- **Routed Mode**: Layer 3; IP address on each interface; routing decisions
- **Failopen vs Failclose**:
  - **Failopen**: On failure, bypass (traffic flows); availability over security
  - **Failclose**: On failure, block all traffic; security over availability
  - **Recommendation**: Failopen for production; failclose for high-security

**Tuning & False Positive Reduction**
- **Baseline**: Monitor-only mode; identify noisy rules
- **Whitelist**: Legitimate traffic patterns (vulnerability scanners, backup traffic)
- **Custom Signatures**: Tailor to environment; remove irrelevant rules
- **Risk-Based Prioritization**: Focus on critical assets; deprioritize low-value alerts
- **Correlation**: Use SIEM; multiple low-priority events → high-priority incident
- **Alert Fatigue**: Too many false positives → analysts ignore; "cry wolf" syndrome

**Evasion Techniques & Countermeasures**

**Fragmentation**
- **Attack**: Split malicious payload across multiple packets
- **Countermeasure**: Reassembly at IDS/IPS; stateful inspection

**Encoding/Obfuscation**
- **Attack**: URL encoding (%27 for '), Unicode, base64
- **Countermeasure**: Normalization; decode before inspection

**Encryption (TLS)**
- **Attack**: Encrypted C2 traffic; IDS can't inspect
- **Countermeasure**: SSL/TLS decryption (MITM proxy); certificate pinning detection

**Timing Attacks**
- **Attack**: Slow attacks (low and slow DDoS); evade rate-based detection
- **Countermeasure**: Long-term behavioral analysis; anomaly detection

**Polymorphism**
- **Attack**: Change signature per instance (metamorphic malware)
- **Countermeasure**: Behavioral detection; sandboxing

### SIEM (Security Information & Event Management) Comprehensive

**SIEM Architecture**
- **Components**:
  1. **Log Collection**: Agents, syslog, APIs, database connectors
  2. **Normalization**: Convert logs to common schema
  3. **Storage**: Long-term retention (compliance: 90 days to 7 years)
  4. **Correlation Engine**: Real-time rule processing
  5. **Analytics**: UEBA, threat intelligence, dashboards
  6. **Alerting**: Email, SMS, ticketing (ServiceNow, Jira)
  7. **Response**: SOAR playbooks

**Log Sources**
- **Network**: Firewall, IDS/IPS, proxy, VPN, DNS
- **Endpoints**: OS logs (Windows Event, syslog), antivirus, EDR
- **Applications**: Web servers (Apache/IIS), databases, authentication (AD, RADIUS)
- **Cloud**: AWS CloudTrail, Azure Activity Log, GCP Audit Logs
- **Physical Security**: Badge access, CCTV

**Correlation Rules Examples**

**1. Brute Force Detection**
- **Logic**: 5+ failed logins from same IP within 5 minutes → Alert
- **Rule**: `COUNT(event_type="failed_login", src_ip=X) > 5 IN 5min`

**2. Lateral Movement**
- **Logic**: User authenticates to 10+ hosts in 1 hour (Pass-the-Hash)
- **Rule**: `UNIQUE_COUNT(dst_host WHERE event_type="login", user=X) > 10 IN 1h`

**3. Data Exfiltration**
- **Logic**: Upload >1GB to external IP in 10 minutes
- **Rule**: `SUM(bytes_out WHERE dst_ip NOT IN internal_network) > 1GB IN 10min`

**4. Compromised Account**
- **Chain**: Failed login → Successful login → Privilege escalation → Access sensitive file
- **Rule**: Multi-stage correlation; timeline-based

**UEBA (User & Entity Behavior Analytics)**
- **Baseline**: Normal user behavior (login times, locations, accessed resources)
- **Anomalies**:
  - Login from unusual location (geo-impossible travel: US → China in 1 hour)
  - Access to unusual resources (accountant accessing source code repository)
  - Unusual data volume (employee downloads 50GB before resignation)
  - Off-hours activity (login at 3 AM; never before)
- **Machine Learning**: Clustering (peer group analysis), supervised learning (known insider threats)
- **Use Cases**: Insider threat detection, compromised credentials, account takeover

**SOAR (Security Orchestration, Automation & Response)**
- **Purpose**: Automate repetitive tasks; reduce response time
- **Playbooks**:
  - **Phishing Email**: Parse → Extract IOCs → Block sender → Quarantine emails → Notify users
  - **Malware Detection**: Alert → Isolate host → Memory dump → Sandbox file → Threat intel lookup → Remediate
  - **Brute Force**: Alert → Block IP (firewall API) → Reset password → Notify user
- **Integration**: APIs to firewalls, EDR, ticketing, threat intel platforms
- **Vendors**: Palo Alto Cortex XSOAR, Splunk Phantom, IBM Resilient, Swimlane

**SIEM Vendors & Platforms**
- **Splunk**: SPL query language; powerful analytics; high cost; app ecosystem
- **IBM QRadar**: Flow-based analysis; offenses; cognitive analytics
- **ArcSight (OpenText)**: Real-time correlation; ESM (Enterprise Security Manager)
- **Elastic (ELK)**: Open-source; Elasticsearch, Logstash, Kibana; scalable; security module
- **Microsoft Sentinel**: Cloud-native; Azure integration; KQL (Kusto Query Language)
- **Sumo Logic**: Cloud SIEM; log management; real-time analytics

**SIEM Challenges**
- **Volume**: Terabytes of logs daily; storage cost; query performance
- **Noise**: High false positives; alert fatigue
- **Tuning**: Continuous rule optimization; baseline updates
- **Skill Gap**: SOC analysts need training; complex query languages
- **Cost**: Licensing (per GB/day or EPS - Events Per Second); hardware; personnel

### VPN Technologies Comprehensive

**IPsec VPN Deep Dive**

**IPsec Components**
1. **AH (Authentication Header - Protocol 51)**:
   - Provides: Authentication, integrity
   - Does NOT provide: Confidentiality (no encryption)
   - Issues: NAT breaks AH (modifies IP header); rarely used
   
2. **ESP (Encapsulating Security Payload - Protocol 50)**:
   - Provides: Confidentiality (encryption), authentication, integrity
   - Modes: Transport (encrypt payload only), Tunnel (encrypt entire packet; new IP header)
   - Recommended: Use ESP exclusively (AH deprecated)

**IKEv2 (Internet Key Exchange v2)**

**Phase 1: IKE SA Establishment**
- **Purpose**: Authenticate peers; establish secure channel for Phase 2
- **Messages**: IKE_SA_INIT (DH exchange, nonces) → IKE_AUTH (authentication, SA parameters)
- **Authentication Methods**:
  - Pre-shared keys (PSK): Shared secret; simple but doesn't scale
  - Certificates (PKI): X.509 certificates; mutual authentication; scalable
  - EAP (Extensible Authentication Protocol): Username/password; RADIUS integration
- **DH Groups**: 14 (2048-bit), 19 (256-bit ECC), 20 (384-bit ECC); avoid groups 1/2 (weak)
- **Algorithms**:
  - Encryption: AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305
  - Integrity: SHA-256, SHA-384, SHA-512 (if not using AEAD)
  - PRF (Pseudorandom Function): HMAC-SHA256

**Phase 2: IPsec SA (Child SA)**
- **Purpose**: Protect actual data traffic
- **Perfect Forward Secrecy (PFS)**: Optional DH exchange; new keys per Child SA
- **Traffic Selectors**: Define protected traffic (src/dst IP, ports)
- **Rekey**: Periodic; before SA lifetime expires; seamless

**IPsec Tunnel vs Transport Mode**

| Aspect | Transport Mode | Tunnel Mode |
|--------|----------------|-------------|
| Encryption | Payload only | Entire IP packet |
| IP Header | Original (visible) | New IP header (original encrypted) |
| Use Case | Host-to-host, L2TP/IPsec | Site-to-site, remote access |
| Overhead | Lower | Higher (extra IP header) |
| NAT Traversal | Issues | Supported (NAT-T encapsulation in UDP:4500) |

**NAT Traversal (NAT-T)**
- **Problem**: NAT modifies IP/port; breaks IPsec (checksums fail)
- **Solution**: Encapsulate ESP in UDP:4500; NAT-T detection during IKE
- **Keep-Alives**: Periodic packets maintain NAT mapping

**Site-to-Site vs Remote Access**

**Site-to-Site VPN**
- **Use Case**: Connect branch offices to HQ; data center interconnect
- **Endpoints**: Routers, firewalls, VPN concentrators
- **Configuration**: Static tunnels; always-on
- **Routing**: Static routes or dynamic (OSPF, BGP over IPsec)
- **Example**: HQ (192.168.1.0/24) ↔ Branch (192.168.2.0/24)

**Remote Access VPN**
- **Use Case**: Mobile workers, work-from-home
- **Client**: VPN client software (native OS, third-party)
- **Authentication**: Username/password + MFA (TOTP, push)
- **IP Assignment**: DHCP pool, RADIUS attribute
- **Split Tunneling**:
  - **Full Tunnel**: All traffic via VPN (secure but slow for internet)
  - **Split Tunnel**: Only corporate traffic via VPN; internet direct (faster but local threats)
- **Posture Assessment**: Check antivirus, patches, firewall before connection; quarantine if non-compliant

**SSL/TLS VPN**

**Advantages over IPsec**
- **Firewall-Friendly**: TCP:443 (HTTPS); bypasses restrictive firewalls
- **No Client Install** (Clientless): Web portal; Java applets, HTML5
- **Ease of Use**: URL in browser; no complex configuration
- **Granular Access**: Per-application access control

**Deployment Modes**
1. **Clientless (Web Portal)**:
   - Access via browser; RDP, SSH, file shares through portal
   - Limitations: Some apps don't work (thick clients)
   
2. **Thin Client (Browser Plugin)**:
   - Java/ActiveX; more app support; still browser-based
   
3. **Full Client (Agent)**:
   - Software install; full network access; like IPsec experience
   - Examples: Cisco AnyConnect, Palo Alto GlobalProtect, Fortinet FortiClient

**SSL VPN Protocols**
- **OpenVPN**: Open-source; TLS-based; UDP:1194 or TCP:443; configuration flexibility
- **SSTP (Secure Socket Tunneling Protocol)**: Microsoft; encapsulates PPP in TLS; Windows native
- **Proprietary**: Vendor-specific (Cisco, Palo Alto)

**WireGuard VPN**
- **Modern Alternative**: 2020; kernel-integrated (Linux 5.6+); ~4000 lines of code (vs 400k+ for IPsec)
- **Cryptography**: ChaCha20-Poly1305, Curve25519, BLAKE2s; no cipher negotiation (opinionated)
- **Performance**: 3-4x faster than IPsec/OpenVPN; low latency
- **Configuration**: Simple; public keys only (like SSH)
- **Roaming**: Seamless IP changes (mobile networks); silent handshake
- **Use Cases**: Personal VPN, site-to-site, container networking (Kubernetes CNI)
- **Limitations**: No client identity (IP-based); privacy concerns (no ephemeral IPs)

### Wireless Security Comprehensive

**Wi-Fi Security Evolution**

**WEP (Wired Equivalent Privacy) - BROKEN**
- **Released**: 1997
- **Encryption**: RC4; 24-bit IV (initialization vector)
- **Vulnerability**: IV reuse; ~40,000 packets to crack key (5-10 min)
- **Tools**: Aircrack-ng
- **Status**: Deprecated; never use

**WPA (Wi-Fi Protected Access) - WEAK**
- **Released**: 2003 (stopgap for WEP)
- **Encryption**: TKIP (Temporal Key Integrity Protocol); RC4 with per-packet keys
- **Vulnerability**: TKIP deprecated (2009); dictionary attacks on PSK
- **Status**: Avoid; legacy only

**WPA2 (2004-2020)**
- **Encryption**: AES-CCMP (Counter Mode with CBC-MAC); 128-bit
- **Modes**:
  - **WPA2-Personal (PSK)**: Pre-shared key (password); susceptible to offline dictionary attacks (captured 4-way handshake)
  - **WPA2-Enterprise (802.1X)**: RADIUS authentication; per-user credentials; certificates
- **Vulnerabilities**:
  - **KRACK (Key Reinstallation Attack, 2017)**: Forces nonce reuse; MitM possible; patches available
  - **Weak PSK**: Short passwords easily cracked

**WPA3 (2018-Present) - CURRENT STANDARD**

**WPA3-Personal**
- **SAE (Simultaneous Authentication of Equals)**: Replaces PSK 4-way handshake
- **Forward Secrecy**: Different session keys per session; past sessions secure even if password known
- **Offline Dictionary Attack Protection**: Password not sent; brute-force must be online (rate-limited)
- **Transition Mode**: WPA3 + WPA2 support for legacy devices

**WPA3-Enterprise**
- **192-bit Security Mode** (WPA3-Enterprise-192):
  - Encryption: GCMP-256 (Galois/Counter Mode)
  - Key Derivation: HMAC-SHA-384
  - Key Exchange: ECDHE with 384-bit curves
  - Signatures: ECDSA-384
  - **Use Case**: Government, high-security (CNSA Suite - Commercial National Security Algorithm)

**OWE (Opportunistic Wireless Encryption)**
- **Purpose**: Encrypt open networks (cafes, airports); no authentication
- **Mechanism**: Anonymous DH key exchange
- **Protection**: Against passive eavesdropping; not active attacks
- **Indicator**: "Enhanced Open" networks

**802.1X / EAP for Enterprise Wi-Fi**

**Components**
- **Supplicant**: Client device (laptop, phone); requests access
- **Authenticator**: Access Point; relays auth to RADIUS
- **Authentication Server**: RADIUS server; validates credentials

**EAP Methods**

**EAP-TLS (Most Secure)**
- **Authentication**: Mutual TLS; client cert + server cert
- **Advantages**: Strong (PKI-based); no password
- **Disadvantages**: Certificate management overhead
- **Use Case**: Corporate; high-security

**EAP-TTLS / PEAP (Password-Based)**
- **Authentication**: Server cert only; client username/password in TLS tunnel
- **Inner Methods**: MSCHAPv2 (PEAP), PAP/CHAP (EAP-TTLS)
- **Advantages**: Easier deployment (no client certs)
- **Disadvantages**: Password vulnerabilities
- **PEAP vs EAP-TTLS**: Functionally similar; PEAP Microsoft-originated, more common

**Dynamic VLAN Assignment**
- **Mechanism**: RADIUS returns VLAN ID based on user/group
- **Use Case**: Guests → Guest VLAN; Employees → Corporate VLAN; BYOD → Restricted VLAN
- **Attributes**: RADIUS Tunnel-Type=VLAN, Tunnel-Medium-Type=802, Tunnel-Private-Group-ID=<vlan_id>

**Wireless Attacks & Defenses**

**Evil Twin Attack**
- **Attack**: Rogue AP mimics legitimate SSID; MitM
- **Defense**: 802.1X (server cert validation); avoid open/PSK networks; certificate pinning

**Deauthentication Attack**
- **Attack**: Spoofed deauth frames force disconnect; capture WPA2 4-way handshake
- **Defense**: 802.11w (Management Frame Protection); WPA3 mandatory MFP

**Rogue AP Detection**
- **Methods**: Wireless IDS (Cisco MSE, Aruba Clarity); RF scanning; compare MAC against authorized list
- **Remediation**: Auto-containment (deauth flood); alerts; physical location

**Wi-Fi Pineapple / Karma Attack**
- **Attack**: Device broadcasts probe requests (SSIDs); rogue AP responds; auto-connect
- **Defense**: Disable auto-connect; forget networks when done; use VPN on public Wi-Fi

### Network Segmentation & Zero Trust

**Traditional Flat Networks (Problem)**
- **Architecture**: All devices on same subnet; minimal internal controls
- **Risk**: Lateral movement; compromised workstation → access servers
- **Attack Example**: Ransomware spreads via SMB to entire network

**VLAN Segmentation (Basic)**
- **Purpose**: Logical separation; broadcast domains
- **Configuration**: Switch ports assigned to VLANs; inter-VLAN routing via Layer 3
- **Security**: ACLs on router/firewall; control inter-VLAN traffic
- **Example**: VLAN 10 (Users), VLAN 20 (Servers), VLAN 30 (IoT), VLAN 99 (Management)
- **Limitations**: Still flat within VLAN; host-to-host uncontrolled

**Micro-Segmentation (Advanced)**
- **Purpose**: Workload-level isolation; zero trust within data center
- **Technology**: Software-defined networking (SDN); policies follow workloads
- **Enforcement**: Virtual firewalls (vNICs), host-based agents, network overlays
- **Granularity**: Process-level (app X on host A can access service Y on host B)
- **Platforms**: VMware NSX, Cisco ACI, Illumio, GuardiCore
- **Benefits**: Contain breaches; prevent lateral movement; compliance (PCI-DSS microsegmentation)

**Zero Trust Network Access (ZTNA)**
- **Principle**: Never trust, always verify; no implicit trust from network location
- **Architecture**: Identity-based; authenticate/authorize every access; least privilege
- **Implementation**:
  - Software-Defined Perimeter (SDP): Hide infrastructure; authenticate before network access
  - BeyondCorp (Google model): Device inventory, continuous authentication, context-aware access
- **Comparison with VPN**:
  - VPN: Broad network access once authenticated
  - ZTNA: Application-level access; no lateral movement
- **Vendors**: Zscaler Private Access, Cloudflare Access, Palo Alto Prisma Access

### Government Exam Focus

**Indian Regulations & Standards**
- **IT Act 2000, Section 43**: Unauthorized access to computer systems; penalties
- **IT Act 2000, Section 66**: Computer-related offenses; hacking
- **CERT-In Directions**: Incident reporting mandates; 6-hour timeline for service providers
- **RBI Cybersecurity Framework (2016)**: Banks must implement defense-in-depth, segmentation, intrusion detection
- **NCIIPC (National Critical Information Infrastructure Protection Centre)**: Protect critical sectors (power, finance, telecom)
- **ISO 27001 Annex A.13**: Network security controls; segmentation, network controls, segregation
- **NIST SP 800-41**: Firewall guidelines; NIST SP 800-94: IDS/IPS guide

**Common Exam Topics**
- Firewall types comparison (packet filter vs stateful vs NGFW)
- IDS vs IPS deployment and use cases
- IPsec VPN configuration (IKEv2 phases, ESP vs AH)
- WPA3 improvements over WPA2
- SIEM correlation rule examples
- Network segmentation strategies

## Exam Tips for Government Exams
- **Firewall Generations**: Memorize 3 generations (packet filter → stateful → NGFW/application-aware)
- **IDS/IPS Deployment**: Know when to use passive (IDS) vs inline (IPS)
- **IPsec**: Understand Phase 1 (IKE SA) vs Phase 2 (IPsec SA/Child SA)
- **Wi-Fi**: WPA3-SAE eliminates offline dictionary attacks; forward secrecy
- **VPN Comparison**: IPsec (site-to-site, performance) vs SSL VPN (remote access, firewall-friendly)
- **SIEM**: Focus on correlation (multi-event detection), UEBA (anomaly detection)
- **Indian Context**: IT Act sections, CERT-In mandates, RBI cybersecurity framework

## Practice Questions for Government Exams

1. **Firewall Rule Design**: Design firewall rules for DMZ with web server (HTTP/HTTPS), internal database server, and management access. Include zones: Internet, DMZ, Internal.
   - **Solution**:
     - Internet → DMZ: Allow TCP:80,443 to web server
     - DMZ → Internal: Allow TCP:3306 from web server to DB server
     - Internal → DMZ: Allow TCP:22 (SSH) from admin workstation to web server
     - DMZ → Internet: Deny all
     - Default: Deny all

2. **IDS vs IPS Selection**: Organization has 10 Gbps network; cannot afford latency. Critical web server must be protected. Choose IDS or IPS? Justify.
   - **Answer**: IDS initially; analyze alerts for 2 weeks; tune rules; then deploy IPS with bypass mode (failopen). IDS avoids production impact while learning baseline.

3. **SIEM Correlation Rule**: Create rule to detect Pass-the-Hash attack (user logs into 10+ hosts in 1 hour using NTLM).
   - **Rule**: `IF event_type="authentication" AND auth_method="NTLM" THEN COUNT(DISTINCT destination_host) BY source_user IN 60min > 10 ALERT`

4. **IPsec Configuration**: Site-to-Site VPN between HQ (192.168.1.0/24) and Branch (192.168.2.0/24). Configure IKEv2 Phase 1 and Phase 2 parameters.
   - **Phase 1 (IKE SA)**:
     - Encryption: AES-256-GCM
     - DH Group: 14 (2048-bit)
     - Authentication: Pre-shared key or certificates
     - PRF: HMAC-SHA256
     - Lifetime: 28800 sec (8 hours)
   - **Phase 2 (IPsec SA)**:
     - Protocol: ESP
     - Encryption: AES-256-GCM
     - Perfect Forward Secrecy: DH Group 14
     - Traffic Selectors: 192.168.1.0/24 ↔ 192.168.2.0/24
     - Lifetime: 3600 sec (1 hour)

5. **WPA3 vs WPA2**: Explain why WPA3-SAE prevents offline dictionary attacks on captured handshakes.
   - **Answer**: WPA2 uses 4-way handshake; attacker captures handshake → brute-force PSK offline (millions of attempts/sec). WPA3-SAE uses Dragonfly key exchange; password not sent; authentication interactive (online brute-force rate-limited by AP); forward secrecy per session.

6. **Micro-Segmentation Design**: Data center has web tier (3 servers), app tier (5 servers), DB tier (2 servers). Design micro-segmentation policy.
   - **Policy**:
     - Web tier: Allow inbound TCP:443 from internet; allow outbound to app tier TCP:8080
     - App tier: Allow inbound TCP:8080 from web tier; allow outbound to DB tier TCP:3306
     - DB tier: Allow inbound TCP:3306 from app tier; deny all outbound
     - Deny all other inter-tier communication
     - Log all blocked attempts

7. **NAT Traversal**: IPsec ESP packets fail through NAT gateway. Explain why and describe NAT-T solution.
   - **Problem**: NAT modifies IP header (src IP, checksum); ESP authenticates entire packet → validation fails
   - **Solution**: NAT-T encapsulates ESP in UDP:4500; NAT only modifies UDP header; ESP payload intact; enabled by IKE negotiation (NAT detection)

8. **Evil Twin Defense**: Public Wi-Fi at airport; user connects to "Airport_WiFi". How to verify legitimacy?
   - **Steps**:
     1. Check for HTTPS (TLS) on all sites; verify certificates
     2. Use VPN (encrypt all traffic)
     3. Ask airport staff for official SSID
     4. Check for 802.1X (enterprise auth) or WPA3
     5. Avoid entering sensitive data
   - **Technical**: Certificate validation in PEAP/EAP-TTLS prevents evil twin (server cert mismatch)

9. **SIEM Log Volume Calculation**: 500 endpoints; 50 servers; each endpoint generates 500 events/day; each server 5000 events/day. Calculate daily log volume and 90-day retention at 1 KB/event.
   - **Calculation**:
     - Endpoints: 500 × 500 = 250,000 events/day
     - Servers: 50 × 5,000 = 250,000 events/day
     - Total: 500,000 events/day = 500,000 KB/day = ~488 MB/day
     - 90-day retention: 488 MB × 90 = 43,920 MB ≈ 43 GB

10. **DDoS Mitigation**: Website receives 100 Gbps traffic (normal: 1 Gbps). Describe multi-layer mitigation.
    - **Layer 3/4 (Volumetric)**:
      - Cloud scrubbing (Cloudflare, Akamai): absorb traffic; filter malicious
      - Anycast: distribute traffic across global POPs
      - BGP blackhole: null-route specific sources
    - **Layer 7 (Application)**:
      - Rate limiting: per-IP request quotas
      - CAPTCHA challenges: distinguish humans from bots
      - WAF: block malicious patterns (SQL injection in DDoS payload)
    - **Infrastructure**:
      - Auto-scaling: add capacity temporarily
      - CDN caching: offload origin server

11. **Indian IT Act Violation**: Company's network breached; attacker accessed customer data. Which IT Act section applies to the attacker?
    - **Section 43**: Unauthorized access to computer/network; damages up to ₹1 crore
    - **Section 66**: Hacking; imprisonment up to 3 years or fine up to ₹5 lakh
    - **Section 72A** (if data includes personal info): Disclosure of personal information; imprisonment up to 3 years or fine up to ₹5 lakh

12. **CERT-In Reporting**: Service provider detects ransomware infection affecting 1000 users. What are CERT-In reporting obligations?
    - **Requirement**: Report to CERT-In within 6 hours of awareness (as per 2022 directions)
    - **Details**: Incident description, affected systems, impact, mitigation steps
    - **Penalty**: Non-compliance can result in warnings, directives, or legal action under IT Act

13. **VPN Split Tunneling Risk**: Employee on home network uses VPN with split tunneling. Home network infected with malware. Describe risk and mitigation.
    - **Risk**: Malware on home network can access corporate resources via VPN tunnel; lateral movement from home → corporate
    - **Mitigation**:
      - Full tunnel VPN (all traffic via corporate)
      - Endpoint posture assessment (antivirus, patches) before VPN connection
      - Network Access Control (802.1X) in corporate network
      - Least privilege: VPN access only to required resources

14. **802.1X Deployment**: Organization wants to deploy 802.1X for wired and wireless networks. Design authentication strategy for employees, contractors, and guests.
    - **Employees**: EAP-TLS (certificates from corporate CA); corporate VLAN; full access
    - **Contractors**: PEAP-MSCHAPv2 (AD credentials); contractor VLAN; restricted access to project resources
    - **Guests**: Self-service registration portal → RADIUS-assigned credentials; guest VLAN; internet-only access; 24-hour expiration

15. **Snort Rule Creation**: Write Snort rule to detect SQL injection attempts in HTTP GET requests.
    - **Rule**:
      ```
      alert tcp any any -> any 80 (msg:"SQL Injection - GET Request"; flow:to_server,established; content:"GET"; http_method; pcre:"/(\%27)|(\')|(\-\-)|(\%23)|(#)/i"; sid:1000100; rev:1;)
      ```
    - **Explanation**:
      - `alert tcp`: Generates alert for TCP traffic
      - `any any -> any 80`: Any source to any destination port 80
      - `flow:to_server,established`: Only established connections to server
      - `content:"GET"; http_method`: HTTP GET requests
      - `pcre`: Regex for SQL injection chars (', --, #)
      - `sid:1000100`: Signature ID
