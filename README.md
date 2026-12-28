# Virtualized SOC Home Lab (Wazuh + Kali Linux + Windows 10)

A fully isolated, virtualized Security Operations Center (SOC) home lab built in **Oracle VirtualBox** to simulate real-world attack scenarios, collect Windows endpoint telemetry, detect threats with **Wazuh SIEM**, and troubleshoot production-style pipeline issues.

---

## Lab Architecture

```mermaid
flowchart LR
    subgraph Attack ["Attack Simulation"]
        K["Kali Linux VM<br/>(Nmap · Hydra · smbclient)"]
    end

    subgraph Endpoint ["Monitored Endpoint"]
        W["Windows 10 VM<br/>(Sysmon · Event ID 4625)"]
        A["Wazuh Agent & Filebeat"]
    end

    subgraph Server ["Centralized SOC (Ubuntu Server - vmtest)"]
        WM["Wazuh Manager<br/>(Rule 60122: Multiple Failed Logins)"]
        PY["soc-log-alert-detector<br/>(Python Log Parser & Alert Engine)"]
        WD["Wazuh Dashboard & Indexer"]
    end

    K -->|"Simulated SMB Brute-Force"| W
    W -->|"Local Security Logs"| A
    A -->|"Forwarded Logs"| WM
    WM --> WD
    W -.->|"Exported Event 4625 Logs"| PY
    PY -->|"Threshold Alerts & Triage Output"| OUT["Alert Report / Console"]
```

All virtual machines communicate over an isolated VirtualBox internal network.

| Host / VM | Role | OS / Tooling | IP Address / Access |
| :--- | :--- | :--- | :--- |
| **`vmtest`** | SIEM / Manager / Indexer | Ubuntu Server + Wazuh (All-in-One) | NAT + Port Forwarding (`2222` SSH, `8443` Dashboard) |
| **`win10-lab`** | Target Endpoint | Windows 10 + Wazuh Agent (`eventchannel`) | `192.168.10.101` |
| **`kali`** | Attacker Machine | Kali Linux (`nmap`, `smbclient`) | `192.168.10.254` |

---

## Detection Lab: SMB Failed Logon / Brute-Force Simulation

### 1. Reconnaissance (`nmap`)
Scanned the Windows 10 endpoint from Kali Linux to confirm SMB availability:
```bash
nmap -p 445 192.168.10.101
```
- **Result:** Port `445/tcp` (`microsoft-ds`) confirmed open.

### 2. Attack Simulation (`smbclient`)
Generated failed SMB authentication attempts against a non-existent user (`testuser`):
```bash
smbclient -L //192.168.10.101 -U testuser%WrongPass1
```
- **Result:** `session setup failed: NT_STATUS_LOGON_FAILURE` (SMBv2/v3 rejected the credentials cleanly).

### 3. Endpoint Telemetry Verification (Windows Event Viewer)
Confirmed Windows auditing (`Logon` & `Credential Validation` failure auditing) captured the attempt as **Event ID `4625`** in `Windows Logs → Security`.

### 4. SIEM Detection (Wazuh Threat Hunting)
Filtered Wazuh Dashboard (`Threat Hunting → Events`) by:
```text
rule.id: 60122
```

**Captured Alert Summary:**
- **Rule ID:** `60122` (*Logon Failure - Unknown user or bad password*, Level `5`)
- **MITRE ATT&CK:** `T1531` (Account Access Removal)
- **Windows Event ID:** `4625`
- **Target Agent:** `win10-lab` (`192.168.10.101`)
- **Target Username:** `testuser`
- **Source Workstation / IP:** `KALI` (`192.168.10.254`)
- **Total Hits:** `5` failed logon events captured in Threat Hunting

---

## Real-World Troubleshooting Solved

During testing, alerts stopped appearing in the Wazuh Dashboard after `19:09` even though `alerts.json` on `vmtest` actively recorded the `60122` events at `19:32`.

1. **Isolated the Break in the Pipeline**
   - Verified `alerts.json` on `vmtest` contained Event ID `4625` / Rule `60122`.
   - Inspected `/var/log/filebeat/filebeat` and identified:
     `failed to publish events: temporary bulk send failure`.
2. **Root Cause**
   - Checked disk usage (`df -h /`) and discovered the root LVM partition (`/dev/mapper/ubuntu--vg-ubuntu--lv`) was **92% full (`20G / 23G`, `1.9G` free)**.
   - This triggered the **Wazuh Indexer disk watermark**, placing indices into `read_only_allow_delete` mode and rejecting Filebeat bulk writes.
3. **Resolution**
   - Expanded the VirtualBox `.vdi` disk size and extended the Ubuntu LVM volume:
     ```bash
     sudo growpart /dev/sda 3
     sudo pvresize /dev/sda3
     sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
     sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
     ```
   - Cleared the indexer read-only block via the REST API:
     ```bash
    curl -k -u admin:<ADMIN_PASS> -X PUT "https://127.0.0.1:9200/_all/_settings" \
       -H 'Content-Type: application/json' \
       -d '{"index.blocks.read_only_allow_delete": null}'
     ```
   - Restarted Filebeat (`sudo systemctl restart filebeat`) and verified all `60122` alerts immediately resumed in Threat Hunting.

---

## Screenshots

### 1. Reconnaissance & Attack Simulation (`kali`)
`nmap` scan confirming port `445/tcp` open on `192.168.10.101`, followed by `smbclient` triggering `NT_STATUS_LOGON_FAILURE`:

![Kali nmap and smbclient output](./images/kali%20.png)

### 2. Raw Alert Log Verification (`vmtest`)
Wazuh Manager `alerts.json` entry showing Rule `60122`, Windows Event ID `4625`, target user `testuser`, and source `KALI` (`192.168.10.254`):

![alerts.json 60122 output](./images/info.png)

### 3. Troubleshooting: Disk Watermark Root Cause (`vmtest`)
Root LVM partition hit `92%` (`20G / 23G`), triggering the Wazuh Indexer read-only block before expanding the disk:

![df -h showing 92% disk usage](./images/troubleshoot.png)

### 4. SIEM Detection Dashboard (Wazuh Threat Hunting)
After expanding the disk, clearing the read-only lock, and restarting Filebeat, all **5 hits** for `rule.id: 60122` appeared on `win10-lab`:

![Wazuh Threat Hunting 60122 alerts](./images/dashboard.png)

### 5. Proactive Disk Usage Monitoring Alert (Wazuh Rule `100101`)
Custom Wazuh alert (`rule.id: 100101`, Level `10`) verified in Threat Hunting to catch high disk usage at 80%+ before hitting the 90% indexer read-only watermark:

![Wazuh Rule 100101 Disk Usage Alert](./images/disk-alert-100101.png)


---

## Next Steps / Planned Enhancements
- Add custom Wazuh correlation rules for brute-force thresholds (multiple `60122` events within 60 seconds).
- Expand attack simulations to include Sysmon telemetry and PowerShell encoded command detection.
- Document incident response playbooks for each detected MITRE ATT&CK technique.
