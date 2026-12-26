# Operation LENNY — Remote Visual Monitoring

**Date:** December 26, 2026 (CST)  
**Technical implementation:** Bobby Falero | FALE Network Solutions  
**AI engineering collaboration:** AI-JAKK (OpenAI ChatGPT)  
**Status:** Two-camera image delivery verified; long-duration reliability and audio pending.

## Objective

I wanted to check my HomeLab remotely using existing equipment and private connectivity, without opening public camera ports or purchasing new hardware. I extended the secure remote administration environment to deliver two camera views to my MacBook Air (MACKIE).

## Architecture

```mermaid
flowchart TD
 M["MACKIE browser"] --> T["Loopback SSH forwarding<br/>over Tailscale"]
 T --> S["LENNY Python camera dashboard<br/>loopback-only service"]
 S --> C1["Camera 1<br/>Image verified"]
 S --> C2["Camera 2<br/>Image verified"]
 S -.-> A["On-demand listening<br/>Proposed"]
 M -.-> P["Push-to-talk<br/>Proposed"]
 P -.-> O["LENNY speakers<br/>Proposed"]
 classDef verified fill:#d8f3dc,stroke:#237a40,color:#153d23
 classDef planned fill:#e2e8f0,stroke:#64748b,color:#334155
 class M,T,S,C1,C2 verified
 class A,P,O planned
```

Green denotes observed functionality; dashed links are future design objectives, not deployments.

## Investigation and implementation

- I verified the existing SSH tunnel listener and its destination using macOS process and socket inspection.
- The first FFmpeg HTTP streaming attempt was unstable. I observed connection resets, an absent server listener after failure and corrupted camera input warnings. A raw MJPEG copy and a subsequent re-encoding attempt did not establish reliable browser playback.
- I moved to a Python camera dashboard with stable Linux device paths, on-demand viewing and a loopback-bound service. Installation output showed both devices present and the service enabled; a subsequent socket check confirmed its local listener.
- I verified the new tunnel with process inspection. An attempted duplicate tunnel produced a local address-in-use error; the existing correct tunnel was retained.
- I used curl to validate the HTTP response and dashboard HTML. The browser initially returned “Local access only”; direct address entry subsequently displayed the dashboard. The precise reason for the earlier browser rejection has not been reproduced.
- I started both camera feeds, and the 3:28 PM screenshot showed separate live-view images with both panels labeled “Stream opened.” This verifies simultaneous image delivery at that checkpoint, not measured FPS or extended uptime.

## Validation and scope

| Test | Result |
|---|---|
| Existing SSH tunnel inspected and confirmed | PASS |
| Python HTTP dashboard via loopback tunnel | HTTP 200; HTML verified |
| Browser dashboard | PASS |
| Camera 1 image delivery | PASS |
| Camera 2 image delivery | PASS |
| Both views displayed simultaneously | PASS |
| Long-duration stability, actual delivered FPS | Pending |
| CW001 camera integration | Pending |
| Two-way audio | Proposed |

The dashboard advertises 640×480, a 5 FPS target and no audio or recording. These are configuration/interface targets, not independent benchmark results. No new hardware or service expenditure was reported for this deployment.

## Security and privacy

- Keep the service bound to loopback and access it via existing authenticated SSH connectivity; do not publish it through a router or public tunnel.
- Start feeds only as needed; stop before local OBS use. Device release and behavior after abrupt disconnect should be tested.
- Do not publish private camera photographs, credentials, authentication tokens, raw host addresses or household details.
- Preserve security controls while diagnosing problems.

## Proposed next phase — two-way audio

I plan to evaluate existing microphones and speaker outputs, then test an on-demand encrypted audio listener and optional push-to-talk. Audio will be off by default, with clear controls and no persistent recording by default. Future optional sound-event alerts would require separate approval and false-positive/false-negative testing; they are not a substitute for direct welfare checks.

## Next validation

1. Confirm sustained playback, stop/restart behavior, camera release and recovery after SSH disconnect.
2. Inventory available Linux audio inputs and outputs without capturing audio.
3. Test on-demand listening, volume-limited speaker output and push-to-talk independently.
4. Document audio privacy controls and verify on authorized devices before expanding the system.

**Engineering principle:** Build it. Understand it. Secure it. Test it. Document it.
