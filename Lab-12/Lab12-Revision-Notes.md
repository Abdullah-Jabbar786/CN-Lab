# Lab 12 Revision: VLAN, Trunk, Router-on-a-Stick

## 0. The 7-step attack plan

1. **Plan on paper first:** a table of VLAN ID, name, subnet, gateway (router sub-interface IP).
2. **Create the VLANs on EVERY switch** (Packet Tracer does not share them automatically here).
3. **Access ports:** one per host, each assigned to its VLAN.
4. **Trunk ports:** between the switches, and from the switch to the router.
5. **Router:** physical port `no shutdown`, then one **sub-interface per VLAN**.
6. **Hosts:** IP in the VLAN's subnet, **gateway = the sub-interface IP of the host's own VLAN**.
7. Verify and ping.

Four facts that are enough theory:

- A VLAN is a separate broadcast domain, so a host can only talk to the **same VLAN** unless a router is involved.
- **Access** port = one VLAN, connects to a PC. **Trunk** port = carries all VLANs (tagged), connects switch to switch or switch to router.
- Different VLANs need a router: **router-on-a-stick** = one physical link, one sub-interface per VLAN.
- Default VLAN is 1 (also the native, untagged one).

---

## 1. Templates

### Create VLANs (do on every switch)

```
vlan 10
 name CSIT
vlan 20
 name DPT
```

### Access ports

```
interface fa0/1
 switchport mode access
 switchport access vlan 10
```
or several at once:
```
interface range fa0/1-3
 switchport mode access
 switchport access vlan 10
```

### Trunk ports

```
interface fa0/24
 switchport mode trunk
```

### Router-on-a-stick

```
interface g0/0
 no shutdown
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface g0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

Rules:

- **Never put an IP on the physical interface** you split into sub-interfaces.
- On a sub-interface, type **`encapsulation dot1Q <id>` BEFORE `ip address`**, or IOS rejects the address.
- The ID after `dot1Q` must equal the VLAN ID. The sub-interface number (`.10`) is only a label, but matching it to the VLAN ID is the convention.
- The switch port facing the router must be a **trunk**.
- On a 2960 in Packet Tracer there is no `switchport trunk encapsulation` command (it only does 802.1Q). Do not type it.

---

## 2. Worked scenario (Figure 1 of the task sheet)

Two switches joined by a trunk, one router.

```
Switch0: CSIT (Laptop0, PC6, PC0)   BTech (Laptop1, PC4, PC1)
Switch1: AI/DS (Laptop3, PC3, PC7)  DPT (Laptop2, PC5, PC2)
Router0 connects to Switch1.   Switch0 <==trunk==> Switch1
```

The sheet asks for one VLAN number from your roll number (example: roll 22k4649 uses VLAN 49). For roll 24K-0859 that is likely **VLAN 59** (confirm with the instructor).

### Example plan (replace the ports with the ones you see on your topology)

| VLAN | Name | Subnet | Gateway (router sub-interface) |
|---|---|---|---|
| **59** | CSIT | 192.168.59.0/24 | 192.168.59.1 |
| 10 | BTech | 192.168.10.0/24 | 192.168.10.1 |
| 20 | DPT | 192.168.20.0/24 | 192.168.20.1 |
| 30 | AIDS | 192.168.30.0/24 | 192.168.30.1 |

Port plan used below: on both switches, fa0/1-3 and fa0/4-6 are the two VLAN groups, **fa0/24** is the switch-to-switch trunk, and on Switch1 **fa0/23** is the trunk to the router (router port g0/0).

### Switch0 (CSIT on fa0/1-3, BTech on fa0/4-6, trunk on fa0/24)

```
enable
configure terminal
vlan 59
 name CSIT
vlan 10
 name BTech
vlan 20
 name DPT
vlan 30
 name AIDS
interface range fa0/1-3
 switchport mode access
 switchport access vlan 59
interface range fa0/4-6
 switchport mode access
 switchport access vlan 10
interface fa0/24
 switchport mode trunk
end
write memory
```

### Switch1 (AI/DS on fa0/1-3, DPT on fa0/4-6, trunks on fa0/24 and fa0/23)

```
enable
configure terminal
vlan 59
 name CSIT
vlan 10
 name BTech
vlan 20
 name DPT
vlan 30
 name AIDS
interface range fa0/1-3
 switchport mode access
 switchport access vlan 30
interface range fa0/4-6
 switchport mode access
 switchport access vlan 20
interface fa0/24
 switchport mode trunk
