# 🛡️ Mediroza General Hospital — Penetration Testing

### NetworkWalks Academy | Cybersecurity Program | Week 4 Capstone

> Authorized Black-Box Web Application Security Assessment

---

## 📋 Project Overview

This repository documents a black-box penetration testing assessment of Mediroza General Hospital's web application, conducted as part of the NetworkWalks Academy Cybersecurity Program.

The assessment follows a structured penetration testing methodology, starting with reconnaissance and attack-surface enumeration, followed by authentication assessment, SQL injection investigation, document security analysis, metadata examination, and information disclosure assessment.

The primary objective is to identify security weaknesses, understand their potential impact, and recommend appropriate remediation measures.

| Engagement Information | Details |
|---|---|
| Target | Mediroza General Hospital |
| Target Domain | `medirozahospital.com` |
| Assessment Type | Black-Box Penetration Test |
| Organization | NetworkWalks Academy |
| Program | Cybersecurity |
| Batch | [Your Batch] |
| Project | Week 4 Capstone |
| Testing Environment | Kali Linux |
| Status | [In Progress / Completed] |

## ⚠️ Authorization & Disclaimer

This project is intended for an authorized cybersecurity training environment.

All assessment activities must remain within the explicitly approved scope. No unauthorized access, destructive testing, denial-of-service activities, or testing against unrelated systems is permitted.

Any patient, employee, or organizational information referenced in the training scenario should be treated as simulated training data.

---

## 🎯 1. Assessment Objectives

The primary objectives of this engagement were:

- Perform passive and active reconnaissance.
- Identify domain and DNS information.
- Discover web technologies and exposed services.
- Enumerate publicly accessible application resources.
- Analyze the website's `robots.txt` file.
- Investigate authentication and username enumeration weaknesses.
- Assess potential SQL injection vulnerabilities.
- Evaluate access-control mechanisms.
- Assess the security of confidential PDF documents.
- Perform offline password-strength testing.
- Extract and analyze document metadata.
- Investigate exposed backup resources.
- Evaluate potential information disclosure.
- Document findings and provide remediation recommendations.

---

## 🛠️ 2. Tools & Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| WHOIS | Domain registration reconnaissance |
| NSLookup | DNS information gathering |
| DNSRecon | DNS enumeration |
| WhatWeb | Web technology fingerprinting |
| WAFW00F | Web Application Firewall detection |
| cURL | HTTP request and response analysis |
| Gobuster | Directory and resource enumeration |
| Browser Developer Tools | Web application inspection |
| Burp Suite | HTTP request analysis |
| ExifTool | Document metadata extraction |
| PDFInfo | PDF document inspection |
| PDF2John | PDF password hash extraction |
| John the Ripper | Offline password auditing |
| QPDF | PDF encryption and document analysis |
| NetworkWalks Password Cracker | Training-based PDF password assessment |

---

# 🔬 3. Penetration Testing Methodology

The engagement was organized into four major milestones.

```text
         MILESTONE 1
          INITIAL ACCESS
                 |
                 v
       Reconnaissance
                 |
                 v
       Web Enumeration
                 |
                 v
       Authentication Testing
                 |
                 v
       SQL Injection Assessment
                 |
                 v
       Application Access
                 |
                 v
       MILESTONE 2
        DATA EXTRACTION
                 |
                 v
       PDF Document Analysis
                 |
                 v
       Password Hash Extraction
                 |
                 v
       Offline Password Auditing
                 |
                 v
       MILESTONE 3
       DEEP RECONNAISSANCE
                 |
                 v
       Metadata Analysis
                 |
                 v
       Backup Resource Investigation
                 |
                 v
       Information Disclosure Analysis
                 |
                 v
       MILESTONE 4
       PROFESSIONAL REPORTING
                 |
                 v
       Findings & Risk Assessment
                 |
                 v
       Remediation Recommendations
```

---

# 🔎 4. Milestone 1 — Initial Access

**Objective:** Identify the application's attack surface, investigate authentication weaknesses, and assess the security of the patient portal.

### Step 1.1 — WHOIS Reconnaissance

WHOIS was used to collect publicly available domain registration information.

Information of interest:

- Domain registrar.
- Registration and expiration dates.
- Name servers.
- Domain registration information.

