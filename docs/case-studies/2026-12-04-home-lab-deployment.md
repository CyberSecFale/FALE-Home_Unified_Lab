# Home lab deployment and portable administration

**Physical layout recorded:** December 3, 2026  
**Portable administration assessment:** December 4, 2026 (Central Time)  
**Status:** Workstations and network equipment physically arranged; monitoring platform and additional remote access remain pending.

## Objective

Provide a practical environment for Linux and Windows administration, local AI development, networking, hardware troubleshooting, and security training. Separate the primary compute workloads from the proposed monitoring and portable administration roles.

## Workstation roles

| Component | Role | State |
|---|---|---|
| Linux AI workstation | GPU inference, Linux services, development | Selected services recovered and local inference observed on December 2 |
| Windows workstation | Windows administration, development and client testing | Physical workstation arrangement documented |
| Ubuntu mini PC | Additional lab node and proposed centralized monitoring host | Network link correction recorded December 2; monitoring readiness not yet established |
| Flint 2 router | Lab network connectivity | Integrated during December 2 recovery |
| Acer Chromebook | Candidate portable administration client | Linux environment inventoried; Git and SSH client verified |

The December 3 layout includes dedicated workstation displays, an additional display for mixed computer/console use, a separate educational viewing display, and a rack for network and server equipment. Physical placement is not proof of service availability. The portable monitor connection remained unresolved; an alternate monitor was proposed but its successful server connection is not yet documented.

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

## Next steps and acceptance criteria

- Confirm the Ubuntu mini PC boots normally, verify uptime, failed services, memory, storage and private-network status, and resolve the local display connection.
- Identify a supported Chromebook Tailscale installation method; verify account enrollment and network access before testing SSH against authorized destinations. No security-policy expansion is assumed.
- Validate SSH connectivity and host keys; preserve restrictive access policies, use individual credentials, and do not expose administration ports publicly.
- Complete independent backup and isolated restore testing before treating recovery as verified.
- Implement the [centralized hardware monitoring proposal](../plans/centralized-hardware-monitoring.md) only after server readiness checks; validate each operating system's sensors and alert delivery individually.

## Related work

- [Operation Lenny project](https://github.com/CyberSecFale/Lenny-AI-Workstation)
- [December 2 recovery case study](https://github.com/CyberSecFale/Lenny-AI-Workstation/blob/main/docs/case-studies/2026-12-02-operation-lenny.md)

## Evidence boundary

This record summarizes owner-reported physical arrangement and supplied diagnostic observations. No private network addresses, login names, raw screenshots, personal images, router settings, or backup contents are included. Installation of Zabbix, successful Chromebook enrollment and remote administration, and final server display connectivity remain unverified.
