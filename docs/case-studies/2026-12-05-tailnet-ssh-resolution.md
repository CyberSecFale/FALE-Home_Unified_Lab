# Operation LENNY — Directional SSH access incident

**Date:** 2026-12-05 (CST; 2026-12-06 UTC)  
**Status:** Resolved for Linux-to-Linux SSH  
**Engineer:** Bobby Falero; AI-assisted documentation and troubleshooting: AI-JAKK (ChatGPT).

## Incident
An Ubuntu monitoring node could establish direct Tailscale peer connectivity to the Ubuntu workstation, but TCP/22 connections timed out before authentication. The reverse SSH direction worked.

## Investigation
- Independently checked OpenSSH service state, automatic startup, IPv4/IPv6 listeners and UFW policies. The server was listening and accepted local authentication.
- Reproduced failure using verbose SSH and a 10-second connection timeout.
- Standard ICMP: four transmitted, zero received. Tailscale peer ping and TSMP succeeded; TSMP response was 1 ms. Shields Up was false.
- Two filtered 60-second packet captures on the workstation reported zero captured packets; exact overlap with the client attempt was not independently timestamp-correlated.
- Reviewed directional tailnet grants and identified a missing grant from the monitoring node to the workstation on TCP/22.


## Diagnostic flow
```mermaid
flowchart TD
 A[Reverse SSH timeout] --> B[Verify SSH listener and UFW]
 B --> C[Peer ping and TSMP succeed]
 C --> D[Inspect packet capture and tailnet policy]
 D --> E[Missing directional TCP 22 grant]
 E --> F[Add narrowly scoped grant]
 F --> G[Authenticated SSH verified]
 classDef verified fill:#d8f3dc,stroke:#237a40,color:#153d23
 class G verified
```

## Remediation and validation
Added a narrowly scoped general access grant for the monitoring node to the workstation on TCP/22 only; preserved existing policies and host firewall. No service restart, reboot or public port forwarding was required. Subsequent verbose SSH output confirmed TCP establishment, key exchange, matching previously observed ED25519 host fingerprint, password authentication and an interactive session. Both Linux SSH directions are now verified. Ordinary ICMP was not retested and is not required for SSH.

## Security and next steps
At this checkpoint external access was unverified; subsequent validation is recorded in the [December 6 cross-platform case study](2026-12-06-cross-platform-remote-administration.md). Review device-specific grants, validate remote access and Zabbix web access, then plan client SSH keys and controlled security updates. Do not publish raw terminal captures, addresses, credentials or account details. Separate proposed hybrid cloud expansion from deployed infrastructure; no cloud purchase or deployment is evidenced by this session.

## Lessons
Successful overlay diagnostics do not prove application-layer authorization. Investigate directional policy and transport separately; use least-privilege remediation and verify the actual application session before declaring resolution.