interface fa0/23
 switchport mode trunk
end
write memory
```

Create **all four VLANs on both switches** even if a switch has no ports in one of them, because the trunk must carry them through.

### Router0

```
enable
configure terminal
interface g0/0
 no shutdown
interface g0/0.59
 encapsulation dot1Q 59
 ip address 192.168.59.1 255.255.255.0
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface g0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface g0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
end
write memory
```

### Hosts (mask 255.255.255.0)

| VLAN | Hosts | Gateway |
|---|---|---|
| 59 (CSIT) | 192.168.59.2, .3, .4 | 192.168.59.1 |
| 10 (BTech) | 192.168.10.2, .3, .4 | 192.168.10.1 |
| 30 (AI/DS) | 192.168.30.2, .3, .4 | 192.168.30.1 |
| 20 (DPT) | 192.168.20.2, .3, .4 | 192.168.20.1 |

### Verify

| Command or test | Success looks like |
|---|---|
| `show vlan brief` (each switch) | Each VLAN lists its access ports (not stuck in `default`) |
| `show interfaces trunk` | The trunk ports are listed with the VLANs allowed |
| `show ip interface brief` (router) | `g0/0` and each `g0/0.x` are **up / up** |
| `show ip route` (router) | A **C** line per VLAN subnet |
| Ping a host in another VLAN that sits on the **other switch** | Works (proves trunk and router-on-a-stick together). Only if a VLAN spans both switches does a same-VLAN ping across them prove the trunk by itself |
| Ping two hosts in **different VLANs** | Works (proves router-on-a-stick) |
| Before the router is configured, a cross-VLAN ping | Fails (expected) |

A single timeout on the first ping is ARP warmup.

---

## 3. If it breaks, fix that

| Symptom | Fix |
|---|---|
| Same-VLAN ping fails across switches | Trunk missing or down between switches, or the VLAN is not created on both switches |
| Cross-VLAN ping fails, same-VLAN is fine | Router port shut, the switch port to the router is not a trunk, wrong `dot1Q` ID, or the host gateway is wrong |
| `ip address` rejected on a sub-interface | Type `encapsulation dot1Q <id>` first |
| A host is in the wrong VLAN | `show vlan brief`, then recheck `switchport access vlan` on that port |
| Port still in `default` VLAN | The VLAN was not created before assigning, or the access command was missed |
| VLAN name rejected (`AI/DS`) | Use `AIDS` or `AI_DS` |
| Router sub-interface down | Physical `g0/0` needs `no shutdown` |

---

## 4. Error and symptom decoder (quick)

| What you see | Meaning |
|---|---|
| `Invalid input` on `switchport trunk encapsulation` | 2960 only supports 802.1Q, skip that command |
| Hosts get `Request timed out` only to other VLANs | No inter-VLAN routing yet (or misconfigured) |
| `show vlan brief` missing a VLAN | It was not created on that switch |

---

## 5. Screenshots checklist (from the task sheet)

1. Topology with the four VLAN groups and the trunk.
2. `show vlan brief` on each switch.
3. `show interfaces trunk`.
4. Router sub-interface configuration and `show ip interface brief`.
5. One host IP configuration per VLAN (IP, mask, gateway).
6. Same-VLAN ping across switches, and cross-VLAN pings.
7. Your roll-number VLAN clearly visible (name and ID).

---

## 6. Fill-in cards (say the answer, then check)

1. Create a VLAN: `______ 10` then `______ CSIT`
2. Make a PC port: `switchport mode ______` then `switchport ______ vlan 10`
3. Make a switch-to-switch port: `switchport mode ______`
4. Several ports at once: `interface ______ fa0/1-3`
5. Router sub-interface for VLAN 20: `interface g0/0.______`, `______ dot1Q 20`, then `ip address ...`
6. The physical router interface needs `______` and **no** `ip address`.
7. A host's default gateway is the router ______ of its own VLAN.
8. See VLAN-to-port mapping: `show vlan ______`
9. See trunks: `show interfaces ______`
10. The switch port facing the router must be an ______ or a ______? (pick one)

**Answers:** 1 vlan, name. 2 access, access. 3 trunk. 4 range. 5 20, encapsulation. 6 no shutdown. 7 sub-interface IP. 8 brief. 9 trunk. 10 a **trunk**.

---

## 7. Slips to watch for (add your own here)

- Created the VLANs on only one switch.
- Forgot the trunk, or made the router-facing switch port an access port.
- `ip address` before `encapsulation` on the sub-interface.
- Gave a host the wrong VLAN's gateway.
- Forgot `no shutdown` on the physical router interface.
- **Mine:** pasted Switch0's commands into both switches, and assumed port ranges without hovering. My real ports were the reverse of my guess (bottom group fa0/1-3, top group fa0/4-6, router cable on fa0/7). Always hover first and run `show vlan brief` right after pasting.
- **Mine:** thought the router-facing trunk (fa0/7) had failed because it was missing from `show interfaces trunk`. It only appears once the link is up (router port `no shutdown`), and trunk ports never appear in `show vlan brief`.
- **Mine:** both switches still had the default name `Switch`, so I could not tell which one I was on. Set `hostname SW0` and `hostname SW1` first.

---

## 8. Blank-page drill (write first, check the key)

Two switches SW-A and SW-B and one router. VLAN 10 SALES (192.168.10.0/24) and VLAN 20 IT (192.168.20.0/24).

- SW-A: fa0/1-2 SALES, fa0/3-4 IT, fa0/24 trunk to SW-B.
- SW-B: fa0/1-2 SALES, fa0/3 IT, fa0/24 trunk to SW-A, fa0/23 trunk to the router.
- Router port g0/1 faces SW-B. Gateways are the .1 address of each subnet.

Write the full config for SW-A, SW-B, and the router. Also say what gateway a SALES host uses.

### Answer key

```
SW-A:
vlan 10
 name SALES
