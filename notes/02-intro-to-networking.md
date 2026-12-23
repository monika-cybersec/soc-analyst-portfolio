# The OSI model
## What it is
- The OSI model is a standard reference model that explains how data moves between devices, split into 7 layers.
- Each layer has one job and works with the layers above and below it.

| Layer | Name | What it does | Data unit | Examples |
|---|---|---|---|---|
| 7 | Application | Provides network services to applications | Data | HTTP, DNS, SMTP |
| 6 | Presentation | Translates data into a standard format; also handles encryption and compression | Data | TLS, data formats |
| 5 | Session | Sets up, manages and ends sessions between devices, keeping each one separate | Data | Session management |
| 4 | Transport | Moves data between devices using TCP (reliable) or UDP (faster, no delivery guarantee); uses ports to reach the right application | Segments | TCP, UDP |
| 3 | Network | Handles IP addressing and routing between networks | Packets | IP, routers |
| 2 | Data link | Delivers data between devices on the same network using MAC addresses; detects errors | Frames | MAC addresses, switches |
| 1 | Physical | Sends raw bits as electrical, light or radio signals over cables or wireless | Bits | Cables, Wi-Fi |

**Memory tip:** Please Do Not Throw Sausage Pizza Away (Physical → Application).

## Why it matters for a SOC analyst
- Each OSI layer has a specific function, and alerts and logs usually show details from one layer. For example, if an alert shows a port, I know it relates to Layer 4. Knowing the layer tells me what to check next.
- Every layer can be attacked, and each layer has different attacks. For example, MAC spoofing is Layer 2, DDoS attacks can happen at Layers 3, 4 and 7, and web attacks like SQL injection are Layer 7.
- Firewalls and security tools work at different layers, so the logs they produce show different details. A firewall that works at the IP and port level will show addresses and ports, while one that works at the application level can show the application or website. Knowing this helps me understand what a log can and cannot tell me.
- For example, if an alert shows many connection attempts to different ports from one IP address, I know it is Layer 4, so I check the ports and the source IP first, because it may be a port scan.

## Encapsulation
- As data moves down the OSI layers on the sending device, each layer adds its own information (a header) to the front of the data. This is called encapsulation.
- At the receiving device the process runs in reverse, and each layer removes its header as the data moves up. This is called de-encapsulation.
- The data link layer also adds a trailer at the end, which is used to check for errors.
- Encapsulation helps delivery. It does not encrypt the data.

| Layer | Data unit | What it adds |
|---|---|---|
| 7, 6, 5 | Data | The application data itself |
| 4 Transport | Segment (TCP) or datagram (UDP) | Port numbers |
| 3 Network | Packet | IP addresses |
| 2 Data link | Frame | MAC addresses, plus a trailer for error checking |
| 1 Physical | Bits | Converted into signals and sent |

## Why it matters for a SOC analyst
- In a packet capture such as Wireshark, I can see each layer's header (MAC addresses, IP addresses, ports), so I can tell where the traffic came from and where it was going.

## The TCP/IP model
- The TCP/IP model is the practical four-layer model used on the Internet. It is named after two of its main protocols.
- **TCP (Transmission Control Protocol):** delivers data reliably between two devices. It checks that data arrives, in order, and resends anything that is lost.
- **IP (Internet Protocol):** handles addressing and routing, meaning where each packet goes and how it gets there.
- The OSI model is mainly used as a reference for understanding and troubleshooting, while TCP/IP describes how data is actually sent.

| TCP/IP layer | OSI layers it covers | Examples |
|---|---|---|
| Application | 7, 6, 5 | HTTP, DNS, SMTP |
| Transport | 4 | TCP, UDP |
| Internet | 3 | IP, ICMP |
| Network interface | 2, 1 | Ethernet, Wi-Fi, MAC addresses |

### TCP and the three-way handshake
- TCP is connection-oriented, which means a connection must be set up before any data is sent. The setup is the three-way handshake:
  1. **SYN:** my computer sends a request to the server to start a connection.
  2. **SYN-ACK:** the server replies, accepting the request. This one packet carries both the SYN and ACK flags.
  3. **ACK:** my computer confirms, the connection is established, and data transfer begins.
- UDP is connectionless. It sends data without a handshake, which is faster but gives no delivery guarantee.

