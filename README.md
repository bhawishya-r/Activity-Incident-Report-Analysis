# Incident Report Analysis: ICMP Flood DoS Attack

## Overview
An incident response exercise analyzing a Denial-of-Service (DoS) attack against a multimedia company's internal network. An excessive volume of ICMP packets disrupted network services for approximately two hours.

## Incident Summary
The investigation identified an unconfigured firewall that allowed malicious ICMP traffic into the network, overwhelming network resources and preventing employees from accessing internal services.

## Key Recommendations
- Configure and regularly review firewall rules.
- Apply appropriate ICMP traffic filtering and rate limiting.
- Use network monitoring and intrusion detection tools such as Suricata.
- Establish a structured incident response and recovery plan.
- Preserve network logs for forensic investigation and post-incident review.

## Incident Response Lifecycle
The report follows five core stages:
- **Identify:** Investigate the incident and its underlying vulnerabilities.
- **Protect:** Strengthen firewall configurations and network controls.
- **Detect:** Monitor traffic for suspicious activity.
- **Respond:** Contain the attack and preserve evidence.
- **Recover:** Restore services, verify system integrity, and improve response procedures.

## Skills Practiced
- DoS attack analysis
- Network hardening
- Firewall security
- Intrusion detection and prevention
- Incident response and recovery planning

## Disclaimer
This report is based on a simulated cybersecurity scenario for educational purposes.
