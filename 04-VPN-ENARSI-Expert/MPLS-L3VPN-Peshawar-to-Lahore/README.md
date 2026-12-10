# 🚀 MPLS L3VPN | PE-Peshawar to PE-Lahore

> **Service Provider MPLS Lab:** 2 Customer Sites, 1 MPLS Backbone - Full End-to-End VPN.
> Built in **EVE-NG** | Verified with Ping + VRF + MPLS Labels | CCNP Enterprise Level

![Topology](MPLS-L3VPN.png)

---

## 📌 Lab Overview

Is Lab me **Peshawar** aur **Lahore** ke 2 Customer Offices ko **Service Provider** ke MPLS Backbone ke upar se **Private VPN** se jora gaya hai.

Customer ko lagta hai wo **Direct Connected** hain, par beech me **Pura Provider Network** chal raha hai. Yehi **MPLS L3VPN** ki Asal Power hai.

**Main Goal:** CE-Peshawar se CE-Lahore tak **Private + Secure + Label-Switched** Communication.

---

## 🗺️ Topology Breakdown

### 1. Customer Side - CE Routers
| Device | Role | Loopback | BGP AS |
| :--- | :--- | :--- | :--- |
| R1 | CE-Peshawar | 10.10.10.1 | 65001 |
| R5 | CE-Lahore | 20.20.20.1 | 65001 |

- CE Routers ko **MPLS ka Kuch Pata Nahi**, wo sirf **Normal BGP** chalate hain.
- Yehi **MPLS ka Faida** hai, Customer ko Complex cheez sikhne ki zaroorat nahi.

### 2. Provider Side - PE & P Routers
| Device | Role | Loopback | Job |
| :--- | :--- | :--- | :--- |
| R2 | PE-Peshawar | 2.2.2.2 | Customer ko VRF me daalta hai, Label lagata hai |
| R3 | P Router | 3.3.3.3 | Sirf Label Switching karta hai, VRF nahi rakhta |
| R4 | PE-Lahore | 4.4.4.4 | Label utarta hai, VRF se Customer ko deta hai |

### 3. Technologies Used
- **OSPF:** Provider Core me Loopbacks ke liye
- **MP-BGP VPNv4:** PE to PE - AS 100 - Customer Routes ko VPN ke andar bhejne ke liye
- **MPLS / LDP:** Label lagane aur hatane ke liye
- **VRF:** `C-A` - Customer A ka Alag Table, taake dusre Customer se Mix na ho
- **RD:** `1:1` - Route ko Unique banane ke liye
- **RT:** `1:1` Import & Export - Kis VRF ko Konsi Route chahiye

---

## 📁 Lab Files Structure

---

## ⚙️ How To Run This Lab

1. `MPLS-L3VPN.unl` file download karo
2. EVE-NG me **Import** karo
3. `configs/` folder se har Router ki config **Load** karo
4. Sab Routers ko **Start** karo aur 2 min wait karo

---

## ✅ Verification Commands

**1. CE se CE Ping - Sab se Important:**
```bash
# R1 pe
ping 20.20.20.1 source 10.10.10.1
ping 20.20.20.1
# R2 pe
show ip vrf
show ip route vrf C-A
show bgp vpnv4 unicast all neighbors
# R2 pe
show bgp vpnv4 unicast vrf C-A

---

**Ek Baat Yaad Rakh:**
Upar jo Photo wali Line hai:
```markdown
![Topology](MPLS-L3VPN.png)
