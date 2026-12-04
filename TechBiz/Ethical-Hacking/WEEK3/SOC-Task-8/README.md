# Ethical Hacking Task 8: Network Scanning with Nmap

## 🎯 Executive Summary
Following the passive reconnaissance phase, this engagement transitions into **Active Reconnaissance**. The objective is to master Nmap (Network Mapper) for host discovery, port scanning, and service version detection against a target. By mapping the network infrastructure and identifying running services, an ethical hacker can build a comprehensive attack surface profile and determine the most viable path for exploitation.

**Target:** `scanme.nmap.org` (Official Nmap practice target)
**Classification:** Active Reconnaissance / Port Scanning

---

## 📚 Phase 1: Host Discovery & Ping Sweeps

Before scanning specific ports, an attacker must identify which hosts are alive on the network to avoid wasting time (and generating unnecessary logs) by scanning dead IP addresses.

I executed a ping sweep against the local VirtualBox network using the `-sn` flag (Ping Scan):

```bash
sudo nmap -sn 10.0.2.0/24
```

*   **Why `-sn`?** This flag tells Nmap to perform host discovery *without* port scanning. It sends ICMP Echo Requests (or ARP requests on a local subnet) to identify live hosts. 
*   **Finding:** The scan identified 3 live hosts on the local network, including my Kali machine and the VirtualBox gateway.


---

## 📚 Phase 2: Service Version Detection

Once live targets are identified, the attacker must determine what ports are open and, more importantly, *what software versions are running* on those ports.

I executed a service version scan against the public practice target:

```bash
sudo nmap -sV scanme.nmap.org
```

*   **Why `-sV`?** This is critical. Knowing a port is open (e.g., Port 80) is useless without knowing the software version (e.g., Apache 2.4.7). An attacker uses the exact version number to search databases like **Exploit-DB** or **NVD (National Vulnerability Database)** for specific CVEs that can be exploited.

---

## 🔍 Phase 3: Aggressive Scan (-A) & Findings

To gather the maximum amount of intelligence in a single scan, I executed an Aggressive Scan:

```bash
sudo nmap -A scanme.nmap.org
```

*   **What `-A` does:** It combines OS detection (`-O`), version detection (`-sV`), script scanning (`-sC`), and traceroute.

### Attack Surface Analysis
The scan revealed that the target is running a Linux operating system (Ubuntu) and has two primary open TCP ports:

| Port | Protocol | Service | Version Detected | Offensive Vector |
| :--- | :--- | :--- | :--- | :--- |
| **22** | TCP | SSH | OpenSSH 8.9p1 | **Brute Force / Credential Stuffing.** An attacker would attempt to guess credentials using tools like Hydra, or look for known vulnerabilities in version 8.9p1. |
| **80** | TCP | HTTP | Apache httpd 2.4.7 | **Web Application Attacks.** An attacker would enumerate directories using Gobuster, look for default credentials, or attempt web-based exploits (SQLi, XSS, LFI). |

---

## 📚 Phase 4: Proof of Practical Work (TryHackMe)

To reinforce the practical application of Nmap, I completed the mandatory TryHackMe module. This room covered advanced scanning techniques, Nmap Scripting Engine (NSE) usage, and firewall evasion tactics.



---

## 🧠 Conclusion
Nmap is the most critical tool in the reconnaissance phase. By combining host discovery (`-sn`), version detection (`-sV`), and aggressive scanning (`-A`), a penetration tester can transition from a blind network to a highly detailed attack surface map. Understanding the "why" behind each flag allows an analyst to adapt their scanning strategy based on the target's defenses.

---

## 📁 Lab Files
*   📄 [**View Full Detailed Lab Report (PDF)**](./Ethical-Hacking-Task-8-Network-Scanning-with-Nmap.pdf)
