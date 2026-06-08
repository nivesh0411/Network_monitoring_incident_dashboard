# Network operations & Incident Troubleshooting Documentation
### Project Portfolio | University of Illinois Springfield (UIS) NOC Simulation

This document provides a comprehensive technical overview of the simulated enterprise network architecture, protocol configuration parameters, and ITIL incident response processes featured in the **UIS NOC Portfolio Dashboard**.

---

## 1. Simulated Enterprise Topology Design
The dashboard represents an active Layer 2/Layer 3 corporate network structure consisting of 4 core segments with 20 primary monitored nodes (and 94 total structural components) linked via high-availability WAN edges.

```
                   [ UIS Central Data Center / Core LAN ]
                                    |
                           [ WAN Edge (SD-WAN) ]
                           /                   \
                  (Primary MPLS)          (Backup Internet)
                         /                       \
             [ Branch-A: Engineering ]       [ Branch-B: Administrative ]
```

### Segment 1: Core LAN (Layer 3 Core)
* **Design Role**: Data center aggregation, local service hosting, and primary default routing gateway.
* **Scale**: 48 active nodes.
* **Default Interface Layout**: FastEthernet / GigabitEthernet interfaces `Gi0/1` to `Gi0/48`.
* **Subnet Mappings**: `10.0.0.0/22` (Management, Services, Active Directory/DNS core).
* **Target Latency Baseline**: `<1.5ms` sustained.

### Segment 2: Branch-A (Engineering Branch)
* **Design Role**: High-capacity local switching, local development services, access-layer routing.
* **Scale**: 22 active nodes.
* **Default Interface Layout**: `Gi1/0/1` to `Gi1/0/8` uplink blocks.
* **Subnet Mappings**: `10.0.4.0/24` (Client subnet).
* **Target Latency Baseline**: `7.5ms - 9.5ms`.

### Segment 3: Branch-B (Administrative Branch)
* **Design Role**: Administrative and finance services access.
* **Scale**: 18 active nodes.
* **Default Interface Layout**: `Gi1/0/9` to `Gi1/0/16` uplink blocks.
* **Subnet Mappings**: `10.0.8.0/24` (Admin client subnet).
* **Target Latency Baseline**: `12.0ms - 19.5ms`.

### Segment 4: WAN Edge
* **Design Role**: High-availability routing, edge security, multi-transport SD-WAN failover (MPLS + Broadband Internet).
* **Scale**: 6 core nodes (Dual-redundant Cisco ISR Routers).
* **Default Interface Layout**: `Te0/0/0` and `Te0/0/1` high-capacity optical interfaces.
* **Target Latency Baseline**: `24.0ms - 34.0ms` (MPLS routing overhead).

---

## 2. Core Protocol Implementations

### OSPF (Open Shortest Path First)
* **Configuration Parameters**: Area 0 (Backbone Area) spans the Core LAN and WAN Edge. Branch subnets map to Area 1 (Branch Area) as Stub/NSSA (Not-So-Stubby Area) to filter external route tables and reduce CPU memory load.
* **Adjacency Settings**: Hello timers configured to 10 seconds, Dead timers to 40 seconds. High-availability links use BFD (Bidirectional Forwarding Detection) with 150ms timers to achieve sub-second convergence.

### BGP (Border Gateway Protocol)
* **Configuration Parameters**: External BGP (eBGP) peerings between WAN Edge routers and the primary service provider autonomous systems (ISP AS 65001).
* **Policy Controls**: Route-maps and prefix-lists filter inbound routes to only default paths and authorized business ranges, protecting WAN router memory spaces from full Internet tables.

### NTP (Network Time Protocol)
* **Configuration Parameters**: Stratum-1 hardware GPS NTP appliance acting as the master clock source at `10.0.0.10`.
* **Sync Tolerances**: Maximum clock drift threshold set to 128ms. Clock skews beyond this range automatically trigger Kerberos ticketing validation failures in Active Directory, leading to domain auth lockouts.

