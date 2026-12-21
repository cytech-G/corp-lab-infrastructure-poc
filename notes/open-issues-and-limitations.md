# Open Issues, Emulator Limitations & Follow-Ups (`corp.lab`)

This tracker consolidates known emulator constraints, licensing blockers, deferred tests, and lab cleanup items across **Volumes 01–05** so they remain transparent in the portfolio.

---

## 1. Emulator & Platform Limitations

| ID | Area | Impact | Root Cause / Context | Recommended Next Validation |
| :--- | :--- | :--- | :--- | :--- |
| **LIM-01** | **802.1X / PEAP on `S5`** | Wired 802.1X port-control could not be enforced end-to-end | Cisco IOL emulator did not emit EAP requests (`show dot1x statistics` remained `0`; `tcpdump` on `0x888e` saw no EAPOL frames). Rolled back cleanly to restore client connectivity. | Validate NPS/PEAP with `eapol_test` from a Linux host or re-test on a switch image/hardware with full EAPOL forwarding. |
| **LIM-02** | **FortiGate Eval Licenses** | Blocked LDAP/FSSO integration and policy CLI testing | Both `Fortinet2` and `Fortinet3` evaluation licenses (`v7.0.5`) expired in Oct 2026, removing `config user` / `config firewall` CLI branches. | Re-test with active/renewed lab licenses or document as a known perimeter constraint. |
| **LIM-03** | **Zabbix Node NIC (`tap NO-CARRIER`)** | Transient link-down state on lab VM | Individual node Stop/Start did not always clear the carrier state on the host bridge. | Restart the host machine when `tap NO-CARRIER` recurs. |

---

## 2. Routing & Operational Investigations

* **`S5` to FortiGate (`10.0.99.2`) Ping Failure:** `S4` reaches `10.0.99.2`, whereas `S5` fails. Internal VLAN 10 traffic (Zabbix, Ansible, Windows) was unaffected; transit routing remains an open investigation.
* **Clock Skew on `DC01`:** Recorded an approximate 3-hour offset relative to reference UTC/local time. Left unadjusted during the lab to avoid disrupting Kerberos skew checks; align NTP/W32Time in production.

---

## 3. Deferred Tests & Production Gaps

* **Backup & Recovery:** Recurring daily Windows Server Backup schedules were not configured, and actual bare-metal/DSRM restore was deferred due to single-DC risk in the lab.
* **Helpdesk Delegation Proofs:** Direct `runas /user:CORP\hd01` on `DC01` returned Error `1385` (expected—no local logon on DC). RSAT/ADUC workstation validation and negative OU-boundary password-reset tests remain pending.
* **Zabbix Alerting & Agent Hygiene:** External notification channels (email/Slack/Teams) were not wired; re-verify `WIN8-CLIENT` agent status after GPO firewall changes and confirm `Linux-zabbix-server` console reachability.

---

## 4. Lab Cleanup Candidates

* **`RBTest` Account:** Temporary Active Directory Recycle Bin test account still present in `CORP\Users`.