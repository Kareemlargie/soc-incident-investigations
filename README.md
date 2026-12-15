# Security Onion 2.4 SOC Home Lab & PCAP Threat Hunting

An isolated Security Operations Center (SOC) home lab built on **Security Onion 2.4.190** in Oracle VirtualBox. This project demonstrates SIEM/NSM deployment, 3-NIC network segmentation, SaltStack troubleshooting, and CLI-based PCAP analysis using **Zeek** and **Suricata**.

---

## Architecture & Network Topology

```text
+-----------------------------------------------------------------------+
| Host Machine (Windows)                                                |
|  └── Analyst Workstation: [https://192.168.14.3](https://192.168.14.3) (Host-Only Subnet)     |
+-----------------------------------+-----------------------------------+
                                    |
                     [Host-Only: 192.168.14.0/24]
                                    |
+-----------------------------------v-----------------------------------+
| Security Onion 2.4.190 VM (Standalone / Eval Mode)                    |
|                                                                       |
|  ├── enp0s3 (NAT - 10.0.2.15/24)     -> Outbound OS & Rule Updates    |
|  ├── enp0s8 (Internal: SO-MONITOR)   -> Promiscuous SPAN / Packet Tap |
|  └── enp0s9 (Host-Only: 192.168.14.3)-> Isolated SOC Web & SSH Mgmt   |
|                                                                       |
|  Detection & Telemetry Stack:                                         |
|  • Zeek (Protocol Metadata: conn, ssl, known_hosts, known_services)   |
|  • Suricata (Signature-Based NIDS Alerts)                             |
+-----------------------------------------------------------------------+
