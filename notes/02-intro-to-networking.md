# The OSI model
## What it is:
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
1. Each OSI layer has a specific function, and alerts and logs usually show details from one layer. For example, if an alert shows a port, I know it relates to Layer 4. Knowing the layer tells me what to check next.
2. Every layer can be attacked, and each layer has different attacks. For example, MAC spoofing is Layer 2, DDoS attacks can happen at Layers 3, 4 and 7, and web attacks like SQL injection are Layer 7.
3. Firewalls and security tools work at different layers, so the logs they produce show different details. A firewall that works at the IP and port level will show addresses and ports, while one that works at the application level can show the application or website. Knowing this helps me understand what a log can and cannot tell me.
4. For example, if an alert shows many connection attempts to different ports from one IP address, I know it is Layer 4, so I check the ports and the source IP first, because it may be a port scan.

