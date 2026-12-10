# 🏠 Homelab — Infrastructure, Kubernetes, DevSecOps & SRE

> 🚀 **Turning a €150 second-hand PC into a production-inspired infrastructure learning lab.**

Welcome to my Homelab! 👋

I'm building this project to develop hands-on skills in **Linux, networking, virtualization, Kubernetes, DevSecOps, cloud infrastructure and Site Reliability Engineering (SRE)**.

This is more than a self-hosting project. My goal is to learn how to **design, build, operate, secure, troubleshoot and recover infrastructure**—and to understand *why* each architectural decision makes sense.

The main workload is **Briefly**, a microservices web application developed during a team project at 42. Briefly is already containerized with Docker Compose; in this Homelab, I will **deploy it directly to Kubernetes**, using the existing Compose files to understand service dependencies and configuration rather than repeating a Compose deployment.

### 🧠 My learning philosophy

**🔨 Build → 🧠 Understand → 🤖 Automate → 📊 Observe → 💥 Break → 🔍 Troubleshoot → 🔐 Secure → 🛟 Recover → 📝 Document**

The goal isn't the biggest Homelab or the longest technology list. It's to become an engineer who can operate infrastructure independently.

---

## 🖥️ Hardware & Environment

| Component | Specification |
|---|---|
| 🖥️ Host | HP EliteDesk 800 G4 SFF |
| ⚙️ CPU | Intel Core i7-8700 — 6 cores / 12 threads |
| 🧠 RAM | 16 GB DDR4 |
| 💾 Storage | 512 GB SSD |
| 🐧 Host OS | Omarchy (Arch Linux) |
| 📦 Virtualization | KVM / QEMU / libvirt |
| 🌐 Internet | Ethernet via Freebox |
| 💰 Initial cost | €150 (used hardware) |

The host is **both my desktop/media machine and my virtualization host**. Lab workloads must leave enough resources for normal desktop use.

**Hardware strategy:** Start with 16 GB, measure CPU/RAM/storage pressure, and upgrade to 32 GB only when justified. A second physical machine is optional later; two VMs on one host do **not** provide physical high availability.

## 🏗️ Target architecture

```text
 Internet / Freebox
        |
 Omarchy host (HP EliteDesk, KVM/libvirt, Tailscale)
        |
        +-- default / virbr0 (libvirt NAT) -----> OPNsense WAN
        +-- opnsense-mgmt / virbr-mgmt ----------> OPNsense OPT2
            management host address              management GUI (HTTPS)

 OPNsense VM (firewall / router)
        +-- SITE gateway -- site-lan -- ubuntu-lab + worker
        |                                   K3s cluster
        |                                        |
        |                                Briefly + observability
        +-- LAN gateway --- hermes-lan -- Hermes VM

 MacBook -- Tailscale --> Omarchy -- management bridge --> OPT2 HTTPS
 MacBook -- Tailscale SSH -------------------------------> lab VMs
 Hermes  -- Tailscale -----------------------------------> Ollama on MacBook
```

**Note:** K3s server nodes can also schedule application Pods by default; workloads are not automatically restricted to the worker. I will inspect and control placement as part of learning scheduling.

**Availability limitation:** One K3s server means a single control-plane failure domain. Both Kubernetes nodes and OPNsense depend on the same physical host. This architecture is designed for learning, not production HA.

### 🔐 Remote administration and public access

**Current network boundaries.** OPNsense routes `site-lan` and `hermes-lan`
on separate libvirt bridges. Omarchy reaches the OPNsense web GUI on the
dedicated `opnsense-mgmt` bridge. The MacBook reaches that one management IP
through a Tailscale route on Omarchy. The local OPNsense VNC console remains
the recovery path.

