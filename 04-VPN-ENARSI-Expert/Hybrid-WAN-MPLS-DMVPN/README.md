<div align="center">

# 🚀 ENTERPRISE HYBRID WAN
### MPLS Primary + DMVPN Backup | High Availability Networking Lab

[CCNP](https://img.shields.io/badge/CCNP-Enterprise-blue?style=for-the-badge&logo=cisco)
[MPLS](https://img.shields.io/badge/MPLS-Primary_WAN-orange?style=for-the-badge)
[DMVPN](https://img.shields.io/badge/DMVPN-Backup_WAN-green?style=for-the-badge)
[EVE-NG](https://img.shields.io/badge/Lab-EVE--NG-red?style=for-the-badge)
[Cisco](https://img.shields.io/badge/Cisco-IOS-1BA0D7?style=for-the-badge&logo=cisco)

**If MPLS goes down, business should NOT stop.**

</div>

---

## 📸 Topology

![Topology](topology.png)

---

## 🎯 What Is This Lab?

> An Enterprise-grade Hybrid WAN connecting **Headquarters (HQ)** with **Remote Branches** with full redundancy.

| | Primary Path | Backup Path |
| :--- | :--- | :--- |
| **Technology** | **MPLS L3VPN** | **DMVPN** |
| **Status** | ✅ Preferred | ✅ Standby |
| **Routing** | eBGP + MP-BGP | OSPF over Tunnel |
| **When It Works** | Normal Condition | When MPLS Fails |

---

## 🏗️ Architecture

### 1️⃣ Primary WAN - MPLS
- **eBGP** → CE to PE Routing
- **MP-BGP VPNv4** → VPN Route Exchange Between PE
- **OSPF** → Provider IGP
- **LDP** → Label Distribution

### 2️⃣ Backup WAN - DMVPN
- **Hub:** HQ-EDGE-2
- **Spokes:** Branch Routers
- **mGRE + NHRP + IPsec** → Secure Dynamic Tunnel
- **OSPF** → Separate Process for DMVPN Routing

### 3️⃣ High Availability
- MPLS Preferred via **AD / Metric Tuning**
- DMVPN Automatic Backup
- **Auto Failover + Auto Restore**

---

## ✅ Failover Test Results

| # | Test Case | Result |
| :--- | :--- | :--- |
| 1 | MPLS UP → Traffic via MPLS | ✅ PASS |
| 2 | MPLS DOWN → Traffic shift to DMVPN | ✅ PASS |
| 3 | MPLS UP Again → Traffic back to MPLS | ✅ PASS |
| 4 | HQ to Branch Continuous Ping | ✅ NO MAJOR LOSS |

---

## 📂 Lab Files

---

## 🧠 Key Learnings

- BGP to OSPF Redistribution & Route Filtering
- AD vs Longest Prefix Match
- Asymmetric Routing Troubleshooting
- MPLS Label Switching + DMVPN NHRP
- HSRP + EtherChannel for LAN Redundancy

---

## 🛠️ Lab Environment
**EVE-NG | Cisco IOS | Wireshark**

---

## 👨‍💻 Author
### Sohaib Shaheen
**Network Engineer | CCNP Enterprise**

⭐ **If this lab helped you, give it a Star!**
