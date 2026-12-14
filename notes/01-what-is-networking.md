# What is Networking?
## What it is
Networking is process of connecting two or more computing devices, such as computers, smartphones, servers and printers, so they can communicate, exchange data and share resources using predefined rules called network protocols.

# What is Internet?
## What it is
The internet is global network of interconnected computer networks that communicate with each other using standard protocols.

## Remember: Every internet connection involves networking, but not every network is connected to the internet.

## Identifying devices on a network
Devices need to identify each other to communicate. They do this with two identifiers:

| Identifier | Analogy | Can it change? |
|---|---|---|
| IP address | A name | Yes, it can be reassigned |
| MAC address | A fingerprint or serial number | Fixed at the factory, but can be faked (spoofed) |

### IP address
- Identifies a device on a network for a period of time.
- IPv4 is written as four numbers separated by dots (for example 192.168.1.77). Each number is called an octet.
- Two devices on the same network cannot use the same IP address at the same time.
- **Private IP:** identifies a device inside a local network (for example at home or in an office). Devices on the same network use these to talk to each other.
- **Public IP:** identifies a network on the Internet. It is given by the Internet Service Provider (ISP), and all devices behind one router share the same public IP when they go online.
- IPv4 has about 4.3 billion possible addresses (2^32), which is no longer enough for the number of devices. IPv6 solves this with a far larger space (2^128) and is more efficient.

### MAC address
- A unique address built into a device's network interface at the factory.
- It has 12 hexadecimal characters, usually shown in pairs separated by colons (for example a4:c3:f0:85:ac:2d).
- The first half identifies the manufacturer, and the second half is unique to the device.
- **MAC spoofing:** a device can pretend to have another device's MAC address. If a network trusts devices only by MAC address (for example, a firewall rule allowing the administrator's MAC), an attacker who copies that address could bypass it.
- Public Wi-Fi in cafés and hotels often uses MAC addresses to track which devices have paid for access.

## Why it matters for a SOC analyst
- Logs usually show IP and MAC addresses, so I need to know which is private and which is public to understand where traffic came from.
- Because many devices share one public IP, the public IP alone does not tell me which internal device sent the traffic. I need internal logs for that.
- If an IP or MAC is suspicious, it may be spoofed, so one identifier alone should not be fully trusted.

