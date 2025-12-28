# Threat Hunting: Queries, Pivots, and Analyst Methodology

## Overview
This document captures the proactive threat hunting approach used during the Endpoint Detection, Threat Hunting, and Incident Response Lab. The goal of these hunts was to identify suspicious behavior that may not immediately trigger high-severity alerts and to validate detection coverage across endpoint telemetry.

Threat hunting focused on:
- Privileged account activity
- Suspicious process execution
- Persistence mechanisms
- Anomalous authentication behavior

All hunts were performed using telemetry ingested into **Wazuh** from Windows Security logs and Sysmon.

---

## Hunt Methodology

Each hunt followed a consistent analyst workflow:

1. Define a hypothesis
2. Identify relevant telemetry sources
3. Execute searches and pivots
4. Validate findings with context
5. Document results and improvement opportunities

---

## Hunt 1: Privileged Account Activity

### Hypothesis
An attacker may abuse valid credentials to perform privileged actions that blend in with normal administrative behavior.

---

### Telemetry Sources
- Windows Security Event Logs
- Sysmon process creation events

### Events of Interest
- 4624 – Successful logon
- 4672 – Special privileges assigned
- 4688 – Process creation (elevated)

---

### Hunt Queries / Filters

**Filter on privileged logons:**
- Event ID = 4672
- User account with administrative privileges

**Pivot to process execution:**
- Correlate Event ID 4672 with Sysmon Event ID 1
- Focus on parent/child process relationships
- Review command-line arguments

---

### Findings
- Privileged logons were observed from expected user accounts.
- Associated processes were consistent with administrative workflows.
- No anomalous binaries or unexpected execution paths identified.

### Outcome
- No indicators of compromise identified.
- Activity documented as baseline administrative behavior.

---

## Hunt 2: Suspicious Process Execution

### Hypothesis
Attackers may use native Windows binaries or scripts to perform malicious actions while avoiding detection.

---

### Telemetry Sources
- Sysmon process creation events
- Windows Security process creation events

### Events of Interest
- Sysmon Event ID 1
- Windows Event ID 4688

---

### Hunt Queries / Filters

**Search for suspicious process attributes:**
- Unusual parent processes (e.g., Office spawning PowerShell)
- Execution from user-writable directories
- Encoded or obfuscated command-line arguments

**Pivot analysis:**
- Parent process → child process
- Process → user context
- Process → network activity (if present)

---

### Findings
- No suspicious parent-child relationships identified during the hunt.
- Process executions aligned with expected system behavior.

### Outcome
- No malicious execution detected.
- Hunt validated normal process execution baselines.

---

## Hunt 3: Persistence Mechanisms

### Hypothesis
An attacker may attempt to establish persistence using scheduled tasks or registry autorun keys.

---

### Telemetry Sources
- Windows Security Event Logs
- Sysmon registry modification events

### Events of Interest
- 4698 – Scheduled task created
- 4702 – Scheduled task updated
- Sysmon Event ID 13 – Registry value set

---

### Hunt Queries / Filters

**Scheduled task review:**
- Filter Event ID 4698
- Review task names, triggers, and execution commands
- Identify tasks executing from unusual paths

**Registry persistence review:**
- Filter Sysmon Event ID 13
- Review autorun registry keys
- Pivot to associated process creation events

---

### Findings
- Scheduled task created during lab simulation was detected.
- Task attributes and execution path confirmed.
- No additional unauthorized persistence artifacts identified.

### Outcome
- Persistence mechanism confirmed and remediated.
- Hunt validated detection visibility for persistence techniques.

---

## Hunt 4: Authentication Anomalies

### Hypothesis
Credential abuse may present as abnormal authentication patterns rather than outright failures.

---

### Telemetry Sources
- Windows Security Event Logs

### Events of Interest
- 4624 – Successful logon
- 4625 – Failed logon

---

### Hunt Queries / Filters

**Authentication pattern analysis:**
- Review logon frequency by user
- Identify logons outside normal hours
- Compare source host consistency

**Pivot analysis:**
- User → source IP/host
- Logon event → process execution
- Logon event → privilege assignment

---

### Findings
- Authentication patterns aligned with expected lab activity.
- No evidence of brute force or anomalous access.

### Outcome
- No indicators of compromise identified.
- Authentication baselines validated.

---

## Summary of Hunt Results

| Hunt Area | Indicators Found | Outcome |
|---------|------------------|--------|
| Privileged Activity | No | Baseline validated |
| Process Execution | No | Baseline validated |
| Persistence | Yes (simulated) | Detected and remediated |
| Authentication | No | Baseline validated |

---

## Analyst Notes & Improvement Opportunities

- Threat hunting is most effective when combined with strong baselines.
- Sysmon significantly improves visibility into process and persistence activity.
- Future hunts should incorporate:
  - Time-based anomaly detection
  - Rare process execution analysis
  - Correlation with network telemetry

---

## Conclusion

This threat hunting exercise demonstrates a structured, repeatable approach to identifying suspicious behavior beyond automated alerts. The hunts validated existing detection coverage, identified baseline behavior, and reinforced the importance of analyst-driven investigation in modern SOC and MDR environments.
