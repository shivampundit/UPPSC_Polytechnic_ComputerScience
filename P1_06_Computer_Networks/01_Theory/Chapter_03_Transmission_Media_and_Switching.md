# Chapter 03: Transmission Media & Switching

## 1. Chapter Objective
Explain physical transmission media (copper, fiber, wireless) with properties and impairments, and compare switching methods (circuit, packet, message). Cover practical L2 switching (MAC learning, VLANs, STP) and introduce ISDN briefly.

## 2. Transmission Media Overview
Media carry bits as signals. Choice depends on distance, bandwidth, environment, and cost.

### 2.1 Copper (Electrical)
- **Twisted Pair (TP):**
	- **UTP/STP:** Unshielded/Shielded; categories Cat5e/Cat6/Cat6a/Cat7.
	- **Bandwidth & Distance:** Up to 1–10 Gbps on short runs (≈100 m). Higher categories support higher frequencies.
	- **Pros:** Cheap, easy to install, PoE support.
	- **Cons:** Susceptible to EMI, limited distance, crosstalk.
- **Coaxial:**
	- Used in cable TV, older Ethernet (10BASE2/5), RF links.
	- Better shielding than UTP; moderate distances.

### 2.2 Fiber Optic (Optical)
- **Single‑Mode Fiber (SMF):**
	- Narrow core (~9 μm), laser light; long distances (10–80+ km), high bandwidth.
	- Lower attenuation and dispersion; expensive optics.
- **Multi‑Mode Fiber (MMF):**
	- Larger core (~50/62.5 μm), LED/VCSEL sources; shorter distances (up to 300–550 m for 10G).
	- Modal dispersion limits distance; cheaper than SMF.
- **Pros:** Immune to EMI, secure (harder to tap), ultra‑high speeds.
- **Cons:** Higher install cost; precise termination and cleanliness required.

### 2.3 Wireless & Radio
- **Wi‑Fi (802.11):** 2.4 GHz (longer range, more interference), 5 GHz (higher throughput, shorter range), 6 GHz (Wi‑Fi 6E/7).
- **Cellular:** 4G/5G for wide‑area mobile connectivity; licensed spectrum.
- **Microwave & Satellite:** Long‑distance backhaul; higher latency (satellite) and weather sensitivity.
- **Pros:** Mobility, flexible deployment.
- **Cons:** Interference, multipath fading, security considerations.

## 3. Signal Properties & Impairments
- **Bandwidth:** Frequency range a medium can carry; higher bandwidth → higher data rate.
- **Attenuation:** Signal power loss over distance; measured in dB; requires amplification/repeaters.
- **Noise & SNR:** Unwanted signals reduce reliability; higher SNR → better bit error rates.
- **Delay Components:**
	- **Propagation delay:** Distance / signal speed (~2×10^8 m/s in copper/fiber; speed of light adjusted for medium).
	- **Transmission delay:** Packet size / link rate.
	- **Queueing/processing delay:** Congestion & device handling.
- **Dispersion (Fiber):** Pulse spreading causing intersymbol interference (chromatic/modal).
- **Interference (Copper/Wireless):** EMI, crosstalk, multipath; mitigated by twisting, shielding, diversity.

### Line Coding & Modulation (Glance)
- **Line coding:** NRZ, Manchester, 4B/5B; ensure clock recovery and DC balance.
- **Modulation:** ASK/FSK/PSK/QAM in wireless; maps bits to signal changes.

## 4. Switching Fundamentals
Switching decides how data traverses a network fabric.

### 4.1 Circuit Switching
- **Concept:** Dedicated path established for call duration; constant bandwidth.
- **Pros:** Predictable latency and QoS; no congestion once circuit is set.
- **Cons:** Inefficient for bursty traffic; setup time; underutilized capacity.
- **Examples:** PSTN, early telephony exchanges.

