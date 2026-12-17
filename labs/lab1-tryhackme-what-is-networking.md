# TryHackMe: What Is Networking? (MAC Address Spoofing Lab)

**Platform:** TryHackMe (free room)
**Topic:** Networking basics, device identification
**Date:** (add the date you did it)

## Objective
To understand how devices are identified on a network and how a weak security design that trusts MAC addresses can be bypassed.

## Tools used
- TryHackMe interactive lab (a simulated hotel Wi-Fi network in the browser)

## Scenario
The lab simulates a hotel Wi-Fi network where users must pay for access. The router allows traffic only from devices that have paid, and it identifies them by their MAC address.

## Steps
1. Deployed the interactive lab and observed the network.
2. Noticed that Alice's traffic reached the website because she had paid, while Bob's traffic was dropped by the router.
3. Changed Bob's MAC address to match Alice's.
4. Checked whether Bob's traffic was now allowed through.

### Findings
1. Before the change, Bob's packets were dropped by the router (blue packets went to the bin), because he had not paid.
2. I then set Bob's MAC address to the same value as Alice's MAC address and clicked **Request Site**.
3. This time, Bob's packets passed through the router and reached the TryHackMe website.
4. This shows the router only checked the MAC address, so it treated Bob as the paying guest. (Rewrite this line in your own words.)

**Screenshot 1: Bob's packets dropped (MAC address unchanged)**

<img width="958" height="906" alt="LAB1-2" src="https://github.com/user-attachments/assets/6c337aef-0fb6-4daa-8c80-50a34cc410c4" />

**Screenshot 2: Bob's packets reach the website (MAC address changed to Alice's)**

<img width="958" height="922" alt="LAB1-1" src="https://github.com/user-attachments/assets/833bddc2-ca13-42ad-96fd-ca6e2152428e" />

## Why this matters for a SOC analyst
- Any control that trusts a MAC address alone can be bypassed, because MAC addresses can be spoofed.
- If the same MAC address appears from two places, or a device suddenly appears with a trusted address, that could indicate spoofing.
- Stronger controls combine several checks, such as authentication, not just one identifier.

## Defences and ideas
- Use proper authentication (for example login credentials or certificates) instead of relying only on MAC addresses.
- Monitor logs for duplicate or unexpected MAC addresses.
- Segment networks so that trusting one device does not give wide access.

## Lessons learned
1. A MAC address is a hardware-level address used to identify a network interface at layer 2 within a local network.
2. From the lab outcomes, it is clear that we should not rely solely on MAC addresses as proof of device identity because MAC addresses can be spoofed.
3. Organizations should implement stronger authentication mechanisms and additional network security controls rather than depending only on MAC address filtering.
4. This lab helped me understand how MAC address spoofing works and how attackers can impersonate legitimate network devices by configuring their devices to use another device's MAC address.

## Related notes
- [What Is Networking?](../notes/01-what-is-networking.md)
