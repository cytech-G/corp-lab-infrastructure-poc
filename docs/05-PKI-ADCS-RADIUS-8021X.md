# Volume 05: AD CS PKI, Auto-Enrollment & NPS/RADIUS

**Enterprise Infrastructure & Security PoC (`corp.lab`)**  
**Technical Runbook & Verification Record** • Enterprise Root CA, Certificate Auto-Enrollment, RADIUS Secret Rotation & 802.1X Analysis

> **Scope & Hygiene:** Covers AD lab stages 20 and 25–32 from the master runbook. All passwords and shared secrets are excluded; any shared secret previously visible in a lab screenshot was rotated on NPS and S5.

---

## 1. FortiGate LDAP Bind Prep & License Finding

Created a least-privilege read-only service account (`svc-fortigate@corp.lab`) in `CORP\Users` with *User cannot change password* and *Password never expires*, verified membership was limited to `Domain Users`, and confirmed LDAP port `389` listening on `DC01`.

* **Bind DN:** `CN=svc-fortigate,OU=Users,OU=CORP,DC=corp,DC=lab`
* **Base DN:** `DC=corp,DC=lab`
* **Blocker Discovered:** Both `Fortinet2` and `Fortinet3` evaluation licenses expired in Oct 2026 (`v7.0.5`), removing `config user` / `config firewall` CLI branches and blocking LDAP/FSSO integration testing. Transit reachability between `Fortinet2` and `DC01` also failed during testing.

---

## 2. NPS / RADIUS Setup & Secret Rotation

Installed Network Policy and Access Services (NPAS) on `DC01`, registered NPS in Active Directory (`RAS and IAS Servers`), added `S5` (`10.0.10.2`) as a RADIUS client, and configured AAA/RADIUS on `S5` with source interface `Vlan10`.

```cisco
aaa new-model
aaa authentication login default none
aaa authentication dot1x default group radius
aaa authorization network default group radius
radius server NPS-DC01
 address ipv4 10.0.10.13 auth-port 1812 acct-port 1813
 key <PASSWORD>
exit
ip radius source-interface Vlan10
```

* **End-to-End RADIUS Check:** `test aaa group radius server 10.0.10.13 fakeuser fakepass legacy` returned a server reject, and `DC01` Security log recorded **Event ID 6273** (Reason Code 16), proving the `S5 → NPS → AD` authentication path.
* **Secret Rotation:** After catching an accidental placeholder/screenshot exposure, rotated the shared secret on both NPS and `S5`, re-verified via `test aaa`, and persisted with `write memory`.

---

## 3. AD CS Enterprise Root CA, Backup & CRL/AIA

Deployed Enterprise Root CA `corp-DC01-CA` (RSA 2048, SHA256, 5-year validity, `CN=corp-DC01-CA,DC=corp,DC=lab`), published the `RAS and IAS Server` template, and enrolled a server certificate for `DC01.corp.lab` (valid 12/10/2026 to 12/10/2027).

| PKI Area | Verified State | Production Note |
| :--- | :--- | :--- |
| **CA Backup** | Exported private key/CA cert (`.p12`) and DB/logs to `C:\CABackup`, then copied to remote share (`\\10.0.20.10\DCBackup$\CABackup`) | Use offline Root CA + dedicated issuing CA; store passphrase in vault; test restore |
| **CDP / AIA / CRL** | LDAP CDP & AIA enabled; 1-week CRL / 1-day delta; no HTTP CDP or OCSP responder | Add HTTP CDP / OCSP if non-domain devices require revocation checks |

---

## 4. Certificate Auto-Enrollment (Custom Template Diagnosis)

Linked `Corp-CertAutoEnroll` GPO enabling Computer Auto-Enrollment and verified `gpresult` on `win-client`. Although the built-in **Version 1** Computer template was issued, auto-enrollment did not issue a certificate. Cloning it into a custom template (`Corp-Computer-AutoEnroll`) with `Domain Computers` granted Read, Enroll, and Autoenroll—and running `certutil -pulse`—successfully enrolled `DESKTOP-E1GLBEF.corp.lab` into the Personal store.

---

## 5. 802.1X / PEAP Policy & Emulator Limitation

Created NPS network policy `Wired-8021X-PEAP` (Grant Access, PEAP with `DC01.corp.lab` certificate, EAP-MSCHAPv2, legacy weak methods disabled), configured `dot1x system-auth-control` and `authentication port-control auto` on `S5 Ethernet0/3`, and enabled Wired AutoConfig + PEAP on `win-client`.

* **Root Cause Finding:** `show dot1x statistics` remained `0`, `debug dot1x all` showed no EAP request emitted, and host `tcpdump` on `0x888e` captured no EAPOL frames. Rather than spending further cycles on an emulator limitation, 802.1X port-control was rolled back cleanly to restore client connectivity.
* **Recommended Next Validation:** Test NPS/PEAP directly with `eapol_test` from a Linux node or re-test on a switch image/platform with full EAPOL forwarding.