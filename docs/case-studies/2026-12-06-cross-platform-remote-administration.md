# Operation LENNY — Cross-platform remote infrastructure administration and secure monitoring

**Date:** December 6, 2026 (CST)  
**Technical implementation:** Bobby Falero, FALE Network Solutions  
**AI engineering collaboration:** AI-JAKK (OpenAI ChatGPT)  
**Status:** SSH and monitoring validated on ChromeOS and macOS, including external network use  
**Incremental infrastructure expenditure:** $0 reported

## Executive summary
Configured two existing laptops as portable administration workstations for an Ubuntu AI workstation (LENNY) and an Ubuntu monitoring server (CW-NODE01/Beelink). Standardized commands across platforms, applied narrowly scoped network authorization, resolved container networking and local port conflicts, recovered macOS VPN initialization and verified the Zabbix dashboard through an SSH tunnel. No public-facing SSH or Zabbix ports were added.

## Verified architecture
```mermaid
flowchart TD
 C["CHROMIE: ChromeOS / Debian 13.8<br/>External network verified"] --> P["OpenSSH ProxyCommand<br/>Tailscale nc"]
 M["MACKIE: macOS 15.8.3<br/>5G hotspot verified"] --> T["Tailscale encrypted overlay<br/>TCP 22 grants"]
 P --> T
 T --> L["LENNY<br/>SSH verified"]
 T --> B["Beelink<br/>SSH verified"]
 B --> Z["Zabbix / Nginx :8080<br/>SSH local forwarding verified"]
 classDef verified fill:#d8f3dc,stroke:#237a40,color:#153d23
 class C,M,P,T,L,B,Z verified
```
Logical paths; Zabbix is served on Beelink, not a separate host. Laptop web browsers connect to loopback on their respective clients.

## CHROMIE implementation
- Debian 13.8 (Trixie) in ChromeOS Linux environment, TUN device present, Tailscale 1.106.4 installed via signed Debian repository; service enabled and running. Registered the device and added TCP/22 grants to the two Ubuntu hosts only.
- Direct SSH initially timed out despite successful Tailscale pings. Ten DERP relay responses (77–194 ms, mean 113.7 ms); TSMP succeeded at 195 ms. The OS route lookup selected eth0 instead of tailscale0.
- Resolved SSH transport using Tailscale's userspace TCP proxy, not by changing routing or disabling the firewall. Both interactive SSH sessions succeeded.
- Created named SSH host entries; protected config with mode 600. Confirmed the Zabbix HTTP response (200 OK) on the server, then used loopback-bound local forwarding. Browser dashboard verified at 08:57 CST. A subsequent port conflict was traced to an existing SSH process via ss and ps; terminated only the identified old tunnel and user confirmed successful replacement.

## MACKIE implementation
- macOS 15.8.3; existing App Store Tailscale client stuck at Starting/Connecting, VPN profile present. Inspected bundle ID and system extensions; previous Microsoft Defender extensions were awaiting removal on reboot. Controlled restart restored the VPN and preserved the original tailnet identity; exact cause remains unconfirmed. Defender was not disabled.
- An attempted SSH grant was rejected by an existing deny expectation in the policy tests. Updated the grant and matching test in a single policy change: allow TCP/22 to the two Linux hosts, preserve all unrelated prior grants and negative expectations. Existing general test count remained four; grant count increased from nine to ten. Configuration audit log recorded the change at 10:54 CST.
- Verified direct OpenSSH sessions to both Ubuntu hosts, then named SSH shortcuts. Matched LENNY's previously observed ED25519 host fingerprint. Local forwarding and browser dashboard verified at 11:11 CST; repeated SSH tests and dashboard refresh were subsequently confirmed on an iPhone 5G personal hotspot (screenshot at 11:22 CST).

## Troubleshooting and controlled change
```mermaid
flowchart TD
 A["SSH timeout"] --> B["Overlay ping and TSMP"]
 B --> C["OS route lookup"]
 C --> D["ChromeOS userspace proxy"]
 D --> E["Authenticated SSH"]
 F["macOS VPN stuck"] --> G["Inspect extensions"]
 G --> H["Controlled restart"]
 H --> I["VPN connected"]
 I --> J["Grant rejected by existing test"]
 J --> K["Update grant and test atomically"]
 K --> E
 E --> L["Local port forwarding"]
 L --> N["Dashboard verified"]
 classDef done fill:#d8f3dc,stroke:#237a40,color:#153d23
 class E,I,N done
```

## Reproducible configuration (sanitized)
Use the assigned private overlay IPs locally; placeholders below intentionally omit actual addressing.
```sshconfig
Host lenny
    HostName <workstation-overlay-ip>
    User <workstation-user>
    Port 22
    ServerAliveInterval 30
    ServerAliveCountMax 3

Host beelink
    HostName <monitoring-overlay-ip>
    User <monitoring-user>
    Port 22
    ServerAliveInterval 30
    ServerAliveCountMax 3

Host zabbix
    HostName <monitoring-overlay-ip>
    User <monitoring-user>
    Port 22
    LocalForward 127.0.0.1:8080 <monitoring-lan-ip>:8080
    ExitOnForwardFailure yes
    ServerAliveInterval 30
    ServerAliveCountMax 3
    RequestTTY no
```
On CHROMIE, add `ProxyCommand tailscale nc %h %p` to each host entry. MACKIE uses ordinary SSH routing. Commands: `ssh lenny`, `ssh beelink`, `ssh -N zabbix`; open `http://localhost:8080`. Ctrl+C closes the tunnel, not the monitoring server. The SSH grant also permits SSH forwarding according to server policy; no separate public web exposure was required.

## Validation matrix
| Capability | CHROMIE | MACKIE |
|---|---|---|
| Tailnet connectivity | Verified | Verified |
| SSH to LENNY and Beelink | Verified | Verified |
| Named SSH shortcuts | Verified | Verified |
| Zabbix tunnel and browser | Verified | Verified |
| External network administration | Verified | Verified via iPhone hotspot |

## Evidence and audit chronology (CST)
| Time | Evidence |
|---|---|
| Dec 5, 22:48 | Linux-to-Linux grant update in audit log |
| Dec 6, 08:01 | CHROMIE registration in audit log |
| 08:14 | CHROMIE grant change in audit log |
| 08:57 | Zabbix dashboard: CPU 1.21%, memory 11.29%, 2.53 values/sec |
| 09:58 | MACKIE connected after controlled restart |
| 10:54 | MACKIE policy update in audit log |
| 10:56 | MACKIE authenticated to Beelink |
| 11:11 | MACKIE dashboard: memory 11.04%, 2.56 values/sec |
| 11:22 | MACKIE hotspot and dashboard screenshot: memory 11.08%, 2.55 values/sec |

Evidence transcribed from operator terminal output, screenshots and confirmation; raw captures are not published to protect identifiers, session cookies and account information. The values are point-in-time samples, not uptime or performance guarantees. Zabbix had one monitored host in the observed dashboard.

## Remaining work
Key-based SSH authentication and controlled security updates; review durable DNS/addressing for the local web service, unattended restart and failover, further host monitoring and backup scheduling. Existing Beelink reliability investigation remains open. Cloud storage, virtual server and GPU services are proposed only; no purchase or deployment is represented here.

**Engineering principle:** Enterprise thinking. Small-business budgeting. Security by design. Measurable results. Visual documentation.
