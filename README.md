# Mediroza Hospital – Penetration Testing & Vulnerability Assessment

**Week 04 | Cybersecurity Internship Program – Network Walks**

## Project Overview

This project involved performing a web application penetration testing and vulnerability assessment of Mediroza General Hospital (`medirozahospital.com`) in an authorized simulated training environment provided through Network Walks Academy.

The purpose of this assessment was to explore the website from an external attacker's perspective, identify potential security weaknesses, analyze their impact, and understand possible security improvements.

## Objectives

- Perform website reconnaissance and information gathering.
- Identify open ports and network services.
- Discover publicly accessible directories and files.
- Understand web application authentication security.
- Perform SQL Injection testing in the authorized lab.
- Analyze PDF password protection and metadata.
- Identify exposed backup files and information disclosure risks.
- Document security findings with screenshots.

## Tools Used

| Tool | Purpose |
|---|---|
| WHOIS | Domain information gathering |
| nslookup | DNS information gathering |
| WhatWeb | Website technology identification |
| Nmap / Zenmap | Network scanning and port enumeration |
| Gobuster | Directory and file enumeration |
| cURL | HTTP request and response analysis |
| Burp Suite | Web application security testing |
| SQLMap | SQL Injection testing |
| ExifTool | PDF metadata analysis |
| qpdf | PDF encryption analysis |
| PDF Password Cracker | Password recovery in the lab |
| Hash Calculator | Hash generation and verification |

## Methodology

### 1. Reconnaissance
Collected basic domain information, DNS details, and website technology information.

### 2. Network Scanning
Performed network scanning to identify open ports and available services.

### 3. Web Enumeration
Explored publicly accessible directories, files, and application endpoints.

### 4. Authentication Testing
Examined the patient portal and tested authentication security within the authorized lab environment.

### 5. PDF Security Analysis
Performed hash analysis, password recovery, PDF decryption, and metadata inspection.

### 6. Vulnerability Assessment
Reviewed the identified weaknesses and documented their potential security impact.

## Screenshots and Evidence

All screenshots are organized in the `Screenshots` folder.

### 01 – WHOIS Reconnaissance

![WHOIS Reconnaissance](Screenshots/whoIs-mediroza.PNG)

### 02 – IP Information

![IP Information](Screenshots/IP-mediroza.PNG)

### 03 – Network Topology

![Network Topology](Screenshots/Topology-mediroza.png)

### 04 – WAF Detection

![WAF Detection](Screenshots/WAF-mediroza.PNG)

### 05 – Website Technology Detection

![WhatWeb Scan](Screenshots/whatweb-mediroza.PNG)

### 06 – Network Port Scanning

![Network Port Scanning](Screenshots/ports-mediroza.PNG)

### 07 – SQL Injection Testing

![SQL Injection Testing](Screenshots/sql-injection-mediroza.png)

### 08 – Retrieved Files

![Retrieved Files](Screenshots/3-retrieved-files-mediroza.png)

### 09 – PDF Hashing

![PDF Hashing](Screenshots/pdf1-hashing.PNG)

### 10 – PDF Password Recovery

![PDF Password Recovery](Screenshots/pdf1-password-cracked.png)

### 11 – PDF Opened

![PDF Opened](Screenshots/pdf1-opened.png)

### 12 – PDF Unlocked

![PDF Unlocked](Screenshots/pdf2-unlocked.png)

### 13 – Sensitive Information Analysis

![Sensitive Information Analysis](Screenshots/sensitive-info-staff+shareholders.png)

## Summary of Findings

The assessment covered the following security issues in the simulated environment:

| ID | Finding | Severity |
|---|---|---|
| F-01 | Directory listing and exposed application paths | High |
| F-02 | SQL Injection and authentication bypass | Critical |
| F-03 | Weak PDF password protection | High |
| F-04 | Sensitive information disclosed through PDF metadata | High |
| F-05 | Publicly accessible database backup | Critical |
| F-06 | Sensitive information exposure | Critical |
| F-07 | Username enumeration | Low |

## Recommendations

- Disable public directory listing.
- Apply secure input validation and parameterized queries.
- Strengthen authentication mechanisms.
- Use strong passwords and encryption for sensitive documents.
- Remove database backups from public directories.
- Restrict access to confidential files.
- Review PDF metadata before sharing documents.
- Conduct regular security assessments.

## Learning Outcomes

Through this project, I gained practical experience in:

- Performing web application reconnaissance.
- Understanding network scanning and enumeration.
- Identifying common web application vulnerabilities.
- Exploring authentication security.
- Analyzing PDF encryption and metadata.
- Understanding information disclosure risks.
- Documenting findings and security recommendations.

## Disclaimer

This project was conducted for educational purposes within the authorized simulated training environment provided by Network Walks Academy.

Testing was limited to the assigned lab scope. No unauthorized access to real patient information or organizational systems was intended.

Sensitive information, credentials, and confidential records should not be shared publicly.

## Author and Project Information

**Author:** Romaisa Khan

**Program:** Cybersecurity Internship Program – Network Walks

**Module:** Week 04 – Penetration Testing and Vulnerability Assessment

**Target:** Mediroza General Hospital (Simulated Lab Environment)

**LinkedIn:** [Romaisa Khan](https://www.linkedin.com/in/romaisa-khan11)

---

Thank you for visiting my project!

#CyberSecurity #PenetrationTesting #WebSecurity #EthicalHacking #NetworkWalks
