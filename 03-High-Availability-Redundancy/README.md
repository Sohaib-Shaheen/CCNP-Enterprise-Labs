# 🔥 HSRP + DHCP + LACP | Load Balancing Enterprise Lab

> **4 Routers, 4 Switches, 4 ISPs - Zero Single Point of Failure.**
> Built in **EVE-NG** | HSRP Load Balancing + LACP + DHCP | CCNP Enterprise Level

![Topology](topology.png)

---

## 📌 Lab Overview

Is Lab me **4 Routers** ko **HSRP Group** me lagaya gaya hai, taake koi ek Router down ho to bhi **VPCs ka Internet kabhi na ruke.**

Har Router **Ek VLAN ka Active Gateway (AVG)** hai aur **Baaki VLANs ka Standby / Secondary (AVF/SVG)** hai. Isi ko kehte hain **Real Load Balancing** - Kaam sab me bata hua hai, Bojh kisi ek pe nahi.

Upar se **Switches ke beech LACP** lagaya hai taake Link bhi Double ho jaye.

**Main Goal:** Agar 1 Router ya 1 Link Down ho jaye to bhi **User ko Pata bhi na chale.**

---

## 🗺️ Topology Breakdown
VPC13, VPC14, VPC15, VPC16, VPC19, SRV
        |
   SW9 - SW10 - SW11 - SW12  (LACP Trunks)
        |
   R1 - R2 - R3 - R4  (HSRP + DHCP)
        |
   ISP-5 - ISP-6 - ISP-7 - ISP-8 (195.1.1.0/24)

### 1. LAN Side - Switches (LACP)
| Switch | Connected PCs | Uplink |
| :--- | :--- | :--- |
| SW9 | VPC13, VPC14 | LACP to SW10 |
| SW10 | VPC15, VPC16 | LACP to SW9 / SW11 |
| SW11 | SRV, SRV | LACP to SW10 / SW12 |
| SW12 | VPC19, VPC | LACP to SW11 |

- **LACP (802.3ad):** 2 Physical Links ko mila ke **1 Logical EtherChannel** banaya.
- Faida: **Bandwidth Double + Ek Link Toote to Dusra Chalta Rahega.**

### 2. Gateway Side - Routers (HSRP + DHCP)
Har Router **DHCP Server** bhi hai aur **HSRP Gateway** bhi.

#### VIPs - Virtual IPs (Yehi PCs ka Gateway Hai)
| VLAN / Network | VIP (Gateway) | Subnet |
| :--- | :--- | :--- |
| NET-10 | `10.1.1.100` | 10.1.1.0/24 |
| NET-20 | `20.1.1.100` | 20.1.1.0/24 |
| NET-30 | `30.1.1.100` | 30.1.1.0/24 |
| NET-40 | `40.1.1.100` | 40.1.1.0/24 |

#### Load Balancing - Kaun Kis VLAN ka Boss Hai?
| Router | Physical IP | NET-10 | NET-20 | NET-30 | NET-40 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| R1 | 10.1.1.1 / 20.1.1.1 / 30.1.1.1 / 40.1.1.1 | **AVG** | AVF | AVF | SVG |
| R2 | 10.1.1.2 / 20.1.1.2 / 30.1.1.2 / 40.1.1.2 | AVF | **AVG** | SVG | AVF |
| R3 | 10.1.1.3 / 20.1.1.3 / 30.1.1.3 / 40.1.1.3 | AVF | SVG | **AVG** | AVF |
| R4 | 10.1.1.4 / 20.1.1.4 / 30.1.1.4 / 40.1.1.4 | AVF | AVF | SVG | **AVG** |

> **AVG = Active Virtual Gateway** - Is VLAN ka Asal Gateway
> **AVF = Active Virtual Forwarder** - Backup, Data Forward karega
> **SVG = Secondary Virtual Gateway** - Second Backup

**Samajhne wali Baat:** Har Router **1 VLAN ka Boss** hai, **3 VLAN ka Helper**. Agar R1 down ho jaye to NET-10 ka Kaam **R2/R3** utha lenge.

### 3. WAN Side - ISPs
| Router | ISP Link | ISP IP |
| :--- | :--- | :--- |
| R1 | e0/1 -> ISP-5 | 195.1.1.1 -> 195.1.1.2 |
| R2 | e0/1 -> ISP-6 | 195.1.1.1 -> 195.1.1.2 |
| R3 | e0/1 -> ISP-7 | 195.1.1.1 -> 195.1.1.2 |
| R4 | e0/1 -> ISP-8 | 195.1.1.1 -> 195.1.1.2 |

Har Router ka **Apna Alag ISP** hai. Ek ISP down to baaki 3 se Traffic nikal jayega.

---

## 📁 Lab Files Structure

---

## ⚙️ How To Run This Lab

1. `HSRP-LACP-Lab.unl` download karo
2. EVE-NG me **Import** karo
3. `configs/` se har device ki config **Load** karo
4. Sab ko **Start** karo, 2 min wait karo
5. VPC pe **DHCP** se IP lo

---

## ✅ Verification Commands

**1. HSRP Check - Kaun AVG hai?**
```bash
# Har Router pe
show standby brief
show standby vlan 10
show standby vlan 20
show standby vlan 30
show standby vlan 40
show ip dhcp binding
show ip dhcp pool
# VPC pe
ip dhcp
# R1 ko Shutdown karo
R1(config)# interface e0/0
R1(config-if)# shutdown

# Phir VPC se Ping karo, Ping Rukna Nahi Chahiye
ping 195.1.1.2

# Phir Check karo
show standby brief
# Ab NET-10 ka AVG R2 ban jana chahiye

## 👨‍💻 Author

**Sohaib Shaheen** - Network Engineer | CCNP Enterprise<br>
GitHub: github.com/SohaibShaheen-NetworkEngineer<br>
Lab: EVE-NG<br>

> ⭐ Agar ye Lab pasand aaye to Repo ko Star zaroor dena!
