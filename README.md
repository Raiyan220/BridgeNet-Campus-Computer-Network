# BridgeNet Campus — Enterprise Campus Network Design

[![Course](https://img.shields.io/badge/Course-CSE%20421%20Computer%20Networks-0A66C2?style=for-the-badge)](https://github.com/Raiyan220/BridgeNet-Campus-Computer-Network)
[![University](https://img.shields.io/badge/BRAC%20University-Cisco%20Packet%20Tracer-6B4FBB?style=for-the-badge)](https://github.com/Raiyan220/BridgeNet-Campus-Computer-Network)
[![Routing](https://img.shields.io/badge/Routing-RIPv2%20%2B%20Static%20%2B%20Floating%20Static-1B8A5A?style=for-the-badge)](./configs/)

> **CSE 421: Computer Networks Course Project — BRAC University**  
> Complete multi-department enterprise university network (**BridgeNet Campus**) designed and simulated in **Cisco Packet Tracer** ([`421_project.pkt`](./421_project.pkt)) with VLSM subnetting, hybrid RIPv2 + static routing, floating static failover paths, centralized & departmental DHCP, central DNS, dedicated Web servers, and cross-domain Email servers.

---

## Architecture & Visual Diagrams

### Cisco Packet Tracer Workspace (`421_project.pkt`)
<p align="center">
  <img src="./screenshots/00_packet_tracer_topology.jpg" alt="Cisco Packet Tracer BridgeNet Campus Topology" width="880" />
</p>

### Logical & Physical Topology Diagram
<p align="center">
  <img src="./screenshots/01_network_topology.png" alt="BridgeNet Campus Network Topology" width="880" />
</p>

| VLSM Subnet Allocation | Hybrid Routing & Failover (`AD = 5`) |
| :---: | :---: |
| ![VLSM Subnet Allocation](./screenshots/02_vlsm_allocation.png) | ![Hybrid Routing and Failover](./screenshots/03_routing_failover.png) |

---

## Table of Contents

1. [Problem Statement & Goals](#1-problem-statement--goals)
2. [Network Topology Architecture](#2-network-topology-architecture)
3. [VLSM Addressing & Subnetting Plan](#3-vlsm-addressing--subnetting-plan)
4. [Server & Service Configuration](#4-server--service-configuration)
5. [Hybrid Routing Implementation](#5-hybrid-routing-implementation)
6. [Link Failure & Floating Static Backup Paths](#6-link-failure--floating-static-backup-paths)
7. [Router Configuration Files (`configs/`)](#7-router-configuration-files-configs)
8. [How to Open, Simulate & Verify](#8-how-to-open-simulate--verify)

---

## 1. Problem Statement & Goals

The objective of **BridgeNet Campus** is to engineer a scalable, fault-tolerant, and service-rich campus network across **six academic departments**—each with different host capacities, routing rules, IP allocation strategies, and application servers:

| Department | Estimated Users | Required Subnet Size | Routing Protocol / Style | DHCP Source | Departmental Servers / Devices |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **CSE** | 260 | `/23` (510 hosts) | **RIPv2** (to EEE/BBA) + **Static** (to Pharmacy/LAW/Research) | **CSE Router** (Local Pool) | Central **DNS**, **Email** (`cse.nbu.edu`), Printer, 2 PCs |
| **BBA** | 180 | `/24` (254 hosts) | **RIPv2** | **CSE Router** (`ip helper-address`) | **Email** (`bba.nbu.edu`), Printer, 2 PCs |
| **EEE** | 140 | `/24` (254 hosts) | **RIPv2** | **CSE Router** (`ip helper-address`) | **Web** (`www.eee.nbu.edu`), Printer, 2 PCs |
| **Research** | 110 | `/25` (126 hosts) | **Directly Attached Static** + **Floating Static Backup** | **Dedicated Research DHCP Server** | **Web** (`www.research.nbu.edu`), **DHCP**, Printer, 2 PCs |
| **Pharmacy** | 90 | `/25` (126 hosts) | **Default Static Route** (`0.0.0.0/0` → CSE) | **CSE Router** (`ip helper-address`) | Printer, 2 PCs |
| **LAW** | 60 | `/26` (62 hosts) | **Recursive / Next-Hop Static** + **Floating Static Backup** | **Dedicated LAW DHCP Server** | **DHCP**, Printer, 2 PCs |

---

## 2. Network Topology Architecture

### Topology Rules Enforced
1. Every department has its own dedicated **Router**, **LAN Switch**, **2 representative PCs**, and **1 Network Printer**.
2. **Core Star/Switch Cluster:** `CSE`, `EEE`, and `BBA` routers interconnect through **one common Layer-2 Core Switch**.
3. **Stub Connection:** `Pharmacy` connects **only** to `CSE` via a dedicated point-to-point link.
4. **Redundant Triangle (`CSE – LAW – Research`):** `CSE` connects directly to `LAW` and directly to `Research`; `LAW` and `Research` also share a direct **backup link** used exclusively when a primary `CSE` link fails.

```mermaid
flowchart TB
    CORE["Core Transit Switch<br/>(15.62.5.64/29)"]

    CSE["CSE Router<br/>RIPv2 + Static + DHCP"]
    EEE["EEE Router<br/>RIPv2 + Helper"]
    BBA["BBA Router<br/>RIPv2 + Helper"]
    PHARM["Pharmacy Router<br/>Default Route -> CSE"]
    LAW["LAW Router<br/>Next-Hop Static + Backup (AD 5)"]
    RES["Research Router<br/>Exit-Int Static + Backup (AD 5)"]

    CSE <-->|".65"| CORE
    EEE <-->|".66"| CORE
    BBA <-->|".67"| CORE

    CSE <-->|"15.62.5.72/30"| PHARM
    CSE <-->|"15.62.5.76/30 (Primary)"| LAW
    CSE <-->|"15.62.5.80/30 (Primary)"| RES
    LAW <-.->|"15.62.5.84/30 (Backup Link)"| RES

    CSE --- SW_CSE["CSE LAN Switch<br/>15.62.0.0/23"]
    SW_CSE --- CSE_SRV["Central DNS (.2)<br/>Email: cse.nbu.edu (.3)<br/>Printer (.4) + 2 PCs (DHCP)"]

    EEE --- SW_EEE["EEE LAN Switch<br/>15.62.3.0/24"]
    SW_EEE --- EEE_SRV["Web: www.eee.nbu.edu (.2)<br/>Printer (.3) + 2 PCs (DHCP)"]

    BBA --- SW_BBA["BBA LAN Switch<br/>15.62.2.0/24"]
    SW_BBA --- BBA_SRV["Email: bba.nbu.edu (.2)<br/>Printer (.3) + 2 PCs (DHCP)"]

    PHARM --- SW_PH["Pharmacy LAN Switch<br/>15.62.4.128/25"]
    SW_PH --- PH_DEV["Printer (.130) + 2 PCs (DHCP)"]

    LAW --- SW_LAW["LAW LAN Switch<br/>15.62.5.0/26"]
    SW_LAW --- LAW_SRV["LAW DHCP Server (.2)<br/>Printer (.3) + 2 PCs (DHCP)"]

    RES --- SW_RES["Research LAN Switch<br/>15.62.4.0/25"]
    SW_RES --- RES_SRV["Web: www.research.nbu.edu (.2)<br/>Research DHCP Server (.3)<br/>Printer (.4) + 2 PCs (DHCP)"]
```

---

## 3. VLSM Addressing & Subnetting Plan

### Base Network Calculation Rule
Per the project specification, the `/16` base network is derived from the **last 4 digits of the first group member's Student ID** (`XXYY.0.0/16`, substituting `10` if `XX == 00`).  
Using Student ID `22201562` → last 4 digits `1562` → Base Network = **`15.62.0.0/16`**.

> *(If reproducing for another ID such as `20231147`, replace `15.62` with `11.47` across all subnets below while keeping the exact same subnet masks and host offsets.)*

### Complete VLSM Table (Sorted Largest-to-Smallest Host Requirement)

| Subnet / Link | Hosts Needed | Prefix & Mask | Network Address | Usable Host Range | Broadcast | Gateway / Key Assignments |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| **CSE LAN** | 260 | `/23` (`255.255.254.0`) | `15.62.0.0` | `15.62.0.1 – 15.62.1.254` | `15.62.1.255` | `.0.1` GW · `.0.2` DNS · `.0.3` Email · `.0.4` Printer |
| **BBA LAN** | 180 | `/24` (`255.255.255.0`) | `15.62.2.0` | `15.62.2.1 – 15.62.2.254` | `15.62.2.255` | `.2.1` GW · `.2.2` Email · `.2.3` Printer |
| **EEE LAN** | 140 | `/24` (`255.255.255.0`) | `15.62.3.0` | `15.62.3.1 – 15.62.3.254` | `15.62.3.255` | `.3.1` GW · `.3.2` Web · `.3.3` Printer |
| **Research LAN** | 110 | `/25` (`255.255.255.128`) | `15.62.4.0` | `15.62.4.1 – 15.62.4.126` | `15.62.4.127` | `.4.1` GW · `.4.2` Web · `.4.3` DHCP · `.4.4` Printer |
| **Pharmacy LAN** | 90 | `/25` (`255.255.255.128`) | `15.62.4.128` | `15.62.4.129 – 15.62.4.254` | `15.62.4.255` | `.4.129` GW · `.4.130` Printer |
| **LAW LAN** | 60 | `/26` (`255.255.255.192`) | `15.62.5.0` | `15.62.5.1 – 15.62.5.62` | `15.62.5.63` | `.5.1` GW · `.5.2` DHCP · `.5.3` Printer |
| **Core Switch (`CSE-EEE-BBA`)** | 3 | `/29` (`255.255.255.248`) | `15.62.5.64` | `15.62.5.65 – 15.62.5.70` | `15.62.5.71` | `.5.65` CSE · `.5.66` EEE · `.5.67` BBA |
| **Link: CSE ↔ Pharmacy** | 2 | `/30` (`255.255.255.252`) | `15.62.5.72` | `15.62.5.73 – 15.62.5.74` | `15.62.5.75` | `.5.73` CSE · `.5.74` Pharmacy |
| **Link: CSE ↔ LAW** | 2 | `/30` (`255.255.255.252`) | `15.62.5.76` | `15.62.5.77 – 15.62.5.78` | `15.62.5.79` | `.5.77` CSE · `.5.78` LAW |
| **Link: CSE ↔ Research** | 2 | `/30` (`255.255.255.252`) | `15.62.5.80` | `15.62.5.81 – 15.62.5.82` | `15.62.5.83` | `.5.81` CSE · `.5.82` Research |
| **Backup: LAW ↔ Research** | 2 | `/30` (`255.255.255.252`) | `15.62.5.84` | `15.62.5.85 – 15.62.5.86` | `15.62.5.87` | `.5.85` LAW · `.5.86` Research |

---

## 4. Server & Service Configuration

### Central DNS Server (`CSE` Department — `15.62.0.2`)
- **Service:** DNS **ON**
- **A Records:**
  - `www.eee.nbu.edu` → `15.62.3.2`
  - `www.research.nbu.edu` → `15.62.4.2`
  - `cse.nbu.edu` → `15.62.0.3` *(Email server)*
  - `bba.nbu.edu` → `15.62.2.2` *(Email server)*
- Every DHCP pool across all 6 departments advertises `15.62.0.2` as the DNS server.

### Web Servers (HTTP Service **ON**)
- **EEE Web Server (`15.62.3.2`):** Serves `http://www.eee.nbu.edu`
- **Research Web Server (`15.62.4.2`):** Serves `http://www.research.nbu.edu`

### Cross-Domain Email Servers (SMTP & POP3 **ON**)
- **CSE Email Server (`15.62.0.3`, Domain `cse.nbu.edu`):**
  - Accounts: `student1@cse.nbu.edu`, `teacher1@cse.nbu.edu`
- **BBA Email Server (`15.62.2.2`, Domain `bba.nbu.edu`):**
  - Accounts: `student1@bba.nbu.edu`, `teacher1@bba.nbu.edu`
- Because both servers resolve each other via the central DNS (`15.62.0.2`) and reach each other across `RIPv2`, users in `cse.nbu.edu` and `bba.nbu.edu` exchange emails bidirectionally.

### DHCP Architecture
- **Centralized Router DHCP (`CSE Router`):** Hosts 4 pools (`CSE_POOL`, `BBA_POOL`, `EEE_POOL`, `PHARMACY_POOL`) with static exclusions (`.1–.10` / `.129–.138`) so gateways, servers, and printers never collide with dynamic PC leases.
- **DHCP Relay (`ip helper-address`):** Configured on `EEE-Router`, `BBA-Router`, and `Pharmacy-Router` LAN interfaces pointing to `CSE Router` so broadcast `DHCPDISCOVER` packets are forwarded as unicast to CSE.
- **Dedicated Departmental DHCP Servers:**
  - **LAW DHCP Server (`15.62.5.2`):** Serves `15.62.5.0/26` with gateway `15.62.5.1` and DNS `15.62.0.2`.
  - **Research DHCP Server (`15.62.4.3`):** Serves `15.62.4.0/25` with gateway `15.62.4.1` and DNS `15.62.0.2`.

---

## 5. Hybrid Routing Implementation

Each router strictly implements the exact routing method mandated by the specification:

| Router | Routing Method | Implementation Details |
| :--- | :--- | :--- |
| **CSE** | **RIPv2 + Static** | Runs `router rip` (`version 2`, `no auto-summary`) with `EEE` & `BBA`; uses static routes (`ip route ...`) for `Pharmacy`, `LAW`, and `Research` LANs. |
| **EEE & BBA** | **RIPv2** | Runs `router rip` (`version 2`, `no auto-summary`) across the `15.62.0.0` major network. |
| **Pharmacy** | **Default Static Route** | Single `ip route 0.0.0.0 0.0.0.0 15.62.5.73` pointing all outbound traffic to `CSE`. |
| **LAW** | **Recursive / Next-Hop Static** | Uses next-hop IP `15.62.5.77` (`CSE`) for all remote subnets (no outgoing interface specified). |
| **Research** | **Directly Attached Static** | Uses outgoing interface `Serial0/0/0` only (no next-hop IP specified—not fully specified). |

---

## 6. Link Failure & Floating Static Backup Paths

The direct serial link between **LAW** and **Research** (`15.62.5.84/30`) stays idle during normal operation because the backup routes are configured with **Administrative Distance `5`** (higher than standard static route AD `1`):

- **Normal State (`AD 1` active):**
  - `LAW` reaches `CSE`, `EEE`, `BBA`, `Pharmacy`, and `Research` through `15.62.5.77` (`CSE`).
  - `Research` reaches `CSE`, `EEE`, `BBA`, `Pharmacy`, and `LAW` out `Serial0/0/0` (`CSE`).
- **Scenario A — `CSE ↔ LAW` Link Fails (`shutdown` on `Serial0/0/0`):**
  - Primary routes via `15.62.5.77` are removed from `LAW`'s routing table.
  - Floating static routes (`AD = 5`, next-hop `15.62.5.86`) immediately install, routing `LAW` → `Research` → `CSE` → Campus.
- **Scenario B — `CSE ↔ Research` Link Fails (`shutdown` on `Serial0/0/0`):**
  - Primary routes via `Serial0/0/0` are removed from `Research`'s routing table.
  - Floating static routes (`AD = 5`, outgoing interface `Serial0/0/1`) immediately install, routing `Research` → `LAW` → `CSE` → Campus.

---

## 7. Router Configuration Files (`configs/`)

Complete, clean Cisco IOS reference configurations for all 6 routers are included in [`configs/`](./configs/):
- [`configs/CSE_Router.cfg`](./configs/CSE_Router.cfg)
- [`configs/EEE_Router.cfg`](./configs/EEE_Router.cfg)
- [`configs/BBA_Router.cfg`](./configs/BBA_Router.cfg)
- [`configs/Pharmacy_Router.cfg`](./configs/Pharmacy_Router.cfg)
- [`configs/LAW_Router.cfg`](./configs/LAW_Router.cfg)
- [`configs/Research_Router.cfg`](./configs/Research_Router.cfg)

---

## 8. How to Open, Simulate & Verify

1. **Open the Topology:** Launch **Cisco Packet Tracer** (version 8.x recommended) and open [`421_project.pkt`](./421_project.pkt).
2. **Verify DHCP:** On any departmental PC, go to **Desktop → IP Configuration** and verify it has received a valid dynamic IP, Subnet Mask, Default Gateway, and DNS (`15.62.0.2`).
3. **Verify DNS & Web Servers:** Open **Desktop → Web Browser** on any PC and browse to `www.eee.nbu.edu` and `www.research.nbu.edu`.
4. **Verify Cross-Domain Email:** Open **Desktop → Email** on a `CSE` PC (`student1@cse.nbu.edu`) and send an email to `student1@bba.nbu.edu`, then click **Receive** on a `BBA` PC (and vice versa).
5. **Verify Routing & Failover:**
   - Run `show ip route` on `CSE`, `LAW`, and `Research` routers.
   - Shut down the `CSE–LAW` link (`shutdown`), run `tracert` from a `LAW` PC to `CSE`, and confirm traffic automatically fails over via `Research` (`AD 5`). Restore with `no shutdown` and test `CSE–Research` failover separately.
