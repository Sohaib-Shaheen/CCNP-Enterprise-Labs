# 🚀 IPsec over GRE | Full Enterprise Network Lab

> **A Complete Enterprise Lab:** WAN + LAN + Security + Redundancy - All in One Topology.
> Built in **EVE-NG** | Tested & Verified | CCNP Enterprise Level

![Topology](IPSec%20over%20GRE.png)

---

## 📌 Lab Overview

Is Lab me **2 Branch Sites** ko **Internet (BGP Core)** ke upar se **Secure GRE over IPsec Tunnel** se jora gaya hai.
Branch ke andar **HSRP, EtherChannel, DHCP, IPSLA Tracking** se **Full Redundancy** di gayi hai, taake koi ek Link ya Device down ho to bhi Network na ruke.

**Main Goal:** Branch to Branch **Secure + Redundant** Communication.

---

## 🗺️ Topology Breakdown

### 1. WAN Side - Service Provider Core
| Device | Role | Protocol |
| :--- | :--- | :--- |
| R2, R3, R4 | ISP Core Routers | BGP AS 10 + OSPF |
| R1 | Branch-1 Edge Router | GRE over IPsec + EIGRP |
| R5 | Branch-2 Edge Router | GRE over IPsec + NAT PAT |

- **ISP Core:** OSPF for Loopbacks + IBGP for Customer Routes
- **Tunnel:** GRE Tunnel `Tunnel 0` over IPsec - Encrypted Branch to Branch Traffic
- **R5:** NAT PAT - Branch ke Private IPs ko Internet pe nikalne ke liye

### 2. LAN Side - Campus Network
| Device | Role | Key Config |
| :--- | :--- | :--- |
| MLS6 | Core Switch 1 | HSRP Active for VLAN 50, STP Root for VLAN 50 |
| MLS7 | Core Switch 2 | HSRP Active for VLAN 40, STP Root for VLAN 40 |
| SW8 | Access Switch | LACP to SW9 |
| SW9 | Access Switch | LACP to SW8 |
| SW10 | Access Switch | LACP to MLS7, PagP to MLS6 |

### 3. Redundancy - Agar Kuch Down Ho Jaye To?
- **HSRP:** VLAN 40 ka Active Gateway **MLS7**, VLAN 50 ka Active **MLS6**. Ek down to dusra 1 sec me le lega.
- **EtherChannel:** LACP + PagP - 2 Links ko mila ke 1 Logical Link banaya, Bandwidth Double + Failover.
- **IPSLA + TRACK:** MLS6/MLS7 Internet ko ping karte rehte hain. Agar Track fail ho to HSRP Priority khud kam ho jati hai aur dusra Switch Active ban jata hai.
- **STP:** VLAN 40 ka Root **MLS7**, VLAN 50 ka Root **MLS6** - Load Balancing ke liye.

### 4. Services
- **DHCP Server:** MLS6/MLS7 se VLANs ke liye Auto IP
    - VLAN 10: `192.168.10.0/24`
    - VLAN 20: `192.168.20.0/24`
    - VLAN 30: `192.168.30.0/24`
    - VLAN 40: `172.40.1.0/16`
    - VLAN 50: `172.50.1.0/16`
- **EIGRP:** Branch LAN me Internal Routing
- **BGP:** WAN me Inter-Branch Routing

---

## 📁 Lab Files Structure

---

## ⚙️ How To Run This Lab

1.  `IPSec over GRE.unl` file download karo
2.  EVE-NG me **Import** karo
3.  `configs/` folder se har device ki config **Load** karo
4.  Sab devices ko **Start** karo aur 2 min wait karo

---

## ✅ Verification Commands

**1. Tunnel Check (R1 / R5):**
```bash
show crypto ipsec sa
show interface tunnel 0
show ip route eigrp
