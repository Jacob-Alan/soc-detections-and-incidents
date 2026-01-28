# SOC Detections & Incident Response Portfolio

This repository demonstrates practical Security Operations Centre (SOC)
experience focused on incident investigation, detection engineering,
and alert triage.

The content reflects realistic SOC workflows used in managed security
and internal enterprise environments, rather than theoretical labs.

---

## What This Repository Demonstrates

- Identity-based attack detection (Azure Entra ID / password spraying)
- Endpoint-based script abuse investigations (PowerShell)
- Network-based command-and-control (C2) detection
- SIEM / XDR detection logic and alerting use cases
- Alert triage, false-positive analysis, and escalation workflows
- MITRE ATT&CK–mapped detections
- Android malware and forensic IOC analysis

---

## Incident Case Studies Included

1. **Azure Entra ID Brute Force / Password Spraying**
   - Identity log analysis
   - Authentication failure correlation
   - Detection tuning and escalation decisions

2. **Suspicious PowerShell Execution (Encoded Command)**
   - Endpoint telemetry analysis
   - Script abuse and obfuscation detection
   - Post-exploitation investigation

3. **Suspicious Outbound Network Traffic (C2 Beaconing)**
   - Firewall and proxy log analysis
   - Beaconing pattern identification
   - Post-compromise containment actions

Each incident includes:
- Alert context
- Investigation steps
- Findings and impact assessment
- Response and remediation recommendations
- MITRE ATT&CK technique mapping

---

## Detection Logic and Sigma Rules

This repository includes **human-readable detection logic** and
**SIEM-agnostic Sigma rules** to demonstrate how detections are designed,
validated, and operationalised in real SOC environments.

### detections/
Contains plain-language detection logic explaining:
- What the detection is looking for
- Which data sources are required
- How the logic works
- How alerts should be tuned to reduce false positives

These files reflect how detection use cases are documented internally
within SOC teams.

---

### sigma-rules/
Contains **Sigma YAML rules**, which are **vendor-neutral detection
definitions**.

Sigma rules are **not executed directly**. Instead, they are used as a
portable detection format that can be translated into the native query
language of a SIEM or XDR platform.

Examples:
- Sigma → Splunk SPL
- Sigma → Microsoft Sentinel (KQL)
- Sigma → QRadar AQL
- Sigma → Elastic Query DSL

---

## How Sigma Rules Are Used in Real Environments

In a production SOC environment, the workflow typically looks like this:

1. **Detection Design**
   - Analyst defines detection logic based on observed attacker behaviour
   - Logic is mapped to MITRE ATT&CK techniques

2. **Sigma Rule Creation**
   - Detection is written in Sigma YAML format to remain platform-agnostic
   - Rule documents intent, required logs, and severity

3. **Translation to SIEM/XDR**
   - Sigma rules are converted into platform-specific queries using:
     - Sigma tooling (e.g. sigmac)
     - Vendor-native detection engines
     - Manual query translation by SOC analysts

4. **Deployment**
   - Translated detections are deployed into SIEM/XDR platforms such as:
     - Splunk
     - Microsoft Sentinel / Defender XDR
     - QRadar
     - ArcSight
     - Managed XDR platforms

5. **Tuning and Validation**
   - Alerts are reviewed for false positives
   - Thresholds and exclusions are adjusted
   - Detections are refined based on real traffic patterns

6. **Operational Monitoring**
   - Alerts feed into SOC queues
   - Analysts investigate, escalate, and respond based on playbooks

The Sigma rules in this repository are intended to demonstrate
**detection logic, intent, and SOC thinking**, rather than act as
drop-in production rules.

---

## Technologies & Data Sources Referenced

**SIEM / XDR Platforms**
- Eclipse XDR
- Splunk (detection logic)
- IBM QRadar
- ArcSight

**Log Sources**
- Azure Entra ID (Sign-in Logs)
- Windows Event Logs
- Endpoint telemetry
- Firewall and proxy logs

**Forensics & Malware Analysis**
- Autopsy
- Android device forensics
- IOC extraction and behavioural analysis

**Scripting**
- Python
- Jython

---


## Repository Structure

incident-writeups/ → Realistic SOC case investigations
detections/ → Human-readable detection logic
sigma-rules/ → SIEM-agnostic detection rules
android-forensics/ → Mobile malware and forensic analysis



---

## About Me

Cyber Security Analyst with hands-on experience in SOC environments,
working with SIEM/XDR platforms, detection rules, and incident response.
Background in digital forensics and Android malware research.

---

## Disclaimer

All incidents, detections, and data in this repository are
sanitised and simulated for educational and demonstration purposes.
No client or sensitive data is included.


---