# FNS infrastructure health checks — proposed SOP v0.1
Derived from operator-executed December 7 checks. Not yet deployed or scheduled. Read-only diagnostics by default; changes require operator approval. Record timestamp, host, expected versus observed result, PASS/WARN/FAIL/UNVERIFIED and next action. Never expose cookies, credentials or private addressing in public reports.

| ID | Procedure | Cadence / validation |
|---|---|---|
| 001 | Physical inspection | Weekly/incident: connectors, retention, labels |
| 002 | Link negotiation | Daily/incident: ethtool or Get-NetAdapter; compare device capability |
| 003 | LAN latency/loss | Daily: ping known peers, compare baseline |
| 004 | Interface counters | Daily: ip -s link, ethtool -S; compare deltas |
| 005 | Address/reservation | Weekly/change: ip -br addr, ip route, ipconfig; verify DHCP |
| 006 | Remote connectivity | Daily: tailscale status and ping; direct versus relay |
| 007 | Firewall | Incident/change: inspect network profile and effective rules; least privilege |
| 008 | Routing | Incident: gateway and internet ping, neighbor table, traceroute |
| 009 | Critical services | Daily: systemctl --failed, is-active, pg_lsclusters |
| 010 | Backup integrity | Scheduled: repository check; periodic full data read and isolated restore; protect secrets |
| 011 | Pre-reboot | Before maintenance: active/enabled services, database, sessions, backup jobs, saved work and authorization |
| 012 | Post-reboot | Kernel, uptime, failed units, services, database, link, IP, peer tests, actual HTTP endpoint, fresh dashboard data |
| 013 | Updates | Weekly: review packages and kernel; plan controlled maintenance |
| 014 | Incident documentation | Every incident: evidence, change, retest, remaining risk |
| 015 | Switch/uplink audit | Weekly/incident: physical map, expected link rates, counters, loop prevention and VLAN review |

HTTP probe: curl -sS -o /dev/null --max-time 10 -w 'HTTP %{http_code} time %{time_total}s\n' "$ZABBIX_URL" (configure real bound endpoint, not assumed localhost). Proposed local response thresholds: <100 ms excellent, 100–499 normal, 500–999 warning, >=1000 performance concern; transport or unexpected HTTP status fails. Single sample is not an SLA.
Automation roadmap: read-only Linux health/network/pre/post-reboot and backup scripts, Windows PowerShell health script, Zabbix continuous telemetry. Scripts not implemented; scheduled production backup and monitoring not yet established. Never auto-reboot or modify firewall/network settings.
