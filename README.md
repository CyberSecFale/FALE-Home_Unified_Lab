# FALE-Home_Unified_Lab
Unified Cybersecurity Lab tracking via Jira & GitHub | **Author Node: Kali Linux (T7 Persistence) on Mini PC**

This repository contains the automation scripts and documentation for the FALE Enterprise Supply Chain Simulation.

## Included Scripts
* **watchman.sh**: Real-time directory monitoring for warehouse file changes.
* **update_lab.sh**: Automated system maintenance and package updates for the Kali node.

## Project Management
Task tracking and sprint documentation are managed via Jira.

## Infrastructure and administration records

- [Home lab deployment and portable administration](docs/case-studies/2026-12-04-home-lab-deployment.md) — December 3 physical layout and December 4 Chromebook inventory; AOC local console and Chromebook-to-Beelink LAN SSH verified.

- [Beelink display recovery and Chromebook SSH troubleshooting](docs/case-studies/2026-12-04-beelink-display-ssh-recovery.md) — December 4 service-state checks, Wi-Fi network correction, command diagnosis and authenticated remote access; original display cause remains unknown.

- [Zabbix deployment and Beelink hardware monitoring](docs/case-studies/2026-12-04-zabbix-beelink-monitoring.md) — December 4 native installation, CPU temperature collection and NVMe health monitoring verified; initial checkpoint; later temperature and alert verification is recorded below.

- [Beelink local monitoring console and session closeout](docs/case-studies/2026-12-05-beelink-local-monitoring-console.md) — December 5 UTC checkpoint: local Xfce desktop, Zabbix/terminal split screen and mouse-operated screenshots verified; login entries configured at that checkpoint; later portrait login positioning is recorded below.

- [Beelink reliability, service recovery and storage qualification](docs/case-studies/2026-12-05-beelink-reliability-storage.md) — December 5 controlled reboot and Zabbix startup verified; recurring unsafe interruption remains open; external storage and NAS qualification remain deferred.

- [Beelink monitoring, email alerts, and database recovery](docs/case-studies/2026-12-05-beelink-alerts-backup-recovery.md) — December 5 CPU/GPU/NVMe readings, post-reboot SSH, portrait login layout, automatic problem/recovery emails, two backup copies, and isolated PostgreSQL restoration verified; complete service rebuild remains untested.

- [Directional SSH access incident](docs/case-studies/2026-12-05-tailnet-ssh-resolution.md) — December 5 least-privilege remediation, packet diagnostics and bidirectional Linux SSH verification.

- [Cross-platform remote administration and secure monitoring](docs/case-studies/2026-12-06-cross-platform-remote-administration.md) — December 6 ChromeOS and macOS external-network SSH and Zabbix validation, security policy regression testing, audit evidence and visual architecture.

## Monitoring implementation and roadmap

- [Centralized hardware monitoring](docs/plans/centralized-hardware-monitoring.md) — first-host deployment is operational; tracks verified telemetry, alerts and database recovery alongside remaining thresholds, additional hosts, access controls and backup scheduling.

## December 7 engineering records

- [Daily engineering log](docs/daily-logs/2026-12-07.md) — consolidated workday and follow-up assignments.
- [Encrypted cloud backup and recovery](docs/case-studies/2026-12-07-cloud-backup-recovery.md) — test-only snapshot, restore and integrity validation.
- [Network repair and controlled service recovery](docs/case-studies/2026-12-07-network-service-recovery.md) — cable replacement, least-privilege Windows firewall, kernel and application recovery.
- [Network topology audit](docs/case-studies/2026-12-07-network-topology-audit.md) — physical tracing, negotiated speeds and unresolved redundant switch path.
- [Infrastructure health SOP draft](docs/plans/fns-infrastructure-health-sop.md) — reusable checks and automation roadmap, not yet deployed.

## December 8 engineering records

- [Daily engineering log](docs/daily-logs/2026-12-08.md) — health checks, backup execution and next-session priorities.
- [Centralized encrypted project backup and recovery](docs/case-studies/2026-12-08-project-cloud-backup-recovery.md) — 9,812 files restored and verified with no differences; application-level recovery remains pending.
