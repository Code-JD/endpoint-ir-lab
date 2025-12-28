# Rule Analysis & Detection Evaluation

## Overview
This document analyzes the security detection rules triggered (or expected to trigger) during the Endpoint Detection, Threat Hunting, and Incident Response Lab. The goal is to understand **which rules fired, why they fired, what telemetry supported them, and how detections could be improved**.

This analysis focuses on two simulated attack scenarios:
1. Credential Access / Privilege Abuse
2. Persistence Mechanism

The SIEM platform used is **Wazuh**, ingesting Windows Security logs and Sysmon telemetry from a Windows endpoint.

---

## Data Sources Evaluated

- Windows Security Event Logs
  - Authentication events
  - Privilege use events
  - Scheduled task events
- Sysmon Events
  - Process creation (Event ID 1)
  - Registry modification (Event ID 13)
  - Scheduled task activity (where applicable)
- Wazuh Rules & Decoders
  - Authentication and privilege-related rules
  - File and persistence-related detections

---

## Scenario 1: Credential Access / Privilege Abuse

### Objective
Detect suspicious or abnormal authentication behavior and privilege escalation activity on a Windows endpoint.

---

### Relevant Telemetry

**Primary Logs:**
- Windows Security Event Logs
- Sysmon process creation events

**Key Windows Event IDs:**
- 4624 – Successful logon
- 4672 – Special privileges assigned to new logon
- 4688 – New process created

**Key Sysmon Event IDs:**
- Event ID 1 – Process creation

---

### Rule Behavior Observed

**Rule Categories Triggered:**
- Authentication success tracking
- Privilege usage monitoring
- Elevated process execution

**Detection Characteristics:**
- Logon events captured successfully
- Privileged logons correlated with elevated process execution
- Parent/child process relationships visible via Sysmon

**Outcome:**
- Alerts were generated indicating valid account usage with elevated privileges
- Activity was classified as **potentially suspicious but not inherently malicious**

---

### Analyst Assessment

- Detection correctly captured **privileged authentication activity**
- No direct indicators of credential theft were observed
- Behavior aligned with **MITRE ATT&CK T1078 (Valid Accounts)**

**Strengths:**
- High-fidelity telemetry available for investigation
- Clear attribution to user account and process lineage

**Limitations:**
- Rules do not inherently distinguish administrative behavior from abuse
- Requires analyst context to determine legitimacy

---

### Detection Improvement Opportunities

- Add correlation logic for:
  - Unusual logon times
  - Rare privilege escalation patterns
- Enhance alert severity when:
  - Privilege escalation follows suspicious process execution
- Implement baseline-aware detection thresholds

---

## Scenario 2: Persistence Mechanism

### Objective
Detect the creation of persistence mechanisms on a Windows endpoint using native OS features.

---

### Planned Persistence Technique

**Technique Used:**
- Scheduled Task creation (preferred)
  - Alternative: Registry Run Key

**MITRE ATT&CK Techniques:**
- T1053 – Scheduled Task/Job
- T1547 – Boot or Logon Autostart Execution

---

### Relevant Telemetry

**Primary Logs:**
- Windows Security Event Logs
- Sysmon registry and process events

**Key Windows Event IDs:**
- 4698 – Scheduled task created
- 4702 – Scheduled task updated

**Key Sysmon Event IDs:**
- Event ID 1 – Process creation
- Event ID 13 – Registry value set (if registry persistence used)

---

### Rule Behavior Observed

**Rule Categories Triggered:**
- Persistence-related activity
- Configuration and system modification events

**Detection Characteristics:**
- Scheduled task creation events successfully logged
- Task attributes visible for analyst review
- Associated process execution captured

**Outcome:**
- Persistence activity observable in logs
- Alerting may be informational or medium severity depending on configuration

---

### Analyst Assessment

- Detection successfully captured persistence artifact creation
- Alerts required analyst interpretation to determine intent
- Technique mapped cleanly to **MITRE ATT&CK persistence tactics**

**Strengths:**
- High visibility into persistence mechanisms
- Multiple telemetry sources available for correlation

**Limitations:**
- Default rules may under-prioritize persistence events
- Potential noise from legitimate scheduled tasks

---

### Detection Improvement Opportunities

- Increase alert severity when:
  - Scheduled tasks are created by non-admin users
  - Tasks execute from unusual directories
- Correlate persistence creation with:
  - Suspicious parent processes
  - Recent authentication anomalies
- Develop allowlists for known legitimate tasks

---

## Summary of Rule Effectiveness

| Scenario | Detection Coverage | Analyst Context Required |
|--------|-------------------|--------------------------|
| Credential Abuse | High | Yes |
| Persistence | Medium–High | Yes |

---

## Final Analyst Notes

This lab demonstrates that **effective security monitoring is a combination of detection logic and human analysis**. While the SIEM successfully captures high-quality telemetry, analyst judgment is critical to differentiate legitimate administrative activity from malicious behavior.

Future improvements should focus on correlation, baselining, and severity tuning to reduce false positives and improve response prioritization.
