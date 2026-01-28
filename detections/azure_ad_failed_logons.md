## Detection: Azure Entra ID Multiple Failed Logons

### Description
Detects multiple failed authentication attempts against a single user
account within a short time window, indicative of brute-force or
password-spraying activity.

---

### Data Sources
- Azure Entra ID Sign-in Logs

---

### Detection Logic
- Count failed authentication events per user
- Trigger alert if failures exceed threshold within defined timeframe
- Exclude known trusted IP ranges to reduce noise

---

### Tuning Considerations
- Adjust threshold based on organisation size
- Exclude service accounts where applicable
- Correlate with successful login events

---

### MITRE ATT&CK
- **T1110 – Brute Force**
