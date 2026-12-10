# Phase 2 networking

Related: [[VM networking troubleshooting]], [[Libvirt commands]]

On 2026-10-27, OPNsense first routed the Ubuntu lab through one isolated LAN.
On 2026-11-29, the lab LAN was split so the website workload and the personal
assistant could have separate firewall policies.
On 2026-12-10, a dedicated management interface was added for Omarchy and
the MacBook; see the [OPNsense management runbook](OPNsense%20runbook.md).

```text
Home LAN / Internet
  └─ libvirt NAT (OPNsense WAN)
       └─ OPNsense (DHCP, DNS, IPv4 firewall)
            ├─ site-lan       → ubuntu-lab
            ├─ hermes-lan     → hermes
            └─ opnsense-mgmt → Omarchy (MacBook via Tailscale)
```

Each lab network has its own bridge and subnet. OPNsense supplies the guest
lease and default gateway. The Hermes bridge retains its original Linux
device name, `virbr-lab`, after the libvirt network rename. Use
`virsh -c qemu:///system net-info hermes-lan` to map the network to its bridge.

## Policy and observed results

| Path | Expected | Evidence from the setup session |
|---|---|---|
| Both guests → DHCP and gateway DNS | Allow | Both obtained leases and resolved names. |
| Both guests → Ubuntu archive via IPv4 HTTPS | Allow | Both returned HTTP 200. |
| Both guests → home router via HTTPS | Deny | OPNsense logged blocks for both guests. |
| Guest → other guest via lab IPv4 or Tailscale SSH | Deny | SSH attempts were blocked on the tested paths. |
| Mac → both guests via SSH over Tailscale | Allow | Key-based login succeeded for both. Hermes still worked after the temporary host bridge address was removed. |
| Hermes → Ollama on Mac via private Tailscale Serve | Allow | The API returned HTTP 200. |
| `ubuntu-lab` → same Ollama endpoint | Deny | The request timed out. |
| Omarchy → OPNsense OPT2 HTTPS | Allow | Direct GET to the management GUI returned HTTP 200. |
| MacBook → OPNsense OPT2 HTTPS via Omarchy | Allow | Mac route selected `utun6`; the OPNsense web GUI opened after the `/32` route and access policy were enabled. |
| Hermes → OPNsense LAN HTTPS | Deny | Request timed out; the firewall log showed Hermes → LAN GUI TCP/443 blocked by `Block local network access`. |

OPNsense handles traffic routed through its interfaces. Tailscale grants
control access between tailnet devices. The SSH tests used key-based SSH over
Tailscale. A timeout is evidence for that specific test path. When testing an
OPNsense rule, correlate the attempt with the interface, destination, port,
and action in the firewall log.

The roadmap also records guest-to-host isolation, Hermes installation and
model routing, and private UI access from the Mac and phone as complete.
Those later checks have no output in the reviewed setup session.
The new management path was verified from Omarchy and the MacBook during the
2026-12-10 session. Host and VM reboot persistence has not yet been tested.
