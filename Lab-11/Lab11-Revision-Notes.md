# Lab 11 Revision: Wireless, SSH, Email/DNS/CNAME, HTTP/HTTPS, NAT

Implementation first. Theory only where it changes what you type.

---

## 0. Attack plan for the Lab 11 tasks

1. Build the topology and read the **port names** (hover over cables and devices).
2. Cable correctly (router to router crossover, everything else straight-through, switch to wireless router on **Ethernet 1-4**).
3. Give every device an address (static is fine and safest).
4. Ping everything **before** configuring services or NAT.
5. Configure one feature at a time, test it, screenshot it.

---

## 1. Wireless (Exercise I, items 1 and 2)

### The 5-step recipe

| # | Where | What to do |
|---|---|---|
| 1 | PC, Physical tab | Power **off**, drag the old module out, drag **WMP300N** in, power **on** |
| 2 | Router, GUI, **Wireless**, Basic Wireless Settings | **Network Name (SSID)** = StudentID + name (no spaces), **Save Settings** |
| 3 | Router, GUI, **Wireless**, **Wireless Security** | Mode **WEP**, 40/64-bit, **Key1 = 10 hex digits**, **Save Settings** |
| 4 | PC, Desktop, PC Wireless, Connect | Refresh, pick the SSID, Connect, enter the key |
| 5 | PC, IP configuration | DHCP (or static if DHCP misbehaves) |

### Facts and traps

- Router defaults: `192.168.0.1`, login `admin` / `admin`, DHCP pool starts at `.100`, SSID `Default`, security off.
- Key = hex only: **0-9 and A-F**, exactly 10 digits. `HELLO12345` fails. `0123456789` works.
- Each GUI page has its **own** Save Settings. Forgetting it is the number one failure.
- The top tab called **Security** is the firewall. The WEP key is under **Wireless**, then **Wireless Security**.
- After you change the SSID or key, the PCs drop and must reconnect.
- **Cable the switch to the router's Ethernet 1-4 port, never the Internet port.** On the Internet port the wired side is "outside", DHCP does not reach it and wired and wireless PCs cannot talk. Hover over the router to see its port table (Ethernet 1 must say **Up**).
- The WRT300N has no power button. If DHCP misbehaves, use static addresses.

### Exercise I address plan I used (all /24, gateway 192.168.0.1, DNS 192.168.0.59)

| Device | IP |
|---|---|
| Wireless Router0 | 192.168.0.1 |
| Server0 | 192.168.0.59 |
| Router0 (2911, g0/0) | 192.168.0.8 |
| Switch0 management (VLAN 1) | 192.168.0.10 |
| PC0, PC1 (wired) | 192.168.0.20, .21 |
| PC2, PC3, PC4 (wireless) | 192.168.0.22, .23, .24 |

Wireless PCs: set the static IP on the **Config** tab, **Wireless0** page.

---

## 2. SSH (Exercise I, item 3): memory hook **H-D-U-K-V**

| Letter | Ingredient | Command |
|---|---|---|
| **H** | Hostname | `hostname R1` |
| **D** | Domain name | `ip domain-name lab.com` |
| **U** | Local user | `username admin secret cisco123` |
| **K** | RSA key | `crypto key generate rsa general-keys modulus 1024` |
| **V** | VTY lines, SSH only | `transport input ssh` and `login local` |

Order matters: hostname and domain name **before** the key.

### Router template

```
enable
configure terminal
hostname R1
ip domain-name lab.com
username admin secret cisco123
enable secret cisco
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 4
 transport input ssh
 login local
end
write memory
```

### Switch template (needs a management IP first)

```
enable
configure terminal
hostname SW0
ip domain-name lab.com
interface vlan 1
 ip address 192.168.0.10 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.0.1
username admin secret cisco123
enable secret cisco
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
end
write memory
```

Router has VTY 0-4, switch has 0-15.

### Test from a PC (Command Prompt)

```
ssh -l admin 192.168.0.8
```
Password `cisco123`, then `enable` with `cisco`, then `show ip ssh` (expect SSH Enabled, version 2.0).

---

## 3. DNS, email and CNAME (Exercise I, items 4 and 5)

### DNS (Server, Services, DNS, On)