### STP (Spanning Tree Protocol)
* **Configuration Parameters**: Rapid PVST+ (Per-VLAN Spanning Tree Plus) running on all switching blocks to guarantee <2 second loop recovery.
* **Security Controls**: Spanning Tree BPDU Guard and PortFast enabled on all host-facing access ports to instantly drop links detecting rogue switch attachments.

---

## 3. ITIL-Aligned Incident Response Matrix
All operations follow strict **ITIL v4 Service Operation** processes, classifying incidents into P1–P4 severity tiers with corresponding target Mean Time To Resolution (MTTR).

| ITIL Tier | Incident Priority | Description | Target MTTR |
| :--- | :--- | :--- | :--- |
| **P1** | **Critical** | Complete service outage affecting a core segment or branch. | **60 Minutes** |
| **P2** | **Major** | Severe performance degradation or loss of redundant paths. | **240 Minutes** |
| **P3** | **Minor** | Single device failure or non-disruptive port warnings. | **480 Minutes** |
| **P4** | **Info / Plan** | Scheduled maintenance, PRTG agent updates, or informational logs. | **1440 Minutes** |

### Achieving the 20% MTTR Reduction
The overall network MTTR dropped from **325 minutes down to 260 minutes (exactly 20.00%)** via three strategic implementations:
1. **Automated Runbooks**: The publication of exactly 15 standardized Cisco IOS diagnostic runbooks (`RB-001` to `RB-015`) enabled Level-1 NOC operators to rapidly execute advanced commands instead of waiting for engineering escalations.
2. **Dual-Poller Validation**: Resolving PRTG false positives through cross-checks against SolarWinds NPM logs minimized investigation delays.
3. **Permanent RCA Architecture Fixes**: Deploying Ansible configuration backup profiles cut repeated incident recurrence.

---

## 4. Root Cause Analysis (RCA) Deep Dives

### RCA Case 1: INC-1041 (OSPF Adjacency Mismatch)
* **Incident Event**: OSPF routing adjacency down on WAN Edge to Branch-B link.
* **Root Cause**: An administrative firmware update on the Branch-B uplink switch altered the default MTU size to `1480` bytes. The WAN Edge interface maintained a standard `1500` byte MTU. As a result, OSPF Database Description (DBD) packets exceeding 1480 bytes were silently fragmented and dropped, halting the neighbor state at `EXSTART`.
* **Verification Command**:
  ```ios
  show ip ospf neighbor detail
  ```
* **Permanent Fix**: Corrected MTU properties on the Branch-B uplink block (`ip mtu 1500`) and set an automated Ansible compliance sweep to enforce uniform interface MTU sizes across the branch.

### RCA Case 2: INC-1039 (DNS Forwarder Failure)
* **Incident Event**: Complete name resolution failure for clients in Branch-A.
* **Root Cause**: After migrating a local domain controller, the primary DNS server forwarder list retained a hardcoded decommissioned server IP (`10.0.0.53`). External name queries fell back to this dead IP and timed out.
* **Verification Command**:
  ```bash
  nslookup google.com 10.0.0.53
  ```
* **Permanent Fix**: Updated the primary DHCP scopes to distribute dynamic redundant DNS server IPs (`10.0.2.10` and `10.0.2.11`) and established UDP 53 active query latency monitoring sensors in PRTG.

### RCA Case 3: INC-1034 (NTP Clock Skew Outage)
* **Incident Event**: Time synchronization drift causing enterprise-wide AD auth failures.
* **Root Cause**: A local power surge in the UIS Server room forced the GPS-linked Stratum-1 NTP master clock appliance into a continuous reboot cycle. Devices drifted past the Kerberos clock-skew limit (128ms), resulting in instant domain controller token rejection and Active Directory user lockouts.
* **Verification Command**:
  ```ios
  show ntp associations
  ```
* **Permanent Fix**: Relocated the GPS NTP appliance to a dedicated redundant UPS circuit, added a secondary Stratum-2 public pool target configuration on all L3 switches, and reduced the PRTG warning threshold for time drift to `50ms`.
