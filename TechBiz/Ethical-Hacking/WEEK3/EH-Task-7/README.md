# Ethical Hacking Task 7: Footprinting & OSINT (Passive Reconnaissance)

## 🎯 Executive Summary
The objective of this engagement was to gather actionable intelligence on a target organization (`tesla.com`) without directly interacting with its live infrastructure—a discipline known as **Passive Reconnaissance**. By leveraging Open-Source Intelligence (OSINT) methodologies and tools including **WHOIS**, **Google Dorking**, and **theHarvester**, this assessment aimed to enumerate domain ownership, cloud hosting providers, exposed documentation, and public subdomains to construct a comprehensive external attack surface map.

**Target Scope:** `tesla.com`
**Classification:** Passive OSINT / Educational

> **Instructor Revision Key — Passive vs. Active:** In *passive reconnaissance*, zero packets are transmitted from the analyst's machine to the target's servers. All intelligence is collected via third-party intermediaries (WHOIS registries, search engine caches, public DNS). In *active reconnaissance* (e.g., Nmap), traffic hits the target directly, generating firewall logs and IDS/IPS telemetry.

---

## 📚 Phase 1: WHOIS Lookup Analysis

To establish foundational ownership and infrastructure details, I executed the command `whois tesla.com` to query public ICANN registration records.

![WHOIS Query Part 1](./files/whois.jpg)
![WHOIS Query Part 2](./files/whois2.jpg)

### Technical Findings & Defensive Posture Analysis:
*   **Registrar & Brand Protection:** The domain is registered through **MarkMonitor Inc.**, a specialized corporate brand protection firm. MarkMonitor enforces strict registry locks (EPP statuses: `clientDeleteProhibited`, `serverTransferProhibited`), signaling high-maturity domain governance and anti-hijacking controls.
*   **Registrant Organization:** Listed as **DNStination Inc.** (a corporate privacy proxy affiliated with MarkMonitor). The domain creation date traces back to **1992**, indicating a long-standing, legally defended enterprise asset.
*   **Authoritative Name Servers:** The name servers are delegated to **Akamai (`akam.net`)**, a massive Content Delivery Network (CDN) and DDoS mitigation provider. 
*   **Offensive Takeaway:** Encountering MarkMonitor alongside Akamai tells a penetration tester that Tesla utilizes enterprise-grade perimeter defense. A direct, noisy attack against the primary domain is unlikely to succeed. Defenders conceal origin IP addresses behind edge proxies and apply Web Application Firewall (WAF) filtering.

---

## 📚 Phase 2: Google Dorking (Advanced Search Operators)

**Google Dorking** leverages advanced search syntax to filter search engine indexes for specific file extensions, URL structures, and misconfigured directories. I executed targeted search queries against the target domain to identify exposed administrative interfaces and sensitive documentation.

### Dork 1: `site:tesla.com inurl:admin`
This query searches for admin login panels within the target domain. 
![Google Dork - inurl admin](./files/inurl.jpg)
*   **Finding:** Revealed the main `tesla.com/login` authentication portal rather than an unauthenticated or legacy administrative backend.

### Dork 2: `site:tesla.com filetype:pdf`
This query finds publicly accessible PDF documents indexed on the target's web servers.
![Google Dork - filetype pdf](./files/site-filter.jpg)
*   **Finding:** Revealed official car manuals (Model 3, Model S) hosted on Tesla's servers. These are highly valuable for metadata extraction (e.g., extracting author names, internal software versions, and printer names via tools like ExifTool).

### Dork 3: `intitle:"index of" site:tesla.com`
This query attempts to find open directory listings resulting from misconfigured web server directory browsing.
![Google Dork - intitle index of](./files/intitle.jpg)
*   **Finding:** Revealed Tesla Investor Relations PDFs (Annual Reports, Form 10-Q filings) containing public corporate structure and financial disclosures.

---

## 📚 Phase 3: theHarvester (Subdomain Enumeration)

To expand the external footprint beyond the primary web application, I executed `theHarvester -d tesla.com -b all -l 200`, querying all configured public intelligence modules.

![theHarvester Execution - API Errors](./files/harvester.jpg)
![theHarvester Results - 1157 Hosts](./files/harvester2.jpg)

### Execution Behavior & Attack Surface Analysis:
*   **Graceful Fallback:** Upon initialization, the tool threw missing API key warnings for commercial sources (Shodan, Hunter, GitHub). Rather than terminating, `theHarvester` automatically fell back to unauthenticated public search engines, certificate transparency logs, and passive DNS datasets.
*   **Discovery of 1,157 Hosts:** Despite lacking paid API credentials, the scan successfully enumerated **1,157 unique hosts (subdomains)**. High-value naming patterns included internal-sounding infrastructure:
    *   `*.energy.smf12.tcs.tesla.com` (pointing to specific data center facility codes)
    *   `*.logs.tesla.com` (centralized logging/telemetry ingestion endpoints)
    *   Numerous Microsoft Azure-hosted cloud services.
*   **Security Implications:** A footprint of over a thousand subdomains represents a massive attack surface. While the flagship domain sits behind hardened CDN/WAF rules, engineering teams frequently deploy staging environments, legacy APIs, or internal diagnostics on peripheral subdomains with relaxed authentication.

---

## 📚 Phase 4: Proof of Practical Work (TryHackMe)

Alongside live domain footprinting, I completed the mandatory TryHackMe practical modules to reinforce structured OSINT methodologies and defensive awareness.

![TryHackMe Passive Reconnaissance](./files/passive-reconnaissance.jpg)
![TryHackMe Google Dorking](./files/google-dorking.jpg)

*   Documenting structured notes during the Google Dorking room clarified how web crawlers traverse `robots.txt` directives, index cached assets, and allow operators to be chained together to pinpoint sensitive information without touching target infrastructure.

---

## 🧠 Conclusion
Passive reconnaissance is the essential foundation of any professional ethical hacking engagement. By systematically combining **WHOIS** registration intelligence, targeted **Google Dorks**, and automated subdomain enumeration with **theHarvester**, an analyst can construct a detailed architectural profile of a target organization without transmitting a single packet to its servers. Discovering **1,157 subdomains**—even without commercial API keys—demonstrates the power of open-source intelligence and underscores why organizations must continuously monitor their external attack surface.

---

## 📁 Lab Files
*   📄 [**View Full Detailed Lab Report (PDF)**](./files/Ethical-Hacking-Task-7-Footprinting-&-OSINT-Passive-Reconnaissance.pdf)
