# Beelink monitoring verification, email alerts, and database recovery

**Work date:** December 5, 2026 (America/Chicago)  
**Project:** Operation LENNY / FALE Home Unified Lab  
**Implementation and testing:** Bobby Falero, FALE Network Solutions  
**AI-assisted analysis, scripts, and documentation:** AI-JAKK (ChatGPT/OpenAI)  
**Status:** Temperature collection, post-reboot SSH access, desktop login layout, problem/recovery email delivery, and isolated Zabbix database restoration verified.

[Lab overview](../../README.md) · [Monitoring roadmap](../plans/centralized-hardware-monitoring.md) · [Earlier reliability and storage investigation](2026-12-05-beelink-reliability-storage.md)

## What I needed to verify

Zabbix was already running on the Beelink, but several operational checks were still open. I needed to confirm the remaining temperature readings, recover remote access after a reboot, restore the desktop layout after login, receive actual alert emails, and prove that a database backup could be restored.

I worked through those checks on the Beelink, a separate Windows workstation, and LENNY. The result is a verified monitoring and database-recovery checkpoint. Investigation of earlier power interruptions remains open.

## Remote access, temperatures, and the local console

I verified fresh SSH logins from the Windows workstation over both the LAN and Tailscale after a controlled Beelink reboot. The SSH socket and Tailscale service were enabled for startup. An initial Tailscale attempt timed out; a later connectivity check and authenticated retry succeeded. The cause of that delay was not established, and these tests do not establish offsite access.

I confirmed CPU, AMD GPU edge, and NVMe temperature values in Zabbix Latest data. The GPU item collected a scheduled reading, and the existing SMART item supplied the NVMe temperature. The readings had different ages, so I did not treat them as simultaneous samples or a sustained thermal baseline.

For the portrait display, I configured startup positioning with the terminal above Firefox. A fresh desktop logout/login returned the intended layout, with Zabbix and the AI-JAKK conversation available in browser tabs. I also reviewed and acknowledged a package-count change alert following installation of the window-positioning utility. Acknowledgment records the review; it does not prove that an event has recovered.

## Email notification test

I configured the business mailbox as the notification channel, added the recipient to the Zabbix user, and enabled the existing problem-notification action and its recovery operation.

Two issues required troubleshooting:

- The initial SSH tunnel targeted a frontend destination that refused the connection. I corrected the destination and verified browser access through the tunnel before configuring the email credential.
- SMTP authentication failed with the usual account password. A dedicated Google app password resolved that failure, and the media-type test succeeded.

I then created a clearly labeled temporary Warning trigger using an existing temperature reading. This exercised the notification path without adding thermal load or interrupting a service.

1. The temporary condition generated a problem event.
2. The automatic problem email arrived in the mailbox.
3. I changed the temporary condition so the event could recover.
4. The automatic recovery email arrived.
5. I deleted the test trigger and confirmed its removal.

The event remained active for 20 minutes. That was the test-event duration, not a measurement of email delivery latency. This verifies the selected Warning notification path; it does not validate every severity, every production trigger, or a real overtemperature threshold.

## Backup and separate copy

I used PostgreSQL 18 tools to create a custom-format logical dump of the Zabbix database and export its global database objects, including roles. The backup also included service and desktop-startup configuration, package versions, and archive inventories.

The backup script used private permissions, read through the database archive, checked the compressed configuration archive, and created a SHA-256 manifest. All seven checksummed files passed verification. I then copied the backup to LENNY over SSH and verified all seven checksums again.

This produced copies on two separate computers. Scheduled backups, retention, and an offsite copy were not established by this exercise. External-drive qualification and the earlier NAS proposal remain separate work.

## Isolated database restoration on LENNY

I restored LENNY's copy into a temporary PostgreSQL 18 container using the official image. The container had networking disabled, no published ports, and a fresh database volume. A separate bootstrap administrator allowed the backed-up database roles to be restored before the Zabbix database.

The restore stopped on errors and retained a private results report. Checks covered database ownership, the schema version, the monitored host, the GPU item, enabled email media, the enabled notification action, and absence of the deleted test trigger. No Zabbix server application was started in the test container.

| Verification | Observed result |
|---|---|
| Database roles and ownership | Restored and checked |
| Zabbix schema | Mandatory and optional versions both 8000000 |
| Public database tables | 230 restored |
| Item records associated with the Beelink host | 296 records found |
| Selected monitoring and notification records | Checks passed |
| Temporary notification trigger | Absent from restored database |
| Original backup after the test | All seven checksums passed again |
| Test environment cleanup | Temporary container and database volume removed |

The item-record count is a database count, not a claim that 296 live measurements were independently validated.

The script reported **DATABASE RESTORE TEST PASSED**. This demonstrates recovery of this backup's database and roles into a separate PostgreSQL instance. A complete Zabbix service rebuild, including applying configuration and starting the frontend, server, and agent, remains untested.

## What remains open

- Investigate the earlier unsafe power interruptions.
- Review component-specific thermal thresholds, sustained conditions, recovery behavior, and stale-data handling.
- Establish recurring backups, retention, and a separately protected copy.
- Test a complete Zabbix service rebuild.
- Continue frontend access controls, HTTPS, and remote-agent encryption review.
- Add and validate other hosts individually.
- Refine the portrait dashboard and review login-screen orientation and idle locking.
- Add an independent availability check for a complete monitoring-server outage.

The earlier workstation-migration archive restore remains a separate pending test. This Zabbix database exercise does not close unrelated recovery work.

## Evidence and public scope

The results were checked against my terminal output and Zabbix/Gmail screenshots. Private addresses, account identifiers, email addresses, credentials, local backup paths, raw logs, screenshots, and backup archives are excluded from this public record.

I performed the configuration, troubleshooting, transfer, and restore test. AI-JAKK is my collaboration label for ChatGPT/OpenAI, which assisted with analysis, scripts, and documentation. It is not an independently deployed monitoring agent.

## Technical references

- [PostgreSQL 18 pg_dump](https://www.postgresql.org/docs/18/app-pgdump.html)
- [PostgreSQL 18 pg_dumpall](https://www.postgresql.org/docs/18/app-pg-dumpall.html)
- [PostgreSQL 18 pg_restore](https://www.postgresql.org/docs/18/app-pgrestore.html)
- [Docker networking isolation](https://docs.docker.com/engine/network/drivers/none/)
- [Official PostgreSQL container image](https://hub.docker.com/_/postgres)
- [Zabbix recovery operations](https://www.zabbix.com/documentation/8.0/en/manual/config/notifications/action/recovery_operations)

These references describe the tools. The outcome above is limited to the recorded tests.
