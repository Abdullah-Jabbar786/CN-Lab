# Lab 9 Revision: Subnetting, Static and Default Routes, RIP

Implementation first. Theory only where it changes what you type or calculate.
Built from the Lab 9 manual (no task sheet was shared, so add your own slips in section 8).

---

## 0. The 6-step attack plan (any Lab 9 style task)

1. **Subnet on paper first:** block size, network address, usable range, broadcast for every subnet.
2. **Assign addresses:** router interface = first usable, hosts after it, mask on every device.
3. **Interfaces:** `ip address` + `no shutdown` on every used port (serial DCE end also needs `clock rate`).
4. **Ping the directly connected neighbors** before any routing. This proves the interfaces.
5. **Routing:** static routes, a default route on stub routers, or RIP.
6. **Verify:** `show ip route`, then end-to-end pings.

---

## 1. Subnetting: the calculation (the part you must do by hand)

### The 5 formulas

| Need | Formula |
|---|---|
| Borrowed bits | prefix minus the class default (/8, /16, /24) |
| Number of subnets | 2 ^ borrowed bits |
| Host bits | 32 minus prefix |
| Usable hosts per subnet | 2 ^ host bits minus 2 |
| **Block size (magic number)** | 256 minus the interesting octet of the mask |

Per subnet: **first address = network address, last address = broadcast.** Usable range = network + 1 to broadcast - 1.

### Quick table (last octet, Class C)

| Prefix | Mask | Block size | Subnets | Usable hosts |
|---|---|---|---|---|
| /25 | 255.255.255.128 | 128 | 2 | 126 |
| /26 | 255.255.255.192 | 64 | 4 | 62 |
| /27 | 255.255.255.224 | 32 | 8 | 30 |
| /28 | 255.255.255.240 | 16 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 32 | 6 |
| **/30** | 255.255.255.252 | 4 | 64 | **2** |

