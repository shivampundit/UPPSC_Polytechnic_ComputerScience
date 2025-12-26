# Chapter 08: Transport Layer & Connection Management

## 1. Chapter Objective
Understand transport services and mechanisms with a practical focus on TCP: segment format, connection setup/teardown, reliability and ordering, flow vs congestion control, retransmission logic, performance tuning (MSS/MTU, window scaling, Nagle, delayed ACKs). Contrast UDP and QUIC.

## 2. Transport Services
- **Multiplexing/demultiplexing:** Ports identify application endpoints.
- **Reliability:** Ordering, loss recovery, duplication suppression.
- **Flow control:** Prevent sender from overwhelming receiver buffers.
- **Congestion control:** Adapt sending rate to network capacity.

## 3. TCP Segment Format (Key Fields)
- **Src/Dst Ports (16‑bit):** Identify endpoints.
- **Sequence Number:** Byte offset of first data byte in segment.
- **ACK Number:** Next expected byte (cumulative ACK).
- **Data Offset:** Header length.
- **Flags:** `SYN`, `ACK`, `FIN`, `RST`, `PSH`, `URG`.
- **Window Size:** Receiver’s advertised buffer space (flow control).
- **Checksum:** Covers header + data (with pseudo‑header).
- **Options:** MSS, Window Scaling, SACK Permitted/Blocks, Timestamps.

## 4. Connection Management

### 4.1 Three‑Way Handshake
1. **SYN:** Client proposes ISN (Initial Sequence Number), MSS, options.
2. **SYN‑ACK:** Server acknowledges client ISN, proposes its ISN/options.
3. **ACK:** Client acknowledges server ISN; connection established.

### 4.2 Teardown
- **FIN/ACK exchange:** Each side closes direction independently (half‑close) → `FIN` → `ACK` → peer `FIN` → `ACK`.
- **RST:** Abrupt termination on errors.
- **TIME_WAIT:** Client remains to ensure late segments do not corrupt new connections.

### 4.3 State Machine (Glance)
- `CLOSED → SYN_SENT → ESTABLISHED → FIN_WAIT → TIME_WAIT` (client typical).
- `LISTEN → SYN_RECEIVED → ESTABLISHED → CLOSE_WAIT → LAST_ACK` (server typical).

## 5. Reliability & Ordering
- **Cumulative ACKs:** Receiver ACKs highest in‑order byte; gaps cause same ACK to repeat.
- **Retransmission triggers:** Timeout (RTO) and **fast retransmit** (on 3 duplicate ACKs).
- **Selective ACK (SACK):** Receiver informs which blocks arrived; sender retransmits only missing ranges.

## 6. Flow Control (Receiver‑Driven)
- **Advertised Window (rwnd):** Limits sender’s in‑flight unACKed data.
- **Window scaling:** Option to expand 16‑bit window for high BDP paths.

## 7. Congestion Control (Network‑Driven)
- **Classic TCP (AIMD):**
	- **Slow Start:** `cwnd` begins small, grows exponentially via ACKs until threshold.
	- **Congestion Avoidance:** Linear growth after threshold.
	- **On loss:** Reduce `cwnd` (multiplicative decrease), enter fast recovery where applicable.
- **Fast Retransmit/Recovery:** Triggered by duplicate ACKs; retransmit lost segment, adjust `cwnd` without full slow start.
- **Modern variants:** CUBIC, BBR (model‑based), adapt growth based on RTT/throughput.

### 7.1 ECN and AQM Interaction
- **Explicit Congestion Notification (ECN):** Routers using AQM (e.g., RED/CoDel/PIE) can mark packets instead of dropping.
- **Endpoint behavior:** On ECN‑Echo feedback, the sender reduces `cwnd` similarly to loss response, avoiding drops and reducing latency.

### 7.2 Reno/CUBIC/BBR at a Glance
- **Reno:** Linear increase by roughly 1 MSS per RTT; halve `cwnd` on loss.
- **CUBIC:** `cwnd` follows a cubic function of time since last loss, improving performance on high‑BDP paths and reducing RTT bias.
- **BBR:** Builds a model of bottleneck bandwidth and RTT; paces at estimated bandwidth and maintains small queues; sensitive to accurate measurements.

### 7.3 Head‑of‑Line (HoL) Blocking and QUIC
- TCP delivers a single ordered bytestream per connection; loss stalls subsequent data (HoL) even across independent app messages.
- **QUIC streams** provide independent flow control/ordering atop UDP, reducing HoL at the application layer while still applying congestion control per connection.

## 8. Timers & RTT Estimation
- **RTO calculation:** Smoothed RTT (SRTT) and RTT variance (RTTVAR) per Jacobson/Karels.
- **Timestamps option:** Improve RTT measurement and PAWS protection.

## 9. Performance Tuning
- **MSS & MTU:** Choose MSS to avoid IP fragmentation; rely on PMTUD/PLPMTUD.
- **Nagle’s Algorithm:** Coalesce small writes into larger segments to reduce overhead; may be disabled for latency‑sensitive apps.
- **Delayed ACKs:** Receiver waits briefly to ACK, enabling piggyback; balance with sender’s Nagle settings.
- **Window Scaling:** Enable for high BDP links to maintain throughput.
- **Receive/Send buffer sizing:** Match `BDP = R · RTT` for sustained throughput.

## 10. UDP & QUIC
- **UDP:** Minimal transport; no reliability, ordering, or congestion control; used for DNS, streaming, real‑time apps with app‑level control.
- **QUIC:** Runs over UDP; integrates TLS, streams with independent flow control, faster handshakes, connection migration; mitigates TCP head‑of‑line blocking at application layer.

## 11. Practical Debugging
- **SYN backlog issues:** Tune server accept queues; use SYN cookies under SYN flood.
- **Retransmissions & duplicate ACKs:** Check path MTU, loss sources, AQM/ECN.
- **Throughput limits:** Inspect `cwnd`, `rwnd`, window scaling, and buffer sizes.

## 12. Quick Revision
- Segment fields: ports, seq/ack, window, flags, options.
- Handshake and teardown; why TIME_WAIT matters.
- Flow (rwnd) vs congestion (`cwnd`) control; fast retransmit/recovery.
- Tuning knobs: MSS, Nagle, delayed ACKs, scaling.

