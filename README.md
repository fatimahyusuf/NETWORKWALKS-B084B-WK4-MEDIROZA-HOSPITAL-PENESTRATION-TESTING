# NETWORKWALKS-B084B-WK4-MEDIROZA-HOSPITAL-PENESTRATION-TESTING

# Mediroza General Hospital — Penetration Testing Project (Batch B084)

## 🔖 Disclaimer

This project was conducted in a **controlled, educational environment** as part of a Networkwalks penetration testing training program. Written authorization was granted by the client (a simulated training target) for this engagement. The techniques documented here must **never** be applied to any system without explicit written permission from the system owner.

## 📋 Project Overview

A black-box penetration test against a simulated hospital web application (`medirozahospital.com`), performed independently as part of Networkwalks Batch B083, Week 4. The goal was to identify exploitable vulnerabilities, demonstrate real-world impact through exploitation, and deliver a professional penetration testing report.

**Engagement type:** Black-box web application penetration test
**Methodology:** Aligned with PTES / OWASP Testing Guide phases — reconnaissance, enumeration, exploitation, post-exploitation, reporting

## 🎯 Objectives (Milestones)

| # | Milestone | Goal |
|---|---|---|
| M1 | Initial Access | Identify and exploit a flaw in the web application to access restricted patient data |
| M2 | Data Extraction | Recover and decrypt protected files obtained during initial access |
| M3 | Critical Data Exposure | Investigate further to uncover a deeper, higher-impact exposure on the server |
| M4 | Reporting | Document the full engagement in a professional penetration testing report |

## 🔍 Summary of Findings

| ID | Finding | Severity |
|---|---|---|
| F-01 | SQL injection authentication bypass on the patient portal login | **Critical** |
| F-02 | Weak/dictionary passwords protecting encrypted patient document downloads | **High** |
| F-03 | Sensitive metadata disclosure leading to an exposed legacy database backup (staff & shareholder records) | **Critical** |

The three findings chained together: an unauthenticated login bypass led to encrypted file downloads, which were cracked, whose metadata then revealed the path to an unrelated, more serious server-side exposure — demonstrating how low-severity oversights (like leftover file metadata) can escalate an attack's overall impact.

*Full technical details, reproduction steps, and evidence are documented in the private engagement report and were not published here, as some findings reference realistic PII patterns.*

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| Manual SQL injection testing | Identifying and exploiting the authentication bypass |
| Networkwalks Hash Calculator | Extracting password hashes from encrypted PDFs |
| Networkwalks Password Cracker | Dictionary/wordlist attacks against extracted hashes |
| John the Ripper | Cracking a stronger password after initial wordlist attempts failed |
| QPDF | Decrypting password-protected PDFs once passwords were recovered |
| ExifTool | Metadata analysis — the pivot point that led to the M3 finding |

## 🧠 Skills Demonstrated

- Web application vulnerability identification & exploitation (SQLi, authentication bypass)
- Offline password/hash cracking methodology
- File metadata forensics and information disclosure analysis
- Vulnerability chaining and impact analysis
- Professional security reporting (executive summary, risk rating, remediation)

## 📋 Executive Summary

Testing uncovered a complete attack chain that required no valid credentials at any stage. An unauthenticated attacker could:

1. Bypass the patient portal login using **SQL injection** and retrieve three patients' confidential lab reports.
2. Recover the passwords protecting those encrypted PDFs using **dictionary and wordlist-based cracking**, fully decrypting all three.
3. Extract **metadata** from one decrypted PDF that disclosed the location of a **legacy database backup** still reachable on the production server — exposing salary, national ID, and contact details for all 30 hospital staff, plus the hospital's shareholder register.

| Severity | Count | Findings |
|---|---|---|
| 🔴 Critical | 2 | F-01, F-03 |
| 🟠 High | 1 | F-02 |

## 🎯 Scope and Methodology

- **Target:** https://medirozahospital.com (web application only)
- **Type:** Full black-box penetration test — no credentials or internal docs provided
- **Duration:** 5 days
- **Rules:** target domain only; no social engineering; no denial-of-service; no out-of-scope testing
- **Authorization:** written permission granted by the client
- **Approach:** reconnaissance → enumeration → exploitation → post-exploitation → reporting (aligned with PTES / OWASP Testing Guide)

| Tool | Purpose |
|---|---|
| Manual SQL injection testing | Identifying and exploiting the authentication bypass |
| Networkwalks Hash Calculator | Extracting password hashes from encrypted PDFs |
| Networkwalks Password Cracker | Dictionary/wordlist attacks against extracted hashes |
| John the Ripper | Cracking a stronger password after initial wordlist attempts failed |
| QPDF | Decrypting password-protected PDFs once passwords were recovered |
| ExifTool | Metadata analysis — the pivot point that led to the M3 finding |

## 🔍 Findings and Proof of Exploitation

### F-01 — SQL Injection Authentication Bypass 🔴 Critical
**Milestone M1 · Target:** patient portal login form

A single quote in the username field triggered a raw MySQL error, confirming unsanitized input. Submitting `admin'--` as the username bypassed authentication completely, with no valid credentials needed.

![SQL syntax error](screenshots/fig01-sqli-error.png)
*A single quote in the username field exposes a raw MySQL syntax error.*

![Auth bypass](screenshots/fig02-sqli-auth-bypass.png)
*The `admin'--` payload logs in with no valid credentials.*

![Portal access](screenshots/fig03-portal-access.png)
*Access granted — three downloadable, encrypted patient lab reports.*

![Downloaded PDFs](screenshots/fig04-downloaded-pdfs.png)
*All three encrypted PDFs downloaded for further analysis.*

