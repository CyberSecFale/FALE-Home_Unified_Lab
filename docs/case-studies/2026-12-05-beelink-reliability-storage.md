# Beelink reliability, service recovery and storage qualification

> **Later verification — December 5 (Central Time):** [Monitoring, alerts, and database recovery](2026-12-05-beelink-alerts-backup-recovery.md) records verified CPU/GPU/NVMe readings, post-reboot SSH, portrait login positioning, problem/recovery emails, and isolated Zabbix database restoration. Pending lists below describe this earlier checkpoint. Power-interruption investigation, external storage qualification, and a complete service rebuild remain open.

**Work date:** December 5, 2026 (America/Chicago)  
**Project:** Operation LENNY / FALE Home Unified Lab  
**Status:** Service recovery verified; recurring interruption investigation open.  
**Technical implementation and troubleshooting:** Bobby Falero — FALE Network Solutions  
**AI-assisted technical analysis and documentation:** AI-JAKK (OpenAI ChatGPT)

## Scope and approach

The operator converted the AOC monitoring console to portrait orientation, retained a 14-point terminal font, inspected existing startup entries, and recorded hands-on troubleshooting on video. This session extended the earlier [console closeout](2026-12-05-beelink-local-monitoring-console.md) and [monitoring deployment](2026-12-04-zabbix-beelink-monitoring.md). Video and raw screenshots are retained outside this public record; footage has not been reviewed for publication.

## Service and incident chronology

- Inspected graphical boot, LightDM and three Xfce login entries (terminal, display-awake command and browser dashboard). Password-protected login retained.
- An unexpected interruption occurred during physical cabling. Startup initially produced no display; disconnecting and reconnecting power restored the console. The NVMe unsafe shutdown counter rose from 23 to 24, with zero reported media/data integrity errors. Exact cause unknown.
- Dashboard opened but reported that the Zabbix backend was not running. Systemd showed the server unit inactive and disabled. The operator enabled and started it with `sudo systemctl enable --now zabbix-server`; the unit reported active and enabled.
- Created a dedicated systemd-logind drop-in to ignore short and long OS-handled power-key events, preserving the original configuration. The controlled reboot succeeded: the Zabbix server was active, no failed units were listed, unsafe shutdowns remained at 24 and X11 screen-saver timeout remained zero with DPMS disabled. Desktop portrait orientation returned; LightDM remained landscape; exact window placement did not persist.
- A second interruption occurred while attempting a rear USB-C storage connection. The previous boot journal ended without a recorded normal shutdown sequence. After recovery the NVMe unsafe shutdown counter was 25 and power cycles 16,440; media/data integrity errors remained zero. A live logind query returned `ignore`; Zabbix was active and no failed units were listed.
- The next boot logged unclean journal recovery and AMD HDMI/display-controller warnings. These support investigating graphics initialization separately from power interruption. A loose connector, power supply, switch, USB electrical issue, firmware or a freeze followed by power removal remain hypotheses, not diagnoses.

## Reproducible verification

```sh
systemctl get-default
systemctl status display-manager --no-pager
systemctl is-enabled zabbix-server
systemctl is-active zabbix-server
systemctl --failed --no-pager
xset q | grep -E 'timeout:|DPMS is'
busctl get-property org.freedesktop.login1 /org/freedesktop/login1 org.freedesktop.login1.Manager HandlePowerKey
```

The verified drop-in used `[Login]`, `HandlePowerKey=ignore` and `HandlePowerKeyLongPress=ignore`. This only affects operating-system-managed events, not hardware-enforced power removal. Physical button behavior was not deliberately tested.

## Storage qualification and design decision

| Device | Nominal capacity | Observed evidence | Decision |
|---|---:|---|---|
| Crucial P3 Plus NVMe | 1 TB | 24 °C, 1% endurance consumed, 100% available spare, no media errors reported | Existing OS and services; retain |
| Toshiba DT01ACA200 HDD A | 2 TB | 64,235 hours, 24 °C, 5 ATA errors, historical uncorrectable read error; current reallocated/pending/uncorrectable sector attributes zero | Experimental data only |
| Toshiba DT01ACA200 HDD B | 2 TB | 64,995 hours, 24 °C, 5,423 historical ATA errors; current sector attributes zero | Experimental diagnostics only; not production storage |
| Samsung T7 | 2 TB | Detected with two existing partitions; NVMe bridge detected by SMART scanner; health not yet inspected | Proposed backup target, deferred pending qualification |

The Insignia dual HDD dock returned SMART attributes through SAT but did not return a complete overall-status response; attribute-based pass does not certify drive reliability. Both dock drives and the T7 negotiated 480 Mbps in tested configurations; no SuperSpeed success or measured throughput is claimed. All four disks were recognized at one checkpoint (7 TB nominal raw capacity); storage remains unqualified and deployment deferred. No formatting, cloning, new filesystem, NAS, RAID or backup job was performed. Preserve existing data first and use disposable data for future NAS testing.

## Monitoring and recovery acceptance

Local sensors reported CPU 28.8 °C, integrated GPU 27 °C, NVMe 23.9 °C, and RAM sensors 27.8/26.8 °C. These are local snapshots, not proof of new Zabbix items. Existing SMART polling was observed in the journal. Frontend SSD temperature and GPU item collection remain unverified.

The system is a SER8 with Ubuntu 26.04.1 LTS, kernel 7.0.0-44-generic, AMD HawkPoint1 graphics using amdgpu, BIOS V029 dated February 21, 2025. The SSH service reported inactive; socket activation and an authenticated remote session need verification before relying on it for recovery.

## Next steps

1. Verify SSH socket/listener and authenticated LAN access from a second host; if a display outage occurs, distinguish reachability from power loss before removing power.
2. Keep suspect rear USB-C connection unused and external storage changes deferred. Inspect physical connections only with power safely removed; pursue manufacturer support if interruptions recur. Do not flash firmware while power stability is uncertain.
3. Verify SSD temperature in Zabbix Latest data, create and validate the GPU temperature item, then test safe alerts and dashboard usability.
4. Qualify the Samsung on stable hardware, preserve any needed files, then explicitly verify disk identity before formatting and configuring persistent mounts. Maintain independent backups and test restoration.
5. Resume experimental NAS separately, including SMART self-tests after data preservation, disposable test data and documented recovery tests.

## Outcome

The service startup defect was corrected and verified through a controlled reboot. The recurring unsafe interruption remains open (INC-002); hardware stability and backup deployment are not approved. This distinction is the central lesson of the session: a successful reboot and healthy-looking SMART attributes do not establish infrastructure reliability.

This record is sanitized; private addresses, login identifiers, device serials, credentials and raw logs are omitted.
