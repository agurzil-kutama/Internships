# SOC Task 9: Network Traffic Analysis — Wireshark Basics

## 🎯 Objective
Capture live network traffic and apply display filters to isolate specific protocols, analyze packet headers, and understand how to detect suspicious activity from a SOC Tier 1 perspective.

## 🛠️ Tools & Methodology
*   **Tool:** Wireshark Network Analyzer
*   **Interface:** `eth0` (Kali Linux)
*   **Traffic Generated:** ICMP (`ping 8.8.8.8`), DNS (`ping google.com`), and HTTP (`curl -v http://neverssl.com`).

I launched Wireshark with root privileges (`sudo wireshark`) to capture traffic on the `eth0` interface.
![Wireshark Startup](./wireshark-start.jpg)

---

## 🔍 Critical Analysis: Display Filters & Findings

### 1. The `http` Filter (Plaintext Web Traffic)
*   **Query:** `http`
*   **Finding:** 0 packets displayed. 
*   **SOC Analysis:** I attempted to generate HTTP traffic using `curl` to `neverssl.com`. The `curl` command failed due to a `Failed to connect` error. 
*   **Why this matters:** This failure demonstrates an active **egress firewall** (or VirtualBox NAT filtering) blocking outbound Port 80 traffic. In a SOC, egress filtering is critical. If HTTP is allowed, plaintext credentials and sensitive data are vulnerable to sniffing. 
![Wireshark HTTP Filter](./wireshark-http.jpg)

### 2. The `dns` Filter (Command & Control Detection)
*   **Query:** `dns`
*   **Finding:** Isolated 10 DNS packets (UDP Port 53) out of the 40 total packets captured, including queries for `google.com` and `neverssl.com`.
*   **SOC Analysis:** DNS is the phonebook of the internet. However, adversaries frequently abuse DNS for **Command & Control (C2) beaconing** and **DNS Tunneling**. Analysts must monitor for high-entropy subdomains (e.g., `ajsdhf8s7df.target.com`) or unusually high volumes of DNS queries to a single domain, which indicate data exfiltration.
![Wireshark DNS Filter](./wireshark-dns.jpg)

### 3. The `ip.addr == 8.8.8.8` Filter (IOC Hunting)
*   **Query:** `ip.addr == 8.8.8.8`
*   **Finding:** Isolated 8 ICMP (Echo Request/Reply) packets, confirming successful ping connectivity to Google's public DNS server.
*   **SOC Analysis:** Filtering by IP address is the most fundamental SOC triage skill. When Threat Intelligence feeds flag an IP as malicious (an Indicator of Compromise), analysts use this filter to check if any internal asset has communicated with that Command & Control (C2) server.
![Wireshark IP Filter](./wireshark-ip.jpg)

### 4. Live Packet Capture Overview
The screenshot below shows the live capture in progress. The terminal executes `ping 8.8.8.8`, `ping google.com`, and `curl -v http://neverssl.com`, while Wireshark captures the resulting ICMP, DNS, and TCP SYN/ACK packets in real-time.
![Wireshark Live Capture](./wireshark-live-capture.jpg)

---

## 🧠 Key Takeaways
*   **Deep Packet Inspection:** Wireshark allows analysts to look inside the packet payload, not just the header.
*   **Filtering is King:** With millions of packets traversing a network, display filters like `http`, `dns`, and `ip.addr` are essential to isolate the signal from the noise.
*   **The CIA Triad in Action:** The failed `curl` request proved how network controls protect **Confidentiality** by blocking unencrypted HTTP traffic.

---

## 📁 Lab Files
*   📄 [**View Full Detailed Lab Report (PDF)**](./SOC-Task-9-Network-Traffic-Analysis-Wireshark-Basics.pdf)
