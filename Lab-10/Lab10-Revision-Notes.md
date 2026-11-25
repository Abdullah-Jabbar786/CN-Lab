# Lab 10 Revision: OSPF and BGP

Implementation first. Theory only where it changes what you type.

---

## 0. The 6-step attack plan (works for ANY routing task)

1. **Read the ports off the topology.** Hover over each cable end. Never assume (OSPF task had the router link on g0/0, BGP task had it on g0/1).
2. **Cables:** router to router = dashed (crossover). Router to switch, switch to host = solid (straight-through).
3. **Interfaces:** `ip address` + `no shutdown` on every used port. **/30 on router links, /24 on LANs.**
4. **Hosts:** IP, mask, **gateway = the router's IP on that LAN.**
5. **Ping every link BEFORE the routing protocol.** If a link ping fails, stop and fix it.
6. **Routing protocol**, then verify, then end-to-end ping.

After configuring routers, always run `show ip interface brief`. Every port you use must say **up / up**.

---

## 1. Subnet cheat sheet

| Prefix | Mask | Wildcard (OSPF) | Block size | Use |
|---|---|---|---|---|
| /30 | 255.255.255.252 | 0.0.0.3 | 4 | Router to router link |
| /29 | 255.255.255.248 | 0.0.0.7 | 8 | Tiny LAN |
| /28 | 255.255.255.240 | 0.0.0.15 | 16 | |
| /27 | 255.255.255.224 | 0.0.0.31 | 32 | |
| /26 | 255.255.255.192 | 0.0.0.63 | 64 | |
| /24 | 255.255.255.0 | 0.0.0.255 | 256 | Normal LAN |
| /22 | 255.255.252.0 | 0.0.3.255 | 4 in 3rd octet | |
| /20 | 255.255.240.0 | 0.0.15.255 | 16 in 3rd octet | |

- **Wildcard = 255 minus each octet of the mask.**
- **OSPF uses the wildcard. BGP uses the normal subnet mask.** Never mix them.
- /30 networks go in steps of 4: `.0  .4  .8  .12`. Hosts of `.0/30` are `.1 .2`. Hosts of `.4/30` are `.5 .6`.
- Roll no 24K-0859: use **8** and **59** (no leading zero in an IP, `08` is invalid).

---

## 2. Interface template

```
interface g0/X
 ip address <ip> <mask>
 no shutdown
```

Check:
```
show ip interface brief
```

| Status / Protocol | Meaning | Fix |
|---|---|---|
| administratively down / down | Port shut | `no shutdown` |
| up / down | My end fine, other end not | Fix the other router |
| down / down | Wrong port or physical problem | Check cable and port |
| up / up | Good | Nothing |

A link is green only when **both ends** are up.

---

## 3. OSPF

### Template

```
router ospf 1
 network <network address> <wildcard> area 0
 network <network address> <wildcard> area 0
```

- One `network` line for **each directly connected network** of that router.
- `network` matches **interfaces**: it must cover the interface IP.
- Same **area** on both sides (use 0).
- Process ID (1, 2, 3) is local, it does not have to match.
- Use the **network address** (192.168.8.**0**), not the router's interface IP.

### Worked scenario (Exercise 1 of the Lab 10 task sheet)

Two routers, each with a switch and 4 devices.

| Router | Port | Connects to | IP | Mask |
|---|---|---|---|---|
| Router0 | g0/0 | Router1 | 10.0.0.1 | 255.255.255.252 |
| Router0 | g0/1 | Switch0 | 192.168.8.1 | 255.255.255.0 |
| Router1 | g0/0 | Router0 | 10.0.0.2 | 255.255.255.252 |
| Router1 | g0/1 | Switch1 | 192.168.59.1 | 255.255.255.0 |

Hosts LAN A: 192.168.8.59 to .62, mask 255.255.255.0, **gateway 192.168.8.1**
Hosts LAN B: 192.168.59.8 to .11, mask 255.255.255.0, **gateway 192.168.59.1**

```
Router0(config)# router ospf 1
Router0(config-router)# network 192.168.8.0 0.0.0.255 area 0
Router0(config-router)# network 10.0.0.0 0.0.0.3 area 0

Router1(config)# router ospf 1
Router1(config-router)# network 192.168.59.0 0.0.0.255 area 0
Router1(config-router)# network 10.0.0.0 0.0.0.3 area 0
```

