# Splunk Security Dashboard Investigation Report

## Incident Summary
A security dashboard was created in Splunk to monitor multiple SOC use cases including authentication attacks, PowerShell abuse, malware activity, ransomware behavior, USB events, suspicious processes, privilege escalation, and IOC matches.

## Alert Details
- Alert Name: Splunk Security Dashboard
- Severity: Critical
- Detection Date: 2026-07-10
- Status: Investigated

## Key Findings
- Multiple failed login attempts detected.
- PowerShell abuse and encoded execution identified.
- Malware and ransomware events observed.
- USB and sensitive file activity detected.
- Suspicious LOLBAS processes identified.
- IOC and threat intelligence matches found.

## Actions Taken
- Reviewed dashboard panels.
- Investigated high-severity alerts.
- Blocked suspicious activity.
- Documented IOCs.
- Mapped detections to MITRE ATT&CK.

## Recommendations
- Enable continuous SIEM monitoring.
- Create alerts for critical events.
- Monitor privileged accounts.
- Track PowerShell and LOLBAS activity.
- Review IOC matches regularly.

## Conclusion
The dashboard provides centralized visibility into multiple SOC detections and helps analysts quickly identify, investigate, and respond to security threats.