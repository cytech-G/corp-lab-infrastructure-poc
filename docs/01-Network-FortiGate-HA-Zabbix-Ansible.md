# Volume 01: Network, FortiGate HA, Zabbix 6.0 & Ansible Automation

**Enterprise Infrastructure & Security PoC (`corp.lab`)**  
**Technical Runbook & Configuration Baseline** • PNETLab Multi-VLAN Topology (Cisco IOL, FortiOS, Ubuntu 20.04, Windows)

> **Security Hygiene:** All lab passwords and shared secrets are replaced with `<PASSWORD>` or `<DB_PASSWORD>`. Each section summarizes what was configured, why it is required, and how it differs in production environments.

---

## 1. Lab Topology & IP Addressing

This Proof-of-Concept (PoC) models a single-site enterprise office on PNETLab: `R12` acts as the upstream router, FortiGate HA (`Fortinet2` primary / `Fortinet3` secondary) secures the perimeter, `S4` acts as the core L3 switch, `S5` provides L3 access switching for VLAN 10 and VLAN 20, Zabbix 6.0 monitors hosts, and Ansible automates Linux and Windows management over SSH and WinRM.

| Device / Node | IP Address / Interface | Role / Function |
| :--- | :--- | :--- |
| **S4 (Core Switch - Cisco IOL)** | `10.0.10.1/24` (Vlan10)<br>`10.0.99.1/24` (Vlan99) | Core routing, EIGRP 100 / OSPF 1 redistribution, transit link to FortiGate |
| **S5 (Access Switch - Cisco IOL)** | `10.0.10.2/24` (Vlan10)<br>`10.0.20.1/24` (Vlan20) | Access/L3 switch, default gateways for VLAN 10/20 endpoints |
| **FortiGate HA (Fortinet2 / Fortinet3)** | `10.0.99.2/24` (port2.99)<br>`10.0.100.2/24` (port1) | Active-Passive HA firewall, upstream link to R12, heartbeat on `port3` |
| **Zabbix Server (Ubuntu 20.04)** | `10.0.10.20/24` | Zabbix 6.0 LTS monitoring server, MySQL backend, Apache web UI |
| **Ansible Control Node (Ubuntu 20.04)** | `10.0.10.50/24` | Automation node running `ansible-core 2.13.13` in Python venv |
| **Windows Client (`win-client`)** | `10.0.10.11/24` | VLAN 10 Windows endpoint managed via WinRM and Zabbix Agent 2 |
| **Windows Server (`win-ad` / `DC01`)** | `10.0.10.13/24` | Domain Controller (promoted in Volume 02: AD Core, DNS & DHCP) |

---

## 2. Cisco IOL Switch Configuration

### 2.1 S5 Access Ports (PC / Server Connectivity)
Assigns endpoint interfaces to VLAN 10 as access ports and saves the configuration to NVRAM so settings persist across reloads.

```cisco
interface range Ethernet0/1 - 3
 switchport mode access
 switchport access vlan 10
 no shutdown
exit
write memory
```

### 2.2 S4 Core Switch (SVIs, Trunk & Redistribution)
`S4` bridges the EIGRP domain (access layer) and the OSPF domain (FortiGate transit link on VLAN 99). Using `passive-interface` prevents unnecessary routing protocol hellos from being sent onto client/server VLANs, matching production security best practices.

```cisco
interface Vlan10
 ip address 10.0.10.1 255.255.255.0

interface Vlan99
 ip address 10.0.99.1 255.255.255.0

interface Ethernet0/0
 switchport mode access
 switchport access vlan 99

interface Ethernet0/1
 switchport mode access
 switchport access vlan 99

interface Ethernet0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20

router eigrp 100
 network 10.0.10.0 0.0.0.255
 redistribute ospf 1 metric 10000 100 255 1 1500
 passive-interface default
 no passive-interface Vlan10
 eigrp router-id 4.4.4.4

router ospf 1
 router-id 4.4.4.4
 redistribute eigrp 100 subnets
 passive-interface Vlan10
 network 10.0.99.0 0.0.0.255 area 0
```

