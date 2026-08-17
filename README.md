Portfolio Assessment
Title:
A Comparative Study of IDS and IPS Technologies
Introduction:
As part of my portfolio, I have selected and studied two important network security technologies, namely IDS (Intrusion Detection System) and IPS (Intrusion Prevention System).
From my study, I have understood that IDS mainly focuses on detecting and alerting activities, whereas IPS focuses on detecting and preventing cyberattacks. This portfolio compares their deployment scenarios, advantages, and limitations.
Objectives:
• To learn the concepts of IDS and IPS.
• To study the working mechanism of IDS and IPS.
• To compare the deployment scenarios of IDS and IPS.
• To identify the advantages and limitations of IDS and IPS.
• To understand the role of IDS and IPS in network security.
Proposed Deployment:
                 INTERNET
                     |
                +---------+
                | Firewall|
                +----+----+
                     |
              +------+------+ 
              |             |
            IDS            IPS
       (Detection)     (Prevention)
              |             |
              +------+------+ 
                     |
              Enterprise Network
                     |
        +------------+------------+
        |            |            |
      Users        Servers       IoT
        |            |            |
        +------------+------------+
                     |
                Monitoring
Main Security Technologies:
Intrusion Detection System (IDS):
IDS monitors network traffic and identifies suspicious or unauthorized activities within the network. When a possible threat is detected, it generates an alert for the administrator.
Intrusion Prevention System (IPS):
IPS monitors network traffic and blocks or prevents detected malicious activities automatically. It is normally deployed inline with the network traffic.
Network-Based IDS (NIDS):
NIDS monitors traffic in a network to detect suspicious patterns or attacks.
Host-Based IDS (HIDS):
HIDS monitors activities on an individual computer or server, such as login attempts and changes in important files.
Network-Based IPS (NIPS):
NIPS monitors network traffic and blocks malicious packets or connections from reaching the targeted system.
Host-Based IPS (HIPS):
HIPS protects individual computers or servers by detecting and blocking suspicious activities.
Deployment Scenarios:
IDS Deployment:
IDS can be deployed in an organization that requires continuous monitoring of its network.
Example:
Internet → Firewall → Network → IDS → Servers
The IDS monitors network traffic and generates an alert whenever suspicious activity is detected.
IPS Deployment:
IPS is usually deployed inline so that network traffic passes through it.
Example:
Internet → Firewall → IPS → Network → Servers
Whenever malicious traffic is detected, the IPS blocks it from reaching the protected system.
Advantages:
IDS:
• Detects suspicious activities in a network.
• Generates alerts for the administrator.
• Useful for network monitoring.
• Normally does not interfere with regular traffic.
IPS:
• Detects and blocks threats in real time.
• Automatically blocks malicious traffic.
• Provides active network protection.
• Reduces the need for immediate administrator intervention.
Limitations:
IDS:
• Mainly detects threats but does not normally block them.
• Requires administrator intervention.
• Can generate false alerts.
• Needs continuous monitoring.
IPS:
• Misconfiguration can block legitimate traffic.
• Can generate false positives.
• Requires regular updates and maintenance.
• May cause some network performance overhead.
Comparison:
Feature	IDS	IPS
Main Function	Detects threats	Detects and blocks threats
Response	Alerts the administrator	Blocks the threat
Traffic Blocking	Normally No	Yes
Deployment	Usually passive	Usually inline
Human Intervention	More required	Less required
Main Purpose	Monitoring	Active Protection
Practical Example:
While studying IDS and IPS, I considered a scenario where an attacker sends malicious traffic to a company server.
Using IDS:
Attacker → Malicious Traffic → IDS → Alert → Administrator
IDS detects the suspicious activity and generates an alert for the administrator.
Using IPS:
Attacker → Malicious Traffic → IPS → Traffic Blocked
IPS detects the threat and blocks the malicious traffic automatically.
This example helped me understand that IDS acts like a security alarm, whereas IPS acts like a security guard that can stop the threat.
Findings:
From my comparison study, I found that IDS is best suited for monitoring, detection, and investigation, whereas IPS is best suited for preventing threats in real time.
I also learned that IDS and IPS can work together with firewalls and other security technologies to provide better network protection.
Conclusion:
From this portfolio, I learned the main difference between IDS and IPS. IDS detects and alerts the administrator, whereas IPS detects and prevents the threat. The choice between IDS and IPS depends on the security requirements of an organization.
Using IDS for monitoring and IPS for active prevention can help organizations improve their overall network security.
References:
1.	William Stallings – Network Security Essentials
2.	Behrouz A. Forouzan – Cryptography and Network Security
3.	Cisco Networking and Security Resources
4.	NIST – Cybersecurity Resources

