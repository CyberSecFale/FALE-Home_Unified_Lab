# Operation LENNY — Mobile infrastructure administration revalidation

**Date:** December 9, 2026 (CST)  
**Technical implementation:** Bobby Falero, FALE Network Solutions  
**AI engineering collaboration:** AI-JAKK (OpenAI ChatGPT)  
**Result:** PASS for the tested mobile access workflows; no infrastructure configuration changes required.

## Objective and incident
Revalidate the December 6 cross-platform implementation after ordinary SSH from ChromeOS Linux again timed out. Verify the portable workstation over two independent mobile hotspot connections and preserve restricted access policies.

## Diagnostic evidence
- Tailscale daemon active and overlay IP assigned; /dev/net/tun present, but no tailscale0 interface visible in the ChromeOS Linux environment. Ordinary TCP/22 SSH timed out; OS route selected the container's virtual Ethernet gateway.
- Tailscale-native ping succeeded through a DERP relay (289, 99, 107 ms). OpenSSH via `ProxyCommand tailscale nc %h %p` authenticated successfully to both Ubuntu systems.
- After switching to an iPhone hotspot, Beelink overlay ping used a direct peer endpoint (101 and 99 ms). These samples do not establish sustained latency or guaranteed direct connectivity.
- SSH local forwarding from a loopback port to the monitoring server's internal Nginx endpoint successfully loaded Zabbix on both hotspots. Separate local ports 18080 and 18081 were used to avoid collisions during tests.
- Existing December 6 SSH configuration was retained, directory mode 700 and file mode 600. All three named shortcuts passed fresh validation; no edits were required.

## Logical architecture
```mermaid
flowchart LR
 C[Chromie / ChromeOS Linux] --> H[Mobile hotspot]
 H --> T[Tailscale encrypted overlay]
 T --> L[LENNY / SSH]
 T --> B[CW-NODE01 / SSH]
 B --> Z[Zabbix / internal HTTP]
 C -. "OpenSSH local forwarding via tailscale nc" .-> B
 Z -. "Browser via client loopback" .-> C
```
The home primary/backup internet arrangement is separate from these client-side hotspot tests; automatic WAN failover has not been validated here.

## Test matrix
| Capability | Dedicated mobile hotspot | iPhone hotspot |
|---|---|---|
| Tailscale reachability | PASS | PASS |
| SSH to LENNY | PASS | PASS |
| SSH to CW-NODE01 | PASS | PASS |
| Zabbix browser tunnel | PASS | PASS |
| Observed path to CW-NODE01 | DERP relay | Direct peer |
| Named SSH shortcuts | Existing | PASS |

## Everyday procedure
From the local ChromeOS Linux shell:
```bash
ssh lenny
ssh beelink
ssh -N zabbix
```
Use separate terminal tabs. After starting the last command, authenticate and leave the terminal open; visit http://localhost:8080. Ctrl+C terminates only the tunnel. The existing host entries use the Tailscale TCP proxy and keepalives. Configuration template and earlier macOS tests: [December 6 case study](2026-12-06-cross-platform-remote-administration.md).

## Security audit
Reviewed six registered devices, one owner, ten device/port-specific grants, four regression-test source entries and the existing public website proxy configuration. Public access was already configured for a website preview; the inspected proxy did not target the monitoring dashboard or local AI interface. No firewall or access policy changes were made, no new public ports were opened. Full host firewall and external application authentication verification were not completed. Public exposure and policy scope require separate review; client details and endpoints are deliberately omitted.

## Evidence and remaining work
Operator screenshots show live Zabbix on the iPhone hotspot at 17:21 CST (21.36% memory, 2.56 values/sec, zero unsupported items shown), followed by successful named-shortcut validation at 17:25 CST. These are point-in-time observations, with one monitored host. Raw captures contain identifiers and are not published.
- Ordinary ChromeOS TCP routing root cause remains open; proxy workaround is verified.
- Retest macOS and Windows remote desktop, direct phone administration, and automatic WAN failover separately.
- Review host firewall, narrowly scoped public publishing authorization, key-based SSH, and policy regression coverage.
- Schedule Linux maintenance and monitoring notification verification separately.

**Engineering principle:** Test actual access, preserve least privilege, document verified results.

## Related engineering milestone — December 9

See [ISP escalation and third-party diagnostic validation](2026-12-09-spectrum-isp-escalation.md) for the monitoring roadmap and designation of Chromie as the FNS Mobile NOC Terminal, building on the remote access validated here.
