# HSRP over MLS - Full Redundancy Lab

## Topology
- 2x MLS (MLS-1, MLS-2) - Core / Distribution
- 2x Routers (R1, R2) - Edge
- 2x ISP (ISP-PTCL, ISP-NAYTELL)
- 2x Switches (SW1, SW2) - Access
- PCs for testing

## Technologies Used
- HSRP (Hot Standby Router Protocol)
- SVI / Inter-VLAN Routing
- EtherChannel / Port-Channel
- OSPF / Static Routing for ISP Failover
- Full Redundancy - No Single Point of Failure

## How HSRP Works in this Lab
- MLS-1 is Active for VLAN 10, 20
- MLS-2 is Active for VLAN 30, 40 (Load Sharing)
- If one MLS fails, the other takes over automatically
- Virtual IP stays the same, so PC ko pata bhi nahi chalta

## Files
- `*.gns3` - GNS3 Project File
- `configs/` - All Device Running-Configs

## How to Run
1. GNS3 open karo
2. `.gns3` file open karo
3. Sab devices ON karo
4. PC se ping test karo - `ping 8.8.8.8.`
5. Ek MLS band karke failover test karo

## Testing
- `show standby brief.`
- `show ip interface brief.`
- `show etherchannel summary.`
