# SOC Task 8: Cyber Kill Chain + MITRE ATT&CK Intro

## 🎯 Objective
Modern Tier 1 SOC triage requires analysts to look beyond isolated atomic alerts and evaluate intrusions as structured, sequential campaigns. By combining the macro-level phases of the **Lockheed Martin Cyber Kill Chain** with the granular adversary behaviors in the **MITRE ATT&CK** framework, analysts can scope incident severity, identify defensive gaps, and sever active attack chains prior to objective execution.

---

## 📚 Part 1: The Lockheed Martin Cyber Kill Chain (7 Stages)

The Cyber Kill Chain models the seven sequential stages an external adversary must complete to achieve an intrusion objective. From a defensive standpoint, disrupting any single phase breaks the chain.

| Stage | Description & Adversary Activity | SOC Analyst Focus & Detection Telemetry |
| :--- | :--- | :--- |
| **1. Reconnaissance** | Harvesting intelligence via OSINT and active scanning to identify email formats, exposed services, and VPN portals. | **Perimeter Telemetry:** Monitor firewall logs for sequential port sweeps, SYN scans, and DNS zone transfer attempts. |
| **2. Weaponization** | Coupling a remote access trojan (RAT) with an exploit or lure (e.g., macro-enabled docs) into a deliverable payload. | **Threat Intel:** Occurs outside the perimeter. SOC ingests sandbox telemetry, YARA rules, and emerging malware hashes (IOCs). |
| **3. Delivery** | Transmitting the payload via spear-phishing, malicious links, USB media, or drive-by compromises. | **Email & Web Proxy:** Inspect SEG logs for SPF/DKIM/DMARC failures, anomalous attachment extensions (ISO, LNK), and high-risk MIME types. |
| **4. Exploitation** | The payload triggers a software vulnerability (CVE) or abuses native features (e.g., Office VBA macros) to execute code. | **Endpoint (EDR):** Analyze process trees for abnormal parent-child relationships (e.g., `WINWORD.EXE` spawning `powershell.exe`). |
| **5. Installation** | Dropping a persistent backdoor or implant to guarantee survival across system reboots. | **Persistence Telemetry:** Audit Sysmon for file writes to `AppData`, unauthorized Services (Event ID 7045), or Scheduled Tasks (Event ID 4698). |
| **6. Command & Control (C2)** | Establishing an outbound communication channel back to adversary infrastructure. | **Network & DNS:** Hunt for periodic network beaconing (jitter), DNS tunneling (high-entropy subdomains), and non-standard User-Agents. |
| **7. Actions on Objectives** | Executing the ultimate mission: credential dumping, privilege escalation, data exfiltration, or ransomware. | **Identity & Storage:** Detect LSASS memory access (credential dumping), large outbound transfers to cloud APIs, or mass file modification. |

---

## 📚 Part 2: MITRE ATT&CK Framework Overview

MITRE ATT&CK is a globally accessible knowledge base of adversary tactics and techniques based on real-world observations. It provides a granular matrix detailing post-compromise behavior across Windows, Linux, macOS, and cloud environments.

### Core Taxonomy: Tactics vs. Techniques
*   **Tactic (The "Why"):** The strategic objective an attacker is trying to achieve at a specific moment (e.g., *Initial Access*, *Persistence*, *Credential Access*). Tactics form the column headers of the ATT&CK matrix.
*   **Technique (The "How"):** The specific technical action an adversary uses to accomplish a tactic (e.g., *Phishing (T1566)*, *Brute Force (T1110)*).

### Technique Analysis: T1110 (Brute Force)
Authentication anomalies represent one of the highest-volume telemetry streams in a SOC. Mapping these alerts to T1110 enables analysts to classify the attack vector and execute containment playbooks.

| Attribute | Technical Specification & Triage Guidance |
| :--- | :--- |
| **Technique ID** | T1110 — Brute Force (Includes T1110.001 Password Guessing, T1110.003 Password Spraying, T1110.004 Credential Stuffing). |
| **Primary Tactic** | **Credential Access (TA0006)** — Adversaries seek valid credentials to blend into legitimate traffic and bypass perimeter defenses. |
| **Description** | Attackers systematically cycle through dictionary wordlists or leaked credentials against exposed interfaces (RDP, SSH, SMB, VPN, Web Portals). |
| **SOC Tier 1 Detection** | **Windows:** Look for high volumes of **Event ID 4625** (Failed Logon) from a single IP. Immediately pivot to check if the burst is followed by a successful **Event ID 4624** (Account Logon). Inspect failure sub-status codes (`0xC000006A` = bad password vs. `0xC0000064` = non-existent user).<br><br>**Web:** Inspect WAF/Web server logs for multiple consecutive HTTP 401 (Unauthorized) or 403 (Forbidden) responses targeting login APIs within a compressed time window. |

---

## 🔍 Part 3: Mapping an Attack Scenario to the Kill Chain

To demonstrate practical threat mapping, here is a multi-stage intrusion scenario traced across all seven stages:

1.  **Reconnaissance:** Attacker uses OSINT (LinkedIn directories, breach databases) to enumerate corporate email addresses and identify finance personnel.
2.  **Weaponization:** Attacker creates a malicious Word document disguised as an urgent vendor invoice with an obfuscated VBA macro.
3.  **Delivery:** Attacker sends a targeted spear-phishing email with the weaponized document using a typosquatted domain.
4.  **Exploitation:** User opens the document and clicks "Enable Content," triggering the VBA macro to execute a PowerShell downloader.
5.  **Installation:** The macro fetches a second-stage payload and installs a persistent backdoor (e.g., Cobalt Strike Beacon) in the `AppData` folder, establishing persistence via a Scheduled Task.
6.  **Command & Control (C2):** The beacon initiates encrypted outbound HTTPS connections to the attacker's C2 server for hands-on-keyboard control.
7.  **Actions on Objectives:** Attacker dumps credentials via LSASS, moves laterally, exfiltrates sensitive data, and deploys ransomware.

---

## 🧠 Key Takeaways
*   **Breaking the Chain:** Defenders do not need to block every stage. Stopping the chain at Delivery (via email filtering) or Exploitation (via EDR) prevents the entire intrusion.
*   **The Shift to Proactive Hunting:** Frameworks like ATT&CK empower analysts to transition from reactive alert triage to proactive threat hunting by deeply understanding the attacker's mindset and operational lifecycle.

---

## 📁 Lab Files
*   📄 [**View Full Detailed Lab Report (PDF)**](./SOC-Task-8-Cyber-Kill-Chain-+-MITRE-ATT&CK-Intro.pdf)
