# 🌐 VLANs (Part 2) - Trunking and ROAS

## 🎯 Objectives

- Understand trunk ports and VLAN tagging.
- Understand IEEE 802.1Q encapsulation.
- Learn VLAN ranges and native VLANs.
- Configure and verify trunk ports.
- Understand and configure Router on a Stick (ROAS).

---

# 📖 VLAN Trunking

## 🔹 Trunk Ports

A trunk port carries traffic from multiple VLANs over a single physical interface while maintaining their logical separation.

Without trunks, each VLAN requires a separate physical connection between network devices.

```text
SW1 ======== TRUNK ======== SW2
          VLAN 10,20,30
```

### Benefits

- Reduces physical connections.
- Saves switch and router interfaces.
- Improves scalability.
- Allows VLANs to extend across multiple switches.

| Access Port | Trunk Port |
|-------------|------------|
| Single data VLAN | Multiple VLANs |
| Normally untagged | Normally tagged |
| Connects end hosts | Connects network devices |

---

## 🔹 VLAN Tagging

VLAN tagging identifies which VLAN an Ethernet frame belongs to when travelling over a trunk link.

```text
PC1 → SW1 → SW2 → PC2
     Untagged
           Tagged
                 Untagged
```

- The sending switch adds the VLAN tag.
- The receiving switch identifies the VLAN using the tag.
- The tag is removed before forwarding through an ordinary access port.

Trunking transports multiple VLANs but does not perform inter-VLAN routing.

---

## 🔹 VLAN Tagging Protocols

| ISL | IEEE 802.1Q |
|-----|-------------|
| Cisco proprietary | Industry standard |
| Legacy protocol | Modern protocol |
| No native VLAN | Supports native VLAN |

IEEE 802.1Q (Dot1Q) is the primary trunking protocol used in modern networks and required for CCNA.

---

## 🔹 IEEE 802.1Q Encapsulation

802.1Q inserts a **4-byte (32-bit)** tag between the Source MAC and Type/Length fields of an Ethernet frame.

```text
Destination MAC | Source MAC | 802.1Q | Type | Payload | FCS
```

### 802.1Q Tag Structure

```text
+---------+--------+-------+---------+
|  TPID   |  PCP   |  DEI  |   VID   |
| 16 bits | 3 bits | 1 bit | 12 bits |
+---------+--------+-------+---------+
          |--------- TCI -----------|
```

| Field | Full Name | Size | Purpose |
|-------|-----------|------|---------|
| TPID | Tag Protocol Identifier | 16 bits | Identifies tagged frames using `0x8100` |
| PCP | Priority Code Point | 3 bits | Traffic prioritization (CoS) |
| DEI | Drop Eligible Indicator | 1 bit | Indicates drop eligibility during congestion |
| VID | VLAN Identifier | 12 bits | Identifies VLAN membership |

The PCP, DEI, and VID together form the **TCI (Tag Control Information)** field.

---

## 🔹 VLAN Ranges

The VID field contains 12 bits.

```text
2^12 = 4096 possible values
4096 - 2 = 4094 assignable VLAN IDs
```

| VLAN ID | Description |
|---------|-------------|
| 0 | Reserved |
| 1 | Default VLAN |
| 2–1001 | Configurable normal-range VLANs |
| 1002–1005 | Reserved legacy VLANs |
| 1006–4094 | Extended-range VLANs |
| 4095 | Reserved |

- Normal range: 1–1005
- Extended range: 1006–4094
- Some older switches do not support extended-range VLANs.

---

## 🔹 Native VLAN

The native VLAN is a feature of IEEE 802.1Q.

Frames belonging to the native VLAN are transmitted untagged by default over a trunk link.

When a switch receives an untagged frame on a trunk, it associates the frame with its configured native VLAN.

- Default native VLAN: VLAN 1
- Configured per interface.
- Must match on both ends of a trunk.
- Using an unused VLAN as the native VLAN is recommended for security.

### Example

Native VLAN: 10

| VLAN | Frame |
|------|-------|
| 10 | Untagged |
| 20 | Tagged |
| 30 | Tagged |

---

## 🔹 Native VLAN Mismatch

A native VLAN mismatch occurs when both ends of a trunk use different native VLANs.

```text
SW1 ================= SW2
Native VLAN 10        Native VLAN 30
```

If SW1 sends an untagged VLAN 10 frame, SW2 incorrectly associates it with VLAN 30.

This can cause:

- Communication failures.
- Incorrect VLAN classification.
- Security risks.

Always configure matching native VLANs.

---

# 📖 Trunk Configuration

## 🔹 Configure a Trunk Port

```cisco
interface g0/0
 switchport mode trunk
```

On older switches supporting both ISL and 802.1Q, the encapsulation type must be configured first.

```cisco
interface g0/0
 switchport trunk encapsulation dot1q
 switchport mode trunk
```

Modern switches supporting only 802.1Q do not require the encapsulation command.

---

## 🔹 Allowed VLANs

By default, all VLANs (1–4094) are allowed on a trunk.

Restricting allowed VLANs improves security and reduces unnecessary traffic.

```cisco
switchport trunk allowed vlan 10,30
```

This replaces the existing allowed VLAN list.

### Modifying Allowed VLANs

| Command | Purpose |
|---------|---------|
| `switchport trunk allowed vlan 10,30` | Replace existing list |
| `switchport trunk allowed vlan add 20` | Add VLAN 20 |
| `switchport trunk allowed vlan remove 20` | Remove VLAN 20 |
| `switchport trunk allowed vlan all` | Allow all VLANs |
| `switchport trunk allowed vlan except 10` | Allow all except VLAN 10 |
| `switchport trunk allowed vlan none` | Disallow all VLANs |

