# Computer Networks – Diagram Descriptions Summary

## OSI vs TCP/IP Stack Mapping
- Draw two stacks side by side: OSI (7 layers) vs TCP/IP (Link, Internet, Transport, Application).
- Arrows indicate mapping: OSI App/Pres/Session → TCP/IP Application; Transport ↔ Transport; Network ↔ Internet; Data Link/Physical ↔ Link.
- Label PDUs: bits, frames, packets, segments.

## VLAN-Tagged Ethernet Frame (802.1Q)
- Show Ethernet frame fields: Dest MAC | Src MAC | 802.1Q Tag (TPID=0x8100, PCP, DEI, VID) | EtherType | Payload | FCS.
- Indicate how tag inserts after MACs; VID selects VLAN.

## Switch MAC Learning
- Diagram with switch and three hosts.
- Arrows from hosts with source MACs; switch table: MAC → Port entries.
- Demonstrate forwarding decision: known MAC → unicast; unknown → flood in VLAN.

## NAT Translation Table
- Show internal hosts (192.168.1.10:12345) → NAT public (203.0.113.5:50001).
- Table columns: Private IP:Port | Public IP:Port | Protocol | Timeout.
- Return traffic matched to table and translated back.

## Subnetting Grid (/26 Example)
- Octet grid showing networks: 192.168.10.0, .64, .128, .192.
- Under each, ranges: .1–.62, .65–.126, .129–.190, .193–.254; broadcasts .63, .127, .191, .255.

## TCP Flow vs Congestion Control
- Two windows: Receive Window (flow control, advertised by receiver) vs Congestion Window (sender-side algorithm).
- Arrows showing rate adaptation: slow start (exponential), congestion avoidance (linear), fast retransmit/recovery.
