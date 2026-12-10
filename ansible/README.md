# Ubuntu baseline and K3s server

The libvirt and cloud-init [VM provisioning script](../virtualisation/README.md) creates the Ubuntu guest. Ansible patches the guest, installs the download prerequisites, and boots one K3s server.

## Run from the repository root

Use a controller with Ansible Core and key-based SSH access to the guest. The example inventory expects Python 3 and passwordless sudo on the Ubuntu VM. The VM also needs outbound HTTPS for Ubuntu packages, K3s release downloads, and container images.

```bash
read -r -p 'Guest SSH address: ' UBUNTU_LAB_ADDRESS
read -r -p 'Guest IPv4 address on site-lan: ' K3S_NODE_IP

ansible ubuntu_nodes -i ansible/inventory.example.yml -m ansible.builtin.ping \
  -e "ubuntu_lab_address=$UBUNTU_LAB_ADDRESS"

# Also verify that the regular SSH user can run commands through sudo.
ansible ubuntu_nodes -i ansible/inventory.example.yml \
  -b -m ansible.builtin.command -a 'id -u' \
  -e "ubuntu_lab_address=$UBUNTU_LAB_ADDRESS"

ansible-playbook -i ansible/inventory.example.yml ansible/baseline.yml \
  -e "ubuntu_lab_address=$UBUNTU_LAB_ADDRESS"
```

Use a Bash shell for these prompts. The SSH address can be the guest's Tailscale address or hostname. To find the current site LAN address, run `ip -br -4 addr show dev enp1s0` inside the guest and enter the IP without its CIDR suffix. If Ubuntu reports a pending reboot after patching, reboot and reconnect before starting K3s.

Check whether the package upgrade requested a reboot without exposing any guest secrets:

```bash
ssh "ubuntu@$UBUNTU_LAB_ADDRESS" \
  'if test -e /var/run/reboot-required; then echo "reboot required"; else echo "no reboot required"; fi'
```

Before K3s installation, confirm that OPNsense has a DHCP reservation for the server's site LAN address. The future worker must be able to reach a stable server address. See the [OPNsense runbook](../notes/Virtualisation/OPNsense%20runbook.md#check-the-ubuntu-dhcp-reservation).

```bash
ansible-playbook -i ansible/inventory.example.yml ansible/k3s-server.yml \
  -e "ubuntu_lab_address=$UBUNTU_LAB_ADDRESS" \
  -e "k3s_node_ip=$K3S_NODE_IP"
```

K3s ships containerd and kubectl. The playbook uses the lab LAN address as the Kubernetes node IP and disables bundled Traefik and ServiceLB. Run verification locally on the VM over SSH. Keep the Kubernetes API on private networks and use a stable site LAN address before joining a worker.

```bash
ssh "ubuntu@$UBUNTU_LAB_ADDRESS" 'sudo k3s kubectl get nodes -o wide'
ssh "ubuntu@$UBUNTU_LAB_ADDRESS" 'sudo k3s kubectl get pods -A -o wide'
```

Expect the node to show `Ready`. Repeat both playbooks with the same inputs and look for `changed=0` and `failed=0`. The baseline can report changes again when apt metadata expires or new updates become available.

## Lab evidence

On 2026-12-10, Ansible reached `ubuntu-lab` through its private management address and `id -u` returned `0` with `become`. The first baseline run reported `ok=3 changed=1 unreachable=0 failed=0`; its immediate rerun reported `ok=3 changed=0 unreachable=0 failed=0`. Ubuntu reported no pending reboot.

The first K3s server run reported `ok=11 changed=5 unreachable=0 failed=0`. The immediate rerun reported `ok=8 changed=0 unreachable=0 failed=0 skipped=2`. `kubectl get nodes -o wide` showed `ubuntu-lab` as `Ready`, with role `control-plane`, version `v1.36.7+k3s1`, and its site LAN address as `INTERNAL-IP`. CoreDNS, local-path-provisioner, and metrics-server were all `1/1 Running` with zero restarts at that check. The worker has not been joined.
