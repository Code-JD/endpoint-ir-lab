# Detection Tuning Notes & Improvement Plan

## Overview
This document captures detection tuning observations and recommendations identified during the Endpoint Detection, Threat Hunting, and Incident Response Lab. The objective is to improve **signal-to-noise ratio**, reduce false positives, and increase confidence in alerts related to credential abuse and persistence mechanisms.

Tuning decisions were informed by:
- Incident investigations
- Threat hunting results
- Baseline behavior analysis
- Analyst judgment

---

## Detection Sources Reviewed

- Windows Security Event Logs
- Sysmon Endpoint Telemetry
- Wazuh Decoders and Rules
- Correlated SIEM Alerts

---

## Scenario 1: Credential Access / Privilege Abuse

### Observed Behavior
- Privileged logons generated alerts based on:
  - Event ID 4624 (successful logon)
  - Event ID 4672 (special privileges assigned)
- Alerts frequently represented **legitimate administrative activity**.

### Issues Identified
- Alerts lacked sufficient context to differentiate:
  - Authorized admin actions
  - Potential credential abuse
- High alert volume during normal administrative activity.

---

### Tuning Recommendations

**1. Contextual Correlation**
- Correlate privileged logons with:
  - Time-of-day anomalies
  - Rare source hosts
  - Unusual parent processes
- Increase alert confidence only when multiple indicators are present.

**2. Baseline-Aware Thresholds**
- Establish baselines for:
  - Normal admin logon frequency
  - Known administrative accounts
- Suppress alerts that match baseline behavior.

**3. Severity Adjustment**
- Keep initial alerts at low–medium severity.
- Escalate severity when:
  - Privileged logon is followed by suspicious process execution
  - Logon occurs outside normal operating hours

---

## Scenario 2: Persistence Mechanism

### Observed Behavior
- Scheduled task creation events were reliably logged.
- Default alert severity was informational to medium.
- Legitimate scheduled tasks contributed to potential noise.

---

### Tuning Recommendations

**1. Attribute-Based Filtering**
- Increase severity when scheduled tasks:
  - Execute from user-writable directories
  - Use encoded or obfuscated commands
  - Are created by non-administrative users

**2. Parent Process Correlation**
- Correlate task creation with:
  - Suspicious parent processes
  - Recent authentication anomalies
- Reduce alert noise by allowing known system processes.

**3. Allowlisting**
- Maintain an allowlist for:
  - Known system and enterprise tasks
  - Approved administrative automation
- Suppress alerts for allowlisted task names and paths.

---

## False Positive Reduction Strategy

| Detection Area | Tuning Approach |
|---------------|-----------------|
| Privileged Logons | Baseline + correlation |
| Scheduled Tasks | Attribute analysis |
| Process Execution | Parent/child validation |
| Registry Changes | Key/path allowlisting |

---

## Future Detection Enhancements

- Add correlation rules for:
  - Privilege escalation followed by persistence creation
  - Multiple low-severity indicators occurring in sequence
- Introduce time-based anomaly detection:
  - Rare activity during off-hours
- Expand persistence detection to include:
  - Registry autorun keys
  - WMI event subscriptions
- Incorporate basic frequency analysis for process execution.

---

## Analyst Notes

- Effective detection tuning requires continuous iteration.
- Analyst feedback is critical for improving alert fidelity.
- Detection engineering is as important as incident response in mature SOC environments.

---

## Conclusion

This tuning exercise demonstrates an understanding of **how detections evolve over time**. Rather than relying solely on default rules, analyst-driven tuning improves detection quality, reduces alert fatigue, and strengthens overall security posture.

These tuning notes represent actionable improvements that would be applied iteratively in a production SOC or MDR environment.
