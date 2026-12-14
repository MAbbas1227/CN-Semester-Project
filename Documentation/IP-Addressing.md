# IP Addressing & Subnetting Plan

**Project:** Full Network Integration Using OSPF, DHCP, DNS, NAT and Access Control  
**IP Addressing Lead:** M. Abbas (23P-90046)  
**Topology Reference:** [Network-Topology.md](file:///E:/CN_project/CN-Semester-Project/Documentation/Network-Topology.md)

---

## 1. Subnet Allocation Summary

| Network | Subnet / CIDR | Subnet Mask | Wildcard Mask | Usable Host Range | Broadcast | Gateway |
|---|---|---|---|---|---|---|
| Department 1 LAN | `192.168.10.0/24` | `255.255.255.0` | `0.0.0.255` | `192.168.10.1 – 192.168.10.254` | `192.168.10.255` | `192.168.10.1` (R1) |
| Department 2 LAN | `192.168.20.0/24` | `255.255.255.0` | `0.0.0.255` | `192.168.20.1 – 192.168.20.254` | `192.168.20.255` | `192.168.20.1` (R2) |
| Department 3 LAN | `192.168.30.0/24` | `255.255.255.0` | `0.0.0.255` | `192.168.30.1 – 192.168.30.254` | `192.168.30.255` | `192.168.30.1` (R3) |
| Central Server LAN | `192.168.40.0/24` | `255.255.255.0` | `0.0.0.255` | `192.168.40.1 – 192.168.40.254` | `192.168.40.255` | `192.168.40.1` (R1) |
| R1–R2 WAN Link | `10.0.12.0/30` | `255.255.255.252` | `0.0.0.3` | `10.0.12.1 – 10.0.12.2` | `10.0.12.3` | Point-to-Point |
| R1–R3 WAN Link | `10.0.13.0/30` | `255.255.255.252` | `0.0.0.3` | `10.0.13.1 – 10.0.13.2` | `10.0.13.3` | Point-to-Point |
| R2–R3 WAN Link | `10.0.23.0/30` | `255.255.255.252` | `0.0.0.3` | `10.0.23.1 – 10.0.23.2` | `10.0.23.3` | Point-to-Point |
| External Network | `203.0.113.0/24` | `255.255.255.0` | `0.0.0.255` | `203.0.113.1 – 203.0.113.254` | `203.0.113.255` | `203.0.113.2` (R3) |

---

## 2. Router Interface Addressing Table

### R1 (`Router0` — Core Router)

| Interface | Connected To | IPv4 Address | Subnet Mask | Clock Rate / Role | Status Target |
|---|---|---|---|---|---|
| `GigabitEthernet0/2` | `Switch0` `Fa2/1` (Dept 1) | `192.168.10.1` | `255.255.255.0` | LAN Gateway | `up/up` |
| `GigabitEthernet0/1` | `Switch1` `Fa2/1` (Server LAN) | `192.168.40.1` | `255.255.255.0` | LAN Gateway | `up/up` |
| `Serial0/0/0` | R2 `Serial0/0/0` | `10.0.12.1` | `255.255.255.252` | **DCE** (`64000`) | `up/up` |
| `Serial0/0/1` | R3 `Serial0/0/0` | `10.0.13.1` | `255.255.255.252` | **DCE** (`64000`) | `up/up` |
| `GigabitEthernet0/0` | Unconnected | Unassigned | — | Spare | `administratively down` |

### R2 (`Router1` — Department 2 Router)

| Interface | Connected To | IPv4 Address | Subnet Mask | Clock Rate / Role | Status Target |
|---|---|---|---|---|---|
| `GigabitEthernet0/2` | `Switch2` `Fa2/1` (Dept 2) | `192.168.20.1` | `255.255.255.0` | LAN Gateway | `up/up` |
| `Serial0/0/0` | R1 `Serial0/0/0` | `10.0.12.2` | `255.255.255.252` | DTE | `up/up` |
| `Serial0/0/1` | R3 `Serial0/0/1` | `10.0.23.1` | `255.255.255.252` | **DCE** (`64000`) | `up/up` |
| `GigabitEthernet0/0` | Unconnected | Unassigned | — | Spare | `administratively down` |
| `GigabitEthernet0/1` | Unconnected | Unassigned | — | Spare | `administratively down` |

### R3 (`Router2` — Edge Router)

| Interface | Connected To | IPv4 Address | Subnet Mask | Clock Rate / Role | Status Target |
|---|---|---|---|---|---|
| `GigabitEthernet0/2` | `Switch3` `Fa2/1` (Dept 3) | `192.168.30.1` | `255.255.255.0` | LAN Gateway | `up/up` |
| `GigabitEthernet0/0` | `Server1` `Fa0` (External) | `203.0.113.2` | `255.255.255.0` | External Gateway (`ip nat outside`) | `up/up` |
| `Serial0/0/0` | R1 `Serial0/0/1` | `10.0.13.2` | `255.255.255.252` | DTE | `up/up` |
| `Serial0/0/1` | R2 `Serial0/0/1` | `10.0.23.2` | `255.255.255.252` | DTE | `up/up` |
| `GigabitEthernet0/1` | Unconnected | Unassigned | — | Spare | `administratively down` |

---

## 3. Servers & End-Device Addressing Table

| Device | Interface | Addressing Mode | IPv4 Address | Subnet Mask | Default Gateway | DNS Server |
|---|---|---|---|---|---|---|
| `Server0` (Central DHCP/DNS) | `FastEthernet0` | Static | `192.168.40.10` | `255.255.255.0` | `192.168.40.1` | `192.168.40.10` |
| `Server1` (External Server) | `FastEthernet0` | Static | `203.0.113.10` | `255.255.255.0` | `203.0.113.2` | None (`0.0.0.0`) |
| `PC0`, `PC1` (Dept 1) | `FastEthernet0` | DHCP (Phase D) | `192.168.10.10 – .254` | `255.255.255.0` | `192.168.10.1` | `192.168.40.10` |
| `PC2`, `PC3` (Dept 2) | `FastEthernet0` | DHCP via Relay (Phase D) | `192.168.20.10 – .254` | `255.255.255.0` | `192.168.20.1` | `192.168.40.10` |
| `PC4`, `PC5` (Dept 3) | `FastEthernet0` | DHCP via Relay (Phase D) | `192.168.30.10 – .254` | `255.255.255.0` | `192.168.30.1` | `192.168.40.10` |
