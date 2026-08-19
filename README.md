CO4_AT2
PORTFOLIO ASSESSMENT
TITLE: A COMPARATIVE STUDY OF IDS AND IPS TECHNOLOGIES

PROJECT OVERVIEW:
INTRODUCTION:
Modern computer networks are widely used in organizations, educational institutions, banks, hospitals, industries, and government offices. These networks contain important information and provide access to servers, applications, databases, and other resources.
As the use of computer networks increases, the possibility of cyber attacks also increases. Attackers may try to gain unauthorized access, steal information, install malware, scan networks, or interrupt network services. Therefore, monitoring network activity and identifying suspicious behaviour has become an important part of network security.
Two important technologies used for monitoring and protecting networks are IDS and IPS. IDS stands for Intrusion Detection System, while IPS stands for Intrusion Prevention System.
An IDS mainly monitors network traffic, detects suspicious activities, and generates alerts. An IPS also monitors network traffic but can take preventive action by blocking or dropping malicious traffic.
The basic difference can be understood as:
IDS → Detect and Alert
IPS → Detect and Prevent
PROJECT GOAL:
The main goal of this study is to understand the working of Intrusion Detection System and Intrusion Prevention System and to compare their roles in protecting computer networks.
The study focuses on how IDS detects suspicious activities, how IPS prevents malicious traffic, the different detection methods used by both technologies, and their advantages, limitations, and applications.

PROBLEM STATEMENT:
Modern networks are exposed to different types of cyber threats. Attackers may attempt to access systems without permission, scan open ports, send malicious packets, perform brute-force attacks, or use malware to compromise devices.
Some common network security threats include:
• Unauthorized access
• Malware attacks
• Port scanning
• Brute-force attacks
• Denial-of-Service attacks
• Suspicious network traffic
• Network reconnaissance
• Malicious connections
A firewall can control network traffic based on predefined rules, but it may not always identify every suspicious activity. For example, an attacker may use an allowed connection to perform malicious activities.
Therefore, organizations require security systems that continuously monitor network traffic and identify possible threats. IDS helps by detecting suspicious activity and generating alerts, while IPS provides an additional level of protection by taking action against detected threats.

OBJECTIVES:
The main objectives of this study are:
• To understand the concept of IDS and IPS.
• To study how IDS detects suspicious network activities.
• To understand how IPS prevents malicious network traffic.
• To study different intrusion detection methods.
• To compare the working of IDS and IPS.
• To understand the advantages and limitations of both technologies.
• To study the applications of IDS and IPS in network security.
• To understand how IDS and IPS can work together.
• To test their response to different network activities.

PROPOSED NETWORK SECURITY ARCHITECTURE:
A simple enterprise network can use a firewall, IDS, and IPS together to provide multiple layers of network security.
The firewall controls traffic according to configured rules. The IPS examines network traffic and can block suspicious or malicious traffic. The IDS monitors network activity and generates alerts for the security administrator.
The proposed architecture is shown below:
INTERNET
↓
FIREWALL
↓
IPS
↓
ENTERPRISE NETWORK
↓
USERS / SERVERS
↓
IDS
↓
ALERT
↓
SECURITY ADMINISTRATOR

In this architecture, the firewall provides the first level of traffic control. The IPS provides active protection by inspecting network traffic and preventing suspicious activities. The IDS provides monitoring and detection by analysing network activity and generating alerts.
Using these technologies together provides multiple levels of protection and improves the overall security of the enterprise network.

IDS – INTRUSION DETECTION SYSTEM:
IDS stands for Intrusion Detection System. It is a security technology used to monitor network traffic or system activities and identify suspicious or malicious behaviour.
The main purpose of IDS is to detect possible security threats. When suspicious activity is detected, the IDS generates an alert and records information about the event.
The security administrator can then analyse the alert and decide what action should be taken.
For example, if an attacker performs port scanning on a server to identify open services, an IDS can identify the unusual scanning behaviour and generate an alert.

WORKING OF IDS:
The working of an IDS can be explained in the following steps:
1.	Network traffic or system activity is monitored.
2.	The collected information is analysed.
3.	The activity is compared with known attack patterns or normal behaviour.
4.	If suspicious activity is detected, an alert is generated.
5.	The event is recorded in the security logs.
6.	The security administrator investigates the alert.
IDS mainly focuses on detection and monitoring. It normally does not directly block the detected traffic.

