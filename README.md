# network-services-snmp-monitoring
VLSM subnetting, DHCP/DNS, and VLAN routing built in Cisco Packet Tracer, paired with a real SNMP monitoring pipeline (Net-SNMP + LibreNMS on Docker) delivering a live device health/uptime dashboard. Includes two documented troubleshooting fixes (DHCP-over-VLAN, Docker loopback).

# Network Services + SNMP Monitoring Project

This project demonstrates core network services (VLSM subnetting, DHCP, DNS) built in Cisco Packet Tracer, paired with a real SNMP monitoring pipeline (Net-SNMP agent + LibreNMS in Docker) delivering a live device health/uptime dashboard.

## Why this project
Network Services + SNMP Monitoring is a baseline, expected competency for Network Security Engineer roles. It's often treated as "basic," but it's cheap to build and directly maps to day-one responsibilities: designing address space, standing up core services, and monitoring device health. This project builds it end-to-end and documents two real troubleshooting incidents along the way.

## Architecture

**Phase 1–2 (Packet Tracer — simulated network):**
```
                [ISR4321 Router0]
                       |
                  Gi0/0/0 (trunk)
                       |
                [2960-24TT Switch0]
                 /     |      \
             Fa0/2   Fa0/3   Fa0/4   Fa0/5
              |         \      /        |
            PC0        PC1   PC2     Server0
           (Staff)    (Guest)(Guest) (DHCP+DNS)
```

**Phase 3 (real hardware — SNMP monitoring):**
```
[Kali Linux VM] --snmpd (agent, port 161)-->  [LibreNMS in Docker]
   192.168.31.187                              polling via SNMPv2c
```
Note: Packet Tracer's simulated network and the real VMware lab network are separate — SNMP monitoring targets the real Kali VM host, not the simulated PT topology, since PT devices aren't reachable by real SNMP tools.

## VLSM Subnetting Plan (Phase 1)

Base block: `192.168.100.0/24`

| Segment | Hosts needed | Subnet | Mask | Usable range |
|---|---|---|---|---|
| Staff VLAN (10) | 50 | 192.168.100.0/26 | /26 | .1–.62 |
| Guest VLAN (20) | 20 | 192.168.100.64/27 | /27 | .65–.94 |
| Server VLAN (30) | 10 | 192.168.100.96/28 | /28 | .97–.110 |
| WAN/Router link | 2 | 192.168.100.112/30 | /30 | .113–.114 |

Allocated largest-to-smallest (standard VLSM rule) to avoid fragmenting the address space.

## Phase 2: VLANs, Routing, DHCP, DNS (Packet Tracer)

- 3 VLANs created on Switch0: STAFF (10), GUEST (20), SERVERS (30)
- Router-on-a-stick: Gi0/0/0 sub-interfaces (.10, .20, .30) with 802.1Q encapsulation, one IP per VLAN
- Fa0/1 (switch-to-router link) configured as an 802.1Q trunk carrying all VLANs
- Server0 configured as DHCP server (two pools: STAFF_POOL, GUEST_POOL) and DNS server (A record: `staff.lab.local` → 192.168.100.98)
- PC0 (Staff) and PC1 (Guest) both successfully leased addresses via DHCP and resolved `staff.lab.local` via DNS

## Phase 3: SNMP Monitoring (Real Lab — Kali + Docker)

- Net-SNMP agent (`snmpd`) installed and configured on Kali Linux (192.168.31.187), community string `public`
- LibreNMS deployed via Docker Compose (7 containers: librenms, db, redis, dispatcher, snmptrapd, syslogng, msmtpd)
- Kali VM added as a monitored device via SNMPv2c
- Live dashboard confirms: uptime, CPU (AMD Ryzen 5 5600H, live %), memory, and historical usage graphs

# Screenshot Index

## Phase 1 — VLSM Plan
- [/screenshots/phase1-vlsm-table/01_vlsn_subnetting_plan.md](/screenshots/phase1-vlsm-table/01_vlsn_subnetting_plan.md) : VLSM table: 4 subnets carved from 192.168.100.0/24, sized largest-to-smallest |

