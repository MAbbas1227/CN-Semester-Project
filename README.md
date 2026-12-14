# Computer Networks Semester Project

## Full Network Integration Using OSPF, DHCP, DNS, NAT and Access Control

**Institution:** FAST National University – Peshawar Campus  
**Course:** Computer Networks Lab  
**Course Instructor:** Yasir Qayyum

### Team Members

| Member | Roll Number | Primary Responsibility |
|---|---|---|
| M. Abbas | 23P-90046 | Network Design, IP Addressing, OSPF and Static Routing |
| Alam Zeb | 22P-9266 | DHCP, DHCP Relay and DNS |
| Saif ur Rehman | 23P-0635 | NAT, ACL, Testing and Documentation |

---

# 1. Project Overview

This project implements an integrated enterprise network using Cisco Packet Tracer.

The simulated organization has multiple departmental LANs connected through routers. The network provides:

- Automatic IP address allocation through DHCP.
- DHCP Relay for remote departmental networks.
- Domain name resolution through DNS.
- Dynamic routing using OSPF.
- Static routing wherever required.
- External network access through NAT/PAT.
- Network traffic restrictions through Access Control Lists (ACL).

## 1.1 Project Objectives

1. Design a multi-router enterprise network.
2. Establish communication between multiple LANs.
3. Implement dynamic routing using OSPF.
4. Provide automatic IP configuration through DHCP.
5. Configure DHCP Relay for remote networks.
6. Implement DNS hostname resolution.
7. Configure NAT/PAT for external connectivity.
8. Implement ACL rules for network security.
9. Verify and document all network services.

## 1.2 Technologies and Tools

| Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network design and simulation |
| OSPF | Dynamic routing |
| DHCP | Automatic IP assignment |
| DHCP Relay | Forwarding DHCP requests |
| DNS | Hostname resolution |
| Static Routing | Fixed network paths |
| NAT/PAT | Private-to-public address translation |
| ACL | Traffic filtering |
| Git | Version control |
| GitHub | Team collaboration |

---

# 2. Proposed Network Architecture

## 2.1 Network Devices

The initial design will contain:

| Device | Quantity | Responsibility |
|---|---:|---|
| Cisco Routers | 3 | Interconnecting networks |
| Switches | 3 or 4 | Connecting LAN devices |
| Central Server | 1 | DHCP and DNS |
| Department PCs | 6 or more | Client devices |
| External Server | 1 | Simulated external service |
| Cloud/External Network | 1 | External network representation |

Final quantities may be adjusted according to Packet Tracer device availability.

## 2.2 Router Responsibilities

**R1 – Core Router**
- Connect the first departmental LAN.
- Connect the central server LAN.
- Establish routing with R2 and R3.
- Participate in OSPF Area 0.

**R2 – Department Router**
- Connect the second departmental LAN.
- Establish routing with R1 and R3.
- Forward remote DHCP requests.
- Participate in OSPF Area 0.

**R3 – Edge Router**
- Connect the third departmental LAN.
- Connect the external network.
- Perform NAT/PAT.
- Participate in OSPF Area 0.
- Provide external/default routing for internal networks.

## 2.3 Logical Topology

The proposed design uses three interconnected routers.

- R1 connects to R2.
- R2 connects to R3.
- R3 connects to R1.
- Each router connects to its departmental LAN.
- The central DHCP/DNS server connects to the R1-side server LAN.
- The external network connects to R3.

The three routers form an internal OSPF Area 0 network.

**Important:** The final physical topology, device models and interface assignments must be documented after construction in Packet Tracer.

---

# 3. IP Addressing Plan

The following is the initial proposed addressing plan. The team must use this common plan unless a documented technical reason requires a change.

| Network | Network Address | Subnet Mask | Gateway |
|---|---|---|---|
| Department 1 | 192.168.10.0/24 | 255.255.255.0 | 192.168.10.1 |
| Department 2 | 192.168.20.0/24 | 255.255.255.0 | 192.168.20.1 |
| Department 3 | 192.168.30.0/24 | 255.255.255.0 | 192.168.30.1 |
| Server LAN | 192.168.40.0/24 | 255.255.255.0 | 192.168.40.1 |
| R1–R2 | 10.0.12.0/30 | 255.255.255.252 | N/A |
| R1–R3 | 10.0.13.0/30 | 255.255.255.252 | N/A |
| R2–R3 | 10.0.23.0/30 | 255.255.255.252 | N/A |
| External Network | 203.0.113.0/24 | 255.255.255.0 | 203.0.113.2 |

