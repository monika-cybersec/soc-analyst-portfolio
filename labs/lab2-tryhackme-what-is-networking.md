# Lab Report – Ping

### 1. Objective
To use the Ping command to check whether a target device is reachable over an IP network and measure its response time.

### 2. Tool Used
TryHackMe Interactive Lab.

### 3. Scenario
The lab simulated pinging a device with the IP address `8.8.8.8` to check whether the target was reachable. The output displayed the number of packets sent, packets received, packet loss and response time.

### 4. Procedure
1. Deployed the TryHackMe interactive lab.
2. Entered the target IP address `8.8.8.8` in the IP address field.
3. Clicked the **Send Ping Request** button to initiate the ping.
4. Observed the generated output, which displayed the number of packets sent, packets received and response time.
5. Analysed the output to determine whether the target responded to the ICMP Echo Requests.

### 5. Findings
- Ping uses ICMP (Internet Control Message Protocol) Echo Request and Echo Reply messages to check whether a target device is reachable.
- Echo Request messages are sent from the source device, and the target responds with Echo Reply messages when it is configured to respond.
- Ping displays information such as packets transmitted, packets received, packet loss and round-trip time (RTT).
- A successful ping indicates that the target responded to ICMP requests at the time of testing. However, it does not guarantee that all services on the target device are working.

Screenshot: proof that Ping worked successfully:

<img width="989" height="532" alt="LAB1-3" src="https://github.com/user-attachments/assets/a64ca247-c285-4f02-b592-3ece0c125b42" />


### 6. Why This Matters for a SOC Analyst
- Ping is a quick troubleshooting method for checking network reachability.
- SOC analysts can monitor ICMP traffic to identify unusual network activity.
- A device sending ping requests to multiple IP addresses within a short period may indicate network discovery or scanning activity.
- Such activity should be investigated to determine whether it is legitimate administration or potentially suspicious behaviour.

### 7. Defences and Security Measures
1. Configure firewalls to allow or restrict ICMP traffic based on organisational security requirements.
2. Monitor unusual ICMP activity, such as one device sending ping requests to multiple IP addresses in a short period.
3. Use network monitoring tools to identify suspicious traffic patterns and possible network scanning.
4. Apply ICMP rate limiting where appropriate to control excessive ICMP traffic.

### 8. Lessons Learned
1. Ping is a network troubleshooting tool used to check whether a target device is reachable over an IP network.
2. Ping uses ICMP Echo Request and Echo Reply messages to check reachability and measure the round-trip time between devices.
3. Ping results help identify packet loss and delays, which can indicate potential network connectivity or performance issues.
4. From a SOC perspective, unusual ICMP activity, such as a device pinging multiple IP addresses within a short period, may indicate network scanning and should be investigated.

### 9. Conclusion
This lab helped me understand how the Ping command works, how ICMP messages are used to test network reachability, and how to interpret ping output. I also learned how unusual ICMP traffic can help SOC analysts identify potentially suspicious network activities.
