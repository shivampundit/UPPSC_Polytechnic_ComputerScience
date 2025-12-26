# Operating Systems – Chapter 09: Networking and Security (MCQs)

1) Which API provides network communication primitives in UNIX/Linux?
A. pthreads
B. sockets
C. mmap
D. ioctl
Answer: B
Explanation: The sockets API enables TCP/UDP network communication.

2) Which layer is responsible for end-to-end reliable delivery in TCP/IP?
A. Link layer
B. Network layer
C. Transport layer
D. Application layer
Answer: C
Explanation: TCP in transport layer provides reliability and flow control.

3) The OS component enforcing inbound/outbound traffic rules is:
A. Scheduler
B. Firewall
C. Loader
D. Shell
Answer: B
Explanation: Firewalls enforce packet filtering based on policy.

4) Which is NOT a common authentication factor?
A. Something you know (password)
B. Something you have (token)
C. Something you are (biometrics)
D. Something you code (source program)
Answer: D
Explanation: Authentication uses knowledge, possession, and biometrics.

5) An Access Control List (ACL) on files defines:
A. CPU scheduling policy
B. Who can read/write/execute and under what conditions
C. Network routing paths
D. Memory allocation limits
Answer: B
Explanation: ACLs specify permissions for users/groups.

6) Which is TRUE of symmetric encryption?
A. Uses different keys for encrypt/decrypt
B. Slower than public-key for bulk data
C. Uses the same secret key for both operations
D. Not used in OSes
Answer: C
Explanation: Symmetric ciphers use one shared key; fast for bulk data.

7) TLS provides:
A. Process scheduling
B. Encrypted and authenticated communication over networks
C. Disk compression
D. Deadlock prevention
Answer: B
Explanation: TLS secures transport connections (e.g., HTTPS).

8) In UNIX permissions, the trio rwx applies to:
A. Owner, group, and others
B. Kernel, user, and admin
C. BIOS, OS, and app
D. Read-only files only
Answer: A
Explanation: Each file has rwx bits for owner, group, and others.

9) A port number identifies:
A. The physical interface only
B. The specific process/service endpoint on a host
C. The MAC address
D. The routing protocol
Answer: B
Explanation: Ports map to services (e.g., 80 HTTP, 22 SSH).

10) Which best mitigates buffer overflow attacks?
A. Removing all I/O
B. Using stack canaries, ASLR, and bounds checking
C. Only using recursion
D. Disabling paging
Answer: B
Explanation: Modern OSes implement mitigations to prevent exploitation.

11) Which command shows current listening ports on Linux?
A. netstat -tulpn or ss -tulpn
B. ls -la
C. ps -ef
D. df -h
Answer: A
Explanation: netstat/ss reveal TCP/UDP sockets and listening services.

12) Firewall rules typically filter by:
A. File names
B. IP addresses, ports, and protocol
C. Usernames only
D. BIOS version
Answer: B
Explanation: Packet filters evaluate header fields to allow/deny traffic.

13) SSH default port is:
A. 21
B. 22
C. 80
D. 53
Answer: B
Explanation: SSH listens on port 22 by default.

14) TLS ensures:
A. Only availability
B. Confidentiality and integrity of data in transit
C. Disk encryption only
D. CPU scheduling
Answer: B
Explanation: TLS protects network communications via encryption and MACs.

15) The principle of least privilege means:
A. Give all users admin rights
B. Assign minimal rights required for tasks
C. Disable authentication
D. Allow root login over SSH
Answer: B
Explanation: Least privilege reduces attack surface and impact.

16) SELinux/AppArmor provide:
A. Mandatory access control to confine processes
B. Password complexity rules
C. Disk cleanup
D. Time synchronization
Answer: A
Explanation: MAC frameworks enforce fine-grained policies on processes.

17) `iptables`/`nftables` manage:
A. User accounts
B. Kernel packet filtering rules
C. File backups
D. Log rotation
Answer: B
Explanation: They configure netfilter for firewalling/NAT.

18) Ports 80/443 are used by:
A. FTP
B. HTTP/HTTPS
C. DNS
D. SMTP
Answer: B
Explanation: Web services use 80 (HTTP) and 443 (HTTPS).

19) A VPN provides:
A. Public broadcast only
B. Encrypted tunnel over untrusted networks
C. Faster disk I/O
D. Process scheduling
Answer: B
Explanation: VPN secures remote connectivity via encrypted channels.

20) Two-factor authentication combines:
A. Two passwords
B. Two different factors (e.g., something you know + something you have)
C. Two usernames
D. Two kernels
Answer: B
Explanation: 2FA strengthens authentication by mixing different factor types.