### Router-to-Router IP Assignments

| Link | First Router | Second Router |
|---|---|---|
| R1–R2 | R1 (`Serial0/0/0`, DCE): 10.0.12.1 | R2 (`Serial0/0/0`, DTE): 10.0.12.2 |
| R1–R3 | R1 (`Serial0/0/1`, DCE): 10.0.13.1 | R3 (`Serial0/0/0`, DTE): 10.0.13.2 |
| R2–R3 | R2 (`Serial0/0/1`, DCE): 10.0.23.1 | R3 (`Serial0/0/1`, DTE): 10.0.23.2 |

### Central Server (`Server0`)

| Setting | Value |
|---|---|
| IP Address | 192.168.40.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.40.1 |
| DNS Address | 192.168.40.10 |
| Services | DHCP and DNS |

### External Server (`Server1`)

| Setting | Value |
|---|---|
| IP Address | 203.0.113.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 203.0.113.2 |
| Connected Interface | R3 (`Router2`) `GigabitEthernet0/0` (Crossover) |

### Finalized Physical Hardware & Interface Assignments (`Packet-Tracer/Enterprise-Network.pkt`)

Each Cisco 2911 router (`Router0` = R1, `Router1` = R2, `Router2` = R3) has one **`HWIC-2T`** dual-serial module installed in Slot `0/0` (`Serial0/0/0` and `Serial0/0/1`), freeing the built-in GigabitEthernet ports for LAN and external connections:

| Device (PT Name) | Interface | Connected To | Cable / Role | Target IP / Subnet |
|---|---|---|---|---|
| **R1** (`Router0`) | `GigabitEthernet0/2` | `Switch0` `Fa2/1` (Dept 1) | Straight-Through | `192.168.10.1/24` |
| **R1** (`Router0`) | `GigabitEthernet0/1` | `Switch1` `Fa2/1` (Server LAN) | Straight-Through | `192.168.40.1/24` |
| **R1** (`Router0`) | `Serial0/0/0` | R2 `Serial0/0/0` | Serial **DCE** (`clock rate 64000`) | `10.0.12.1/30` |
| **R1** (`Router0`) | `Serial0/0/1` | R3 `Serial0/0/0` | Serial **DCE** (`clock rate 64000`) | `10.0.13.1/30` |
| **R2** (`Router1`) | `GigabitEthernet0/2` | `Switch2` `Fa2/1` (Dept 2) | Straight-Through | `192.168.20.1/24` |
| **R2** (`Router1`) | `Serial0/0/0` | R1 `Serial0/0/0` | Serial DTE | `10.0.12.2/30` |
| **R2** (`Router1`) | `Serial0/0/1` | R3 `Serial0/0/1` | Serial **DCE** (`clock rate 64000`) | `10.0.23.1/30` |
| **R3** (`Router2`) | `GigabitEthernet0/2` | `Switch3` `Fa2/1` (Dept 3) | Straight-Through | `192.168.30.1/24` |
| **R3** (`Router2`) | `GigabitEthernet0/0` | `Server1` `Fa0` (External) | Copper Crossover | `203.0.113.2/24` |
| **R3** (`Router2`) | `Serial0/0/0` | R1 `Serial0/0/1` | Serial DTE | `10.0.13.2/30` |
| **R3** (`Router2`) | `Serial0/0/1` | R2 `Serial0/0/1` | Serial DTE | `10.0.23.2/30` |

*Original baseline preserved at `Packet-Tracer/Backup/topology-original.pkt`.*

---

# 4. GitHub Repository Structure

All project members must follow this directory structure.

