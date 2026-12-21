# Volume 02: Active Directory Core, DC02 Replication, DNS & DHCP

**Enterprise Infrastructure & Security PoC (`corp.lab`)**

**Technical Runbook & Verification Record** • Forest Promotion, Multi-VLAN Client Joins, DNS/DHCP Relay, FSMO & Sites

> **Scope & Hygiene:** Covers AD lab stages 1–6, 9, 16–17, and 21–24 from the master runbook. All lab passwords are replaced with `<PASSWORD>`. Evidence notes distinguish verified outputs from open assumptions.

---

## 1. Forest & Domain Promotion (DC01)

**DC01** (`10.0.10.13/24`, Windows Server 2016) was promoted as the root Domain Controller for `corp.lab` (NetBIOS: `CORP`, Windows Server 2016 functional level) with DNS Server and Global Catalog enabled.

### 1.1 Pre-Promotion Hardening & Network Prep (PowerShell)

Snapshot taken before promotion (`lab-before-dc-promotion`). Time zone aligned to `Arab Standard Time` for Kerberos compatibility, hostname renamed to `DC01`, internal DNS pointed to itself, and DNS registration disabled on the temporary NAT NIC (`Ethernet 2`).

```powershell
Set-TimeZone -Id "Arab Standard Time"
Rename-Computer -NewName "DC01" -Force
Restart-Computer

# After restart:
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.0.10.13
Set-DnsClient -InterfaceAlias "Ethernet 2" -RegisterThisConnectionsAddress $false
```

### 1.2 AD DS Promotion & Post-Install Checks

* **Deployment:** Add a new forest → Root domain name `corp.lab`, NetBIOS `CORP`, DNS + Global Catalog checked, DSRM password configured separately from the domain admin password.
* **Verification:** `Get-ADDomain` confirmed `corp.lab` / `CORP` / `Windows2016Domain`. Core services (`NTDS`, `DNS`, `Netlogon`, `KDC`) all verified `Running`. `Resolve-DnsName corp.lab` returned `10.0.10.13`.
* **Note on `dcdiag /q`:** Reported a benign SystemLog DCOM 10016 event (`0x2720`), which is commonly filtered in monitoring.

---

## 2. OU Design, Groups, Users & Client Domain Joins

Custom Organizational Units (OUs) were created under `CORP` because default `Users` and `Computers` containers cannot have GPOs linked directly. Accidental deletion protection was kept enabled.

* **OU Tree:** `corp.lab → CORP → {Groups, Users, Computers}`
* **Global Security Groups:** `Sales`, `Accounts`, `Design` (and later `HelpDesk`).
* **Users:** `sales01` (Sales), `acc01` (Accounts), `des01` (Design).
* **Domain Joins:** `win-client` (`DESKTOP-E1GLBEF`, `10.0.10.11`, VLAN 10), `WIN8-CLIENT` (`10.0.20.10`, VLAN 20), and `WIN9-CLIENT` (`10.0.20.20`, VLAN 20) were joined to `corp.lab` and moved into `CORP → Computers`.

### 2.1 VLAN 20 Inter-VLAN Routing & Multi-NIC Troubleshooting

Because both VLAN 10 (`10.0.10.2`) and VLAN 20 (`10.0.20.1`) SVIs terminate on L3 switch **S5**, traffic between VLAN 20 clients and `DC01` is routed directly inside S5 without traversing FortiGate. The following issues were systematically isolated and fixed:

| Symptom / Finding | Root Cause | Fix / Result |
| :--- | :--- | :--- |
| `netsh set dns` error | Wrong adapter name & unreachable DNS during validation | Used `name="Ethernet 2"` with `validate=no` |
| Ping timeout to DC01 | Inbound ICMPv4 Echo disabled on Domain profile | Enabled `ICMPv4-In` (Domain) in Windows Firewall |
| SRV lookup returned NAT IP | DC01 multi-homed NAT NIC (`10.0.137.x`) registered in DNS | Disabled NAT DNS registration, set metric `500`, deleted stale A records, bound DNS interface to `10.0.10.13` |
| Ping TTL 126 (asymmetric path) | DC01 gateway pointed to S4 (`10.0.10.1`) instead of S5 | Set DC01 default gateway to `10.0.10.2` (S5) → TTL 127, 0% loss |

---

## 3. DNS Architecture, Reverse Zone & Health Check

Verified forward lookup zone `corp.lab` and `_msdcs.corp.lab` (AD-integrated, Secure Only dynamic updates), SRV records (`_ldap` 389, `_kerberos` 88, `_kpasswd` 464, `_gc` 3268), and external forwarder `10.0.137.1`.