### 4.2 Packet Switching
- **Datagram model:** Each packet routed independently; best‑effort delivery.
- **Virtual circuit (VC):** Logical connection with label/ID; maintains path state (e.g., MPLS LSPs).
- **Pros:** Efficient sharing; resilient; scales to Internet.
- **Cons:** Variable delay; potential loss; needs congestion control.

### 4.3 Message Switching (Historical)
- Entire message stored and forwarded; large delays; precursor to packet switching.

## 5. Practical L2 Switching (Bridging)
Modern Ethernet switches operate at Layer‑2.

- **MAC Learning:** Switch builds CAM table by observing source MACs; forwards frames based on destination MAC.
- **Flooding & Broadcast:** Unknown unicasts and broadcasts flooded within VLAN; ARP uses broadcast.
- **Broadcast Domains:** Defined by VLANs; routers/L3 switches separate domains.
- **Switch vs Hub:** Hub repeats bits (shared collision domain); switch isolates ports (full‑duplex, no collisions).

### 5.1 Spanning Tree Protocol (STP/RSTP)
- Prevents Layer‑2 loops by calculating a loop‑free tree.
- **Root bridge** selection via bridge priority; **port roles** (root, designated, alternate).
- **RSTP (802.1w)** converges faster than STP; variants MSTP for multiple trees.

### 5.2 VLANs & Trunking
- **VLAN (802.1Q):** Logical segmentation; tag frames with VLAN IDs to isolate traffic.
- **Access vs Trunk ports:** Access carries one VLAN; trunk carries multiple VLANs (tagged).
- **Design:** Separate `Users`, `Servers`, `Voice` VLANs; apply ACLs at L3 for segmentation.

### 5.3 Link Aggregation (LACP)
- Bundle multiple physical links into one logical link for higher bandwidth and redundancy.

### 5.4 QoS at Layer‑2
- **802.1p CoS:** Priority tagging inside 802.1Q; queuing and scheduling (WFQ/CBWFQ) prioritize voice/video.

## 6. Data Center Switching Patterns
- **Leaf‑Spine:** All leafs connect to all spines; predictable latency; ECMP across multiple paths.
- **East–West traffic:** Microservices communicate within data center; design favors low‑latency fabrics.

## 7. ISDN Overview (Brief)
- **Integrated Services Digital Network:** Digital telephony/signaling; BRI (2B+D), PRI (23B/30B + D) channels.
- Provided early digital access for voice/data; largely superseded by broadband/VoIP.

## 8. Key Terms
- **Attenuation, SNR, bandwidth, propagation delay, dispersion, NRZ, Manchester, QAM, circuit switching, packet switching, CAM table, STP/RSTP, VLAN (802.1Q), trunk, LACP, 802.1p**

## 9. Quick Revision
- Copper vs fiber vs wireless trade‑offs.
- Delay components and their impact on performance.
- Circuit vs packet switching differences.
- L2 switch behavior: MAC learning, STP, VLAN tagging.

## 10. Advanced Notes: PHY/Link and Switching Details
- PAM‑4 in high‑speed Ethernet encodes 2 bits/symbol; raises SNR requirements—FEC on the link mitigates residual errors.
- 802.1p PCP (priority code point) enables per‑class queuing/scheduling; combine with DSCP at L3 for end‑to‑end QoS.
- Cut‑through vs store‑and‑forward latency: for small frames and low BER environments, cut‑through can save several µs per hop; store‑and‑forward contains errors and supports speed changes.
- VOQ on crossbar switches prevents HoL blocking; schedulers (iSLIP/DRR/WFQ) arbitrate output fairly.

### 10.1 Wireless Specifics
- OFDMA (11ax/be) allows parallel subcarrier scheduling; BSS coloring reduces co‑channel contention; TWT (Target Wake Time) reduces power consumption on clients.
- Rate adaptation selects MCS based on SNR/packet error rate; aggregation increases efficiency but can increase latency under loss.