TYPES OF IDS:
1. NETWORK-BASED IDS:
Network-Based Intrusion Detection System, commonly called NIDS, monitors network traffic passing through different parts of a network.
It can identify suspicious packets, scanning activities, unusual traffic patterns, and possible network attacks.
NIDS is useful for monitoring network segments where many devices communicate with each other.
2. HOST-BASED IDS:
Host-Based Intrusion Detection System, commonly called HIDS, monitors activities on an individual computer or server.
It can monitor login attempts, file changes, system processes, operating system activities, and configuration changes.
HIDS is useful when detailed information about a particular computer or server is required.

IPS – INTRUSION PREVENTION SYSTEM:
IPS stands for Intrusion Prevention System. It is a security technology that monitors network traffic, detects malicious activities, and takes action to prevent detected threats.
Unlike IDS, IPS is generally placed directly in the path of network traffic. This allows it to inspect the traffic before it reaches the destination system.
If the traffic is considered legitimate, the IPS allows it to continue. If the traffic is identified as malicious, the IPS can block or drop it according to the configured security policy.
For example, if an attacker sends malicious traffic towards a server, the IPS can identify the traffic and block it before it reaches the server.
Therefore, IPS provides both detection and prevention.

WORKING OF IPS:
The working of IPS can be explained in the following steps:
1.	Network traffic enters the IPS.
2.	The IPS inspects the packets.
3.	The traffic is analysed using security rules and detection methods.
4.	The system determines whether the traffic is normal or suspicious.
5.	Legitimate traffic is forwarded.
6.	Malicious traffic can be blocked or dropped.
7.	The security event is recorded and an alert may be generated.
Since IPS can take action automatically, it can provide faster protection against known malicious activities.

DETECTION METHODS:
IDS and IPS can use different techniques to identify suspicious activities. Two common methods are signature-based detection and anomaly-based detection.
SIGNATURE-BASED DETECTION:
Signature-based detection identifies threats by comparing network traffic with known attack patterns or signatures.
A signature represents a known characteristic of a particular attack. When network traffic matches a known signature, the system can identify it as suspicious.
For example, if a particular sequence of packets is associated with a known attack, the IDS or IPS can compare incoming traffic with that pattern.
Advantages:
• Effective for known attacks.
• Provides accurate detection for known threats.
• Easier to configure and understand.
Limitation:
Signature-based detection may not identify completely new attacks for which no signature is available.
ANOMALY-BASED DETECTION:
Anomaly-based detection identifies activities that are different from normal network behaviour.
The system observes normal activity and creates a baseline. When network behaviour significantly differs from this normal pattern, it may be considered suspicious.
For example, if a server normally receives a small number of requests but suddenly receives an unusually large number of requests, the activity may be identified as abnormal.
Advantages:
• Can help identify unusual activities.
• Can help detect previously unknown attacks.
• Useful for identifying changes in normal network behaviour.
Limitation:
Anomaly-based detection can sometimes generate false alerts when legitimate activities appear unusual.

IDS AND IPS IN NETWORK SECURITY:
IDS and IPS have different roles in network security, but both can work together to improve protection.
IDS mainly provides visibility and detection. It monitors network activities and informs the security administrator when suspicious behaviour is detected.
IPS provides active protection. It can identify malicious traffic and automatically block it according to security policies.
For example, an IDS may detect a suspicious connection and generate an alert. The administrator can then investigate the event. An IPS may identify the same type of malicious activity and automatically block the connection.
Therefore, IDS is useful when monitoring and investigation are important, while IPS is useful when immediate prevention is required.

COMPARATIVE STUDY:
The main difference between IDS and IPS is the action taken after detecting suspicious activity.
IDS mainly detects and reports suspicious activities. It helps security administrators understand what is happening inside the network.
IPS detects suspicious activities and can take preventive action. It can block malicious packets, reject connections, or restrict suspicious traffic.
IDS is therefore mainly a detection and monitoring technology, whereas IPS is a detection and prevention technology.
Another important difference is their position in the network. IDS can monitor traffic without being directly involved in forwarding it. IPS is generally placed inline so that it can inspect and control the traffic before forwarding it.
Both technologies are important because detection alone may not stop an attack, while automatic prevention without proper monitoring may result in incorrect blocking. Using both technologies together can provide better visibility and protection.

ADVANTAGES OF IDS:
IDS provides several benefits to network security.
• It helps identify suspicious network behaviour.
• It provides alerts about possible attacks.
• It improves network visibility.
• It supports security incident investigation.
• It can identify known attack patterns.
• It helps administrators understand network activity.
• It can monitor important network segments.

LIMITATIONS OF IDS:
IDS also has certain limitations.
• It mainly detects attacks rather than preventing them.
• Security administrators may need to respond manually.
• Large networks can generate a large number of alerts.
• False positives may occur.
• Unknown attacks can be difficult to identify.
Therefore, IDS is often used along with other security technologies such as firewalls and IPS.

