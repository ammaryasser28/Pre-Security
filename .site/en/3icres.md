> **Goal of this section:**  
> You'll understand how the subnet mask splits an IP address into a network part and a host part, and you'll learn to read CIDR notation like `/24` and `/26` and calculate the network address, the broadcast address, and the number of hosts in any subnet. You'll also see why this skill comes up every day as a SOC analyst, in firewall rules and SIEM queries.

---

## Table of Contents

- [Overview](#overview)
- [IPv4 in Binary](#ipv4-in-binary)
- [Network Part vs Host Part](#network-part-vs-host-part)
- [The Subnet Mask](#the-subnet-mask)
- [CIDR Notation](#cidr-notation)
- [Calculating a Subnet Step by Step](#calculating-a-subnet-step-by-step)
- [Splitting a Network Into Subnets](#splitting-a-network-into-subnets)
- [Same Subnet or Through the Gateway?](#same-subnet-or-through-the-gateway)
- [CIDR Cheat Sheet](#cidr-cheat-sheet)
- [SOC Analyst Perspective](#soc-analyst-perspective)
- [Summary](#summary)

---

## Overview

Every device on a network has an **IP address** like `192.168.1.25`, and with it a **subnet mask** like `255.255.255.0`. The IP alone isn't enough, because the device needs to know **the boundaries of its network**: which devices are on the same network so it can talk to them directly, and which are outside and must be reached through the **default gateway**.

**Subnetting** is dividing a large network into smaller networks called **subnets**. **CIDR (Classless Inter-Domain Routing)** is the short way we write a subnet's size, like `192.168.1.0/24`.

> [!NOTE]
> Think of an IP address like a home address: `192.168.1` is the street name (the network), and `25` is the house number (the host). The subnet mask is what tells you where the street ends and the house number begins.

---

## IPv4 in Binary

An IPv4 address is **32 bits** long, split into **4 octets**, each octet holding **8 bits** with a value from `0` to `255`.

```text
192      .168      .1        .25
11000000 .10101000 .00000001 .00011001
```

Each bit in the octet has a value, and their sum is the octet's number:

| Bit | 1st | 2nd | 3rd | 4th | 5th | 6th | 7th | 8th |
|---|---|---|---|---|---|---|---|---|
| **Value** | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

Example: `25` = `16 + 8 + 1` = `00011001`.

> [!TIP]
> You don't need to convert every IP to binary in real work. You only need to understand the idea, so you know why subnets come in sizes like 256, 128, 64, and 32: they're all powers of 2.

---

## Network Part vs Host Part

The 32 bits are split into two parts:

- **Network bits:** identify the network itself, and every device in the same subnet has the same network bits.
- **Host bits:** identify the device inside the network.

```mermaid
flowchart LR
    IP["192.168.1.25 /24"] --> N["Network part: first 24 bits<br/>192.168.1"]
    IP --> H["Host part: last 8 bits<br/>.25"]
```

The more network bits there are, the fewer host bits remain, so the subnet gets smaller and holds fewer devices.

---

## The Subnet Mask

The **subnet mask** is also a 32-bit number. It starts with **consecutive 1s** where the network bits are, followed by **0s** where the host bits are.

```text
255      .255      .255      .0
11111111 .11111111 .11111111 .00000000
|<------- 24 network bits ------>|<-host->|
```

| Subnet Mask | 1s | Meaning |
|---|---|---|
| `255.0.0.0` | 8 | Only the first octet is the network |
| `255.255.0.0` | 16 | The first two octets are the network |
| `255.255.255.0` | 24 | The first three octets are the network |
| `255.255.255.192` | 26 | Three octets plus the first 2 bits of the fourth |

> [!IMPORTANT]
> The 1s in a subnet mask must be **consecutive from the left**. A mask like `255.255.0.255` isn't possible; it isn't a valid subnet mask.

---

## CIDR Notation

Instead of writing the full subnet mask, we write **the number of 1s** after a slash `/`. This is called **CIDR notation** or the **prefix length**.

| CIDR | Subnet Mask |
|---|---|
| `/8` | `255.0.0.0` |
| `/16` | `255.255.0.0` |
| `/24` | `255.255.255.0` |
| `/26` | `255.255.255.192` |
| `/32` | `255.255.255.255` |

So when you see `10.20.0.0/16` it means: the first 16 bits are the network, and the remaining 16 bits are for devices.

### Why Is It Called Classless?

There used to be a system called **classful addressing**: Class A was always `/8`, Class B always `/16`, and Class C always `/24`. This wasted a lot of addresses, because a company that needed 500 devices had to take a whole Class B with 65,534 addresses. **CIDR** removed that idea and lets any network take whatever prefix fits its size exactly.

---

## Calculating a Subnet Step by Step

Take this example: **`192.168.1.100/26`**. We want the network address, the broadcast address, and the range of hosts.

**Step 1: how many host bits?**  
`32 - 26 = 6` host bits.

**Step 2: the subnet size**  
`2^6 = 64` addresses in the subnet.

**Step 3: where do the subnets start?**  
Since the size is 64, the subnets in the last octet start at: `0`, `64`, `128`, `192`.

**Step 4: which one is our IP in?**  
`100` is between `64` and `127`, so the subnet is `192.168.1.64`.

**Step 5: the result**

| Item | Value | Explanation |
|---|---|---|
| **Network Address** | `192.168.1.64` | The first address; it represents the network itself and isn't given to a device |
| **First Usable Host** | `192.168.1.65` | The first address that can be given to a device |
| **Last Usable Host** | `192.168.1.126` | The last address that can be given to a device |
| **Broadcast Address** | `192.168.1.127` | The last address; anything sent to it reaches every device in the subnet |
| **Usable Hosts** | `62` | `64 - 2` (we subtract the network and broadcast addresses) |

### The Same Calculation in Binary

The device itself works it out with an operation called **AND** between the IP and the mask (a bit is 1 only if both are 1):

```text
IP   (last octet)  100 = 01100100
Mask (last octet)  192 = 11000000
AND                       01000000 = 64  -> Network: 192.168.1.64
```

> [!TIP]
> The rule you'll use for the rest of your career: **number of hosts = 2^(host bits) - 2**. The 2 we subtract are the network address and the broadcast address.

---

## Splitting a Network Into Subnets

A company has `192.168.1.0/24` (254 hosts) and wants to split it into 4 separate departments: HR, Finance, IT, and Guests.

To split into 4 we need **2 more bits** (`2^2 = 4`), so the prefix becomes `/26`:

| Subnet | Network | Usable Range | Broadcast | Department |
|---|---|---|---|---|
| 1 | `192.168.1.0/26` | `.1` – `.62` | `.63` | HR |
| 2 | `192.168.1.64/26` | `.65` – `.126` | `.127` | Finance |
| 3 | `192.168.1.128/26` | `.129` – `.190` | `.191` | IT |
| 4 | `192.168.1.192/26` | `.193` – `.254` | `.255` | Guests |

```mermaid
flowchart TB
    BIG["192.168.1.0/24<br/>254 hosts"] --> S1["192.168.1.0/26<br/>HR"]
    BIG --> S2["192.168.1.64/26<br/>Finance"]
    BIG --> S3["192.168.1.128/26<br/>IT"]
    BIG --> S4["192.168.1.192/26<br/>Guests"]
```

> [!NOTE]
> This split is the foundation that **network segmentation** and **VLANs**, which you'll study in the Introduction, are built on: each department in its own subnet, and the firewall controls who can talk to whom.

---

## Same Subnet or Through the Gateway?

Before any device sends a packet, it asks one question: **is the device I want to talk to in my subnet?**

```mermaid
flowchart TD
    A["Host wants to send to a destination IP"] --> B{"Destination in my subnet?<br/>Compare network parts"}
    B -->|"Yes"| C["Send directly<br/>ARP for the destination MAC"]
    B -->|"No"| D["Send to the Default Gateway<br/>ARP for the gateway MAC"]
```

Example: a device at `192.168.1.100/26`:

- Wants to talk to `192.168.1.90` → in the same subnet (`.64` – `.127`) → sends directly.
- Wants to talk to `192.168.1.150` → in another subnet (`.128`) → sends to the gateway.

> [!WARNING]
> If the subnet mask is set wrong on a device, it will think devices outside the network are inside (or the other way round), and connections will fail in strange ways. This is one of the most common causes of network problems.

---

## CIDR Cheat Sheet

| CIDR | Subnet Mask | Total Addresses | Usable Hosts |
|---|---|---|---|
| `/8` | `255.0.0.0` | 16,777,216 | 16,777,214 |
| `/16` | `255.255.0.0` | 65,536 | 65,534 |
| `/24` | `255.255.255.0` | 256 | 254 |
| `/25` | `255.255.255.128` | 128 | 126 |
| `/26` | `255.255.255.192` | 64 | 62 |
| `/27` | `255.255.255.224` | 32 | 30 |
| `/28` | `255.255.255.240` | 16 | 14 |
| `/29` | `255.255.255.248` | 8 | 6 |
| `/30` | `255.255.255.252` | 4 | 2 |
| `/32` | `255.255.255.255` | 1 | Exactly one device |

> [!TIP]
> `/32` means a single IP. You'll see it a lot in firewall rules and blocklists when the rule targets one specific device.

---

## SOC Analyst Perspective

CIDR shows up everywhere in SOC work:

| Where | Example | What You Need to Understand |
|---|---|---|
| **Firewall Rules** | `deny tcp 0.0.0.0/0 -> 10.10.5.0/24 port 3389` | `0.0.0.0/0` means any IP in the world |
| **SIEM Queries** | `src_ip IN 10.0.0.0/8` | You're searching for all internal IPs |
| **Private Ranges** | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Any IP in these ranges is internal (RFC 1918) |
| **Threat Intel / Blocklists** | `203.0.113.0/24` | That block covers 256 addresses, not just one |
| **Scope of a Scan** | `nmap 192.168.1.0/24` | The scan covers 256 addresses |

> [!IMPORTANT]
> When you see an alert with a source IP, the first question is: **is this IP internal or external?** If it's in `10.0.0.0/8`, `172.16.0.0/12`, or `192.168.0.0/16` it's internal, and that changes the whole investigation. A connection from an internal machine to an unusual external IP on an uncommon port could be **C2 traffic**.

> [!TIP]
> When you investigate **lateral movement**, subnets matter a lot: a device in the Guests subnet (`192.168.1.192/26`) trying to reach a server in the Finance subnet (`192.168.1.64/26`) is a connection that shouldn't happen at all.

---

## Summary

- An **IPv4 address** is 32 bits split into 4 octets, each from 0 to 255.
- The IP is split into a **network part** and a **host part**, and the **subnet mask** sets the boundary between them (1s for the network and 0s for the hosts).
- **CIDR notation** (`/24`, `/26`) is the number of network bits, and it's the short way of writing the subnet mask.
- Subnet size = `2^(host bits)`, and the number of hosts = `2^(host bits) - 2`, because the first address is the **network address** and the last is the **broadcast**.
- A device decides whether to send directly or to the **default gateway** by comparing its network part with the other device's network part.
- As a SOC analyst, you'll meet CIDR in firewall rules, SIEM queries, and blocklists, and the private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) tell you immediately whether an IP is internal or external.