## Why it matters for a SOC analyst
The handshake shows up in logs and packet captures. Many SYN packets with no final ACK can mean a SYN flood or a port scan, so I can recognise these patterns by knowing what a normal handshake looks like.

## Ping
- Ping checks whether my computer can reach another device or website, and how long the round trip takes.
- Ping works using the ICMP (Internet Control Message Protocol). It sends an ICMP echo request to the target and waits for an ICMP echo reply. (See [What Is Networking?](01-what-is-networking.md) for the basics.)
- Syntax: `ping <IP address or website name>`
- If I ping a website name, the output also shows the IP address the name resolves to.
- It does not show my own computer's IP address. For that, I use `ipconfig` on Windows or `ip a` on Linux.
- A missing reply does not always mean the device is down, because some firewalls and servers block ICMP.

## Why it matters for a SOC analyst
Ping is a quick first check of whether a host is reachable. Unusual ICMP traffic, such as one device pinging many addresses, can be a sign of network scanning, and a blocked ping shows that a firewall rule may be in place.

## Traceroute
- Traceroute maps the path my request takes from my computer to a destination, showing each router (hop) along the way.
- Syntax: `traceroute <destination>` on Linux and Mac, and `tracert <destination>` on Windows.
- How it works: every packet has a TTL (Time To Live) value, and each router reduces it by 1. Traceroute sends packets with TTL 1, then 2, then 3 and so on. When the TTL reaches 0, that router drops the packet and replies with an ICMP "Time Exceeded" message, which reveals the router.
- Each router reduces the TTL by 1. When it reaches 0, the router drops the packet and replies, which is how traceroute finds each hop.
- Windows `tracert` uses ICMP echo requests, while Linux and Mac `traceroute` uses UDP by default.
- A line of `* * *` means no reply was received for that hop, often because a firewall is blocking it, so it does not always mean something is broken.

## Why it matters for a SOC analyst
Traceroute shows the route traffic takes, so I can see where a connection slows down or stops. It also helps me understand which networks a suspicious connection passes through.

## WHOIS
- WHOIS is a tool that looks up the registration details of a domain, such as who registered it and when.
- IP addresses are hard to remember, so we use domain names instead, and DNS translates a domain name into an IP address.
- Domains are leased from a company called a domain registrar for a set length of time, and can be renewed.
- Syntax: `whois <domain>`
- Typical details shown: the registrar, the creation date, the expiry date, the name servers, and sometimes the owner's details.
- Many owners use privacy protection, so some details may be hidden or redacted.

## Why it matters for a SOC analyst
WHOIS helps me check a domain that appears in an alert. A domain registered only a few days ago is more suspicious, because attackers often register new domains for phishing and malware. I can also see the registrar and the name servers, which can help link suspicious domains together. One result is not proof on its own, since new domains can also be legitimate.

## DNS and Dig
- DNS translates a domain name into an IP address, so I do not have to remember IP addresses.
- **How a DNS lookup works:**
  1. My computer checks locally first: its DNS cache and the hosts file (which maps domain names to IP addresses).
  2. If it finds nothing, it asks the recursive DNS server (the resolver, often run by my ISP). This server keeps a cache of results for popular domains.
  3. If the resolver does not have the answer, it asks a root server, which points it to the right Top-Level Domain (TLD) server, for example the one for .com.
  4. The TLD server points to the authoritative DNS server for that domain.
  5. The authoritative server holds the domain's DNS records and returns the answer, including the IP address.
- **Dig** (Domain Information Groper) is a tool that lets me query DNS myself and see the answer. It does not perform the lookup process itself.
- Syntax: `dig <domain>` or `dig <domain> <record type>`, for example `dig tryhackme.com MX`
- Dig is built into Linux and Mac. Windows uses `nslookup` instead.

| Record type | What it shows |
|---|---|
| A | The IPv4 address of the domain |
| AAAA | The IPv6 address of the domain |
| MX | The mail servers for the domain |
| NS | The name servers for the domain |
| TXT | Text information, often used for email security |
| CNAME | An alias that points to another domain name |

## Why it matters for a SOC analyst
Attackers use DNS a lot, so I need to be able to check a domain from an alert. With dig I can see which IP a suspicious domain points to, and whether it shares an IP or name servers with other suspicious domains. I can also check that a domain's mail and TXT records look normal when investigating a phishing email.

