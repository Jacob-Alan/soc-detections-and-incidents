## Android Malware Analysis: SharkBot

### Overview
SharkBot is an Android banking trojan known for credential theft and
command-and-control communication.

---

### Observed Behaviour

- Abuses accessibility services
- Communicates with remote C2 infrastructure
- Intercepts SMS and banking credentials

---

### Indicators of Compromise (IOCs)

- Suspicious outbound HTTPS connections
- Known malicious package names
- Abnormal permission usage

---

### SOC Relevance

- Highlights risk of BYOD devices in enterprise environments
- Provides IOCs for network and endpoint detection
- Demonstrates mobile malware investigation capability