| Source | Destination | Observed access |
|---|---|---|
| Omarchy | OPNsense OPT2 management GUI | Allowed; HTTPS GET returned HTTP 200. |
| MacBook over Tailscale via Omarchy | OPNsense OPT2 management GUI | Allowed; web GUI opened. Tailscale advertises only the GUI host address. |
| Hermes VM | OPNsense LAN GUI | Blocked; matching firewall log entry and request timeout. |
| Ubuntu and Hermes VMs | Their OPNsense gateways for DHCP/DNS; outbound IPv4 HTTPS | Allowed in the Phase 2 checks. |
| Either guest | The other guest or the home router on tested paths | Blocked in the Phase 2 checks. |
| MacBook over Tailscale | Ubuntu and Hermes VM SSH | Allowed in the Phase 2 checks. |
| Hermes VM over Tailscale | Ollama on the MacBook | Allowed in the Phase 2 checks. |

These are tested paths, not a claim that every possible port or route was
probed. Tailscale SSH and Ollama connections use the overlay path; OPNsense
rules apply to traffic entering its interfaces. Details and recovery commands
are in the [OPNsense management runbook](notes/Virtualisation/OPNsense%20runbook.md).

Administrative interfaces (SSH, OPNsense, Kubernetes API, Grafana administration and databases) stay private. Public access to Briefly is a separate, deliberate security decision; a tunnel or controlled HTTPS ingress can be evaluated when the app is ready.

---

# 🗺️ Roadmap

## Progress tracker

- [x] 🧱 Phase 1 — Virtualization & Linux Foundation
- [x] 🛡️ Phase 2 — Network Isolation & Remote Administration
- [ ] 🐧 Phase 3 — Linux Administration & Host Hardening
- [ ] ☸️ Phase 4 — Two-Node Kubernetes Foundation
- [ ] 🚀 Phase 5 — Deploy Briefly on Kubernetes
- [ ] 🔐 Phase 6 — Kubernetes & Application Security
- [ ] 📊 Phase 7 — Observability & SRE Operations
- [ ] 🌍 Phase 8 — Secure Public Access & HTTPS
- [ ] 💾 Phase 9 — Backup, Restore & Reliability
- [ ] 🔄 Phase 10 — CI/CD & Software Supply-Chain Security
- [ ] 🤖 Phase 11 — Infrastructure Automation & IaC
- [ ] 🔁 Phase 12 — GitOps & Kubernetes Operations
- [ ] 🕵️ Phase 13 — Advanced Security & Incident Response
- [ ] ☁️ Phase 14 — Google Cloud Infrastructure

> A phase is complete only after **implementation, verification and documentation**. The checked Phase 1 items reflect the status recorded in my previous README; future milestones must be validated as I progress.

---

## 🧱 Phase 1 — Virtualization & Linux Foundation

**🎯 Goal:** Understand and operate Linux virtualization before building a cluster.

### Tasks

- [x] Configure and validate KVM/QEMU/libvirt (initially on Fedora, now Omarchy).
- [x] Create and configure an Ubuntu Server VM.
- [x] Understand vCPU, memory, virtual disks and qcow2 images.
- [x] Explore libvirt bridges, DHCP and NAT.
- [x] Configure SSH key-based administration.
- [x] Manage VM lifecycle with `virsh`.
- [x] Troubleshoot VM startup, networking and storage issues.
- [x] Document the virtualization architecture.

**📦 Deliverables:** Virtualization diagram, VM setup notes and administration/troubleshooting runbook.

**✅ Success criteria:** I can create, connect to, restart, inspect and recover an Ubuntu VM using SSH and its virtual console.

---

## 🛡️ Phase 2 — Network Isolation & Remote Administration

**🎯 Goal:** Build a safe, inspectable virtual network without disrupting my home network.

### Tasks

- [x] Connect OPNsense WAN to libvirt NAT and attach `site-lan` and `hermes-lan` on separate bridges and subnets.
- [x] Move `ubuntu-lab` to `site-lan` and attach the Hermes VM to `hermes-lan`.
- [x] Configure OPNsense DHCP and IPv4 firewall rules. Verify both guests obtain leases and can resolve DNS and reach the Ubuntu archive over HTTPS.
- [x] Configure Tailscale on both guests and the Mac. Verify key-based SSH directly from the Mac to both guests.
- [x] Test guest-to-guest SSH over lab IPv4 and Tailscale. Observe firewall blocks for HTTPS from both guests to the home router.
- [x] Remove the temporary host address from the Hermes bridge and verify Mac-to-Hermes SSH still works over Tailscale.
- [x] Verify that neither guest can initiate connections to the homelab host through remaining paths.
- [x] Document firewall troubleshooting and recovery using the OPNsense VNC console.

