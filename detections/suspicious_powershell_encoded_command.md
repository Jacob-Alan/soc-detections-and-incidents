## Detection: Suspicious PowerShell Encoded Command Execution

### Description
Detects PowerShell executions using encoded commands, commonly associated
with obfuscation and malicious script execution.

---

### Data Sources
- Windows Security Event Logs
- Endpoint telemetry (Defender/XDR)

---

### Detection Logic
- Identify PowerShell executions containing `-EncodedCommand`
- Correlate with unusual parent processes
- Exclude known administrative scripts

---

### Tuning Considerations
- Allowlist trusted automation tools
- Monitor frequency per host/user
- Correlate with network connections

---

### MITRE ATT&CK
- T1059.001 – PowerShell
- T1027 – Obfuscated Files or Information
