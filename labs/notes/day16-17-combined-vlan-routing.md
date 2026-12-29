# 🌐 Days 16–17: Combined VLAN, Trunking and Inter-VLAN Routing Lab

## 🎯 Objectives

- Design a VLSM addressing scheme and configure eight hosts.
- Configure access VLANs, traditional inter-VLAN routing and an 802.1Q trunk.
- Implement both native VLAN methods using router-on-a-stick (ROAS).
- Configure bidirectional static routing and verify connectivity.
- Diagnose physical cabling and Layer 3 routing faults.

## 📖 1. Network topology

Two Cisco 2911 routers, two Cisco 2960 switches and eight PCs were used in Packet Tracer. R1 uses separate physical interfaces for VLANs 10 and 20; R2 uses a single trunk for VLANs 30, 40 and 99. The routers are connected through a /30 WAN link.

![Topology](../images/day16-17-topology.webp)

## 🧮 2. VLSM addressing

Parent network: `172.20.10.0/24`.

| VLAN / network | Hosts required | Network/CIDR | Mask | First usable | Last usable | Broadcast |
|---|---:|---|---|---|---|---|
| 10 Engineering | 60 | 172.20.10.0/26 | 255.255.255.192 | 172.20.10.1 | 172.20.10.62 | 172.20.10.63 |
| 20 HR | 50 | 172.20.10.64/26 | 255.255.255.192 | 172.20.10.65 | 172.20.10.126 | 172.20.10.127 |
| 30 Finance | 25 | 172.20.10.128/27 | 255.255.255.224 | 172.20.10.129 | 172.20.10.158 | 172.20.10.159 |
| 40 Sales | 20 | 172.20.10.160/27 | 255.255.255.224 | 172.20.10.161 | 172.20.10.190 | 172.20.10.191 |
| 99 Management | 10 | 172.20.10.192/28 | 255.255.255.240 | 172.20.10.193 | 172.20.10.206 | 172.20.10.207 |
| WAN | 2 | 172.20.10.208/30 | 255.255.255.252 | 172.20.10.209 | 172.20.10.210 | 172.20.10.211 |

All subnets are non-overlapping; 44 addresses (.212–.255) remain unallocated.

### PC addressing

| PC | VLAN | IPv4 address | Prefix | Default gateway |
|---|---:|---|---|---|
| PC1 | 10 | 172.20.10.2 | /26 | 172.20.10.1 |
| PC2 | 10 | 172.20.10.62 | /26 | 172.20.10.1 |
| PC3 | 20 | 172.20.10.66 | /26 | 172.20.10.65 |
| PC4 | 20 | 172.20.10.126 | /26 | 172.20.10.65 |
| PC5 | 30 | 172.20.10.130 | /27 | 172.20.10.129 |
| PC6 | 40 | 172.20.10.162 | /27 | 172.20.10.161 |
| PC7 | 99 | 172.20.10.194 | /28 | 172.20.10.193 |
| PC8 | 99 | 172.20.10.206 | /28 | 172.20.10.193 |

![Pc Addressing](../images/day16-17-pc-addressing.webp)

## 🔌 3. VLANs and access ports

| Switch | VLAN | Ports |
|---|---:|---|
| SW1 | 10 | Fa0/1–2, Gi0/1 |
| SW1 | 20 | Fa0/3–4, Gi0/2 |
| SW2 | 30 | Fa0/1 |
| SW2 | 40 | Fa0/2 |
| SW2 | 99 | Fa0/3–4 |

The following IOS snippets reconstruct the intended configuration from the verified outputs; they are not verbatim configuration exports. VLAN 30's name was misspelled in the screenshot, but its VLAN ID was correct.

**SW1**
```cisco
vlan 10
 name ENGINEERING
vlan 20
 name HR
interface range fa0/1 - 2
 switchport mode access
 switchport access vlan 10
interface range fa0/3 - 4
 switchport mode access
 switchport access vlan 20
interface gi0/1
 switchport mode access
 switchport access vlan 10
interface gi0/2
 switchport mode access
 switchport access vlan 20
```

**SW2**
```cisco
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
interface range fa0/3 - 4
 switchport mode access
 switchport access vlan 99
```

`show vlan brief` verified the assignments. PC1→PC2, PC3→PC4 and PC7→PC8 each achieved 4/4 replies after correction, with TTL 128.

![Access Vlans](../images/day16-17-access-vlans.webp)

## 🔀 4. Traditional inter-VLAN routing (R1)

```cisco
interface gi0/0
 ip address 172.20.10.1 255.255.255.192
 no shutdown
interface gi0/1
 ip address 172.20.10.65 255.255.255.192
 no shutdown
interface gi0/2
 ip address 172.20.10.209 255.255.255.252
 no shutdown
```

All three interfaces reached up/up. The routing table contained three connected and three local routes before static routing. PC1→PC4 and PC3→PC2 achieved 4/4 replies with TTL 127 after repeat testing.

![R1 Routing](../images/day16-17-r1-routing.webp)

## 🏷️ 5. Trunking and ROAS (R2)

SW2 Gi0/1 connects to R2 Gi0/0.

```cisco
interface gi0/1
 switchport mode trunk
 switchport trunk allowed vlan 30,40,99
 switchport trunk native vlan 99
```

`show interfaces trunk` confirmed 802.1Q, native VLAN 99, and VLANs 30, 40 and 99 allowed, active and forwarding.