### Verification notes

Both guests obtained DHCP leases, resolved DNS, reached the Ubuntu archive
over IPv4 HTTPS, and accepted key-based SSH from the Mac over Tailscale.
Guest-to-guest SSH was blocked over lab IPv4 and Tailscale, and OPNsense
logged blocks from both guests to the home router over HTTPS. Hermes reached
Ollama through private Tailscale Serve while `ubuntu-lab` timed out on the
same endpoint.

[Phase 2 network notes](notes/Virtualisation/Phase%202%20networking.md) ·
[Troubleshooting and VNC recovery](notes/Virtualisation/VM%20networking%20troubleshooting.md)

### Hermes Agent setup

- [x] Provision the Hermes Ubuntu VM and verify cloud-init completed.
- [x] Test Ollama on the Mac through private Tailscale Serve. Verify the Hermes VM reaches the API and `ubuntu-lab` times out on the same endpoint.
- [x] Install Hermes Agent under a dedicated Linux account and configure the Mac's Ollama endpoint as the default model route for personal requests.
- [x] Configure Codex or Claude Code for coding tasks and verify with test prompts that personal requests and context stay on the Ollama route.
- [x] Verify guest-to-host isolation and private Hermes UI access from the Mac and phone before personal use.

**📦 Deliverables:** Network diagram, firewall policy table, OPNsense configuration notes and remote-access runbook.

**✅ Success criteria:** Lab traffic follows intended paths, blocked traffic is demonstrably blocked, and private remote administration works.

---

## 🐧 Phase 3 — Linux Administration & Host Hardening

**🎯 Goal:** Establish secure, maintainable Ubuntu VM baselines.

### Tasks

- [ ] Configure users, groups, sudo and SSH key policies.
- [ ] Understand systemd, journald, service failures and boot diagnostics.
- [ ] Configure patching, time synchronization and host firewall rules.
- [ ] Inspect processes, sockets, disk space, memory and resource pressure.
- [ ] Apply least privilege and document access paths.
- [ ] Practice recovering from a broken service, DNS configuration or full filesystem.

**📦 Deliverables:** Ubuntu baseline checklist and troubleshooting runbooks.

**✅ Success criteria:** I can explain, secure, maintain and troubleshoot the operating systems supporting my cluster.

---

## ☸️ Phase 4 — Two-Node Kubernetes Foundation

**🎯 Goal:** Learn Kubernetes fundamentals using **two Ubuntu VMs**: one K3s server and one K3s worker.

### Tasks

- [x] Measure available host RAM, CPU and storage before allocating VM resources.
- [x] Reuse the Phase 2 Ubuntu VM as the K3s server on the isolated site LAN.
- [x] Provision a K3s agent VM on the isolated site LAN.
- [x] Install K3s on the server and verify the node is Ready.
- [ ] Join the worker to the cluster.
- [x] Inspect the node and running system Pods.
- [x] Inspect application Deployments, ReplicaSets, Services and controllers.
- [x] Understand container networking, CoreDNS, service discovery and the CNI.
- [ ] Explore scheduling, requests/limits, labels, taints and tolerations.
- [ ] Test node drain, worker shutdown and Pod rescheduling.
- [ ] Test control-plane unavailability and document what continues to run.
- [x] Record actual RAM/CPU usage and decide whether 32 GB is needed.

**📦 Deliverables:** Cluster architecture diagram, bootstrap notes, node troubleshooting runbook and capacity measurements.

**✅ Success criteria:** Both nodes join successfully; I can explain where Pods run, how networking works and what happens when a node fails.

---

## 🚀 Phase 5 — Deploy Briefly on Kubernetes

**🎯 Goal:** Run an existing microservices application as a Kubernetes workload—not just a tutorial application.

### Tasks

