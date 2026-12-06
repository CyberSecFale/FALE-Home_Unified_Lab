# Beelink local monitoring console and session closeout

> **Later verification — December 5 (Central Time):** [Monitoring, alerts, and database recovery](2026-12-05-beelink-alerts-backup-recovery.md) records verified CPU/GPU/NVMe readings, post-reboot SSH, portrait login positioning, problem/recovery emails, and isolated Zabbix database restoration. Pending lists below describe this earlier checkpoint. Power-interruption investigation, external storage qualification, and a complete service rebuild remain open.

**Closeout recorded:** December 5, 2026 (UTC), continuing the December 4 deployment.  
**Owner:** Bobby Falero, FALE Network Solutions  
**Result:** The Beelink now drives the AOC monitor with a local Xfce desktop, a Zabbix browser window on the left and a terminal on the right. Mouse-operated screenshots work. Login startup entries are configured; a fresh-login and controlled-reboot test remain pending.

[Lab overview](../../README.md) · [Zabbix deployment](2026-12-04-zabbix-beelink-monitoring.md) · [Monitoring roadmap](../plans/centralized-hardware-monitoring.md)

## Problem and result

I wanted to view monitoring and use a terminal at the rack without keeping the Chromebook on. The Beelink already hosted Zabbix, but initially had only a text console. I installed a local desktop and browser, logged in on the AOC display and opened the existing Zabbix frontend. The final screen showed both the dashboard and a local shell at the same time.

During the evening session, the Chromebook also lost SSH connectivity after switching to another saved Wi-Fi network. Returning it to the Flint 2 network restored the connection. These were separate problems: client network selection affected remote administration, while the desktop installation provided a display directly on the server.

## Verified checkpoint

| Area | Observed evidence | Limit of the result |
|---|---|---|
| Remote access | SSH login succeeded after the owner removed the unwanted saved Wi-Fi network and rejoined the lab network | This establishes local-network access, not offsite access or detailed router-policy behavior |
| Desktop | LightDM login followed by an Xfce desktop on the AOC | Login and current graphical session verified; no reboot test |
| Local browser | Firefox displayed the existing Zabbix dashboard | Browser runs on the Beelink; no Chromebook session is needed to drive this display |
| Window layout | Zabbix left, terminal right | Current layout verified; restoration of exact window positions untested |
| Display power settings | `xset q` showed screensaver timeout `0` and `DPMS is Disabled` | Current X11 session only; separate locker and system-suspend behavior untested |
| Login entries | Keep AOC awake, Zabbix dashboard and Beelink terminal were checked, each with trigger `on login` | Presence and trigger verified; automatic execution after a fresh login untested |
| Screenshots | xfce4-screenshooter installed; owner reported success and supplied a direct desktop capture | A clickable panel button works; the keyboard Print Screen binding was not repaired or tested |
| Monitoring | Zabbix server running; one available host; 189 items shown as 178 enabled, 11 disabled and 0 unsupported | Point-in-time dashboard evidence, not an uptime or performance baseline |

## Network troubleshooting

An SSH attempt with a ten-second connection timeout expired before authentication. The Beelink's local console still showed its expected address, and `ss` showed listeners on IPv4 and IPv6 port 22. Some earlier commands had been entered in the Chromebook's Linux guest; those results were not used as evidence of the Beelink's listener state.

The owner found that the Chromebook had automatically connected to the upstream household Wi-Fi while away. He removed that saved network, kept the Flint 2 connection, and successfully authenticated to the Beelink. No server firewall expansion or SSH reinstallation was needed for that successful retry. The observation supports network selection as the immediate access problem; the exact upstream routing or filtering mechanism was not investigated.

## Desktop deployment

Before installation, `display-manager.service` was absent and the package checks showed Xfce, LightDM and Firefox were not installed. Memory output showed approximately 26 GiB total and 25 GiB available.

The following commands were run on the Beelink:

```bash
sudo apt update
sudo apt install xfce4 xfce4-terminal xorg lightdm lightdm-gtk-greeter firefox
sudo systemctl set-default graphical.target
sudo systemctl start lightdm
```

Installation completed and the local login screen appeared. After signing in, I opened Firefox at the existing lab frontend address and arranged it beside the terminal. The final arrangement uses the browser on the left and terminal on the right. The display is a local server desktop, not an SSH-forwarded browser or a remote desktop session.

