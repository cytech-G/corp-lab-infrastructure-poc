# Volume 04: Zabbix Event 4740 Alerting & Backup/Recovery

**Enterprise Infrastructure & Security PoC (`corp.lab`)**

**Technical Runbook & Verification Record** • Active Directory Monitoring, Noise Suppression, Recycle Bin & System State Backup

> **Scope & Hygiene:** Covers AD lab stages 7, 10, 13, and 19 from the master runbook. No secrets or credentials are included; operational notes distinguish verified outputs from open follow-ups.

---

## 1. Zabbix 6.0 Monitoring Across VLAN 10 & VLAN 20

Monitored `win-ad` (`DC01`, `10.0.10.13`), `win-client` (`10.0.10.11`), `WIN8-CLIENT` (`10.0.20.10`), and `WIN9-CLIENT` (`10.0.20.20`) using **Zabbix Agent 2** and the `Windows by Zabbix agent` template.

* **Offline MSI Staging:** For VLAN 20 hosts without internet access, the agent MSI was staged from `DC01` via a temporary hidden share (`\\DC01\Temp$`), configured with `Server=10.0.10.20` and `ServerActive=10.0.10.20`, and the share was removed after installation.
* **Persistent Routing & Firewall:** Added a static netplan route on the Zabbix server (`10.0.20.0/24 via 10.0.10.2 dev eth0`) so VLAN 20 polling did not fall back to the NAT interface. Configured inbound TCP `10050` rules and Windows service recovery (`sc failure` auto-restart after 60s).
* **Service Verification:** Confirmed `NTDS`, `DNS Server`, `Netlogon`, and `KDC` (Kerberos) reported `Running`; stopping/starting KDC triggered and auto-resolved a Zabbix problem alert.

---

## 2. Alert Fatigue Reduction (Macro & Lost Items)

To prevent noise from `GoogleUpdaterService` and `GoogleUpdaterInternalService` alerts on `DC01`, the host-level `{$SERVICE.NAME.NOT_MATCHES}` macro was updated to exclude `GoogleUpdater.+` (preserving the original template regex). To clear stale problems immediately during testing, *Keep lost resources period* was temporarily set to `0`, discovery was executed, and the default `30d` retention was restored.

---

## 3. Account Lockout Monitoring (Event ID 4740)

Because Windows event-log collection in Zabbix 6.0 relies on active checks, configured an active log item on `win-ad` and a manual-close trigger to capture every lockout event without auto-resolving.

| Component | Configuration |
| :--- | :--- |
| **Active Item** | Type: `Zabbix agent (active)` • Key: `eventlog[Security,,,,^4740$,,skip]` • Info: `Log` • Interval: `1m` |
| **Trigger** | Name: `Account lockout detected on {HOST.NAME}` • Severity: `High` • Expression: `length(last(/win-ad/eventlog[Security,,,,^4740$,,skip]))>0` |
| **Event Mode** | Problem generation: `Multiple` • OK generation: `None` • Manual close: Enabled |

**Validation & Clock Drift Note:** Triggering 5 failed logins for `CORP\sales01` raised a `High` problem containing the locked user and caller PC (`WIN8-CLIENT`). Verified 15-minute lockout expiration and manual acknowledgment/close. Recorded a ~3-hour clock skew on `DC01` relative to reference UTC/local time; left unadjusted during the lab to avoid breaking Kerberos skew checks.

---

## 4. AD Recycle Bin & Restore Verification

Enabled the forest-wide **AD Recycle Bin** in Active Directory Administrative Center (irreversible change). Validated recovery using a temporary test account (`RBTest`): created in `CORP\Users`, deleted, located in `Deleted Objects`, and restored back to `CORP\Users` with attributes intact.

---

## 5. System State Backup (Windows Server Backup)

Because `DC01` has a single 60 GB disk without a dedicated backup volume, staged a restricted share on `WIN8-CLIENT` (`\\WIN8-CLIENT\DCBackup$`, `CORP\Domain Admins: Full Control`, `Everyone` removed).

* **Backup Execution:** Installed Windows Server Backup and ran a one-time **System State** backup (VSS Copy Backup) to `\\WIN8-CLIENT\DCBackup$` (7.65 GB transferred; 8.04 GB on target).
* **Catalog Check:** Verified recoverability using `wbadmin get versions -backupTarget:\\WIN8-CLIENT\DCBackup$` (`Can recover: System State`).

---

## 6. Open Follow-Ups & Production Gaps

* **Restore & Schedule:** Actual bare-metal/DSRM restore was deferred (single-DC risk) and recurring daily backup schedules were not configured.
* **Alerting & Agent Hygiene:** Email/Slack/Teams actions were not wired; `WIN8-CLIENT` agent status after GPO firewall changes and `Linux-zabbix-server` console reachability require re-check.
* **Cleanup Candidates:** `RBTest` test account remains in `CORP\Users`.