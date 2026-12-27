# 🌐 Day 17 – VLAN Trunks and Router-on-a-Stick

## 🎯 Objectives

- Allocate IPv4 subnets using VLSM.
- Configure access ports, 802.1Q trunks, allowed VLANs and native VLAN 99.
- Implement inter-VLAN routing using ROAS and compare both native VLAN methods.
- Verify connectivity and troubleshoot configuration errors.

## 📖 Network topology

One Cisco 2911 router, two 2960 switches and six PCs. Each switch has one PC in each VLAN. SW1 connects to R1 and SW2 through trunks.

![Topology](/images/day17-topology.png)

## IPv4 addressing and VLSM

Parent network: `192.168.50.0/24`.

| VLAN | Network | Mask | First usable | Last usable | Broadcast |
|---|---|---|---|---|---|
| 10 | 192.168.50.0/26 | 255.255.255.192 | .1 | .62 | .63 |
| 20 | 192.168.50.64/27 | 255.255.255.224 | .65 | .94 | .95 |
| 99 | 192.168.50.96/28 | 255.255.255.240 | .97 | .110 | .111 |

All abbreviated addresses share the prefix `192.168.50`.

| PC | Switch | Port | VLAN | IP/prefix | Intended gateway |
|---|---|---|---|---|---|
| PC1 | SW1 | Fa0/1 | 10 | 192.168.50.2/26 | 192.168.50.1 |
| PC2 | SW1 | Fa0/2 | 20 | 192.168.50.66/27 | 192.168.50.65 |
| PC3 | SW1 | Fa0/3 | 99 | 192.168.50.98/28 | 192.168.50.97 |
| PC4 | SW2 | Fa0/1 | 10 | 192.168.50.3/26 | 192.168.50.1 |
| PC5 | SW2 | Fa0/2 | 20 | 192.168.50.67/27 | 192.168.50.65 |
| PC6 | SW2 | Fa0/3 | 99 | 192.168.50.99/28 | 192.168.50.97 |

![PC addressing and initial tests](/images/day17-pc-ip-config.png)

## Switch configuration

The following commands reconstruct the functional configuration, rather than reproduce the exact CLI history. On both switches:

```cisco
configure terminal
vlan 10
vlan 20
vlan 99
interface fa0/1
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
interface fa0/3
 switchport mode access
 switchport access vlan 99
end
```

On SW1 configure Gi0/1 and Gi0/2; on SW2 configure Gi0/1. Apply the following settings to each of those ports:

```cisco
switchport mode trunk
switchport trunk allowed vlan 10,20,99
switchport trunk native vlan 99
```

Verification: `show vlan brief` and `show interfaces trunk`. All three trunks are operational with native VLAN 99 and VLANs 10, 20 and 99 allowed, active and forwarding.

![Switch verification](/images/day17-switch-trunks.png)

## Router-on-a-Stick

### Method 1 – Native VLAN subinterface

The following is a reference configuration for the first method, reported completed but not independently captured in the screenshots.

```cisco
configure terminal
interface g0/0
 no ip address
 no shutdown
interface g0/0.10
 encapsulation dot1q 10
 ip address 192.168.50.1 255.255.255.192
interface g0/0.20
 encapsulation dot1q 20
 ip address 192.168.50.65 255.255.255.224
interface g0/0.99
 encapsulation dot1q 99 native
 ip address 192.168.50.97 255.255.255.240
end
```

### Method 2 – Native VLAN on physical interface

Starting from method 1, remove the native subinterface before assigning its address to the physical interface. The tagged subinterfaces remain unchanged.

```cisco
configure terminal
no interface g0/0.99
interface g0/0
 ip address 192.168.50.97 255.255.255.240
 no shutdown
end
```

The routing table confirms connected and local routes for all three VLANs. VLANs 10 and 20 use subinterfaces; VLAN 99 uses G0/0. No static routes are needed because all three networks are directly connected.

![Router routing table](/images/day17-router-routing.png)

## Troubleshooting

| Fault | Cause | Resolution |
|---|---|---|
| PC5 incorrect default gateway | Its own address, 192.168.50.67, was configured as gateway | Set gateway to 192.168.50.65; correction reported, but supplied screenshots still show the old value |
| Native VLAN not configured consistently | Untagged traffic could be classified into the wrong VLAN or fail to reach the native gateway | Configure native VLAN 99 on all participating switch trunks; verified in trunk output |

## Connectivity verification

| Test | Replies | Reply TTL |
|---|---|---|
| PC1 → PC4 | 4/4 | 128 |
| PC2 → PC5 (initial capture) | 4/4 | 128 |
| PC3 → PC6 | 4/4 | 128 |
| PC1 → PC2 (later capture) | 4/4 | 127 |
| PC2 → PC4 | 3/4 | 127 |
| PC2 → PC6 | 4/4 | 127 |
| PC3 → PC2 | 4/4 | 127 |
| PC4 → PC5 | 4/4 | 127 |
| PC6 → PC1 (later capture) | 4/4 | 127 |

Traceroute from PC1 to PC2 shows gateway 192.168.50.1 followed by destination 192.168.50.66. PC6 to PC1 shows gateway 192.168.50.97 followed by destination 192.168.50.2. Same-VLAN replies retain TTL 128; routed replies show TTL 127. Initial timeouts may be caused by ARP, but this is not conclusively established.

![Ping and traceroute results](/images/day17-connectivity.png)

## 📝 Summary

The lab demonstrates VLAN extension across switches, tagged and native VLAN traffic, and inter-VLAN routing using a single physical router link. The final routing table verifies native VLAN method 2. Both troubleshooting scenarios were addressed during the lab; a fresh PC5 `ipconfig` and remote ping are needed to independently verify its gateway correction. Basic device administration is outside the scope of this lab.
