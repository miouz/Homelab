# Ubuntu VM provisioning

Create an Ubuntu 24.04 VM on a Linux or macOS host.
See the [project roadmap](../README.md) for objectives and planned phases.

## macOS with Lima

Use macOS 13.5 or later and Lima 2.x. If you use Homebrew, install Lima with
`brew install lima`. Run these commands on the Mac from the repo root:

```bash
bash virtualisation/create-vm.sh --name ubuntu-test --cpus 2 --memory 2048 --disk 20
limactl shell ubuntu-test
```

Lima uses Apple's Virtualization framework and an Ubuntu image for the Mac's
native architecture. It handles guest provisioning, networking, and SSH.
The script disables shared host folders. RAM is specified in MiB and disk in GiB.
`--network`, `--dir`, `--ssh-key`, and `--force` are Linux-only options.
Use `limactl list` to inspect instances and `limactl stop ubuntu-test` to stop this VM.
If creation succeeds but boot fails, retry with `limactl start ubuntu-test`.
See the [Lima command reference](https://lima-vm.io/docs/reference/limactl_create/).

## Linux with libvirt

### Requirements

- An x86_64 Linux host with working KVM/QEMU and system libvirt access.
- Run as your normal user with access to `qemu:///system`, not as root.
- Commands: `curl`, `sha256sum`, `qemu-img`, `virsh`, `virt-install`, `xorriso`,
  `ssh-keygen`, `python3`, and `sudo`.
- An existing SSH public key; the default is `~/.ssh/id_rsa.pub`.
- An existing active libvirt network; the default is `default`.
- Working libvirt storage access and an existing, searchable
  `/var/lib/libvirt/images/` directory.
- Host firewall rules permitting guest DHCP, DNS, and intended forwarded traffic.
  See the [network troubleshooting note](../notes/Virtualisation/VM%20networking%20troubleshooting.md).

The script does not install software, start networks, or configure the firewall.

### Create a VM

Run from this directory:

```bash
bash create-vm.sh --help
bash create-vm.sh --name ubuntu-lab
```

Defaults: 2048 MiB RAM, 2 vCPUs, and a 20 GiB virtual disk.
For a different public key:

```bash
bash create-vm.sh --name ubuntu-lab --ssh-key ~/.ssh/id_ed25519.pub
```

The script provisions the VM in this order:

1. Download the Ubuntu image and verify its checksum.
2. Prepare the QCOW2 disk and cloud-init ISO, then copy them into libvirt storage with `sudo`.
3. Generate `.vm/<name>/domain.xml` using `virt-install --print-xml`. The XML describes the guest's RAM, CPUs, disks, and network.
4. Register that XML with `virsh define` and boot the VM with `virsh start`, both against `qemu:///system`.

Existing VM definitions and preparation/runtime destinations are protected by default.
Pass `--network site-lan` to place a new Kubernetes guest behind OPNsense.

### Storage

| Location | Purpose |
|---|---|
| `.vm/<name>/` under the lab directory | Download, checksum, cloud-init preparation, domain XML, and initial disk copy; ignored by Git |
| `/var/lib/libvirt/images/<name>/` | Runtime `disk.qcow2` and `seed.iso` |

`--dir PATH` selects an existing lab directory; it defaults to the current directory.
After boot, the runtime disk changes independently of the preparation copy.
The preparation copy is not a backup. On failure, partial files remain for inspection.

### Replace a VM

```bash
bash create-vm.sh --force --name ubuntu-lab
```

**This permanently deletes the previous VM's data.** After preflight checks,
`--force` immediately stops the VM, removes its definition and matching pool
definition, and deletes both `.vm/<name>/` under the selected lab directory and
`/var/lib/libvirt/images/<name>/` before rebuilding.

Unexpected storage paths or detected shared storage block replacement. There is
no rollback: a failed rebuild does not restore the old VM. Use the same `--dir`
when replacing a VM created with a custom lab directory.

### Connect and verify

On the host, find the current guest address:

```bash
virsh --connect qemu:///system domifaddr ubuntu-lab
```

On `site-lan`, OPNsense provides DHCP. If the command returns no address, use
`virsh --connect qemu:///system domiflist ubuntu-lab` to find the guest MAC
address and match it to the lease in OPNsense.

Connect with `ssh ubuntu@<guest-ip>`, replacing `<guest-ip>` with that address.
Then inside the guest:

```bash
sudo cloud-init status --wait
```

For network checks and expected results, see the notes below.

## Learning notes

- [Homelab overview](../notes/Homelab%20overview.md)
- [Ubuntu lab: concepts and verified state](../notes/Virtualisation/Ubuntu%20lab.md)
- [VM networking troubleshooting: evidence and fixes](../notes/Virtualisation/VM%20networking%20troubleshooting.md)
- [Libvirt commands: inspection and administration](../notes/Virtualisation/Libvirt%20commands.md)
