# Zabbix deployment, CPU temperature and NVMe health monitoring

> **Later verification — December 5 (Central Time):** [Monitoring, alerts, and database recovery](2026-12-05-beelink-alerts-backup-recovery.md) records verified CPU/GPU/NVMe readings, post-reboot SSH, portrait login positioning, problem/recovery emails, and isolated Zabbix database restoration. Pending lists below describe this earlier checkpoint. Power-interruption investigation, external storage qualification, and a complete service rebuild remain open.

**Work date:** December 4, 2026 (America/Chicago)  
**Owner:** Bobby Falero · FALE Network Solutions  
**Status:** Zabbix is running on the Beelink. CPU temperature and initial NVMe health collection are verified. The December 5 UTC follow-up also verifies a local AOC desktop with a dashboard/terminal split screen and mouse-operated screenshots; login persistence, remaining sensor items and notification testing are pending.

[Lab overview](../../README.md) · [Monitoring roadmap](../plans/centralized-hardware-monitoring.md) · [Earlier console and SSH recovery](2026-12-04-beelink-display-ssh-recovery.md)

## Problem and result

The lab needed a central place to observe server availability, resource use, temperatures and storage health. Earlier work restored local console and LAN SSH access to the Beelink; this session used that access to deploy the monitoring platform and validate its first host.

I installed Zabbix using native Ubuntu packages, configured PostgreSQL and the Nginx/PHP frontend, and verified agent data in the dashboard. I then added a CPU temperature item and resolved a SMART permission failure using narrowly scoped sudo rules. The final Latest data view showed the NVMe model, critical-warning status, command exit status and media-error count.

The evidence comes from terminal output and frontend screenshots supplied during the session. Measurements below are individual observations, not a long-term performance baseline.

## Deployment

| Component | Configuration or observed result |
|---|---|
| Host | Beelink mini PC running Ubuntu 26.04.1 LTS |
| Monitoring platform | Zabbix server and frontend 8.0.0, with Zabbix agent 2 |
| Database | PostgreSQL 18; dedicated Zabbix role and database; local database connection |
| Web services | Nginx with PHP 8.5-FPM through a Unix socket |
| Frontend | Browser access on the lab LAN; HTTP on port 8080 |
| Default monitored host | `Zabbix server`, representing the Beelink; agent interface on loopback |
| Existing templates | `Linux by Zabbix agent` and `Zabbix server health` |
| Added template | `SMART by Zabbix agent 2` using passive checks |
| Sensor utilities | lm-sensors and smartmontools 7.5 |
| Display settings | Dark theme; America/Chicago selected during setup, but the later local dashboard showed UTC and needs a clock/widget review |

The initial database-creation command failed because its owner role did not exist. Creating the role first resolved that dependency. The schema import completed with `ON_ERROR_STOP=1` and a final `COMMIT`; querying `dbversion` returned mandatory and optional versions of `8000000`.

The server configuration was backed up before editing database settings. Nginx and PHP-FPM configuration checks passed, and the frontend installer completed. The dashboard reported that the Zabbix server was running and the default host was available. Agent 2 was explicitly enabled and started with systemd. Startup of the complete stack after a controlled reboot has not been tested.

## Distinguishing unavailable features from failures

The default server-health template initially had 11 unsupported internal items. Their error details identified optional processes that had not been started:

- Connector queue, connector manager and connector worker.
- IPMI manager and IPMI poller.
- Java poller.
- Report manager and report writer.
- SNMP trapper.
- VMware collector and VMware cache.

Those 11 items were disabled at the host level because their corresponding features were outside the current deployment. Linux CPU, memory, filesystem and network monitoring continued. The optional checks should be revisited if those features are enabled; this was a response to the specific error messages, not a general policy of disabling unsupported items.

## Temperature validation

| Measurement | Validation path | Observed value | Collection status |
|---|---|---|---|
| CPU Tctl | Agent test, then Latest data | 28.5 °C in the terminal; 28.625 °C in the frontend | Custom item collecting |
| AMD GPU edge | Agent test under the Zabbix account | 26 °C | Test succeeded; item still to be created |
| NVMe temperature | Local `smartctl` health report | 25 °C | SMART template linked; temperature row not yet inspected in the frontend |

The CPU item uses:

| Field | Value |
|---|---|
| Name | BeeLink CPU temperature (Tctl) |
| Type | Zabbix agent |
| Key | `sensor[k10temp-pci-00c3,temp1]` |
| Information type | Numeric (float) |
| Units | °C |
| Update interval | 1 minute |
| History / trends | 31 days / 365 days |

The corresponding successful GPU test was:

```bash
sudo -u zabbix zabbix_agent2 -t 'sensor[amdgpu-pci-6500,temp1]'
```

An exact test of `sensor[nvme-pci-0400,temp1]` returned “Cannot obtain sensor information,” even though local tools could read the drive temperature. The failure was confined to that collection path. SMART integration provided a separate path for drive health and temperature; the underlying hwmon lookup issue was not resolved.

