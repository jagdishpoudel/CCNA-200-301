# 🌐 Dynamic Trunking Protocol (DTP) & VLAN Trunking Protocol (VTP)

## 🎯 Objectives

- Understand the purpose of DTP and VTP.
- Understand DTP negotiation modes.
- Configure, disable, and verify DTP.
- Understand VTP operating modes and versions.
- Understand VTP domains and revision numbers.
- Understand the security risks associated with both protocols.

---

# 📖 Dynamic Trunking Protocol (DTP)

## 🔹 What is DTP?

Dynamic Trunking Protocol (DTP) is a Cisco proprietary Layer 2 protocol that allows switches to automatically negotiate whether a switchport should operate as an access port or a trunk port.

Instead of manually configuring trunk ports, switches can negotiate their operational mode using DTP.

However, manually configuring switchports and disabling DTP is recommended for security and predictable network operation.

---

## 🔹 DTP Modes

| Mode | Description |
|------|-------------|
| Access | Forces the interface to operate as an access port |
| Trunk | Forces the interface to operate as a trunk port |
| Dynamic Desirable | Actively attempts to form a trunk |
| Dynamic Auto | Passively waits for the other switch to initiate trunk negotiation |

### Dynamic Desirable

Actively attempts to establish a trunk connection.

```cisco
interface g0/0
 switchport mode dynamic desirable
```

### Dynamic Auto

Does not actively initiate trunk formation but accepts trunk negotiation from another switch.

```cisco
interface g0/0
 switchport mode dynamic auto
```

- Older Cisco switches commonly default to dynamic desirable.
- Newer Cisco switches commonly default to dynamic auto.
- Default settings depend on the switch model and software.

---

## 🔹 DTP Negotiation Table

| SW1 / SW2 | Access | Trunk | Desirable | Auto |
|-----------|--------|-------|-----------|------|
| Access | Access | Mismatch | Access | Access |
| Trunk | Mismatch | Trunk | Trunk | Trunk |
| Desirable | Access | Trunk | Trunk | Trunk |
| Auto | Access | Trunk | Trunk | Access |

Assumes DTP negotiation is enabled and the switches are otherwise compatible.

### Important Points

- Desirable + Desirable = Trunk
- Desirable + Auto = Trunk
- Auto + Auto = Access
- Access + Trunk = Mismatch

Two dynamic auto interfaces will not form a trunk because neither actively initiates trunk negotiation.

DTP does not negotiate trunks with ordinary PCs or routers. Therefore, ROAS requires the switchport connected to the router to be manually configured as a trunk.

---

## 🔹 Administrative vs Operational Mode

| Mode | Meaning |
|------|---------|
| Administrative Mode | The configured interface mode |
| Operational Mode | The mode in which the interface is actually operating |

Example:

```text
Administrative Mode: dynamic desirable
Operational Mode: trunk
```

The interface is configured to negotiate dynamically but is currently operating as a trunk.

### Verification

```cisco
show interfaces g0/0 switchport
```

This command displays:

- Administrative mode.
- Operational mode.
- Trunk encapsulation.
- Negotiation status.
- Access VLAN.
- Native VLAN.

---

## 🔹 Trunk Encapsulation Negotiation

Older Cisco switches supporting both ISL and IEEE 802.1Q can negotiate the trunk encapsulation using DTP.

```cisco
switchport trunk encapsulation negotiate
```

- ISL is preferred if both switches support it.
- Modern switches generally support only IEEE 802.1Q.
- DTP can negotiate both trunk formation and trunk encapsulation on supported switches.

To manually configure IEEE 802.1Q on an older switch:

```cisco
switchport trunk encapsulation dot1q
switchport mode trunk
```

---

## 🔹 Disabling DTP

DTP can introduce security risks by allowing unauthorized devices to negotiate trunk connections.

Manually configure switchports and disable negotiation.

### Access Port

```cisco
interface g0/1
 switchport mode access
 switchport access vlan 10
```

### Trunk Port

```cisco
interface g0/0
 switchport mode trunk
 switchport nonegotiate
```

The `switchport nonegotiate` command disables DTP negotiation.

Manually configuring a trunk port does not automatically disable DTP.

### Verification

```cisco
show interfaces g0/0 switchport
```

```text
Negotiation of Trunking: Off
```

---

# 📖 VLAN Trunking Protocol (VTP)

## 🔹 What is VTP?

VLAN Trunking Protocol (VTP) is a Cisco proprietary Layer 2 protocol used to synchronize VLAN databases between switches.

Instead of manually creating VLANs on every switch, VLANs can be configured on a VTP server and advertised to other switches.

```text
         SW1 (VTP Server)
                |
              Trunk
                |
         SW2 (VTP Client)
                |
              Trunk
                |
         SW3 (VTP Client)
```

If VLAN 10 is created on SW1, the other participating switches can automatically learn it.

### Important Points

- VTP advertisements travel over trunk ports.
- Participating switches must belong to the same VTP domain.
- VTP synchronizes VLAN databases.
- VTP does not assign switchports to VLANs.
- VTP does not establish trunk connections.

---

## 🔹 VTP Modes

### VTP Server

- Can create, modify, and delete VLANs.
- Advertises its VLAN database.
- Stores the VLAN database in non-volatile storage.
- In VTPv1/v2, synchronizes with valid advertisements containing higher revision numbers.
- Common default mode on traditional Cisco switches.

### VTP Client

- Cannot manually create, modify, or delete VLANs.
- Synchronizes its VLAN database through VTP advertisements.
- Advertises and forwards VTP information.
- Does not persist its learned VLAN database in VTPv1/v2.
- VTPv3 clients can persist their VLAN database.

