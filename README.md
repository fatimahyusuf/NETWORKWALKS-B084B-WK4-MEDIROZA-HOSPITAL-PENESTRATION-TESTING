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

<img width="553" height="516" alt="Screenshot 2026-12-05 184050" src="https://github.com/user-attachments/assets/8fe6017a-6296-4bf4-8f55-3eada7b9fdd2" />

A single quote in the username field exposes a raw MySQL syntax error.

<img width="965" height="551" alt="login" src="https://github.com/user-attachments/assets/5cdc8395-08e0-4c16-ac14-0e81c9e826d1" />

The `admin'--` payload logs in with no valid credentials.

<img width="1857" height="821" alt="Screenshot 2026-12-01 165133" src="https://github.com/user-attachments/assets/955c92a9-13b0-4e76-b82c-971a09abe959" />
Access granted — three downloadable, encrypted patient lab reports.

<img width="801" height="448" alt="Screenshot 2026-12-01 200233" src="https://github.com/user-attachments/assets/f961a1aa-6122-4282-9994-d68711f1611a" />
All three encrypted PDFs downloaded for further analysis.


---

### F-02 — Weak Passwords on Encrypted Lab Reports 🟠 High
**Milestone M2 · Target:** the three downloaded PDFs

Two of three PDFs cracked instantly against a 100-word built-in list. The third resisted that list but fell within minutes to a larger 3,556-word dictionary via John the Ripper. All three were then decrypted with QPDF.

<img width="874" height="611" alt="Screenshot 2026-12-05 160519" src="https://github.com/user-attachments/assets/96936e3e-beed-4c0e-96c6-5d40cb04ee1e" />
patient_report_1.pdf cracked instantly → 123456.

<img width="1087" height="520" alt="Screenshot 2026-12-04 083849" src="https://github.com/user-attachments/assets/ec2dcd59-fbde-4403-917f-8dc8fd025473" />
patient_report_2.pdf cracked instantly → password.

<img width="922" height="462" alt="Screenshot 2026-12-04 090710" src="https://github.com/user-attachments/assets/3f736f77-1723-4e09-b736-300e2acccdca" />
patient_report_3.pdf survives the built-in 100-password list.

<img width="1151" height="636" alt="Screenshot 2026-12-04 090616" src="https://github.com/user-attachments/assets/74b6b55f-e42e-4512-a29f-5fe41e78c598" />
Escalating to a 3,556-word list cracks it → !@#$%^&.

<img width="674" height="609" alt="report 1" src="https://github.com/user-attachments/assets/5445cb6a-478e-46de-a2ab-f5355d3ff1d5" />
Result after cracking the password for patient_report_1

<img width="986" height="611" alt="Screenshot 2026-12-05 160551" src="https://github.com/user-attachments/assets/80b59fe8-bb9f-49d2-beae-01d0aaa57d43" />

Result after cracking the password for patient_report_2

<img width="653" height="588" alt="report3" src="https://github.com/user-attachments/assets/aa7539bc-1e38-47ab-8e5a-967a974bb806" />

Result after cracking the password for patient-report_3


**Impact:** Encryption is only as strong as the password behind it — two files used top-100 dictionary passwords, the third fell to a small wordlist. 


<img width="855" height="732" alt="Screenshot 2026-12-05 192428" src="https://github.com/user-attachments/assets/335b6c9f-2359-4b4b-9a61-48dfa1445ece" />
<img width="880" height="715" alt="Screenshot 2026-12-05 191909" src="https://github.com/user-attachments/assets/0fda1f9b-67f1-4de8-aa59-e59eb679dc95" />
QPDF decrypt all three pdf using the recovered password and also using ediftool against the decrypted pdfs.

---

### F-03 — Metadata Disclosure → Exposed Database Backup 🔴 Critical
**Milestone M3 · Target:** PDF metadata, `/old/` path on the server

Running ExifTool against the decrypted PDFs surfaced a `Comments` field on `patient_report_3.pdf` (the Thompson report — the same file that needed John the Ripper to crack) left by an internal IT staff member:

> *"DB backup moved to /old before site migration, do not delete"*

That path was still publicly reachable, and it held a full SQL backup of the hospital's HR database: a `staff` table (30 records — name, role, department, contact info, national ID, salary) and a `shareholders` table (10 records — name, equity stake, share class).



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