![Trunk Roas](../images/day16-17-trunk-roas.webp)

### Native VLAN method 1: native subinterface

```cisco
interface gi0/0
 no ip address
 no shutdown
interface gi0/0.30
 encapsulation dot1Q 30
 ip address 172.20.10.129 255.255.255.224
interface gi0/0.40
 encapsulation dot1Q 40
 ip address 172.20.10.161 255.255.255.224
interface gi0/0.99
 encapsulation dot1Q 99 native
 ip address 172.20.10.193 255.255.255.240
interface gi0/1
 ip address 172.20.10.210 255.255.255.252
 no shutdown
```

![Native Method1](../images/day16-17-native-method1.webp)

### Native VLAN method 2: physical interface

```cisco
no interface gi0/0.99
interface gi0/0
 ip address 172.20.10.193 255.255.255.240
```

The tagged subinterfaces remain unchanged. VLAN 99 traffic is untagged on the trunk and handled by the physical interface. The native subinterface was removed before assigning the same subnet to the physical interface.

![Native Method2](../images/day16-17-native-method2.webp)

## 🛣️ 6. Static routing

**R1**
```cisco
ip route 172.20.10.128 255.255.255.224 172.20.10.210
ip route 172.20.10.160 255.255.255.224 172.20.10.210
ip route 172.20.10.192 255.255.255.240 172.20.10.210
```

**R2**
```cisco
ip route 172.20.10.0 255.255.255.192 172.20.10.209
ip route 172.20.10.64 255.255.255.192 172.20.10.209
```

Both routing tables showed the expected static routes with administrative distance 1 and metric 0.

![Static Routes](../images/day16-17-static-routes.webp)

## 📡 7. Connectivity verification

| Test | Final replies | Loss | Reply TTL |
|---|---:|---:|---:|
| PC1 → PC2 | 4/4 | 0% | 128 |
| PC3 → PC4 | 4/4 | 0% | 128 |
| PC7 → PC8 | 4/4 | 0% | 128 |
| PC1 → PC4 | 4/4 | 0% | 127 |
| PC3 → PC2 | 4/4 | 0% | 127 |
| PC5 → PC6 | 4/4 | 0% | 127 |
| PC7 → PC5 | 4/4 | 0% | 127 |
| PC7 → PC6 | 4/4 | 0% | 127 |
| PC1 → PC5 | 4/4 | 0% | 126 |
| PC1 → PC8 | 4/4 | 0% | 126 |
| PC3 → PC6 | 4/4 | 0% | 126 |
| PC8 → PC3 | 4/4 | 0% | 126 |
| PC7 → R2 gateway | 4/4 | 0% | 255 |

Initial timeouts occurred in several tests; subsequent tests recovered. ARP resolution is a possible explanation for initial isolated timeouts, not a confirmed cause.

PC8→PC3 traceroute: `172.20.10.193 → 172.20.10.209 → 172.20.10.66`. Two routers forward the packet. In this simulation PC replies start at TTL 128 and router replies at 255; TTL alone does not establish hop count without knowing the initial value.

![Connectivity](../images/day16-17-connectivity.webp)

## 🛠️ 8. Troubleshooting

### Incident 1: Incorrect PC cabling

PC7 was connected to Fa0/2 (VLAN 40), PC8 to Fa0/3 (VLAN 99), and PC6 to Fa0/4 (VLAN 99). PC7 and PC8 had addresses in the same IP subnet but different broadcast domains. PC7's ARP request for PC8 could not reach VLAN 99. Correcting the physical connections restored 4/4 replies from PC7 to PC8, compared with 100% loss before correction.

![Cabling Fault](../images/day16-17-cabling-fault.webp)

### Incident 2: Incorrect trunk uplink

R2 was connected to SW2 Fa0/5 instead of Gi0/1. The interface status showed Fa0/5 up/up and Gi0/1 down/down, and no operational trunk was listed. Moving the cable to Gi0/1 restored trunking and inter-VLAN connectivity.

![Trunk Fault](../images/day16-17-trunk-fault.png)

### Incident 3: Missing return route

The route to VLAN 10 was deliberately removed from R2:

```cisco
no ip route 172.20.10.0 255.255.255.192 172.20.10.209
```

The routing table no longer listed VLAN 10. PC1→PC8 timed out because the reply lacked a return path; PC5→VLAN 10 received destination host unreachable messages from R2 (and some timeouts). PC3 retained connectivity to remote hosts because the VLAN 20 route remained installed.

Restored the route:

```cisco
ip route 172.20.10.0 255.255.255.192 172.20.10.209
```

PC1→PC5 and PC5→PC1/PC2 subsequently achieved 4/4 replies. The restoration command and recovery pings are visible; a separate post-restoration routing table was not captured.

![Return Route Fault](../images/day16-17-return-route-fault.webp)

## 📝 Summary

This lab combined VLSM, access VLANs, traditional inter-VLAN routing, trunking, both native VLAN methods and static routing. The three troubleshooting incidents reinforced checking physical connections, VLAN membership and both forwarding and return routes. A host uses its IP address and mask to decide whether a destination is local; VLAN membership controls the Layer 2 broadcast domain.

**Final practical assessment: 100/100 (passing threshold: 85%).** The separate corrective assessment on ARP and VLAN isolation was completed at 10/10. Final configuration persistence was not independently verified. The Packet Tracer project is not included in this documentation package.