### 2.3 S5 Layer 3 Routing
Configures SVIs for VLAN 10 and VLAN 20, sets a default route toward `S4` (`10.0.10.1`), and advertises connected subnets in EIGRP 100.

```cisco
interface Vlan10
 ip address 10.0.10.2 255.255.255.0

interface Vlan20
 ip address 10.0.20.1 255.255.255.0

ip route 0.0.0.0 0.0.0.0 10.0.10.1

router eigrp 100
 network 10.0.10.0 0.0.0.255
 network 10.0.20.0 0.0.0.255
 passive-interface Vlan20
```

---

## 3. FortiGate Firewall & HA Configuration

FortiGate denies traffic by default. Explicit policies permit traffic on the S4 transit link and upstream R12 link. High Availability is configured in Active-Passive (`a-p`) mode with `port3` as the heartbeat interface.

> **Production Note:** Replace `ALL` services and addresses with least-privilege firewall rules.

```fortios
config system interface
    edit "port2.99"
        set vdom "root"
        set ip 10.0.99.2 255.255.255.0
        set allowaccess ping https ssh
        set interface "port2"
        set vlanid 99
    next
end

config firewall policy
    edit 1
        set name "Allow_S4_Traffic"
        set srcintf "port2"
        set dstintf "port2"
        set srcaddr "all"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "ALL"
    next
    edit 2
        set name "R12-to-LAN-PING"
        set srcintf "port1"
        set dstintf "port2"
        set srcaddr "all"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "ALL"
    next
end

config system ha
    set group-name "FGT-HA-Cluster"
    set mode a-p
    set hbdev "port3" 50
end
```

---

## 4. Ubuntu Nodes: Dual-NIC Netplan Configuration

Both Linux nodes use a dual-NIC layout: one interface on VLAN 10 with a static IP and no default gateway (internal lab communication only), and one NAT interface via DHCP for package downloads. Avoiding two default gateways prevents asymmetric routing conflicts.

### 4.1 Ansible Node (`/etc/netplan/00-installer-config.yaml`)
```bash
cat > /etc/netplan/00-installer-config.yaml << 'EOF'
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: yes
    eth1:
      addresses: [10.0.10.50/24]
EOF
netplan apply
```

### 4.2 Zabbix Server Node (`/etc/netplan/00-installer-config.yaml`)
```bash
cat > /etc/netplan/00-installer-config.yaml << 'EOF'
network:
  version: 2
  ethernets:
    eth0:
      addresses: [10.0.10.20/24]
    eth1:
      dhcp4: yes
EOF
netplan apply
```

---

## 5. Zabbix 6.0 LTS Server Installation

Ubuntu 20.04 supports Zabbix 6.0 LTS cleanly via official packages. MySQL stores Zabbix configuration and telemetry using `utf8mb4`. The global variable `log_bin_trust_function_creators` is temporarily enabled (`1`) during schema import and immediately reverted to `0` for security.

```bash
wget https://repo.zabbix.com/zabbix/6.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_6.0+ubuntu20.04_all.deb
dpkg -i zabbix-release_latest_6.0+ubuntu20.04_all.deb
apt update
apt install -y zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf \
    zabbix-sql-scripts zabbix-agent2 mysql-server

mysql -uroot << 'EOF'
create database zabbix character set utf8mb4 collate utf8mb4_bin;
create user zabbix@localhost identified by '<DB_PASSWORD>';
grant all privileges on zabbix.* to zabbix@localhost;
set global log_bin_trust_function_creators = 1;
EOF

zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | \
    mysql --default-character-set=utf8mb4 -uzabbix -p zabbix

mysql -uroot -e "set global log_bin_trust_function_creators = 0;"

sed -i 's/^# DBPassword=.*/DBPassword=<DB_PASSWORD>/' /etc/zabbix/zabbix_server.conf
sed -i 's|# php_value date.timezone .*|php_value date.timezone Asia/Riyadh|' /etc/zabbix/apache.conf

systemctl restart zabbix-server zabbix-agent2 apache2
systemctl enable zabbix-server zabbix-agent2 apache2
```

