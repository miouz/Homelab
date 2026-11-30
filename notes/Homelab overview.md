# Homelab learning notes

The repository README is the roadmap: [project roadmap](../README.md).
These notes explain what I learned and how I verified it. OPNsense now routes
two isolated lab networks. `ubuntu-lab` is on `site-lan` and the Hermes VM is
on `hermes-lan`. The Mac administers both guests with SSH over Tailscale.

## Start here

- [[Virtualisation/Phase 2 networking|Phase 2 networking]] — current topology, firewall policy, and test evidence.
- [[Virtualisation/Ubuntu lab|Ubuntu lab]] — VM setup and initial NAT configuration.
- [[Virtualisation/VM networking troubleshooting|VM networking troubleshooting]] — evidence, causes, fixes.
- [[Virtualisation/Libvirt commands|Libvirt commands]] — reusable commands and their effects.

## Documentation habit

After each session, record what changed, why, verification evidence, and what
remains untested. Label commands as host or guest. Never paste private keys,
passwords, tokens, or unreviewed sensitive logs.

Keep the project procedure in [the virtualisation README](../virtualisation/README.md).
Use these notes for learning and troubleshooting; avoid maintaining a second
complete copy of that procedure.

## Next steps

- Verify connectivity after a host reboot.
- Review storage socket and VM autostart separately.
- Practise graceful shutdown and startup.
- Practise OPNsense firewall recovery from the local graphical console.
- Plan backups before keeping valuable guest data.