```text
CN-Semester-Project/
│
├── README.md
│
├── Packet-Tracer/
│   ├── Enterprise-Network.pkt
│   ├── Backup/
│   └── README.md
│
├── Configurations/
│   ├── Abbas/
│   │   ├── R1.txt
│   │   ├── R2.txt
│   │   ├── R3.txt
│   │   └── OSPF.txt
│   │
│   ├── Alam/
│   │   ├── DHCP.txt
│   │   ├── DHCP-Relay.txt
│   │   └── DNS.txt
│   │
│   ├── Saif/
│   │   ├── NAT.txt
│   │   ├── ACL.txt
│   │   └── Static-Routes.txt
│   │
│   └── README.md
│
├── Documentation/
│   ├── IP-Addressing.md
│   ├── Network-Topology.md
│   ├── Implementation-Guide.md
│   ├── Testing-Results.md
│   ├── Project-Report.docx
│   └── References.md
│
├── Screenshots/
│   ├── Topology/
│   ├── IP-Configuration/
│   ├── OSPF/
│   ├── DHCP/
│   ├── DHCP-Relay/
│   ├── DNS/
│   ├── NAT/
│   ├── ACL/
│   └── Final-Testing/
│
└── Presentation/
    └── CN-Project-Presentation.pptx
```

**Folder ownership:**

- Abbas maintains `Configurations/Abbas/`.
- Alam maintains `Configurations/Alam/`.
- Saif maintains `Configurations/Saif/`.
- All members contribute to `Documentation/` and `Screenshots/` according to their responsibilities.
- Abbas maintains the master Packet Tracer file.

---

# 5. Detailed Division of Responsibilities

## MEMBER 1 – M. ABBAS (23P-90046)

### Role: Network Design and Routing Lead

**Primary responsibility:** Build the network foundation and establish routing between all internal networks.

### Task A: Network Design

1. Select appropriate router models.
2. Select switches and end devices.
3. Place all devices in Cisco Packet Tracer.
4. Connect routers and switches.
5. Connect departmental PCs.
6. Connect the central server.
7. Connect the external network.
8. Label devices and interfaces.
9. Save the initial Packet Tracer topology.

**Deliverables:**
- Initial topology.
- Topology screenshot.
- Device and interface list.
- Initial `.pkt` file.

### Task B: IP Addressing

1. Assign IP addresses to router interfaces.
2. Configure subnet masks.
3. Assign LAN gateway addresses.
4. Configure the central server's static IP.
5. Document router-to-router addressing.
6. Verify directly connected networks.
7. Save the addressing table.

**Deliverables:**
- IP addressing table.
- Router interface configuration files.
- Connectivity screenshots.

### Task C: OSPF Configuration

1. Enable OSPF on R1.
2. Enable OSPF on R2.
3. Enable OSPF on R3.
4. Use OSPF Process ID 1.
5. Configure Area 0.
6. Advertise internal LAN networks.
7. Advertise router-to-router networks.
8. Verify OSPF neighbor relationships.
9. Verify dynamically learned routes.
10. Test communication between departmental LANs.

**Important commands:**

```cisco
router ospf 1
network NETWORK_ADDRESS WILDCARD_MASK area 0
```

Verification:

```cisco
show ip ospf neighbor
show ip route
show ip protocols
```

### Task D: Static Routing

1. Identify networks that require fixed routes.
2. Configure the necessary static/default routes.
3. Ensure internal networks have a route towards the external network.
4. Coordinate default-route advertisement with Saif.
5. Verify the routing table.

Do not add unnecessary static routes where OSPF already provides the required path.

### Task E: Integration Support

1. Provide Alam with the central server IP and gateway.
2. Provide the remote router interface addresses for DHCP Relay.
3. Provide Saif with the R3 inside/outside interface mapping.
4. Provide the final network addressing plan.
5. Integrate service configurations into the master `.pkt` file.
6. Perform final routing verification.

### Your files

```text
Configurations/Abbas/
    R1.txt
    R2.txt
    R3.txt
    OSPF.txt
```

---

## MEMBER 2 – ALAM ZEB (22P-9266)

### Role: DHCP and DNS Services Lead

**Primary responsibility:** Configure centralized network services and make them available across all departmental LANs.

### Task A: Central Server Configuration

1. Open the central server in Packet Tracer.
2. Configure its static IP address.
3. Configure its subnet mask.
4. Configure its default gateway.
5. Configure its DNS address.
6. Verify connectivity to the server gateway.

