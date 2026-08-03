<div align="center">

# ☁️ Cloud Threat Detection Lab

### Cloud Detection Engineering • Threat Hunting • Microsoft Sentinel

[![Microsoft Sentinel](https://img.shields.io/badge/Microsoft-Sentinel-0078D4?logo=microsoft&logoColor=white)]()
[![Azure](https://img.shields.io/badge/Microsoft-Azure-0089D6?logo=microsoftazure&logoColor=white)]()
[![Microsoft Entra ID](https://img.shields.io/badge/Microsoft-Entra%20ID-5C2D91)]()
[![Azure Monitor](https://img.shields.io/badge/Azure-Monitor-0078D4)]()
[![KQL](https://img.shields.io/badge/KQL-Kusto-blueviolet)]()
[![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-red)]()
[![Threat Hunting](https://img.shields.io/badge/Threat-Hunting-critical)]()
[![Detection Engineering](https://img.shields.io/badge/Detection-Engineering-success)]()
[![License](https://img.shields.io/badge/License-MIT-green)]()

*A hands-on cloud security lab focused on Microsoft Sentinel, Azure Monitor, KQL, Threat Hunting, and Detection Engineering.*

</div>

---

# 📖 Project Overview

The **Cloud Threat Detection Lab** is a practical cloud Detection Engineering project designed to simulate modern cloud security operations using the Microsoft security ecosystem.

The lab focuses on building practical skills in:

- Microsoft Sentinel
- Azure Monitor
- Azure Log Analytics
- Microsoft Entra ID
- Kusto Query Language (KQL)
- Threat Hunting
- Detection Engineering
- Incident Investigation
- MITRE ATT&CK Mapping

The goal is to develop the same workflow used by Security Operations Centers (SOCs) and Detection Engineering teams to detect, investigate, and respond to cloud-based threats.

---

# 🎯 Project Objectives

- Deploy Microsoft Sentinel
- Configure Azure Log Analytics
- Connect cloud telemetry sources
- Develop KQL detection queries
- Build Microsoft Sentinel Analytics Rules
- Perform cloud threat hunting
- Investigate security incidents
- Map detections to MITRE ATT&CK
- Document investigations through professional case studies

---

# 🏗️ Cloud Architecture

```text
                     Cloud Activity
                           │
                           ▼
                 Microsoft Entra ID
                           │
                           ▼
                  Azure Activity Logs
                           │
                           ▼
              Azure Log Analytics Workspace
                           │
                           ▼
                Microsoft Sentinel (SIEM)
                           │
          ┌────────────────┴────────────────┐
          ▼                                 ▼
   Threat Hunting                 Detection Engineering
          ▼                                 ▼
 Investigation                 KQL + Analytics Rules
          └────────────────┬────────────────┘
                           ▼
                 Incident Investigation
                           │
                           ▼
                 MITRE ATT&CK Mapping
```

---

# 🔄 Detection Engineering Workflow

```text
Cloud Activity

↓

Telemetry Collection

↓

Log Analytics

↓

Threat Hunting

↓

Detection Engineering

↓

Analytics Rules

↓

Incident Investigation

↓

MITRE ATT&CK Mapping

↓

Documentation
```

---

# ☁️ Technologies Used

| Category | Technologies |
|----------|--------------|
| SIEM | Microsoft Sentinel |
| Cloud Platform | Microsoft Azure |
| Identity | Microsoft Entra ID |
| Logging | Azure Monitor |
| Log Storage | Log Analytics Workspace |
| Query Language | KQL |
| Detection | Sentinel Analytics Rules |
| Framework | MITRE ATT&CK |
| Automation | PowerShell / Azure CLI *(planned)* |
| Version Control | Git & GitHub |

---

# 🧠 Skills Demonstrated

- Cloud Detection Engineering
- Threat Hunting
- Microsoft Sentinel
- Azure Monitor
- Microsoft Entra ID
- Azure Log Analytics
- Kusto Query Language (KQL)
- Incident Investigation
- MITRE ATT&CK Mapping
- Security Documentation
- Detection Validation
- SIEM Operations

---

# 📂 Repository Structure

```text
Cloud-Threat-Detection-Lab/
│
├── architecture/
│
├── detections/
│   ├── analytics-rules/
│   ├── kql/
│   ├── mitre/
│   └── scheduled-rules/
│
├── hunting/
│
├── case-studies/
│
├── playbooks/
│
├── workbooks/
│
├── scripts/
│
├── screenshots/
│
├── references/
│
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── ROADMAP.md
├── SECURITY.md
└── README.md
```

---

# 🔍 Threat Hunting

This project will include investigations for:

- Impossible Travel
- Password Spray
- Brute Force Attempts
- MFA Failures
- New Global Administrator
- Suspicious Azure Activity
- Risky Sign-ins
- Suspicious PowerShell
- Cloud Account Discovery

---

# 🚨 Detection Engineering

## KQL Queries

This repository will include KQL detections for:

- Failed Sign-ins
- Successful Sign-ins
- Impossible Travel
- Password Spray
- Privilege Escalation
- Azure Activity
- Microsoft Entra ID Audit Logs
- Cloud Account Enumeration

---

## Analytics Rules

Custom Microsoft Sentinel rules for:

- Multiple Failed Logins
- Impossible Travel
- Password Spray
- Suspicious Sign-ins
- Privileged Role Assignment
- New Global Administrator
- High-Risk Users

---

# 🎯 MITRE ATT&CK Coverage

| Technique ID | Technique | Status |
|--------------|-----------|--------|
| T1110 | Brute Force | ⬜ Planned |
| T1078 | Valid Accounts | ⬜ Planned |
| T1098 | Account Manipulation | ⬜ Planned |
| T1078.004 | Cloud Accounts | ⬜ Planned |
| T1087 | Account Discovery | ⬜ Planned |

---

# 📄 Case Studies

Professional investigation reports will include:

- CS-001 – Impossible Travel Investigation
- CS-002 – Password Spray Detection
- CS-003 – Privileged Role Escalation
- CS-004 – MFA Fatigue Investigation
- CS-005 – Azure Activity Investigation

Each case study documents:

- Attack Scenario
- Investigation
- Timeline
- Evidence
- KQL Queries
- MITRE Mapping
- Lessons Learned

---

# 📊 Skills Matrix

| Skill | Status |
|---------|:------:|
| Microsoft Sentinel | 🚧 |
| Azure Monitor | 🚧 |
| Azure Log Analytics | 🚧 |
| Microsoft Entra ID | 🚧 |
| Threat Hunting | 🚧 |
| Detection Engineering | 🚧 |
| KQL | 🚧 |
| Incident Investigation | 🚧 |
| MITRE ATT&CK | 🚧 |

---

# 🛣️ Roadmap

## Phase 1 – Azure Foundation
- [ ] Azure Subscription
- [ ] Resource Group
- [ ] Log Analytics Workspace
- [ ] Microsoft Sentinel

## Phase 2 – Data Collection
- [ ] Azure Activity Logs
- [ ] Entra ID Logs
- [ ] Security Events
- [ ] Data Connectors

## Phase 3 – Detection Engineering
- [ ] KQL Queries
- [ ] Analytics Rules
- [ ] Detection Validation

## Phase 4 – Threat Hunting
- [ ] Hunting Queries
- [ ] Investigation Playbooks
- [ ] Incident Timelines

## Phase 5 – Documentation
- [ ] Case Studies
- [ ] Architecture Diagrams
- [ ] Screenshots
- [ ] Lessons Learned

---

# 🚀 Future Improvements

- Microsoft Defender XDR Integration
- Azure Automation Runbooks
- Logic Apps Playbooks
- Detection-as-Code
- GitHub Actions CI/CD
- AI-Assisted Detection Engineering
- Purple Team Validation
- Automated Threat Hunting

---

# 📚 References

- Microsoft Learn
- Microsoft Sentinel Documentation
- Azure Monitor Documentation
- MITRE ATT&CK Framework
- Microsoft Security Blog
- KQL Documentation

---

# 👨‍💻 Author

**Jose van Schalkwyk**

Aspiring Detection Engineer | Threat Hunter | Purple Team Practitioner

### Current Learning Focus

- Cloud Detection Engineering
- Microsoft Sentinel
- Microsoft Azure
- Threat Hunting
- Detection-as-Code
- Purple Teaming
- AI for Cyber Defense

---

# 🤝 Connect With Me

- **LinkedIn:** https://linkedin.com/in/yourprofile
- **GitHub:** https://github.com/yourusername

---

# ⚠️ Disclaimer

This project is conducted in a personal Azure lab environment for educational and defensive cybersecurity purposes only. All configurations, detections, and investigations are performed within authorized cloud resources.

---

## ⭐ If you find this project useful, consider giving it a star!
