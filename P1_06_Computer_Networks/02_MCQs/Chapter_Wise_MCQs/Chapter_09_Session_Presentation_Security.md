# Computer Networks – Chapter 09: Session, Presentation & Security (MCQs)

**Q1.** Session layer provides:
A. Routing  
B. Dialog control and synchronization  
C. Encryption only  
D. File storage

Correct Answer: B  
Explanation: Session establishes, manages, terminates sessions and sync points.

**Q2.** Presentation layer mainly handles:
A. Path selection  
B. Syntax translation, compression, and encryption  
C. Port assignment  
D. VLANs

Correct Answer: B  
Explanation: Presentation ensures data representation compatibility.

**Q3.** TLS operates between:
A. Network and Data Link layers  
B. Application and Transport layers  
C. Physical and Data Link  
D. Transport and Network layers

Correct Answer: B  
Explanation: TLS secures application data carried over transport (TCP).

**Q4.** Hash functions like SHA provide:
A. Confidentiality  
B. Integrity (change detection)  
C. Routing  
D. Flow control

Correct Answer: B  
Explanation: Hashes detect tampering; not encryption.

**Q5.** Symmetric encryption uses:
A. Public/private key pair  
B. Same secret key for encrypt/decrypt  
C. No keys  
D. Only passwords

Correct Answer: B  
Explanation: Shared key ciphers such as AES are symmetric.

**Q6.** IPSec secures:
A. The application layer only  
B. The IP layer with AH/ESP  
C. The link layer  
D. DNS only

Correct Answer: B  
Explanation: IPSec authenticates and encrypts at the network layer.

**Q7.** Digital certificates bind:
A. MAC addresses to VLANs  
B. Public keys to identities  
C. IPs to ports  
D. DNS to DHCP

Correct Answer: B  
Explanation: Certificates (X.509) associate public keys with entities.

**Q8.** Mutual authentication means:
A. Only client is authenticated  
B. Both client and server authenticate each other  
C. Only server is authenticated  
D. No one is authenticated

Correct Answer: B  
Explanation: Strong security often requires both ends to verify identity.

**Q9.** Perfect Forward Secrecy (PFS) ensures:
A. Faster encryption  
B. Compromise of long-term keys doesn’t reveal past session keys  
C. No hashing is needed  
D. Only integrity

Correct Answer: B  
Explanation: PFS uses ephemeral key exchanges (e.g., DHE/ECDHE).

**Q10.** SSL vs TLS:
A. TLS is the successor to SSL with improvements  
B. SSL is newer  
C. They are unrelated  
D. TLS removes certificates entirely

Correct Answer: A  
Explanation: TLS evolved from SSL and is the current standard.

**Q11.** TLS record layer provides:
A. Routing  
B. Fragmentation, compression, MAC/encrypt  
C. DHCP  
D. ARP

Correct Answer: B  
Explanation: Record layer frames application data securely.

**Q12.** In TLS, server authentication commonly uses:
A. PSK only  
B. X.509 certificate signed by CA  
C. Self-signed only  
D. DNSSEC

Correct Answer: B  
Explanation: Public CAs validate ownership and sign certs.

**Q13.** AEAD ciphers (e.g., AES-GCM) provide:
A. Encryption only  
B. Authenticated encryption  
C. MAC only  
D. Key exchange

Correct Answer: B  
Explanation: AEAD integrates confidentiality and integrity.

**Q14.** IPSec ESP in transport mode secures:
A. Entire IP header and payload  
B. L4 payload only (leaving IP header visible)  
C. Only MAC addresses  
D. Only port numbers

Correct Answer: B  
Explanation: Transport mode encrypts upper layers; tunnel mode encrypts whole packet.

**Q15.** Certificate revocation is checked via:
A. RIP  
B. OCSP/CRL  
C. ARP  
D. DHCP

Correct Answer: B  
Explanation: OCSP queries and CRLs list revoked certificates.

**Q16.** Forward secrecy in TLS typically uses:
A. RSA key transport only  
B. (EC)DHE ephemeral key exchange  
C. Static Diffie-Hellman only  
D. DES

Correct Answer: B  
Explanation: Ephemeral keys ensure past traffic stays safe if long-term keys leak.

**Q17.** PEM files commonly contain:
A. Binary-only DER  
B. Base64-encoded DER with header/footer lines  
C. Only private keys  
D. Only public keys

Correct Answer: B  
Explanation: PEM wraps DER in ASCII armor.

**Q18.** TLS 1.3 removed:
A. All ciphers  
B. Certain legacy ciphers and the RSA key exchange  
C. AEAD  
D. PSK

Correct Answer: B  
Explanation: TLS 1.3 simplifies suite and improves security.

**Q19.** S/MIME secures:
A. Web sessions  
B. Email contents and signatures  
C. DNS lookups  
D. BGP sessions

Correct Answer: B  
Explanation: S/MIME encrypts/signs email using certificates.

**Q20.** Base64 is used to:
A. Encrypt data  
B. Encode binary for text transport  
C. Hash data  
D. Compress data

Correct Answer: B  
Explanation: Base64 is an encoding, not security.
