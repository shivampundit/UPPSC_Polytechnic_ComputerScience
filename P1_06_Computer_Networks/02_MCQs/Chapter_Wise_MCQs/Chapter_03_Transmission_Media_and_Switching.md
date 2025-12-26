# Computer Networks – Chapter 03: Transmission Media & Switching (MCQs)

**Q1.** Which medium offers highest bandwidth and immunity to EMI?
A. Twisted pair  
B. Coaxial cable  
C. Optical fiber  
D. Wireless (2.4 GHz)

Correct Answer: C  
Explanation: Fiber has high bandwidth and is immune to electromagnetic interference.

**Q2.** Attenuation refers to:
A. Increase in signal strength  
B. Delay due to processing  
C. Reduction of signal amplitude over distance  
D. Doppler shift effects

Correct Answer: C  
Explanation: Signals lose strength as they travel through media.

**Q3.** Which switching technique sets up a dedicated path before data transfer?
A. Packet switching  
B. Circuit switching  
C. Message switching  
D. Store-and-forward switching only

Correct Answer: B  
Explanation: Circuit switching reserves a dedicated end-to-end circuit.

**Q4.** Packet switching typically uses:
A. Frequency reservation  
B. Statistical multiplexing  
C. Time reservation only  
D. Dedicated links per user

Correct Answer: B  
Explanation: Packets share links dynamically based on demand.

**Q5.** Store-and-forward behavior occurs in:
A. Switches at Layer 2  
B. Routers at Layer 3  
C. Both A and B  
D. Only hubs

Correct Answer: C  
Explanation: Frames/packets are buffered and forwarded at Layer 2/3.

**Q6.** Wireless signals in 2.4 GHz band suffer primarily from:
A. Fiber dispersion  
B. Interference and limited channels  
C. Underwater absorption only  
D. No interference

Correct Answer: B  
Explanation: 2.4 GHz band is crowded; interference is common.

**Q7.** Virtual circuits are associated with:
A. Datagram networks only  
B. Connection-oriented packet switching  
C. Pure circuit switching only  
D. Hubs

Correct Answer: B  
Explanation: Virtual circuits provide connection state across packet networks.

**Q8.** Coaxial cable is commonly used for:
A. Long-haul backbone fiber replacement  
B. Cable TV distribution and some broadband  
C. CPU interconnects  
D. Satellite downlinks only

Correct Answer: B  
Explanation: Coax is standard for CATV and certain last-mile broadband.

**Q9.** Wavelength division multiplexing (WDM) applies to:
A. Twisted pair only  
B. Coaxial cable  
C. Optical fiber  
D. Satellite links only

Correct Answer: C  
Explanation: WDM multiplexes multiple optical wavelengths over fiber.

**Q10.** Message switching differs from packet switching because messages are:
A. Fixed small size  
B. Variable-length whole messages stored and forwarded  
C. Always encrypted  
D. Sent only on circuits

Correct Answer: B  
Explanation: Message switching forwards complete messages with higher delays.

**Q11.** Store-and-forward vs cut-through switching mainly differ in:
A. MAC learning  
B. Latency; cut-through forwards before full frame is received  
C. Duplex mode  
D. MTU size

Correct Answer: B  
Explanation: Cut-through reduces per-hop latency at risk of forwarding errored frames.

**Q12.** PAM‑4 signaling in high-speed Ethernet primarily increases:
A. Symbol rate  
B. Bits per symbol  
C. Wavelength count  
D. Noise immunity

Correct Answer: B  
Explanation: PAM‑4 encodes 2 bits per symbol, enabling higher throughput at same baud.

**Q13.** Forward Error Correction (FEC) in 100G/400G links is used to:
A. Eliminate need for CRC  
B. Reduce BER by correcting bit errors at the PHY  
C. Replace MAC addresses  
D. Avoid duplex negotiation

Correct Answer: B  
Explanation: FEC corrects certain patterns of bit errors, improving link reliability.

**Q14.** Virtual Output Queuing (VOQ) in switches mitigates:
A. Head-of-line blocking at input queues  
B. MAC flooding  
C. VLAN hopping  
D. ARP spoofing

Correct Answer: A  
Explanation: VOQ maintains per-destination queues to avoid blocking unrelated traffic.

**Q15.** 802.11ax (Wi‑Fi 6) introduces OFDMA primarily to:
A. Increase transmit power  
B. Allow multiple users in frequency subcarriers simultaneously  
C. Replace CSMA/CA  
D. Remove RTS/CTS

Correct Answer: B  
Explanation: OFDMA enables parallel transmissions by subdividing channels.

**Q16.** In optical fiber, chromatic dispersion causes:
A. Polarization loss only  
B. Pulse broadening due to wavelength-dependent speed  
C. Increased MAC collisions  
D. Duplex mismatch

Correct Answer: B  
Explanation: Different wavelengths travel at different velocities, spreading pulses.

**Q17.** SNR improvement by 3 dB implies:
A. Double the power ratio  
B. Half the bandwidth  
C. Double the symbol rate  
D. No change in capacity

Correct Answer: A  
Explanation: 3 dB ≈ factor of 2 in linear power terms.

**Q18.** A switch operating in cut-through mode will:
A. Always drop FCS errors  
B. Potentially forward frames with errors  
C. Never learn MACs  
D. Increase buffering delay

Correct Answer: B  
Explanation: Forwarding starts before FCS verification completes.

**Q19.** In MIMO, spatial multiplexing gains are maximized when:
A. Channels are highly correlated  
B. Channels are independent with rich scattering  
C. Only a single antenna is used  
D. Using hub repeaters

Correct Answer: B  
Explanation: Independence allows parallel streams without interference.

**Q20.** For a 1500-byte frame over 1 Gbps, transmission time is closest to:
A. 1.2 µs  
B. 12 µs  
C. 120 µs  
D. 1.2 ms

Correct Answer: B  
Explanation: 1500×8/1e9 ≈ 12 µs (ignoring headers/IFG).