### Step 1.2 — DNS Enumeration

DNS reconnaissance was performed to identify domain-related DNS records and infrastructure information.

Tools:

- `nslookup`
- `dnsrecon`

Areas investigated:

- A records.
- NS records.
- MX records.
- Other publicly available DNS information.

### Step 1.3 — Web Technology Fingerprinting

WhatWeb was used to identify technologies and components associated with the target website.

The purpose was to understand the web application's technology stack and identify potentially relevant security considerations.

### Step 1.4 — WAF Detection

WAFW00F was used to investigate whether a Web Application Firewall could be identified in front of the target web application.

### Step 1.5 — HTTP Header Analysis

cURL was used to inspect HTTP responses and identify information disclosed through response headers.

Areas of interest:

- Server information.
- HTTP status codes.
- Redirect behavior.
- Security-related HTTP headers.
- Application responses.

### Step 1.6 — robots.txt Analysis

**Objective:** Identify application paths disclosed through the website's robots.txt file.

Command:

```bash
curl https://medirozahospital.com/robots.txt
```

**Observed Results:**

```text
User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/

Sitemap: https://medirozahospital.com/sitemap.xml
```

The file disclosed three application paths:

- `/patient/`
- `/staff/`
- `/old/`

**Security Observation:**

The robots.txt file provides information about application paths that may be useful during reconnaissance. It does not provide actual access restrictions.

**Evidence:**

![robots.txt Analysis](1000096650.jpg)

### Step 1.7 — Directory and Resource Enumeration

The application was investigated for publicly accessible directories and resources.

Gobuster was among the tools identified for directory enumeration.

Areas of interest:

- Patient portal resources.
- Staff-related paths.
- Legacy application directories.
- Publicly accessible files.
- Backup-related resources.

### Step 1.8 — Patient Portal Identification

The patient portal was identified as an important application entry point.

The assessment focused on authentication behavior and the handling of user-supplied input.

### Step 1.9 — Username Enumeration Assessment

Authentication responses were examined to determine whether the application disclosed information about valid usernames.

Different authentication failure responses can reveal whether an account exists.

**Security Observation:**

Applications should return consistent authentication failure messages to prevent username enumeration.

### Step 1.10 — SQL Injection Assessment

The patient portal's input handling was assessed for potential SQL injection weaknesses.

The assessment considered:

- Input validation.
- Database error disclosure.
- SQL query handling.
- Authentication logic.
- Potential authentication bypass.

**Security Observation:**

Improper handling of user-controlled input in database queries can introduce SQL injection vulnerabilities.

### Step 1.11 — Application Access and Document Identification

Following the authentication assessment, the authorized training workflow involved examining accessible application resources and identifying confidential PDF documents.

The reference assessment documented three patient report files:

- `patient_report_1.pdf`
- `patient_report_2.pdf`
- `patient_report_3.pdf`

**Milestone 1 Outcome:**

The reference assessment documented authentication weaknesses and access to protected patient reports.

---

# 📄 5. Milestone 2 — Data Extraction & PDF Password Assessment

**Objective:** Evaluate the protection mechanisms applied to the PDF documents identified during the initial access stage.

### Step 2.1 — PDF Document Inspection

The collected PDF documents were examined to identify their file properties and encryption characteristics.

Areas of interest:

- PDF version.
- Encryption status.
- Encryption algorithm.
- Password protection.
- Document permissions.

### Step 2.2 — PDF Information Analysis

PDFInfo and QPDF were identified as tools for inspecting PDF properties and encryption information.

### Step 2.3 — Password Hash Extraction

PDF2John was used in the reference workflow to prepare PDF password information for offline password auditing.

### Step 2.4 — Dictionary-Based Password Auditing

A dictionary-based password assessment was performed to evaluate the strength of PDF passwords.

The assessment considered:

- Password complexity.
- Common password usage.
- Dictionary-based recovery.
- Encryption strength.

### Step 2.5 — NetworkWalks Password Cracker

The NetworkWalks password-cracker training platform was used during the PDF password assessment.

**Observed Parameters:**

| Parameter | Result |
|---|---|
| Target | PDF R3 |
| Key Length | 128-bit |
| Attack Type | Dictionary Attack |
| Wordlist | Built-in Wordlist |
| Result | Password Successfully Recovered |