* **Reverse Lookup Zone:** Created AD-integrated primary zone `10.0.10.in-addr.arpa` (Secure Only) and added the PTR record for `dc01.corp.lab` (`10.0.10.13`). Client `nslookup 10.0.10.13` resolved cleanly instead of `Server: Unknown`.
* **Health Audit (`dcdiag /test:dns /v`):** Passed overall DNS tests (Auth, Forwarders, Delegation, Dynamic Updates, Record Registration). A benign `Basc WARN` appeared due to the secondary dynamic NAT NIC (`Ethernet 2`).
* **DNS Scavenging:** Reviewed at server and zone level (7-day No-refresh / 7-day Refresh); left disabled in lab to avoid purging frequently powered-off VMs.

---

## 4. DHCP Server & Relay (VLAN 10 & VLAN 20)

Installed and authorized the DHCP Server role on `DC01` (bound to internal NIC `10.0.10.13`). Static IPs occupy `.1–.99`, so dynamic scopes use `.100–.200` to prevent conflicts.

| Scope Setting | VLAN10-Scope | VLAN20-Scope |
| :--- | :--- | :--- |
| Address Pool | `10.0.10.100 – 10.0.10.200 /24` | `10.0.20.100 – 10.0.20.200 /24` |
| Option 003 (Router) | `10.0.10.2` | `10.0.20.1` |
| Option 006 (DNS Servers) | `10.0.10.13`, `10.0.10.14` (added after DC02) | `10.0.10.13`, `10.0.10.14` (added after DC02) |
| Option 015 (Domain) | `corp.lab` | `corp.lab` |

**DHCP Relay on S5 (Cisco IOL):** Configured `ip helper-address 10.0.10.13` on `interface Vlan20` and saved with `write memory`. Validated end-to-end on `WIN8-CLIENT` (received lease `10.0.20.100`, gateway `10.0.20.1`, DNS `10.0.10.13`, suffix `corp.lab`, DNS A record updated, `nltest /dsgetdc:corp.lab` succeeded), then reverted Win8 to static `10.0.20.10` for Zabbix consistency.

---

## 5. Secondary Domain Controller (DC02) & Replication

To eliminate the single point of failure, **DC02** (`10.0.10.14/24`, gateway `10.0.10.2`, DNS `10.0.10.13` / `127.0.0.1`) was connected to S5 `Ethernet1/3` (VLAN 10, `spanning-tree portfast`) and promoted as an additional Domain Controller with DNS and Global Catalog.

* **Duplicate SID Resolution:** Initial promotion failed because `DC02` was cloned from an ungeneralized base image (confirmed via `whoami /user` showing identical machine SIDs). Resolved by running **Sysprep** (OOBE + Generalize + Shutdown) and re-promoting. Renamed to `DC02.corp.lab` using `netdom computername`.
* **Replication Fixes & Proof:** Resolved transient DNS lookup (`8524`), post-rename RPC (`1722`), and boot-order (`1908`) errors using `ipconfig /registerdns`, `nltest /dsregdns`, and `repadmin /syncall /AdeP`. Final `repadmin /replsummary` showed **0 / 5 failures** in both directions.
* **Object-Level Proof (`ReplTest`):** Created user `ReplTest` specifically on `DC02.corp.lab`, confirmed it appeared on `DC01.corp.lab`, deleted it on `DC01`, and confirmed deletion replicated back to `DC02`.

---

## 6. FSMO Roles & AD Sites and Services

* **FSMO Audit (`netdom query fsmo` & `dsquery server -hasfsmo pdc`):** All five roles (Schema Master, Domain Naming Master, PDC Emulator, RID Master, Infrastructure Master) reside on `DC01.corp.lab`. No role transfer or seize was performed.
* **Sites & Subnets:** Added `10.0.10.0/24` and `10.0.20.0/24` to `Default-First-Site-Name` in AD Sites and Services. Verified `nltest /dsgetsite` on `win-client` returned `Default-First-Site-Name` and confirmed KCC auto-generated bi-directional NTDS replication connection objects on both `DC01` and `DC02`.

---

## 7. Command Quick Reference

```cmd
dcdiag /q                                        # Quick DC health check (errors only)
dcdiag /test:dns /v                              # Verbose DNS diagnostic audit
nltest /dsgetdc:corp.lab                         # Verify DC locator / SRV discovery
nltest /dsgetsite                                # Verify client AD site membership
repadmin /replsummary                            # Replication summary across all DCs
repadmin /syncall /AdeP                          # Force bi-directional sync (all partitions)
netdom query fsmo                                # List all 5 FSMO role holders
dsquery server -hasfsmo pdc                      # Cross-check PDC Emulator holder
```