- [x] Inspect Briefly's Docker Compose services, images, ports, dependencies and volumes.
- [x] Design Kubernetes Deployments, Services and namespaces for the real application.
- [ ] Configure environment values using ConfigMaps and appropriate secret handling.
- [x] Set up persistent storage for PostgreSQL and other stateful components as needed.
- [ ] Configure readiness, liveness and startup probes.
- [ ] Define resource requests and limits based on measurements.
- [ ] Configure internal routing and an application Ingress.
- [ ] Test startup ordering assumptions, database connectivity and service discovery.
- [ ] Simulate Pod crashes and dependency failures; inspect events and logs.
- [ ] Document the differences between Compose and Kubernetes.

**📦 Deliverables:** Version-controlled Kubernetes manifests, Briefly architecture diagram, deployment runbook and Compose-to-Kubernetes comparison.

**✅ Success criteria:** Briefly runs inside K3s, retains its data, recovers from expected Pod failures and can be redeployed from documented configuration.

---

## 🔐 Phase 6 — Kubernetes & Application Security

**🎯 Goal:** Apply security controls to a real workload and **verify that they work**.

### Tasks

- [ ] Define a basic threat model for Briefly and the cluster.
- [ ] Configure least-privilege Kubernetes RBAC and service accounts.
- [ ] Apply Pod Security Admission and appropriate security contexts.
- [ ] Run containers as non-root where compatible; restrict privileges and capabilities.
- [ ] Implement NetworkPolicies between application components.
- [ ] Confirm that the installed K3s networking stack enforces those policies.
- [ ] Test allowed and denied connections with temporary diagnostic Pods.
- [ ] Review image provenance, dependencies, exposed ports and secret storage.
- [ ] Separate public application access from private cluster administration.

**📦 Deliverables:** Threat model, RBAC and NetworkPolicy manifests, security test evidence and security decisions.

**✅ Success criteria:** Intended application flows still work, unauthorized network/API actions fail, and security controls are validated—not merely declared.

---

## 📊 Phase 7 — Observability & SRE Operations

**🎯 Goal:** Understand the behavior and health of both Briefly and Kubernetes.

**Initial tools:** Prometheus, Grafana, Alertmanager and appropriate exporters; consider `kube-prometheus-stack` when resources allow.

### Tasks

- [ ] Measure observability-stack resource costs before deployment.
- [ ] Collect node, cluster, Pod and application metrics.
- [ ] Expose meaningful Briefly metrics such as requests, errors and latency.
- [ ] Learn PromQL and create focused Grafana dashboards.
- [ ] Define SLIs and an initial, realistic SLO for Briefly.
- [ ] Configure alerts for actionable failures and resource exhaustion.
- [ ] Investigate simulated Pod, node, database and application failures.
- [ ] Correlate Kubernetes events, logs, metrics and network evidence.
- [ ] Write an incident report and a blameless postmortem.

**📦 Deliverables:** Monitoring manifests/Helm values, dashboards, alert rules, SLI/SLO document and incident report.

**✅ Success criteria:** I can detect, diagnose and explain an outage using observable evidence.

---

## 🌍 Phase 8 — Secure Public Access & HTTPS

**🎯 Goal:** Allow other people to use Briefly while keeping lab management private.

### Tasks

- [ ] Choose an external-access design (for example, Cloudflare Tunnel or carefully controlled port forwarding).
- [ ] Configure domain DNS, HTTPS and certificate renewal.
- [ ] Understand Ingress, reverse-proxy headers, routing and timeouts.
- [ ] Publish only the intended Briefly HTTP(S) endpoint.
- [ ] Review application authentication, authorization and rate limiting.
- [ ] Verify SSH, OPNsense, Kubernetes API and databases are not publicly reachable.
- [ ] Test access from outside the home network and investigate failure scenarios.
- [ ] Document the security and availability limitations of a home-hosted service.

**📦 Deliverables:** Public-access diagram, DNS/TLS configuration, exposure checklist and troubleshooting runbook.

**✅ Success criteria:** Briefly is reachable over HTTPS by intended users, while infrastructure administration remains private.

---