## Phase 2 — Packet Tracer (VLANs, Routing, DHCP, DNS)
- [/screenshots/phase2-vlan-trunk-router/02_topology_overview.png](/screenshots/phase2-vlan-trunk-router/02_topology_overview.png) : Full topology: Router0, Switch0, Server0, 3 PCs |
- [/screenshots/phase2-vlan-trunk-router/03_creating_vlan_on_switch.png](/screenshots/phase2-vlan-trunk-router/03_creating_vlan_on_switch.png) : VLAN 10/20/30 created on Switch0 via CLI |
- [/screenshots/phase2-vlan-trunk-router/04_show_vlan_brief.png](/screenshots/phase2-vlan-trunk-router/04_show_vlan_brief.png) : `show vlan brief` confirming VLANs active with correct ports |
- [/screenshots/phase2-vlan-trunk-router/05_created_router_link_trunk.png](/screenshots/phase2-vlan-trunk-router/05_created_router_link_trunk.png) : Fa0/1 configured as trunk; `show interfaces trunk` output |
- [/screenshots/phase2-vlan-trunk-router/06_router_sub_interface_created.png](/screenshots/phase2-vlan-trunk-router/06_router_sub_interface_created.png) : `show ip interface brief` — all 3 sub-interfaces up/up with correct IPs |
- [/screenshots/phase2-vlan-trunk-router/07_server_static_ip_conf.png](/screenshots/phase2-vlan-trunk-router/07_server_static_ip_conf.png) : Server0 static IP config (192.168.100.98) |
- [/screenshots/phase2-vlan-trunk-router/08_staff_pool_dhcp_config.png](/screenshots/phase2-vlan-trunk-router/08_staff_pool_dhcp_config.png) : STAFF_POOL configuration on Server0 |
- [/screenshots/phase2-vlan-trunk-router/09_guest_pool_dhcp_config.png](/screenshots/phase2-vlan-trunk-router/09_guest_pool_dhcp_config.png) : GUEST_POOL configuration on Server0 |
- [/screenshots/phase2-vlan-trunk-router/10_dns_config.png](/screenshots/phase2-vlan-trunk-router/10_dns_config.png) : DNS A record: staff.lab.local → 192.168.100.98 |
- [/screenshots/phase2-vlan-trunk-router/11_ip_helper_config.png](/screenshots/phase2-vlan-trunk-router/11_ip_helper_config.png) : `ip helper-address` commands applied (troubleshooting fix) |
- [/screenshots/phase2-vlan-trunk-router/12_dhcp_ip_connected_in_staff_pc.png](/screenshots/phase2-vlan-trunk-router/12_dhcp_ip_connected_in_staff_pc.png) : PC0 (Staff) successful DHCP lease after the fix |
- [/screenshots/phase2-vlan-trunk-router/13_dhcp_ip_connected_guest_pc.png](/screenshots/phase2-vlan-trunk-router/13_dhcp_ip_connected_guest_pc.png) : PC1 (Guest) successful DHCP lease |
- [/screenshots/phase2-vlan-trunk-router/14_dns_ping_test.png](/screenshots/phase2-vlan-trunk-router/14_dns_ping_test.png) : `ping staff.lab.local` resolving and replying successfully |

## Phase 3 — SNMP Monitoring (Real Lab)
- [/screenshots/phase3-snmp-monitoring/15_snmp_agent_verified.png](/screenshots/phase3-snmp-monitoring/15_snmp_agent_verified.png) : `snmpwalk -v2c -c public localhost sysDescr.0` returning real system info |
- [/screenshots/phase3-snmp-monitoring/16_docker_containers_up.png](/screenshots/phase3-snmp-monitoring/16_docker_containers_up.png) : `docker compose ps` — all 7 LibreNMS containers Up/healthy |
- [/screenshots/phase3-snmp-monitoring/17_librenms_login_page.png](/screenshots/phase3-snmp-monitoring/17_librenms_login_page.png) : LibreNMS web install/login page reachable at localhost:8000 |
- [/screenshots/phase3-snmp-monitoring/18_device_added_wrong_ip.png](/screenshots/phase3-snmp-monitoring/18_device_added_wrong_ip.png) : First device-add attempt showing the `::1` / localhost issue |
- [/screenshots/phase3-snmp-monitoring/19_device_added_correct_ip.png](/screenshots/phase3-snmp-monitoring/19_device_added_correct_ip.png) : Device re-added with 192.168.31.187, showing green/up status |
- [/screenshots/phase3-snmp-monitoring/20_device_dashboard_and_cpu_graph.png](/screenshots/phase3-snmp-monitoring/20_device_dashboard_and_cpu_graph.png) : Final device Overview: real Uptime, CPU %, memory, hardware info |

## Troubleshooting Log

**1. DHCP requests failing across VLANs**
Symptom: PC0 (Staff VLAN) got "DHCP request failed" even though the DHCP server and pools were correctly configured.
Root cause: DHCP discovery is a broadcast (`255.255.255.255`), and broadcasts don't cross VLAN/broadcast-domain boundaries. The DHCP server sat in VLAN 30; PC0 was in VLAN 10 — different broadcast domains.
Fix: Added `ip helper-address 192.168.100.98` on the router's Gi0/0/0.10 and .20 sub-interfaces, so DHCP broadcasts get relayed as unicast to the server. Verified with a clean `ipconfig` lease on both PC0 and PC1 afterward.

**2. LibreNMS device showing "Down" despite a successful first poll**
Symptom: Added `localhost` as a monitored device — SNMP check passed initially, but the device page showed Resolved IP `::1` and then flipped to "Down" on the next poll cycle.
Root cause: Inside the LibreNMS Docker container, `localhost` resolves to the container's own network namespace, not the Kali host. There's no SNMP agent running inside the LibreNMS container itself, so polling "localhost" was polling the wrong machine entirely.
Fix: Identified Kali's actual LAN IP (`ip addr show`) and re-added the device using `192.168.31.187` instead of `localhost`. Device came up green immediately, with correct hostname/OS/hardware detected via SNMP.

## Tools Used
Cisco Packet Tracer, Docker + Docker Compose, Net-SNMP (snmpd/snmpwalk), LibreNMS, Kali Linux VM (VMware)
