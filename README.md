# Cisco Networking Labs

Cisco Packet Tracer enterprise labs covering VLSM subnetting, Inter-VLAN routing, SSHv2 hardening, LACP EtherChannel, Port Security, HSRPv2, and Dual-Stack OSPFv2/v3 routing.

---

## Project 1: Enterprise Multi-Site Network (VLSM, RoAS & SSHv2)

Cisco Packet Tracer enterprise topology simulating HQ (`R1-HQ`) and Branch (`R2-Branch`) sites using Cisco 2911 routers and 2960 switches (`SW1/2`), with configurations persisted via `write memory`.

### Technical Scope & Features
- **Addressing:** VLSM subnetting on `172.16.0.0/16`
- **Switching & Routing:** 802.1Q trunking, Router-on-a-Stick (RoAS) inter-VLAN routing, and static WAN routing
- **Services:** DHCP pools and internal DNS (`intranet.lab.local`)
- **Security & Management:** SSHv2 hardening, local authentication, and `enable secret`

### Files in This Repository
- `project1-enterprise-network-vlsm-sshv2.pkt` — Saved Packet Tracer lab file
- `project1-screenshots/` — Verification screenshots (topology, VLANs/trunks, routing tables, DHCP/DNS, SSHv2, and connectivity tests)

### Verification Screenshots

| # | File | Purpose |
| :--- | :--- | :--- |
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

---

## Project 2: Enterprise HA Network (Dual-Stack IPv4/IPv6)

A high-availability enterprise networking lab built in **Cisco Packet Tracer** demonstrating Layer 2 redundancy, port security, first-hop gateway redundancy, and dual-stack dynamic routing between Headquarters (`R1-HQ-A`, `R2-HQ-B`) and a remote Branch site (`R3-Branch`), using Cisco 2911 routers and 2960-24TT switches (`SW1-Core`, `SW2-Access`).

### Technical Scope & Features
- **LACP EtherChannel (`Po1`):** Bundled `Fa0/1` and `Fa0/2` into a Layer 2 Port-Channel (`Po1(SU)`) symmetrically across `SW1-Core` and `SW2-Access`
- **VLAN Segmentation & Port Security:** Segmented `VLAN 10` (`Users` - `Fa0/10`) and `VLAN 20` (`Servers` - `Fa0/20`) with `Restrict` violation mode and **Sticky MAC** learning (`Max: 1`, `Secure-up`, `0 violations`)
- **HSRPv2 (First-Hop Redundancy):** Configured for Groups `10` and `20`; `R1-HQ-A` as **Active** (Priority `110`, Preempt enabled) with Virtual IPs `10.10.10.1` / `10.10.20.1`, and `R2-HQ-B` as **Standby** (`10.10.10.3` / `10.10.20.3`)
- **Dual-Stack OSPF Routing (Area 0):** Full `OSPFv2` (IPv4) and `OSPFv3` (IPv6) adjacencies over dual WAN links (`Gig0/1` and `Gig0/2`) learning Branch prefix `2001:DB8:ACAD:30::/64`

### Files in This Repository
- `project2-enterprise-ha-dual-stack.pkt` — Saved Packet Tracer lab file (configurations persisted to NVRAM)
- `project2-screenshots/` — Verification screenshots (`01` through `08`)

### Verification Screenshots

| # | File | Purpose |
| :--- | :--- | :--- |
| 01 | `project2-screenshots/01-topology.png` | Overall Enterprise HA topology |
| 02 | `project2-screenshots/02-etherchannel-summary.png` | LACP EtherChannel (`Po1(SU)`) on `SW1-Core` |
| 03 | `project2-screenshots/03-vlan-and-port-security.png` | `VLAN 10/20` & Port Security (`Restrict` / Sticky MAC) on `SW2-Access` |
| 04 | `project2-screenshots/04-hsrp-active-standby.png` | HSRPv2 Groups `10/20` (`Active` / `Preempt`) on `R1-HQ-A` |
| 05 | `project2-screenshots/05-ospfv2-neighbors.png` | OSPFv2 `FULL/BDR` adjacencies on `R3-Branch` |
| 06 | `project2-screenshots/06-ospfv3-neighbors.png` | OSPFv3 `FULL/BDR` IPv6 adjacencies on `R3-Branch` |
| 07 | `project2-screenshots/07-ospfv3-routes.png` | OSPFv3 routing table learning `2001:DB8:ACAD:30::/64` on `R1-HQ-A` |
| 08 | `project2-screenshots/08-dual-stack-ping.png` | End-to-end IPv4 & IPv6 ping tests (`0% packet loss`) |
