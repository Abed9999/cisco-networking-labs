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
