# Virtualized SOC Home Lab (Wazuh + Kali Linux + Windows 10)

A fully isolated, virtualized Security Operations Center (SOC) home lab built in **Oracle VirtualBox** to simulate real-world attack scenarios, collect Windows endpoint telemetry, detect threats with **Wazuh SIEM**, and troubleshoot production-style pipeline issues.

---

## Lab Architecture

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
