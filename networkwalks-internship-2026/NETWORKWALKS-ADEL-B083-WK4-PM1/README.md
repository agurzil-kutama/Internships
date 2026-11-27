# NetworkWalks Week 4 — Black-Box Penetration Test: Mediroza General Hospital

## 📋 Project Overview
- **Target:** https://medirozahospital.com
- **Assessment Type:** Black-Box Web Application Penetration Test
- **Duration:** 5 Days
- **Pentester:** Adel Boutaghane (Batch B084)
- **Overall Risk Rating:** **CRITICAL**

## 🎯 Scope & Authorization
This assessment was conducted under explicit written authorization from NetworkWalks for the Mediroza General Hospital training environment. The scope was limited to a black-box web application penetration test of the target domain. No social engineering or denial-of-service attacks were performed.

## 🧠 Methodology
The engagement followed the Penetration Testing Execution Standard (PTES) and aligned with OWASP Top 10 testing guidelines. Phases included: Reconnaissance, Vulnerability Analysis, Exploitation, and Post-Exploitation.

## 📊 Summary of Findings

| ID | Finding | Severity | CVSS v3.1 |
| :--- | :--- | :--- | :--- |
| **F1** | SQL Injection (Authentication Bypass) | **Critical** | 9.8 |
| **F2** | Exposed Database Backup (Staff & Shareholder Data) | **Critical** | 8.6 |
| **F3** | Weak Cryptographic Controls (PDF Passwords) | **Medium** | 5.3 |
| **F4** | Information Disclosure (robots.txt) | **Low** | 3.7 |

---

## 📸 Evidence & Proof of Concept

### 🎯 M1 — Initial Access (SQL Injection)
*Bypassing the patient portal authentication to download confidential lab reports.*

*   **The Vulnerability:** The login form is vulnerable to SQL Injection in the username field.
    ![SQLi Payload](screenshots/sql-injection.jpg)
*   **The Result:** Unauthenticated access to the patient portal dashboard showing 3 confidential PDFs.
    ![Patient Portal](screenshots/3patients-files.jpg)

### 🎯 M2 — Data Extraction (PDF Cracking)
*Extracting hashes and cracking the weak passwords protecting the downloaded PDFs.*

*   **Hash Extraction:** Extracting the `$pdf$` hash from the PDFs.
    ![Hash Output](screenshots/hash-output.jpg)
*   **Password Cracking:** John the Ripper successfully recovering the passwords.
    ![John the Ripper](screenshots/cracking.jpg)
*   **Compromised Data:** The decrypted PDFs revealing sensitive patient lab results.
    ![PDF 1](screenshots/pdf1.jpg)
    ![PDF 2](screenshots/pdf2.jpg)
    ![PDF 3](screenshots/pdf3.jpg)

### 🎯 M3 — Deep Reconnaissance (Data Exposure)
*Discovering exposed directories and exfiltrating the HR database.*

*   **Reconnaissance:** Using `ffuf` to fuzz directories and discover hidden paths.
    ![ffuf](screenshots/ffuf.jpg)
    ![ffuf 1](screenshots/ffuf1.jpg)
*   **Information Disclosure:** The `robots.txt` file leaking sensitive paths like `/old/`.
    ![Robots.txt](screenshots/robots-txt.jpg)
*   **Directory Listing:** The `/old/` directory exposing the database backup file.
    ![Directory Listing](screenshots/index-old.jpg)
    ![Staff Index](screenshots/staff-index.jpg)
*   **Data Exfiltration:** The exposed SQL backup revealing staff salaries and PII.
    ![SQL Salaries](screenshots/staff-info.jpg)
*   **Data Exfiltration:** The exposed SQL backup revealing shareholder equity.
    ![SQL Shareholders](screenshots/breach.jpg)

### 🔧 Auxiliary Findings
*   **Information Disclosure:** `phpinfo()` or PHP version disclosure.
    ![PHP Info](screenshots/php-info.jpg)
*   **Error Handling:** Custom 404 page (reconnaissance context).
    ![404](screenshots/404.jpg)

---

## 📄 Full Report
The complete, detailed technical report (including CVSS scores, attack chain analysis, and remediation code) is available here: **[W4-Penetration-Test-Report.pdf](W4-Penetration-Test-Report.pdf)**

## 🛡️ Disclaimer
All activities were performed in a controlled, authorized environment for educational and assessment purposes only. The techniques documented here must never be used on any system without prior written permission from the owner.
