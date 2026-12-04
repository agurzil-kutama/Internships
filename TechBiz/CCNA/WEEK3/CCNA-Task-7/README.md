```markdown
# CCNA Task 7: Static and Default Routing

## 🎯 Objective
The goal of this lab is to master the routing table (RIB), understand Administrative Distance (AD), and configure both static and floating static routes. A floating static route is critical for redundancy in production networks, allowing a backup path to take over automatically if the primary link goes down.

> 📄 **Note:** The full topology diagram and `show ip route` verification screenshots are included in the attached PDF report.

---

## 📚 Module 1: Routing Fundamentals (NetAcad Deep Dive)

Before configuring routes, it is critical to understand how a router makes decisions. A router has two distinct operational planes:
1.  **The Control Plane:** The "brain" of the router. It builds the Routing Table (RIB) by running routing protocols (OSPF, EIGRP) or processing manually configured static routes. It does not forward user data.
2.  **The Data Plane:** The "muscle" of the router. It takes the best paths from the RIB, installs them into the Forwarding Information Base (FIB), and uses hardware (ASICs) to switch packets at wire speed.

### The Routing Table (RIB)
The Routing Table is the source of truth. If a network is not in the routing table, the router drops the packet. 
When a router receives a packet, it performs a **Longest Prefix Match**. For example, if the routing table has routes for `10.0.0.0/8` and `10.1.1.0/24`, a packet destined for `10.1.1.5` will take the `/24` route because it is a more specific match.

---

## 📚 Module 2: Static Routing Mechanics

Static routes are manually configured by an administrator. They do not adapt to network changes automatically and have an Administrative Distance of 1.

### Next-Hop vs. Exit-Interface
There are two ways to configure a static route: pointing to the **Next-Hop IP** or pointing to the **Exit-Interface**.

*   **Next-Hop IP (Recommended):** `ip route 192.168.2.0 255.255.255.0 10.0.0.2`
    *   *Why use it?* It forces the router to perform a **Recursive Lookup**. The router says, "To reach 192.168.2.0, I need to go to 10.0.0.2. Let me check my routing table again to see how to reach 10.0.0.2." It is highly stable, especially on multi-access networks (like Ethernet) where multiple devices share the same link.
*   **Exit-Interface (Directly Connected):** `ip route 192.168.2.0 255.255.255.0 G0/1`
    *   *Why use it?* It saves the router a lookup step. However, it is only recommended for point-to-point serial links. On Ethernet networks, using an exit interface without a next-hop can cause the router to ARP for *every single destination IP* in the remote subnet, which drains CPU and fills the ARP table.

---

## 📚 Module 3: Default Routing (Gateway of Last Resort)

A default route (`ip route 0.0.0.0 0.0.0.0 <next-hop>`) is the "gateway of last resort." 
*   **What it does:** It tells the router, "If you have a packet for a destination that you do not have a specific route for, send it out this interface."
*   **Real-World Use Case:** This is how your home router works. It has a default route pointing to your ISP. It doesn't know every network on the internet, so it just sends everything it doesn't recognize upstream.
*   **The Catch:** The default route is the *least specific* route (a /0). It will only be used if there is no Longest Prefix Match. 

---

## 📚 Module 4: Administrative Distance (AD) & Metrics

If a router learns two routes to the same destination from different sources, it must choose one. It uses **Administrative Distance (AD)** to decide.

**AD = Trustworthiness of the source. (Lower is better).**

| Route Source | Default AD | Why? |
| :--- | :--- | :--- |
| Directly Connected | 0 | The router is physically plugged into it. It is 100% trusted. |
| Static Route | 1 | Manually configured by an engineer. Highly trusted. |
| OSPF | 110 | Dynamically learned from a trusted protocol. |
| RIP | 120 | Old, less reliable protocol. |
| Floating Static | 200 | Manually configured backup. Not trusted until the primary fails. |

*Note: Once the ADs are tied (e.g., two OSPF routes to the same network), the router uses the **Metric** (cost) to break the tie.*

---

## ⚙️ Module 5: Lab Configuration & Methodology

I configured three separate networks connected by two routers. By default, routers only know about directly connected networks. 

### 1. Primary Static Routing
I configured static routes on both routers using the Next-Hop IP method for stability.

```text
! On Router 1
ip route 192.168.2.0 255.255.255.0 10.0.0.2

! On Router 2
ip route 192.168.1.0 255.255.255.0 10.0.0.1
```

### 2. Default Routing
I simulated an ISP link by applying a default route to Router 1 pointing out to the internet.

```text
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

### 3. Floating Static Route (Failover)
To ensure high availability, I configured a floating static route. This is a backup route configured with a **higher Administrative Distance (AD)** than the primary route. 
*   The primary static route has a default AD of 1.
*   I configured the floating static route with an AD of 200. 
*   **The Logic:** The floating route sits in the configuration file but is *not* installed in the routing table. It "floats" in the background. If the primary link fails (and the AD 1 route is removed), the router installs the AD 200 route to maintain connectivity.

```text
ip route 192.168.2.0 255.255.255.0 10.0.0.3 200
```

---

## 🔍 Critical Analysis: Reading the Routing Table

When analyzing the `show ip route` output, I looked at the following elements:
*   **Codes:** `C` (Connected), `S` (Static), `S*` (Default Static), `L` (Local).
*   **Administrative Distance (AD):** The first number in the `[1/0]` bracket. It represents the trustworthiness of the route source.
*   **Metric:** The second number in the bracket (e.g., `0`). For static routes, the metric is always 0.
*   **Next-hop:** The IP address of the next router to forward the packet to (e.g., `via 10.0.0.2`).

### Troubleshooting Scenarios
*   **"Why is my ping failing?"** Check the routing table on *both* sides. Routing is a two-way street. If Router 2 has a route to the LAN but Router 1 does not have a return route, the ping will fail (Request Timed Out).
*   **"Why is my floating static route not appearing?"** It only appears in `show ip route` if the primary route is removed. You can test this by shutting down the primary interface (`shutdown`).

---

## 🧠 Key Takeaways
*   **The "Why" of AD:** Administrative Distance is the tie-breaker. If a router learns a route from OSPF (AD 110) and a static route (AD 1) for the same network, it will install the static route in the routing table because it trusts the manual configuration more.
*   **Failover Testing:** To prove the floating static route works, you must shut down the primary interface and verify that the backup route dynamically populates the routing table.
*   **Security Implication:** Static routes are more secure than dynamic routing protocols because they do not send advertisements out to the network, which could be sniffed by an attacker to map your internal topology.

---

## 📁 Lab Files
*   📄 [**View Full Detailed Lab Report (PDF)**](./CCNA-Task7.pdf)7/CCNA%20Task%207_Static%20and%20Default%20Routing.pdf)
```
