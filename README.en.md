*This project has been created as part of the 42 curriculum by mvignes.*

# Net_Practice

## Table of Contents

- [Description](#description)
- [Fundamental Concepts](#fundamental-concepts)
	- [IP Address](#ip-address)
	- [Subnet Mask](#subnet-mask)
	- [Network & Address Range](#network--address-range)
	- [Routing](#routing)
- [Levels & Exercises](#levels--exercises)
	- [Level 1 — Two hosts, same network](#level-1--two-hosts-same-network)
	- [Level 2 — Strict mask between two machines](#level-2--strict-mask-between-two-machines)
	- [Level 3 — Switch and shared network](#level-3--switch-and-shared-network)
	- [Level 4 — Simple router](#level-4--simple-router)
	- [Level 5 — Default routes](#level-5--default-routes)
	- [Level 6 — Internet and default route](#level-6--internet-and-default-route)
	- [Level 7 — Separate subnets via a router](#level-7--separate-subnets-via-a-router)
	- [Level 8 — Multiple routers](#level-8--multiple-routers)
	- [Level 9 — Complex topology](#level-9--complex-topology)
	- [Level 10 — Full multi-network configuration](#level-10--full-multi-network-configuration)
- [Resources](#resources)

---

## Description
### Overview
- **NetPractice** is a practical introduction to the fundamental concepts of modern computer networks.
- Through a series of hands-on exercises, the project focuses on understanding and applying the basics of **TCP/IP configuration** in small-scale networks.
- The project is divided into 10 progressive levels, each representing a specific networking scenario to analyze and configure.
- All exercises are performed within a **simulated network environment** accessible via a web browser.

## Objectives
- The main objective of this project is to learn how devices communicate within a network by properly configuring:
	- **IP Addresses**.
	- **Subnet masks and logic**.
	- **Default gateways**.
- In order to achieve this goal, we learned:
		- How hosts are connected via a **router**.
		- How **subnets** are structured.
		- How proper **addressing** ensures successful communication between different network segments.

---

## Fundamental Concepts

### IP Address

An IPv4 address is composed of **4 bytes** (32 bits), written in the format `A.B.C.D`.

```
Exemple : 192.168.1.42
```

It uniquely identifies an interface on a network. Two machines on the **same physical network** must have addresses within the **same range**, defined by the mask.

> An invalid IP address (e.g., `104.93.23.338`) will be rejected — a byte cannot exceed 255.

### Subnet Mask

The mask separates the **network** part (common to all hosts on the network) from the **host** part (unique to each machine).

| Mask | CIDR Notation | Number of Usable Hosts |
|---|---|---|
| 255.0.0.0 | /8 | 16,777,214 |
| 255.255.0.0 | /16 | 65,534 |
| 255.255.255.0 | /24 | 254 |
| 255.255.255.128 | /25 | 126 |
| 255.255.255.252 | /30 | 2 |

**Golden Rule:** Two machines can communicate directly **if and only if** they are in the same subnet (same network part after applying the mask).

### Network & Address Range

For a given IP address and mask, we calculate:
```
Network Address		= IP AND Mask → first address (non-assignable)
Broadcast Address	= IP OR (NOT Mask) → last address (non-assignable)
Host Range = network address + 1 → broadcast address - 1
```

**Example with `192.168.1.0/24`:**
- Network: `192.168.1.0`
- Broadcast: `192.168.1.255`
- Hosts: `192.168.1.1` → `192.168.1.254`

### Routing

When a machine wants to send a packet:
1. It checks whether the destination is **within its subnet** → direct delivery.
2. Otherwise, it sends the packet to its **default gateway** (router).

A **routing table** contains entries in the following format:

```
Destination | Gateway (next hop)
0.0.0.0/0| 192.168.1.1	← default route (catch-all)
10.0.0.0/24 | 192.168.1.254 ← specific route
```

---

## Levels & Exercises
---

- ### Level 1 — Two hosts, same network

**Topology:** Two pairs of directly connected machines (without a router).

**What we learn:**
- Both machines must have IP addresses in **the same subnet**.
- Their masks must be **identical**.
- The addresses must be **different** (no duplicates on the same network).
- An address like `104.93.23.338` is **invalid** (338 > 255).

**Correction example:**
```
Interface A1: IP = 104.96.23.10 / Mask = 255.255.255.0
Interface B1: IP = 104.96.23.12 / Mask = 255.255.255.0
→ Same subnet 104.96.23.0/24
```

**Common mistake:** Assigning IPs that are too far apart, or an inconsistent mask between the two machines.

---

- ### Level 2 — Strict mask between two machines

**Topology:** Two directly connected machines, enforced mask.

**What we learn:**
- With a `/30` mask (255.255.255.252), only **2 host addresses** are available.
- The mask determines the size of the network; you must choose IPs within the correct range.
- Loopback (`127.x.x.x`) and broadcast addresses are reserved.

**Pitfall:** Choosing IPs that seem close but fall into different subnets because of the mask.

---
- ### Level 3 — Switch and shared network

**Topology:** A switch connects 3 or more machines.

**What we learn:**
- A switch does **no routing**: all machines connected to it are in the **same network**.
- All interfaces connected to the switch must have the **same mask** and addresses within the **same range**.

**Rule:** `N` machines on a switch = `N` addresses in the same subnet.

---

- ### Level 4 — Simple router

**Topology:** A router connects two distinct networks.

**What we learn:**
- A router has **multiple interfaces**, each in a different network.
- Machines on each side of the router need a **route** to reach the other network.
- A machine's gateway = the address of the router's interface **within its own network**.

**Diagram:**
```
[Machine A] — network 192.168.1.0/24 — [Router] — network 10.0.0.0/24 — [Machine B]
A : 192.168.1.2			R1 : 192.168.1.1
GW : 192.168.1.1		R2 : 10.0.0.1
B : 10.0.0.2
GW : 10.0.0.1
```
---
- ### Level 5 — Default routes

**Topology:** Hosts with routing tables to configure.

**What we learn:**
- The **default route** `0.0.0.0/0` acts as a safety net: any packet without a specific route goes through it.
- It points to the router's gateway.
- You can have specific routes for certain networks and a default route for everything else.
---
- ### Level 6 — Internet and default route

**Topology:** A local network connected to the Internet via a router.

**What we learn:**
- The Internet is represented by `8.8.8.0/24` or a public IP.
- You must configure a default route on both the hosts **and** the router to reach the Internet.
- **Private** ranges (`10.x.x.x`, `172.16-31.x.x`, `192.168.x.x`) are not routable on the public Internet.
---
- ### Level 7 — Separate subnets via a router

**Topology:** 3 distinct networks connected by routers.

**What we learn:**
- Two different networks **can** use the same IP ranges **if they are never interconnected**.
- If two networks are connected (directly or via routers), their ranges must be **distinct and non-overlapping**.
- Subnet planning (subnetting) becomes critical.

**Allowed example:**


```
Network A (isolated): 192.168.0.0/24
Network B (isolated): 192.168.0.0/24← same range is OK if never connected together
```

**Forbidden example:**
```
Network A → Router → Network B
A: 10.0.0.0/24	and	B: 10.0.0.0/24← CONFLICT, the router won't know where to send packets
```
---
- ### Level 8 — Multiple routers

**Topology:** Two routers in series, multiple hosts.

**What we learn:**
- Each link between routers is **a network in its own right** (often a `/30`).
- Routers' routing tables must be complete: each router must know the path to all networks.
- You must think about the path in **both directions** (outbound AND return).

**Checklist:**
- [ ] Each interface in a distinct subnet
- [ ] Router R1 knows how to reach networks behind R2
- [ ] Router R2 knows how to reach networks behind R1
---
- ### Level 9 — Complex topology

**Topology:** A mix of switches, routers, and multiple hosts.

**What we learn:**
- Combining all previous concepts.
- Identifying independent subnets within a complex diagram.
- A machine can have multiple configured routes.
- Networks that are not connected can reuse the same IP ranges without conflict.

**Recommended method:**
1. Identify all network segments (between each switch/router pair).
2. Assign a unique IP range to each connected segment.
3. Configure routes step-by-step from one node to the next.
---
- ### Level 10 — Full multi-network configuration

**Topology:** Full network with Internet, multiple routers, and hosts.

**What we learn:**
- Complete integration: IP, masks, routes, gateways, Internet.
- Importance of **global consistency**: an error in an intermediary router breaks the entire chain.
- Verify that packets can complete the **round trip** (outbound and return).

---

## Instructions
### Installation details
To be able to run the simulated networking environment:
1. Download the file attached to the project's page.
2. Extract the files into any folder of your choice.
3. In this folder, run the `run.sh` file. It will launch a web server and open your preferred web browser to the dedicated page.
4. Once the interface is open, you can select one of these two modes:
	- Training mode: Practice by entering your login in order to use your personal configuration.
	- Evaluation mode:	Practice on a random configuration (suitable for evaluations).


- ### Useful console command
```
document.querySelectorAll('input:not(:disabled):not([type="button"])').forEach(_ => _.value="")
```




## Resources

### General notions
- [HTB ACADEMY: NETWORK FOUNDATIONS](https://academy.hackthebox.com/module/289/section/3235) Hack-The-Box Academy, 'Introduction to Networks' module.
- [42-Juperez.notion.site](https://42-juperez.notion.site/NetPractice-15011e1bcbae80eebadbe339fdec0be7) [fr] Netpractice Concepts and Vocabulary Definitions.
- [CIDR Block: definition](https://www.sfeir.dev/bloc-cidr-definition/) [fr] What is this `/24` notation...
- [inetdoc.net](https://www.inetdoc.net/articles/index.html#net-sect) [fr] Guides/Articles/Exercises on various concepts such as Network Config, IPv4 addressing, subnet segmentation, etc.
- [Net Practice video peer](https://www.youtube.com/watch?v=HQUw0CfQWAM) Project summary video.

### Hardware (Router & Switches)
- [Wiki: Router](https://en.wikipedia.org/wiki/Router_(computing))
- [Wiki: Switch](https://en.wikipedia.org/wiki/Network_switch)

### OSI model
- [Wiki: OSI model](https://en.wikipedia.org/wiki/OSI_model)

### TCP/IP addressing
- [Wiki: Internet Protocol suite](https://en.wikipedia.org/wiki/Internet_protocol_suite)
- [Wiki: Transmission Control Protocol](https://en.wikipedia.org/wiki/Transmission_Control_Protocol)
- [Wiki: Internet Protocol](https://en.wikipedia.org/wiki/Internet_Protocol)
- [Microsoft.com: Understand TCP/IP addressing and subnetting basics](https://learn.microsoft.com/en-us/troubleshoot/windows-client/networking/tcpip-addressing-and-subnetting)

### IPv4
- [Wiki: list of reserved IP addresses](https://en.wikipedia.org/wiki/List_of_reserved_IP_addresses)

### Subnet masks
- [Wiki: Subnet](https://en.wikipedia.org/wiki/Subnetwork)
- [Ytb: TCP/IP and Subnet Masking](https://www.youtube.com/watch?v=EkNq4TrHP_U) [~180min]

### Default gateways
- [Wiki: Default gateway](https://en.wikipedia.org/wiki/Default_gateway)

#### Artificial intelligence (Gemini) was used for the following tasks: Understanding of the subject and help with the translation into English of the README.

	Checking the README compliance with 42 project requirements.

	Technical translation of the content.