Server details:

```text
IP Address: 192.168.40.10
Subnet Mask: 255.255.255.0
Gateway: 192.168.40.1
DNS: 192.168.40.10
```

### Task B: DHCP Configuration

1. Open the server's Services tab.
2. Select DHCP.
3. Enable DHCP service.
4. Create a DHCP pool for Department 1.
5. Create a DHCP pool for Department 2.
6. Create a DHCP pool for Department 3.
7. Configure the correct default gateway for each pool.
8. Configure DNS server address.
9. Configure start IP addresses.
10. Configure subnet masks.
11. Test automatic address assignment.

Proposed DHCP pools:

| Pool | Network | Gateway | DNS |
|---|---|---|---|
| DEPT1 | 192.168.10.0/24 | 192.168.10.1 | 192.168.40.10 |
| DEPT2 | 192.168.20.0/24 | 192.168.20.1 | 192.168.40.10 |
| DEPT3 | 192.168.30.0/24 | 192.168.30.1 | 192.168.40.10 |

Reserve gateway and infrastructure addresses. Avoid assigning them to DHCP clients.

### Task C: DHCP Relay

1. Identify departmental networks that are remote from the central server.
2. Configure `ip helper-address` on the appropriate router LAN interfaces.
3. Use the central DHCP server address.
4. Ensure routing exists between the routers and server.
5. Configure client PCs to obtain addresses automatically.
6. Verify that each department receives the correct subnet and gateway.

Example:

```cisco
interface gigabitEthernet 0/0
ip helper-address 192.168.40.10
```

The actual interface will be determined from Abbas's final topology.

### Task D: DNS Configuration

1. Open the server's DNS service.
2. Enable DNS.
3. Create an A record.
4. Configure the hostname.
5. Map the hostname to the internal web server IP.
6. Configure clients to use the central DNS server.
7. Test hostname resolution.

Example:

```text
Name: www.company.local
Type: A
Address: Internal Web Server IP
```

The internal web server can be the central server itself if its HTTP service is enabled.

### Task E: Verification

Test:

```text
ipconfig /all
ping 192.168.40.10
ping www.company.local
```

Verify that:
- Each departmental PC receives the correct address.
- Default gateways are correct.
- DNS server information is correct.
- Hostnames resolve successfully.

### Your files

```text
Configurations/Alam/
    DHCP.txt
    DHCP-Relay.txt
    DNS.txt
```

---

## MEMBER 3 – SAIF UR REHMAN (23P-0635)

### Role: Network Security and External Connectivity Lead

**Primary responsibility:** Configure NAT/PAT and ACL rules, and verify external access and network security.

### Task A: External Network Configuration

1. Connect R3 to the external network.
2. Configure the outside interface IP address.
3. Configure the external gateway.
4. Connect the external server.
5. Configure its IP address and gateway.
6. Verify basic external connectivity from R3.

Use the final interface and external addressing information provided by Abbas.

### Task B: NAT/PAT Configuration

1. Identify internal networks.
2. Identify R3 inside interfaces.
3. Identify R3 outside interface.
4. Configure `ip nat inside` on internal-facing interfaces.
5. Configure `ip nat outside` on the external-facing interface.
6. Create a NAT access list permitting internal private networks.
7. Configure PAT using interface overload.
8. Generate traffic from internal PCs to the external server.
9. Verify NAT translations.

Example:

```cisco
access-list 1 permit 192.168.0.0 0.0.255.255

interface gigabitEthernet 0/0
ip nat inside
exit

interface gigabitEthernet 0/1
ip nat inside
exit

interface gigabitEthernet 0/2
ip nat outside
exit

ip nat inside source list 1 interface gigabitEthernet 0/2 overload
```

These are example commands only. In the finalized topology (`Enterprise-Network.pkt`), R3's actual NAT interface mapping is: `GigabitEthernet0/2`, `Serial0/0/0`, and `Serial0/0/1` as `ip nat inside`, and `GigabitEthernet0/0` (`203.0.113.2/24`) as `ip nat outside`.

### Task C: External Routing

