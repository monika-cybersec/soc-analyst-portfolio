# What Is Networking?

## What it is
Networking is connecting two or more devices (computers, phones, servers, cameras) so they can communicate and share data and resources.

**Analogy:** a friendship circle, where people connect through shared interests and pass information to each other. In a computer network, devices connect through shared rules (protocols) and pass data to each other.

## Key points
- A network is a group of things connected so they can share something. Everyday examples are public transport, the electricity grid and the postal system.
- In computing, a network can be as small as 2 devices or as large as billions.
- Devices on a network include laptops, phones, security cameras, traffic lights and smart farming equipment.
- Networks run much of daily life, so understanding them is essential in cybersecurity.

## The Internet
- The Internet is one giant network made up of many smaller networks joined together.
- **Private network:** a small network, such as a home or office network.
- **Public network:** the network that connects those private networks to each other. This is what we call the Internet.
- **Analogy:** if Alice speaks the languages of two groups of friends, she can pass messages between them and join the groups into one bigger network. On the Internet, devices that connect different networks do the same job.
- **History:**
  - The first early network was ARPANET, in the late 1960s, funded by the US Department of Defense.
  - The World Wide Web (WWW) was created by Tim Berners-Lee in 1989. It made the Internet widely useful for storing and sharing information.
- The Internet and the World Wide Web are not the same thing. The Internet is the global network of networks, and the Web is a service that runs on top of it.
- Devices identify themselves on a network with labels (IP and MAC addresses), covered in the next section.

## Identifying devices on a network
Devices need to identify each other to communicate. They use two identifiers:

| Identifier | Analogy | Can it change? |
|---|---|---|
| IP address | Home address (where to find the device on a network) | Yes, it can be reassigned |
| MAC address | Serial number or fingerprint | Fixed at the factory, but can be faked (spoofed) |

A device also has a hostname (its name), which is separate from both.

### IP address
- Identifies a device on a network for a period of time.
- IPv4 is written as four numbers separated by dots (for example 192.168.1.77). Each number is called an octet.
- Two devices on the same network cannot use the same IP address at the same time.
- **Private IP:** identifies a device inside a local network, such as at home or in an office. Devices on the same network use these to talk to each other.
- **Public IP:** identifies a network on the Internet. It is given by the Internet Service Provider (ISP), and all devices behind one router share the same public IP when they go online.
- IPv4 has about 4.3 billion possible addresses (2^32), which is no longer enough. IPv6 solves this with a far larger space (2^128) and is more efficient.

### MAC address
- A unique address built into a device's network interface at the factory.
- It has 12 hexadecimal characters, usually shown in pairs separated by colons (for example a4:c3:f0:85:ac:2d).
- The first half identifies the manufacturer, and the second half is unique to the device.
- **MAC spoofing:** a device can pretend to have another device's MAC address. If a network trusts devices only by MAC address (for example, a firewall rule allowing the administrator's MAC), an attacker who copies that address could bypass it.
- Public Wi-Fi in cafés and hotels often uses MAC addresses to track which devices have paid for access.

## Ping (ICMP)
- Ping is a basic tool for checking whether a connection between two devices exists and how reliable it is.
- It uses ICMP (Internet Control Message Protocol). Ping sends an ICMP **echo request**, and the target replies with an **echo reply**.
- It measures how long the round trip takes, which shows the speed (latency) of the connection.
- It works against devices on a local network and against websites, and it is built into Windows and Linux.
- Syntax: `ping <IP address or website name>`
- The output shows packets sent and received and the average response time in milliseconds. If packets are sent but not received, the connection may be broken or the device may be blocking ping.

## Why it matters for a SOC analyst
- Almost every attack, such as phishing, malware communication and data theft, travels over a network. I need to know what normal communication looks like to spot what is not.
- Traffic moving between a private network and the Internet crosses a boundary, which is where firewalls and monitoring sit. Much of a SOC analyst's work is watching that boundary.
- Logs usually show IP and MAC addresses, so I need to know which is private and which is public to understand where traffic came from.
- Many devices share one public IP, so the public IP alone does not tell me which internal device sent the traffic. I need internal logs for that.
- An IP or MAC address may be spoofed, so one identifier alone should not be fully trusted.
- ICMP traffic is common, but unusual patterns can matter. Attackers may use ping to find which devices are alive on a network, so a device pinging many addresses in a short time is worth investigating.

## How it appears in alerts or logs
- Firewall, DNS and proxy logs record which devices communicated, when, and over which ports.
- Firewall and network logs record ICMP traffic, so I can see which device sent pings and where.
- Duplicate or unexpected MAC addresses on a network can point to spoofing.

## Related labs
- labs/lab1-tryhackme-what-is-networking.md

## Sources
- TryHackMe: What Is Networking? https://tryhackme.com/room/whatisnetworking

*Last updated: (add today's date)*