## 💾 Phase 9 — Backup, Restore & Reliability

**🎯 Goal:** Recover Briefly and critical configuration after controlled failures.

### Tasks

- [ ] Identify important data, configuration and recovery dependencies.
- [ ] Implement and schedule PostgreSQL backups.
- [ ] Back up relevant manifests, configuration and cluster/bootstrap information.
- [ ] Distinguish VM snapshots from application-consistent backups.
- [ ] Define realistic RPO and RTO targets.
- [ ] Simulate data loss and restore into a test environment.
- [ ] Validate application behavior and data integrity after recovery.
- [ ] Document what cannot be recovered if the single physical host fails.

**📦 Deliverables:** Backup procedure, restore scripts, recovery runbook and restore-test report.

**✅ Success criteria:** I have performed a verified restoration—not merely produced backup files.

---

## 🔄 Phase 10 — CI/CD & Software Supply-Chain Security

**🎯 Goal:** Build, test, scan and deliver Briefly through a controlled pipeline.

**Target tools:** GitHub Actions, container registry, Trivy and SBOM tooling.

### Tasks

- [ ] Run application tests and linting in CI.
- [ ] Build reproducible, versioned container images.
- [ ] Scan dependencies, images and infrastructure configuration.
- [ ] Detect accidentally committed secrets and protect CI credentials.
- [ ] Generate SBOMs and review vulnerability findings.
- [ ] Apply sensible policies for failing builds on serious findings.
- [ ] Publish images with traceable tags or digests.
- [ ] Automate a controlled Kubernetes deployment and health verification.
- [ ] Test rollback after a deliberately bad release.

**📦 Deliverables:** GitHub Actions workflows, image build pipeline, security reports and release/rollback runbook.

**✅ Success criteria:** A change can be tested, scanned, built, deployed, verified and rolled back with documented controls.

---

## 🤖 Phase 11 — Infrastructure Automation & IaC

**🎯 Goal:** Rebuild the lab reproducibly without hiding how it works.

**Target tools:** Bash, Ansible, cloud-init, libvirt; Terraform where it adds value.

### Tasks

- [ ] Document manual setup before automating it.
- [ ] Automate Ubuntu baseline configuration with Ansible.
- [ ] Use cloud-init for initial VM configuration.
- [ ] Automate K3s VM provisioning and cluster bootstrap.
- [ ] Test Ansible idempotency and safe reruns.
- [ ] Evaluate declarative provisioning with Terraform where appropriate.
- [ ] Rebuild a disposable node from version-controlled configuration.

**📦 Deliverables:** Ansible roles/playbooks, VM provisioning definitions and rebuild runbook.

**✅ Success criteria:** I can recreate a known-good lab component with minimal undocumented manual steps.

---

## 🔁 Phase 12 — GitOps & Kubernetes Operations

**🎯 Goal:** Manage Kubernetes desired state through Git and observe reconciliation.

**Potential tools:** Kustomize or Helm, then Flux or Argo CD—choose based on a concrete need.

### Tasks

- [ ] Organize Briefly manifests into maintainable environments/overlays.
- [ ] Introduce Helm or Kustomize and explain the trade-offs.
- [ ] Install a GitOps controller if host capacity permits.
- [ ] Reconcile application configuration from Git.
- [ ] Test drift detection, failed rollouts and recovery.
- [ ] Separate deployment permissions from broad cluster-admin privileges.
- [ ] Document cluster maintenance and upgrade procedures.

**📦 Deliverables:** GitOps repository structure, deployment definitions and operational runbooks.

**✅ Success criteria:** Git is the documented source of desired application state, and I can explain and troubleshoot reconciliation.

---

## 🕵️ Phase 13 — Advanced Security & Incident Response

**🎯 Goal:** Explore detection and response after core security and observability are reliable.

### Tasks

- [ ] Assess whether runtime detection (such as Falco) is useful and affordable on this host.
- [ ] Investigate suspicious container behavior in a controlled test.
- [ ] Correlate security events with Kubernetes audit/logging data where available.
- [ ] Evaluate centralized secrets management only if it solves a demonstrated problem.
- [ ] Practice credential rotation and access revocation.
- [ ] Conduct a small incident-response exercise and document lessons learned.

