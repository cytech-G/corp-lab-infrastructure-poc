# Volume 03: AGDLP Shares, Home Folders, GPO & Helpdesk Delegation

**Enterprise Infrastructure & Security PoC (`corp.lab`)**  
**Technical Runbook & Access Verification** • RBAC File Shares, Drive Mapping, Password/Lockout Policy, Security GPOs & Delegation

> **Scope & Hygiene:** Covers AD lab stages 8, 11, 12, 14, 15, and 18 from the master runbook. All lab passwords are replaced with `<PASSWORD>`. Permissions follow the principle that the most restrictive effective rule applies.

---

## 1. Shared Folders & AGDLP Access Control

File shares on **DC01** (`C:\Shares`) use a two-layer security model: wide Share permissions (`Everyone: Full Control` or `Domain Users: Change`) paired with strict NTFS permissions so all access policy remains centralized. Inheritance was disabled and `Users` / `Authenticated Users` were removed before assigning department groups.

| Share / Path | Global / Domain Local Group | NTFS Access | Validated Behavior |
| :--- | :--- | :--- | :--- |
| `\\DC01\Sales` | `CORP\Sales` | Modify | `sales01` allowed; `acc01` & `des01` denied |
| `\\DC01\Accounts` | `CORP\Accounts` | Modify | `acc01` allowed; `sales01` & `des01` denied |
| `\\DC01\Design` | `CORP\Design` | Modify | `des01` allowed; `sales01` & `acc01` denied |
| `\\DC01\Common` | `DL_Common_RO` (Sales, Design)<br>`DL_Common_RW` (Accounts) | Read & Execute / Modify | AGDLP verified across VLAN 10 & VLAN 20; stale logon tokens resolved via sign out/in (confirmed with Effective Access) |

---

## 2. User Home Folders (`H:`)

Created hidden share `\\DC01\Home$` backed by `C:\Shares\Home` with Share permission `CORP\Domain Users: Change`. On the root folder, inheritance was disabled via `icacls`, `BUILTIN\Users` removed, and `Authenticated Users` granted Traverse only (`(X)`) so users cannot list sibling folders.

```cmd
icacls C:\Shares\Home /inheritance:d
icacls C:\Shares\Home /remove "BUILTIN\Users"
icacls C:\Shares\Home /grant "NT AUTHORITY\Authenticated Users:(X)"
```

Configured ADUC Profile Home Folder to `H:` → `\\DC01\Home$\%username%` for `sales01`, `acc01`, and `des01`, and explicitly assigned `Modify` on each user subfolder (handling ADUC's warning when `acc01` did not auto-populate NTFS permissions).

---

## 3. GPO Preferences: Drive Mapping

Linked `Corp-Drive-Mapping` to `CORP → Users` using **User Configuration → Preferences → Drive Maps** (Action: `Create`) with Item-Level Targeting so drives map only for matching security groups. Initial `A:` and `D:` assignments collided with floppy/CD devices on client VMs and were corrected to `T:` and `U:`.

| Drive | UNC Target | Targeting / Scope |
| :--- | :--- | :--- |
| `S:` | `\\DC01\Sales` | Security Group: `CORP\Sales` |
| `T:` | `\\DC01\Accounts` | Security Group: `CORP\Accounts` |
| `U:` | `\\DC01\Design` | Security Group: `CORP\Design` |
| `P:` | `\\DC01\Common` | All users (read/write enforced by AGDLP) |

---

## 4. Domain Password & Account Lockout Policy

Updated **Default Domain Policy** (domain root, not an OU GPO) and verified before/after state with `Get-ADDefaultDomainPasswordPolicy`:

* **Minimum password length:** `7` → `12` (complexity remained enabled).
* **Account lockout:** Threshold `5` failed attempts, Duration `15` minutes, Reset counter `15` minutes.
* **Validation:** Confirmed 5 bad passwords locked `sales01`; 8-character password reset was rejected; admin unlock restored access.

---

## 5. Computer Security GPOs (`CORP\Computers`)

* **`Corp-Logon-Banner`:** Interactive logon caption (`CORP Notice`) and legal notice text applied and verified via `gpresult` and registry keys.
* **`Corp-ScreenLock`:** Machine inactivity limit set to `300` seconds (`InactivityTimeoutSecs = 0x12c`).
* **`Corp-USB-Block`:** Removable Disks deny write access enabled (`Deny_Write = 0x1`).
* **`Corp-Firewall`:** Inbound TCP `10050` rule for Zabbix Agent scoped to `10.0.10.20` (`RA4=10.0.10.20`), verified in registry.

---

## 6. Least-Privilege Helpdesk Delegation

Created `HelpDesk` (Global Security group) and user `hd01` (placed outside `CORP\Users`). Using the Delegation of Control wizard on `CORP → Users` (property-specific, User objects only), delegated **Reset password**, **Read lockoutTime**, and **Write lockoutTime**.

* **ACL Proof:** `dsacls` confirmed `CORP\HelpDesk` held only `Reset Password` and `lockoutTime` Read/Write property access.
* **Audit Proof:** Tested unlock via `runas /netonly /user:CORP\hd01 mmc.exe dsa.msc`; Security log **Event ID 4767** recorded Subject `hd01` unlocking `Sales01`.
* **Open Checks:** Direct `runas /user:CORP\hd01` on DC01 returned Error `1385` (expected—no local logon on DC); RSAT/ADUC workstation testing and negative OU-boundary password-reset proofs remain open.