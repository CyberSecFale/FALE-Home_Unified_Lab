# FALE Home Unified Lab

### FALE Network Solutions | Operation LENNY

**Enterprise-Inspired IT Infrastructure | Cybersecurity | Systems Administration | AI Integration | Disaster Recovery**

![Status](https://img.shields.io/badge/Infrastructure-Operational-brightgreen)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-E95420)
![Docker](https://img.shields.io/badge/Containers-Docker-2496ED)
![Zabbix](https://img.shields.io/badge/Monitoring-Zabbix-D40000)
![Restic](https://img.shields.io/badge/Backup-Restic-blue)
![Security](https://img.shields.io/badge/Security-Continuous_Improvement-green)

---

## Project Overview

The FALE Home Unified Lab is an evolving, hands-on IT infrastructure environment developed and maintained by Bobby Falero, founder of FALE Network Solutions.

Originally established as a cybersecurity and enterprise supply chain simulation lab, the environment has evolved into a multi-system infrastructure supporting:

- Linux and Windows systems administration
- Network infrastructure and troubleshooting
- Centralized monitoring and observability
- Secure cross-platform remote administration
- Containerized applications
- Local artificial intelligence workloads
- Encrypted off-site cloud backups
- Disaster recovery and integrity verification
- Technical documentation and operational procedures

The lab serves as both an operational environment and a professional technical portfolio, demonstrating practical implementation, troubleshooting, security-conscious architecture, and documented recovery procedures.

**Website:** [FALE Network Solutions](https://falenetwork.com)

---

## Remote Visual Monitoring & Two-Way Audio

**December 26, 2026 — Dual-camera image delivery verified.**

I configured a private, on-demand camera dashboard on LENNY and verified two simultaneous camera views on MACKIE through an authenticated SSH tunnel. No public camera exposure or additional hardware purchase was required for this deployment.

| Capability | Status |
|---|---|
| Private camera dashboard and SSH transport | Verified |
| Camera 1 and Camera 2 simultaneous image delivery | Verified |
| Extended playback and recovery testing | Pending |
| On-demand microphone listening and push-to-talk | Proposed |
| CW001 camera integration | Pending |

[Read the visual engineering case study](docs/case-studies/2026-12-26-remote-visual-monitoring.md) — architecture, troubleshooting, verification, privacy controls and audio roadmap.

---

## Earlier operational milestone — December 11, 2026

**Business application archive recovery — PASS (100% verified).** A working client deployment was preserved, securely transferred to a secondary server, backed up offsite with Restic and restored in four seconds. Both selected files verified and original, staged and restored SHA-256 fingerprints matched. [Read the case study](docs/case-studies/2026-12-11-business-application-disaster-recovery.md). Isolated application redeployment remains a separate objective.

### December 11 — Second Shift: SAMMY–LZ4

**Working mobile AI proof of concept.** Secure 5G monitoring and private local AI access, two-way voice, and mobile-to-desktop shared conversation history verified. [Read the standalone Second Shift report](https://github.com/CyberSecFale/Lenny-AI-Workstation/blob/main/docs/sammy-lz4/reports/2026-12-11-second-shift.md). Native app development, automatic handoff and production reliability remain pending.

### December 10 infrastructure milestones

Two connected incidents demonstrate the transition from infrastructure deployment to live NOC operations: [browser memory optimization](docs/case-studies/2026-12-10-browser-memory-optimization.md) and [NVIDIA driver remediation and controlled recovery](docs/case-studies/2026-12-10-nvidia-driver-recovery.md). Used RAM fell from 22 to 8.1 GiB before reboot; after the controlled restart the driver mismatch was resolved, monitored services resumed, and the operator confirmed normal responsiveness. [Daily engineering log](docs/daily-logs/2026-12-10.md).

## Featured Engineering Accomplishment

### Centralized Encrypted Cloud Backup & Disaster Recovery

**December 8, 2026**

Successfully implemented and validated a centralized backup and recovery workflow using Linux, SSH, Rsync, Restic, and Hetzner cloud storage.

| Metric | Verified Result |
|---|---:|
| Regular files backed up | 9,812 |
| Original backup size | 371.997 MiB |
| Additional cloud storage consumed | 130.888 MiB |
| Storage reduction | 64.8% |
| Backup duration | 1 minute, 50 seconds |
| Restoration duration | 13 seconds |
| Files verified | 9,812 / 9,812 |
| Checksum discrepancies | 0 |
| File-level recovery verification | PASS |

[Read the complete technical case study](docs/case-studies/2026-12-08-project-cloud-backup-recovery.md)

---

## Infrastructure Architecture

```mermaid
flowchart TD
    A[FALE Home Unified Lab]

    A --> B[LENNY - AI and Development]
    A --> C[CW-NODE01 - Infrastructure Server]
    A --> D[CW001 - Windows Workstation]
    A --> E[Portable Administration]

    E --> F[Mackie - macOS]
    E --> G[Chromie - ChromeOS]

    C --> H[Zabbix Monitoring]
    C --> I[PostgreSQL]
    C --> J[Private Backup Staging]

    B -->|SSH and Rsync| J
    J --> K[Restic Encryption]
    K --> L[Hetzner Cloud Storage]
    L --> M[Isolated Recovery Testing]
```

*Logical infrastructure and backup workflow. Sensitive network addressing and security configurations are intentionally excluded.*

---

## Core Infrastructure

<details>
<summary><strong>Click to expand — Systems and Infrastructure</strong></summary>

<br>

| System | Operating System | Primary Role |
|---|---|---|
| LENNY | Ubuntu Linux | AI workstation, development and containerized applications |
| CW-NODE01 | Ubuntu Linux | Centralized monitoring and backup server |
| CW001 | Windows 11 | Windows administration and secondary workstation |
| Mackie | macOS | Portable administration |
| Chromie | ChromeOS / Linux | FNS Mobile NOC Terminal (designated); remote monitoring and administration |
| Flint 2 | OpenWrt-based firmware | Network infrastructure |
| Hetzner Storage Box | Cloud storage | Encrypted off-site backup and recovery |

</details>

---

## Technology Stack

<details>
<summary><strong>Click to expand — Technologies and Technical Skills</strong></summary>

<br>

| Category | Technologies |
|---|---|
| Operating Systems | Ubuntu, Windows, macOS, ChromeOS, Kali Linux |
| Networking | Ethernet, TCP/IP, SSH, Tailscale |
| Monitoring | Zabbix, Zabbix Agent 2, hardware telemetry |
| Containers | Docker, Docker Compose, Nginx |
| Databases | PostgreSQL, MariaDB |
| Backup and Recovery | Restic, Rsync, SFTP, SHA-256 |
| Artificial Intelligence | LM Studio, Open WebUI, local LLMs |
| Development | Python, Bash, Git, GitHub |
| Security | UFW, firewall policies, access controls, encryption |
| Documentation | Markdown, Mermaid, technical reports, SOPs |
| Project Management | GitHub, Jira |

</details>

---

## Verified Engineering Milestones

<details open>
<summary><strong>Click to expand or collapse — Infrastructure Status</strong></summary>

<br>

| Engineering Milestone | Status |
|---|---|
| Multi-system home lab deployment | Operational |
| Centralized Zabbix monitoring | Operational |
| Server hardware temperature monitoring | Verified |
| Cross-platform secure remote administration | Mobile SSH and Zabbix verified; ChromeOS native routing issue remains open |
| Gigabit network infrastructure | Verified |
| Encrypted off-site backup infrastructure | Operational |
| End-to-end backup and recovery pipeline | Verified |
| Project file restoration — 9,812 files | Passed |
| PostgreSQL isolated restoration | Verified |
| Local AI environment | Operational |
| Automated backup scheduling | Planned |
| Business application archive recovery — 2/2 files | Passed (100%) |
| Complete application-level disaster recovery | Isolated redeployment pending |
| Expanded centralized host monitoring | LENNY and CW-NODE01 available; further hosts pending |

*Status reflects documented testing and implementation as of December 11, 2026.*

</details>

---

## Engineering Case Studies

### Backup & Disaster Recovery

<details>
<summary><strong>Click to expand — Backup, Storage and Recovery</strong></summary>

<br>

| Case Study | Technical Focus |
|---|---|
| [Business application archive recovery](docs/case-studies/2026-12-11-business-application-disaster-recovery.md) | Live deployment preservation, encrypted offsite recovery and 100% file verification |
| [Centralized encrypted project backup and recovery](docs/case-studies/2026-12-08-project-cloud-backup-recovery.md) | Production project file backup and verified recovery |
| [Encrypted cloud backup and recovery](docs/case-studies/2026-12-07-cloud-backup-recovery.md) | Restic repository initialization, encryption and test restoration |
| [Beelink monitoring, email alerts and database recovery](docs/case-studies/2026-12-05-beelink-alerts-backup-recovery.md) | PostgreSQL backup and isolated restoration |
| [Beelink reliability, service recovery and storage qualification](docs/case-studies/2026-12-05-beelink-reliability-storage.md) | Storage health and controlled service recovery |

### Validated Backup Workflow

```mermaid
flowchart TD
    A[LENNY - Original Data]
    A -->|Encrypted SSH and Rsync| B[CW-NODE01 - Private Staging]
    B --> C[Checksum Verification]
    C --> D[Restic Encrypted Backup]
    D --> E[Hetzner Off-site Storage]
    E --> F[Isolated Restoration]
    F --> G[File Integrity Verification]
    G --> H[Recovery Validation]
```

Three copies across separate systems, including an off-site copy, establish the foundation of a 3-2-1 backup strategy. Media diversity, immutable retention, and complete application recovery remain additional objectives.

</details>

### Network Infrastructure & Security

<details>
<summary><strong>Click to expand — Networking and Secure Remote Access</strong></summary>

<br>

| Case Study | Technical Focus |
|---|---|
| [Linux Ethernet receive-drop analysis and protocol-level diagnostic validation](docs/case-studies/2026-12-09-linux-ethernet-receive-drop-analysis.md) | Layer 2 packet analysis, controlled experimentation and counter correlation |
| [ISP escalation and third-party diagnostic validation](docs/case-studies/2026-12-09-spectrum-isp-escalation.md) | Network incident triage, Spectrum SCOPE findings, vendor escalation and monitoring roadmap |
| [Mobile remote access revalidation](docs/case-studies/2026-12-09-mobile-remote-access-validation.md) | Two mobile hotspots, ChromeOS SSH proxy, Zabbix and security audit |
| [Network repair and controlled service recovery](docs/case-studies/2026-12-07-network-service-recovery.md) | Ethernet repair, firewall configuration and service verification |
| [Network topology audit](docs/case-studies/2026-12-07-network-topology-audit.md) | Physical network tracing and negotiated link speeds |
| [Cross-platform remote administration and secure monitoring](docs/case-studies/2026-12-06-cross-platform-remote-administration.md) | macOS, ChromeOS, SSH and Tailscale |
| [Directional SSH access incident](docs/case-studies/2026-12-05-tailnet-ssh-resolution.md) | Packet diagnostics and least-privilege remediation |
| [Beelink display recovery and Chromebook SSH troubleshooting](docs/case-studies/2026-12-04-beelink-display-ssh-recovery.md) | Connectivity troubleshooting and authenticated access |

</details>

### Monitoring & Observability

<details>
<summary><strong>Click to expand — Zabbix and Infrastructure Monitoring</strong></summary>

<br>

| Case Study | Technical Focus |
|---|---|
| [Browser memory optimization and Zabbix alert triage](docs/case-studies/2026-12-10-browser-memory-optimization.md) | Resource pressure analysis and controlled application isolation |
| [NVIDIA driver remediation and infrastructure recovery](docs/case-studies/2026-12-10-nvidia-driver-recovery.md) | Independent restart detection and service validation |
| [LENNY monitoring expansion and Ethernet diagnostic validation](docs/case-studies/2026-12-09-linux-ethernet-receive-drop-analysis.md) | Agent version alignment, discovery recovery and network baseline |
| [Zabbix deployment and Beelink hardware monitoring](docs/case-studies/2026-12-04-zabbix-beelink-monitoring.md) | Native monitoring installation and hardware telemetry |
| [Beelink local monitoring console](docs/case-studies/2026-12-05-beelink-local-monitoring-console.md) | Xfce desktop, monitoring dashboard and local administration |
| [Monitoring, email alerts and database recovery](docs/case-studies/2026-12-05-beelink-alerts-backup-recovery.md) | Alerts, CPU/GPU/NVMe monitoring and database recovery |
| [Centralized hardware monitoring roadmap](docs/plans/centralized-hardware-monitoring.md) | Monitoring expansion and implementation planning |

### Monitoring Objectives

- CPU temperature
- GPU temperature
- NVMe temperature and storage health
- Memory utilization
- Disk utilization
- Network availability
- Service availability
- Email problem and recovery notifications
- Centralized dashboard visualization

Monitoring coverage and alert validation are being expanded progressively.

</details>

### Systems Administration & Deployment

<details>
<summary><strong>Click to expand — Deployment and Systems Administration</strong></summary>

<br>

| Case Study | Technical Focus |
|---|---|
| [NVIDIA driver remediation and controlled restart](docs/case-studies/2026-12-10-nvidia-driver-recovery.md) | Kernel maintenance, driver alignment and user acceptance |
| [Browser memory optimization](docs/case-studies/2026-12-10-browser-memory-optimization.md) | Linux diagnostics and resource recovery |
| [Home lab deployment and portable administration](docs/case-studies/2026-12-04-home-lab-deployment.md) | Physical infrastructure deployment and portable access |
| [Beelink reliability and storage qualification](docs/case-studies/2026-12-05-beelink-reliability-storage.md) | Controlled reboot and service recovery |
| [Network repair and controlled service recovery](docs/case-studies/2026-12-07-network-service-recovery.md) | Kernel maintenance and application recovery |

</details>

---

## Artificial Intelligence Ecosystem

<details>
<summary><strong>Click to expand — Local AI and Future Agent Integration</strong></summary>

<br>

The FALE Home Unified Lab also supports an evolving local artificial intelligence environment centered around the LENNY workstation.

### Current Technologies

- LM Studio
- Open WebUI
- Local large language models
- GPU-accelerated AI inference
- Docker-based AI application deployment
- AI-assisted development and documentation

### AI Development & Research

- Local AI assistants
- Knowledge management
- AI-assisted programming
- Multi-agent collaboration
- Hybrid local and cloud computing
- Agent Stage / LZ4 research

Future agent integrations remain research objectives and are not represented as completed deployments.

### Dedicated AI Repository

[Lenny-AI-Workstation](https://github.com/CyberSecFale/Lenny-AI-Workstation)

</details>

---

## Daily Engineering Logs

<details>
<summary><strong>Click to expand — Chronological Engineering Records</strong></summary>

<br>

### December 2026

| Date | Engineering Record |
|---|---|
| December 30, 2026 | [Event recording with audio and a mobile notification test](docs/daily-logs/2026-12-30.md) |
| December 18–19, 2026 | [Backup recovery, encrypted storage and NOC engineering](docs/daily-logs/2026-12-18.md) |
| December 17, 2026 | [Second Shift — Investigating an incomplete Windows backup](docs/daily-logs/2026-12-17.md) |
| December 16–17, 2026 | [NOC monitoring, automatic printing and backup verification](docs/daily-logs/2026-12-16.md) |
| December 15–16, 2026 | [Second Shift — GitHub traffic, repair intake and manual print verification](docs/daily-logs/2026-12-15.md) |
| December 11, 2026 | [Recovery documentation, stakeholder review and Second Shift mobile AI integration](docs/daily-logs/2026-12-11.md) |
| December 10, 2026 | [Browser memory optimization, NVIDIA recovery and evening archive recovery](docs/daily-logs/2026-12-10.md) |
| December 9, 2026 | [Mobile access, ISP escalation and evening NOC diagnostics](docs/daily-logs/2026-12-09.md) |
| December 8, 2026 | [Centralized backup implementation and recovery verification](docs/daily-logs/2026-12-08.md) |
| December 7, 2026 | [Cloud storage, network repair and infrastructure maintenance](docs/daily-logs/2026-12-07.md) |

Engineering logs document hands-on activities, verified results, troubleshooting, and remaining assignments.

</details>

---

## Standard Operating Procedures

<details>
<summary><strong>Click to expand — Operational Procedures and Implementation Plans</strong></summary>

<br>

| Documentation | Status |
|---|---|
| [Infrastructure health SOP](docs/plans/fns-infrastructure-health-sop.md) | Draft |
| [Centralized hardware monitoring plan](docs/plans/centralized-hardware-monitoring.md) | In progress |
| Automated backup procedures | Planned |
| Disaster recovery procedures | In development |
| Infrastructure maintenance scheduling | Planned |

Procedures are evaluated and refined through practical testing before being classified as operational standards.

</details>

---

## Development Roadmap

<details>
<summary><strong>Click to expand — Current and Future Objectives</strong></summary>

<br>

### Phase 1 — Infrastructure Foundation

- [x] Multi-system lab deployment
- [x] Linux and Windows administration
- [x] Secure SSH connectivity
- [x] Centralized monitoring server
- [x] Gigabit network verification

### Phase 2 — Backup & Disaster Recovery

- [x] Encrypted cloud repository
- [x] Secure workstation-to-server transfer
- [x] Backup integrity verification
- [x] Complete project file recovery
- [ ] Database project backup and recovery
- [ ] Application-level disaster recovery testing
- [ ] Automated backup scheduling
- [ ] Secure unattended authentication
- [ ] Backup retention policies
- [ ] Local staging encryption verification

### Phase 3 — Monitoring & Security

- [x] Zabbix server deployment
- [x] Initial hardware monitoring
- [x] Initial email alert testing
- [ ] Resolve outstanding notification issues
- [ ] Expand monitoring to additional systems
- [ ] Expand WAN monitoring, event correlation and UPS telemetry; validate mobile NOC workflows
- [ ] Review network segmentation
- [ ] Evaluate managed switch infrastructure

### Phase 4 — Automation & AI

- [x] Local AI environment
- [ ] Expanded Python automation
- [ ] Automated infrastructure reporting
- [ ] Hybrid AI computing
- [ ] Multi-agent orchestration
- [ ] Agent Stage / LZ4 research

</details>

---

## Historical Projects

<details>
<summary><strong>Click to expand — Original Cybersecurity and Supply Chain Simulation</strong></summary>

<br>

The FALE Home Unified Lab originally began as an enterprise supply chain simulation and cybersecurity learning environment.

### Original Author Node

Kali Linux with T7 persistent storage running on a Mini PC.

### Original Included Scripts

- **watchman.sh:** Real-time directory monitoring for warehouse file changes.
- **update_lab.sh:** Automated system maintenance and package updates for the Kali node.

### Original Project Management

Task tracking and sprint documentation were managed through Jira and GitHub.

[View original scripts](Scripts/)

These historical projects remain preserved as part of the lab's technical evolution.

</details>

---

## Professional Portfolio

Explore additional FALE Network Solutions and cybersecurity projects:

| Repository | Focus |
|---|---|
| [FALE Home Unified Lab](https://github.com/CyberSecFale/FALE-Home_Unified_Lab) | IT infrastructure, networking, monitoring and disaster recovery |
| [LENNY AI Workstation](https://github.com/CyberSecFale/Lenny-AI-Workstation) | AI workstation, hardware and local AI development |
| [Cybersecurity Portfolio](https://github.com/CyberSecFale/cybersecurity-portfolio) | Cybersecurity education, assessments and technical skills |
| [Cybersecurity Certifications](https://github.com/CyberSecFale/Cybersecurity-Certifications) | Professional training and certifications |
| [CyberSecFale Profile](https://github.com/CyberSecFale) | Central professional portfolio |

---

## Security & Confidentiality

Public documentation is intentionally sanitized to protect:

- Authentication credentials
- Private network addresses
- Sensitive security configurations
- Confidential client information
- Proprietary application data
- Private backup repository details

Technical accomplishments are documented using verified results, sanitized terminal evidence, diagrams, and implementation summaries.

Planned work is distinguished from completed and verified implementations.

---

## Author & Technical Collaboration

**Bobby Falero**

Founder | FALE Network Solutions

Hands-on IT infrastructure development, systems administration, cybersecurity, networking, artificial intelligence integration, and technical problem-solving.

**AI-JAKK**

AI-assisted technical collaboration powered by ChatGPT (OpenAI), supporting research, troubleshooting, implementation planning, and technical documentation.

Physical installations, command execution, configuration changes, and operational verification are performed by Bobby Falero.

---

## Project Philosophy

> Build it. Understand it. Secure it. Test it. Document it.

The FALE Home Unified Lab represents continuous professional development through practical experimentation, measurable results, and responsible infrastructure management.

---

**FALE Network Solutions**

[Website](https://falenetwork.com) |
[GitHub Portfolio](https://github.com/CyberSecFale)

**Operation LENNY | Building Today. Preparing for Tomorrow.**

*Last updated: December 26, 2026*
