## Incident: Azure Entra ID Brute Force Attempt

### Alert Summary
Multiple failed authentication attempts were detected against a single
Azure Entra ID user account from multiple external IP addresses within
a short time window.

---

### Investigation Steps

1. Reviewed Azure Entra ID sign-in logs
2. Correlated failed logins by user, IP, and timestamp
3. Checked for successful logins following failures
4. Reviewed conditional access and MFA status

---

### Findings

- High volume of failed logins across short intervals
- Source IPs originated from unusual geolocations
- No successful authentication observed
- Activity consistent with password spraying behaviour

---

### Impact Assessment

- No account compromise identified
- Elevated risk due to lack of enforced MFA

---

### Response & Recommendations

- Escalated as confirmed malicious activity
- Recommended password reset for impacted account
- Advised enforcement of MFA and conditional access policies
- Detection logic refined to reduce false positives

---

### MITRE ATT&CK Mapping

- **T1110 – Brute Force**