**📦 Deliverables:** Security experiment notes, incident timeline, response runbook and improvement actions.

**✅ Success criteria:** I can explain a realistic threat, detect or investigate it, contain it and document the response.

---

## ☁️ Phase 14 — Google Cloud Infrastructure

**🎯 Goal:** Transfer Homelab skills to cloud infrastructure without unnecessary spending.

### Tasks

- [ ] Learn Google Cloud IAM, VPC networks, subnets, routing and firewall rules.
- [ ] Provision a small environment using Terraform.
- [ ] Deploy a selected Briefly component or another tightly scoped workload.
- [ ] Apply least privilege, logging, cost limits and secure networking.
- [ ] Compare Google Cloud networking, compute, security and operations with the Homelab.
- [ ] Destroy cloud resources reproducibly and verify cleanup.

**📦 Deliverables:** Terraform configuration, architecture diagram, cost report and local-versus-cloud comparison.

**✅ Success criteria:** I can provision, secure, inspect and remove a small cloud environment safely.

---

## 🧪 Engineering habits

For each meaningful milestone, I aim to answer:

1. **Why?** What problem does this component solve?
2. **How?** What is happening under the hood?
3. **Verify:** What evidence proves it works?
4. **Break:** What fails, and how can I observe it?
5. **Secure:** What is exposed, and who has access?
6. **Recover:** How do I restore service and data?
7. **Document:** Could I explain or rebuild this later?

Security and reliability are **cross-cutting practices**, not features added only at the end.

## 🔧 Resource and scope decisions

- **16 GB first:** Keep VM sizing conservative; measure host and guest memory before adding monitoring or GitOps controllers.
- **32 GB if needed:** Upgrade RAM when actual Kubernetes/application/observability requirements justify it.
- **Two Kubernetes VMs:** One K3s server and one worker provide useful networking, scheduling and failure exercises—not high availability.
- **One main workload:** Use Briefly to make architecture, CI/CD, observability and security exercises realistic.
- **No tool collection:** Add components only when they solve a problem or teach a clear, transferable skill.

## 📚 Documentation & Portfolio

The repository will progressively contain:

- [ ] Architecture and network diagrams.
- [ ] Version-controlled VM and Kubernetes configuration.
- [ ] Briefly deployment manifests and security policies.
- [ ] CI/CD workflows and security scan results.
- [ ] Grafana dashboards, alerts and SLI/SLO definitions.
- [ ] Backup and **verified restore** reports.
- [ ] Runbooks, incident postmortems and architecture decision records (ADRs).
- [ ] Measured resource usage and architectural trade-offs.

**Never commit** credentials, private keys, access tokens, production secrets or sensitive backups.

## 🚧 Current status

**Completed (per previous project checklist):** Phase 1 — virtualization and Linux foundation. Phase 2 network isolation is documented below.

**Current sprint:** `ubuntu-lab` runs a verified single-node K3s server. The Ubuntu baseline and K3s playbooks both reported no changes on immediate reruns. Briefly's locally built frontend and Identity images have been imported into that node's containerd store. Next: deploy one complete Briefly flow with persistent PostgreSQL, then join and drain the worker. See the [K3s and Briefly runbook](notes/Kubernetes/K3s%20and%20Briefly%20runbook.md).

**Long-term objective:** A reproducible, observable, secure and recoverable microservices platform—and the skills to explain, operate and troubleshoot it independently.

---

## 🙏 Inspiration

