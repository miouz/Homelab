# Libvirt commands

Related: [[Ubuntu lab]], [[VM networking troubleshooting]]

All commands in the next sections run on the **host**. Names such as vnet1 and
the DHCP address can change; inspect current state before reusing them.

## Read-only inspection

```bash
# VM state and guest address reported from leases
virsh --connect qemu:///system list --all
virsh --connect qemu:///system domstate ubuntu-lab
virsh --connect qemu:///system domifaddr ubuntu-lab

# Interface attachment, link state, and traffic counters
virsh --connect qemu:///system domiflist ubuntu-lab
virsh --connect qemu:///system domif-getlink ubuntu-lab vnet1
virsh --connect qemu:///system domifstat ubuntu-lab vnet1

# Network state, configuration, and DHCP leases
virsh --connect qemu:///system net-info default
virsh --connect qemu:///system net-dumpxml default
virsh --connect qemu:///system net-dhcp-leases default

# Storage pools and volumes (the named pool may not exist after --force)
virsh --connect qemu:///system pool-list --all
virsh --connect qemu:///system pool-info ubuntu-lab
virsh --connect qemu:///system pool-dumpxml ubuntu-lab
virsh --connect qemu:///system vol-list ubuntu-lab
```

An empty lease list does not by itself prove the guest has no address. A pool
being active does not prove QEMU can access its files.

## Console and reboot — used during troubleshooting

```bash
virsh --connect qemu:///system console ubuntu-lab
virsh --connect qemu:///system reboot ubuntu-lab
```

Exit console with Ctrl+]. Reboot requests a guest restart and interrupts service.
Our guest has SSH key access; a console password was not configured.

## Lifecycle commands — reference for future practice

These are documented for learning; graceful shutdown and restart were not
verified as a complete exercise during this session.

```bash
virsh --connect qemu:///system shutdown ubuntu-lab
virsh --connect qemu:///system domstate ubuntu-lab
virsh --connect qemu:///system start ubuntu-lab
```

Shutdown is a request: verify the state before starting again. `destroy` means
an immediate power-off; `undefine` removes the persistent VM definition. Neither
should be used casually as an alternative to graceful shutdown.

## OPNsense management network

The dedicated `opnsense-mgmt` network connects Omarchy's `virbr-mgmt` bridge
to OPNsense OPT2. Its current definition uses `<forward mode='open'/>` so
Tailscale traffic can be forwarded to the management interface. Host UFW,
Tailscale access policy, and the OPNsense OPT2 rule restrict that path. Keep
the actual addresses and MACs in a private inventory; the
[OPNsense runbook](OPNsense%20runbook.md) explains the access policy.

Inspect the current definitions before changing anything:

```bash
virsh -c qemu:///system net-info opnsense-mgmt
virsh -c qemu:///system net-dumpxml --inactive opnsense-mgmt
virsh -c qemu:///system domiflist opnsense
```

To create the network from a locally prepared XML file, set `MGMT_XML` to
its path. The file needs the `opnsense-mgmt` name, the `virbr-mgmt` bridge,
`<forward mode='open'/>`, and the host's management address. Defining the
network registers it; starting it creates the bridge; autostart makes it
available after host boot.

```bash
virsh -c qemu:///system net-define "$MGMT_XML"
virsh -c qemu:///system net-start opnsense-mgmt
virsh -c qemu:///system net-autostart opnsense-mgmt
```

Attach a new virtual NIC only if `domiflist opnsense` does not already list
`opnsense-mgmt`. `--live` attaches it now and `--config` preserves it in the
VM definition. Omitting `--mac` lets libvirt generate a unique MAC; read it
from `domiflist` to identify the interface inside OPNsense.

```bash
virsh -c qemu:///system attach-interface opnsense \
  --type network --source opnsense-mgmt --model virtio --live --config
virsh -c qemu:///system domiflist opnsense
```

To **redefine an active network**, first save its current XML somewhere
private, edit a copy, and inspect the diff. `net-define` changes the
persistent definition; `net-destroy` and `net-start` are needed to activate
the new network mode. These two commands briefly disconnect OPNsense
management access, so keep its local VNC console available.

```bash
virsh -c qemu:///system net-dumpxml --inactive opnsense-mgmt > "$MGMT_XML_BEFORE"
virsh -c qemu:///system net-define "$MGMT_XML_UPDATED"
virsh -c qemu:///system net-dumpxml --inactive opnsense-mgmt
virsh -c qemu:///system net-destroy opnsense-mgmt
virsh -c qemu:///system net-start opnsense-mgmt
```

After the network restart in the setup session, OPNsense's existing `vnet`
tap had lost bridge membership. Check the current tap name in `domiflist` and
set `MGMT_TAP` locally. Reattach that same tap only if `bridge link` does not
show `master virbr-mgmt`; do not add another VM NIC.

```bash
virsh -c qemu:///system domiflist opnsense
bridge link show dev "$MGMT_TAP"
# Only if the existing tap has no bridge master:
sudo ip link set dev "$MGMT_TAP" master virbr-mgmt
bridge link show dev "$MGMT_TAP"
```

Expect `master virbr-mgmt state forwarding` after reattachment. Then check
the direct OPNsense GUI from Omarchy and the routed path from the MacBook as
described in the runbook. The tap name can change after a VM restart.

## Host network diagnostics

```bash
ip addr show dev virbr0
ip link show dev vnet1
ip neigh show dev virbr0
sudo ss -lunp 'sport = :67'
sudo ss -luntp 'sport = :53'
sudo journalctl -b --no-pager -u virtnetworkd.service
sudo ufw status verbose
sudo nft list ruleset
```

These inspect state. Review logs before sharing them. Packet capture is described
in [[VM networking troubleshooting]].

## Connect from the host

```bash
ssh ubuntu@GUEST_IP
```

Replace `GUEST_IP` with the current DHCP lease before running the command.

## Inside the guest

```bash
sudo cloud-init status --wait
ip route
resolvectl --no-pager status
getent ahostsv4 archive.ubuntu.com
curl -4 -I --connect-timeout 5 --max-time 15 https://archive.ubuntu.com
```

These check provisioning, routing, DNS configuration, name resolution, and IPv4
HTTPS in that order. Curl requests headers only and limits connection/total time.
