## The OSI model
### What it is:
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
