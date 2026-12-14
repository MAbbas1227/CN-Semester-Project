# Network Topology Documentation

**Master Simulation File:** [Enterprise-Network.pkt](file:///E:/CN_project/CN-Semester-Project/Packet-Tracer/Enterprise-Network.pkt)  
**Original Baseline Backup:** [topology-original.pkt](file:///E:/CN_project/CN-Semester-Project/Packet-Tracer/Backup/topology-original.pkt)  
**Hardware & Topology Lead:** M. Abbas (23P-90046)

---

## 1. Device Inventory

| Role | Packet Tracer Name | Device Model | IOS / Firmware | Notes |
|---|---|---|---|---|
| Core Router (R1) | `Router0` | Cisco 2911 (`CISCO2911/K9`) | IOS 15.1 | Added `HWIC-2T` in Slot `0/0` |
| Dept 2 Router (R2) | `Router1` | Cisco 2911 (`CISCO2911/K9`) | IOS 15.1 | Added `HWIC-2T` in Slot `0/0` |
| Edge Router (R3) | `Router2` | Cisco 2911 (`CISCO2911/K9`) | IOS 15.1 | Added `HWIC-2T` in Slot `0/0` |
| Dept 1 Switch | `Switch0` | `Switch-PT` | IOS 12.1 | 4x Copper Fa (`Fa0/1–3/1`), 2x Fiber Fa (`Fa4/1–5/1`) |
| Server LAN Switch | `Switch1` | `Switch-PT` | IOS 12.1 | 4x Copper Fa (`Fa0/1–3/1`), 2x Fiber Fa (`Fa4/1–5/1`) |
| Dept 2 Switch | `Switch2` | `Switch-PT` | IOS 12.1 | 4x Copper Fa (`Fa0/1–3/1`), 2x Fiber Fa (`Fa4/1–5/1`) |
| Dept 3 Switch | `Switch3` | `Switch-PT` | IOS 12.1 | 4x Copper Fa (`Fa0/1–3/1`), 2x Fiber Fa (`Fa4/1–5/1`) |
| Dept 1 PCs | `PC0`, `PC1` | PC-PT | — | Connected to `Switch0` |
| Dept 2 PCs | `PC2`, `PC3` | PC-PT | — | Connected to `Switch2` |
| Dept 3 PCs | `PC4`, `PC5` | PC-PT | — | Connected to `Switch3` |
| Central Server | `Server0` | Server-PT | — | Connected to `Switch1` (DHCP & DNS) |
| External Server | `Server1` | Server-PT | — | Connected directly to `Router2` (`Gi0/0`) |

---

## 2. Physical Cabling & Interface Matrix (15 Links)

### 2.1 Triangular OSPF Backbone (Serial WAN via `HWIC-2T`)

| Link | Endpoint A (DCE) | Endpoint B (DTE) | Cable Type | Subnet |
|---|---|---|---|---|
| R1–R2 | `Router0` `Serial0/0/0` | `Router1` `Serial0/0/0` | Serial DCE | `10.0.12.0/30` |
| R1–R3 | `Router0` `Serial0/0/1` | `Router2` `Serial0/0/0` | Serial DCE | `10.0.13.0/30` |
| R2–R3 | `Router1` `Serial0/0/1` | `Router2` `Serial0/0/1` | Serial DCE | `10.0.23.0/30` |

### 2.2 Router-to-LAN & External Connections

| Link | Device A & Port | Device B & Port | Cable Type | Subnet |
|---|---|---|---|---|
| R1–Dept 1 | `Router0` `GigabitEthernet0/2` | `Switch0` `FastEthernet2/1` | Copper Straight-Through | `192.168.10.0/24` |
| R1–Server LAN | `Router0` `GigabitEthernet0/1` | `Switch1` `FastEthernet2/1` | Copper Straight-Through | `192.168.40.0/24` |
| R2–Dept 2 | `Router1` `GigabitEthernet0/2` | `Switch2` `FastEthernet2/1` | Copper Straight-Through | `192.168.20.0/24` |
| R3–Dept 3 | `Router2` `GigabitEthernet0/2` | `Switch3` `FastEthernet2/1` | Copper Straight-Through | `192.168.30.0/24` |
| R3–External | `Router2` `GigabitEthernet0/0` | `Server1` `FastEthernet0` | Copper Crossover | `203.0.113.0/24` |

### 2.3 End-Device Access Links

| Device | Port | Switch | Switch Port | Cable Type |
|---|---|---|---|---|
| `PC0` | `FastEthernet0` | `Switch0` | `FastEthernet0/1` | Copper Straight-Through |
| `PC1` | `FastEthernet0` | `Switch0` | `FastEthernet1/1` | Copper Straight-Through |
| `Server0` | `FastEthernet0` | `Switch1` | `FastEthernet0/1` | Copper Straight-Through |
| `PC2` | `FastEthernet0` | `Switch2` | `FastEthernet0/1` | Copper Straight-Through |
| `PC3` | `FastEthernet0` | `Switch2` | `FastEthernet1/1` | Copper Straight-Through |
| `PC4` | `FastEthernet0` | `Switch3` | `FastEthernet0/1` | Copper Straight-Through |
| `PC5` | `FastEthernet0` | `Switch3` | `FastEthernet1/1` | Copper Straight-Through |

---

## 3. Observations & Topology Notes

- **Switch model note:** `Switch0`–`Switch3` are generic `Switch-PT` switches (4 copper + 2 fiber FastEthernet ports), not Catalyst 2960s. Each switch has `Fa0/1` and `Fa1/1` (or `Fa0/1` on `Switch1`) for end devices and `Fa2/1` standardized as the router uplink.
- **R1–SW1 historical cable preserved:** `Router0` (`R1`) remains cabled to `Switch0` via `GigabitEthernet0/2` <-> `Switch0 FastEthernet2/1` as in the original `topology.pkt`.
- **Legacy config files:** The seven 0-byte files at `Configurations/*.txt` (`ACL.txt`, `DHCP.txt`, `DNS.txt`, `NAT.txt`, `R1.txt`, `R2.txt`, `R3.txt`) from commit `028518f` have zero references in `README.md` or commit history and are preserved untouched pending team decision.