**Impact:** Any unauthenticated attacker can pull any patient's lab reports — a full breach of patient confidentiality.

---

### F-02 — Weak Passwords on Encrypted Lab Reports 🟠 High
**Milestone M2 · Target:** the three downloaded PDFs

Two of three PDFs cracked instantly against a 100-word built-in list. The third resisted that list but fell within minutes to a larger 3,556-word dictionary via John the Ripper. All three were then decrypted with QPDF.

![Report 1 cracked](screenshots/fig05-crack-report1.png)
*`patient_report_1.pdf` cracked instantly → `123456`.*

![Report 2 cracked](screenshots/fig06-crack-report2.png)
*`patient_report_2.pdf` cracked instantly → `password`.*

![Report 3 resists built-in list](screenshots/fig07-report3-wordlist-fail.png)
*`patient_report_3.pdf` survives the built-in 100-password list.*

![Report 3 cracked with larger list](screenshots/fig08-report3-cracked-jtr.png)
*Escalating to a 3,556-word list cracks it → `!@#$%^&`.*

![QPDF decrypting all three](screenshots/fig09-qpdf-decrypt.png)
*QPDF decrypts all three PDFs using the recovered passwords.*

**Proof of recovered contents** (patient name, ID and DOB redacted; results shown as proof of decryption):

![Decrypted report 1](screenshots/fig10-decrypted-report1-dlamini-redacted.png)
*Decrypted `patient_report_1.pdf` — Full Blood Count.*

![Decrypted report 2](screenshots/fig11-decrypted-report2-reddy-redacted.png)
*Decrypted `patient_report_2.pdf` — Lipid Profile.*

![Decrypted report 3](screenshots/fig12-decrypted-report3-thompson-redacted.png)
*Decrypted `patient_report_3.pdf` — the file that needed John the Ripper to crack.*

**Impact:** Encryption is only as strong as the password behind it — two files used top-100 dictionary passwords, the third fell to a small wordlist. The confidentiality control was effectively worthless.

---

### F-03 — Metadata Disclosure → Exposed Database Backup 🔴 Critical
**Milestone M3 · Target:** PDF metadata, `/old/` path on the server

Running ExifTool against the decrypted PDFs surfaced a `Comments` field on `patient_report_3.pdf` (the Thompson report — the same file that needed John the Ripper to crack) left by an internal IT staff member:

> *"DB backup moved to /old before site migration, do not delete"*

That path was still publicly reachable, and it held a full SQL backup of the hospital's HR database: a `staff` table (30 records — name, role, department, contact info, national ID, salary) and a `shareholders` table (10 records — name, equity stake, share class).

![ExifTool metadata leak](screenshots/fig13-exiftool-metadata-leak.png)
*ExifTool reveals the internal comment disclosing the legacy backup path.*

**Exposed data, summarized** (full record-level detail withheld from this public write-up):

| Department grouping | Staff count | Monthly salary range (ZAR) |
|---|---|---|
| Management / Medical Leadership | 3 | 138,000 – 160,000 |
| Clinical Consultants & Specialists | 6 | 118,000 – 135,000 |
| Finance | 2 | 29,000 – 152,000 |
| IT | 2 | 46,000 – 58,000 |
| Nursing & Theatre | 4 | 33,000 – 42,000 |
| Diagnostics / Radiology / Pharmacy | 6 | 26,000 – 61,000 |
| Operations, HR, Admin, Front Office, Supply Chain | 7 | 19,000 – 96,000 |
| **Total** | **30** | **19,000 – 160,000** |

| Shareholder category | Combined stake |
|---|---|
| Largest single shareholder (individual) | 18% |
| Corporate / trust holders (2 entities) | 26% |
| Other individual physician & staff shareholders (7 people) | 56% |

**Impact:** Full exposure of every staff member's personal and financial data (national ID numbers included) plus the hospital's ownership structure — chained from a single login-form weakness into a critical-scale data breach.

## ⚠️ Risk Rating

| ID | Finding | Severity | Likelihood | Why |
|---|---|---|---|---|
| F-01 | SQL injection auth bypass | 🔴 Critical | High | No credentials needed; one payload = full access |
| F-02 | Weak/dictionary PDF passwords | 🟠 High | Medium | 2 of 3 cracked instantly; 3rd fell to a small wordlist |
| F-03 | Metadata leak → exposed DB backup | 🔴 Critical | Medium | Internal comment disclosed a still-public backup with full HR/shareholder data |

## 🛠️ Recommendations and Remediation

**F-01:** parameterized queries everywhere · strict input validation · least-privilege DB account · generic error messages in production · WAF · MFA on the portal · regular SAST/DAST + retest

**F-02:** high-entropy, system-generated passwords per document · deliver via a separate secure channel · move toward authenticated in-portal viewing instead of locally encrypted files · enforce password complexity in the reporting module

**F-03:** remove the `/old/` directory and legacy backup immediately · store backups off-server, access-controlled and encrypted · auto-strip metadata before documents leave the system · formal decommissioning checklist · disable directory listing, least-privilege file permissions · periodic external attack-surface scans · assess breach-notification duties (e.g. POPIA) given the exposed national ID numbers

## 🧠 Conclusion

A single unauthenticated login-form weakness, chained with weak document passwords and a stray piece of metadata, escalated into a full-scale breach spanning patient, staff, and shareholder data. None of the three steps needed advanced tooling — the risk came from how easily they connected. Remediation should start with the SQL injection fix and removal of the exposed backup, followed by a retest.


## 👤 Author

[Yusuf Fatimah Itunuoluwa] — Networkwalks Batch B084