ADVANTAGES OF IPS:
IPS provides active protection to the network.
• It can detect malicious activities.
• It can automatically block suspicious traffic.
• It provides real-time prevention.
• It can reduce the impact of certain attacks.
• It can prevent known malicious traffic from reaching protected systems.
• It provides an additional layer of security.

LIMITATIONS OF IPS:
IPS also has some limitations.
• Incorrect configuration may block legitimate traffic.
• False positives can affect normal network communication.
• Security rules require regular updates.
• Proper monitoring and maintenance are required.
• New or unknown attacks may still be difficult to detect.
Therefore, IPS must be properly configured and regularly monitored to maintain a balance between security and normal network operation.

SECURITY POLICIES:
The following policies can be applied when using IDS and IPS technologies.
Policy 1 – Continuous Monitoring:
Important network traffic should be continuously monitored for suspicious activities.
Policy 2 – Threat Detection:
Known attack patterns and unusual network behaviour should be analysed.
Policy 3 – Alert Generation:
Suspicious activities detected by IDS or IPS should generate appropriate security alerts.
Policy 4 – Automatic Prevention:
IPS should block confirmed malicious traffic according to configured security rules.
Policy 5 – Logging:
Security events should be recorded for investigation and future reference.
Policy 6 – Regular Updates:
Detection signatures and security rules should be regularly updated.
Policy 7 – False Alert Management:
Security administrators should review false alerts and modify security rules when necessary.
IMPLEMENTATION STRATEGY:
The implementation of IDS and IPS can be carried out gradually in an organization instead of changing the complete network at once.
PHASE 1 – IDENTIFY NETWORK RESOURCES:
The organization should first identify important users, computers, servers, applications, databases, and network devices.
Critical systems should be identified so that suitable monitoring locations can be selected.
PHASE 2 – STUDY NETWORK TRAFFIC:
Normal network traffic should be studied to understand how systems usually communicate.
This helps in identifying unusual activities when the security system is implemented.
PHASE 3 – DEPLOY IDS:
IDS sensors can be placed at suitable network locations to monitor traffic.
Detection rules can be configured to identify suspicious activities and generate alerts.
PHASE 4 – CONFIGURE IPS:
IPS can be placed at important network boundaries.
Security rules can be configured to identify and block malicious traffic.
PHASE 5 – ENABLE LOGGING:
IDS and IPS events should be recorded in security logs.
These logs can help administrators understand security incidents and investigate suspicious activities.
PHASE 6 – SECURITY TESTING:
The system should be tested using authorized security scenarios.
Testing helps determine whether suspicious activities are correctly detected and whether malicious traffic is blocked.
PHASE 7 – MONITOR AND IMPROVE:
Security administrators should regularly review alerts, update signatures, modify security rules, and improve the configuration based on the results.

EXPECTED RESULTS:
The proposed IDS and IPS security architecture is expected to provide the following results:
• Suspicious network activities can be detected.
• Security alerts can be generated for possible attacks.
• Known malicious traffic can be blocked.
• Unauthorized connection attempts can be identified.
• Network visibility can be improved.
• Security administrators can investigate security events.
• The impact of certain network attacks can be reduced.
• Additional protection can be provided along with firewall security.

APPLICATIONS:
IDS and IPS technologies are used in different types of organizations and network environments.
Some important applications include:
• Enterprise networks
• Banking and financial networks
• Educational institutions
• Government organizations
• Healthcare networks
• Data centres
• Cloud environments
• Corporate networks
• Internet service provider networks
These technologies are particularly useful in environments where sensitive information and critical network resources need continuous protection.

CONCLUSION:
IDS and IPS are important technologies used to improve the security of modern computer networks.
IDS mainly focuses on detecting suspicious activities and generating alerts. It provides network visibility and helps security administrators investigate possible security incidents.
IPS provides an additional level of protection by detecting suspicious activities and taking preventive action. It can block or drop malicious traffic before it reaches protected systems.
From this comparative study, it is understood that IDS and IPS have different roles but can work together as part of a layered network security architecture.
IDS provides detection and visibility, whereas IPS provides detection and prevention. Both technologies become more effective when combined with firewalls, proper security policies, logging, regular updates, and continuous monitoring.
Therefore, IDS and IPS play an important role in protecting enterprise networks from different types of cyber threats and improving the overall security of network resources.

FINAL SECURITY PRINCIPLE:
IDS → DETECT AND ALERT
IPS → DETECT AND PREVENT


