# SOC-Playbooks

## SIEM Detection Use Cases & SOC Incident Response Playbooks

A practical SOC Analyst portfolio project focused on developing, testing, and documenting security detection use cases and incident response procedures.

## Project Overview

This project demonstrates how a Security Operations Center (SOC) can identify suspicious activities through SIEM detection logic, investigate alerts, distinguish true positives from false positives, and escalate confirmed incidents.

Each use case includes detection logic, required log sources, investigation steps, false-positive considerations, escalation criteria, and MITRE ATT&CK mapping.

## Detection Use Cases

| No. | Use Case             | Detection Objective                                                                                           |
| --- | -------------------- | ------------------------------------------------------------------------------------------------------------- |
| 01  | Impossible Travel    | Identify suspicious authentication from geographically distant locations within an unrealistic time interval. |
| 02  | Password Spraying    | Detect repeated authentication failures across multiple user accounts from a common source.                   |
| 03  | Malware Execution    | Identify suspicious process execution and potentially malicious endpoint behaviour.                           |
| 04  | DLP – Mass Upload    | Detect unusual bulk file uploads to personal cloud storage destinations.                                      |
| 05  | Privilege Escalation | Identify unauthorized additions of users to privileged security groups.                                       |

## Tools & Technologies

- **SIEM:** Splunk
- **Endpoint Telemetry:** Windows Event Logs, Sysmon
- **Log Analysis:** Splunk Search Processing Language (SPL)
- **Scripting:** Python, PowerShell
- **Documentation:** Visual Studio Code, Markdown
- **Version Control:** Git and GitHub
- **Threat Framework:** MITRE ATT&CK

## Standard Playbook Structure

Each use case will document:

1. Detection objective and assumptions
2. Required log sources and fields
3. Detection logic and SPL query
4. Alert enrichment requirements
5. Step-by-step SOC investigation
6. True-positive and false-positive scenarios
7. Closure and escalation criteria
8. L2 escalation ticket requirements
9. MITRE ATT&CK mapping
10. Testing evidence and detection limitations

## Data & Testing Disclaimer

Sample datasets created for this project will be clearly labelled as synthetic.

Benign endpoint events may be collected from a controlled personal lab. No real malware will be executed, and no unauthorized systems or accounts will be tested.

Detection results depend on the availability, quality, and configuration of the relevant log sources. Detection logic will be validated against available test data before its effectiveness is described.

## Project Status

**Status:** Environment setup completed; detection engineering and playbook development pending.

## Author

SOC Analyst L1/L2 learning and portfolio project.
