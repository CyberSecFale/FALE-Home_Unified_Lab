# Beelink display recovery and Chromebook SSH troubleshooting

**Work date:** December 4, 2026 (America/Chicago)  
**Owner:** Bobby Falero · FALE Network Solutions  
**Outcome:** Local console access on an AOC monitor and an authenticated Chromebook-to-Beelink SSH session were verified. The cause of the original no-video condition remains undetermined.

[Lab overview](../../README.md) · [Deployment record](2026-12-04-home-lab-deployment.md)

## Problem and scope

The Beelink Ubuntu mini PC initially produced no visible output on either the portable Arzopa monitor or an AOC 27-inch monitor. The Arzopa worked when connected to the LENNY workstation. Remote administration from the Chromebook also failed, complicating diagnosis.

The session treated display availability, client restrictions, server service state, network reachability, command syntax and authentication as separate checks. Its successful remote-access result applies to the local lab network.

## Environment

| Component | Role and evidence |
|---|---|
| Beelink mini PC | Ubuntu lab server; login banner reported Ubuntu 26.04.1 LTS |
| AOC 27-inch monitor | Local server console; working login and shell photographed |
| Arzopa portable monitor | Working on LENNY; successful connection to Beelink not demonstrated |
| Acer Chromebook ("Chromie") | SSH client in the existing Linux environment named `penguin` |
| Flint 2 GL-MT6000 | Lab network; Chromebook connection to its Wi-Fi confirmed |
| Spectrum Wi-Fi | Chromebook's previous network before switching to the lab Wi-Fi |

## Investigation and actions

| Check | Observation | Action or interpretation |
|---|---|---|
| Display isolation | Arzopa worked on LENNY; Beelink initially had no picture on either display | Narrowed the investigation toward the Beelink/display path without proving a failed component |
| Local console | Later photographs showed the AOC displaying Ubuntu and a logged-in server shell | Confirmed current video output and local access; exact recovery action was not recorded |
| ChromeOS SSH launcher | Built-in SSH panel displayed an administrator restriction | Opened the available `penguin` Linux terminal and used its OpenSSH client; no administrator policy change was recorded |
| Command execution context | Early diagnostic results came from `penguin`, the client | Repeated server checks at the Beelink's local console; client service state was not treated as server evidence |
| Server service and address | `systemctl is-active ssh` returned `inactive`; `hostname -I` later confirmed the server's current addresses | Ran `sudo systemctl start ssh` and verified `active`; used the confirmed LAN address for the connection |
| Network reachability | SSH reported `Network is unreachable`; Linux had a default route, while the Chromebook was on Spectrum Wi-Fi | Checked ChromeOS network membership and switched to the Flint 2 Wi-Fi |
| Command syntax | A trailing `~` made the destination invalid and produced a hostname-resolution error | Removed the extra character before retrying |
| Authentication and session | Host-key acceptance and a password prompt were followed by the server's Ubuntu banner and remote shell | Confirmed an authenticated SSH session from Chromebook to Beelink |

## Commands used

These are the commands used during the session, grouped by the machine where they belong. Public connection examples replace the actual login and address with `LAB_USER` and `LAB_SERVER_IP`; substitute locally verified values before running them.

On the **Beelink local console**:

```bash
systemctl is-active ssh
sudo systemctl start ssh
systemctl is-active ssh
hostname -I
```

In the **Chromebook Linux terminal**:

```bash
ip -4 route
ssh -o ConnectTimeout=10 LAB_USER@LAB_SERVER_IP
```

For repeat connections, the shorter form is:

```bash
ssh LAB_USER@LAB_SERVER_IP
```

The shell prompt identifies the current machine and is not part of a command. An SSH password prompt does not echo typed characters.

## What the evidence establishes

- The AOC displayed a working local Ubuntu console, and the Chromebook later displayed a remote server shell.
- The Chromebook's initial Wi-Fi selection and the later malformed destination were observed obstacles. The network mismatch is consistent with the failed route; router forwarding and firewall rules were not inspected in this session.
- Starting the server's SSH service produced an `active` result. This does **not** establish that SSH had been disabled: Ubuntu supports socket activation, and neither `ssh.socket` nor the listener state was captured before the manual start.
- The final login banner reported 33.5 °C, 2% memory use and 10.9% root-filesystem use. These are point-in-time banner readings, not validated sensor telemetry or a full server-readiness assessment.
- The client accepted the host key and completed password authentication. An independent fingerprint comparison was not documented, so verified host-key identity and key-based authentication are not claimed.

## Later recurrence and local desktop — December 5 UTC

The Chromebook later timed out connecting to SSH after automatically joining the upstream household Wi-Fi. The Beelink still had its expected address, and a local listener check showed IPv4 and IPv6 port 22 listeners. Removing the unwanted saved Wi-Fi connection and returning to Flint 2 restored authenticated access. This supports client network selection as the immediate obstacle; detailed router routing/filtering was not inspected.

The Beelink also gained a working local Xfce desktop, Zabbix/terminal split screen and screenshot button. See the [console closeout](2026-12-05-beelink-local-monitoring-console.md); original video-failure attribution and controlled-reboot validation remain unresolved.

## Remaining work

- Identify the original display failure if it recurs, and test the Arzopa directly with the Beelink.
- Inspect SSH socket/service startup configuration and verify reconnection after a controlled reboot; persistence was not tested here.
- Record the server's address allocation and consider a DHCP reservation to make future connections predictable.
- Independently compare the server's host-key fingerprint and assess key-based login.
- Validate offsite/private-overlay access separately. Chromebook Tailscale enrollment and remote access from outside the lab were not established.
- Follow the [monitoring roadmap](../plans/centralized-hardware-monitoring.md). Later the same day, Zabbix deployment, browser dashboard access, CPU temperature and initial NVMe health collection were verified in a [separate case study](2026-12-04-zabbix-beelink-monitoring.md); additional sensor items, notifications and controlled-reboot validation remain pending.

## Evidence and documentation boundaries

This case study is based on owner-supplied photographs, terminal results and the observed troubleshooting sequence. Raw screenshots, private addresses, account names, Wi-Fi identifiers and host-key material are omitted from the public record.

A long power-button hold and a power disconnect were suggested during diagnosis, but the owner did not confirm which action restored video. No reboot, power-cycle or hardware-repair cause is assigned. The successful SSH banner was captured at approximately 12:36 p.m. Central Time, based on its displayed UTC timestamp; it is not a measure of session duration.

## Technical references

- [Ubuntu: SSH socket activation](https://discourse.ubuntu.com/t/sshd-now-uses-socket-based-activation-ubuntu-22-10-and-later/30189/1) — why an inactive service alone is insufficient to diagnose an unavailable listener.
- [ChromeOS: SSH in Terminal System App policy](https://chromeenterprise.google/intl/en_au/policies/system-terminal-ssh-allowed/) — scope of the built-in SSH feature restriction.

These references explain platform behavior; they do not establish additional tests on this lab.
