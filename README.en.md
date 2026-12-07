# Matheus Silva

**Infrastructure, Security and Telecom** · SIEM and Fortinet · Active Directory · Google Cloud · Applied AI

[![LinkedIn](https://img.shields.io/badge/LinkedIn-matheus--s--ti-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/matheus-s-ti)
[![Credly](https://img.shields.io/badge/Credly-certifications-FF6B00?style=flat-square&logo=credly&logoColor=white)](https://www.credly.com/users/matheus-silva.9791122a)
[![Email](https://img.shields.io/badge/Email-contact-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:matheus.silva.gcp@gmail.com)
[![Português](https://img.shields.io/badge/README-Português-555555?style=flat-square)](README.md)

I have worked in IT since 2014, keeping servers, networks and phone systems running in production. I managed Active Directory for a contact center with about 2,000 workstations, and today I work as a Tier 2 telecom and VoIP analyst, handling about 500 tickets a month.

Beyond the tickets, I built the tools the NOC uses every day: WhatsApp alerts, a knowledge base with a log analyzer, a test softphone and the server that runs it all. Below are those projects and my infrastructure, security and cloud labs.

---

| 12 years | ~2,000 | ~500 / month | 4 tools | 17 labs |
| :---: | :---: | :---: | :---: | :---: |
| in IT, since 2014 | workstations in AD (contact center) | Tier 2 telecom and VoIP tickets | built for the NOC | Microsoft and Google Cloud |

---

## Work projects

Tools I built from scratch for the NOC of the telecom carrier where I work. The code is internal; this section covers what each one delivers.

### NOC alerts on WhatsApp

> **Result:** the team learns about an interconnection outage on their phones right away, without watching the dashboard.

- Wired Grafana alerts to a Python webhook that sends messages through the Evolution API
- Each ticket follow-up goes straight to whoever opened it
- Deduplicated, so the same alert never arrives twice; nothing exposed to the internet

`Grafana` `Python` `Webhook` `Docker` `Evolution API` `Debian`

### Knowledge base and log analyzer

> **Result:** the team's cases, procedures and notices in one place, plus an analyzer that separates what the log shows from diagnostic guesses.

- Web app in Python (Starlette) with SQLite, reachable only from the company network
- Covered by 76 automated tests

`Python` `Starlette` `JavaScript` `SQLite` `Automated tests` `Debian 12`

### NOC Phone

> **Result:** call and audio-quality tests run straight from the softphone, without manual packet captures.

- Desktop softphone written from scratch in C++17 with Qt 6 and PJSIP
- Jitter and packet-loss charts; portable Windows build

`C++17` `Qt 6` `PJSIP` `Git`

### Automation Linux server

> **Result:** a single, locked-down home for the tools above.

- Debian 12 with services in Docker containers
- Firewall with IP and port rules, SSH for admin access, nothing published outside the company network

`Debian 12` `Docker` `Firewall` `SSH`

---

## Labs and personal projects

Built from scratch in my own environment, each backed by evidence of every run.

### [soc-blue-team-labs](https://github.com/matheuslab-bit/soc-blue-team-labs)

> **Highlight:** every investigated case is closed with an incident report, timeline and MITRE ATT&CK mapping, like a real SOC.

A miniature SOC on Hyper-V: Windows with Sysmon and Linux shipping logs to Wazuh, with custom detection rules.

`Wazuh (SIEM)` `Sysmon` `Windows Event Log` `Detection rules` `MITRE ATT&CK` `Alert triage` `Incident response`

### [microsoft-infra-labs](https://github.com/matheuslab-bit/microsoft-infra-labs)

> **Highlight:** a whole corporate Microsoft environment across 10 labs, automated with PowerShell.

Active Directory, Group Policy, file server, backups with tested restores, monitoring and FortiGate segmentation, plus the scripts and runbooks I use day to day.

`Active Directory` `Group Policy` `DNS` `DHCP` `File server` `Backups with tested restores` `Zabbix` `Grafana` `FortiGate`

### [google-cloud-portfolio](https://github.com/matheuslab-bit/google-cloud-portfolio)

> **Highlight:** 7 labs provisioned with Terraform, including a VM with no public IP and keyless CI.

Each lab was applied to my own Google Cloud project and has a documented test.

`VPC` `Private VM via IAP` `Remote state` `Alerts and budget` `Cloud Run` `Keyless CI` `Cloud NAT`

### Local AI lab

> **Highlight:** an LLM running offline on my own computer, wired to an agent that gets tasks done.

Gemma 4 served by LM Studio and connected to the OpenClaw agent, which reads files, runs commands and automates tasks. I also tried larger models with llama.cpp to see where my hardware tops out.

`Local LLM` `Gemma 4` `LM Studio` `llama.cpp` `OpenClaw` `Self-hosted n8n`

---

## Certifications

<p align="center">
  <a href="https://www.credly.com/badges/d7a18f9a-feba-4501-8497-ea1139e4c540/public_url"><img src="https://images.credly.com/images/7ca06297-1543-4ed2-b9fc-7f0af8635700/blob" width="100" alt="Fortinet NSE 3" title="Fortinet NSE 3"></a>
  <a href="https://www.credly.com/badges/c3e1afaf-12c9-42da-96c3-9af8376e771e/public_url"><img src="https://images.credly.com/images/453a3ef3-b400-4840-91b1-2f1f5157e015/blob" width="100" alt="FortiGate 7.6 Operator" title="FortiGate 7.6 Operator"></a>
  <a href="https://www.credly.com/badges/731c2073-637e-4058-bad1-660351be848d/public_url"><img src="https://images.credly.com/images/a30952f3-f354-4233-b02a-690ffe95d190/blob" width="100" alt="Fortinet NSE 2" title="Fortinet NSE 2"></a>
  <a href="https://www.credly.com/badges/5aa06903-7ab5-4eba-bcde-f6eb7dfcbe8a/public_url"><img src="https://images.credly.com/images/4fc5467f-f84d-43e6-b823-13b6be3e80f6/blob" width="100" alt="Introduction to the Next Generation Firewall" title="Introduction to the Next Generation Firewall"></a>
  <a href="https://www.credly.com/badges/fa65633c-3712-45e4-a09b-f343c6ad8e16/public_url"><img src="https://images.credly.com/images/0dc7965b-8507-4312-9c12-1add6c50fa49/blob" width="100" alt="Fortinet NSE 1" title="Fortinet NSE 1"></a>
  <a href="https://www.credly.com/badges/f7c92404-5bda-463d-a33c-ae4c5fc6f559/public_url"><img src="https://images.credly.com/images/86f2702d-4c21-4d3a-af71-f581a9e62e12/blob" width="100" alt="Cybersecurity and Cloud Fundamentals" title="Cybersecurity and Cloud Fundamentals"></a>
  <a href="https://www.credly.com/badges/7e325f73-821e-4aa7-880e-a520a6428fed/public_url"><img src="https://images.credly.com/images/d9e8d66f-bd2d-4776-98d9-8be75d83f393/image.png" width="100" alt="PMI Project Management Fundamentals" title="PMI Project Management Fundamentals"></a>
</p>

<p align="center">
  <a href="https://learn.microsoft.com/api/credentials/share/en-us/MatheusSilva-9260/B75E14075783E890?sharingId=2BF0BCB306789A2F"><img src="https://img.shields.io/badge/Microsoft_Applied_Skills-Microsoft_Entra_ID-0078D4?style=for-the-badge&logo=microsoft&logoColor=white" alt="Microsoft Applied Skills: Microsoft Entra ID"></a>
</p>

| Issuer | Certification | Year |
| --- | --- | :---: |
| Fortinet | **NSE 3** · FortiGate 7.6 Operator | 2026 |
| Fortinet | **NSE 2** · Next Generation Firewall | 2026 |
| Fortinet | **NSE 1** · Cybersecurity and Cloud Fundamentals | 2026 |
| Microsoft | **[Applied Skills](https://learn.microsoft.com/api/credentials/share/en-us/MatheusSilva-9260/B75E14075783E890?sharingId=2BF0BCB306789A2F)** · Identities and access with Microsoft Entra ID | 2026 |
| PMI | **Project Management Fundamentals** · Predictive | 2026 |

---

## How I work

| | |
| --- | --- |
| **Automation** | Repetitive tasks become scripts. Configurations are documented, with a history of every change. |
| **Tested backups** | A backup only counts after a successful restore. |
| **Safe changes** | Every change has a rollback plan and documentation for whoever takes over. |
| **Root cause** | A ticket closes when the problem is fixed at the source, not when the symptom goes away. |
| **Evidence** | In my labs, every completed step is recorded: screenshot, log or command output. |
| **AI as a helper** | I use AI assistants to speed up code and docs. Architecture, testing and validation stay with me. |

---

## Tech stack

| Area | What I use |
| --- | --- |
| **Operating systems** | Windows Server, Windows 10/11, Linux (Debian, Ubuntu) |
| **Virtualization** | Hyper-V: VM lifecycle, checkpoints and backup |
| **Identity and services** | Active Directory, Group Policy, DNS, DHCP and group-based file shares |
| **Networking and security** | TCP/IP, VLAN, VPN, FortiGate, managed switches, access with no public IP (IAP) |
| **Monitoring** | Zabbix, PRTG and Grafana, with email alerts |
| **Telecom** | SIP and VoIP, voice quality troubleshooting |
| **Cloud** | Google Cloud: VPC, Compute Engine, Cloud Storage, Cloud Run, IAM, Monitoring |
| **Automation** | PowerShell, Terraform, JavaScript (Node.js), Bash, Python, Docker and GitHub Actions |
| **Applied AI** | Local LLM (Gemma 4 on LM Studio, llama.cpp), OpenClaw agent, self-hosted n8n |

---

## Currently learning

- Microsoft Applied Skills **Defend against cyberthreats with Microsoft Defender XDR**
- Security: **SC-900**, **SC-200 (Security Operations Analyst)** and **CompTIA Security+**
- Fortinet **NSE 4 – FortiOS Administrator**
- Oracle **OCI Foundations Associate**: course done, exam next
- AI: **Azure AI Fundamentals (AI-901)**, then **AI-103 (Azure AI Apps and Agents Developer)**
- Google Cloud **Associate Cloud Engineer (ACE)** and **ITIL 4 Foundation**
- Windows Server auditing: time sync, audit policy and access reviews
- Running the Microsoft labs on Hyper-V and recording the evidence for each one
- Blue Team: detection and incident investigation with Wazuh, one case at a time in [soc-blue-team-labs](https://github.com/matheuslab-bit/soc-blue-team-labs)

---

Happy to talk infrastructure, telecom and automation. Find me on [LinkedIn](https://linkedin.com/in/matheus-s-ti) or by [email](mailto:matheus.silva.gcp@gmail.com).
