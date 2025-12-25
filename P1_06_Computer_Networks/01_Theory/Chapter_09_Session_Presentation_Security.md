# Chapter 09: Session, Presentation & Security

## 1. Chapter Objective
Understand the roles of OSI Session and Presentation layers and how modern networks implement equivalent functionality. Learn security foundations (CIA triad), protocol‑level security (TLS/SSL, IPsec, WPA3), authentication/authorization/accounting (AAA), and practical secure communication patterns.

## 2. Session Layer (L5) Concepts
- **Purpose:** Manage dialogs between endpoints: establish, maintain, and terminate sessions; provide checkpoints and recovery.
- **Features:**
	- **Dialog control:** Half/full duplex, token management (historical).
	- **Synchronization:** Checkpoints for long transfers; resume on failure.
	- **Exception handling:** Abort/timeout mechanisms.
- **Modern reality:** Session often embedded in application or transport (e.g., HTTP keep‑alive, TLS sessions, RPC frameworks).

### 2.1 Remote Procedure Call (RPC)
- **Idea:** Call a function on a remote system as if local.
- **Mechanism:** Client stubs marshal parameters (serialize), transport sends to server stubs, server executes, returns result.
- **Examples:** gRPC (HTTP/2, Protobuf), XML‑RPC/JSON‑RPC, ONC RPC, DCE/RPC.
- **Considerations:** Idempotency, timeouts/retries, versioning, authentication.

## 3. Presentation Layer (L6) Concepts
- **Purpose:** Ensure a common data representation across heterogeneous systems.
- **Functions:**
	- **Serialization/encoding:** JSON, XML, ASN.1, Protobuf, Avro.
	- **Compression:** Gzip/Deflate, Brotli, zstd; negotiated via application headers (e.g., HTTP `Content-Encoding`).
	- **Encryption:** Often realized via TLS sitting between L6/L7 conceptually.
- **Data translation:** EBCDIC↔ASCII (historical); modern Unicode/UTF‑8 normalization.

## 4. Security Foundations
- **CIA triad:**
	- **Confidentiality:** Prevent unauthorized disclosure (encryption, access control).
	- **Integrity:** Prevent unauthorized modification (MACs, signatures, checksums).
	- **Availability:** Ensure service continuity (redundancy, DDoS protection).
- **Threats:** Eavesdropping, tampering, spoofing, replay, MitM, DoS/DDoS.
- **Controls:** Encryption, authentication, authorization, auditing, segmentation, least privilege.

## 5. TLS/SSL (Transport‑Layer Security)
- **Goal:** Secure application traffic (HTTPS, SMTP submission, IMAP, etc.).
- **Handshake (TLS 1.2/1.3 gist):**
	- Negotiate versions/cipher suites → authenticate server via certificate (X.509/PKI) → establish shared keys (ECDHE) → switch to encrypted channel.
	- **TLS 1.3:** Fewer round trips, mandatory forward secrecy, streamlined ciphers.
- **Certificates & PKI:**
	- Issued by CAs; chain validation; hostname verification; OCSP/CRLs for revocation.
- **Data protection:**
	- **Confidentiality:** Symmetric encryption (AES‑GCM/ChaCha20‑Poly1305).
	- **Integrity:** AEAD provides authenticated encryption.
- **Client auth:** Optional mTLS (client certificates) for mutual authentication.

## 6. IPsec (Network‑Layer Security)
- **Goal:** Secure at L3; site‑to‑site or host‑to‑host VPNs.
- **Protocols:** AH (integrity/authentication), ESP (encryption + integrity).
- **Modes:** Transport (host‑to‑host) vs Tunnel (gateway‑to‑gateway).
- **Key management:** IKEv2 negotiates SAs and keys.
- **Use cases:** Secure WAN links, remote access, inter‑DC connectivity.

## 7. Wi‑Fi Security (WPA2/WPA3)
- **WPA2‑PSK:** Shared passphrase; vulnerable to offline dictionary attacks if weak.
- **WPA3‑SAE:** Stronger handshake resisting offline attacks; improved forward secrecy.
- **Enterprise (802.1X):** EAP methods with RADIUS (AAA); per‑user credentials/certs.

## 8. AAA: Authentication, Authorization, Accounting
- **Authentication:** Verify identity (passwords, tokens, certificates, MFA).
- **Authorization:** Grant permissions/roles (RBAC/ABAC policies).
- **Accounting:** Log actions for billing/audit/compliance.
- **Protocols:** RADIUS, TACACS+ (device admin), OAuth2/OIDC (web), SAML (federation).

## 9. Secure Design & Operations
- **Segmentation:** VLANs/VRFs/subnets; micro‑segmentation with firewalls or SDN.
- **Zero Trust:** Verify explicitly, least privilege, assume breach.
- **Key management:** Rotate keys, protect secrets (HSMs, vaults), enforce TLS everywhere.
- **Logging & monitoring:** SIEM, IDS/IPS, NetFlow, anomaly detection.
- **Patch & hardening:** Keep stacks updated, disable weak ciphers, enforce secure defaults.

## 10. Practical Walkthroughs
- **HTTPS service:** Web app → reverse proxy (TLS termination with mTLS optional) → internal services over TLS; HSTS enforced; certificates rotated via ACME.
- **IPsec tunnel:** Branch edge gateway (ESP tunnel) ↔ DC gateway; IKEv2 auth, route‑based VPN; QoS + traffic selectors.
- **Enterprise Wi‑Fi:** WPA3‑Enterprise with 802.1X; RADIUS for AAA; per‑VLAN access; guest portal isolated.

## 11. Key Terms
- **RPC, serialization, compression, TLS handshake, PKI, mTLS, IPsec (AH/ESP), IKEv2, WPA3‑SAE, 802.1X, RADIUS, TACACS+, OAuth2/OIDC, zero trust, segmentation**

## 12. Quick Revision
- Session: dialog control, checkpoints; often implemented at app/transport today.
- Presentation: encoding/compression/encryption; formats like JSON/Protobuf and TLS.
- Security: CIA, TLS vs IPsec vs WPA3; AAA basics.

## 13. Exam Tips
- Draw TLS 1.3 handshake phases and explain forward secrecy.
- Compare IPsec transport vs tunnel with example deployments.
- Explain WPA2 vs WPA3 security differences and when to prefer 802.1X.
- Map security controls to OSI layers (L2 Wi‑Fi, L3 IPsec, L7 TLS).

## 14. Practice Questions
1. Outline an RPC call lifecycle with serialization, authentication, and error handling.
2. Given an HTTP API, select an encoding (JSON vs Protobuf) and compression; justify trade‑offs.
3. Design a site‑to‑site VPN with IPsec: choose mode, protocols, and key exchange; discuss routing.
4. Propose a Wi‑Fi security design for a campus using WPA3‑Enterprise and explain the 802.1X flow.