### VTP Transparent

- Maintains an independent VLAN database.
- Can create, modify, and delete local VLANs.
- Does not synchronize its VLAN database.
- Does not advertise its own VLAN database.
- Can forward received VTP advertisements over trunks.
- Forwarding behavior depends on the VTP version.

### Comparison

| Feature | Server | Client | Transparent |
|---------|--------|--------|-------------|
| Create VLANs | Yes* | No | Yes |
| Modify/Delete VLANs | Yes* | No | Yes |
| Synchronize database | Yes | Yes | No |
| Advertise own database | Yes | Yes | No |
| Forward advertisements | Yes | Yes | Yes |
| Independent database | No | No | Yes |

*VTPv3 requires the primary server role to make VLAN database changes.

---

## 🔹 VTP Domain

A VTP domain is a logical group of switches that participate in VLAN database synchronization.

```cisco
vtp domain CISCO
```

Switches must have matching domain names and compatible VTP settings to synchronize.

In VTPv1/v2, a switch with a NULL domain can automatically learn a domain name from a received VTP advertisement.

---

## 🔹 VTP Configuration Revision Number

The configuration revision number identifies the version of the VLAN database.

In VTPv1/v2, the revision number increases whenever a VLAN is:

- Created.
- Modified.
- Deleted.

Participating switches accept valid advertisements containing a higher revision number.

### Example

| Switch | Revision | VLANs |
|--------|----------|-------|
| SW1 | 5 | 10, 20, 30 |
| SW2 | 2 | 10, 20 |

SW2 synchronizes its VLAN database with SW1 and learns VLAN 30.

```text
SW2 Revision 2 → Revision 5
```

---

## 🔹 VTP Revision Number Risk

A major risk of VTPv1/v2 is that an old switch with a higher revision number can overwrite the existing VLAN database.

### Example

| Device | Revision | VLANs |
|--------|----------|-------|
| Production Network | 5 | 10, 20, 30, 40 |
| Old Switch | 50 | 99, 220 |

If the old switch joins the same VTP domain with compatible settings, its database could overwrite the production VLAN database.

This can cause:

- VLAN deletion.
- Loss of connectivity.
- Network-wide outages.

### Resetting the Revision Number

On traditional VTPv1/v2 switches, the revision number can be reset by:

- Changing the VTP domain to a different domain.
- Changing the VTP mode to transparent.

```cisco
vtp mode transparent
```

Always verify the VTP configuration and revision number before connecting an existing switch to a production network.

---

## 🔹 VTP Versions

| Feature | VTPv1 | VTPv2 | VTPv3 |
|---------|-------|-------|-------|
| Normal-range VLANs | Yes | Yes | Yes |
| Extended-range synchronization | No | No | Yes |
| Token Ring support | No | Yes | Yes |
| Persistent client database | No | No | Yes |
| Primary server role | No | No | Yes |

### VLAN Ranges

- Normal range: 1–1005
- Extended range: 1006–4094

VTPv3 introduces improved security and control over VLAN database changes.

```cisco
vtp version 3
```

---

## 🔹 Basic VTP Configuration

### VTP Server

```cisco
vtp domain CISCO
vtp mode server
vtp version 2

vlan 10
 name ENGINEERING
exit

vlan 20
 name HR
exit
```

### VTP Client

```cisco
vtp domain CISCO
vtp mode client
vtp version 2
```

The client automatically learns the advertised VLANs over operational trunk links.

### VTP Transparent

```cisco
vtp mode transparent
```

The switch maintains its own VLAN database.

Where supported, VTP can also be disabled completely:

```cisco
vtp mode off
```

Unlike transparent mode, off mode does not forward VTP advertisements.

---

## 🔹 Verification Commands

| Command | Purpose |
|---------|---------|
| `show vtp status` | Display VTP configuration |
| `show vlan brief` | Verify VLAN database |
| `show interfaces trunk` | Verify trunk connections |
| `show interfaces switchport` | Verify switchport and DTP settings |

The `show vtp status` command displays:

- VTP version.
- VTP domain.
- Operating mode.
- Configuration revision number.
- Number of existing VLANs.

---

# 📖 DTP vs VTP

| Feature | DTP | VTP |
|---------|-----|-----|
| Full Name | Dynamic Trunking Protocol | VLAN Trunking Protocol |
| Purpose | Negotiate trunk connections | Synchronize VLAN databases |
| Protocol Type | Cisco proprietary | Cisco proprietary |
| OSI Layer | Layer 2 | Layer 2 |
| Main Risk | Unauthorized trunk formation | VLAN database overwrite |
| Recommended Practice | Disable negotiation | Use transparent/off unless VTP is required |

DTP determines how a switchport operates.

VTP determines how VLAN database information is distributed.

Neither protocol performs inter-VLAN routing.

---

# 📝 Summary

- DTP automatically negotiates access and trunk modes.
- Dynamic desirable actively attempts to form a trunk.
- Dynamic auto passively accepts trunk negotiation.
- Auto + Auto does not form a trunk.
- `switchport nonegotiate` disables DTP.
- VTP synchronizes VLAN databases over trunk links.
- VTP servers manage and advertise VLAN databases.
- VTP clients synchronize VLAN databases.
- VTP transparent switches maintain independent VLAN databases.
- VTPv1/v2 use revision numbers to determine database freshness.
- Incorrect VTP revision numbers can cause network-wide outages.
- VTPv3 supports extended-range VLAN synchronization.
- VTP does not automatically assign interfaces to VLANs.
- Manual configuration is generally recommended unless dynamic management is required.

---

## 📚 Reference

Jeremy's IT Lab – CCNA 200-301
Day 19: DTP and VTP