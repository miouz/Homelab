# Ubuntu baseline and K3s server

The libvirt and cloud-init [VM provisioning script](../virtualisation/README.md) creates the Ubuntu guest. Ansible patches the guest, installs the download prerequisites, and boots one K3s server.

## Run from the repository root

Use a controller with Ansible Core and key-based SSH access to the guest. The example inventory expects Python 3 and passwordless sudo on the Ubuntu VM. The VM also needs outbound HTTPS for Ubuntu packages, K3s release downloads, and container images.

```bash
read -r -p 'Guest SSH address: ' UBUNTU_LAB_ADDRESS
read -r -p 'Guest IPv4 address on site-lan: ' K3S_NODE_IP

ansible ubuntu_nodes -i ansible/inventory.example.yml -m ansible.builtin.ping \
  -e "ubuntu_lab_address=$UBUNTU_LAB_ADDRESS"

ansible-playbook -i ansible/inventory.example.yml ansible/baseline.yml \
  -e "ubuntu_lab_address=$UBUNTU_LAB_ADDRESS"
```

Use a Bash shell for these prompts. The SSH address can be the guest's Tailscale address or hostname. To find the current site LAN address, run `ip -br -4 addr show dev enp1s0` inside the guest and enter the IP without its CIDR suffix. If Ubuntu reports a pending reboot after patching, reboot and reconnect before starting K3s.

```bash
ansible-playbook -i ansible/inventory.example.yml ansible/k3s-server.yml \
  -e "ubuntu_lab_address=$UBUNTU_LAB_ADDRESS" \
  -e "k3s_node_ip=$K3S_NODE_IP"
```

K3s ships containerd and kubectl. The playbook uses the lab LAN address as the Kubernetes node IP and disables bundled Traefik and ServiceLB. Run verification locally on the VM over SSH. Keep the Kubernetes API on private networks and use a stable site LAN address before joining a worker.

```bash
ssh "ubuntu@$UBUNTU_LAB_ADDRESS" 'sudo k3s kubectl get nodes -o wide'
ssh "ubuntu@$UBUNTU_LAB_ADDRESS" 'sudo k3s kubectl get pods -A'
```

Expect the node to show `Ready`. Repeat both playbooks with the same inputs and look for `changed=0` and `failed=0`. The baseline can report changes again when apt metadata expires or new updates become available.

## Lab evidence

The original apt-only baseline was run on one Ubuntu VM. Its first run reported `changed=1`; its immediate rerun reported `changed=0`. Both runs reported `unreachable=0` and `failed=0`. The prerequisite task and K3s server playbook still need guest verification.
