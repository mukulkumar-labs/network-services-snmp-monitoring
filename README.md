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
