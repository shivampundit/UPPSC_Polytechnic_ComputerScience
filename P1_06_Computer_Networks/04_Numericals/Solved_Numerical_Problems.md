# Computer Networks – Solved Numerical Problems

1) Propagation vs Transmission Delay
Given: Link length d = 1200 km fiber (v ≈ 2.0×10^8 m/s), packet size L = 1,500 bytes, R = 100 Mbps.
- Convert: L = 1,500 × 8 = 12,000 bits.
- t_tx = L/R = 12,000 / (100×10^6) = 1.2×10^4 / 1×10^8 = 1.2×10^−4 s = 0.12 ms.
- t_prop = d/v = 1,200,000 m / (2.0×10^8 m/s) = 6.0×10^−3 s = 6 ms.
Result: Propagation dominates (6 ms) vs transmission (0.12 ms).

2) Bandwidth–Delay Product and TCP Window
Given: R = 50 Mbps, RTT = 40 ms, MSS = 1460 bytes.
- BDP = R × RTT = 50×10^6 × 0.04 = 2.0×10^6 bits ≈ 250,000 bytes ≈ 244 KB.
- Required window ≥ 244 KB to fully utilize link.
- Approx packets in flight ≈ 244 KB / 1460 B ≈ 167 packets.

3) Subnetting a /24 into /26
Given: 192.168.10.0/24. Create 4 subnets /26.
- Mask /26 → block size = 64 addresses; usable per subnet = 62 hosts.
- Subnets:
  - 192.168.10.0/26 (hosts .1–.62, broadcast .63)
  - 192.168.10.64/26 (hosts .65–.126, broadcast .127)
  - 192.168.10.128/26 (hosts .129–.190, broadcast .191)
  - 192.168.10.192/26 (hosts .193–.254, broadcast .255)

4) Stop-and-Wait Efficiency
Given: R = 10 Mbps; L = 10,000 bits; distance d = 800 km (copper v ≈ 2.0×10^8 m/s).
- t_tx = L/R = 10,000 / 10×10^6 = 1×10^4 / 1×10^7 = 1×10^−3 s = 1 ms.
- t_prop = d/v = 800,000 / 2.0×10^8 = 4.0×10^−3 s = 4 ms.
- a = t_prop / t_tx = 4 / 1 = 4.
- η ≈ 1 / (1 + 2a) = 1 / (1 + 8) = 1/9 ≈ 11.11%.
Result: Low efficiency; use pipelining/window-based protocols to improve.

5) Effective Throughput with Overhead
Given: Payload = 1000 B; Headers (Ethernet+IP+TCP) ≈ 14 + 20 + 20 = 54 B; R = 100 Mbps.
- Frame size = 1000 + 54 = 1054 B.
- Efficiency = 1000 / 1054 ≈ 0.9487 → R_eff ≈ 95 Mbps.

6) Shannon Capacity with SNR
Given: B = 5 MHz, SNR_dB = 20 dB.
- SNR = 10^(20/10) = 100.
- C = B log2(1+SNR) = 5×10^6 × log2(101) ≈ 5×10^6 × 6.658 ≈ 33.29 Mbps.

7) Required TCP Window for Full Utilization
Given: R = 200 Mbps, RTT = 50 ms.
- BDP = 200×10^6 × 0.05 = 10×10^6 bits = 10 Mb ≈ 1.25 MB.
- Window ≥ 1.25 MB. If MSS = 1460 B, ≈ 1.25×10^6 / 1460 ≈ 856 segments.

8) Stop-and-Wait vs Sliding Window Throughput
Given: R = 20 Mbps, L = 2000 bytes, RTT = 30 ms.
- t_tx = (2000×8) / 20×10^6 = 0.0008 s = 0.8 ms.
- U_SAW = t_tx / (t_tx + 2×RTT) = 0.8 / (0.8 + 60) ≈ 1.33%.
- Sliding window with W = 64 → approx utilization ≈ min(1, W × U_SAW) ≈ 85%.

9) Effective Payload Rate with Headers and Interframe Gaps
Given: Ethernet payload 1400 B; L2+L3+L4 headers = 14+20+20 = 54 B; IFG+Preamble = 20 B.
- On-wire per frame = 1400 + 54 + 20 = 1474 B.
- Efficiency = 1400 / 1474 ≈ 95.0% → At 1 Gbps, ≈ 950 Mbps payload rate.

10) M/M/1 Queueing Delay
Given: Packet service rate μ = 50,000 pps; arrival λ = 40,000 pps.
- ρ = λ/μ = 0.8.  Wq = ρ / (μ − λ) = 0.8 / 10,000 = 80 µs.
- W = 1 / (μ − λ) = 1 / 10,000 = 100 µs; Lq = ρ^2/(1−ρ) = 0.64/0.2 = 3.2 packets.

11) Path MTU and MSS Selection
Given: Path MTU = 1500 B, IPv4 header 20 B, TCP header 20 B.
- MSS ≤ 1500 − 20 − 20 = 1460 B to avoid fragmentation.

12) CRC Remainder (Illustrative)
Given: Data 1101011011, generator G = 10011.
- Append 4 zeros (deg 4): 1101011011 0000; perform binary division by 10011 → remainder = 1110.
- Transmit data + CRC: 1101011011 1110 (receiver divides to verify remainder 0).

13) TCP Throughput Approximation with Loss
Given: MSS = 1200 B, RTT = 100 ms, loss p = 0.01.
- T ≈ (MSS/RTT) × (1/√p) = (1200 / 0.1) × (1/0.1) = 12,000 × 10 = 120,000 B/s ≈ 0.96 Mbps.

14) Utilization Impact of Jumbo Frames
Given: Same payload per second with 1500 B vs 9000 B frames at 10 Gbps; per-frame overhead 38 B.
- Overhead fraction 1500: 38/1538 ≈ 2.47%; 9000: 38/9038 ≈ 0.42% → higher goodput with jumbo.
