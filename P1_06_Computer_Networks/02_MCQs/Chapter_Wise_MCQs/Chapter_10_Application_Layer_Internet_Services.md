# Computer Networks – Chapter 10: Application Layer & Internet Services (MCQs)

**Q1.** HTTP/1.1 introduced:
A. Only non-persistent connections  
B. Persistent connections by default  
C. Removal of headers  
D. UDP transport

Correct Answer: B  
Explanation: HTTP/1.1 keeps TCP connections open for multiple requests.

**Q2.** SMTP primarily handles:
A. Mail retrieval  
B. Mail transfer between servers  
C. Web page retrieval  
D. DNS resolution

Correct Answer: B  
Explanation: SMTP transfers mail; POP/IMAP retrieve.

**Q3.** FTP active mode requires:
A. Server to connect back to client data port  
B. Client to connect to server data port only  
C. UDP only  
D. No control connection

Correct Answer: A  
Explanation: Active mode: server opens data connection to client.

**Q4.** DNS CNAME record indicates:
A. Alias of one name to another canonical name  
B. Mail server  
C. IPv6 address  
D. Text data

Correct Answer: A  
Explanation: CNAME maps an alias to the canonical hostname.

**Q5.** SNMP components include:
A. Manager, agents, MIB  
B. Router, switch, firewall  
C. MAC, IP, TCP  
D. TLS, IPSec, SSH

Correct Answer: A  
Explanation: SNMP manager polls agents; MIB stores managed objects.

**Q6.** HTTPS is:
A. HTTP over TLS  
B. HTTP over UDP  
C. SMTP over TLS  
D. DNS over TCP only

Correct Answer: A  
Explanation: HTTPS secures HTTP with TLS/SSL.

**Q7.** IMAP differs from POP because IMAP:
A. Deletes all mail on server  
B. Allows server-side folders and keeps messages on server by default  
C. Uses only UDP  
D. Is only for sending mail

Correct Answer: B  
Explanation: IMAP supports complex mailbox management on the server.

**Q8.** RESTful APIs commonly use:
A. SOAP XML envelopes only  
B. HTTP methods (GET, POST, PUT, DELETE) with JSON  
C. Only FTP  
D. SNMP

Correct Answer: B  
Explanation: REST uses HTTP verbs and resource representations (often JSON).

**Q9.** DHCP options can provide:
A. IP address only  
B. Subnet mask, gateway, DNS servers, and more  
C. VLAN tags  
D. TLS certificates

Correct Answer: B  
Explanation: DHCP supplies multiple network configuration parameters.

**Q10.** CDN improves performance by:
A. Centralizing resources  
B. Caching content near users across distributed nodes  
C. Increasing RTT  
D. Disabling TLS

Correct Answer: B  
Explanation: CDNs reduce latency via geographic caching.

**Q11.** HTTP/2 improves performance mainly by:
A. Bigger packets  
B. Multiplexing streams over one TCP connection  
C. Removing TLS  
D. Using UDP

Correct Answer: B  
Explanation: Multiple streams avoid HoL blocking at application level.

**Q12.** DNS TTL controls:
A. MX priority  
B. Cache duration of records  
C. TCP timeout  
D. TLS session resumption

Correct Answer: B  
Explanation: Higher TTL reduces query load but slows changes.

**Q13.** HTTP methods idempotent by spec include:
A. POST only  
B. GET, PUT, DELETE  
C. PATCH only  
D. CONNECT

Correct Answer: B  
Explanation: Repeating these should have same effects.

**Q14.** SMTP submission typically uses port:
A. 25  
B. 587 (with STARTTLS)  
C. 110  
D. 995

Correct Answer: B  
Explanation: 25 is relay; 587 is for client submission.

**Q15.** DoH/DoT secure DNS by:
A. Encrypting DNS over HTTPS/TLS  
B. Using ARP  
C. Blocking ICMP  
D. Using DHCP options

Correct Answer: A  
Explanation: DNS privacy via HTTPS (443) or TLS (853).

**Q16.** WebSockets upgrade HTTP to:
A. UDP  
B. Persistent full-duplex TCP channel  
C. ICMP  
D. FTP

Correct Answer: B  
Explanation: After upgrade, messages flow both directions over TCP.

**Q17.** SMTP authentication mechanism examples:
A. OAUTH only  
B. PLAIN, LOGIN, CRAM-MD5 (via SASL)  
C. SNMPv3  
D. IPSec

Correct Answer: B  
Explanation: SASL provides various auth methods for SMTP.

**Q18.** CDN cache misses primarily increase:
A. Propagation delay  
B. Origin fetch latency  
C. DNS TTL  
D. MSS

Correct Answer: B  
Explanation: Misses trigger upstream origin retrieval.

**Q19.** HTTP caching validators include:
A. ARP  
B. ETag/If-None-Match and Last-Modified/If-Modified-Since  
C. TTL  
D. SYN cookies

Correct Answer: B  
Explanation: Validators avoid transferring unchanged content.

**Q20.** SMTP with STARTTLS negotiates encryption:
A. Before connecting  
B. After initial plain connection via STARTTLS command  
C. Not at all  
D. Only on port 25

Correct Answer: B  
Explanation: STARTTLS upgrades the session to TLS in-band.
