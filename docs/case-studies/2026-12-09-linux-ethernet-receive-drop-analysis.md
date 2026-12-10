# Linux Ethernet Receive-Drop Analysis and Protocol-Level Diagnostic Validation

**December 9, 2026 (Central Time) | Operation LENNY | FALE Network Solutions**

Operator: Bobby Falero. AI-JAKK (ChatGPT) assisted diagnosis and documentation; operator executed commands and verified results.

## Objective and context

Following the earlier ISP escalation and SCOPE demonstration, expand centralized monitoring to LENNY and distinguish meaningful network degradation from routine counter activity. This local investigation is separate from the unresolved ISP-side incident.

## Controlled monitoring deployment

- Installed Ubuntu Zabbix Agent 2 7.0.22; preserved the original configuration, assigned a unique host name, restricted passive polling to the monitoring server at the agent level, and added a source-scoped UFW rule for TCP 10050. Existing firewall policies were retained.
- Verified TCP connectivity from CW-NODE01, registered LENNY with the Linux by Zabbix agent template, and confirmed live CPU, memory and availability data.
- Identified two unsupported keys: `vfs.dev.get` and `net.if.get`. The older agent did not implement the requested keys.
- Backed up the configuration, added the official Zabbix repository, simulated the targeted upgrade (one package upgraded, zero newly installed or removed), then upgraded to Agent 2 8.0.0 while retaining the customized configuration.
- Configuration validation and service restart passed; both formerly unsupported keys returned data as the unprivileged agent user. The operator confirmed the dashboard errors cleared.

## Network diagnostics and evidence

| Measurement | Observed result |
|---|---|
| Physical interface | enp6s0, Realtek RTL8125B family, r8169 driver |
| Negotiated speed / duplex | 2,500 Mbps / full |
| Hardware RX/TX errors, missed packets and alignment errors | 0 in sampled counters |
| Softnet backlog drops and time squeezes | 0 across 32 logical CPUs |
| RX drop baseline | 10 additional drops every 10 seconds over five intervals |
| Historical UDP receive-buffer errors | IPv4: 20,765; IPv6: 3,710 |
| Avahi socket drop counters | Exact match to historical UDP error counts |
| Current UDP errors | Unchanged during 20-second comparison while RX drops rose by 20 |
| Recurring Ethernet frames | EtherType 0x8899, Realtek subtype 0x25, 60 bytes, approximately 1/sec |

The UDP socket evidence implicates Avahi for the historical buffer errors, but the stable counters during the comparison do not support attributing the ongoing interface drops to those UDP errors.

## Controlled protocol-level experiment

Used non-promiscuous tcpdump capture and the interface RX drop counter to compare three consecutive periods. No hardware, driver, firewall or service changes were made during the experiment.

```bash
counter=/sys/class/net/enp6s0/statistics/rx_dropped
a=$(cat "$counter")
sleep 15
b=$(cat "$counter")
sudo timeout 15 tcpdump -p -ni enp6s0 -q 'ether proto 0x8899'
c=$(cat "$counter")
sleep 15
d=$(cat "$counter")
echo "Without capture: $((b-a)) drops"
echo "During capture:  $((c-b)) drops"
echo "After capture:   $((d-c)) drops"
```

Sanitized observed output:

```text
15 packets captured
15 packets received by filter
0 packets dropped by kernel
Without capture: 15 drops
During capture:  0 drops
After capture:   15 drops
```

An earlier 20-second capture returned 20 matching frames and zero increase in interface drops.

```mermaid
flowchart LR
 A[15 seconds without capture] --> B[15 RX drops]
 B --> C[15 seconds with packet socket]
 C --> D[15 frames captured / 0 RX drops]
 D --> E[15 seconds after capture]
 E --> F[15 RX drops]
```

The repeatable capture-dependent behavior strongly supports the hypothesis that otherwise unhandled Ethernet protocol frames contribute to the counter. Linux documents unsupported protocols as a possible cause of RX drops. The exact kernel discard path and originating device have not been independently confirmed; tcpdump capture-drop statistics are distinct from interface-drop statistics. This is not evidence of conventional WAN packet loss, and it does not establish the cause of the earlier Spectrum outage.

## Operational decisions

- No cable replacement, driver change, firmware modification or Avahi shutdown justified by the evidence.
- Maintain a provisional baseline of approximately one RX drop per second; monitor deviations alongside link speed, carrier state, hardware errors and reachability. Alert thresholds remain proposed, not deployed.
- Dashboard verified two available hosts, 317 items (271 enabled, 46 disabled, zero unsupported), and two warnings.
- Package inventory warning followed authorized package maintenance. Swap warning investigated using free and vmstat: 8.7 GiB available RAM, 4.8 of 8 GiB swap used, zero swap-in/out in subsequent interval samples, zero I/O wait. No immediate swap intervention justified; longer-term memory pressure monitoring remains appropriate.

## Next steps

Configure sustained link-degradation alerts, validate notification delivery, identify the broadcast origin without disrupting service, and expand GPU, storage health, UPS and additional host monitoring. Custom NOC dashboards remain planned.

## References and related engineering milestones

- [Linux kernel interface statistics](https://docs.kernel.org/networking/statistics.html)
- [December 9 — ISP escalation and third-party diagnostic validation](2026-12-09-spectrum-isp-escalation.md)
- [December 4 — Zabbix deployment](2026-12-04-zabbix-beelink-monitoring.md)
- [December 7 — Network topology audit](2026-12-07-network-topology-audit.md)
- [December 7 — Network repair and controlled service recovery](2026-12-07-network-service-recovery.md)
- [December 9 — Daily engineering log](../daily-logs/2026-12-09.md)
- [Project overview](../../README.md)

**Competencies:** Linux systems administration, controlled package change management, centralized observability, Layer 2 packet analysis, counter correlation, controlled experimentation and evidence-based incident triage.

Private addresses, MAC addresses, device serials and raw packet payloads excluded.