### Verify

| Command | Success looks like |
|---|---|
| (message on screen) | `%OSPF-5-ADJCHG: ... from LOADING to FULL, Loading Done` |
| `show ip ospf neighbor` | Neighbor state **FULL/DR** or **FULL/BDR** |
| `show ip route` | `O 192.168.59.0/24 [110/2] via 10.0.0.2` |
| `ping` PC0 to PC in LAN B | Works (first ping may time out, ARP) |

### If OSPF breaks, fix that

| Symptom | Fix |
|---|---|
| `show ip ospf neighbor` empty | 1) Both ends of the link on the **same subnet**? 2) `network` line covers the interface IP? 3) Same area? 4) Port up/up? |
| Neighbor up but no `O` route | Missing `network` line for a connected LAN |
| Pings work inside LAN, fail across | Host gateway missing or wrong |

---

## 4. BGP

### Template (3 questions per router)

| # | Ask | Answer comes from |
|---|---|---|
| 1 | What is **my AS**? | Diagram |
| 2 | Who are my **neighbors**? | Routers across my cables in a **different AS**: their IP (far end of the cable) and their AS |
| 3 | What do I **originate**? | LANs I own: network address + subnet mask. A transit AS originates nothing |

```
router bgp <my AS>
 neighbor <far end IP> remote-as <their AS>
 network <LAN address> mask <subnet mask>
```

- Spelling is `neighbor` (American). `neighbour` gives `% Invalid input detected`.
- The word `mask` is required in the `network` line.
- `network` must **exactly** match a route in the routing table (copy the `C` line). Wrong address or mask means silently **not advertised**.
- `remote-as` is the **neighbor's** AS, not mine.
- A router with no LAN (transit) gets **no** `network` line.

### Worked scenario (Exercise 2 of the Lab 10 task sheet)

Chain: Router0 (AS 17) to Router1 (AS 1) to Router2 (AS 60).

| Router | Port | Connects to | IP | Mask |
|---|---|---|---|---|
| Router0 | g0/0 | Switch0 | 192.168.8.1 | 255.255.255.0 |
| Router0 | g0/1 | Router1 | 10.0.0.1 | 255.255.255.252 |
| Router1 | g0/0 | Router0 | 10.0.0.2 | 255.255.255.252 |
| Router1 | g0/1 | Router2 | 10.0.0.5 | 255.255.255.252 |
| Router2 | g0/1 | Router1 | 10.0.0.6 | 255.255.255.252 |
| Router2 | g0/0 | Switch1 | 192.168.59.1 | 255.255.255.0 |

Hosts LAN A: 192.168.8.59 to .63, gateway 192.168.8.1
Hosts LAN B: 192.168.59.8 to .12, gateway 192.168.59.1

| Router | My AS | Neighbors (IP, AS) | Originates |
|---|---|---|---|
| Router0 | 17 | 10.0.0.2, AS 1 | 192.168.8.0 / 255.255.255.0 |
| Router1 | 1 | 10.0.0.1, AS 17 and 10.0.0.6, AS 60 | nothing |
| Router2 | 60 | 10.0.0.5, AS 1 | 192.168.59.0 / 255.255.255.0 |

```
Router0(config)# router bgp 17
Router0(config-router)# neighbor 10.0.0.2 remote-as 1
Router0(config-router)# network 192.168.8.0 mask 255.255.255.0

Router1(config)# router bgp 1
Router1(config-router)# neighbor 10.0.0.1 remote-as 17
Router1(config-router)# neighbor 10.0.0.6 remote-as 60

Router2(config)# router bgp 60
Router2(config-router)# neighbor 10.0.0.5 remote-as 1
Router2(config-router)# network 192.168.59.0 mask 255.255.255.0
```

### Verify (wait up to 1 minute)

| Command | Success looks like |
|---|---|
| (message on screen) | `%BGP-5-ADJCHANGE: neighbor ... Up` |
| `show ip bgp summary` | A **number** under State/PfxRcd (not Active or Idle). Packet Tracer shows 4, that is normal |
| `show ip route` on Router0 | `B 192.168.59.0/24 [20/0] via 10.0.0.2` |
| `ping` Laptop0 to PC2 | Works |

