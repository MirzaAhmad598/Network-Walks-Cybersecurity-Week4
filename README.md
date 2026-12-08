# Mediroza General Hospital — Week 4 Penetration Testing

**Program:** Networkwalks Cybersecurity — Week 4  
**Assessment type:** Black-box web application penetration test  
**Target:** `https://medirozahospital.com`  
**Pentester named in the submitted report:** Ahmad Ghaffari  
**Report date:** 30 November 2026

## Project overview

This repository organizes the Week 4 Mediroza General Hospital penetration-testing work into four milestones. The milestone documentation follows the activities, results, terminology, evidence identifiers and figure references in the submitted final report.

The assessment report describes a chain of weaknesses involving the patient portal, recoverable PDF password protection, PDF metadata and a publicly exposed database backup. The report assesses the overall risk as **Critical**.

## Milestones

1. **Milestone 1 — Initial Access:** Authentication testing exposed SQL error behavior and enabled access to the restricted patient-report area.
2. **Milestone 2 — Crack the Encryption / Data Extraction:** Password recovery was demonstrated for all three retrieved PDF reports, and decrypted working copies were verified.
3. **Milestone 3 — Deep Reconnaissance / Critical Data Exposure:** PDF metadata pointed to `/old/`; directory listing exposed a SQL backup containing personnel and shareholder information.
4. **Milestone 4 — Penetration Testing Report:** Findings, severity, risk assessment and remediation actions are summarized in the results table.

## Repository structure

```text
Week4-Mediroza-Penetration-Testing/
├── README.md
├── Milestone-1/
│   ├── README.md
│   └── Evidence/
│       ├── M1-01-sql-error.png
│       └── M1-02-report-portal.png
├── Milestone-2/
│   ├── README.md
│   └── Evidence/
│       ├── M2-01-pdf-password-recovery.png
│       ├── M2-02-pdf-password-recovery.png
│       └── M2-03-pdf-password-recovery.png
├── Milestone-3/
│   ├── README.md
│   └── Evidence/
│       ├── M3-01-pdf-metadata.png
│       ├── M3-02-exposed-backup-directory.png
│       └── M3-03-shareholder-data.png
├── Milestone-4/
│   ├── README.md
│   └── Results/
│       └── findings-table.md
└── Final-Report/
    └── Week4-Final-Report.pdf
```

## Evidence and report references

Evidence filenames are descriptive repository filenames. Their report identifiers and figure references are preserved in the milestone READMEs. The three M2 screenshots collectively support Figure 4.3; they are not presented as three separately numbered report figures. M3-03 is the supplied screenshot corresponding to Figure 4.6.

Milestone 4 has no separate screenshot supplied for this repository. Its findings table is documented in Markdown from the submitted report rather than represented by an invented screenshot.

## Tools and techniques

The report records Kali Linux, WhatWeb, `curl`, Gobuster, Networkwalks Password Cracker, ExifTool, `pdftotext`, `qpdf`, and John the Ripper / Johnny among the tools used. The solution reference provides additional procedural context; the submitted final report remains the authority for the activities and evidence references documented here.

## Authorization and responsible use

The submitted report states that testing was performed against the assigned training target in a controlled educational environment with written authorization. Do not apply these techniques to systems without explicit written permission from their owners.

## Data handling notice

The supplied evidence includes screenshots of a database backup directory and shareholder records. The report also describes personnel and corporate information in the underlying backup. Review this material before publishing the repository publicly. Prefer a private repository or appropriately redacted evidence where disclosure is not authorized. Passwords, hashes, raw database backups, national identification numbers, phone numbers and email addresses are intentionally not added as separate repository artifacts.