| Name | Type | Address / target |
|---|---|---|
| lan.com | A Record | 192.168.0.59 |
| wifi.com | A Record | 192.168.0.59 |
| www.lan.com | A Record | 192.168.0.59 |
| web.lan.com | **CNAME** | `www.lan.com` (a **name**, not an IP) |

Set the **DNS Server** field to the server's IP on every device. A CNAME is only an alias, it needs an A record to point at.

### Mail server (Server0, Services, EMAIL)

1. SMTP and POP3 **On**.
2. Domain Name `lan.com`, click **Set**.
3. Add users with passwords (`pc0`/`pass0` ... `pc4`/`pass4`), click **+** after each.

### Mail client (PC, Desktop, Email, Configure Mail)

| PC | Email address | Incoming/outgoing server | User | Password |
|---|---|---|---|---|
| PC0, PC1 | pc0@lan.com, pc1@lan.com | 192.168.0.59 | pc0, pc1 | pass0, pass1 |
| PC2, PC3, PC4 | pc2@wifi.com ... | 192.168.0.59 | pc2 ... | pass2 ... |

Test: Compose to `pc0@lan.com`, Send ("Mail Sent Successfully"), then on PC0 click **Receive**.

**Limit to remember:** Packet Tracer gives **one mail domain per server**. With one server, give the other group a different domain in their email addresses (as above). With two servers, each server gets its own domain and DNS A records for both.

### Web through the CNAME

Server0, Services, HTTP: HTTP and HTTPS **On**. On a PC browser open `http://web.lan.com` (same page as `www.lan.com`).

---

## 4. HTTP and HTTPS packet movement (Exercise I, item 6)

1. Bottom-right, click **Simulation**.
2. **Edit Filters**: Show All/None twice to clear, then tick **HTTP**, **HTTPS**, **DNS**.
3. In the browser enter `http://web.lan.com`, Go. Press **Capture / Forward** repeatedly and watch the packet travel.
4. Screenshots: the Event List with HTTP rows, and one packet's **PDU Information**, **OSI Model** tab (HTTP at Layer 7).
5. **Reset Simulation**, repeat with `https://web.lan.com`, screenshot the Event List (HTTPS rows) and one PDU window.
6. Switch back to **Realtime**.

Expect DNS first, then HTTP (or HTTPS).

---

## 5. NAT (Exercise II and the manual)

### The 4 jobs (every NAT type uses them)

| Job | Line | Hook |
|---|---|---|
| **WHO** is inside | `access-list N permit <network> <wildcard>` | ACL names the people |
| **WHAT** public address | pool, or a WAN interface, or a fixed address | |
| **BIND** them | `ip nat inside source ...` | The glue line |
| **MARK** the doors | LAN port `ip nat inside`, WAN port `ip nat outside` | Two doors |

The three NAT types differ **only in the BIND line**.

### Templates

```
STATIC (1 private to 1 public, for servers)
ip nat inside source static <private IP> <public IP>

DYNAMIC (pool)
ip nat pool NAME <first public> <last public> netmask <mask>
access-list N permit <LAN network> <wildcard>
ip nat inside source list N pool NAME

PAT / OVERLOAD (many private to one public)
access-list N permit <LAN network> <wildcard>
ip nat inside source list N interface <WAN port> overload
   (or: ip nat inside source list N pool NAME overload)

MARK THE DOORS (all types)
interface <LAN port>
 ip nat inside
interface <WAN port>
 ip nat outside
```

Verify: `show ip nat translations`, `show ip nat statistics`. Reset: `clear ip nat translation *`.

Reading a translation line: **Inside local** = the private host, **Inside global** = its public address, **Outside** columns = the server it is talking to.

### Exercise II worked scenario

Left LAN uses PAT, right LAN uses a dynamic pool, servers are on the right so Router1 also gets a static mapping for Server1.

| Network | Subnet |
|---|---|
| LAN A (Router0 side) | 192.168.8.0/24 |
| LAN B (Router1 side) | 192.168.59.0/24 |
| Router link | 59.59.1.0/30 (R0 = .1, R1 = .2) |
| Router1 public pool | 59.59.2.20 to 59.59.2.30 |
| Server1 public (static) | 59.59.2.10 |