### If BGP breaks, fix that

| Symptom | Fix |
|---|---|
| Neighbor stuck **Active** | Can I ping the neighbor IP? Is it the **far end** IP? Is `remote-as` the **neighbor's** AS? |
| Neighbors up, no `B` route | `network` address or mask does not match the connected route exactly |
| `% Invalid input detected` | `neighbor` spelling, or `mask` keyword missing |

---

## 5. Error decoder

| What you see | Cause and fix |
|---|---|
| `% 10.0.0.0 overlaps with GigabitEthernet0/0` | Wrong mask on a second interface (used /24 instead of /30). Retype with /30 |
| `incorrect IP address assignment` and `no shutdown` fails too | Same as above. After fixing the IP, type `no shutdown` again |
| Link red on both ends | `no shutdown` missing on one end |
| First ping shows `.` then `!!!!` | ARP warmup, normal. Run it again |
| `Destination host unreachable` | No route yet (protocol not working) or wrong gateway |

---

## 6. My own mistakes (check these first when stuck)

1. Reused an IP from an example (10.10.10.x) instead of the plan, so the two ends of the link were on different subnets and the OSPF neighbor table stayed empty.
2. Typed /24 on a router link, which caused the overlap error.
3. Forgot `no shutdown` on one end, so the link stayed red.
4. Wrote the router's interface IP (192.168.59.1) in a BGP `network` line instead of the network address (192.168.59.0).
5. Put `network` lines on the transit router.
6. Typed `neighbour`, and used Router0's AS as Router2's `remote-as` (its neighbor is Router1, AS 1).
7. Forgot the word `mask` in the BGP `network` line.

---

## 7. Screenshots the task asks for

**OSPF:** topology (green), one host IP config per LAN, `show ip interface brief` on both routers, OSPF config on both, `show ip ospf neighbor`, `show ip route` (O line), pings across.

**BGP:** topology (green), one host IP config per LAN, `show ip interface brief` on all 3 routers, BGP config on all 3, `show ip bgp summary` on Router1, `show ip route` on Router0 and Router2 (B lines), ping Laptop0 to PC2.

---

## 8. Speed drills (write everything from scratch)

**Drill A, OSPF.** R1 and R2 share 172.16.0.0/30 (R1 = .1, R2 = .2). R1 LAN is 10.20.0.0/22. R2 LAN is 10.30.0.0/28. All in area 0, process 1. Write the OSPF commands for both routers, with wildcards.

**Drill B, BGP.** RA (AS 100) has LAN 172.16.5.0/24. RB (AS 200) is transit. RC (AS 300) has LAN 172.16.9.64/26. RA to RB is 192.168.1.0/30 (RA .1, RB .2). RB to RC is 192.168.1.4/30 (RB .5, RC .6). Write the BGP commands for all three routers.

---

### Answer key
 
**Drill A**
 
```
R1(config)# router ospf 1
R1(config-router)# network 172.16.0.0 0.0.0.3 area 0
R1(config-router)# network 10.20.0.0 0.0.3.255 area 0
 
R2(config)# router ospf 1
R2(config-router)# network 172.16.0.0 0.0.0.3 area 0
R2(config-router)# network 10.30.0.0 0.0.0.15 area 0
```
 
Each router needs a `network` line for **every connected network**, including the shared link. Process ID may differ between routers (R2 using 2 is also fine).
 
**Drill B**
 
```
RA(config)# router bgp 100
RA(config-router)# neighbor 192.168.1.2 remote-as 200
RA(config-router)# network 172.16.5.0 mask 255.255.255.0
 
RB(config)# router bgp 200
RB(config-router)# neighbor 192.168.1.1 remote-as 100
RB(config-router)# neighbor 192.168.1.6 remote-as 300
 
RC(config)# router bgp 300
RC(config-router)# neighbor 192.168.1.5 remote-as 200
RC(config-router)# network 172.16.9.64 mask 255.255.255.192
```
 
RB is transit, so no `network` line.