**Web UI:** Access `http://10.0.10.20/zabbix`, complete the setup wizard, and log in as `Admin` (ensure the password does not contain `Zabbix`, `Admin`, or `Administrator`).

---

## 6. Ansible Control Node & Inventory

Because the default system Ansible 2.9 lacks newer collection features, an isolated Python virtual environment (`/root/ansible-venv`) was created with `ansible-core 2.13.13`, `zabbix-api`, and `pywinrm`. Activate the venv after every VM restart with `source /root/ansible-venv/bin/activate`.

```bash
apt install -y python3-venv
python3 -m venv /root/ansible-venv
source /root/ansible-venv/bin/activate
pip install --upgrade pip
pip install ansible-core==2.13.13 zabbix-api pywinrm
ansible-galaxy collection install ansible.windows
ansible-galaxy collection install --no-deps community-zabbix-1.9.3.tar.gz

# Passwordless SSH to Zabbix node
ssh-keygen -t ed25519 -N "" -f /root/.ssh/id_ed25519
ssh-copy-id root@10.0.10.20
```

### 6.1 Inventory File (`/root/lab/inventory.ini`)
> **Lab vs. Production:** HTTP 5985 with Basic auth is used only for isolated lab testing. Production environments require HTTPS (TCP 5986) with Kerberos and Ansible Vault for secrets.

```bash
mkdir -p /root/lab/files
cat > /root/lab/inventory.ini << 'EOF'
[zabbix_server]
10.0.10.20

[zabbix_server:vars]
ansible_user=root
ansible_python_interpreter=/usr/bin/python3

[windows]
10.0.10.11

[windows:vars]
ansible_user=Administrator
ansible_connection=winrm
ansible_port=5985
ansible_winrm_scheme=http
ansible_winrm_transport=basic

[winserver]
10.0.10.13

[winserver:vars]
ansible_user=Administrator
ansible_connection=winrm
ansible_port=5985
ansible_winrm_scheme=http
ansible_winrm_transport=basic
EOF
```

---

## 7. Windows Endpoint Preparation (WinRM)

Run the following PowerShell commands (as Administrator) on both `win-client` (`10.0.10.11`) and `win-ad` (`10.0.10.13`) to enable Ansible WinRM connectivity. Set the static IP on `win-ad` as shown.

```powershell
net user Administrator /active:yes
net user Administrator "<PASSWORD>"
Get-NetConnectionProfile | Set-NetConnectionProfile -NetworkCategory Private
Enable-PSRemoting -Force -SkipNetworkProfileCheck
winrm set winrm/config/service '@{AllowUnencrypted="true"}'
winrm set winrm/config/service/auth '@{Basic="true"}'
netsh advfirewall firewall add rule name="WinRM 5985" dir=in action=allow protocol=TCP localport=5985
Restart-Service WinRM

# Static IP on win-ad (10.0.10.13)
netsh interface ipv4 set address name="Ethernet" static 10.0.10.13 255.255.255.0
```

**Connectivity Check (Ansible Node):**
```bash
export ANSIBLE_HOST_KEY_CHECKING=False
ansible windows -i inventory.ini -m ansible.windows.win_ping --ask-pass
ansible winserver -i inventory.ini -m ansible.windows.win_ping --ask-pass
```

---

## 8. Ansible Automation Playbooks

All playbooks are designed to be **idempotent** (re-running produces `changed=0, failed=0` when the desired state already exists). Interactive `vars_prompt` prevents storing plaintext Zabbix credentials in YAML files.

### 8.1 Host Group Creation (`01-zabbix-group.yml`)
```yaml
---
- name: Create Lab-Servers host group in Zabbix
  hosts: localhost
  connection: local
  gather_facts: false
  vars_prompt:
    - name: zbx_password
      prompt: "Zabbix Admin password"
      private: true
  tasks:
    - name: Ensure Lab-Servers group exists
      community.zabbix.zabbix_group:
        server_url: http://10.0.10.20/zabbix
        login_user: Admin
        login_password: "{{ zbx_password }}"
        host_groups:
          - Lab-Servers
        state: present
```

