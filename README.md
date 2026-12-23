# soc-home-lab-wazuh
Virtualized SOC Home Lab using Wazuh SIEM, Kali Linux, and Windows 10 (SMB brute-force detection &amp; pipeline troubleshooting)

## Screenshots

### 1. Reconnaissance & Attack Simulation (`kali`)
`nmap` scan confirming port `445/tcp` open on `192.168.10.101`, followed by `smbclient` triggering `NT_STATUS_LOGON_FAILURE`:
![Kali nmap and smbclient output](images/kali%20.png)

### 2. Raw Alert Log Verification (`vmtest`)
Wazuh Manager `alerts.json` entry showing Rule `60122`, Windows Event ID `4625`, target user `testuser`, and source `KALI` (`192.168.10.254`):
![alerts.json 60122 output](images/info.png)

### 3. Troubleshooting: Disk Watermark Root Cause (`vmtest`)
Root LVM partition hit `92%` (`20G / 23G`), triggering the Wazuh Indexer read-only block before expanding the disk:
![df -h showing 92% disk usage](images/troubleshoot.png)

### 4. SIEM Detection Dashboard (Wazuh Threat Hunting)
After expanding the disk, clearing the read-only lock, and restarting Filebeat, all **5 hits** for `rule.id: 60122` appeared on `win10-lab`:
![Wazuh Threat Hunting 60122 alerts](images/dashboard.png)