**Evidence:**

![PDF Password Cracking](1000096649.jpg)

### Step 2.6 — Document Access Validation

The password recovery result demonstrated that the tested document's password was vulnerable to dictionary-based recovery.

**Security Observation:**

Weak passwords can undermine document protection, even when encryption is enabled.

**Milestone 2 Outcome:**

The reference assessment documented successful password recovery for the protected PDF documents.

---

# 🕵️ 6. Milestone 3 — Deep Reconnaissance & Information Disclosure

**Objective:** Investigate document metadata and application resources for additional information disclosure weaknesses.

### Step 3.1 — PDF Metadata Extraction

ExifTool was used to extract metadata from the PDF document.

Command:

```bash
exiftool report3_open.pdf
```

**Observed Results:**

| Metadata Field | Value |
|---|---|
| File Name | report3_open.pdf |
| File Size | 24 KB |
| File Type | PDF |
| MIME Type | application/pdf |
| PDF Version | 1.7 |
| Linearized | No |
| Page Count | 1 |
| Producer | Cairo 1.18.4 |
| Creation Date | 2026-10-05 |
| Modification Date | 2026-10-05 |

**Analysis:**

The extracted metadata revealed information about the document's creation, modification, and production software.

Metadata can provide useful reconnaissance information that may not be visible when viewing a document normally.

**Evidence:**

![PDF Metadata Extraction](1000096651.jpg)

### Step 3.2 — Metadata Investigation

The extracted document properties were reviewed for potentially sensitive information.

Areas of interest:

- Document author.
- Creation and modification timestamps.
- Software information.
- Internal file references.
- Other embedded metadata.

### Step 3.3 — Backup Resource Investigation

The reference assessment also investigated the legacy application directory and backup-related resources.

The objective was to determine whether sensitive organizational files were publicly accessible.

### Step 3.4 — Database Backup Exposure Assessment

The reference workflow identified an exposed database backup associated with the legacy directory.

The documented assessment examined the potential disclosure of:

- Employee information.
- Staff records.
- Shareholder information.
- Organizational data.

### Step 3.5 — Information Disclosure Impact

The potential impact of exposed backup resources was evaluated in terms of:

- Confidentiality.
- Privacy.
- Organizational security.
- Exposure of internal information.

**Milestone 3 Outcome:**

The reference assessment documented a legacy backup exposure containing sensitive staff and shareholder information.

---

# 📊 7. Security Findings

The following table summarizes the findings reported in the ZFelix assessment.

| ID | Security Finding | Severity |
|---|---|---|
| F-01 | Information Disclosure via robots.txt | Low |
| F-02 | Exposed Backup / Directory Listing | Critical |
| F-03 | Patient Portal SQL Injection | Critical |
| F-04 | Weak PDF Password Protection | High |

### F-01 — Information Disclosure via robots.txt

**Severity:** Low

**Description:**

The robots.txt file disclosed application paths that could assist an external party during reconnaissance.

**Potential Impact:**

Improved visibility into the application's structure and potential entry points.

**Recommendation:**

Do not rely on robots.txt to protect sensitive resources. Implement server-side authentication and authorization.

### F-02 — Exposed Backup / Directory Listing

**Severity:** Critical

**Description:**

The reference assessment identified an exposed legacy backup resource.

**Potential Impact:**

Unauthorized access to internal organizational information.

**Recommendation:**

- Disable directory listing.
- Store backups outside the public web directory.
- Restrict access to backup files.
- Encrypt sensitive backups.
- Review historical backup exposure.

### F-03 — Patient Portal SQL Injection

**Severity:** Critical

**Description:**

The reference assessment reported SQL injection weaknesses in the patient portal's authentication functionality.

**Potential Impact:**

Potential authentication bypass and unauthorized access to application resources.

**Recommendation:**

- Use prepared statements.
- Implement parameterized queries.
- Validate user input.
- Apply least-privilege database permissions.
- Avoid exposing database errors.

### F-04 — Weak PDF Password Protection

**Severity:** High

**Description:**

The reference assessment documented successful dictionary-based recovery of PDF passwords.

**Potential Impact:**

