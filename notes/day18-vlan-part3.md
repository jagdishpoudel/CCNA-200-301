# 🌐 VLANs (Part 3) - Native VLANs and Multilayer Switching

## 🎯 Objectives

- Configure native VLANs on routers.
- Understand tagged and untagged Ethernet frames.
- Understand Layer 3 (multilayer) switches.
- Configure Switch Virtual Interfaces (SVIs).
- Configure Layer 3 routed ports.
- Perform inter-VLAN routing using multilayer switches.

---

# 📖 Main Section

## 🔹 Native VLAN (Review)

The native VLAN is a feature of IEEE 802.1Q trunking that allows frames belonging to a specific VLAN to travel untagged over a trunk link by default.

- Default native VLAN is VLAN 1.
- Native VLAN is configured per trunk interface.
- Both ends of a trunk should have matching native VLANs.
- Using an unused VLAN as the native VLAN is recommended for security.

### Switch Configuration

```cisco
interface g0/1
 switchport mode trunk
 switchport trunk native vlan 10
```

VLAN 10 traffic will now be transmitted untagged by default.

---

## 🔹 Native VLAN Configuration on a Router

There are two methods of configuring a native VLAN when using Router on a Stick (ROAS).

### Method 1: Using a Subinterface

```cisco
interface g0/0.10
 encapsulation dot1q 10 native
 ip address 192.168.1.62 255.255.255.192
```

The `native` keyword tells the router to:

- Associate incoming untagged frames with VLAN 10.
- Transmit VLAN 10 frames without an 802.1Q tag.

### Method 2: Using the Physical Interface

Instead of using a subinterface, assign the native VLAN's IP address directly to the physical interface.

```cisco
no interface g0/0.10

interface g0/0
 ip address 192.168.1.62 255.255.255.192
 no shutdown
```

Other VLANs continue using their respective tagged subinterfaces.

| Method | Interface | Encapsulation |
|--------|-----------|---------------|
| Method 1 | Subinterface | `encapsulation dot1q 10 native` |
| Method 2 | Physical interface | Not required |

Both methods achieve the same native VLAN functionality in this topology. Use one method, not both.

---

## 🔹 Tagged and Untagged Frames

### Tagged Frames

A tagged Ethernet frame contains a 4-byte IEEE 802.1Q tag that identifies its VLAN membership.

```text
Destination MAC | Source MAC | 802.1Q | Type | Data | FCS
```

### Untagged Frames

An untagged Ethernet frame does not contain an 802.1Q tag.

```text
Destination MAC | Source MAC | Type | Data | FCS
```

| Feature | Tagged | Untagged |
|---------|--------|----------|
| 802.1Q tag | Present | Absent |
| Additional overhead | 4 bytes | None |
| VLAN identification | VLAN ID in tag | Port configuration |
| Common usage | Trunk ports | Access ports and native VLAN |

### Wireshark Analysis

Assume VLAN 10 is the native VLAN and VLAN 20 is a regular VLAN.

When a VLAN 20 host sends a ping to a VLAN 10 host through ROAS:

```text
PC1 → SW2 → R1 → SW2 → PC2
VLAN20                 VLAN10
```

| Connection | VLAN | Frame |
|------------|------|-------|
| PC1 → SW2 | 20 | Untagged |
| SW2 → R1 | 20 | Tagged |
| R1 → SW2 | 10 | Untagged |
| SW2 → PC2 | 10 | Untagged |

In Wireshark, the tagged frame contains:

| Field | Value |
|-------|-------|
| TPID | 0x8100 |
| PCP | 0 |
| DEI | 0 |
| VID | 20 |
| EtherType | 0x0800 (IPv4) |

The untagged frame does not contain these 802.1Q fields.

The router rebuilds the Ethernet frame when routing between VLANs.

---

## 🔹 Layer 3 Switch (Multilayer Switch)

A multilayer switch is a network device capable of performing both Layer 2 switching and Layer 3 routing.

It combines the functionality of a switch and a router.

### Capabilities

- Forward frames using MAC addresses.
- Route packets using IP addresses.
- Maintain MAC address and routing tables.
- Configure static and supported dynamic routes.
- Configure Layer 3 routed ports.
- Create Switch Virtual Interfaces (SVIs).
- Perform inter-VLAN routing.

