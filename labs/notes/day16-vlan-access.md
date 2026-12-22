# 🌐 Day 16 Lab: VLAN Access Ports and Traditional Inter-VLAN Routing

## 🎯 Objectives

- Design an IPv4 addressing scheme using VLSM.
- Create VLANs and assign access ports.
- Implement traditional inter-VLAN routing using separate physical router interfaces.
- Configure static routes between two routers.
- Verify connectivity and troubleshoot VLAN membership errors.

## 📖 Network topology

The topology consists of two Cisco 2911 routers, two Cisco 2960 switches and six PCs. SW1 serves Engineering and HR, while SW2 serves Sales. Each VLAN connects to a dedicated physical router interface; no trunks or router subinterfaces are used.

![Packet Tracer topology](/images/day16-topology.png)

## 🧮 VLSM addressing

Parent network: `172.16.10.0/24`.

| Network | Hosts required | Network/CIDR | Subnet mask | Usable range | Broadcast |
|---|---:|---|---|---|---|
| Engineering | 100 | 172.16.10.0/25 | 255.255.255.128 | .1–.126 | 172.16.10.127 |
| HR | 50 | 172.16.10.128/26 | 255.255.255.192 | .129–.190 | 172.16.10.191 |
| Sales | 25 | 172.16.10.192/27 | 255.255.255.224 | .193–.222 | 172.16.10.223 |
| R1–R2 | 2 | 172.16.10.224/30 | 255.255.255.252 | .225–.226 | 172.16.10.227 |

All abbreviated addresses use the prefix `172.16.10`.

### PC addressing

| Device | VLAN | IP address | Prefix | Default gateway |
|---|---:|---|---|---|
| PC1 | 10 | 172.16.10.2 | /25 | 172.16.10.1 |
| PC2 | 10 | 172.16.10.3 | /25 | 172.16.10.1 |
| PC3 | 20 | 172.16.10.130 | /26 | 172.16.10.129 |
| PC4 | 20 | 172.16.10.131 | /26 | 172.16.10.129 |
| PC5 | 30 | 172.16.10.194 | /27 | 172.16.10.193 |
| PC6 | 30 | 172.16.10.195 | /27 | 172.16.10.193 |

![PC IP configuration](../images/day16-pc-ip-config.png)

## 🔌 VLAN and access port configuration

| Switch | VLAN | Name | Access ports |
|---|---:|---|---|
| SW1 | 10 | ENGINEERING | Fa0/1–2, Gi0/1 |
| SW1 | 20 | HR | Fa0/3–4, Gi0/2 |
| SW2 | 30 | SALES | Fa0/1–2, Gi0/1 |

The following commands reproduce the final functional configuration. Basic device security and hostname configuration are outside the scope of this lab.

### SW1

```cisco
configure terminal
vlan 10
 name ENGINEERING
vlan 20
 name HR
exit
interface range fa0/1 - 2
 switchport mode access
 switchport access vlan 10
exit
interface range fa0/3 - 4
 switchport mode access
 switchport access vlan 20
exit
interface g0/1
 switchport mode access
 switchport access vlan 10
exit
interface g0/2
 switchport mode access
 switchport access vlan 20
end
write memory
```

### SW2

```cisco
configure terminal
vlan 30
 name SALES
exit
interface range fa0/1 - 2
 switchport mode access
 switchport access vlan 30
exit
interface g0/1
 switchport mode access
 switchport access vlan 30
end
write memory
```
![Final VLAN assignment on SW1 and SW2](../images/day16-vlan-verification.png)


## 🛣️ Router configuration and static routing

### R1

```cisco
configure terminal
interface g0/0
 ip address 172.16.10.1 255.255.255.128
 no shutdown
exit
interface g0/1
 ip address 172.16.10.129 255.255.255.192
 no shutdown
exit
interface g0/2
 ip address 172.16.10.225 255.255.255.252
 no shutdown
exit
ip route 172.16.10.192 255.255.255.224 172.16.10.226
end
```

![R1 routing table and interface status](../images/day16-r1-routing.png)

### R2

```cisco
configure terminal
interface g0/0
 ip address 172.16.10.193 255.255.255.224
 no shutdown
exit
interface g0/1
 ip address 172.16.10.226 255.255.255.252
 no shutdown
exit
ip route 172.16.10.0 255.255.255.128 172.16.10.225
ip route 172.16.10.128 255.255.255.192 172.16.10.225
end
```

![R2 routing table and interface status](../images/day16-r2-routing.png)

R1 routes directly between Engineering and HR using connected routes. Static routes provide reachability to remote networks and the return path. The required router interfaces are up/up.

## 🔧 Troubleshooting

**Symptom:** Communication between VLANs and remote networks initially failed despite correct IP addressing and routing tables.

**Root cause:** Router-facing switchports remained in default VLAN 1. ARP broadcasts from the PCs could not reach their gateways because the ports belonged to different broadcast domains.

**Resolution:** Configured SW1 Gi0/1 in VLAN 10, SW1 Gi0/2 in VLAN 20 and SW2 Gi0/1 in VLAN 30, all in static access mode. Verified membership with `show vlan brief`.

**Lesson learned:** An operational physical interface does not guarantee correct Layer 2 connectivity. Router-facing access ports must belong to the appropriate VLAN in traditional inter-VLAN routing.

## ✅ Connectivity verification

| Source | Destination | Replies | Reply TTL | Result |
|---|---|---:|---:|---|
| PC1 | PC2 (.3) | 4/4 | 128 | Successful |
| PC1 | PC3 (.130) | 4/4 | 127 | Successful |
| PC1 | PC6 (.195) | 2/4 | 126 | Reachable; initial timeouts |

Traceroute from PC1 to PC6 completed through `172.16.10.1`, `172.16.10.226` and `172.16.10.195`.

![Ping and traceroute verification](../images/day16-ping-traceroute.png)

The reply TTL values are consistent with zero, one and two router hops respectively, assuming an initial TTL of 128. The initial remote ping timeouts may have resulted from ARP resolution; a repeat ping showing zero loss was not captured.

### Verification commands

```cisco
show vlan brief
show interfaces status
show ip interface brief
show ip route
```

PC verification: `ipconfig`, `ping`, `tracert`.

## 📝 Summary

This lab combines VLSM, VLAN segmentation, access port configuration, traditional inter-VLAN routing and static routing. End-to-end reachability was demonstrated, and an actual VLAN membership fault was diagnosed and corrected. A repeat remote ping is recommended to confirm zero packet loss.