| Device | IP | Gateway | DNS |
|---|---|---|---|
| Server0 | 192.168.8.59 | 192.168.8.1 | 59.59.2.10 |
| PC0, PC1, Laptop0 | 192.168.8.20, .21, .22 | 192.168.8.1 | 59.59.2.10 |
| Server1 | 192.168.59.8 | 192.168.59.1 | 192.168.59.8 |
| PC2, PC3 | 192.168.59.22, .23 | 192.168.59.1 | 192.168.59.8 |

```
Router0:
interface g0/0
 ip address 192.168.8.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 59.59.1.1 255.255.255.252
 no shutdown
ip route 59.59.2.0 255.255.255.0 59.59.1.2
access-list 1 permit 192.168.8.0 0.0.0.255
ip nat inside source list 1 interface g0/1 overload
interface g0/0
 ip nat inside
interface g0/1
 ip nat outside

Router1:
interface g0/0
 ip address 192.168.59.1 255.255.255.0
 no shutdown
interface g0/1
 ip address 59.59.1.2 255.255.255.252
 no shutdown
ip nat pool POOL1 59.59.2.20 59.59.2.30 netmask 255.255.255.0
access-list 1 permit 192.168.59.0 0.0.0.255
ip nat inside source list 1 pool POOL1
ip nat inside source static 192.168.59.8 59.59.2.10
interface g0/0
 ip nat inside
interface g0/1
 ip nat outside
```

Server1 services: HTTP On, DNS On (`www.lab.com` A record to `59.59.2.10`), EMAIL On with domain `lab.com` and users `laptop0`/`pass0`, `pc2`/`pass2`.
Laptop0 mail client uses server **59.59.2.10** (goes through PAT and the static NAT). PC2 uses **192.168.59.8** (same LAN).

Tests: `ping 59.59.1.2` from PC0 (fails before NAT, works after), mail Laptop0 to `pc2@lab.com` then Receive on PC2, browser on PC0 to `http://www.lab.com`, then `show ip nat translations` on both routers.

### Karachi and Lahore scenario (from the manual, corrected)

```
Karachi (PAT):
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat pool ccna 50.0.0.1 50.0.0.1 netmask 255.0.0.0
ip nat inside source list 1 pool ccna overload
interface fa0/0
 ip nat inside
interface serial 2/0
 ip nat outside
ip route 200.0.0.0 255.255.255.0 192.168.2.2

Lahore (static for the server):
ip nat inside source static 192.168.3.2 200.0.0.10
interface fa0/0
 ip nat inside
interface serial 2/0
 ip nat outside
ip route 50.0.0.0 255.0.0.0 192.168.2.1
```

### Manual traps (copy-paste from the manual would fail)

| In the manual | Correct |
|---|---|
| ACL wildcard `0.255.255.255` for a /24 | `0.0.0.255` |
| `interface Serial 0/0/0` when the topology uses `Serial2/0` | Match the real port |
| Static routes via `100.0.0.x` (not on any link) | Next hops `192.168.2.2` and `192.168.2.1` |
| Static NAT of `192.168.3.1` (the router) | The server, `192.168.3.2` |

---

## 6. Wireshark of NAT (from the manual)

Compare the same packet in the home-side and ISP-side traces.

| Field | Home side | ISP side |
|---|---|---|
| Source IP | Private (192.168.x.x) | **Public (changed)** |
| Source port | Client's port | May change (PAT) |
| Destination IP and port | Server | Unchanged |
| IP and TCP checksums | Original | **Recomputed** |
| Replies | Return to the public address and port | Router translates back to private |

Use the `http` filter to cut noise.

---

## 7. Error decoder

| What you see | Cause and fix |
|---|---|
| `% X overlaps with Y` | Wrong mask on a second interface. Retype with the right mask |
| ACL command rejected | You typed `/24`. Use `192.168.8.0 0.0.0.255` |
| `show ip nat translations` empty | Missing `ip nat inside` or `outside`, wrong ACL wildcard, or the traffic never started |
| NAT config has no effect | `list N` does not match the ACL number you created |
| Cannot reach the server's public IP | Missing static NAT line, or missing static route toward the pool |
| `Please define a hostname` / `domain-name` (SSH) | Set hostname and `ip domain-name` before the key |
| SSH `Connection refused` / timeout | Missing `transport input ssh`, `login local`, or the key |
| Switch SSH times out | VLAN 1 needs an IP and `no shutdown`, plus `ip default-gateway` |
| Wireless PC cannot connect | Wrong key, or router page not saved |
| Wired and wireless cannot talk | Switch cable is in the Internet port, move it to Ethernet 1 |
| Mail will not send | SMTP/POP3 off, wrong server IP, or DNS record missing |

