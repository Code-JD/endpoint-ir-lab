# Endpoint Detection, Threat Hunting, and Incident Response Lab (Windows + Wazuh)

## Overview
This project demonstrates a practical Security Operations (SOC/MDR) workflow by deploying a Windows endpoint with enhanced telemetry, forwarding events into a SIEM (Wazuh), then executing controlled simulations to validate detection, investigation, and incident response processes.

The lab is designed to close common early-career gaps by proving hands-on capability in:
- Endpoint telemetry collection (Windows Security logs + Sysmon)
- SIEM alerting and correlation (Wazuh)
- Threat hunting pivots (process/user/persistence artifacts)
- Incident response lifecycle (triage → investigation → containment → remediation → reporting)
- MITRE ATT&CK mapping and analyst-style documentation

> Note: This is a defensive lab. No malware development or real exploitation is required.

---

## Goals
- Deploy a Windows endpoint and send security telemetry to Wazuh.
- Validate two high-signal security scenarios:
  1) **Credential Access / Privilege Abuse**
  2) **Persistence Mechanism**
- Produce portfolio-grade deliverables: incident report(s), hunt notes, and detection tuning notes.

---

## Lab Architecture

### Components
- **Wazuh Manager / Indexer / Dashboard**: existing self-hosted Wazuh deployment
- **Windows Endpoint VM**: Windows 10/11 (recommended) or Windows Server (optional)
- **Telemetry**
  - Windows Event Logs (Security, System, Application)
  - Sysmon (process creation, network connections, persistence-relevant events)

### Data Flow
Windows Endpoint → Wazuh Agent → Wazuh Manager → Wazuh Dashboard

---

## Scenarios Validated (Scope)

### Scenario 1: Credential Access / Privilege Abuse
**Objective:** detect suspicious authentication/privilege behavior and validate analyst triage workflow.

**Signals to monitor:**
- Logon success/fail patterns
- Privilege escalation indicators
- New local admin membership / privileged group changes (if configured)
- Elevated process execution patterns (Sysmon)

**MITRE ATT&CK (examples):**
- T1078 Valid Accounts
- T1068 Exploitation for Privilege Escalation (simulated outcomes only)
- T1548 Abuse Elevation Control Mechanism (behavioral indicators)

---

### Scenario 2: Persistence Mechanism
**Objective:** simulate a persistence technique and detect it via endpoint telemetry + SIEM rules.

**Planned persistence types (choose 1 during execution):**
- Scheduled Task (preferred)
- Registry Run Key (alternative)

**Signals to monitor:**
- Task creation/modification events
- Registry key set events
- Related process lineage (parent/child processes)
- File writes (if applicable)

**MITRE ATT&CK (examples):**
- T1053 Scheduled Task/Job
- T1547 Boot or Logon Autostart Execution

---

## Deliverables (Portfolio Evidence)

### Required
- **README.md** (this file)
- **Incident report** for each scenario (timeline + findings + containment)
- **Hunt notes** (queries/pivots used to investigate)
- **Screenshots** of key evidence in Wazuh (alerts + raw event detail)
- **Lessons learned** and **tuning notes** (false positives, rule gaps, improvements)

### Suggested Repo Structure

endpoint-ir-lab/
├── README.md
├── architecture/
│   └── lab-diagram.png
├── detections/
│   ├── alert-screenshots/
│   └── detection-tuning-notes.md
├── incident-reports/
│   ├── incident-001-credential-priv-abuse.md
│   └── incident-002-persistence.md
├── threat-hunting/
│   └── hunt-queries-and-pivots.md
└── lessons-learned.md

---

## Lab Success Criteria (What “Done” Means)

### Setup Complete
- Windows endpoint is enrolled as a Wazuh agent and shows **Active**
- Sysmon installed and generating events
- Windows Security logs flowing to Wazuh
- Events are searchable in Wazuh Dashboard

### Scenario Success
For each scenario:
- At least one SIEM alert OR a clearly documented detection gap with proposed tuning
- Documented investigation pivots (host → process → user → persistence artifact)
- Containment and remediation steps executed (and verified)
- Final incident report written with timeline and MITRE mapping

---

## Documentation Standards (SOC Style)
Each incident report should include:
- Summary (what happened + impact)
- Timeline (UTC/local timestamps)
- Evidence (events, rule IDs, screenshots)
- MITRE mapping
- Containment actions
- Remediation actions
- Post-incident improvements (detections + hardening)

---

## Skills Demonstrated
- Endpoint telemetry (Sysmon + Windows event logs)
- SIEM analysis (Wazuh rules, dashboards, pivots)
- Incident response lifecycle
- Threat hunting methodology
- MITRE ATT&CK mapping
- Technical documentation and reporting

---

## Disclaimer
This lab is for educational and defensive security purposes only. All actions are performed in an isolated environment on systems owned/controlled by the author.
