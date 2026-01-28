## Incident: Suspicious Outbound Network Traffic Indicative of C2 Activity

### Alert Summary
An alert was generated for an endpoint establishing repeated outbound
connections to an external IP address associated with low-reputation
infrastructure, potentially indicating command-and-control (C2)
communication.

---

### Initial Indicators
- Repeated outbound connections at regular intervals
- Destination IP with poor reputation and no business justification
- Unusual destination port observed
- Traffic originated from a user workstation

---

### Investigation Steps

1. Reviewed firewall and proxy logs for connection patterns
2. Analysed destination IP reputation and geolocation
3. Correlated network activity with endpoint process telemetry
4. Checked for associated malware alerts on the host
5. Investigated persistence mechanisms on the affected endpoint

---

### Findings

- Beaconing behaviour observed at consistent time intervals
- Destination infrastructure previously associated with malicious activity
- Network traffic correlated with suspicious PowerShell execution
- No legitimate application identified for the communication

---

### Impact Assessment

- Strong indication of post-compromise activity
- No evidence of large-scale data exfiltration
- Incident categorised as high risk due to potential remote control

---

### Response & Recommendations

- Escalated as confirmed malicious activity
- Recommended immediate endpoint isolation
- Advised blocking destination IP at firewall level
- Suggested threat hunting for similar traffic across the environment

---

### MITRE ATT&CK Mapping

- **T1071 – Application Layer Protocol**
- **T1095 – Non-Application Layer Protocol**
