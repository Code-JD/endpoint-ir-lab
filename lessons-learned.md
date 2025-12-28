# Lessons Learned

## Overview
This document captures the key lessons learned during the Endpoint Detection, Threat Hunting, and Incident Response Lab. The project simulated realistic security scenarios on a Windows endpoint and evaluated detection, investigation, and response workflows using SIEM and endpoint telemetry.

The lessons below reflect both **technical findings** and **operational insights** relevant to real-world SOC and MDR environments.

---

## Detection Is Only the Starting Point

- SIEM alerts alone do not indicate malicious activity.
- Many high-signal detections (e.g., privileged logons) represent **legitimate administrative behavior**.
- Analyst context and investigation are required to determine intent.

**Key takeaway:**
Effective security monitoring depends on human analysis, not just automated alerts.

---

## Baselines Are Critical for Accurate Analysis

- Establishing a baseline of normal endpoint behavior was essential for:
  - Identifying false positives
  - Understanding expected administrative workflows
- Without baselines, it is difficult to distinguish anomalies from routine activity.

**Key takeaway:**
Threat detection is meaningless without baseline knowledge of normal behavior.

---

## Endpoint Telemetry Depth Matters

- Windows Security logs provided strong visibility into authentication and system changes.
- Sysmon significantly enhanced investigation by exposing:
  - Parent/child process relationships
  - Command-line arguments
  - Persistence-related artifacts

**Key takeaway:**
High-fidelity endpoint telemetry dramatically improves investigation confidence and speed.

---

## Persistence Mechanisms Are High-Value Signals

- Persistence techniques such as scheduled task creation are:
  - Commonly used by attackers
  - Highly visible when proper logging is enabled
- These events often require analyst interpretation to separate:
  - Legitimate automation
  - Malicious persistence

**Key takeaway:**
Persistence detections should be prioritized but carefully tuned to reduce noise.

---

## Correlation Improves Detection Quality

- Single-event alerts often lacked sufficient context.
- Correlating multiple low- to medium-severity events (e.g., authentication + process execution + persistence) increased confidence in findings.

**Key takeaway:**
Correlation is more effective than isolated detections for identifying real threats.

---

## Threat Hunting Complements Alert-Based Detection

- Proactive threat hunting uncovered:
  - Normal behavior patterns
  - Detection blind spots
- Hunting validated that existing detections were functioning as expected.

**Key takeaway:**
Threat hunting strengthens security posture even when no incidents are found.

---

## Detection Tuning Is an Ongoing Process

- Default detection rules produced both valuable signals and false positives.
- Tuning efforts focused on:
  - Baseline-aware thresholds
  - Attribute-based filtering
  - Severity adjustments based on context

**Key takeaway:**
Detection engineering is iterative and requires continuous analyst feedback.

---

## Documentation Is a Security Skill

- Writing structured incident reports improved:
  - Investigation clarity
  - Decision traceability
  - Knowledge transfer
- Clear documentation enables:
  - Faster escalation
  - Better collaboration
  - Post-incident improvement

**Key takeaway:**
Strong documentation is essential for effective SOC and MDR operations.

---

## Analyst Judgment Is the Final Control

- Multiple alerts were correctly identified as benign through investigation.
- Avoiding unnecessary escalation prevented alert fatigue.
- Decisions were made using evidence, not assumptions.

**Key takeaway:**
Analyst judgment is the final and most important layer of defense.

---

## Conclusion

This lab demonstrated the full security operations lifecycle:
- Detection
- Investigation
- Threat hunting
- Containment
- Remediation
- Tuning
- Documentation

The most important lesson is that **effective cybersecurity is a balance of technology, process, and human expertise**. This project reinforced the importance of disciplined analysis, continuous improvement, and clear communication in modern SOC and MDR environments.
