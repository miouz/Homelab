# OPNsense access and recovery

## Open the local console

On Omarchy, check the firewall VM and find its graphical display:

```bash
virsh -c qemu:///system domstate opnsense
virsh -c qemu:///system vncdisplay opnsense
```

These commands report the VM state and VNC display. If the VM is running and the display is `127.0.0.1:0`, connect your VNC viewer to that local display. Display `:0` corresponds to TCP port 5900 if the viewer asks for a port. Use the actual display returned by libvirt. Log in with your existing OPNsense console credentials. The graphical console worked during setup while the serial console stayed blank.

The console shows the interface assignments and addresses. To inspect link state and addresses in more detail, select **Shell**, run `ifconfig`, and type `exit` to return to the menu. Use the labels on the installed console to identify menu options. **Assign interfaces** and **Set interface(s) IP address** change network configuration. [OPNsense console reference](https://docs.opnsense.org/manual/install.html#console)

## Reach the web interface

Use the dedicated OPT2 management address from Omarchy. From the MacBook,
connect Tailscale first and use the same address. Omarchy owns the host
address on `virbr-mgmt`; OPNsense owns the other address on OPT2. The
MacBook's Tailscale route covers only the OPNsense management host. Neither
`ubuntu-lab` nor Hermes is an administration jump host. Obtain the current
management address from the OPNsense VNC console and set it locally as
`MGMT_FW_IP` before using the commands below; do not commit a local value.

Check the direct path from Omarchy:

```bash
ip route get "$MGMT_FW_IP"
curl -k -o /dev/null -w 'HTTP %{http_code}\n' \
  --connect-timeout 5 --max-time 10 "https://$MGMT_FW_IP/"
```

Expect `dev virbr-mgmt` with Omarchy's bridge address and an HTTP response.
A `curl -I` HEAD request returned HTTP 403 during setup, while a normal GET returned 200;
use the browser or the GET check above. The browser may warn about the existing
self-signed OPNsense certificate.

The SITE gateway remains separate from the management path.
Omarchy previously routed that address through the home router, and
`ubuntu-lab` timed out connecting to its HTTPS port. The older temporary
bridge-access method is recorded in the
[network troubleshooting notes](VM%20networking%20troubleshooting.md#recover-opnsense-access-using-local-vnc).

## Dedicated management path: decision and configuration

The management network separates firewall administration from the OPNsense
WAN, SITE workload network, and Hermes LAN. The selected path is:

```text
MacBook (Tailscale device)
    -> Omarchy (Tailscale subnet router)
    -> opnsense-mgmt / virbr-mgmt (host management address)
    -> OPNsense OPT2 / vtnet3 (firewall management HTTPS)
```

The current libvirt network definition is an `open` network with no DHCP
server. Libvirt does not add a forward filter for this mode, so host and
tailnet access must be constrained by the host firewall and Tailscale access
policy. This replaced an initially isolated network after libvirt's reject
rule blocked forwarded MacBook traffic. The network definition is persistent
and autostarts, but behavior after a host or OPNsense VM reboot has not yet
been verified.

```xml
<network>
  <name>opnsense-mgmt</name>
  <forward mode='open'/>
  <bridge name='virbr-mgmt' stp='on' delay='0'/>
  <ip address='HOST_MGMT_IP' netmask='255.255.255.0'/>
</network>
```

This is a template: replace `HOST_MGMT_IP` with the host's management address
before defining a network. The setup used `virsh -c qemu:///system net-define`,
`net-start`, and `net-autostart` for this network. OPNsense's fourth NIC was
attached with:

```bash
virsh -c qemu:///system attach-interface opnsense \
  --type network --source opnsense-mgmt --model virtio --live --config
```

The setup specified a MAC explicitly; this public example lets libvirt
generate one. Read the actual MAC with `virsh -c qemu:///system domiflist
opnsense` when matching the NIC inside OPNsense.

In the OPNsense VNC console, **Assign interfaces** preserved WAN=`vtnet0`,
LAN=`vtnet1` (Hermes), and SITE=`vtnet2` (`ubuntu-lab`), then assigned
OPT2=`vtnet3`. **Set interface(s) IP address** set OPT2 to a static IPv4
address in the management subnet with a 24-bit prefix and no gateway, IPv6
address, or DHCP server. The existing HTTPS protocol and certificate were retained; web GUI defaults were not
restored. The console showed all four addresses afterward.

On **Firewall → Rules → OPT2**, the management rule is IPv4 TCP, source
the Omarchy management bridge address, destination **This Firewall**, port HTTPS (443),
description `Omarchy management https`. The automatic LAN anti-lockout rule
had allowed Hermes to reach the GUI on the LAN address; after management access
was established, the LAN firewall log showed Hermes traffic to port 443
blocked by `Block local network access`. The LAN-to-LAN-address `domain`
rule is DNS on TCP/UDP port 53 and remains needed for Hermes name resolution.

Omarchy already had `net.ipv4.ip_forward = 1`. UFW defaults to deny routed
traffic; the following scoped forwarding rule was added. Set `MACBOOK_TS_IP`
and `MGMT_FW_IP` locally from Tailscale status and the OPNsense console before
using this command:

```bash
sudo ufw route allow in on tailscale0 out on virbr-mgmt \
  proto tcp from "$MACBOOK_TS_IP" to "$MGMT_FW_IP" port 443
sudo ufw status numbered
```

It appeared as a forwarding allow from the MacBook Tailscale device to the
firewall management address on TCP/443. Tailscale on Omarchy advertises only the
firewall address, not the whole management subnet:

```bash
sudo tailscale set --advertise-routes="$MGMT_FW_IP/32"
tailscale debug prefs
```

The route was approved in the Tailscale admin console. Its access policy
permits only the MacBook Tailscale device to reach the firewall management
address on TCP/443. Tailscale's default subnet-route SNAT makes the
MacBook's connection appear to OPNsense as Omarchy's bridge address; the
OPT2 rule therefore names that address. The UFW rule was installed, but its
packet counter was not rechecked after the successful MacBook test; do not
claim that rule alone enforces the restriction without checking live counters
and rule order.

## Setup verification and troubleshooting evidence

On 2026-12-10, Omarchy's direct GET to the management GUI returned HTTP 200.
The MacBook's route to the management address selected a Tailscale tunnel, and
the OPNsense web interface worked in its browser. Hermes's GET to the LAN GUI
timed out; an OPNsense LAN firewall log entry showed source Hermes,
destination LAN GUI TCP/443, action
`block`, label `Block local network access`. This confirms those tested paths
at the time of the session, not behavior after a reboot.

When MacBook access initially failed, a capture on Omarchy showed a SYN from
the MacBook Tailscale device arriving on `tailscale0` for the management
GUI, but none leaving for the bridge. The host route lookup selected
`virbr-mgmt`. The decisive check was:

```bash
sudo nft list chain ip libvirt_network guest_input
```

The isolated libvirt network had an `oif "virbr-mgmt" ... reject` rule with
23 matched packets. After saving the previous network XML, the persistent
definition was changed to `<forward mode='open'/>` and the network was
restarted with `virsh net-destroy` and `virsh net-start`. Restarting it left
the existing OPNsense tap `vnet5` outside the bridge even though `domiflist`
still listed the NIC. It was reconnected with:

```bash
bridge link show dev vnet5
sudo ip link set dev vnet5 master virbr-mgmt
bridge link show dev vnet5
```

The second bridge check showed `master virbr-mgmt state forwarding`; Omarchy
then received HTTP 200, followed by successful MacBook access. A future
`vnet` number can differ: use `virsh -c qemu:///system domiflist opnsense`
and match the NIC's MAC observed locally before reconnecting a tap. Do not replay
the `ip link` command unless the tap has actually lost bridge membership.

## How the lab was set up

The first OPNsense setup routed one isolated Ubuntu LAN. It was later split into two libvirt networks so the website and personal assistant could have separate policies.

```text
Home LAN / Internet
  └─ libvirt NAT → OPNsense WAN
       ├─ site-lan      → ubuntu-lab
       ├─ hermes-lan    → hermes
       └─ opnsense-mgmt → Omarchy management bridge
```

Each LAN has its own bridge and subnet. OPNsense provides DHCP and the default gateway. Both guests could resolve DNS through their gateways and reach the Ubuntu archive over IPv4 HTTPS. OPNsense blocks routed private IPv4 destinations with an exception for gateway DNS. Tailscale grants control management access over the tailnet, including SSH from the Mac to both guests.

On Omarchy, use `virsh -c qemu:///system domiflist opnsense` to see the networks and MAC addresses attached to the firewall VM. Match those MAC addresses to `ifconfig` in the console if you need to identify the corresponding OPNsense interfaces. The Hermes bridge kept the Linux device name `virbr-lab` after the libvirt network rename. [Phase 2 setup and verification](Phase%202%20networking.md)

## Check the Ubuntu DHCP reservation

1. In OPNsense, open **Services → Dnsmasq DNS & DHCP → Leases**. The SITE row shows the current lease and whether it is dynamic. A dynamic lease alone does not reserve the address.
2. Open **Services → Dnsmasq DNS & DHCP → Hosts**. Find an entry matching `ubuntu-lab`'s site LAN MAC and address. Inside the guest, `cat /sys/class/net/enp1s0/address` shows its MAC and `ip -br -4 addr show dev enp1s0` shows its current IPv4 address.
3. If the Hosts list is empty, add a host entry with that MAC, its current site LAN address, and host name `ubuntu-lab`; then **Save** and **Apply**. Recheck the Hosts list. This keeps the K3s server address stable for the future worker.

On 2026-12-10, the SITE lease was observed as dynamic and the Dnsmasq Hosts list was empty. The user subsequently reported creating the reservation. Its presence after Apply and address retention after a DHCP renewal have not yet been independently checked.

[OPNsense Dnsmasq DHCP reservations](https://docs.opnsense.org/manual/dnsmasq.html#dhcp-reservations)

## Recover after losing access

1. Open VNC and compare the console's interface assignments and IP addresses with the expected topology. On Omarchy, check `ip route get "$MGMT_FW_IP"`, `virsh -c qemu:///system net-info opnsense-mgmt`, and whether the management tap is attached to `virbr-mgmt`. The MacBook also needs Tailscale connected and the host-specific management route active.
2. If the route is correct and the web service appears down, select **Restart web interface** in the console and retry HTTPS.
3. If a configuration change caused the lockout, use **Restore a configuration** or **Restore a backup** in the console and select a known-good revision from before the change. Review the revision before confirming. This rolls back the firewall configuration and can interrupt connectivity on both LANs. [OPNsense configuration backups](https://docs.opnsense.org/manual/backups.html)
4. Verify that each guest still has the expected address and gateway, can resolve DNS, and can reach the Ubuntu archive via HTTPS. Confirm Tailscale SSH from the Mac and repeat a denied connection from the Phase 2 table while checking the OPNsense firewall log for the matching block. [Phase 2 test results](Phase%202%20networking.md#policy-and-observed-results)
