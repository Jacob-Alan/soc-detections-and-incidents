## Detection: Suspicious Outbound Beaconing Traffic

### Description
Detects repeated outbound network connections from internal hosts to
external IP addresses at regular intervals, which may indicate
command-and-control (C2) communication.

---

### Data Sources
- Firewall logs
- Proxy logs
- Network flow telemetry

---

### Detection Logic
- Identify outbound connections to rare or low-reputation IP addresses
- Detect consistent connection intervals (beaconing behaviour)
- Flag uncommon destination ports
- Correlate with endpoint alerts where available

---

### Tuning Considerations
- Exclude known update servers and CDNs
- Baseline normal outbound traffic patterns
- Adjust timing thresholds to reduce noise

---

### MITRE ATT&CK
- T1071 – Application Layer Protocol
- T1095 – Non-Application Layer Protocol
