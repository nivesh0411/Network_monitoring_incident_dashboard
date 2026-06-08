# Network Monitoring & Incident Troubleshooting System
### University of Illinois Springfield | SD-WAN, SolarWinds, PRTG Simulation Portfolio

A premium, interactive Security Operations Center (NOC) portfolio simulation showcasing intermediate-level network operations, ITIL-aligned incident response, and performance monitoring across core LAN, branch networks, and SD-WAN interfaces.

---

## ◈ Project Overview
This project simulates a fully-fledged 20-node corporate enterprise LAN/WAN network monitored via **SolarWinds NPM** and **PRTG Network Monitor**. The network comprises four segments:
* **Segment 1: Core LAN** (L3 Core, 48 nodes, backbone routing)
* **Segment 2: Branch-A (Engineering)** (Access/WAN, 22 nodes, high-throughput)
* **Segment 3: Branch-B (Admin)** (Access/WAN, 18 nodes, active alerts)
* **Segment 4: WAN Edge** (SD-WAN, MPLS/Internet, 6 nodes, high latency monitoring)

The dashboard is designed as a standalone, zero-dependency, double-clickable React application built using custom-configured Tailwind CSS parameters and responsive Chart.js visualization pipelines.

---

## ▣ Core Features & Layout

### 1. Network Segment Overview
* Dynamic health indicators (green = good, amber = warning, red = critical) showing real-time metrics: Uptime %, average latency (ms), packet loss (%), active node counts, and Cisco physical interface names.
* Fully interactive **Chart.js Line Charts** mapping 24-hour latency baselines per segment and **Bar Charts** comparing packet loss percentages.

### 2. Live Alert Feed
* 12 realistic system alerts mapping sequential Incident IDs (`INC-1028` to `INC-1041`) across major protocols (OSPF, BGP, DNS, NTP, STP, SNMP, ICMP).
* Filterable severity matrix (Critical / Major / Minor / Info) matching ITIL priority definitions (P1 to P4).
* Active resolution status highlights (open / investigating / resolved).

### 3. ITIL-Aligned Runbook Library
* 15 complete, searchable, and accordion-expandable NOC runbooks (`RB-001` through `RB-015`).
* Each runbook includes:
  * Detailed Trigger Conditions.
  * **6 Numbered Diagnosis Steps** featuring syntactically correct **Cisco IOS CLI commands** (e.g. `show ip ospf neighbor detail`, `show spanning-tree summary`).
  * Explicit escalation SLAs and path targets (e.g., L3 Solutions Lead).

### 4. Root Cause Analysis (RCA) Log
* 3 fully-written, post-incident RCA reviews covering critical P1 failures:
  * **INC-1041**: OSPF adjacency MTU mismatch on WAN Edge.
  * **INC-1039**: DNS forwarder misconfiguration in Branch-A.
  * **INC-1034**: NTP sync drift & Kerberos clock-skew lockout.
* Detail include root causes, business/user scopes, troubleshooting checkmarks, and permanent structural architecture fixes applied.

### 5. SLA Compliance Tracker
* Summary KPIs detailing the headline achievement: **an overall 20% reduction in MTTR** (325 minutes down to 260 minutes).
* ITIL P1–P4 target priority mapping showing target MTTR, actual before vs after times, percentage improvements, and interactive compliance percentage bars.

---

## ⚙ Setup & Direct Execution
Since the dashboard has been compiled using dynamic Babel transpilers and UMD React bundles, you do not need local package downloads or build scripts. 

To run the application:
1. Locate the `network_monitoring_incident_dashboard.html` file in this directory.
2. Double-click it to launch directly in any modern browser (Chrome, Edge, Firefox, or Safari).
3. The live clock in the top-right header will immediately begin tracking in **UTC** format, and the status dot will pulse green, indicating active simulation monitoring.

---

## 🛠 Technology Stack
* **Core Framework**: React 18 (loaded via production CDN)
* **Styling Engine**: Tailwind CSS (with custom NOC theme config)
* **Visualization**: Chart.js (v4.x)
* **Babel Standalone**: In-browser JSX transformer
* **Typography**: Outfit (prose/labels) and Share Tech Mono (metrics/timestamps/CLI)
