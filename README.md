
# SOC AI — Security Operations Center

A functional Security Information and Event Management (SIEM) and Security Orchestration, Automation, and Response (SOAR) platform inspired by Microsoft Sentinel.

## Project Overview

SOC AI provides a centralized security operations workspace for monitoring security events, detecting threats, investigating incidents, and executing simulated incident response workflows.

## Features

- Security Operations Dashboard
- Security Log Ingestion and Normalization
- Custom Analytics and Detection Rules
- Automated Alert Generation and Correlation
- Incident Management and Investigation
- KQL-style Threat Hunting
- Threat Intelligence Management
- Indicator of Compromise (IOC) Analysis
- MITRE ATT&CK Technique Mapping
- Phishing Email Analysis
- Suspicious URL Analysis
- File Hash Analysis
- Entity Relationship Visualization
- Watchlist Management
- Simulated SOAR Response Playbooks
- Rule-based Security Analyst Copilot
- Security Reports and Audit Logs
- Dark and Light Themes

## SOC Workflow

```mermaid
flowchart TD
    A[Data Sources] --> B[Log Ingestion]
    B --> C[Log Normalization]
    C --> D[Detection Engine]
    D --> E[Alert Correlation]
    E --> F[Incident Creation]
    F --> G[Analyst Triage]
    G --> H[Investigation]
    H --> I[Threat Intelligence]
    I --> J[Response Playbooks]
    J --> K[Simulated Containment]
    K --> L[Incident Resolution]
    L --> M[Reporting and Audit]
```

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Detection Engine | JavaScript |
| Threat Hunting | KQL-style Query Engine |
| Data Storage | Browser LocalStorage |
| Threat Framework | MITRE ATT&CK |
| File Hashing | Web Crypto API |
| Version Control | Git and GitHub |
| Deployment | ChatGPT Sites / Vercel-compatible static hosting |

## Installation

Clone the repository:

```bash
git clone https://github.com/jashuvadanielbethi/soc-ai.git
cd soc-ai
```

Launch the application locally from the project directory:

```bash
python -m http.server 8000 --directory dist
```

Open:

```text
http://localhost:8000
```

## Supported Security Scenarios

- Brute-force authentication attempts
- Suspicious PowerShell activity
- Endpoint malware alerts
- Phishing email reports
- Risky identity sign-ins
- Malicious IP indicator matches

## Deployment

The application can be deployed using Vercel with the following configuration:

- Framework Preset: Other
- Output Directory: dist
- Build Command: Not required

## Security and Ethical Use

This platform is intended for defensive cybersecurity research, SOC analyst training, and educational demonstrations.

Log analysis operates on local or imported data. External integrations and containment actions are simulated. The platform does not execute malware or perform unauthorized security testing.

## Future Enhancements

- Microsoft Defender and Microsoft Entra ID integration
- Wazuh and Sysmon integration
- Real-time log ingestion
- PostgreSQL-based persistent storage
- Role-based access control
- Machine learning-based anomaly detection
- LLM-powered security assistant
- Production SOAR integrations

## Developer

Bethi Jashuva Daniel

[GitHub Profile](https://github.com/jashuvadanielbethi)
