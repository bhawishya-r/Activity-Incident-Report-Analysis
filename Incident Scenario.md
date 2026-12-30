## Incident Scenario: ICMP Flood Denial-of-Service Attack

A multimedia company providing web design, graphic design, and social media marketing services to small businesses experienced a Denial-of-Service (DoS) attack that disrupted its internal network for approximately two hours.

A DoS attack attempts to make systems or network services unavailable to legitimate users by overwhelming their resources with excessive traffic or requests. In this incident, the attacker flooded the company's network with ICMP echo requests, commonly known as ping packets, consuming network resources and disrupting normal communications.

Employees were unable to access internal network resources, affecting routine business operations. The incident response team mitigated the disruption by blocking incoming ICMP traffic and temporarily taking non-critical network services offline while restoring critical services.

A subsequent investigation identified an unconfigured firewall as a major security vulnerability that allowed the malicious traffic to enter the network. The incident highlighted the need for properly configured firewall rules, network traffic monitoring, and a documented incident response plan to reduce the risk of similar attacks in the future.