Remember to use `add` when adding a VLAN without replacing the existing list.

---

## 🔹 Configure Native VLAN

```cisco
interface g0/0
 switchport trunk native vlan 1001
```

VLAN 1001 is now the native VLAN.

The native VLAN configuration does not automatically add the VLAN to a restricted allowed VLAN list.

---

## 🔹 Complete Trunk Configuration

```cisco
interface g0/0
 switchport mode trunk
 switchport trunk allowed vlan 10,30
 switchport trunk native vlan 1001
```

Configure the other end of the trunk with matching settings.

---

## 🔹 Verify Trunk Configuration

```cisco
show interfaces trunk
```

Displays:

- Trunk interfaces.
- Trunk mode and encapsulation.
- Operational status.
- Native VLAN.
- Allowed VLANs.
- Allowed and active VLANs.
- VLANs in STP forwarding state and not pruned.

A VLAN must exist locally and be allowed on the trunk to appear in the allowed and active list.

| Command | Purpose |
|---------|---------|
| `show vlan brief` | Verify VLANs and access ports |
| `show interfaces trunk` | Verify trunk ports |

Trunk ports are not listed as access ports in `show vlan brief`.

---

# 📖 Router on a Stick (ROAS)

## 🔹 What is ROAS?

Router on a Stick is a method of inter-VLAN routing that uses multiple logical subinterfaces on a single physical router interface.

Each subinterface is associated with a VLAN and assigned an IP address that acts as its default gateway.

```text
             R1
       G0/0.10 - VLAN 10
       G0/0.20 - VLAN 20
       G0/0.30 - VLAN 30
              |
            G0/0
              |
            Trunk
              |
             SW1
```

This eliminates the need for a separate physical router interface for each VLAN.

---

## 🔹 Router Subinterfaces

Subinterfaces are logical interfaces created on a physical router interface.

```text
Physical Interface: G0/0

Subinterfaces:
G0/0.10
G0/0.20
G0/0.30
```

The subinterface number does not have to match the VLAN ID, but matching them is recommended.

The `encapsulation dot1q` command determines the actual VLAN association.

---

## 🔹 IP Addressing

| VLAN | Department | Subnet | Default Gateway |
|------|------------|--------|-----------------|
| 10 | Engineering | 192.168.1.0/26 | 192.168.1.62 |
| 20 | HR | 192.168.1.64/26 | 192.168.1.126 |
| 30 | Sales | 192.168.1.128/26 | 192.168.1.190 |

The last usable IP address of each subnet is used as the default gateway in this example.

---

## 🔹 ROAS Configuration

### Switch Configuration

```cisco
interface g0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 switchport trunk native vlan 1001
```

### Router Configuration

```cisco
interface g0/0
 no shutdown
exit

interface g0/0.10
 encapsulation dot1q 10
 ip address 192.168.1.62 255.255.255.192
exit

interface g0/0.20
 encapsulation dot1q 20
 ip address 192.168.1.126 255.255.255.192
exit

interface g0/0.30
 encapsulation dot1q 30
 ip address 192.168.1.190 255.255.255.192
exit
```

### Important Points

- Enable the physical interface using `no shutdown`.
- The physical interface does not require an IP address in this configuration.
- Assign IP addresses to the subinterfaces.
- Configure the VLAN ID using `encapsulation dot1q`.
- The switch interface operates as a regular trunk.
- The unused native VLAN does not require a router subinterface.

---

## 🔹 How ROAS Works

Example: PC1 in VLAN 10 communicates with PC2 in VLAN 30.

```text
PC1 → SW2 → R1 → SW2 → SW1 → PC2
```

1. PC1 sends the frame to its default gateway.
2. SW2 adds the VLAN 10 tag and forwards it to R1.
3. R1 identifies the incoming subinterface as G0/0.10.
4. R1 checks its routing table.
5. R1 routes the packet through G0/0.30.
6. R1 creates a new Ethernet frame with a VLAN 30 tag.
7. The switches forward the frame within VLAN 30.
8. The VLAN tag is removed before delivery to PC2.

| Connection | VLAN Tag |
|------------|----------|
| PC1 → SW2 | Untagged |
| SW2 → R1 | VLAN 10 |
| R1 → SW2 | VLAN 30 |
| SW2 → SW1 | VLAN 30 |
| SW1 → PC2 | Untagged |

The source and destination IP addresses remain unchanged, while the router rebuilds the Ethernet frame and decrements the TTL.

---

## 🔹 Verify ROAS

```cisco
show ip interface brief
show ip route
```

The router automatically installs connected (C) and local (L) routes for operational subinterfaces.

No static routes are required between directly connected VLAN subnets.

---

# 📝 Summary

- Trunk ports carry multiple VLANs over one physical connection.
- IEEE 802.1Q identifies VLAN membership using a 4-byte tag.
- TPID = 16 bits (`0x8100`).
- PCP = 3 bits, used for CoS.
- DEI = 1 bit, used for drop eligibility.
- VID = 12 bits, identifies the VLAN.
- Assignable VLAN IDs range from 1–4094.
- Native VLAN traffic is untagged by default.
- Default native VLAN is VLAN 1.
- Native VLAN configurations must match.
- All VLANs are allowed on trunks by default.
- Use `show interfaces trunk` to verify trunks.
- ROAS provides inter-VLAN routing using router subinterfaces.
- Each subinterface requires VLAN encapsulation and an IP address.
- Trunking operates at Layer 2; routing operates at Layer 3.

---

## 📚 Reference

Jeremy's IT Lab – CCNA 200-301
Day 17: VLANs (Part 2)