Unauthorized access to confidential documents.

**Recommendation:**

- Use strong and unique passwords.
- Apply appropriate encryption.
- Protect document access through authenticated systems.
- Avoid publicly exposing confidential documents.

---

# 📈 8. Risk Assessment

The reference project's reported findings are distributed as follows:

| Severity | Number of Findings |
|---|---:|
| Critical | 2 |
| High | 1 |
| Medium | 0 |
| Low | 1 |
| **Total** | **4** |

**Overall Risk:** HIGH / CRITICAL

The combination of authentication weaknesses, exposed resources, and weak document protection can significantly increase the potential attack surface.

These ratings represent the reference assessment and should not be treated as independently verified results of every test performed in this repository.

---

# 🔗 9. Attack Path Analysis

The reference assessment demonstrates how multiple weaknesses can contribute to a larger security incident.

```text
       External Reconnaissance
                 |
                 v
        Resource Enumeration
                 |
                 v
       Authentication Testing
                 |
                 v
        SQL Injection Finding
                 |
                 v
        Authentication Bypass
                 |
                 v
       Confidential PDF Access
                 |
                 v
        Password Recovery
                 |
                 v
        Metadata Investigation
                 |
                 v
       Legacy Backup Exposure
                 |
                 v
        Sensitive Data Exposure
```

This represents the documented reference attack path, rather than a claim that every stage has been independently reproduced here.

---

# 🛡️ 10. Remediation Priorities

### Priority 1 — Critical

- Remediate SQL injection vulnerabilities.
- Remove publicly accessible database backups.
- Implement proper authentication and authorization.
- Restrict access to confidential application resources.
- Disable directory listing where unnecessary.

### Priority 2 — High

- Improve PDF password policies.
- Apply appropriate document encryption.
- Review document access permissions.
- Remove unnecessary metadata from published documents.

### Priority 3 — Continuous Security Improvement

- Perform regular penetration testing.
- Monitor application access logs.
- Review publicly exposed resources.
- Conduct secure code reviews.
- Implement secure software development practices.

---

# 📸 11. Assessment Evidence

The following screenshots document selected activities performed during the assessment.

| Screenshot | Description |
|---|---|
| `1000096650.jpg` | robots.txt reconnaissance |
| `1000096651.jpg` | PDF metadata extraction |
| `1000096649.jpg` | PDF password recovery |
| `1000096644.jpg` | Additional terminal evidence |

The screenshots are included directly in this README to provide visual context for the assessment.

---

# 🎓 12. Skills Demonstrated

- Linux Command-Line Operations
- Web Application Reconnaissance
- DNS and Domain Enumeration
- HTTP Analysis
- Web Technology Fingerprinting
- Directory Enumeration
- Authentication Security Assessment
- SQL Injection Analysis
- PDF Security Assessment
- Dictionary-Based Password Auditing
- Metadata Forensics
- Information Disclosure Analysis
- Vulnerability Assessment
- Risk Analysis
- Security Reporting

---

# 📌 13. Conclusion

The Mediroza General Hospital penetration testing project provided practical exposure to the different stages of a black-box web application security assessment.

The engagement demonstrates the importance of identifying weaknesses across multiple application layers, including reconnaissance, authentication, database interaction, document security, and information disclosure.

It also highlights the importance of evidence-based security assessments, proper risk evaluation, and actionable remediation recommendations.

A successful penetration test is not simply about finding vulnerabilities; it is about understanding their potential impact and helping organizations improve their security posture.

> Reconnaissance → Enumeration → Assessment → Validation → Impact Analysis → Remediation

---

## 👤 Project Information

| Category | Details |
|---|---|
| Project | Mediroza General Hospital Penetration Testing |
| Organization | NetworkWalks Academy |
| Program | Cybersecurity |
| Batch | [Your Batch] |
| Week | 04 |
| Assessment Type | Black-Box Web Application Penetration Test |
| Environment | Kali Linux |
| Prepared By | [Your Full Name] |

---

## 🔐 Ethical Use

This repository is intended for authorized cybersecurity training, educational purposes, and professional development.

Never conduct security testing against any system without explicit permission from its owner.

**NetworkWalks Academy | Week 04 | Mediroza General Hospital**
