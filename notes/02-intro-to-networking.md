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

