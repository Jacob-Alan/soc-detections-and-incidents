## Incident: Suspicious PowerShell Execution Using Encoded Command

### Alert Summary
An endpoint detection alert was generated for suspicious PowerShell
execution involving an encoded command, which may indicate script-based
malware execution or post-exploitation activity.

---

### Initial Indicators
- PowerShell executed with `-EncodedCommand` parameter
- Non-standard parent process observed
- Execution occurred outside normal user behaviour patterns

---

### Investigation Steps

1. Reviewed endpoint telemetry and command-line arguments
2. Identified use of Base64-encoded PowerShell commands
3. Analysed parent-child process relationships
4. Checked network activity following execution
5. Searched for persistence mechanisms (scheduled tasks, registry keys)

---

### Findings

- Encoded PowerShell command decoded to obfuscated script content
- No legitimate administrative task identified
- Execution initiated by a user context without prior history of scripting
- No confirmed persistence established
- Limited outbound network activity observed

---

### Impact Assessment

- Potential post-exploitation activity detected
- No confirmed data exfiltration or lateral movement
- Risk categorised as medium due to execution context

---

### Response & Recommendations

- Escalated for endpoint review and containment
- Recommended endpoint isolation and malware scan
- Advised restriction of PowerShell execution via policy
- Suggested logging enhancement for script block and module logging

---

### MITRE ATT&CK Mapping

- **T1059.001 – Command and Scripting Interpreter: PowerShell**
- **T1027 – Obfuscated Files or Information**