1. Coordinate with Abbas on the internal default route.
2. Configure or verify the external default route on R3.
3. Ensure internal routers can forward external traffic towards R3.
4. Ensure the external server has a valid return gateway.
5. Test connectivity from multiple departmental PCs.

### Task D: ACL Configuration

1. Define the security requirements.
2. Select which department-to-department traffic should be restricted.
3. Permit required traffic.
4. Create extended ACL rules.
5. Apply ACLs to suitable router interfaces.
6. Verify denied communication.
7. Verify permitted communication.
8. Ensure required DHCP and DNS services are not unintentionally blocked.

Example security policy:

- Department 3 must not initiate traffic towards Department 1.
- Department 3 may communicate with Department 2.
- All departments may access the permitted DNS service.
- Required external access must remain functional.

Example:

```cisco
access-list 110 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255

access-list 110 permit ip any any
```

Apply this ACL in the appropriate direction after coordinating with Abbas.

### Task E: Verification

Use:

```cisco
show ip nat translations
show ip nat statistics
show access-lists
```

Test permitted and denied traffic from PCs.

### Task F: Testing Documentation

1. Capture NAT configuration.
2. Capture NAT translation table.
3. Capture ACL configuration.
4. Capture successful external connectivity.
5. Capture blocked traffic.
6. Record test results.

### Your files

```text
Configurations/Saif/
    NAT.txt
    ACL.txt
    Static-Routes.txt
```

---

# 6. Task Dependencies and Integration Order

This section is mandatory for all members.

No member should independently change shared IP addressing or router interfaces.

| Task | Prerequisite | Owner |
|---|---|---|
| Topology | None | Abbas |
| IP addressing | Topology | Abbas |
| Router interfaces | IP addressing | Abbas |
| OSPF | Router interfaces | Abbas |
| Central DHCP server | Server IP and gateway | Alam |
| DHCP Relay | Server reachability and router interfaces | Abbas + Alam |
| DHCP testing | DHCP pools and relay | Alam |
| DNS | Server connectivity | Alam |
| NAT | Internal routing and external link | Abbas + Saif |
| Default route | External routing design | Abbas + Saif |
| ACL | Final network and security policy | Saif |
| Integration | Individual configurations | All |
| Final testing | Complete implementation | All |

## Integration Milestones

**Milestone 1 – Network Foundation**

Abbas must provide:
- Initial topology.
- IP addressing plan.
- Configured router interfaces.
- Working OSPF.
- Basic internal routing.

**Milestone 2 – Network Services**

Alam must provide:
- Configured central server.
- DHCP pools.
- DHCP Relay.
- DNS records.
- Successful DHCP and DNS tests.

**Milestone 3 – Security and External Access**

Saif must provide:
- Working external network.
- NAT/PAT configuration.
- Default route coordination.
- ACL rules.
- Successful security tests.

**Milestone 4 – Complete Integration**

All members must verify:
- Department-to-department connectivity.
- DHCP assignment.
- DNS resolution.
- External connectivity.
- NAT translations.
- ACL restrictions.

---

# 7. GitHub Collaboration Rules

Repository:

https://github.com/MAbbas1227/CN-Semester-Project

### Rule 1: Each Member Owns Their Assigned Files

- Abbas manages `Configurations/Abbas/`.
- Alam manages `Configurations/Alam/`.
- Saif manages `Configurations/Saif/`.

### Rule 2: Pull Before Starting

```bash
git pull origin main
```

### Rule 3: Add Changes

```bash
git add .
```

### Rule 4: Commit With Descriptive Messages

Examples:

```bash
git commit -m "Add initial network topology"
```

```bash
git commit -m "Configure OSPF routing"
```

```bash
git commit -m "Implement DHCP and DNS services"
```

```bash
git commit -m "Configure NAT and ACL"
```

### Rule 5: Push Changes

```bash
git push origin main
```

### Rule 6: Packet Tracer File Ownership

The master file is:

`Packet-Tracer/Enterprise-Network.pkt`

- Abbas maintains the master file.
- Only one member edits the master file at a time.
- Other members must not upload competing versions over the master.
- Before editing, obtain the latest version.
- After integration, upload the updated master file.
- Maintain a backup before major changes.

Git cannot merge simultaneous edits to Packet Tracer binary files.

