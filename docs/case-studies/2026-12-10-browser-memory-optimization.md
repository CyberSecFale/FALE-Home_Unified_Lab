# Operation LENNY — Browser Memory Analysis and Resource Optimization

**December 10, 2026 (Central) | Bobby Falero | FALE Network Solutions**

**Status:** Memory optimization verified; original latency only partially improved at this stage. See [companion incident](./2026-12-10-nvidia-driver-recovery.md) for final recovery.

## Detection and triage

Zabbix warning #34 began December 9 at 20:48:23: swap free 40.27% of 8 GB. The operator reported 1.5–2.5-second interactive delays. Warning #35 (package count 2,406) began at 21:02:20 and recovered December 10 at 09:02:20; this was a change notification, not proof of unauthorized installation.

LENNY: Ryzen 9 5950X, 32 GB installed RAM (~30 GiB usable), RTX 4070 Ti SUPER, Samsung 990 EVO Plus 2 TB, Ubuntu. CPU 51.5°C, GPU 36°C, NVMe 29.9°C in sampled telemetry. An ambiguous motherboard AUX sensor was not validated.

## Investigation

```bash
free -h
vmstat 1 15
ps -eo pid,comm,%mem,%cpu,rss --sort=-rss | head -20
docker stats --no-stream
cat /proc/pressure/{memory,io,cpu}
time /bin/true
time ls /tmp
time bash --noprofile --norc -c 'echo test'
```

Commands completed in 1, 35 and 2 ms respectively. Recent PSI averages rounded to 0.00% for memory, CPU and I/O. Sampled CPU mostly idle; no sustained swapping or I/O wait. Two Docker containers consumed approximately 63 MiB combined at the sampled instant.

Firefox about:processes and about:memory correlated Linux PIDs with sites. Browser-reported approximate resident total was 18,145 MB; LinkedIn 5,704 MB, Speedtest 3,708 MB, main process 2,186 MB, ChatGPT 1,909 MB and Google Syndication 1,250 MB. RSS can double-count shared pages; these figures are not unique allocations. No memory leak or malicious activity was established.

## Controlled intervention and results

| Stage | Used RAM | Available RAM | Swap used |
|---|---:|---:|---:|
| Initial | 22 GiB | 7.6 GiB | 5.3 GiB |
| Firefox memory minimization | 19 GiB | 10 GiB | 5.0 GiB |
| LinkedIn tabs closed | 12 GiB | 17 GiB | 4.8 GiB |
| Speedtest tabs closed | 8.1 GiB | 22 GiB | 4.8 GiB |

The first cleanup attempt was not confirmed; the repeated attempt displayed completion. LinkedIn PID 1176733 and Speedtest PID 1950483 disappeared after their respective closures. The large advertising process was absent from the subsequent top-process list; its parent relationship was not independently verified.

```mermaid
flowchart LR
 A["22 GiB used"] --> B["Cleanup: 19 GiB"]
 B --> C["Close LinkedIn: 12 GiB"]
 C --> D["Close Speedtest: 8.1 GiB"]
 D --> E["Partial responsiveness improvement"]
 E --> F["Driver investigation"]
```

Final pre-reboot verification: 96–100% CPU idle, zero blocked processes, zero swap-in/out in interval samples (first vmstat row is since boot), zero I/O wait and recent PSI averages rounded to zero. RAM usage fell ~63%; available RAM rose 14.4 GiB. No hardware purchases or system reboot during this phase. The operator still observed lag, so the performance incident remained open.

## Operational lessons and integration

- Distinguish swap occupancy from paging activity and pressure; do not force swap clearing merely to silence an alert.
- Close high-consumption browser tabs when not needed; consider periodic browser memory review.
- Proposed Zabbix enhancement: correlate swap occupancy with paging, available RAM, sustained PSI and OOM events. Not implemented.
- The 64 GB RAM expansion is a deferred capacity upgrade for AI and development, not an established repair requirement.
- Builds on [December 9 monitoring and Ethernet diagnostics](2026-12-09-linux-ethernet-receive-drop-analysis.md), [centralized monitoring deployment](2026-12-04-zabbix-beelink-monitoring.md) and [verified backup workflow](2026-12-08-project-cloud-backup-recovery.md).

Evidence: operator-supplied Zabbix emails, terminal output and Firefox screenshots; public report uses sanitized transcribed measurements and diagram rather than raw screenshots.

Operator performed all local actions; AI-JAKK (ChatGPT) assisted analysis and documentation.
