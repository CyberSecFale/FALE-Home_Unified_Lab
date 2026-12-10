# Network topology audit — December 7, 2026 (Central)
Bobby traced physical cables and reconciled them with router and managed-switch observations. Earlier diagrams are historical, not authoritative.

- Primary router: WAN and LAN1 negotiated 2.5 Gbps; LAN2–4 negotiated 1 Gbps; LAN5 unused. Primary AI workstation, monitoring server, and Windows workstation connect directly to router LAN1, LAN2 and LAN4 respectively.
- LAN3 feeds the managed eight-port switch through a passive patch panel; managed switch uplink and downstream Linksys uplink negotiated 1 Gbps. Desk outlet is intentionally open; a link-down state is expected. Downstream connections serve a console, printer and standby patch-panel outlets.
- Managed switch showed one 100 Mbps link to an otherwise largely unused Netgear switch, with zero bad packet counters on active ports. A second cable reaches Netgear from Linksys. This creates a potential redundant Layer 2 path; whether forwarding loop exists is unverified. No disconnection or loop-prevention change was confirmed before closeout.
- Router client reservations confirmed for primary systems; retain server reservation because Nginx binding and scoped Windows firewall rule depend on it.
- Managed switch model TL-SG108E identified; firmware review, VLAN and loop prevention inspection, actual uplink utilization and Netgear isolation remain pending. Do not force link speeds or run disruptive cable tests without approval.

Public record omits private addresses, MACs and detailed patch-panel routing. Internal inventory retains exact port mapping. Next: verify Netgear has no dependent devices, disconnect redundant links one at a time with local access, repeat baseline and document results.

## Subsequent engineering milestone — December 9

See [ISP escalation and third-party diagnostic validation](2026-12-09-spectrum-isp-escalation.md) for the later WAN incident and provider coordination. The topology audit supplies local diagnostic context; it does not establish the ISP incident's root cause.