Inspired in part by [Stéphane Robert's Homelab](https://www.stephane-robert.info/docs/homelab/), adapted to my own hardware, application and learning goals.

**💻 Small hardware. 🧠 Deep learning. 🔧 Real infrastructure problems. 🚀**

---

## One-month internship sprint — Paris

Build a portfolio demo for SRE, infrastructure, DevOps, and cloud internships around Briefly, the microservices application I helped build at 42. Start applying in Week 1 and add verified project results to my applications as I complete them.

| Week | Work | Evidence |
|---|---|---|
| **1 — Network and administration** | Place one Ubuntu VM behind OPNsense. Verify DHCP, DNS, outbound HTTPS for image pulls, and SSH through the intended management path. Test one allowed and one denied connection. During VM setup, update Ubuntu, verify key-based SSH with a regular `sudo` account, and check available RAM and disk. | A network diagram and firewall logs showing the expected traffic decisions. |
| **2 — Automate the lab and deploy Briefly** | Use libvirt and cloud-init to provision two Ubuntu VMs, reusing the Phase 2 VM if suitable. Apply the same baseline to both with Ansible and verify a second run reports no changes. Check host memory headroom before running both nodes and monitoring. Start with the K3s server. Deploy one complete user flow through the frontend, API, and PostgreSQL. Add an API readiness probe and verify that a test record survives a database Pod restart. Join the worker, schedule a stateless Briefly workload there, and drain the worker. Verify where the replacement Pod lands and whether the endpoint stays reachable. | Provisioning script, Ansible playbook and rerun output, versioned manifests, smoke test and drain results. |
| **3 — CI, monitoring, and recovery** | Add one CI workflow that runs an existing test and builds an image. Use Prometheus to monitor one Briefly endpoint and show probe success and response time on one private Grafana dashboard. Introduce a bad API configuration, diagnose the rollout using Kubernetes events and logs, roll back, and rerun the smoke test. | A CI run, a dashboard screenshot, and a short incident report with the measured time to restore a healthy rollout and any observed user impact. |
| **4 — Google Cloud and interviews** | Review the Terraform plan for a small Compute Engine environment, provision it, deploy one Briefly component, verify it responds, then destroy the resources and confirm cleanup. Prepare a three-minute demo in French and English. Explain the network boundary, how traffic reaches the app, how I diagnosed the failed rollout, and how I verified recovery. Follow up on applications. | Terraform configuration, deployment and cleanup evidence, and a sanitized write-up or recording I can share in interviews. |

**Week 1 isolation milestone.** The shared setup LAN has been split into
`site-lan` and `hermes-lan` behind OPNsense. DHCP, DNS, outbound IPv4 HTTPS,
Mac-to-guest SSH, guest-to-guest SSH blocks, and blocks from both guests to
the home router have been tested. The Hermes VM reaches Ollama over Tailscale,
and `ubuntu-lab` times out on the same endpoint. The Phase 2 checklist records
guest-to-host isolation, Hermes request routing, and private UI access as
complete. The OPNsense VNC recovery procedure is documented. A firewall
rollback drill remains to be practised. A dedicated OPNsense management
network now provides direct HTTPS access from Omarchy and access from the
MacBook through a restricted Tailscale route; the configuration and observed
checks are in the [OPNsense management runbook](notes/Virtualisation/OPNsense%20runbook.md).

**Week 2 progress, 2026-12-10/11.** The baseline ran successfully and its immediate rerun reported `changed=0`. K3s v1.36.7+k3s1 started on `ubuntu-lab`; a second server playbook run reported `changed=0`. The node was `Ready` and CoreDNS, local-path-provisioner, and metrics-server were running. The Briefly frontend and Identity images were imported locally into K3s. No Briefly Pods, PostgreSQL volume, worker node, or drain test have been deployed or verified yet. Commands and evidence are in the [K3s and Briefly runbook](notes/Kubernetes/K3s%20and%20Briefly%20runbook.md).

**Scope for the month.** Keep Briefly private. Defer the standalone Phase 3 hardening work, public hosting, the full monitoring stack, and GitOps. Bring the K3s worker online after the first Briefly user flow works. Limit the Google Cloud exercise to one component and tear it down after verification.

**Sprint success criteria.** I can demonstrate a working Briefly user flow, prove that data persists across a database Pod restart, show a CI run, and explain a failed rollout and recovery using evidence I collected myself. I can provision Ubuntu VMs with libvirt and cloud-init, show a no-change Ansible rerun, explain what happened during a worker drain, and verify a Terraform-managed Google Cloud deployment and teardown.