---

## 8. My own mistakes from Lab 11 (check these first when stuck)

1. Put the switch cable in the wireless router's **Internet** port (cost most of a day).
2. Used the **Security** tab (firewall) instead of Wireless, Wireless Security.
3. Left PC0 on an old static address after changing the plan.
4. `HELLO12345` as a WEP key (not hex).
5. `/24` inside an ACL, skipped the `ip nat inside` / `outside` lines, wrong ACL number.
6. Forgot that a CNAME needs an A record to point at.

---

## 9. Screenshots checklist

**Exercise I:** router Basic Wireless Settings (SSID), Wireless Security (WEP key), PC Wireless "connected", topology with dotted lines, ping tests, SSH configs and `show ip ssh`, SSH login from PC2 to the router and the switch, DNS record list, Configure Mail windows, sent and received mail, `web.lan.com` in the browser, HTTP and HTTPS Simulation event lists and PDU windows.

**Exercise II:** topology, `show ip interface brief` on both routers, NAT config on both, `show ip nat translations` on both (after the tests), mail sent from Laptop0 and received on PC2, the website loaded on PC0.

---

## 10. Fill-in cards (cover the answers, say them, then check)

1. Static NAT: `ip nat inside ______ ______ <private> <public>`
2. PAT: `ip nat inside source list 1 ______ g0/1 ______`
3. Dynamic pool: `ip nat ______ NAME 50.0.0.10 50.0.0.20 ______ 255.255.255.0`
4. LAN port gets `ip nat ______`, WAN port gets `ip nat ______`.
5. ACL for 10.1.1.0/24 with ACL number 5: `access-list 5 permit ______ ______`
6. SSH key: `crypto key generate rsa general-keys ______ 1024`
7. VTY lines: `transport input ______` and `login ______`
8. Test SSH from a PC: `ssh -l ______ <ip>`
9. WEP key: ____ digits, characters 0-9 and ____
10. A CNAME record points to a ______, not an IP.
11. Verify NAT: `show ip nat ______`
12. Switch needs a management IP on `interface ______` and `ip ______-gateway <ip>`.

**Answers:** 1 source static. 2 interface, overload. 3 pool, netmask. 4 inside, outside. 5 10.1.1.0 0.0.0.255. 6 modulus. 7 ssh, local. 8 the username (for example admin). 9 10, A-F. 10 name (another DNS name). 11 translations. 12 vlan 1, default.

---

## 11. Blank-page drills (write first, then check the key)

**Drill 1 (static plus PAT).** Router R1: LAN 172.16.8.0/24 on g0/0, WAN g0/1 with address 203.0.113.1/30. The web server 172.16.8.10 must be reachable at 203.0.113.10. All other LAN hosts share the WAN address. Write the full NAT config.

**Drill 2 (dynamic).** LAN 10.5.0.0/16 on g0/0, WAN s0/0/0. Pool named EXAM from 100.0.0.5 to 100.0.0.9, mask 255.255.255.0, ACL number 7. Write the full config.

**Drill 3 (SSH on a switch).** Management IP 192.168.5.2/24, gateway 192.168.5.1, user `exam` with password `pass123`, domain `exam.com`, hostname SW1. Write all commands.

### Answer key

```
Drill 1:
access-list 1 permit 172.16.8.0 0.0.0.255
ip nat inside source static 172.16.8.10 203.0.113.10
ip nat inside source list 1 interface g0/1 overload
interface g0/0
 ip nat inside
interface g0/1
 ip nat outside

Drill 2:
ip nat pool EXAM 100.0.0.5 100.0.0.9 netmask 255.255.255.0
access-list 7 permit 10.5.0.0 0.0.255.255
ip nat inside source list 7 pool EXAM
interface g0/0
 ip nat inside
interface s0/0/0
 ip nat outside

Drill 3:
hostname SW1
ip domain-name exam.com
interface vlan 1
 ip address 192.168.5.2 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.5.1
username exam secret pass123
crypto key generate rsa general-keys modulus 1024
ip ssh version 2
line vty 0 15
 transport input ssh
 login local
```
