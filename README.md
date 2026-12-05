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

- [Zabbix deployment and Beelink hardware monitoring](docs/case-studies/2026-12-04-zabbix-beelink-monitoring.md) — December 4 native installation, CPU temperature collection and NVMe health monitoring verified; GPU item creation, SSD temperature confirmation in the frontend and alert testing remain next.

- [Beelink local monitoring console and session closeout](docs/case-studies/2026-12-05-beelink-local-monitoring-console.md) — December 5 UTC checkpoint: local Xfce desktop, Zabbix/terminal split screen and mouse-operated screenshots verified; login entries configured, persistence tests pending.

- [Beelink reliability, service recovery and storage qualification](docs/case-studies/2026-12-05-beelink-reliability-storage.md) — December 5 controlled reboot and Zabbix startup verified; recurring unsafe interruption remains open; NAS and backup deployment deferred.

## Monitoring implementation and roadmap

- [Centralized hardware monitoring](docs/plans/centralized-hardware-monitoring.md) — first-host deployment is operational; tracks verified telemetry, remaining sensor work, additional hosts, access controls and notification acceptance tests.
