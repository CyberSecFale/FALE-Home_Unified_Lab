# Network incident and controlled service recovery — December 7, 2026 (Central)
**Hands-on operator:** Bobby Falero, FALE Network Solutions. AI-JAKK (ChatGPT) assisted with diagnostic sequencing and documentation.

## Physical repair
A mini-PC server negotiated 100 Mbps. Inspection found a broken retaining clip at one end of its Ethernet cable. Bobby replaced the cable and confirmed 1 Gbps/full duplex, auto-negotiation enabled and link up. Hardware TX/RX, missed and alignment error counters were zero. Earlier cumulative dropped counters were not proof of cable damage. Link capacity improved tenfold; throughput was not benchmarked.

## Cross-platform connectivity
Linux-to-workstation ping initially failed (100% loss), while Windows-to-Linux succeeded below 1 ms. Windows Ethernet was 1 Gbps and its IP was correct. Direct Tailscale connectivity worked. Changing the trusted Ethernet network profile from Public to Private required elevation and did not alone resolve the issue. Built-in ICMP echo rules were disabled. Bobby created an inbound IPv4 echo-request rule restricted to the monitoring server's source address, Ethernet interface and Private profile. Retest: 10/10 replies, average 0.451 ms. Firewall was not disabled.

## Controlled maintenance
Installed traceroute; direct gateway echo averaged approximately 19 ms, while TTL-expired first-hop replies averaged 0.301 ms. Internet endpoint averaged 27.635 ms with zero loss. This difference is unresolved, not evidence of a defective router. Two private routing hops observed; NAT behavior not independently confirmed.
Pre-reboot: zero failed units, five critical services active and enabled, PostgreSQL 18 cluster online, no Restic process detected. Reboot loaded kernel 7.0.0-48-generic (previously 7.0.0-44). Post-reboot: zero failed units; Zabbix server, agent2, PostgreSQL, Nginx and Tailscale active; database cluster online; 1 Gbps link and addresses preserved.
Post-reboot LAN: Linux workstation 0.143 ms, Windows workstation 0.471 ms; internet 26.851 ms; all four ping targets zero loss. Direct Tailscale replies from both peers. HTTP localhost test failed because Nginx binds the application to the LAN address, not loopback. Socket inspection and nginx configuration test confirmed intended binding. Correct endpoint returned HTTP 200 in 19.516 ms; dashboard accessible. Full monitoring coverage and historical reliability remain separate tasks.

## Outcome
Physical link and scoped Windows monitoring repaired; controlled recovery verified. Earlier unexpected power interruptions remain a separate unresolved incident. No further reboot required for this checkpoint.

## Subsequent engineering milestone — December 9

See [ISP escalation and third-party diagnostic validation](2026-12-09-spectrum-isp-escalation.md) for a separate later incident involving provider-side diagnostics. The December 7 recovery provides a prior local connectivity baseline, not proof of the later incident's cause.
