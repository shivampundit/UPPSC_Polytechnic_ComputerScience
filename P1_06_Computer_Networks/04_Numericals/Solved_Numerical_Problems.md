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