---

# 8. Testing and Verification Plan

Every project feature must be demonstrated.

| Feature | Verification | Expected Result |
|---|---|---|
| IP addressing | `show ip interface brief` | Interfaces correctly addressed and up |
| OSPF | `show ip ospf neighbor` | Expected neighbor relationships formed |
| Routing | `show ip route` | Required internal routes present |
| DHCP | `ipconfig /all` | PCs receive correct addresses |
| DHCP Relay | Check remote DHCP client | Remote clients obtain addresses |
| DNS | `ping www.company.local` | Hostname resolves to the configured IP |
| NAT | `show ip nat translations` | Translations appear after traffic |
| ACL | `show access-lists` | Expected permit/deny counters |
| Connectivity | `ping` | Permitted destinations reachable |

### Required Demonstration Scenarios

1. Department 1 PC communicates with Department 2 PC.
2. Department 2 PC communicates with Department 3 PC.
3. Department 1 PC receives DHCP configuration.
4. Department 2 PC receives DHCP through Relay.
5. Department 3 PC receives DHCP through Relay.
6. PC resolves `www.company.local`.
7. Internal PC accesses the external server through NAT.
8. Restricted Department 3 traffic to Department 1 is denied.
9. Permitted traffic remains functional.

---

# 9. Screenshots and Evidence Requirements

Each member must save evidence in the corresponding directory.

### Abbas

- Complete network topology.
- Router interface configurations.
- `show ip interface brief`.
- `show ip ospf neighbor`.
- `show ip route`.
- Successful interdepartmental ping.

### Alam

- Central server IP configuration.
- DHCP service and pools.
- DHCP Relay configuration.
- Client automatic IP configuration.
- DNS A record.
- Successful DNS resolution.

### Saif

- External network configuration.
- NAT inside/outside configuration.
- NAT translation table.
- ACL rules.
- Successful external connectivity.
- Denied traffic demonstration.

All screenshots must be genuine captures from the actual Packet Tracer implementation.

---

# 10. Final Project Deliverables

The team must submit:

1. Complete Packet Tracer simulation file.
2. Final network topology diagram.
3. Complete IP addressing table.
4. Router configurations.
5. DHCP and DHCP Relay configurations.
6. DNS configuration.
7. NAT/PAT configuration.
8. ACL configuration.
9. Testing results and screenshots.
10. Complete project report.
11. Final presentation slides.

---

# 11. Final Project Completion Checklist

### Network Design – Abbas
- [ ] Topology created.
- [ ] Router interfaces configured.
- [ ] IP addressing completed.
- [ ] OSPF configured.
- [ ] Static/default routing configured where required.
- [ ] Routing verified.
- [ ] Master Packet Tracer file saved.

### DHCP and DNS – Alam
- [ ] Central server configured.
- [ ] DHCP pools created.
- [ ] DHCP Relay configured.
- [ ] Automatic IP assignment tested.
- [ ] DNS records created.
- [ ] Hostname resolution tested.

### NAT and ACL – Saif
- [ ] External network configured.
- [ ] NAT/PAT configured.
- [ ] NAT translations verified.
- [ ] ACL policies defined.
- [ ] ACL rules applied.
- [ ] Permitted and denied traffic tested.

### Final Integration – All Members
- [ ] All services integrated.
- [ ] All departmental networks tested.
- [ ] External connectivity verified.
- [ ] Security policies verified.
- [ ] Screenshots collected.
- [ ] Report completed.
- [ ] Presentation completed.
- [ ] Final Packet Tracer file verified.

---

# 12. Team Communication and Working Policy

1. Every member must understand their assigned networking concepts.
2. All members must communicate interface, IP and configuration changes.
3. No one should independently change the agreed IP addressing plan.
4. Configuration files must be updated after implementation.
5. Each completed task must have corresponding testing evidence.
6. Integration problems must be communicated immediately.
7. All members must participate in the final demonstration.
8. The final implementation must match the submitted project proposal.

**Project Success Criteria:** The enterprise network must successfully demonstrate OSPF, DHCP, DHCP Relay, DNS, static routing where required, NAT/PAT and ACL in one integrated Cisco Packet Tracer simulation.
