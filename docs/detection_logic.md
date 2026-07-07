# Detection Logic

## Objective
Create a centralized Splunk dashboard to monitor multiple security use cases such as brute force attacks, PowerShell abuse, malware, ransomware, USB activity, suspicious processes, and IOC matches.

## Detection Conditions
- Failed Login
- Password Spraying
- Credential Stuffing
- PowerShell Attack
- Encoded PowerShell
- Malware Detection
- Ransomware Detection
- USB Activity
- Suspicious Process
- IOC Match

## Detection Workflow
Security Event → Splunk Ingestion → SPL Query → Dashboard Panel → SOC Investigation → Response Action

## Splunk Queries
- failed_logins.spl
- powershell_detection.spl
- malware_detection.spl
- ransomware_detection.spl
- usb_activity.spl
- suspicious_process.spl
- threat_statistics.spl
- severity_dashboard.spl
- ioc_dashboard.spl
- executive_dashboard.spl