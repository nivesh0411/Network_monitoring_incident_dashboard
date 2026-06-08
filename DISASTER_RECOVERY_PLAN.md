# Disaster Recovery & System Blackout Playbook
### UIS Corporate NOC Portfolio | High-Availability & Emergency Fallback Procedures

This document outlines the standard emergency remediation plan and step-by-step restoration workflow in the event of a catastrophic core blackout (where all primary networks, monitoring tools, and WAN links go offline).

---

## ◈ NOC Incident Remediation Workflow

Below is the visual operational flow detailing the incident lifecycle from initial telemetry detection (SolarWinds/PRTG) to runbook diagnostic execution, and finally to post-mortem Root Cause Analysis (RCA) documentation.

![NOC Incident Remediation Workflow](file:///c:/Users/nives/OneDrive/Desktop/Naukri%20%28Job%20files%29/Other%20files%20or%20documents/Project%20in%20networking%20and%20solarwinds/noc_workflow_diagram.png)

---

## 1. Catastrophic Outage Classifications (Severity P1+)

When "everything goes down," the NOC analyst must instantly classify the scenario into one of three major high-severity failure modes to trigger the correct disaster recovery process:

### Category A: Core Power Blackout
* **Definition**: Complete power failure at the Central Data Center/Core LAN, exhausting local UPS backups and failing auxiliary generator starts.
* **Symptoms**: Simultaneous offline warnings across all 48 Core LAN nodes in PRTG; loss of out-of-band (OOB) console management access to core switches.

### Category B: Multi-Provider Fiber Cut (Total Isolation)
* **Definition**: Dual-physical cut affecting both the primary MPLS circuit and secondary backup business broadband fiber paths.
* **Symptoms**: SD-WAN controller reports "unreachable peers" across all branches; BGP routes withdrawn; but local Core LAN servers remain pingable internally via the local console.

### Category C: Network Ransomware or Broadcast Storm (Control Plane Collapse)
* **Definition**: A malware attack or severe Layer 2 loop saturating the switching plane, driving core CPU utilization to 100% and halting standard packet processing.
* **Symptoms**: Packet loss spike to 100% across all segments; SolarWinds monitoring agent loses connection; extreme broadcast traffic volumes.

---

## 2. Phase-by-Phase Emergency Restoration Plan

### Phase 1: Triage & Identification (Minutes 0 – 10)
1. **Out-of-Band (OOB) Verification**: If primary in-band management network is unreachable, immediately switch to the redundant cellular or telephone Out-of-Band console gateway:
   ```bash
   ssh noc_admin@oob-console-core.uis.edu -p 2001
   ```
2. **Power Path Audit**: If OOB is unreachable, consult the smart PDU (Power Distribution Unit) dashboard to verify if target switches are drawing current.
3. **Local Loop Isolation**: In the event of a broadcast storm, isolate the Core LAN by disabling cross-stack virtual port channels (vPC) to prevent loop propagation to Branch-A and Branch-B.

### Phase 2: Isolation & Containment (Minutes 10 – 30)
1. **Execute Manual Failover**: Force the WAN Edge SD-WAN controller to divert all priority business traffic to backup LTE/5G wireless backhauls by administrative control path overrides.
2. **Blackhole Damaged Subnets**: If the blackout is caused by network malware or loops, apply a blackhole filter on the core gateway to stop the propagation:
   ```ios
   ip route 10.0.4.0 255.255.255.0 null0
   ```

### Phase 3: Emergency Fallback & Restoration (Minutes 30 – 60)
1. **Load Clean Boot Configurations**: If switch configurations were corrupted or altered during a security incident, boot devices using the offline verified secure TFTP baseline backups:
   ```ios
   copy tftp://10.0.99.5/baselines/core-l3-switch-secure.cfg startup-config
   reload
   ```
2. **Configure Static Core Failover Route**: In case dynamic OSPF/BGP routing engines collapse, manually define static routes on the core switch to push internet packets to the secondary standby gateway:
   ```ios
   ip route 0.0.0.0 0.0.0.0 192.168.99.1 description EMERGENCY_STANDBY_GATEWAY
   ```

### Phase 4: Post-Mortem & Re-convergence (Post-Restoration)
1. **Verify Baseline Tables**: Confirm that dynamic OSPF and BGP neighbor tables have re-established stable adjacency and that full VLAN routing is restored.
2. **Verify PRTG Sensor Health**: Run manual poller sweeps to verify that all 20+ nodes have returned to green/normal status.
3. **Log RCA**: Formally document the incident in the Root Cause Analysis database, citing target restoration chronologies and structural network corrections.

---

## 3. CISCO IOS Disaster Recovery CLI Reference Sheet

These emergency Cisco IOS commands are reserved for catastrophic network blackouts:

### Out-of-Band Console Configuration
To verify console routing parameters are functional:
```ios
line con 0
 exec-timeout 5 0
 password emergency_noc_access
 login
 transport input console
```

### Clearing Flapping Routing Processes
To flush and restart the dynamic routing engines when tables are corrupted:
```ios
! Reset OSPF Neighbors
clear ip ospf process

! Force Soft-Reconfiguration on BGP Peers
clear ip bgp * soft
```

### Breaking Layer 2 Spanning-Tree Loops
To instantly verify and shut down a loop-flapping interface port:
```ios
! Find the interface sending extreme broadcast packets
show interfaces summary | include Gi

! Access and shutdown the target looping port
interface GigabitEthernet1/0/12
 shutdown
 description *** EMERGENCY LOOP CONTAINMENT - CLOSED BY NOC ***
```
---

## 4. Disaster Escalation SLA Pathways
If the corporate network cannot be restored within the primary SLA windows, the NOC analyst must activate the following formal notification pathways:

```
[ NOC Operator / Level 1 ] --( 15 mins )--> [ Lead L3 Engineer / Level 2 ]
                                                  |
                                              ( 30 mins )
                                                  |
                                                  v
[ Chief Network Architect / Level 3 ] --( 45 mins )--> [ VP of Infrastructure / VP of IT ]
```

* **Lead L3 Engineer (SLA: 15 minutes)**: Triggered if local diagnosis commands do not isolate the outage.
* **Chief Network Architect (SLA: 30 minutes)**: Triggered if hardware replacement or core dynamic routing updates are required.
* **VP of Infrastructure (SLA: 45 minutes)**: Triggered if branch sites remain in complete operational blackouts beyond 45 minutes, requiring corporate-wide communication broadcasts.

---

## 5. Redundant Fallback Topology Layout
Below is the architectural representation of the active disaster recovery routing and cellular out-of-band management console infrastructure during a complete site blackout:

![Disaster Recovery Fallback Architecture](file:///c:/Users/nives/OneDrive/Desktop/Naukri%20%28Job%20files%29/Other%20files%20or%20documents/Project%20in%20networking%20and%20solarwinds/disaster_recovery_diagram.png)
