# CCNA Task 9: Inter-VLAN Routing and First-Hop Redundancy

## 🎯 Objective
Configure inter-VLAN routing using the Router-on-a-Stick method, implement HSRP (Hot Standby Router Protocol) for gateway redundancy, and test failover by simulating a primary router failure.

## 🗺️ Topology
![Topology](./topology.jpg)

*Dual-router redundant gateway topology connected via 802.1Q trunk links to Switch1, illustrating the post-shutdown state where Router1's downlink is down (red) and Router2 actively forwards traffic (green).*

---

## ⚙️ Configuration Summary

### 1. Layer 2 Switch Configuration
*   Created VLAN 10 and VLAN 20.
*   Assigned access ports `Fa0/1` (VLAN 10) and `Fa0/2` (VLAN 20).
*   Configured uplinks `Fa0/24` and `Fa0/23` as 802.1Q trunks toward Router 1 and Router 2.

![Switch Config](./switch.jpg)

### 2. Router 1 (Active Gateway)
*   Enabled physical interface `G0/0` (`no shut`).
*   Configured subinterfaces `G0/0.10` (192.168.10.2/24) and `G0/0.20` (192.168.20.2/24) with `encapsulation dot1q`.
*   Configured HSRP Group 1 and 2 with **Priority 150** and **Preempt** enabled.

![Router 1 Config](./router1.jpg)

### 3. Router 2 (Standby Gateway)
*   Enabled physical interface `G0/0`.
*   Configured subinterfaces `G0/0.10` (192.168.10.3/24) and `G0/0.20` (192.168.20.3/24).
*   Configured HSRP Group 1 and 2 with **Default Priority (100)**.

![Router 2 Config](./router2.jpg)

### 4. PC Configuration
PC1 is configured with a static IP and points its default gateway to the **HSRP Virtual IP** (192.168.10.1), not the physical router IP.

![PC1 IP Address](./pc1-ipadd.jpg)
![PC1 Default Gateway](./pc1-gate.jpg)

---

## 🔍 Critical Analysis: HSRP Election & Failover

HSRP uses multicast Hello packets to elect an Active router. The router with the highest priority becomes Active and assumes the Virtual IP and Virtual MAC address.

### State 1: Normal Operation (Router 1 Active)
Because Router 1 has Priority 150 (higher than Router 2's default 100), it wins the election and becomes the Active gateway for both VLANs.

![HSRP Before Failover](./show-standby-brief.jpg)

### State 2: The Failover Event
While a continuous ping was running from PC1 to PC2, I administratively shut down Router 1's `G0/0` interface. 
*   Router 2 stopped receiving Hello messages.
*   After the 10-second Hold timer expired, Router 2 transitioned from *Standby* to *Active*.
*   Router 2 issued **Gratuitous ARP** frames so Switch1 immediately updated its MAC address table to point traffic toward Router 2.

![Ping Failover Test](./ping.jpg)

### State 3: Post-Failover (Router 2 Active)
Router 2 is now the Active gateway. The ping output shows a brief timeout during the convergence, but connectivity resumes without changing any IP configurations on the PCs.

![HSRP After Failover](./show-standby-brief-after-shutdown.jpg)

---

## 🧠 Architectural Deep Dive

### Preemption
Because `standby 1 preempt` is configured on Router 1, if it comes back online, it will automatically reclaim the Active role from Router 2, returning the network to its intended state.

### Router-on-a-Stick vs. Layer 3 Switch (SVI)
While this lab uses Router-on-a-Stick (cost-effective for small networks), a Layer 3 Switch using Switch Virtual Interfaces (SVIs) is the enterprise standard.

| Criterion | Router-on-a-Stick | Layer 3 Switch (SVI) |
| :--- | :--- | :--- |
| **Forwarding** | Software-based routing on an external router | Hardware-based ASIC switching at wire speed |
| **Bandwidth** | Bottlenecked by the single physical trunk link | Internal backplane handles multi-gigabit throughput |
| **Scalability** | Best for small branches with few VLANs | Enterprise standard for hundreds of VLANs |

---

## 📁 Lab Files
*   📄 [**View Full Detailed Lab Report (PDF)**](./CCNA-Task-9-Inter-VLAN-Routing-and-First-Hop-Redundancy.pdf)
*   💻 [**Download Packet Tracer Lab File (.pkt)**](./task9.pkt)
