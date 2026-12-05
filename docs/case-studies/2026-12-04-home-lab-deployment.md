# Home lab deployment and portable administration

**Physical layout recorded:** December 3, 2026  
**Portable administration assessment:** December 4, 2026 (Central Time)  
**Status:** Workstations and network equipment physically arranged; AOC local console and Chromebook-to-Beelink LAN SSH verified December 4. Zabbix deployment, CPU temperature and initial NVMe health collection were verified later the same day; broader monitoring rollout and offsite access remain pending.

## Objective

Provide a practical environment for Linux and Windows administration, local AI development, networking, hardware troubleshooting, and security training. Separate the primary compute workloads from monitoring and portable administration roles.

## Workstation roles

| Component | Role | State |
|---|---|---|
| Linux AI workstation | GPU inference, Linux services, development | Selected services recovered and local inference observed on December 2 |
| Windows workstation | Windows administration, development and client testing | Physical workstation arrangement documented |
| Ubuntu mini PC | Lab node and centralized monitoring host | Zabbix, CPU temperature and initial NVMe health verified December 4; local Xfce dashboard/terminal display and screenshots verified at the December 5 UTC closeout |
| Flint 2 router | Lab network connectivity | Integrated during December 2 recovery |
| Acer Chromebook | Portable administration client | Linux environment and tools inventoried; authenticated LAN SSH to the Ubuntu mini PC verified |

The December 3 layout includes dedicated workstation displays, an additional display for mixed computer/console use, a separate educational viewing display, and a rack for network and server equipment. Physical placement alone is not proof of service availability. A December 4 follow-up confirmed the AOC 27-inch monitor displaying the Ubuntu mini PC's local console. The Arzopa portable monitor worked on LENNY, but its connection to the Beelink remains unverified; the cause of the original no-video condition was not established.

## Portable administration assessment — December 4

The Chromebook uses a virtualized Debian Linux environment within ChromeOS. The following values were observed in supplied terminal output and describe the Linux environment, not necessarily the full physical device.

| Check | Observed result |
|---|---|
| Linux distribution | Debian GNU/Linux 13.8 (Trixie) |
| Processor reported | Intel Celeron N4020, 1.10 GHz base |
| Architecture and available CPUs | x86-64, two logical CPUs |
| Hypervisor reported | KVM |
| Memory | 2.7 GiB total, 1.4 GiB available at check time |
| Root filesystem | 10 GiB, 8.2 GiB available before Git installation |
| Package upgrade summary | No remaining upgrades reported |
| SSH client | OpenSSH 10.0p2 |
| Git | Initially unavailable; installed from Debian package repository and verified as 2.47.3 |
| Private overlay client | Tailscale CLI not available in the Linux environment; Chromebook installation not completed |

The available resources support a lightweight administration role rather than a local model-serving or monitoring-server role. Virtualization may restrict physical hardware sensor visibility. The guest reported a CPU vulnerability status requiring further host-level investigation; no firmware diagnosis or mitigation success is claimed from guest output alone.

## Follow-up verification — December 4

The Chromebook connected to the Beelink through its Linux OpenSSH client after server checks, switching from Spectrum Wi-Fi to the Flint 2 lab Wi-Fi, and correcting the destination syntax. The final screenshot shows successful password authentication, the server's Ubuntu login banner and a remote shell.

The ChromeOS built-in SSH panel restriction remained separate from the Linux client path. The server's SSH service changed from `inactive` to `active` after an explicit start; its earlier socket/listener state was not captured. Independent host-key fingerprint comparison, restart persistence and offsite access were not verified.

See the [Beelink display and SSH case study](2026-12-04-beelink-display-ssh-recovery.md) for the diagnostic sequence, observed results and evidence limits.

## Monitoring implementation — later December 4

Zabbix 8.0 was deployed with PostgreSQL and an Nginx/PHP-FPM frontend using native packages. The default host reported available, a custom CPU temperature item collected a frontend value, and the SMART template began collecting NVMe health readings after an exact-command sudo permission fix. A GPU sensor test also succeeded; its item and explicit SSD temperature confirmation in the frontend remain next.

See the [Zabbix deployment case study](2026-12-04-zabbix-beelink-monitoring.md) for validation evidence and the next-session checkpoint.

## Local rack console — December 5 UTC follow-up

A second Chromebook SSH timeout was resolved after correcting an automatic switch to the upstream household Wi-Fi. The owner removed that saved network and retained the Flint 2 connection. The Beelink then received Xfce, LightDM and Firefox. The AOC displayed the Zabbix dashboard beside a local terminal, and a screenshot panel button produced a direct desktop capture. Three login startup entries are enabled; their execution after login and full-stack reboot recovery have not yet been tested.

See the [local console closeout](2026-12-05-beelink-local-monitoring-console.md) for the observed result and resume checklist.

## Next steps and acceptance criteria

- Complete Ubuntu mini PC readiness checks: uptime, failed services, available memory/storage and private-network status. Local console access is verified; controlled-reboot behavior and the portable monitor connection remain to be tested.
- Identify a supported Chromebook Tailscale installation method and verify enrollment and offsite access separately from the successful local-network SSH session. No security-policy expansion is assumed.
- Independently compare the SSH host-key fingerprint, verify socket/service startup and reconnection after a controlled reboot, and assess key-based authentication. Preserve restrictive access policies and keep administration ports private.
- Complete independent backup and isolated restore testing before treating recovery as verified.
- Continue the [monitoring implementation roadmap](../plans/centralized-hardware-monitoring.md): confirm SSD temperature, create the GPU item, validate notifications and add other hosts individually.

## Related work

- [Operation Lenny project](https://github.com/CyberSecFale/Lenny-AI-Workstation)
- [December 2 recovery case study](https://github.com/CyberSecFale/Lenny-AI-Workstation/blob/main/docs/case-studies/2026-12-02-operation-lenny.md)

## Evidence boundary

This record summarizes owner-reported physical arrangement and supplied diagnostic observations. No private network addresses, login names, raw screenshots, personal images, router settings, or backup contents are included. AOC local display connectivity and an authenticated Chromebook-to-Beelink LAN SSH session are verified by supplied screenshots. Later December 4 evidence verifies Zabbix installation and initial Beelink collection as detailed in the linked monitoring case study. Chromebook Tailscale enrollment, offsite access, independent host-key comparison and the original display failure's cause remain unverified.
