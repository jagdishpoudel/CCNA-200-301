# 🌐 VLANs (Part 1)

## 🎯 Objectives

- Understand LANs and broadcast domains.
- Understand what VLANs are and why they are needed.
- Learn the difference between Layer 2 and Layer 3 segmentation.
- Understand access ports and trunk ports.
- Configure and verify VLANs on Cisco switches.

---

# 📖 VLAN Fundamentals

## 🔹 LAN (Local Area Network)

A LAN is a network connecting devices within a limited geographical area, such as a home, office, or building.

In the context of Layer 2 networking, a LAN represents a single broadcast domain.

## 🔹 Broadcast Domain

A broadcast domain is a group of devices that can receive a broadcast frame sent by another device within that domain.

Broadcast MAC Address:

```text
FFFF.FFFF.FFFF
```

- Switches flood broadcast frames through all forwarding ports within the same VLAN, except the incoming port.
- Routers do not forward Layer 2 broadcast frames between networks.
- Each VLAN creates a separate broadcast domain.

---

## 🔹 VLAN (Virtual Local Area Network)

A VLAN logically divides a physical network into multiple independent Layer 2 networks.

VLANs allow devices connected to the same physical switch to belong to different broadcast domains without requiring separate physical switches.

VLAN membership is configured on a per-interface basis.

### Example

```text
                SW1
                 |
    +------------+------------+
    |            |            |
 VLAN 10      VLAN 20      VLAN 30
Engineering      HR         Sales
```

Although all departments are connected to the same physical switch, they belong to separate logical networks.

---

## 🔹 Purpose of VLANs

### Performance

Without VLANs, broadcast and unknown unicast frames can be flooded throughout the entire LAN.

VLANs limit flooding to their respective broadcast domains, reducing unnecessary network traffic.

### Security

VLANs logically isolate different groups of devices.

Communication between VLANs requires Layer 3 routing, where security policies such as ACLs and firewall rules can be applied.

### Flexibility

Multiple logical networks can share the same physical networking infrastructure without requiring separate switches for every department.

---

## 🔹 Subnetting vs VLANs

Subnetting separates networks at Layer 3, while VLANs separate networks at Layer 2.

| Feature | Subnetting | VLAN |
|---------|------------|------|
| OSI Layer | Layer 3 | Layer 2 |
| Addressing | IP address | VLAN ID |
| Segmentation | Logical IP networks | Broadcast domains |
| Configured on | Layer 3 devices and hosts | Switches |
| Separates Layer 2 broadcasts | No | Yes |

Creating different IP subnets alone does not prevent a Layer 2 switch from flooding broadcast frames between devices.

VLANs solve this problem by creating separate Layer 2 broadcast domains.

Typically, each VLAN is assigned its own IP subnet.

### Example

| Department | VLAN | Subnet |
|------------|------|--------|
| Engineering | 10 | 192.168.1.0/26 |
| HR | 20 | 192.168.1.64/26 |
| Sales | 30 | 192.168.1.128/26 |

---

## 🔹 Inter-VLAN Routing

A Layer 2 switch cannot directly forward traffic between different VLANs.

Communication between VLANs requires a Layer 3 device, such as a router or multilayer switch.

### Example

PC1:

```text
IP: 192.168.1.1/26
VLAN: 10
```

PC2:

```text
IP: 192.168.1.129/26
VLAN: 30
```

Traffic Path:

```text
PC1 → SW1 → R1 → SW1 → PC2
```

1. PC1 recognizes that PC2 belongs to a different subnet.
2. PC1 sends the frame to its default gateway.
3. SW1 forwards the frame to R1 through VLAN 10.
4. R1 routes the packet and creates a new Ethernet frame.
5. SW1 forwards the frame to PC2 through VLAN 30.

Even if two hosts have IP addresses in the same subnet, they cannot communicate directly at Layer 2 if they belong to different VLANs.

---

## 🔹 Access Ports and Trunk Ports

### Access Port

An access port belongs to a single data VLAN and typically connects to an end device.

Examples:

- PCs
- Printers
- Servers

### Trunk Port

A trunk port carries traffic belonging to multiple VLANs over a single physical connection.

| Access Port | Trunk Port |
|-------------|------------|
| Single data VLAN | Multiple VLANs |
| Typically connects end hosts | Typically connects network devices |
| Normally untagged traffic | Typically tagged traffic |

Trunk ports will be covered in VLANs Part 2.

---

## 🔹 Default VLANs

Cisco switches have five VLANs by default.

| VLAN ID | Name |
|---------|------|
| 1 | default |
| 1002 | fddi-default |
| 1003 | token-ring-default |
| 1004 | fddinet-default |
| 1005 | trnet-default |

- Switchports belong to VLAN 1 by default.
- VLANs 1002–1005 are reserved for legacy networking technologies.
- VLANs 1 and 1002–1005 cannot be deleted.

If VLANs 10, 20, and 30 are created, the switch will have eight VLANs in total.

---

## 🔹 VLAN Configuration

### Create and Name VLANs

```cisco
enable
configure terminal

vlan 10
 name ENGINEERING
exit

vlan 20
 name HR
exit

vlan 30
 name SALES
exit
```

The `vlan` command creates a VLAN or enters its configuration mode if it already exists.

The `name` command assigns a descriptive name to the VLAN.

### Assign Interfaces to VLANs

#### VLAN 10

```cisco
interface range g1/0 - 3
 switchport mode access
 switchport access vlan 10
exit
```

#### VLAN 20

```cisco
interface range g2/0 - 2
 switchport mode access
 switchport access vlan 20
exit
```

#### VLAN 30

```cisco
interface range g3/0 - 3
 switchport mode access
 switchport access vlan 30
exit
```

On the Cisco switch demonstrated in the lesson, assigning an interface to a nonexistent VLAN automatically creates that VLAN.

It is recommended to explicitly configure access mode rather than rely on automatic port negotiation.

---

## 🔹 VLAN Verification

```cisco
show vlan brief
```

From configuration mode:

```cisco
do show vlan brief
```

This command displays:

- VLAN ID
- VLAN name
- VLAN status
- Assigned access ports

### Important Commands

| Command | Purpose |
|---------|---------|
| `vlan 10` | Create or configure VLAN 10 |
| `name ENGINEERING` | Assign a VLAN name |
| `interface range` | Configure multiple interfaces |
| `switchport mode access` | Configure access mode |
| `switchport access vlan 10` | Assign a port to VLAN 10 |
| `show vlan brief` | Verify VLAN configuration |

---


# 📝 Summary

- A VLAN is a logical Layer 2 network.
- Each VLAN represents a separate broadcast domain.
- VLANs improve network performance, security, and flexibility.
- Subnetting provides Layer 3 segmentation.
- VLANs provide Layer 2 segmentation.
- Broadcast and unknown unicast traffic remain within their respective VLANs.
- Inter-VLAN communication requires Layer 3 routing.
- Access ports carry traffic for a single data VLAN.
- Trunk ports carry traffic for multiple VLANs.
- VLANs 1 and 1002–1005 exist by default and cannot be deleted.
- Use `show vlan brief` to verify VLAN configurations.