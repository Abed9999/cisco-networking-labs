# Project 1: Enterprise Multi-Site Network (VLSM, RoAS & SSHv2)

Cisco Packet Tracer enterprise topology simulating HQ (`R1-HQ`) and Branch (`R2-Branch`) sites using Cisco 2911 routers and 2960 switches (`SW1/2`), with configurations persisted via `write memory`.

## Technical Scope & Features
- **Addressing:** VLSM subnetting on `172.16.0.0/16`
- **Switching & Routing:** 802.1Q trunking, Router-on-a-Stick (RoAS) inter-VLAN routing, and static WAN routing
- **Services:** DHCP pools and internal DNS (`intranet.lab.local`)
- **Security & Management:** SSHv2 hardening, local authentication, and `enable secret`

## Files in This Repository
- `Enterprise_Network_VLSM_SSHv2.pkt` — Saved Packet Tracer lab file
- Verification screenshots (topology, VLANs/trunks, routing tables, DHCP/DNS, SSHv2, and connectivity tests)

## Verification Screenshots
| # | File | Purpose |
|---|------|---------|
| 01 | `project1-screenshots/01_topology.png` | Overall enterprise topology |
| 02 | `project1-screenshots/02_vlan_trunking.png` | VLANs & 802.1Q trunk verification |
| 03 | `project1-screenshots/03_roas_subinterfaces.png` | Router-on-a-Stick subinterfaces |
| 04 | `project1-screenshots/04_vlsm_addressing.png` | VLSM subnetting on `172.16.0.0/16` |
| 05 | `project1-screenshots/05_dhcp_pools.png` | DHCP pools & bindings |
| 06 | `project1-screenshots/06_routing_table.png` | Routing table (`show ip route`) |
| 07 | `project1-screenshots/07_dns_lookup.png` | Internal DNS resolution |
| 08 | `project1-screenshots/08_sshv2_config.png` | SSHv2 & security hardening |
| 09 | `project1-screenshots/09_ssh_access_test.png` | Remote SSH login verification |
| 10 | `project1-screenshots/10_connectivity_ping.png` | End-to-end reachability tests |


# Project 2: Enterprise HA Network (Dual-Stack IPv4/IPv6)

A high-availability enterprise networking lab built in **Cisco Packet Tracer** demonstrating Layer 2 redundancy, port security, first-hop gateway redundancy, and dual-stack dynamic routing between Headquarters (HQ) and a remote Branch site.

---

## Network Topology

![Network Topology](./project2-screenshots/01-topology.png)

### Infrastructure & Equipment
- **Routers (Cisco 2911):** `R1-HQ-A` (Router-ID `1.1.1.1`), `R2-HQ-B` (Router-ID `2.2.2.2`), `R3-Branch` (Router-ID `3.3.3.3`)
- **Switches (Cisco 2960-24TT):** `SW1-Core`, `SW2-Access`
- **End Devices:** `PC1` (VLAN 10 - Users), `PC2` (VLAN 20 - Servers), `PC-Branch`

---

## Key Technologies & Configurations

- **LACP EtherChannel (`Po1`):** Bundled `Fa0/1` and `Fa0/2` into a Layer 2 Port-Channel (`Po1(SU)`) symmetrically across `SW1-Core` and `SW2-Access` for increased bandwidth and link redundancy.
- **VLAN Segmentation:** Separated access traffic into **VLAN 10 (`Users` on `Fa0/10`)** and **VLAN 20 (`Servers` on `Fa0/20`)**.
- **Port Security:** Enabled on `SW2-Access` (`Fa0/10`) in **`Restrict`** violation mode with **Sticky MAC** learning (`Max: 1`, `Secure-up`, `0 violations`).
- **HSRPv2 (First-Hop Redundancy):** Configured on HQ routers for Groups `10` and `20`. `R1-HQ-A` operates as **Active** (Priority `110`, Preempt enabled) with Virtual IPs `10.10.10.1` and `10.10.20.1`; `R2-HQ-B` operates as **Standby** (`10.10.10.3` / `10.10.20.3`).
- **Dual-Stack OSPF Routing (Area 0):**
  - **OSPFv2 (IPv4):** Full adjacencies established across dual WAN links between `R3-Branch`, `R1-HQ-A`, and `R2-HQ-B`.
  - **OSPFv3 (IPv6):** Full adjacencies established over `Gig0/1` and `Gig0/2` enabling dynamic learning of the Branch prefix `2001:DB8:ACAD:30::/64`.

---

## Verification & Screenshots

### 1. LACP EtherChannel Summary (`SW1-Core`)
Verified `Po1(SU)` using `LACP` with both physical links bundled (`Fa0/1(P)`, `Fa0/2(P)`).
![EtherChannel Summary](./project2-screenshots/02-etherchannel-summary.png)

### 2. VLANs & Port Security (`SW2-Access`)
Verified active VLAN assignments (`VLAN 10` & `VLAN 20`) and `Port Security` status (`Secure-up`, `Restrict`, Sticky MAC learned).
![VLAN and Port Security](./project2-screenshots/03-vlan-and-port-security.png)

### 3. HSRPv2 Active/Standby Status (`R1-HQ-A`)
Verified `Active` state with Priority `110` and Preemption (`P`) for both VLAN 10 and VLAN 20 gateways.
![HSRP Active Standby](./project2-screenshots/04-hsrp-active-standby.png)

### 4. OSPFv2 Neighbors (`R3-Branch`)
Verified `FULL/BDR` adjacencies with both `1.1.1.1` (`172.16.13.1`) and `2.2.2.2` (`172.16.23.1`).
![OSPFv2 Neighbors](./project2-screenshots/05-ospfv2-neighbors.png)

### 5. OSPFv3 Neighbors (`R3-Branch`)
Verified `FULL/BDR` IPv6 adjacencies with `1.1.1.1` and `2.2.2.2` over `GigabitEthernet0/1` and `GigabitEthernet0/2`.
![OSPFv3 Neighbors](./project2-screenshots/06-ospfv3-neighbors.png)

### 6. OSPFv3 Routing Table (`R1-HQ-A`)
Confirmed dynamic learning of Branch subnet `2001:DB8:ACAD:30::/64` and backup WAN link `2001:DB8:ACAD:23::/64` via OSPFv3.
![OSPFv3 Routes](./project2-screenshots/07-ospfv3-routes.png)

### 7. End-to-End Dual-Stack Connectivity (`PC1` → `PC-Branch`)
Confirmed full IPv4 and IPv6 reachability with **0% packet loss**:
- **IPv4:** `ping 10.20.10.10` (4/4 received, `0% loss`)
- **IPv6:** `ping 2001:DB8:ACAD:30::10` (4/4 received, `0% loss`)
![Dual-Stack Ping](./project2-screenshots/08-dual-stack-ping.png)

---

## Project Files
- `project2-enterprise-ha-dual-stack.pkt` — Full Cisco Packet Tracer topology file (all configurations saved to NVRAM).
- `project2-screenshots/` — Organized verification screenshots (`01` through `08`).
