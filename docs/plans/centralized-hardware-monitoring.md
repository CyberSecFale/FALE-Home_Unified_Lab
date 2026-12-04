# Centralized hardware monitoring — design proposal

**Status:** Planned; not deployed or tested.  
**Design recorded:** December 4, 2026 (Central Time).

## Objective

Extend the home lab with a small network operations center (NOC) that provides a single view of workstation health, thermal conditions, storage, resource utilization and service availability. The monitoring platform should collect telemetry independently of the local display.

## Proposed architecture

Use the existing Ubuntu mini-PC as the monitoring server, subject to a resource and storage capacity check. Evaluate Zabbix server, its database and web frontend. Select a supported release and deployment method only after checking the server environment and official documentation.

| Target | Initial metrics | Additional metrics to validate |
|---|---|---|
| Ubuntu monitoring server | Uptime, CPU/RAM, storage utilization, agent health | CPU temperature, storage health, database and monitoring service health |
| Linux AI workstation | Uptime, CPU/RAM, disk utilization | CPU and NVIDIA GPU temperature, NVMe health, selected container and inference service checks |
| Windows workstation | Uptime, CPU/RAM, storage utilization | CPU/GPU temperature through supported local sensor utilities |
| Intel macOS laptop | Availability and resource utilization when awake | CPU temperature and fan speed if supported by a suitable local sensor interface |

Zabbix agents can report operating-system metrics. Hardware temperature coverage is not assumed: validate sensor availability, permissions, units and reporting behavior separately on each operating system. Candidate collectors include Linux hwmon/lm-sensors, NVIDIA management utilities and a suitable Windows hardware telemetry provider. macOS sensor support requires investigation. Unsupported values must be marked unavailable, not interpreted as zero or healthy.

## Dashboard and alerts

An AOC 27-inch monitor displayed the Ubuntu server's local text console on December 4; see the [display and SSH verification record](../case-studies/2026-12-04-beelink-display-ssh-recovery.md). A dashboard alongside an administrative terminal remains proposed. No graphical desktop, browser display, Zabbix frontend or split-screen arrangement has been validated.

The dashboard should show host availability, telemetry freshness, recent temperatures and resource trends. Configure thresholds after observing baseline readings and reviewing component-specific limits. Use sustained-duration conditions and recovery thresholds to avoid excessive alerting. Separate stale telemetry, planned laptop sleep and maintenance from actual thermal or service incidents.

## Security and operational controls

- Prefer authenticated, encrypted agent communication (TLS certificates or individually generated pre-shared keys), with network access limited to required systems.
- Keep the web frontend private; use existing approved remote-access controls rather than publishing it to the internet.
- Run collectors with the minimum necessary privileges; use fixed, narrowly scoped read-only commands for custom sensor items. Do not enable arbitrary remote command execution.
- Restrict dashboard and administration permissions, keep secrets outside version control, and redact network addresses, identifiers and sensitive logs from portfolio evidence.
- Define retention and backup policies for configuration and monitoring data. Monitor database growth and the monitoring service itself.
- Recognize that the monitoring server is a single point of failure; independent availability checks may be considered later.

## Implementation and verification plan

| Phase | Acceptance evidence (not yet collected) |
|---|---|
| 1. Server readiness | Confirm server uptime, available memory/storage, supported packages and network connectivity; record deployment choice and rollback steps. |
| 2. Monitoring platform | Verify dashboard access, healthy server/database processes, restricted access and restart persistence. |
| 3. First monitored host | Confirm agent data, encrypted communication, correctly timestamped measurements and stale-data handling. |
| 4. Thermal telemetry | Compare reported CPU/GPU/storage values against local read-only tools during normal workloads; identify unsupported sensors and document units. |
| 5. Additional hosts | Validate Windows and macOS collectors independently; check behavior during sleep, shutdown and reconnection. |
| 6. Alerting | Use a safe temporary test threshold or simulated item to verify problem and recovery notifications; do not intentionally overheat equipment. |
| 7. Documentation and handover | Record sanitized screenshots, configuration choices, test results, limitations and rollback procedures. |

No installation, alert delivery, hardware sensor validation, or successful monitoring outcome is claimed in this proposal. Configuration examples and results will be added only after the corresponding tests have been performed.

## References

- [Zabbix agent overview](https://www.zabbix.com/documentation/current/en/manual/concepts/agent)
- [Zabbix encryption and security](https://www.zabbix.com/documentation/current/en/manual/security)
- [Zabbix Windows agent configuration](https://www.zabbix.com/documentation/current/en/manual/concepts/agent/agentd_params_win)