Sensor identifiers are specific to this machine and should be verified locally before reuse. No custom thermal thresholds or CPU/GPU notification tests were completed.

## SMART permissions and collection

`smartctl --scan-open` identified one NVMe controller at `/dev/nvme0`. Its local health report showed:

| Health field | Observed result |
|---|---|
| Overall SMART health | PASSED |
| Critical warning | 0 |
| Temperature | 25 °C |
| Available spare | 100% |
| Estimated endurance used | 1% |
| Media/data integrity errors | 0 |
| Error information log entries | 0 |
| Historical unsafe shutdown count | 23 |

Endurance used is a wear estimate, not filesystem utilization. The historical shutdown count does not establish when or why those events occurred. These readings are a baseline and do not predict all future failures.

The first `smart.disk.discovery` test failed because sudo denied the Zabbix service account access to `smartctl`. I used `visudo` to add a dedicated permissions file allowing these exact commands as root:

```text
zabbix ALL=(root) NOPASSWD: /usr/sbin/smartctl -j -V
zabbix ALL=(root) NOPASSWD: /usr/sbin/smartctl --scan -j
zabbix ALL=(root) NOPASSWD: /usr/sbin/smartctl --scan -d sat -j
zabbix ALL=(root) NOPASSWD: /usr/sbin/smartctl -a /dev/nvme0 -j
zabbix ALL=(root) NOPASSWD: /usr/sbin/smartctl -a /dev/nvme0 -d nvme -j
```

This permits version checks, discovery and reads for the identified drive. It grants no general sudo command access and uses no argument wildcards. Device paths, executable paths and plugin command arguments must be reassessed if the hardware or software changes.

After the edit, `visudo -c` reported a successful parse and the same discovery test returned the NVMe device. The passive SMART template was then added alongside the existing templates. The final frontend evidence showed populated entries for device model, critical warning `0`, exit status `0` and media errors `0`. The full serial number and raw discovery output are excluded from this public record.

## Local display follow-up — December 5 UTC

The Beelink now drives its AOC monitor directly through Xfce and LightDM, with Firefox on the left and a local terminal on the right. Screenshot capture works through a panel button. Current-session blanking and DPMS are disabled; three login startup entries are enabled, with fresh-login and reboot verification pending. The [console closeout](2026-12-05-beelink-local-monitoring-console.md) records the network reconnection, commands, evidence and full resume checklist.

## Resume point

First complete the console closeout's startup and display checks; then resume telemetry work below.

1. In **Monitoring → Latest data**, select the Beelink host (currently named **Zabbix server**), replace the `nvme0` name filter with `temperature`, and verify the SSD temperature row alongside the existing CPU item.
2. Create the GPU temperature item using the already-tested `sensor[amdgpu-pci-6500,temp1]` key, Numeric (float), °C and a one-minute interval; verify an actual frontend value.
3. Build the temperature dashboard and review component-specific thresholds. The SMART template includes triggers, but problem/recovery behavior and delivery to a notification channel remain untested.
4. Add the Windows workstation, then the Linux AI workstation and Intel Mac, validating each platform's sensor provider independently.
5. Complete the monitoring roadmap's operational checks: access controls, HTTPS, remote-agent TLS, startup persistence, backups and an independent availability check.

The initial SMART checkpoint was captured around 4:37 p.m. Central Time on December 4. The linked console follow-up records the later December 5 UTC closeout. These are milestones, not a duration or a claim that all monitoring work is finished.

## Evidence boundary

Verified: native installation, completed database import, passing web-service configuration checks, frontend access, server availability, Linux telemetry, CPU temperature collection, a successful GPU sensor test, and SMART discovery plus initial NVMe health collection.

Pending: the GPU item, explicit frontend SSD temperature confirmation, a custom thermal dashboard, notification delivery, additional hosts and controlled-reboot testing. Browser HTTPS, remote-agent encryption, firewall hardening and backup/restore validation have not been demonstrated. Default administrator password replacement was advised but not confirmed in the supplied evidence.

Public documentation omits credentials, login identifiers, private LAN/overlay addresses, drive serial numbers and raw screenshots.

## References

- [Zabbix 8.0 frontend installation](https://www.zabbix.com/documentation/8.0/en/manual/installation/frontend)
- [Zabbix sensor item](https://www.zabbix.com/documentation/8.0/en/manual/appendix/items/sensor)
- [SMART integration and templates](https://www.zabbix.com/integrations/smart)
- [Agent 2 built-in plugins](https://www.zabbix.com/documentation/8.0/en/manual/concepts/agent2/builtin_plugins)

These references describe product behavior; validation of this host is limited to the observations above.

## Subsequent engineering milestone — December 9

The [ISP escalation and third-party diagnostic validation case study](2026-12-09-spectrum-isp-escalation.md) records how a later WAN incident informed plans for expanded Zabbix monitoring, event correlation and UPS telemetry. These are planned extensions of the monitoring foundation, not retroactive claims of implementation.
