# Computer Networks – Flowcharts Summary

## TCP Three-Way Handshake
1) Client sends SYN(seq=x)
2) Server replies SYN-ACK(seq=y, ack=x+1)
3) Client sends ACK(ack=y+1)
State: Connection established; data transfer begins.

Termination (4-way):
1) FIN → ACK (client closes)
2) FIN → ACK (server closes)

## DNS Resolution (Typical)
1) Client checks cache/hosts
2) Query recursive resolver
3) Resolver checks cache; if miss, queries authoritative chain:
   - Root → TLD → Authoritative
4) Resolver caches and returns IP to client
5) Client connects to destination

## HTTP Request Lifecycle (HTTP/1.1)
1) TCP connect (or reuse persistent)
2) Client sends request (method, headers)
3) Server processes; may access DB/cache
4) Server sends response (status, headers, body)
5) Optional keep-alive; subsequent requests reuse connection

## Subnetting Steps (IPv4)
1) Determine required hosts/subnets
2) Choose mask; compute block size (256 − mask last octet)
3) List networks: start at 0, add block
4) For each subnet: network, usable range, broadcast

## OSPF Shortest Path First
1) Receive LSAs; build link-state database
2) Run Dijkstra from local router
3) Populate routing table with best paths
4) Flood updates on topology change

## NAT (Port Address Translation)
1) Host sends packet (src=private:port)
2) NAT translates src to public:ephemeral
3) Maintains mapping in table
4) Return traffic matched and translated back

## Path MTU Discovery (PMTUD)
1) Set DF flag; send packets
2) If too large, ICMP Fragmentation Needed returns MTU
3) Sender reduces packet size to discovered MTU