### 8.2 Linux Agent & Host Registration (`02-agent-ansible-node.yml`)
Installs `zabbix-agent2` on the Ansible control node, updates `Server`, `ServerActive`, and `Hostname` via `lineinfile` with restart handlers, flushes handlers, and registers `ansible-ctrl` with the `Linux by Zabbix agent` template.

```yaml
---
- name: Deploy Zabbix agent2 on Ansible node
  hosts: localhost
  connection: local
  become: true
  vars_prompt:
    - name: zbx_password
      prompt: "Zabbix Admin password"
      private: true
  tasks:
    - name: Download Zabbix 6.0 repo package
      ansible.builtin.get_url:
        url: https://repo.zabbix.com/zabbix/6.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_6.0+ubuntu20.04_all.deb
        dest: /tmp/zabbix-release.deb

    - name: Install repo package
      ansible.builtin.apt:
        deb: /tmp/zabbix-release.deb

    - name: Ensure zabbix-agent2 installed
      ansible.builtin.apt:
        name: zabbix-agent2
        state: present
        update_cache: true

    - name: Configure agent parameters
      ansible.builtin.lineinfile:
        path: /etc/zabbix/zabbix_agent2.conf
        regexp: "{{ item.regexp }}"
        line: "{{ item.line }}"
      loop:
        - { regexp: '^Server=', line: 'Server=10.0.10.20' }
        - { regexp: '^ServerActive=', line: 'ServerActive=10.0.10.20' }
        - { regexp: '^Hostname=', line: 'Hostname=ansible-ctrl' }
      notify: restart agent

    - name: Flush handlers to apply config changes
      ansible.builtin.meta: flush_handlers

    - name: Enable and start zabbix-agent2
      ansible.builtin.service:
        name: zabbix-agent2
        state: started
        enabled: true

    - name: Register host in Zabbix
      community.zabbix.zabbix_host:
        server_url: http://10.0.10.20/zabbix
        login_user: Admin
        login_password: "{{ zbx_password }}"
        host_name: ansible-ctrl
        host_groups:
          - Lab-Servers
        link_templates:
          - Linux by Zabbix agent
        interfaces:
          - type: 1
            main: 1
            useip: 1
            ip: 10.0.10.50
            dns: ""
            port: "10050"
        state: present

  handlers:
    - name: restart agent
      ansible.builtin.service:
        name: zabbix-agent2
        state: restarted
```

### 8.3 Windows Agent Deployment (`04-agent-windows.yml` & `05-agent-winserver.yml`)
Because Windows nodes have no direct internet access, the Ansible control node downloads the MSI via `delegate_to: localhost`, copies it to `C:\Temp` with `win_copy`, installs it silently, creates an idempotent inbound TCP `10050` firewall rule, ensures the service is running, and registers the host in Zabbix under `Windows-Servers`. The server playbook (`05-agent-winserver.yml`) reuses the exact same template via `sed` targeting `winserver` / `win-ad` / `10.0.10.13`.

---

## 9. Final Verification & Known Open Issues

| Check | Expected Result |
| :--- | :--- |
| Zabbix Web `Data collection → Hosts` | `ansible-ctrl`, `win-client`, and `win-ad` show green `ZBX` status |
| Re-run playbooks (idempotency check) | `changed=0`, `failed=0` |
| `win_ping` (`10.0.10.11` & `10.0.10.13`) | `"ping": "pong"` |
| Zabbix Latest Data | CPU, memory, and disk metrics populated for Linux/Windows templates |

### Known Open Issues Recorded in Volume 01
* **S5 to FortiGate (`10.0.99.2`) Ping Failure:** `S4` reaches `10.0.99.2`, but `S5` fails. VLAN 10 internal traffic (Zabbix/Ansible/Windows) is unaffected; tracked as an open transit routing investigation.
* **Zabbix Node NIC (`tap NO-CARRIER`):** Resolved by restarting the host machine rather than individual node Stop/Start.