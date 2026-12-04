# CCNA Task 8: OSPFv2 Single-Area Configuration

## 🎯 Objective

The objective of this lab is to configure **OSPFv2 (Open Shortest Path First version 2)** in a single-area network, understand the neighbor adjacency process, manipulate OSPF metrics (cost), and troubleshoot common adjacency issues such as the `EXSTART` state.

---

## 📚 Module 1: OSPF Fundamentals

OSPF is a **Link-State Routing Protocol**. Unlike distance-vector protocols such as RIP, OSPF routers do not simply exchange their routing tables. Instead, they build a complete representation of the network topology using the **Link-State Database (LSDB)** and calculate the shortest paths using Dijkstra's **Shortest Path First (SPF)** algorithm.

### Key OSPF Concepts

- **Areas:** OSPF uses a hierarchical design to improve scalability. All routers in this lab belong to **Area 0**, the backbone area.
- **Router ID:** A unique 32-bit identifier formatted like an IPv4 address. The selection priority is:
  1. Manually configured Router ID.
  2. Highest IP address on an active loopback interface.
  3. Highest IP address on an active physical interface.
- **Cost Metric:** OSPF selects the best route based on cost. The default reference bandwidth is 100 Mbps.

  **Formula:**

  `OSPF Cost = Reference Bandwidth / Interface Bandwidth`

  Examples:
  - FastEthernet: Cost 10
  - GigabitEthernet: Cost 1

---

## 🗺️ Module 2: Network Topology

![OSPF Network Topology](./topology.jpg)

I built a multi-router topology to simulate a corporate WAN environment.

Router 1 and Router 3 are connected directly, but they also have an alternative path through Router 2. This topology allows testing OSPF path selection and understanding how routing decisions change when interface costs are modified.

---

## ⚙️ Module 3: Configuration & Methodology

### 1. Router ID and OSPF Activation

I manually configured the Router IDs to ensure predictable OSPF behavior.

Without manual configuration, a router may select an unintended interface IP as its Router ID, potentially causing unexpected behavior when interfaces change.

![OSPF Configuration](./config-ospf.jpg)

**Router 1 Configuration:**

```cisco
router ospf 1
 router-id 1.1.1.1
 network 10.1.1.0 0.0.0.255 area 0
 network 192.168.1.0 0.0.0.255 area 0
```

### 2. Passive Interfaces

I configured the LAN-facing interface as passive:

```cisco
passive-interface g0/0
```

**Why?**

OSPF sends Hello packets through interfaces participating in the OSPF process. On LAN-facing interfaces, sending these packets toward end-user networks is unnecessary.

A passive interface allows the connected network to be advertised through OSPF while preventing OSPF Hello packets from being sent through that interface.

---

## 🔍 Module 4: Troubleshooting and Critical Analysis

### 1. The EXSTART State Issue

After configuring the routers, I used the following command to inspect OSPF neighbors:

```cisco
show ip ospf neighbor
```

The adjacency became stuck in the `EXSTART` state instead of reaching `FULL`.

![OSPF Neighbor Troubleshooting](./config2.jpg)

**Understanding EXSTART**

During the OSPF adjacency process, routers pass through several states:

`DOWN → INIT → 2-WAY → EXSTART → EXCHANGE → LOADING → FULL`

The `EXSTART` state is where routers negotiate Master/Slave roles and prepare for the exchange of Database Description (DBD) packets.

**Possible Cause: MTU Mismatch**

An MTU mismatch can prevent routers from successfully exchanging DBD packets.

For example, if one router uses an MTU of 1500 bytes and the other uses 1400 bytes, the adjacency may fail to progress.

**Troubleshooting Performed**

In Cisco Packet Tracer, I attempted the following recovery steps:

1. Shut down the affected interface.
2. Re-enabled the interface using `no shutdown`.
3. Reset the OSPF process using:

```cisco
clear ip ospf process
```

In a real Cisco environment, I would also verify and correct MTU consistency on both sides of the link.

### 2. OSPF Cost Manipulation

To influence OSPF path selection, I modified the interface cost manually using:

```cisco
interface g0/1
 ip ospf cost 100
```

By increasing the cost of the direct connection between Router 1 and Router 3, OSPF can select the alternative path through Router 2 if that path has a lower total cost.

This demonstrates how OSPF recalculates its SPF tree when routing metrics change.

---

## 🧠 Module 5: Key Takeaways

### 1. Hello and Dead Timers

OSPF requires matching Hello and Dead intervals between neighboring routers.

Default Ethernet values:

- Hello Interval: 10 seconds
- Dead Interval: 40 seconds

Timer mismatches can prevent OSPF neighbor adjacencies from forming.

### 2. DR/BDR Election

On multi-access networks, OSPF elects:

- **DR (Designated Router):** Coordinates LSA exchanges.
- **BDR (Backup Designated Router):** Takes over if the DR becomes unavailable.
- **DROTHER:** Other routers participating in the network.

This election reduces the number of required adjacencies.

### 3. OSPF Security

Running OSPF without authentication can expose the routing domain to unauthorized routing information.

An attacker with access to the routing network could attempt to inject false OSPF information and manipulate routing decisions.

In production environments, OSPF authentication should be configured according to the network's security requirements.

---

## 📁 Lab Files

| File | Description |
|---|---|
| `CCNA-Task-8-OSPFv2-Single-Area.pdf` | Detailed lab report |
| `topology.jpg` | Network topology |
| `config-ospf.jpg` | OSPF configuration |
| `config2.jpg` | OSPF neighbor troubleshooting |

### 📄 Detailed Lab Report

[**View Full Detailed Lab Report (PDF)**](./CCNA-Task-8-OSPFv2-Single-Area.pdf)

---

## ✅ Conclusion

This lab provided practical experience with OSPFv2 single-area configuration, Router ID selection, passive interfaces, neighbor adjacency formation, troubleshooting, and metric manipulation.

It also helped me understand how OSPF makes routing decisions and how interface costs influence the selection of alternative network paths.
