# Operation LENNY — NVIDIA Driver Remediation and Controlled Infrastructure Recovery

**December 10, 2026 (Central) | Bobby Falero | FALE Network Solutions**

**Status:** Resolved; operator confirmed normal interactive responsiveness after restart.

## Incident context

The [browser memory incident](./2026-12-10-browser-memory-optimization.md) recovered substantial RAM, but interactive lag persisted. With ~22 GiB available and no active swapping in final intervals, investigation moved to graphics and pending maintenance.

## Confirmed fault

LENNY ran GNOME/Wayland, kernel 7.0.0-44-generic, uptime 1 week 18 hours 41 minutes. Repeated nvidia-smi calls failed: "Failed to initialize NVML: Driver/library version mismatch". Kernel log explicitly identified client 595.112.07 versus loaded module 595.99.02. Ubuntu flagged restart required for dbus, libc6, linux-image-7.0.0-48-generic and linux-base. The module for the new kernel was verified as 595.112.07 before reboot. The exact update transaction was not inspected; a pending update is consistent with the evidence.

```bash
uname -r
cat /proc/driver/nvidia/version
modinfo -k 7.0.0-48-generic -F version nvidia
sudo dmesg | grep -iE 'NVRM|API mismatch' | tail -20
cat /var/run/reboot-required /var/run/reboot-required.pkgs
docker inspect --format '{{.Name}} | {{.HostConfig.RestartPolicy.Name}}' white-gold-review-web open-webui
```

Restart policies: preview container unless-stopped; Open WebUI always. Chose a controlled reboot rather than driver reinstall, hardware replacement or forced module unloading. CW-NODE01 remained operational for independent monitoring.

## Change and validation

```bash
sudo systemctl reboot
# After login:
uptime -p
uname -r
nvidia-smi
free -h
docker ps
systemctl is-active docker tailscaled zabbix-agent2
tailscale status
```

| Check | Before | After |
|---|---|---|
| Kernel | 7.0.0-44 | 7.0.0-48 |
| Loaded NVIDIA module | 595.99.02 | 595.112.07 |
| NVIDIA-SMI | NVML mismatch | Working; driver 595.112.07 |
| GPU | Management query failed | 42°C, 1% utilization; CUDA compatibility 13.2 reported |
| Used RAM | 8.1 GiB pre-reboot | 4.7 GiB fresh session |
| Available RAM | 22 GiB | 25 GiB |
| Swap | 4.8 GiB | 0 |
| Containers | Running | Both automatically running; Open WebUI healthy |
| Docker / Tailscale / Agent 2 | — | All active |

Zabbix dashboard independently recorded restart at 12:02:03 and OS description change at 12:02:19; two hosts available and no high/disaster problems at capture. Terminal validation at ~12:06. Actual application HTTP and end-to-end remote tests were not repeated in this session; container status is not proof of full application recovery.

Operator acceptance: normal response restored, including immediate typed-character display. The driver mismatch is confirmed and resolved, but reboot also reset application state; precise causal contribution of each fault cannot be isolated.

```mermaid
flowchart TD
 A["Residual lag after RAM recovery"] --> B["NVML mismatch confirmed"]
 B --> C["Verify new kernel module and restart policies"]
 C --> D["Controlled restart"]
 D --> E["GPU and services verified"]
 D --> F["Independent Zabbix restart detection"]
 E --> G["Operator confirms normal responsiveness"]
 F --> G
```

## Bridge to the unified lab

The incident validates the operational connection between workstation compute, centralized monitoring, container restart design, and maintenance verification. Earlier [network service recovery](2026-12-07-network-service-recovery.md), [Zabbix alert and database recovery](2026-12-05-beelink-alerts-backup-recovery.md), [December 9 monitoring expansion](2026-12-09-linux-ethernet-receive-drop-analysis.md), and [encrypted project backup](2026-12-08-project-cloud-backup-recovery.md) provide the foundation. This session did not perform a new backup or restore.

Future work: GPU monitoring and alert validation, maintenance checklist, correlated memory alerts, UPS telemetry, and capacity planning for [local AI and LZ4](https://github.com/CyberSecFale/Lenny-AI-Workstation). No additional hardware purchased; one planned reboot; no driver reinstall. RAM upgrade deferred.

Evidence: terminal screenshots, dashboard screenshot and operator confirmation; public report uses sanitized transcribed measurements and diagram. Raw screenshots and screencast not published because they contain private infrastructure details.

Operator: Bobby Falero; AI-JAKK (ChatGPT) assisted diagnosis and documentation.