| Feature | Layer 2 Switch | Layer 3 Switch |
|---------|----------------|----------------|
| Layer 2 switching | Yes | Yes |
| Layer 3 routing | No | Yes |
| MAC address table | Yes | Yes |
| Routing table | No | Yes |
| Routed ports | No | Yes |
| Inter-VLAN routing | No | Yes |

A Layer 2 switch can have an IP address for management purposes, but it cannot perform inter-VLAN routing.

---

## 🔹 Methods of Inter-VLAN Routing

| Method | Description | Limitation |
|--------|-------------|------------|
| Traditional routing | Separate router interface for each VLAN | Requires many interfaces |
| Router on a Stick | One trunk with multiple subinterfaces | Potential link bottleneck |
| Multilayer switching | Routing using SVIs | Requires a Layer 3 capable switch |

Multilayer switching is generally preferred in larger LANs because inter-VLAN traffic can be routed directly within the switch, often using hardware-based forwarding.

### ROAS vs Multilayer Switching

```text
ROAS:

PC1 → SW1 → R1 → SW1 → PC2

Multilayer Switching:

PC1 → Layer 3 Switch → PC2
```

A multilayer switch eliminates the need to send local inter-VLAN traffic to an external router.

---

## 🔹 Switch Virtual Interface (SVI)

An SVI is a logical Layer 3 interface associated with a VLAN.

It is not a physical interface.

Each SVI can be assigned an IP address that acts as the default gateway for devices within its VLAN.

### Example

| VLAN | Subnet | SVI | Default Gateway |
|------|--------|-----|-----------------|
| 10 | 192.168.1.0/26 | VLAN10 | 192.168.1.62 |
| 20 | 192.168.1.64/26 | VLAN20 | 192.168.1.126 |
| 30 | 192.168.1.128/26 | VLAN30 | 192.168.1.190 |

```text
       Layer 3 Switch
    +-------------------+
    | SVI 10            |
    | SVI 20            |
    | SVI 30            |
    | Routing Table     |
    +-------------------+
        |     |     |
      VLAN10 VLAN20 VLAN30
```

Hosts use the IP address of their respective SVI as their default gateway.

---

## 🔹 Configuring Inter-VLAN Routing Using SVIs

### Step 1: Enable IP Routing

```cisco
configure terminal
ip routing
```

The `ip routing` command enables Layer 3 routing on the multilayer switch.

Without IP routing enabled, the switch cannot perform inter-VLAN routing.

### Step 2: Create VLANs

```cisco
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

### Step 3: Configure SVIs

```cisco
interface vlan 10
 ip address 192.168.1.62 255.255.255.192
 no shutdown
exit

interface vlan 20
 ip address 192.168.1.126 255.255.255.192
 no shutdown
exit

interface vlan 30
 ip address 192.168.1.190 255.255.255.192
 no shutdown
exit
```

The switch automatically installs connected and local routes when the SVIs become operational.

Existing access and trunk ports must also be correctly configured for their respective VLANs.

---

## 🔹 Requirements for an SVI to Become Up/Up

An SVI must satisfy four conditions to become operational:

1. The associated VLAN must exist on the switch.
2. At least one operational access port or trunk port must carry the VLAN and be in the STP forwarding state.
3. The VLAN itself must be active and not shutdown.
4. The SVI must not be administratively shutdown.

### Important

Creating an SVI does not automatically create its associated VLAN.

For example:

```cisco
interface vlan 40
 ip address 40.40.40.40 255.255.255.0
 no shutdown
```

If VLAN 40 does not exist, the SVI will remain down.

Create the VLAN and ensure the remaining operational requirements are satisfied.

```cisco
vlan 40
```

An active trunk carrying VLAN 40 can satisfy the port requirement even if no end hosts are directly connected to that VLAN.

---

## 🔹 Routed Ports

A routed port is a physical interface on a multilayer switch configured to operate as a Layer 3 interface instead of a Layer 2 switchport.

It behaves like a regular router interface.

- Does not belong to an access VLAN.
- Does not operate as a Layer 2 trunk.
- Can be assigned an IP address.
- Commonly connects routers and multilayer switches.

### Convert a Switchport into a Routed Port

```cisco
interface g0/1
 no switchport
 ip address 192.168.1.193 255.255.255.252
 no shutdown
