# Splunk Security Dashboard

## Overview

This project demonstrates a centralized Security Operations Center (SOC) dashboard built using Splunk and a custom dataset of 50 simulated security events. The dashboard provides visibility into authentication attacks, PowerShell abuse, malware activity, ransomware behavior, USB events, suspicious processes, privilege escalation, and IOC matches.

---

## Features

- Authentication Monitoring
- Failed Login Detection
- PowerShell Attack Detection
- Malware Detection
- Ransomware Detection
- USB Device Monitoring
- Suspicious Process Detection
- Threat Statistics Dashboard
- IOC Dashboard
- Executive Security Dashboard

---

## Dataset

- 50 Simulated Security Events
- CSV Format
- Imported into Splunk

**Index**

```
security_dashboard
```

---

## Tools Used

- Splunk Enterprise
- Windows
- CSV Dataset
- SPL (Search Processing Language)
- MITRE ATT&CK Framework
- Git
- GitHub

---

## Project Structure

```
Splunk-Security-Dashboard/

├── dataset/
├── queries/
├── docs/
├── screenshots/
├── README.md
├── LICENSE
└── .gitignore
```

---

## Dashboard Panels

- Authentication Monitoring
- PowerShell Detection
- Malware Detection
- Ransomware Monitoring
- USB Activity
- Suspicious Process Detection
- Severity Dashboard
- Threat Statistics
- IOC Dashboard
- Executive Dashboard

---

## MITRE ATT&CK Techniques

- T1110 – Brute Force
- T1110.003 – Password Spraying
- T1110.004 – Credential Stuffing
- T1059.001 – PowerShell
- T1105 – Ingress Tool Transfer
- T1486 – Data Encrypted for Impact
- T1547.001 – Registry Run Keys
- T1218.005 – MSHTA
- T1218.011 – Rundll32
- T1020 – Data Exfiltration
- T1091 – Removable Media

---

## Author

**Vivek Kandpal**

SOC Analyst | Blue Team | Splunk | Threat Hunting | Detection Engineering