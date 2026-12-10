# K3s server and Briefly image preparation

This records the 2026-12-10/11 internship sprint session. It is a single-node bootstrap and image preparation record, not a completed Briefly deployment. Run commands from the homelab repository unless a section says otherwise. Substitute the current private SSH and site LAN addresses; do not commit them, kubeconfigs, join tokens, or secret values.

## Verify the Ubuntu guest before K3s

Inside `ubuntu-lab`:

```bash
ip -br -4 addr
free -h
df -h /
```

The guest showed a site LAN interface and a Tailscale interface, 2.8 GiB total memory with 2.4 GiB available before K3s, and 16 GiB free on `/`. OPNsense's SITE lease was initially dynamic and its Dnsmasq Hosts list empty. The user reported adding a Dnsmasq reservation for the server's site LAN address; a lease renewal check is still pending. See the [OPNsense reservation procedure](../Virtualisation/OPNsense%20runbook.md#check-the-ubuntu-dhcp-reservation).

From the homelab repository on the Ansible controller, in Bash:

```bash
read -r -p 'Guest SSH address: ' UBUNTU_LAB_ADDRESS
read -r -p 'Guest IPv4 address on site-lan: ' K3S_NODE_IP

ansible ubuntu_nodes -i ansible/inventory.example.yml \
  -b -m ansible.builtin.command -a 'id -u' \
  -e "ubuntu_lab_address=$UBUNTU_LAB_ADDRESS"

ansible-playbook -i ansible/inventory.example.yml ansible/baseline.yml \
  -e "ubuntu_lab_address=$UBUNTU_LAB_ADDRESS"

# Repeat immediately to check for a no-change run.
ansible-playbook -i ansible/inventory.example.yml ansible/baseline.yml \
  -e "ubuntu_lab_address=$UBUNTU_LAB_ADDRESS"

ssh "ubuntu@$UBUNTU_LAB_ADDRESS" \
  'if test -e /var/run/reboot-required; then echo "reboot required"; else echo "no reboot required"; fi'
```

`id -u` returned `0` through Ansible `become`; the command module's `CHANGED` label did not mean the user account was changed. The baseline first run reported `ok=3 changed=1 unreachable=0 failed=0`; the second reported `ok=3 changed=0 unreachable=0 failed=0`. Ubuntu reported no pending reboot. Apt may report changes on future runs when metadata expires or updates arrive.

## Bootstrap and inspect K3s

From the homelab repository on the Ansible controller:

```bash
ansible-playbook -i ansible/inventory.example.yml ansible/k3s-server.yml \
  -e "ubuntu_lab_address=$UBUNTU_LAB_ADDRESS" \
  -e "k3s_node_ip=$K3S_NODE_IP"

# Repeat immediately to check for a no-change run.
ansible-playbook -i ansible/inventory.example.yml ansible/k3s-server.yml \
  -e "ubuntu_lab_address=$UBUNTU_LAB_ADDRESS" \
  -e "k3s_node_ip=$K3S_NODE_IP"

ssh "ubuntu@$UBUNTU_LAB_ADDRESS" 'sudo k3s kubectl get nodes -o wide'
ssh "ubuntu@$UBUNTU_LAB_ADDRESS" 'sudo k3s kubectl get pods -A -o wide'
```

The first server run reported `ok=11 changed=5 unreachable=0 failed=0`. The rerun reported `ok=8 changed=0 unreachable=0 failed=0 skipped=2`. `ubuntu-lab` was `Ready` as a `control-plane` node, ran K3s `v1.36.7+k3s1`, and advertised the site LAN address. CoreDNS, local-path-provisioner, and metrics-server were all `1/1 Running` with zero restarts. The playbook disables bundled Traefik and ServiceLB. No worker has joined yet.

## Build Briefly images without its development VM

From the separate Briefly repository on Omarchy, with its existing `.env` files:

```bash
sudo docker compose -f compose.yaml \
  --profile databases --profile backend --profile frontend \
  build identity frontend

sudo docker image ls --format '{{.Repository}}:{{.Tag}}  {{.Size}}'
```

The `databases` profile is needed because Identity refers to `pgsql`; leaving it inactive produced `no such service: pgsql`. Enabling all three profiles mirrors Briefly's production Compose selection. The Docker socket required `sudo` for this user's session. `docker.service` was observed inactive with an active `docker.socket`; that did not itself prove the daemon was broken. These commands build images on Omarchy only and do not create or start Briefly's development VM.

The observed images were `identity:latest` (745 MB in Docker's listing) and `front-react-ts:latest` (82.1 MB). The frontend also calls Personalization and Content Management during onboarding, and opens Morning Briefing after the profile is saved. Those backend images have not yet been reported built or imported.

## Import images into K3s

From Omarchy, enter the private SSH address in the current shell and stream the built images to the guest:

```bash
printf 'Guest SSH address: '
read -r UBUNTU_LAB_ADDRESS

sudo docker save identity:latest front-react-ts:latest | \
  ssh "ubuntu@$UBUNTU_LAB_ADDRESS" 'sudo k3s ctr -n k8s.io images import -'
```

Inside `ubuntu-lab`, verify the image references and disk usage:

```bash
sudo k3s crictl images
df -h /
```

`crictl images` showed `docker.io/library/identity:latest` and `docker.io/library/front-react-ts:latest`. The guest then had 15 GiB available on `/`. The images are in this node's local K3s containerd store under `/var/lib/rancher/k3s/agent/`; the import did not publish them to a registry or share them with a future worker.

## Local secret preparation

The Omarchy Briefly clone initially lacked its PostgreSQL password, JWT keys, service client secrets, and localhost TLS certificate. The user reported generating the secrets, but the file contents and final file checks were not shared. The existing Briefly target can generate missing files without starting a VM:

```bash
(umask 077; make secrets)
# Optional read-only verification; this was not run in the recorded session.
make secrets-check
```

The private umask makes newly created files owner-only; `make secrets-check` reports missing or empty files without printing their contents. Keep secret values out of the homelab repository and chat.

## Next sprint steps

Build the remaining application images needed for one complete user flow, then prepare version-controlled Kubernetes manifests for the frontend, APIs, private HTTPS gateway, and PostgreSQL with persistent storage. Verify the API readiness probe and a test record after a database Pod restart. Measure host headroom before adding the worker; then join it, schedule a stateless workload, drain it, and record the replacement Pod location and endpoint result. No Briefly Kubernetes resources or worker-drain result are claimed by this note.
