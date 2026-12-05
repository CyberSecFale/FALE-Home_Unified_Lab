# Centralized hardware monitoring — implementation and roadmap

**Status:** First-host deployment operational; broader rollout and alert validation in progress.  
**Design and implementation recorded:** December 4, 2026 (America/Chicago).  
**Latest closeout:** December 5, 2026 (America/Chicago).

[December 5 reliability and storage follow-up](../case-studies/2026-12-05-beelink-reliability-storage.md) — controlled reboot and Zabbix service persistence verified; recurring unsafe shutdown investigation open. This later record supersedes earlier pending reboot checks.

[Deployment case study and resume point](../case-studies/2026-12-04-zabbix-beelink-monitoring.md)

## Objective

Provide a central view of workstation health, thermal conditions, storage, resource utilization and service availability. Collection runs independently of the local display. This record began as a design proposal and now separates the verified Beelink deployment from the remaining rollout.

## Current deployment

The Beelink Ubuntu server hosts Zabbix 8.0, PostgreSQL, Nginx, PHP-FPM and Zabbix agent 2 using native packages. The frontend is accessible on the lab LAN, and the default host named **Zabbix server** represents the Beelink. Agent collection and the database connection use loopback/local paths.

| Target | Verified on December 4 | Remaining work |
|---|---|---|
| Ubuntu monitoring server | Dashboard access; server available; Linux resource telemetry; CPU temperature in Latest data; SMART discovery and initial NVMe health readings | Confirm SSD temperature in the frontend; create the tested GPU item; custom dashboard, notifications and reboot validation |
| Linux AI workstation | Earlier workstation recovery is documented separately | Install/configure monitoring; validate CPU and NVIDIA GPU temperature, NVMe health and selected services |
| Windows workstation | Hardware target identified | Configure agent, secure access and compatible CPU/GPU sensor providers |
| Intel macOS laptop | Future target identified | Validate availability/resource collection while awake and supported thermal interfaces |

The Beelink's GPU sensor test returned 26 °C under the Zabbix account. It is not yet a collecting item. Local SMART output reported 25 °C for the SSD; initial health items are arriving through the SMART template, but its temperature row has not yet been inspected. See the case study for the exact evidence and commands.

Hardware temperature coverage must be validated separately for each operating system. Unsupported or stale data must be distinguishable from a real zero or a healthy measurement.

## Dashboard and alerts

The AOC 27-inch monitor now displays a local Xfce session on the Beelink, with the Zabbix browser on the left and a terminal on the right. Mouse-operated screenshot capture works. Display blanking and DPMS are disabled in the current session, and three login startup entries are enabled. Fresh-login application startup, portrait desktop and disabled DPMS were verified after a controlled reboot; exact window positioning, portrait login and idle locking remain pending. See the [local console closeout](../case-studies/2026-12-05-beelink-local-monitoring-console.md).

The next view should combine CPU, GPU and SSD temperature with host availability and telemetry freshness. Configure custom thresholds after collecting a baseline and reviewing the actual component limits. Use sustained conditions and recovery thresholds, and distinguish planned laptop sleep or maintenance from failures.

The SMART template supplies built-in triggers. No end-to-end notification delivery or problem/recovery test has been completed.

## Access and operating controls

The SMART permission fix allows only exact version/discovery commands and read commands for the known NVMe drive. The main agent continues using its service account. New drives or changed command arguments require a deliberate permissions review.

The following controls remain acceptance work:

- Confirm default administrator password replacement and appropriate frontend roles.
- Configure browser HTTPS and review host firewall/SSH access while preserving existing authorized administration and services.
- Configure authenticated, encrypted communication for remote agents, with access limited to required systems.
- Keep administration private and validate approved offsite access separately.
- Zabbix server startup and dashboard availability passed a controlled reboot; broader recovery and recurring power interruption investigation remain open.
- Define configuration/database backups and perform an isolated restore test.
- Monitor database growth and add an independent availability check, because the monitoring server cannot report its own complete outage.

## Implementation and verification tracker

| Phase | Verified evidence | Still required |
|---|---|---|
| Server readiness | Native deployment completed and services were usable | Controlled reboot passed; recurring unsafe shutdown root cause remains open |
| Monitoring platform | Database import completed; Nginx/PHP checks passed; frontend installed; server reported running | HTTPS/access review, backups and broader recovery checks; Zabbix startup persistence verified |
| First host | Linux agent telemetry and green availability | Stale-data handling and remote-agent TLS for future hosts |
| Thermal telemetry | CPU value in frontend; GPU agent test; SSD temperature in local SMART output | GPU item and explicit SSD frontend temperature confirmation |
| Storage health | Restricted SMART permissions, successful discovery, linked template and populated health items | Review collected history and validate trigger behavior safely |
| Local rack display | Xfce, browser/terminal split screen and screenshot button verified; login entries enabled | Fresh-login execution verified; window placement, portrait login, idle locking and widget review pending |
| Additional hosts | Planned | Independent Windows, Linux workstation and macOS validation; assess Chromebook guest limitations separately |
| Notifications | Planned; template triggers available | Select channel and verify problem/recovery delivery using a safe test |
| Documentation | Deployment case study and public portfolio updated | Record subsequent outcomes without credentials or private identifiers |

Do not intentionally overheat equipment to test an alert. Use a temporary safe threshold or a simulated item and restore the production setting after validation.

## Next session

Start by verifying SSH socket/listener and authenticated remote access for the open interruption incident. Keep external storage deployment deferred. Then inspect SSD temperature in Latest data, add the GPU item and build the combined thermal view. Review the observed package/account-change alerts and validate notifications before adding more hosts.

## References

- [Zabbix agent overview](https://www.zabbix.com/documentation/current/en/manual/concepts/agent)
- [Zabbix encryption and security](https://www.zabbix.com/documentation/current/en/manual/security)
- [SMART integration](https://www.zabbix.com/integrations/smart)
