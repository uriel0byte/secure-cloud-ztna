# secure-cloud-ztna

*Instance cancelled and no longer running. The reports and recordings are the record of the build.*

**Edited with AI assistance.**

A Zero Trust Network Access (ZTNA) setup on a Google Cloud Platform Linux server, built, hardened and audited by me.

I ran every phase on a live instance, fixed mistakes as they happened, and checked the results against the system's own logs. The full deployment report covers every command and every mistake.

---

## What I Built

I took a default, publicly exposed GCP `e2-micro` instance running Ubuntu 26.04 LTS (Minimal) and turned it into a locked-down environment:

- Replaced password authentication with ed25519 key pairs
- Set the host firewall (UFW) to default-deny and dropped ICMP echo requests at the kernel (iptables), so the server does not answer ping sweeps
- Restricted SSH to a private WireGuard mesh through Tailscale, with no publicly open ports
- Gave each device its own key pair (VMware workstation and an iPad running Termius)
- Ran automated daily backups of the configuration with rsync and cron
- Used Fail2ban to watch authentication attempts
- Audited socket state, authentication logs and the kernel ring buffer to check each layer

---

## Architecture

```
Public Internet
      │
      ▼
 GCP e2-micro (us-central1-f)
 ┌─────────────────────────────┐
 │  UFW: default deny          │
 │  iptables: DROP ICMP        │
 │  Fail2ban: auth monitoring  │
 │  SSH: tailscale0 only       │
 └──────────────┬──────────────┘
                │ Tailscale VPN (WireGuard)
       ┌────────┴────────┐
       │                 │
 VMware Ubuntu       iPad (Termius)
 (ed25519 key)       (ed25519 key)
```

---

## Tech Stack

| Layer | Tool |
|---|---|
| Cloud | GCP Compute Engine |
| OS | Ubuntu 26.04 LTS "Resolute" (Minimal) |
| Cryptographic Auth | OpenSSH (ed25519) |
| Intrusion Prevention | Fail2ban |
| Host Firewall | UFW + iptables |
| Zero Trust Routing | Tailscale (WireGuard) |
| Backup Automation | Bash + rsync + cron |
| Mobile Access | Termius (iPad) |

---

## Repo Contents

| File | Covers |
|---|---|
| [ZTNA-Deployment-Report.md](./ZTNA-Deployment-Report.md) | Full deployment report |
| [PORT-SCAN-BASELINE.md](./PORT-SCAN-BASELINE.md) | Automated port scan baseline |
| [PSAD-DEPLOYMENT.md](./PSAD-DEPLOYMENT.md) | Port Scan Attack Detector (PSAD) |
| [LOG-ROTATION.md](./LOG-ROTATION.md) | Log rotation |
| [SSH-HARDENING-AUDIT.md](./SSH-HARDENING-AUDIT.md) | SSH hardening audit |
| [References.md](./References.md) | Sources |

---

## Report

The deployment report includes:

- A phase-by-phase log with inline terminal recordings
- Every command from the sessions, including the ones that failed
- A plain explanation of each technology I used
- A retrospective: what worked, what didn't and what's next

[Read the full report](./ZTNA-Deployment-Report.md)

---

## Never Built

I planned these for this server and cancelled the instance before getting to them. Network monitoring (Suricata + Zeek + RITA) and Wazuh will be separate labs.

- Off-site backup storage (GCP Cloud Storage)
- Host-based intrusion detection (Wazuh)
- Centralized log forwarding (SIEM)
- Network traffic monitoring (Suricata + Zeek + RITA)
- Infrastructure metrics dashboard (Prometheus + Grafana)
- pfSense firewall
- Infrastructure as code (Terraform + Ansible)
- Risk assessment

---

## Background

This project is part of a portfolio I'm building toward a SOC Tier 1 / Blue Team role. I care about clear documentation, evidence that I actually ran what I describe, and honest post-mortems.

Other projects: [Cybersecurity-Writeups](https://github.com/uriel0byte/Cybersecurity-Writeups)

---

**Supawat H. (uriel0byte)**
[LinkedIn](https://www.linkedin.com/in/supawat-h-145371392) · [YouTube](https://www.youtube.com/@urielbyte)
