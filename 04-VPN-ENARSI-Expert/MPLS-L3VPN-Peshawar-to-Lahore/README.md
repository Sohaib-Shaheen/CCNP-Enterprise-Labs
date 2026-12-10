# MPLS L3VPN - PE-Peshawar to PE-Lahore

Enterprise MPLS L3VPN Lab built in EVE-NG. Customer sites in Peshawar and Lahore communicate over the Service Provider MPLS Backbone.

## Topology

## Devices & IPs
| Device | Role | Loopback |
| --- | --- | --- |
| R1 | CE-Peshawar | 10.10.10.1 |
| R2 | PE-Peshawar | 2.2.2.2 |
| R3 | P Router | 3.3.3.3 |
| R4 | PE-Lahore | 3.3.3.3 |
| R5 | CE-Lahore | 20.20.20.1 |

## Technologies Used
- OSPF in Provider Core (AS 100)
- MP-BGP VPNv4 - AS 100
- MPLS / LDP
- VRF: C-A
- RD / RT: 1:1
- CE-PE BGP - AS 65001

## How to Use
1. Download the `MPLS-L3VPN.unl` file
2. Import into EVE-NG
3. Load configs from the `/configs` folder on each Router
4. Ping from CE-Peshawar to CE-Lahore to Verify

## Verification