The frontend remains HTTP on its existing LAN address and port 8080. Public examples below use `LAB_SERVER_IP` as a placeholder; it must be replaced with the locally verified address. The service was bound to the LAN address, so loopback was not substituted as an assumed equivalent.

## Keeping the display visible

Inside the local graphical terminal, I ran:

```bash
xset s off -dpms
xset q
```

The query returned screensaver timeout `0` and disabled DPMS. The displayed 600-second DPMS timer values were inactive with DPMS disabled.

The following startup entries were configured through **Session and Startup → Application Autostart**. The supplied photograph verifies that all three names were checked with an `on login` trigger; the intended commands are recorded here for the next verification.

| Entry | Command |
|---|---|
| Keep AOC awake | `xset s off -dpms` |
| Zabbix dashboard | `firefox http://LAB_SERVER_IP:8080/` |
| Beelink terminal | `xfce4-terminal` |

These entries run after a desktop login. Automatic login was not configured. The settings photograph still showed **Screen Locker** enabled, and this work did not establish that all locking or system suspension was disabled. Automatic session saving was advised against to avoid duplicate restored windows, but its final checkbox state was not captured.

## Mouse-operated screenshots

The Print Screen key was not working for the owner. A mouse-operated capture button offered a usable alternative on the current keyboard:

```bash
sudo apt install xfce4-screenshooter
```

The package log confirmed version `1.11.1-1build1`. I added **Screenshot** through the panel's **Add New Items** dialog. The owner confirmed it worked and supplied a desktop capture showing the dashboard, terminal and screenshot button. No screenshot was uploaded to an external image-hosting service for this case study.

## Monitoring and operational observations

The earlier CPU temperature item and initial NVMe SMART health readings remain the verified monitoring baseline. This evening's desktop work did not create the GPU item or verify the SSD temperature row in Latest data.

The dashboard showed two change notifications: `/etc/passwd has been changed` and `Number of installed packages has been changed`. They are consistent with recent software/account changes, but the exact changes were not audited; they were not dismissed as proven benign. The final package output reported deferred restarts for several services. No controlled reboot or post-reboot health check was performed.

The dashboard clock displayed UTC and a date different from the desktop's date in the final capture. The next session should inspect the clock widget, time-zone preferences and host time before drawing a conclusion about clock accuracy. Browser zoom was 60% to fit the standard dashboard; a simpler dashboard with larger text remains a usability improvement.

## Resume checklist

1. Verify the three startup commands, then test a normal desktop logout and login when no work is running. Confirm both applications reopen and `xset q` still reports timeout `0` and disabled DPMS. Check window placement separately; do not assume the side-by-side geometry is saved.
2. Observe idle display/locking behavior, review the enabled locker, and align the clock/widget presentation. Test full service startup during a separately planned controlled reboot.
3. In **Monitoring → Latest data**, select **Zabbix server** and filter for `temperature`. Confirm an actual SSD temperature value alongside the existing CPU reading.
4. Add the already-tested GPU key `sensor[amdgpu-pci-6500,temp1]` as Numeric (float), units °C, one-minute interval; verify its frontend value.
5. Build a readable CPU/GPU/SSD dashboard, review the change alerts and validate problem/recovery notifications safely.
6. Add other hosts one at a time. Linux, Windows, Intel macOS and Chromebook sensor coverage need separate validation; a Chromebook Linux guest is not proof of physical ChromeOS sensor access.
7. Continue the roadmap's access, backup/restore and independent-availability checks.

## Evidence and scope

This record is based on owner-supplied terminal results, photographs, a direct desktop screenshot and the owner's confirmation that capture worked. It records observed milestones, not a complete timesheet. No new work duration or billing is assigned. Credentials, private addresses, login identifiers, device serial numbers and raw screenshots are excluded from the public record.

## Technical references

- [Xfce Session and Startup](https://docs.xfce.org/xfce/xfce4-session/preferences)
- [X11 xset manual](https://xorg.freedesktop.org/archive/X11R6.7.0/doc/xset.1.html)
- [Xfce screenshot panel button](https://docs.xfce.org/apps/xfce4-screenshooter/panel-plugin)

References explain the tools; the validation limits are stated above.
