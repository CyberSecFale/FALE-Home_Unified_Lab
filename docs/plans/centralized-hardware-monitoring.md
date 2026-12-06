# Centralized hardware monitoring — implementation and roadmap

**Status:** First-host monitoring, problem/recovery email delivery, and isolated Zabbix database restoration verified; broader rollout and operational hardening remain open.  
**Design and implementation recorded:** December 4, 2026 (America/Chicago).  
**Latest verification:** December 5, 2026 (America/Chicago).

[Latest verification: monitoring, alerts, and database recovery](../case-studies/2026-12-05-beelink-alerts-backup-recovery.md)

[Earlier reliability and storage investigation](../case-studies/2026-12-05-beelink-reliability-storage.md) · [Original deployment](../case-studies/2026-12-04-zabbix-beelink-monitoring.md)

## Objective

Provide a central view of workstation health, temperatures, storage, resource utilization, and service availability. Collection runs independently of the local display. This roadmap records the current acceptance state; earlier case studies preserve their dated checkpoints.

## Current deployment

The Beelink Ubuntu server hosts Zabbix 8.0, PostgreSQL 18, Nginx, PHP-FPM, and Zabbix agent 2 using native packages.

| Target | Verified evidence | Remaining work |
|---|---|---|
| Ubuntu monitoring server | Linux telemetry; CPU, GPU, and NVMe temperatures in Latest data; initial SMART health collection; post-reboot SSH access; portrait login layout; problem/recovery emails; database backup and isolated restore | Thermal thresholds, stale-data handling, complete service rebuild, access review, recurring backups, and independent availability monitoring |
| Linux AI workstation | Earlier workstation recovery documented; used successfully for the isolated Zabbix database restore | Install/configure monitoring; validate CPU and NVIDIA GPU temperatures, NVMe health, and selected services |
| Windows workstation | Used for authenticated LAN and Tailscale SSH checks after the Beelink reboot | Configure agent, secure access, and compatible CPU/GPU sensor providers |
| Intel macOS laptop | Future target identified | Validate availability/resource collection while awake and supported thermal interfaces |

The GPU item collected a scheduled reading, and the existing SMART item supplied the NVMe temperature. Readings had different ages; a one-minute GPU interval does not establish the NVMe polling cadence. Individual readings do not establish a sustained thermal baseline.

Hardware sensor coverage must be validated separately for each operating system. Unsupported or stale data must be distinguishable from a real zero or a healthy measurement.

## Dashboard and alerts

The local Xfce desktop uses a portrait layout, with a terminal above Firefox. A fresh logout/login returned the intended window positions, with Zabbix and the AI-JAKK conversation available as browser tabs. Mouse-operated screenshot capture also works. Earlier checks verified disabled X11 blanking and DPMS; login-screen orientation, idle locking, and dashboard readability remain follow-up work.

A temporary Warning trigger generated an automatic problem email and a recovery email, both confirmed in the business mailbox. The temporary trigger was deleted afterward. The enabled notification action and email configuration were also found in the restored database.

This verifies the selected notification path. Real component-specific thresholds, sustained conditions, recovery thresholds, and stale-data triggers still need review. The SMART template provides built-in triggers, whose broader behavior requires separate validation. Do not intentionally overheat hardware for testing.

## Access and operating controls

The SMART permission fix allows exact discovery/version commands and read commands for the known NVMe drive. The agent continues using its service account. New drives or changed arguments require a deliberate permissions review.

Verified controls and recovery checks:

- Zabbix server startup and dashboard availability passed a controlled reboot.
- Fresh SSH logins succeeded over LAN and Tailscale from a separate workstation after reboot. The initial Tailscale delay remains unexplained; offsite access was not established.
- Administration during email credential setup used an SSH tunnel.
- A private database/configuration backup was copied to a separate computer, with all seven checksums verified on both copies.
- PostgreSQL roles and the Zabbix database were restored into a temporary container with networking disabled. Selected records were checked, source checksums passed again, and the test container and volume were removed.

Remaining acceptance work:

- Confirm default administrator password replacement and appropriate frontend roles.
- Configure browser HTTPS and review firewall/SSH access.
- Configure authenticated, encrypted remote-agent communication.
- Validate approved offsite administration separately.
- Investigate recurring unsafe power interruptions.
- Establish recurring backup scheduling, retention, and a separately protected copy.
- Test a complete Zabbix service rebuild from the backup.
- Monitor database growth and add an independent availability check for a complete monitoring-server outage.

The separate workstation-migration archive restore and external storage qualification remain open. The successful Zabbix database test does not establish either result.

## Implementation and verification tracker

| Phase | Verified evidence | Still required |
|---|---|---|
| Server readiness | Native deployment, service persistence, and controlled-reboot recovery | Power-interruption investigation |
| Monitoring platform | Usable frontend, server and database; database restoration into a separate instance | Complete service rebuild and access review |
| First host | Linux telemetry and available agent | Stale-data handling; remote-agent TLS for future hosts |
| Thermal telemetry | CPU, GPU, and NVMe values in Latest data | Baselines and real component-specific alert thresholds |
| Storage health | Scoped SMART access, discovery, and populated health items | Continued history review and safe trigger validation |
| Local display | Portrait window positioning restored after login; browser tabs and screenshot capture | Dashboard refinement, login-screen orientation, and idle locking |
| Notifications | Automatic Warning problem and recovery emails received; test trigger deleted | Broader production-trigger and severity coverage |
| Backups | Two copies; seven checksums passed; 230 tables restored with roles and selected records checked | Scheduling, retention, separately protected copy, and full service rebuild |
| Additional hosts | Planned; administrative use of other workstations verified | Independent monitoring validation for each platform |
| Documentation | Sanitized verification case study and linked summaries | Record later outcomes with the same evidence limits |

## Next session

Review actual thermal alert thresholds and data freshness before expanding monitoring to more hosts. Plan recurring backups and an independent availability check. Continue the power-interruption investigation and keep external storage changes deferred until qualification. Dashboard refinement remains deferred.

## References

- [Zabbix agent overview](https://www.zabbix.com/documentation/current/en/manual/concepts/agent)
- [Zabbix encryption and security](https://www.zabbix.com/documentation/current/en/manual/security)
- [SMART integration](https://www.zabbix.com/integrations/smart)
- [PostgreSQL 18 backup tools](https://www.postgresql.org/docs/18/app-pgdump.html)