```

The `no switchport` command converts the interface from Layer 2 to Layer 3.

To convert it back into a Layer 2 switchport:

```cisco
switchport
```

---

## 🔹 Connecting a Multilayer Switch to a Router

When a multilayer switch performs inter-VLAN routing, its connection to the external router can be a point-to-point Layer 3 link instead of a trunk.

```text
              Internet
                  |
                 R1
           192.168.1.194
                  |
          192.168.1.192/30
                  |
           192.168.1.193
                 SW2
          Layer 3 Switch
           /     |     \
        VLAN10 VLAN20 VLAN30
```

### IP Addressing

| Device | Interface | IP Address |
|--------|-----------|------------|
| SW2 | G0/1 | 192.168.1.193/30 |
| R1 | G0/0 | 192.168.1.194/30 |

### Remove Previous ROAS Configuration on R1

```cisco
no interface g0/0.10
no interface g0/0.20
no interface g0/0.30

default interface g0/0
```

The `default interface` command resets the interface configuration to its default settings.

### Router Configuration

```cisco
interface g0/0
 ip address 192.168.1.194 255.255.255.252
 no shutdown
```

### Multilayer Switch Configuration

```cisco
default interface g0/1

ip routing

interface g0/1
 no switchport
 ip address 192.168.1.193 255.255.255.252
 no shutdown
exit
```

### Configure a Default Route on SW2

```cisco
ip route 0.0.0.0 0.0.0.0 192.168.1.194
```

Traffic destined for networks without a more specific route will be forwarded to R1.

R1 also needs return routes to the VLAN subnets for bidirectional external communication. These were not configured in this lesson.

---

## 🔹 Packet Forwarding Using a Multilayer Switch

### Communication Between Different VLANs

Example: VLAN 20 communicates with VLAN 10.

1. The source PC sends the packet to its default gateway (SVI 20).
2. The multilayer switch examines the destination IP address.
3. It performs a routing table lookup.
4. It routes the packet through SVI 10.
5. It creates a new Ethernet frame and forwards it within VLAN 10.

The external router is not involved.

### Communication Outside the LAN

```text
PC → SVI → Layer 3 Switch → R1 → External Network
```

The multilayer switch uses its default route to forward traffic toward R1 when no more specific route exists.

---

## 🔹 Verification Commands

| Command | Purpose |
|---------|---------|
| `show vlan brief` | Verify VLANs and access ports |
| `show interfaces trunk` | Verify trunks and allowed VLANs |
| `show ip interface brief` | Verify SVI and routed port status |
| `show ip route` | Verify routing table |
| `show interfaces status` | Identify routed ports |
| `show running-config` | Verify device configuration |

In the output of `show interfaces status`, a Layer 3 routed port displays `routed` instead of a VLAN number.

### Routing Table Example

```text
C 192.168.1.0/26 is directly connected, Vlan10
C 192.168.1.64/26 is directly connected, Vlan20
C 192.168.1.128/26 is directly connected, Vlan30
C 192.168.1.192/30 is directly connected, GigabitEthernet0/1

S* 0.0.0.0/0 via 192.168.1.194
```

- C = Connected route
- L = Local route
- S* = Static candidate default route

---

## 🔹 Important Configuration Commands

| Command | Function |
|---------|----------|
| `encapsulation dot1q 10 native` | Configure native VLAN on a router subinterface |
| `switchport trunk native vlan 10` | Configure native VLAN on a switch trunk |
| `ip routing` | Enable Layer 3 routing |
| `interface vlan 10` | Create or configure an SVI |
| `no switchport` | Convert a switchport into a routed port |
| `switchport` | Convert a routed port into a switchport |
| `default interface g0/1` | Reset interface configuration |
| `no interface g0/0.10` | Delete a router subinterface |
| `no shutdown` | Enable an interface |

---

# 📝 Summary

- Native VLAN traffic is untagged by default.
- Routers support two methods of native VLAN configuration.
- Tagged Ethernet frames contain a 4-byte 802.1Q tag.
- Multilayer switches perform both switching and routing.
- SVIs provide logical Layer 3 interfaces for VLANs.
- SVI IP addresses act as default gateways for end hosts.
- `ip routing` enables routing on a multilayer switch.
- `no switchport` converts a physical switchport into a routed port.
- An SVI requires an existing, active VLAN and an operational forwarding port carrying that VLAN.
- Multilayer switches route between VLANs without requiring an external router.
- A default route can forward external traffic toward an upstream router.

---

## 📚 Reference

Jeremy's IT Lab – CCNA 200-301
Day 18: VLANs (Part 3)