vlan 20
 name IT
interface range fa0/1-2
 switchport mode access
 switchport access vlan 10
interface range fa0/3-4
 switchport mode access
 switchport access vlan 20
interface fa0/24
 switchport mode trunk

SW-B:
vlan 10
 name SALES
vlan 20
 name IT
interface range fa0/1-2
 switchport mode access
 switchport access vlan 10
interface fa0/3
 switchport mode access
 switchport access vlan 20
interface fa0/24
 switchport mode trunk
interface fa0/23
 switchport mode trunk

Router:
interface g0/1
 no shutdown
interface g0/1.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface g0/1.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
```

A SALES host uses gateway **192.168.10.1**.

---

## 9. Memory hook: V-A-T-R-V

| Letter | Step | Commands |
|---|---|---|
| **V** | Make the **VLANs** (on every switch) | `vlan N`, `name X` |
| **A** | **Access** ports | `switchport mode access`, `switchport access vlan N` |
| **T** | **Trunk** ports | `switchport mode trunk` |
| **R** | **Router** sub-interfaces | `no shutdown`, `encapsulation dot1Q N`, `ip address` |
| **V** | **Verify** | `show vlan brief`, `show interfaces trunk`, `show ip interface brief` |

Story: make the rooms, seat people in them, build the hallway, hire the receptionist who tags every visitor, check the guest list.

Three rules: (1) the number N is the same everywhere (`vlan N`, `access vlan N`, `dot1Q N`, sub-interface `.N`), (2) `encapsulation` before `ip address`, (3) a host's gateway is the sub-interface IP of its own VLAN.

**Before pasting any config:** which switch am I on, which ports hold which group (hover first), which VLAN does each group get. After pasting, compare `show vlan brief` with the topology.

---

## 10. My real run (everything passed)

Plan: VLAN 59 CSIT (192.168.59.0/24), VLAN 10 BTech (192.168.10.0/24), VLAN 20 DPT (192.168.20.0/24), VLAN 30 AIDS (192.168.30.0/24). Hosts .2, .3, .4 in each, gateway .1, mask 255.255.255.0.

| Where | Ports |
|---|---|
| Switch0 | Bottom group fa0/1-3 = BTech (10), top group fa0/4-6 = CSIT (59), fa0/24 = trunk to Switch1 |
| Switch1 | Bottom group fa0/1-3 = DPT (20), top group fa0/4-6 = AIDS (30), fa0/24 = trunk to Switch0, **fa0/7 = trunk to the router** |
| Router0 (2911) | g0/0 (no IP) with sub-interfaces g0/0.59, .10, .30, .20 |

What success looked like:

- `show vlan brief`: each VLAN listed its three access ports, trunk ports not listed.
- `show interfaces trunk` on Switch1: **Fa0/7 and Fa0/24** both `trunking`, 802.1q, VLANs 1,10,20,30,59 active.
- Router `show ip interface brief`: `g0/0` up/up with no IP, all four sub-interfaces up/up.
- Router `show ip route`: four **C** lines (one per VLAN subnet) and four **L** lines.
- Pings across VLANs and across switches all worked.
