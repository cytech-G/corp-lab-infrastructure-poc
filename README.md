# Enterprise Infrastructure & Security PoC (`corp.lab`)

A structured, GitHub-hosted technical portfolio converted from a PNETLab enterprise lab runbook. It documents multi-VLAN routing, Active Directory core services, RBAC/AGDLP security, Zabbix 6.0 monitoring, Ansible automation, PKI/auto-enrollment, and RADIUS/802.1X validation.

> **Security & Lab Hygiene:** All lab passwords, shared secrets, and credentials are excluded or replaced with `<PASSWORD>` / `<DB_PASSWORD>`. Emulator-specific blockers and open follow-ups are documented transparently alongside verified results.

---

## Repository Structure

```text
.
├── README.md
├── docs/
│   ├── 01-Network-FortiGate-HA-Zabbix-Ansible.md
│   ├── 02-AD-Core-DNS-DHCP.md
│   ├── 03-GPO-Shares-Helpdesk.md
│   ├── 04-Monitoring-Backup-Recovery.md
│   └── 05-PKI-ADCS-RADIUS-8021X.md
└── notes/
    └── open-issues-and-limitations.md
```

---

## Volumes Overview

| Volume | Runbook | Key Scope & Highlights |
| :--- | :--- | :--- |
| **01** | [Network, FortiGate HA, Zabbix 6.0 & Ansible](docs/01-Network-FortiGate-HA-Zabbix-Ansible.md) | Cisco IOL (`S4`/`S5`) EIGRP 100 ↔ OSPF 1 redistribution, FortiGate Active-Passive HA, Ubuntu 20.04 dual-NIC netplan, Zabbix 6.0 LTS, `ansible-core 2.13.13` venv, WinRM & playbooks |
| **02** | [Active Directory Core, DC02 Replication, DNS & DHCP](docs/02-AD-Core-DNS-DHCP.md) | `DC01` forest promotion (`corp.lab`), OU/group design, VLAN 20 & multi-NIC fixes, reverse DNS/PTR, DHCP scopes & relay, `DC02` Sysprep/SID fix & replication, FSMO & Sites |
| **03** | [AGDLP Shares, Home Folders, GPO & Helpdesk Delegation](docs/03-GPO-Shares-Helpdesk.md) | Two-layer shares & AGDLP, `Home$` + `icacls` traverse hardening, GPO drive mapping, password/lockout policy, computer security GPOs, least-privilege `HelpDesk` delegation (Event 4767) |
| **04** | [Zabbix Event 4740 Alerting & Backup/Recovery](docs/04-Monitoring-Backup-Recovery.md) | Multi-VLAN Zabbix Agent 2, `GoogleUpdater` macro noise suppression, active Event ID 4740 lockout alerting, AD Recycle Bin (`RBTest`), Windows Server Backup System State |
| **05** | [AD CS PKI, Auto-Enrollment & NPS/RADIUS](docs/05-PKI-ADCS-RADIUS-8021X.md) | `svc-fortigate` LDAP prep & license blocker, NPS/RADIUS + secret rotation (Event 6273), Enterprise Root CA (`corp-DC01-CA`), custom auto-enrollment template, 802.1X/EAPOL rollback |

---

## Core Architecture Summary

* **Routing & Perimeter:** `R12` upstream router, `Fortinet2`/`Fortinet3` Active-Passive HA (`port3` heartbeat), `S4` core L3 redistribution, `S5` L3 access switching for VLAN 10 (`10.0.10.0/24`) and VLAN 20 (`10.0.20.0/24`).
* **Identity & Directory:** `DC01` (`10.0.10.13`) and `DC02` (`10.0.10.14`) running AD DS, DNS, Global Catalog, DHCP relay, AD CS (`corp-DC01-CA`), and NPS/RADIUS.
* **Automation & Telemetry:** Ubuntu 20.04 Ansible control node (`10.0.10.50`) over SSH/WinRM and Zabbix 6.0 LTS (`10.0.10.20`) with MySQL/Apache.

---

## Known Limitations & Follow-Ups

See [notes/open-issues-and-limitations.md](notes/open-issues-and-limitations.md) (or the *Open Issues / Follow-Ups* sections inside each volume) for tracked items such as:

* FortiGate evaluation license expiration (`v7.0.5`) blocking LDAP/FSSO integration tests.
* Cisco IOL emulator limitation preventing EAPOL (`0x888e`) forwarding during 802.1X/PEAP testing.
* `S5` to FortiGate (`10.0.99.2`) transit ping investigation and deferred bare-metal/DSRM restore tests.