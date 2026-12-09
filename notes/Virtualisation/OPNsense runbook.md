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

Confirm the site LAN address in the console. The gateway observed from `ubuntu-lab` was `SITE_GATEWAY_IP`. From Omarchy, check how the host would reach it:

```bash
ip route get SITE_GATEWAY_IP
virsh -c qemu:///system net-info site-lan
```

The first command shows the selected route. The second identifies the libvirt bridge to compare it with. If Omarchy already has an authorized path to the site LAN, open `https://SITE_GATEWAY_IP/` in its browser using the console-confirmed address. A route via the home router explains why the host may lack direct access.

During setup, an unused IP temporarily assigned to the correct lab bridge gave Omarchy a direct route to the web interface. That address was removed afterward. For local recovery, use VNC first. If you need the web interface, see the [existing VNC and temporary bridge access notes](VM%20networking%20troubleshooting.md#recover-opnsense-access-using-local-vnc).

## How the lab was set up

The first OPNsense setup routed one isolated Ubuntu LAN. It was later split into two libvirt networks so the website and personal assistant could have separate policies.

```text
Home LAN / Internet
  └─ libvirt NAT → OPNsense WAN
       ├─ site-lan   → ubuntu-lab
       └─ hermes-lan → hermes
```

Each LAN has its own bridge and subnet. OPNsense provides DHCP and the default gateway. Both guests could resolve DNS through their gateways and reach the Ubuntu archive over IPv4 HTTPS. OPNsense blocks routed private IPv4 destinations with an exception for gateway DNS. Tailscale grants control management access over the tailnet, including SSH from the Mac to both guests.

On Omarchy, use `virsh -c qemu:///system domiflist opnsense` to see the networks and MAC addresses attached to the firewall VM. Match those MAC addresses to `ifconfig` in the console if you need to identify the corresponding OPNsense interfaces. The Hermes bridge kept the Linux device name `virbr-lab` after the libvirt network rename. [Phase 2 setup and verification](Phase%202%20networking.md)

## Check the Ubuntu DHCP reservation

1. In the web interface, identify the DHCP service enabled for the site LAN. Check its active leases and its configured reservations, which may be called static mappings or hosts depending on the service.
2. Look for `ubuntu-lab` by MAC address `UBUNTU_MAC`. Inside the guest, `cat /sys/class/net/enp1s0/address` shows the MAC and `ip -br -4 addr show dev enp1s0` shows its current IPv4 address.
3. The last observed guest address was `UBUNTU_SITE_IP`. An active lease shows the address currently assigned. A matching configured reservation identifies the address intended to stay stable for the future K3s worker to reach. The reservation still needs to be checked.

[OPNsense DHCP reservations](https://docs.opnsense.org/manual/dhcp.html#reservations)

## Recover after losing access

1. Open VNC and compare the console's interface assignments and IP addresses with the expected topology. Check the management machine's route to the LAN address.
2. If the route is correct and the web service appears down, select **Restart web interface** in the console and retry HTTPS.
3. If a configuration change caused the lockout, use **Restore a configuration** or **Restore a backup** in the console and select a known-good revision from before the change. Review the revision before confirming. This rolls back the firewall configuration and can interrupt connectivity on both LANs. [OPNsense configuration backups](https://docs.opnsense.org/manual/backups.html)
4. Verify that each guest still has the expected address and gateway, can resolve DNS, and can reach the Ubuntu archive via HTTPS. Confirm Tailscale SSH from the Mac and repeat a denied connection from the Phase 2 table while checking the OPNsense firewall log for the matching block. [Phase 2 test results](Phase%202%20networking.md#policy-and-observed-results)
