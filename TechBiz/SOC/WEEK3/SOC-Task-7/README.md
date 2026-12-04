# SOC Task 7: Malware Types & Common Attacks

## 🎯 Objective
Establish a Tier 1 triage baseline by identifying the mechanics of six malware families and three common attack vectors, mapping them directly to actionable SOC detection indicators (logs, telemetry, and network traffic).

## 🦠 Malware Families & Detection Matrix

| Malware Type | Operational Mechanics | SOC Tier 1 Detection Sign |
| :--- | :--- | :--- |
| **Virus** | Requires user execution (e.g., clicking a file). Binds to legitimate binaries to propagate. | EDR alerts, unexpected file hash modifications, Office apps spawning command interpreters. |
| **Worm** | Self-replicating; spreads autonomously across networks without user interaction. | Unusual outbound SMB (445) or RDP (3389) traffic, rapid network congestion, aggressive port scanning. |
| **Trojan** | Disguised as legitimate software to establish a persistent backdoor. | Unsigned binaries running from `Temp` or `AppData`, anomalous outbound C2 beaconing. |
| **Ransomware** | Encrypts files and demands cryptocurrency for the decryption key. | Mass file modifications/renaming, high disk I/O, appearance of ransom notes (e.g., `README.txt`). |
| **Spyware** | Secretly monitors user activity (keyloggers, screen scrapers). | Suspicious API calls (`GetAsyncKeyState`), low-and-slow data exfiltration over HTTP/S. |
| **Rootkit** | Hides deep in the OS kernel (Ring 0) to evade detection and maintain access. | Discrepancies between user-mode tools (Task Manager) and raw kernel process lists. |

## 🎯 Attack Mechanisms & Triage Indicators

### 1. Phishing
*   **Mechanism:** Social engineering to steal credentials or deliver payloads via spoofed emails/links.
*   **SOC Indicator:** Impossible-travel logins, Event ID 4625 (Failed Logon) bursts after an email click, SPF/DKIM/DMARC failures.

### 2. DoS / DDoS
*   **Mechanism:** Flooding a target with traffic to exhaust resources and take services offline.
*   **SOC Indicator:** Sudden spikes in inbound bandwidth, sustained CPU/Memory exhaustion on public web servers, SYN-flood alerts.

### 3. Brute Force
*   **Mechanism:** Automated trial-and-error to guess credentials on exposed services (SSH, RDP).
*   **SOC Indicator:** High volume of Event ID 4625 (Failed Logon) from a single IP, crucially followed by a successful Event ID 4624 (Logon).

## 📈 Ransomware Spread & Impact
Ransomware rarely starts as ransomware; it is the **final impact phase** after initial access (usually phishing or exposed RDP).
*   **Spread:** Payload executes, terminates backup services, deletes Volume Shadow Copies, and moves laterally across shared drives.
*   **Impact:** Severe financial loss (ransom + recovery costs), total operational downtime, and long-term reputational damage.

## 🔍 Proof of Practical Work (TryHackMe)
Completed the mandatory rooms to reinforce attack mechanisms and vulnerability identification.

![TryHackMe Common Attacks](./common-attacks.jpg)
![TryHackMe Vulnerabilities 101](./vulnerabilities-101.jpg)

## 📁 Lab Files
*   📄 [**View Full Detailed Lab Report (PDF)**](./SOC-Task-7-Malware-Types-&-Common-Attacks.pdf)
