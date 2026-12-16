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
- (Write 2 or 3 lines in your own words about what surprised you or what you will remember.)

## Related notes
- [What Is Networking?](../notes/01-what-is-networking.md)
