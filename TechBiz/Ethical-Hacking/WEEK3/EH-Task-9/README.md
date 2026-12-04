# Ethical Hacking Task 9: Enumeration — Digging Deeper

## 🎯 Executive Summary
Enumeration is the critical bridge between the scanning phase and the exploitation phase. Once open ports are identified via Nmap, an ethical hacker must dig deeper to extract specific service versions, usernames, network shares, and misconfigurations. This engagement focuses on active reconnaissance techniques—specifically Banner Grabbing and SMB Enumeration—to map the target's attack surface and identify viable vectors for initial access.

**Target:** TryHackMe Lab Environment (Vulnversity & Further Nmap)
**Classification:** Active Reconnaissance / Service Enumeration

---

## 📚 Phase 1: Enumeration Methodology & Command Analysis

During a penetration test, knowing a port is open (e.g., Port 22) is not enough. The objective is to extract actionable intelligence.

### A. Banner Grabbing (Netcat)
Connecting directly to an open port forces the underlying service to reveal its banner, which often includes the exact software version and operating system.
*   **Command:** `nc -nv <target-ip> 22`
*   **Offensive Purpose:** If the service reveals it is running `OpenSSH 7.2p2`, the attacker can immediately query databases like Exploit-DB or NVD to find specific CVEs (Common Vulnerabilities and Exposures) targeting that exact version.

### B. SMB Enumeration (enum4linux)
SMB (Server Message Block) on Windows networks is a goldmine for attackers. It handles file sharing, printer access, and inter-process communication.
*   **Command:** `enum4linux <target-ip>`
*   **Offensive Purpose:** This script queries SMB services (Ports 139/445) to extract domain users, group memberships, shared folders, and password policies. This intelligence is critical for executing brute-force attacks or lateral movement.

### 📊 Enumeration Attack Surface Matrix

| Technique | Tool & Syntax | Target Ports / Protocols | Extracted Attack-Surface Intelligence |
| :--- | :--- | :--- | :--- |
| **Banner Grabbing** | `nc -nv <target-ip> 22` | TCP/22 (SSH) & raw TCP services | Exact daemon name and version string (e.g., OpenSSH 7.2p2) for CVE lookup. |
| **SMB Enumeration** | `enum4linux <target-ip>` | TCP/139, TCP/445 (NetBIOS / SMB) | Domain/local usernames, group memberships, network shares, and password policies. |
| **Web Directory Recon** | GoBuster (Vulnversity Lab) | TCP/80, TCP/3333 (HTTP) | Hidden web paths, upload endpoints, and administrative directories. |

---

## 🔍 Phase 2: Proof of Practical Work (TryHackMe)

To reinforce active reconnaissance and enumeration methodologies, I completed the mandatory TryHackMe modules. The Vulnversity room was particularly useful for practicing directory enumeration (GoBuster) and SMB reconnaissance.

### Further Nmap Module
This module covered advanced port scanning, service/version detection, and NSE scripting.
![TryHackMe Further Nmap](./THM-nmap.jfif)

### Vulnversity Room
This room applied Nmap reconnaissance, GoBuster directory enumeration, and service exploitation workflows.
![TryHackMe Vulnversity](./THM-Vulnversity.jpg)

---

## 🧠 Conclusion
Enumeration is the bridge between scanning and exploitation. By grabbing service banners and querying SMB, an attacker gathers the specific intelligence needed to find vulnerabilities and gain an initial foothold. Without proper enumeration, an attacker is essentially firing blindly; with it, the attack becomes a targeted strike.

---

## 📁 Lab Files
*   📄 [**View Full Detailed Lab Report (PDF)**](./Ethical-Hacking-Task-9-Enumeration-Digging-Deeper.pdf)
