# Day 18 — Inter-VLAN Routing: SVIs and Multilayer Switching

**Author:** Jagdish Poudel  
**Date:** 30 December 2026  
**Environment:** Cisco Packet Tracer  
**Status:** All three labs completed, including fault isolation and recovery.

These labs build on my [Day 16–17 VLAN and routing lab](day16-17-combined-vlan-routing.md). I progressed from a single multilayer switch to an integrated network using all three inter-VLAN routing methods, VLSM, trunks, routed ports and static IPv4 routes.

## Contents

- [Lab 1 — Basic SVI routing](#lab-1--basic-svi-routing)
- [Lab 2 — Multilayer switch, trunk and external router](#lab-2--multilayer-switch-trunk-and-external-router)
- [Lab 3 — Integrated network](#lab-3--integrated-network)
- [Key takeaways](#key-takeaways)

> The IOS blocks below are reproducible configuration references based on the lab topology and verification evidence, not verbatim exports of every device's running configuration. Use privileged EXEC mode before entering `configure terminal`. On a switch that supports multiple trunk encapsulations, select 802.1Q before forcing trunk mode. Device hostnames and basic hardening are intentionally outside this lab's scope.

## Lab 1 — Basic SVI routing

### Objective

Configure VLANs and switch virtual interfaces (SVIs) on a Cisco 3560 multilayer switch. Compare Layer 2 forwarding with Layer 3 routing between VLANs before and after enabling `ip routing`.

### Addressing and topology

| Device | Switch port | VLAN | IPv4 address | Default gateway |
| --- | --- | --- | --- | --- |
| PC1 | Fa0/1 | 10 | 192.168.10.10/24 | 192.168.10.1 |
| PC2 | Fa0/2 | 10 | 192.168.10.20/24 | 192.168.10.1 |
| PC3 | Fa0/3 | 20 | 192.168.20.10/24 | 192.168.20.1 |
| PC4 | Fa0/4 | 20 | 192.168.20.20/24 | 192.168.20.1 |

### MSW1 configuration

```ios
configure terminal
vlan 10
vlan 20
interface range fa0/1-2
 switchport mode access
 switchport access vlan 10
interface range fa0/3-4
 switchport mode access
 switchport access vlan 20
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit
ip routing
end
show vlan brief
show ip interface brief
show ip route
```

### Verification and results

| Test | Observed result |
| --- | --- |
| PC3 → PC4 (same VLAN) | 4/4 replies, TTL 128 |
| PC1 → PC3 before enabling routing | Failed |
| PC1 → PC3 after enabling routing | 4/4 replies, TTL 127 on repeat |
| PC3 → PC2 after enabling routing | 4/4 replies, TTL 127 on repeat |
| Both SVIs | Up/up |
| Routing table | Both /24 networks directly connected |

![Lab 1 topology, VLANs, SVIs and ping tests](../images/day18/lab01/lab1-svi.webp)

![Lab 1 connected routes](../images/day18/lab01/lab1-svi-routing-table.webp)

**Outcome:** The multilayer switch routes between the two VLANs without an external router. No static routes are required between directly connected networks.

---

## Lab 2 — Multilayer switch, trunk and external router

### Objective

Extend both VLANs across a Layer 2 switch, configure a Layer 3 routed uplink to R1 and use reciprocal static routes to reach a remote LAN. Demonstrate what happens when routing is disabled on MSW1.

### Topology

![Lab 2 topology](../images/day18/lab02/LAB02-SVI-topology.webp)

### IP addressing

| Device | Connected device / port | VLAN | IPv4 address | Default gateway |
| --- | --- | --- | --- | --- |
| PC1 | MSW1 Fa0/1 | 10 | 192.168.10.10/24 | 192.168.10.1 |
| PC2 | MSW1 Fa0/2 | 20 | 192.168.20.10/24 | 192.168.20.1 |
| PC3 | SW1 Fa0/1 | 10 | 192.168.10.20/24 | 192.168.10.1 |
| PC4 | SW1 Fa0/2 | 20 | 192.168.20.20/24 | 192.168.20.1 |
| PC5 | R1 Gi0/1 | Remote LAN | 192.168.30.10/24 | 192.168.30.1 |

| Layer 3 interface | IP address |
| --- | --- |
| MSW1 VLAN10 | 192.168.10.1/24 |
| MSW1 VLAN20 | 192.168.20.1/24 |
| MSW1 Gi0/1 | 10.0.0.1/30 |
| R1 Gi0/0 | 10.0.0.2/30 |
| R1 Gi0/1 | 192.168.30.1/24 |

Trunk: MSW1 Gi0/2 ↔ SW1 Gi0/1; allowed VLANs 10,20, native VLAN 1.

![PC IP configuration](../images/day18/lab02/LAB02-SVI-IPconf.webp)

### MSW1 configuration

```ios
configure terminal
vlan 10
vlan 20
interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
interface gi0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
interface gi0/1
 no switchport
 ip address 10.0.0.1 255.255.255.252
 no shutdown
exit
ip routing
ip route 192.168.30.0 255.255.255.0 10.0.0.2
end
```

### SW1 configuration

```ios
configure terminal
vlan 10
vlan 20
interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
interface gi0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
end
```

### R1 configuration

```ios
configure terminal
interface gi0/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown
interface gi0/1
 ip address 192.168.30.1 255.255.255.0
 no shutdown
exit
ip route 192.168.10.0 255.255.255.0 10.0.0.1
ip route 192.168.20.0 255.255.255.0 10.0.0.1
end
```

### Verification

```ios
show vlan brief
show interfaces trunk
show ip interface brief
show ip route
```

![VLAN membership and trunk verification](../images/day18/lab02/LAB02-SVI-VLANconf.webp)

![Trunk configuration and forwarding status](../images/day18/lab02/LAB02-SVI-trunkport.webp)

![Multilayer switch routing and inter-VLAN pings](../images/day18/lab02/LAB02-SVI-Routing.webp)

| Test | Expected forwarding | Observed result |
| --- | --- | --- |
| PC1 → PC3 | Across trunk, same VLAN | 4/4, TTL 128 |
| PC2 → PC4 | Across trunk, same VLAN | 4/4, TTL 128 |
| PC1 → PC2 / PC4 | Through MSW1 | 4/4, TTL 127 |
| PC2 → PC1 / PC3 | Through MSW1 | 4/4, TTL 127 |
| PC5 → PC1 / PC2 / PC4 | R1 and MSW1 | 4/4, TTL 126 |
| PC5 → VLAN10 SVI | R1 forwards to MSW1 | 4/4, TTL 254 |

![Same-VLAN connectivity across switches](../images/day18/lab02/LAB02-Same-vlan-connectivity.webp)

![Static routes and final connectivity from PC5](../images/day18/lab02/LAB02-Final-connectivity.webp)

### Troubleshooting — disabling IP routing

I deliberately disabled Layer 3 routing on MSW1:

```ios
configure terminal
no ip routing
```

| Test from PC1 | Routing disabled | Routing restored |
| --- | --- | --- |
| PC3 (same VLAN) | Successful | Successful; TTL 128 |
| PC2 (different VLAN) | Failed (observed during the lab; output scrolled off the screenshot) | Successful; TTL 127 |
| PC5 (remote LAN) | Failed, 100% loss | Successful; TTL 126 |

Restoration:

```ios
ip routing
end
```

![IP routing disabled and restored, with connectivity tests](../images/day18/lab02/LAB02-SVI-TROUBLESHOOTING.webp)

**Outcome:** Layer 2 switching remains functional even when IP forwarding is disabled. SVIs and static route configuration alone do not replace the need to enable routing on the multilayer switch.

---

## Lab 3 — Integrated network

### Objective

Build a nine-host, seven-VLAN network using three different inter-VLAN routing techniques:

- Traditional inter-VLAN routing on R1 (one physical router interface per VLAN).
- Router-on-a-stick (ROAS) on R2, including both native VLAN configurations.
- SVI-based routing on MSW1, with VLANs extended to SW3.
- Two /30 routed links and static routes for end-to-end reachability.
- Fault isolation at Layer 2 and Layer 3.

### Topology

![Lab 3 integrated network topology](../images/day18/lab03/LAB03-SVI-topology.webp)

| Link | Type |
| --- | --- |
| R1 Gi0/0 ↔ SW1 Gi0/1 | Access VLAN 10 |
| R1 Gi0/1 ↔ SW1 Gi0/2 | Access VLAN 20 |
| R1 Gi0/2 ↔ R2 Gi0/1 | WAN 1, routed /30 |
| R2 Gi0/0 ↔ SW2 Gi0/1 | 802.1Q trunk, VLANs 30,40,99; native 99 |
| R2 Gi0/2 ↔ MSW1 Gi0/1 | WAN 2, routed /30 |
| MSW1 Gi0/2 ↔ SW3 Gi0/1 | 802.1Q trunk, VLANs 50,60; native 1 |

### VLSM plan

Parent block: **172.30.0.0/23** (512 addresses). Allocate the largest subnets first. The nine networks occupy 376 addresses, leaving 136 unallocated addresses from 172.30.1.120 through 172.30.1.255.

| VLAN/link | Network | Subnet mask | Usable host range | Broadcast |
| --- | --- | --- | --- | --- |
| 10 Engineering | 172.30.0.0/25 | 255.255.255.128 | 172.30.0.1 – 172.30.0.126 | 172.30.0.127 |
| 20 HR | 172.30.0.128/26 | 255.255.255.192 | 172.30.0.129 – 172.30.0.190 | 172.30.0.191 |
| 30 Finance | 172.30.0.192/26 | 255.255.255.192 | 172.30.0.193 – 172.30.0.254 | 172.30.0.255 |
| 40 Sales | 172.30.1.0/27 | 255.255.255.224 | 172.30.1.1 – 172.30.1.30 | 172.30.1.31 |
| 50 IT | 172.30.1.32/27 | 255.255.255.224 | 172.30.1.33 – 172.30.1.62 | 172.30.1.63 |
| 60 Operations | 172.30.1.64/27 | 255.255.255.224 | 172.30.1.65 – 172.30.1.94 | 172.30.1.95 |
| 99 Management | 172.30.1.96/28 | 255.255.255.240 | 172.30.1.97 – 172.30.1.110 | 172.30.1.111 |
| WAN 1 | 172.30.1.112/30 | 255.255.255.252 | 172.30.1.113 – 172.30.1.114 | 172.30.1.115 |
| WAN 2 | 172.30.1.116/30 | 255.255.255.252 | 172.30.1.117 – 172.30.1.118 | 172.30.1.119 |

### Host addressing

| Host | Switch / port | VLAN | IPv4 address | Default gateway |
| --- | --- | --- | --- | --- |
| PC1 | SW1 Fa0/1 | 10 | 172.30.0.2/25 | 172.30.0.1 |
| PC2 | SW1 Fa0/2 | 20 | 172.30.0.130/26 | 172.30.0.129 |
| PC3 | SW2 Fa0/1 | 30 | 172.30.0.194/26 | 172.30.0.193 |
| PC4 | SW2 Fa0/2 | 40 | 172.30.1.2/27 | 172.30.1.1 |
| PC5 | SW2 Fa0/3 | 99 | 172.30.1.98/28 | 172.30.1.97 |
| PC6 | MSW1 Fa0/1 | 50 | 172.30.1.34/27 | 172.30.1.33 |
| PC7 | MSW1 Fa0/2 | 60 | 172.30.1.66/27 | 172.30.1.65 |
| PC8 | SW3 Fa0/1* | 50 | 172.30.1.62/27 | 172.30.1.33 |
| PC9 | SW3 Fa0/2* | 60 | 172.30.1.94/27 | 172.30.1.65 |

\* SW3 host-facing port numbers are reference assignments; the successful same-VLAN tests establish connectivity but the supplied SW3 screenshot verifies the uplink rather than its access-port list.

![IPv4 addressing on all nine hosts](../images/day18/lab03/LAB03-SVI-IPconfig.webp)

### 1. Traditional inter-VLAN routing — SW1 and R1

**SW1**

```ios
configure terminal
vlan 10
 name ENGINEERING
vlan 20
 name HR
interface fa0/1
 switchport mode access
 switchport access vlan 10
interface gi0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
interface gi0/2
 switchport mode access
 switchport access vlan 20
end
```

**R1**

```ios
configure terminal
interface gi0/0
 ip address 172.30.0.1 255.255.255.128
 no shutdown
interface gi0/1
 ip address 172.30.0.129 255.255.255.192
 no shutdown
interface gi0/2
 ip address 172.30.1.113 255.255.255.252
 no shutdown
exit
ip route 172.30.0.192 255.255.255.192 172.30.1.114
ip route 172.30.1.0 255.255.255.224 172.30.1.114
ip route 172.30.1.32 255.255.255.224 172.30.1.114
ip route 172.30.1.64 255.255.255.224 172.30.1.114
ip route 172.30.1.96 255.255.255.240 172.30.1.114
ip route 172.30.1.116 255.255.255.252 172.30.1.114
end
```

### 2. Router-on-a-stick — SW2 and R2

**SW2**

```ios
configure terminal
vlan 30
 name FINANCE
vlan 40
 name SALES
vlan 99
 name MANAGEMENT
interface fa0/1
 switchport mode access
 switchport access vlan 30
interface fa0/2
 switchport mode access
 switchport access vlan 40
interface fa0/3
 switchport mode access
 switchport access vlan 99
interface gi0/1
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 30,40,99
end
```

**R2 — native VLAN method 1 (subinterface)**

```ios
configure terminal
interface gi0/0
 no ip address
 no shutdown
interface gi0/0.30
 encapsulation dot1q 30
 ip address 172.30.0.193 255.255.255.192
interface gi0/0.40
 encapsulation dot1q 40
 ip address 172.30.1.1 255.255.255.224
interface gi0/0.99
 encapsulation dot1q 99 native
 ip address 172.30.1.97 255.255.255.240
interface gi0/1
 ip address 172.30.1.114 255.255.255.252
 no shutdown
interface gi0/2
 ip address 172.30.1.117 255.255.255.252
 no shutdown
exit
ip route 172.30.0.0 255.255.255.128 172.30.1.113
ip route 172.30.0.128 255.255.255.192 172.30.1.113
ip route 172.30.1.32 255.255.255.224 172.30.1.118
ip route 172.30.1.64 255.255.255.224 172.30.1.118
end
```

**R2 — native VLAN method 2 (physical interface)**

I removed the native VLAN subinterface and moved its IP address to the parent interface. The tagged subinterfaces for VLANs 30 and 40 remained in place.

```ios
configure terminal
no interface gi0/0.99
interface gi0/0
 ip address 172.30.1.97 255.255.255.240
 no shutdown
end
show ip interface brief
show ip route
```

![Native VLAN gateway moved from subinterface to physical interface](../images/day18/lab03/LAB03-SVI-R2-native-Vlan-meth2.webp)

The later static-route troubleshooting screenshot also confirms that 172.30.1.96/28 is directly connected through Gi0/0, consistent with method 2. The initial interface and route outputs confirm method 1; the precise original encapsulation command is reconstructed from the intended native VLAN configuration.

### 3. SVI-based inter-VLAN routing — MSW1 and SW3

**MSW1**

```ios
configure terminal
vlan 50
 name IT
vlan 60
 name OPERATIONS
interface fa0/1
 switchport mode access
 switchport access vlan 50
interface fa0/2
 switchport mode access
 switchport access vlan 60
interface gi0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 50,60
interface vlan 50
 ip address 172.30.1.33 255.255.255.224
 no shutdown
interface vlan 60
 ip address 172.30.1.65 255.255.255.224
 no shutdown
interface gi0/1
 no switchport
 ip address 172.30.1.118 255.255.255.252
 no shutdown
exit
ip routing
ip route 172.30.0.0 255.255.255.128 172.30.1.117
ip route 172.30.0.128 255.255.255.192 172.30.1.117
ip route 172.30.0.192 255.255.255.192 172.30.1.117
ip route 172.30.1.0 255.255.255.224 172.30.1.117
ip route 172.30.1.96 255.255.255.240 172.30.1.117
ip route 172.30.1.112 255.255.255.252 172.30.1.117
end
```

**SW3** (reference access-port assignments)

```ios
configure terminal
vlan 50
 name IT
vlan 60
 name OPERATIONS
interface fa0/1
 switchport mode access
 switchport access vlan 50
interface fa0/2
 switchport mode access
 switchport access vlan 60
interface gi0/1
 switchport mode trunk
 switchport trunk allowed vlan 50,60
end
```

### Layer 2 and Layer 3 verification

![SW1, MSW1 and SW2 VLANs, interface state and trunk status](../images/day18/lab03/LAB03-SVI-l2-verification.webp)

![R1, R2 and MSW1 routing tables and interface status](../images/day18/lab03/LAB03-SVI-IProute.webp)

All nine allocated networks have a reachable route in each Layer 3 device's routing table. There are 16 configured static routes in total: six on R1, four on R2 and six on MSW1.

| Device | Directly connected networks | Remote next hop(s) |
| --- | --- | --- |
| R1 | VLANs 10,20; WAN 1 | 172.30.1.114 |
| R2 | VLANs 30,40,99; WAN 1 and WAN 2 | R1: 172.30.1.113; MSW1: 172.30.1.118 |
| MSW1 | VLANs 50,60; WAN 2 | 172.30.1.117 |

No default route is required because all intended destinations are covered by connected or specific static routes.

### End-to-end connectivity

| Test | Observed result after retry where needed | Reply TTL |
| --- | --- | --- |
| PC6 → PC8 | 4 replies, same VLAN across trunk | 128 |
| PC7 → PC9 | 4/4, same VLAN across trunk | 128 |
| PC3 → PC5 | 4/4, ROAS inter-VLAN | 127 |
| PC4 → PC3 | 4/4, ROAS inter-VLAN | 127 |
| PC5 → PC2 | 4/4 through R2 and R1 | 126 |
| PC7 → PC4 | 4/4 through MSW1 and R2 | 126 |
| PC2 → PC8 | 4/4 through R1, R2 and MSW1 | 125 |

![Representative pings and traceroutes](../images/day18/lab03/LAB03-SVI-Final-Connectivity.webp)

Traceroute confirmed both the forward and reverse paths between the different parts of the topology:

```text
PC1 -> PC9
1  172.30.0.1     R1
2  172.30.1.114   R2
3  172.30.1.118   MSW1
4  172.30.1.94    PC9

PC6 -> PC1
1  172.30.1.33    MSW1
2  172.30.1.117   R2
3  172.30.1.113   R1
4  172.30.0.2     PC1

PC6 -> PC8
1  172.30.1.62    PC8 (same VLAN, no routed hop)
```

The first two traces are representative paths in opposite directions between the R1 and MSW1 parts of the network, not traces of the identical pair. The initial timeouts on several tests cleared on retry, consistent with address resolution during initial communication; no packet capture was taken to establish that cause.

### Troubleshooting 1 — Missing VLAN on a trunk

**Fault injection:** Remove VLAN 50 from the allowed list on both ends of the MSW1–SW3 trunk while leaving VLAN 60 allowed.

```ios
! MSW1
configure terminal
interface gi0/2
 switchport trunk allowed vlan 60
end

! SW3
configure terminal
interface gi0/1
 switchport trunk allowed vlan 60
end
```

| Test | With VLAN 50 removed | After restoration |
| --- | --- | --- |
| PC1 → PC8 | Failed, 100% loss | Four replies; TTL 125 |
| PC6 → PC8 | Failed, 100% loss | 4/4; TTL 128 |
| PC7 → PC9 | 4/4; TTL 128 | Remained reachable |
| PC1 → PC9 | 4/4; TTL 125 | VLAN 60 path unaffected |

**Diagnosis:** The Layer 2 trunk no longer transports VLAN 50 frames. PC8 therefore loses reachability even though the physical trunk is active and VLAN 60 still works. The local SVI need not go down when a VLAN is removed from a trunk if another active forwarding port remains in that VLAN.

**Fix:** On MSW1 Gi0/2 and SW3 Gi0/1:

```ios
switchport trunk allowed vlan 50,60
do show interfaces trunk
```

Verify VLANs 50 and 60 are allowed, active and forwarding after convergence. The restored ping results confirm recovery.

![Trunk restriction, selective connectivity loss and restored pings](../images/day18/lab03/LAB03-SVI-Troubleshooting1.webp)

### Troubleshooting 2 — Missing static route on R2

**Fault injection:** Remove the route to VLAN 60 on R2.

```ios
configure terminal
no ip route 172.30.1.64 255.255.255.224 172.30.1.118
do show ip route
```

| Test | Missing route | After restoration |
| --- | --- | --- |
| PC1 → PC9 | 100% loss; destination host unreachable from R2 | 4/4; TTL 125 |
| PC3 → PC7 | 100% loss; unreachable/timeouts | 4/4; TTL 126 |
| PC6 → PC7 | 4/4; TTL 127 | 4/4; TTL 127 |
| PC7 → PC9 | 4/4; TTL 128 | 4/4; TTL 128 |

**Diagnosis:** R2 no longer has a route to 172.30.1.64/27. Traffic reaching R2 for that subnet cannot be forwarded, even though VLAN 60 still functions locally. PC6 and PC7 communicate via MSW1, and PC7 and PC9 communicate through Layer 2 switching; neither local path depends on the deleted route on R2.

**Fix:**

```ios
ip route 172.30.1.64 255.255.255.224 172.30.1.118
do show ip route
end
```

The route reappeared as a static entry and affected remote connectivity recovered.

![Removed and restored R2 static route with negative and positive ping tests](../images/day18/lab03/LAB03-SVI-Troubleshoot2.webp)

**Outcome:** Both faults were isolated and corrected. The evidence demonstrates selective Layer 2 and Layer 3 failures rather than merely establishing that a ping works.

---

## Key takeaways

| Routing method | Gateway location | Link to switch | Trade-off |
| --- | --- | --- | --- |
| Traditional | Router physical interface per VLAN | Access links | Uses a separate router port for each VLAN |
| ROAS | Router subinterfaces (or parent for native VLAN) | 802.1Q trunk | Multiple VLANs share one physical link |
| Multilayer switching | SVIs on Layer 3 switch | Access/trunk ports; routed uplinks as needed | Enables routing within the switch |

- A VLAN is a Layer 2 broadcast domain. A subnet is a Layer 3 addressing boundary; the design assigns one subnet to each VLAN.
- `switchport mode access` defines port mode; `switchport access vlan` assigns its access VLAN.
- A trunk's allowed list controls which VLANs it carries. A native VLAN is untagged by default on 802.1Q trunks and must match at the two ends.
- A routed switch port uses `no switchport` and an IP address rather than access/trunk configuration.
- An enabled SVI normally needs its VLAN to exist and at least one associated Layer 2 port to be operational and forwarding. Global `ip routing` enables IP forwarding on the multilayer switch.
- Connected routes appear automatically when applicable interfaces are operational. Static routes are required here for remote networks, including the return path.
- Packet Tracer PC replies in these labs start at TTL 128; each routed hop reduces the reply TTL by one. TTL comparisons assume the same initial TTL. A Layer 2 switch does not decrement it.
- VLAN 99 as a native management VLAN is a deliberate lab exercise, not a recommendation to carry management traffic untagged in production.

### Troubleshooting checklist

1. Inspect cable and interface state: `show ip interface brief`, `show interfaces status`.
2. Verify access VLAN membership: `show vlan brief`.
3. Check trunk allowed VLANs, native VLAN and forwarding state: `show interfaces trunk`.
4. Verify host address, mask and gateway: `ipconfig`.
5. Check SVI status and IP routing, then inspect connected/static routes: `show ip route`.
6. Use `ping` and `tracert` to isolate the affected layer or hop; retest after fixing the fault.
7. Save the final device configuration: `copy running-config startup-config`.

### Completion

- Lab 1: basic SVI routing verified.
- Lab 2: trunk extension, routed uplink, static routes and disabled-routing recovery verified.
- Lab 3: VLSM, three routing methods, representative end-to-end connectivity and both injected faults verified.

All screenshots are original Packet Tracer evidence. This note records demonstrated behavior; it does not claim that every possible host pair was tested or that startup configuration persistence was independently verified on every device.

**Next:** DTP and VTP, followed by STP.

[GitHub profile](https://github.com/jagdishpoudel) · [Portfolio](https://jagdishpoudel.com)
