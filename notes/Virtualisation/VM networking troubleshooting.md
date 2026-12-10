# VM networking troubleshooting

Related: [[Ubuntu lab]], [[Libvirt commands]]

Session: 2026-10-22. Commands below are historical fixes, not a checklist to
rerun blindly. Host commands run on Omarchy; guest commands run inside Ubuntu.

## Missing storage socket

**Symptom:** virt-install could not connect to virtstoraged-sock.
**Evidence:** virtstoraged.socket was installed but inactive.
**Host fix:**

```bash
sudo systemctl start virtstoraged.socket
systemctl is-active virtstoraged.socket
```

**Result:** active. Starting a socket does not enable it for later boots.

## Disk access denied

**Symptom:** QEMU could not access the disk under the home directory.
**Evidence:** `/home/mi` had mode 0700; the error identified traversal permissions.
**Fix:** copied disk and seed ISO to `/var/lib/libvirt/images/ubuntu-lab/`, verified
copies with cmp, and updated the pool target before starting it.
**Result:** VM creation completed. Full migration commands are in the project README.

## DHCP requests received no replies

**Evidence:** guest running, link up, network active, DHCP range configured,
dnsmasq listening on UDP 67. Traffic counters alone did not identify DHCP.
A packet capture showed guest requests with no replies:

```bash
# Host; tcpdump was installed using sudo pacman -S --needed tcpdump
sudo tcpdump -ni virbr0 -e 'udp port 67 or udp port 68'
sudo nft list ruleset
```

UFW counters showed port 67 packets reaching a drop rule.

**Host fix:**

```bash
sudo ufw allow in on virbr0 proto udp from any port 68 to any port 67
virsh --connect qemu:///system net-dhcp-leases default
```

**Result:** lease assigned. Initial DHCP requests use 0.0.0.0, so the rule cannot
require the guest's future subnet address as the source.

## DNS failed despite an address and route

**Evidence:** guest used the libvirt bridge address as DNS and gateway, but getent returned no
addresses. UFW status showed DNS allowances were missing.

**Host fix:**

Replace `DEFAULT_SUBNET_CIDR` and `BRIDGE_IP` with values from
`virsh -c qemu:///system net-dumpxml default` before running these commands.

```bash
sudo ufw allow in on virbr0 proto udp from DEFAULT_SUBNET_CIDR to BRIDGE_IP port 53
sudo ufw allow in on virbr0 proto tcp from DEFAULT_SUBNET_CIDR to BRIDGE_IP port 53
```

**Guest verification:**

```bash
getent ahostsv4 archive.ubuntu.com
```

**Result:** IPv4 addresses returned.

## HTTPS timed out after DNS worked

**Evidence:** curl timed out; UFW denied routed traffic with no guest forwarding
allowance. Libvirt NAT rules were present.

**Host fix:**

Replace `DEFAULT_SUBNET_CIDR` with the `default` network's current subnet.

```bash
sudo ufw route allow in on virbr0 from DEFAULT_SUBNET_CIDR to any
```

**Guest verification:**

```bash
curl -4 -I --connect-timeout 5 --max-time 15 https://archive.ubuntu.com
```

**Result:** HTTP 200 OK. This forwarding rule includes reachable LAN destinations;
review its scope when designing isolation. UFW rules are persistent, but behavior
after a host reboot has not been tested.

## Reusable reasoning

1. Check VM state and interface attachment.
2. Check link, bridge, DHCP configuration and listening sockets.
3. Capture traffic to distinguish requests from replies.
4. Inspect firewall rules and counters.
5. Verify address, route, DNS, then outbound connectivity separately.

DHCP and DNS requests go **to the host**: input rules apply. Guest internet
traffic goes **through the host**: forwarding rules apply. Use UFW to manage its
rules rather than editing generated nftables tables directly.

## Phase 2 checks behind OPNsense

See [[Phase 2 networking]] for the intended paths. Run the host commands on
Omarchy and the guest commands inside the affected VM.

### Guest has no DHCP lease

On Omarchy, check VM interface attachments and network state.

```bash
virsh -c qemu:///system domiflist ubuntu-lab
virsh -c qemu:///system domiflist hermes
virsh -c qemu:///system net-info site-lan
virsh -c qemu:///system net-info hermes-lan
```

Expect each VM on its own active lab network. In the guest, run
`ip -br -4 addr` and `ip -4 route show default`. Expect an IPv4 address in
the guest subnet and a default route via its OPNsense gateway. If either is
missing, match the guest and OPNsense interface attachments to the lab bridge,
then check the DHCP service and leases on that OPNsense interface.

### DNS or HTTPS fails

In the guest, test name resolution before HTTPS.

```bash
getent ahostsv4 archive.ubuntu.com
curl -4 -I --connect-timeout 5 --max-time 15 https://archive.ubuntu.com
```

Expect IPv4 addresses followed by an HTTP response. If DNS fails, check the
resolver assigned by DHCP and the gateway DNS rule. If DNS works but HTTPS
times out, filter the OPNsense firewall live log by guest source address and
destination port 443 while retrying. A matching block identifies the rule to
inspect. If neither guest can get out, also check the OPNsense WAN link and
default route.

### SSH times out or rejects the key

From the Mac, check that both devices appear in Tailscale, then try ordinary
SSH to the guest's Tailscale address with the expected Ubuntu account.

```bash
tailscale status
ssh -o ConnectTimeout=5 ubuntu@GUEST_TAILSCALE_IP
```

The Tailscale CLI can also be run from the Mac app bundle at
`/Applications/Tailscale.app/Contents/MacOS/Tailscale`. A timeout calls for
checking tailnet membership, the grant for TCP 22, and whether the guest's SSH
service is listening. On the guest console, use `systemctl status ssh`.
`Permission denied (publickey)` means the guest answered and rejected the
login. Check the account name and which public key is authorized for it.

### Recover OPNsense access using local VNC

On Omarchy, locate the graphical console.

```bash
virsh -c qemu:///system domstate opnsense
virsh -c qemu:///system vncdisplay opnsense
```

Expect a running VM and a display such as `127.0.0.1:0`. Open that local
display in a VNC viewer and check interface assignments, link state, and the
LAN addresses shown by OPNsense. In the setup session, the serial console
stayed blank and the local graphical console worked.

If the web UI is unreachable, run `ip route get OPNsense_LAN_IP` on the host,
substituting the LAN address shown in VNC. A route through the home router
indicates the host lacks a direct route to that lab subnet. During setup, a
temporary address on the correct lab bridge let the host reach the web UI.
If needed, use an unused address in that subnet and remove it after recovery
to restore the intended host isolation. If a firewall rule caused the
lockout, use the console configuration restore option with a known-good
backup, then repeat the allowed and denied tests in [[Phase 2 networking]].
The local VNC path was exercised during setup. A firewall rollback drill
remains to be practised.
