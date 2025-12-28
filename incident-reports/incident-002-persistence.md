# Incident Report: Persistence Mechanism Detected

## Incident ID
INC-002

## Incident Type
Persistence Mechanism (Simulated)

## Severity
Medium–High

## Status
Resolved (Lab Simulation)

## Date Detected
YYYY-MM-DD

## Reporting Analyst
Jonathan Herring

---

## Executive Summary

A security alert was generated indicating the creation of a persistence mechanism on a Windows endpoint. Investigation revealed the creation of a scheduled task designed to execute a command automatically, representing a common persistence technique used by adversaries to maintain access.

The activity was detected through Windows Security logs and correlated with endpoint telemetry. The incident was confirmed as a **simulated persistence technique** for lab validation purposes and was fully contained and remediated.

This incident demonstrates end-to-end detection, investigation, containment, and remediation of a persistence technique aligned with MITRE ATT&CK.

---

## Affected Assets

| Asset Type | Identifier |
|-----------|-----------|
| Endpoint | Windows Endpoint VM |
| User Account | Local / Administrative User |
| SIEM | Wazuh |

---

## Detection Details

### Initial Alert Source
- **Platform:** Wazuh SIEM
- **Log Source:** Windows Security Event Logs, Sysmon
- **Detection Type:** Persistence / System Modification

---

## Relevant Events Observed

### Windows Security Event IDs
- **4698** – Scheduled task created
- **4702** – Scheduled task updated (if applicable)
- **4688** – Process creation

### Sysmon Event IDs
- **Event ID 1** – Process creation
- **Event ID 13** – Registry value set (if registry interaction occurred)

---

## Timeline of Events

| Time (Local) | Event |
|-------------|------|
| T0 | Scheduled task creation detected (Event ID 4698) |
| T0 + seconds | Task attributes reviewed (task name, trigger, action) |
| T0 + seconds | Associated process execution observed (Sysmon Event ID 1) |
| T0 + minutes | Alert escalated and investigation initiated |
| T0 + minutes | Persistence mechanism removed |
| T0 + minutes | System verified as clean |

---

## Investigation & Analysis

### Investigation Steps
1. Reviewed scheduled task creation events.
2. Identified task name, trigger conditions, and execution command.
3. Correlated task creation with user context and parent process.
4. Reviewed process lineage for suspicious execution behavior.
5. Checked for additional persistence mechanisms.
6. Assessed potential impact and scope.

### Findings
- Scheduled task was created manually as part of lab simulation.
- Task execution path and command were confirmed.
- No additional persistence mechanisms were identified.
- No lateral movement or credential abuse observed.
- Activity mapped cleanly to known persistence techniques.

---

## MITRE ATT&CK Mapping

| Tactic | Technique | ID |
|------|----------|----|
| Persistence | Scheduled Task/Job | T1053 |
| Persistence | Boot or Logon Autostart Execution | T1547 |

---

## Containment Actions

- Removed the scheduled task.
- Terminated associated processes (if running).
- Verified no additional persistence artifacts existed.

---

## Remediation Actions

- Deleted the persistence mechanism.
- Validated system startup behavior.
- Ensured no unauthorized scheduled tasks remained.
- Continued monitoring for recurrence.

---

## Lessons Learned

- Persistence mechanisms often generate **high-value detection signals**.
- Windows Security logs provide strong visibility into task creation.
- Correlating task creation with process lineage improves confidence.
- Analyst review is required to differentiate benign automation from malicious persistence.

---

## Detection Improvement Recommendations

- Increase alert severity when:
  - Scheduled tasks execute from unusual directories.
  - Tasks are created outside business hours.
- Correlate persistence events with:
  - Prior authentication anomalies
  - Suspicious parent processes
- Develop allowlists for known legitimate scheduled tasks.
- Add detection for registry-based persistence techniques.

---

## Final Analyst Verdict

**Confirmed Persistence Technique – Successfully Contained**

The persistence mechanism was detected, investigated, and removed successfully. The incident validated detection coverage for common persistence techniques and highlighted opportunities for further tuning to reduce false positives while maintaining visibility.
