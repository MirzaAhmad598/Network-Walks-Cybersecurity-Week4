# Milestone 4 — Penetration Testing Report

## Objective

Consolidate the results from Milestones 1–3 into a penetration-testing report, assign severity levels, assess the overall risk and provide remediation recommendations.

## Report-based outcome

The submitted report identifies three material findings:

1. SQL injection / authentication weakness — **Critical**
2. Recoverable PDF password protection — **High**
3. Publicly exposed database backup — **Critical**

The report assesses the overall engagement risk as **Critical**. Its risk assessment considers exploitability, confidentiality impact and the demonstrated business effect within the authorized assessment.

## Results artifact

The report-derived findings summary is available in [`Results/findings-table.md`](Results/findings-table.md).

## Evidence references

Milestone 4 is supported by the findings, risk-rating and remediation sections of the submitted final report. No separate Milestone 4 screenshot was supplied. The Markdown findings table is therefore the repository's results artifact; no screenshot or evidence item has been fabricated.

## Priority remediation themes

- Correct SQL query handling and authentication controls.
- Prevent detailed database errors from reaching end users.
- Strengthen sensitive document password protection and access control.
- Remove backups from public web directories and disable directory listing.
- Improve backup encryption, monitoring and secure deployment practices.