/30 is the router-to-router link size. (The manual's table also lists /31 with 2 hosts, a special point-to-point case. Use /30 in labs.)

### Class defaults

| Class | First octet | Default mask |
|---|---|---|
| A | 1 - 126 | 255.0.0.0 (/8) |
| B | 128 - 191 | 255.255.0.0 (/16) |
| C | 192 - 223 | 255.255.255.0 (/24) |
| D | 224 - 239 | multicast, no mask |
| E | 240 - 255 | reserved |

(127 is loopback.) Classes A and B work the same way: subnets = 2 ^ (prefix minus default prefix), hosts = 2 ^ (32 minus prefix) minus 2.

### Worked example: 192.168.1.0/27

Mask 255.255.255.224, block size **32**, 8 subnets, 30 usable hosts each.

| Subnet | Network | Usable range | Broadcast |
|---|---|---|---|
| 1 | 192.168.1.0 | .1 - .30 | .31 |
| 2 | 192.168.1.32 | .33 - .62 | .63 |
| 3 | 192.168.1.64 | .65 - .94 | .95 |
| 4 | 192.168.1.96 | .97 - .126 | .127 |
| 5 | 192.168.1.128 | .129 - .158 | .159 |
| 6 | 192.168.1.160 | .161 - .190 | .191 |
| 7 | 192.168.1.192 | .193 - .222 | .223 |
| 8 | 192.168.1.224 | .225 - .254 | .255 |

### Two moves to practise

- **Which subnet does an IP belong to?** Divide the last octet by the block size and round down. 172.16.5.200/28 (block 16): 200 / 16 = 12.5, so 12 x 16 = 192. Network 172.16.5.192, broadcast .207, usable .193 to .206.
- **Which prefix for N hosts?** Smallest host bits h with 2 ^ h minus 2 at least N. 50 hosts: h = 6 (62 usable), so /26. 900 hosts: h = 10 (1022), so /22.

### CIDR in one screen

- Written as address / prefix (205.112.45.60/25 means mask 255.255.255.128).
- CIDR also **aggregates** (supernetting): a /22 covers 4 Class C networks.
- Block sizes: /24 = 256, /23 = 512, /22 = 1,024, /21 = 2,048, /20 = 4,096, /19 = 8,192, /18 = 16,384, /17 = 32,768, /16 = 65,536 addresses.
- Manual example: for 900 hosts, a /22 (1,024 addresses) wastes far less than a /18 (16,384).

---

## 2. Interface template

```
interface <port>
 ip address <ip> <subnet mask>
 no shutdown
```

For a serial link, the **DCE end** (the end with the little clock icon in Packet Tracer) needs a clock:
```
interface serial 2/0
 ip address 192.168.1.65 255.255.255.224
 clock rate 64000
 no shutdown
```
Check with `show ip interface brief`: every used port must say up / up. (The manual's GUI screenshot shows Clock Rate "Not Set" on the other end, which is fine.)

---

## 3. Static routes

### Template

```
ip route <destination network> <destination mask> <next-hop IP>
```

Rules:

- **Next hop = the neighbor router's IP on the shared link** (the far end), never your own interface.
- The destination is a **network address** with its own mask (192.168.1.96 255.255.255.224).
- A router needs a route to **every network it is not directly connected to**, and each router needs the **return** path too.
- Verify: `show ip route`. Static routes show as **S** with `[1/0]` (distance 1, metric 0).

### Default route (for a stub router: only one way out)

```
ip route 0.0.0.0 0.0.0.0 <next-hop IP>
```

Use it only on stub networks. A router with more than one exit uses static routes instead.

### Worked scenario A: 192.168.1.0/27 with two routers (Lab 9 section 6)

```
PC0 .34 -- Fa0/0 [R0] Se2/0 -- 192.168.1.64/27 -- Se2/0 [R1] Fa0/0 -- PC1 .98
          .33          .65                         .66          .97
LAN 1 = 192.168.1.32/27     link = 192.168.1.64/27     LAN 2 = 192.168.1.96/27
```

| Device | IP | Mask | Gateway |
|---|---|---|---|
| R0 Fa0/0 | 192.168.1.33 | 255.255.255.224 | |
| R0 Se2/0 | 192.168.1.65 | 255.255.255.224 | |
| R1 Se2/0 | 192.168.1.66 | 255.255.255.224 | |
| R1 Fa0/0 | 192.168.1.97 | 255.255.255.224 | |
| PC0 | 192.168.1.34 | 255.255.255.224 | 192.168.1.33 |
| PC1 | 192.168.1.98 | 255.255.255.224 | 192.168.1.97 |

```
R0:
interface fa0/0
 ip address 192.168.1.33 255.255.255.224
 no shutdown
interface serial 2/0
 ip address 192.168.1.65 255.255.255.224
 clock rate 64000
 no shutdown
ip route 192.168.1.96 255.255.255.224 192.168.1.66

R1:
interface serial 2/0
 ip address 192.168.1.66 255.255.255.224
 no shutdown
interface fa0/0
 ip address 192.168.1.97 255.255.255.224
 no shutdown
ip route 192.168.1.32 255.255.255.224 192.168.1.65
```

Test sequence and what it teaches:

| From PC0 ping | Before static routes | After both routes |
|---|---|---|
| 192.168.1.33, .65 (R0's own interfaces) | Works (directly connected) | Works |
| 192.168.1.66 (R1 serial) | **Times out**: R1 has no route back to 192.168.1.32/27 | Works |
| 192.168.1.98 (PC1) | Fails | Works (first ping may time out, ARP) |

Both routers need a route: R0 needs the way to LAN 2, R1 needs the way back to LAN 1.

### Worked scenario B: 10 networks, static plus default (Lab 9 section 11)

| Net | Subnet | Where |
|---|---|---|
| 1 | 192.168.1.0/26 | Router0 Fa0/1 = .1 |
| 2 | 192.168.1.64/26 | Router1 LAN = .65 |
| 3 | 192.168.1.128/27 | Router0 Fa0/0 = .129 |
| 4 | 192.168.1.160/27 | Router2 LAN = .161 |
| 5 | 192.168.1.192/28 | Router2 LAN = .193 |
| 6 | 192.168.1.208/30 | Router0 .210, Router2 .209 |
| 7 | 192.168.1.212/30 | Router0 .213, Router1 .214 |
| 8 | 192.168.1.216/30 | Router2 .217, Router1 .218 |
| 9 | 192.168.1.220/30 | Router0 .221, Router4 .222 |
| 10 | 192.168.1.224/30 | Router4 .225 (stub LAN) |

```
Router0 (4 static routes, from the manual):
ip route 192.168.1.64 255.255.255.192 192.168.1.214
ip route 192.168.1.160 255.255.255.224 192.168.1.209
ip route 192.168.1.192 255.255.255.240 192.168.1.209
ip route 192.168.1.224 255.255.255.252 192.168.1.222

Router4 (stub, one exit, so a default route):
ip route 0.0.0.0 0.0.0.0 192.168.1.221
```

For every other router, list each network that is **not directly connected**, and use as next hop the neighbor's IP on the link that leads there.

**Manual traps in scenario B:**

- The manual's interface example uses mask 255.255.255.**192** for Router0's Fa0/0 (192.168.1.129), but Network 3 is drawn as 192.168.1.128/**27**. Use the mask from the figure: 255.255.255.224. A /26 there would overlap Network 4.
- The manual's Router0 routes leave out **network 8** (192.168.1.216/30). If a task asks Router0 to reach every network, add a route for it (via 192.168.1.214 or .209).

### Reading ping errors

| Message | Meaning |
|---|---|
| `Reply from X: Destination host unreachable` | A **router (X)** has no route for the destination. Fix the routing table on X |
| `Request timed out` | Packet or reply was lost somewhere. Most often the **return route** is missing, or a host gateway is wrong |
| First ping `.` then `!!!!` | ARP warmup, normal |

---

## 4. Administrative distance (lowest wins)

| Route source | AD |
|---|---|
| Connected interface | 0 |
| Static route | 1 |
| eBGP (Lab 10) | 20 |
| EIGRP | 90 |
| IGRP | 100 |
| OSPF | 110 |
| **RIP** | **120** |
| External EIGRP | 170 |

Decision order for the same destination: **lowest AD first**, then lowest metric, and equal AD with equal metric means load-balancing. AD ranges 0 to 255, and 255 means never used.

---

## 5. RIP

### Templates

```
RIP v1
router rip
 network <classful network address>          (network only, no mask)
 passive-interface serial 0/0                (optional)

RIP v2
router rip
 version 2
 network 192.168.40.0
 network 192.168.50.0
 no auto-summary                             (add for subnets of one classful network)
```

- One `network` line per **directly connected** network, written as the classful network (192.168.10.0). No mask in the `network` line.
- `passive-interface`: stops RIP updates going **out** of that interface, but it can still **receive** them. Use it on LAN ports facing hosts.
- **RIPv1 does not support VLSM or CIDR.** For the /27 or /30 labs above, use **version 2**. Without `no auto-summary`, RIP summarizes to the classful 192.168.1.0/24 and routes break.
- Verify: `show ip route` (routes appear as **R** with `[120/hops]`) and `show ip protocols`.

### Facts to remember (RIP)

| | RIPv1 | RIPv2 |
|---|---|---|
| AD | 120 | 120 |
| Metric | Hop count | Hop count |
| Updates | Every 30 s | Every 30 s |
| Sent as | Broadcast | Multicast |
| VLSM / CIDR | **Not supported** | **Supported** |

- Max hop count is **15**, hop **16 = unreachable**.
- RIP sends its **whole routing table** every 30 seconds, so it suits small networks only.
- RIP counts hops, not speed. A 64 kbps route with 2 hops beats a 2 Mbps route with 4 hops.

---

## 6. Short theory table (all you need)

| Term | One line |
|---|---|
| Routing protocol | Finds paths: RIP, RIPv2, EIGRP, OSPF |
| Routed protocol | The thing that gets routed: IP, IPv6 |
| IGP | Routing inside one AS (RIP, OSPF, EIGRP) |
| EGP | Routing between ASes (BGP) |
| Distance vector | Counts hops, shares whole table (RIP, IGRP) |
| Link state | Shares link info, runs shortest-path-first (OSPF) |
| Hybrid | A mix (EIGRP) |
| Path vector | Records the AS path (BGP) |
| Static vs dynamic | Static: typed by hand, no overhead, no reroute. Dynamic: protocol learns, costs CPU and bandwidth |

---

## 7. Error and symptom decoder

| What you see | Cause and fix |
|---|---|
| `% Invalid input detected` on `ip route` | Typo, missing mask, or missing next hop |
| `% Invalid input detected` on RIP `network` | You typed a mask. Use the network address only |
| Serial link down | `no shutdown` on both ends, and `clock rate` on the DCE end |
| Pings to a router's far-side interface time out | Missing return route on the far router |
| `Destination host unreachable` from a router | That router has no route to the destination |
| RIPv1 routes missing in a /27 or /30 lab | VLSM not supported, so use `version 2` and `no auto-summary` |
| Route learned but wrong path | Check AD: a static route (AD 1) beats RIP (AD 120) |

---

## 8. Common slips (add your own below)

- Next hop set to **my own** interface instead of the neighbor's.
- Forgot the **return** route on the far router.
- Used the wrong mask on an interface (a /26 where the figure says /27).
- Typed a mask in a RIP `network` line.
- Forgot `no shutdown`, or `clock rate` on the DCE end.
- Put the router's interface IP as the destination network in an `ip route` (use the network address).
- Mine: ____________________________

---

## 9. Screenshots checklist

Topology with green links, address table, interface configs and `show ip interface brief`, pings **before** routing (the failures), the static routes config, `show ip route` with the **S** lines, pings **after** routing, then RIP config, `show ip protocols`, and `show ip route` with the **R** lines.

---

## 10. Fill-in cards (say the answer, then check)

1. Static route: `ip ______ <network> <mask> <next hop>`
2. Default route: `ip route ______ ______ <next hop>`
3. The next hop is the ______ end of the link.
4. Start RIP: `router ______`, then `______ 192.168.10.0` (no mask).
5. RIPv2 needs `______ 2` under `router rip`.
6. Stop RIP updates going out of a port: `______-interface serial 0/0`.
7. AD: connected ___, static ___, eBGP ___, EIGRP ___, OSPF ___, RIP ___.
8. RIP max hop count is ___, and hop ___ is unreachable.
9. RIPv1 does not support ______ or ______.
10. Block size: /27 = ___, /26 = ___, /28 = ___, /30 = ___.
11. Usable hosts = 2 ^ host bits minus ___.
12. `Destination host unreachable` means a ______ has no route. `Request timed out` often means the ______ route is missing.

**Answers:** 1 route. 2 0.0.0.0, 0.0.0.0. 3 far (neighbor's). 4 rip, network. 5 version. 6 passive. 7 0, 1, 20, 90, 110, 120. 8 15, 16. 9 VLSM, CIDR. 10 32, 64, 16, 4. 11 2. 12 router, return.

---

## 11. Blank-page drills (write first, then check the key)

**Drill 1 (subnet table).** Subnet 192.168.10.0/26. How many subnets (from a /24)? Hosts per subnet? List all four network addresses. For the second subnet give network, usable range, and broadcast.

**Drill 2 (which subnet).** Which subnet does 172.16.5.200/28 belong to (network, usable range, broadcast)? And what prefix do you need for 50 hosts?

**Drill 3 (static plus default).** R1 LAN 10.1.1.0/24 (fa0/0 = 10.1.1.1). Link 172.16.0.0/30 (R1 s0/0/0 = .1, R2 s0/0/0 = .2). R2 LAN 10.2.2.0/24 (fa0/0 = 10.2.2.1). R2 has only one way out. Write R1's interfaces and static route, and R2's default route.

**Drill 4 (RIPv2).** A router has two connected networks, 192.168.40.0 and 192.168.50.0 (LAN on g0/0). Write the RIPv2 config with the LAN port passive and the summarizing turned off.

### Answer key

```
Drill 1:
Borrowed 2 bits -> 4 subnets, 62 usable hosts each (block 64)
Networks: 192.168.10.0, .64, .128, .192
2nd subnet: network 192.168.10.64, usable .65 - .126, broadcast .127

Drill 2:
Block 16 -> network 172.16.5.192, usable .193 - .206, broadcast .207
50 hosts -> 6 host bits (62 usable) -> /26

Drill 3:
R1:
interface fa0/0
 ip address 10.1.1.1 255.255.255.0
 no shutdown
interface serial 0/0/0
 ip address 172.16.0.1 255.255.255.252
 clock rate 64000
 no shutdown
ip route 10.2.2.0 255.255.255.0 172.16.0.2
R2 (stub):
ip route 0.0.0.0 0.0.0.0 172.16.0.1

Drill 4:
router rip
 version 2
 network 192.168.40.0
 network 192.168.50.0
 passive-interface g0/0
 no auto-summary
```
