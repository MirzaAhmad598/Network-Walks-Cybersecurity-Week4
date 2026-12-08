# Findings Summary

The following table summarizes the three material findings as presented in the submitted Week 4 final report.

| # | Finding | Severity | Exploitability | Impact | Reported evidence |
|---:|---|---|---|---|---|
| 1 | SQL injection / authentication weakness | Critical | High | Critical | M1-01, M1-02 |
| 2 | Recoverable PDF password protection | High | Medium | High | Figure 4.3; M2-01, M2-02, M2-03 verification entries |
| 3 | Publicly exposed database backup | Critical | High | Critical | Figures 4.4–4.6; M3-01 and M3-02 |

## Overall risk

**Critical.** The report describes a connected attack path: the authentication weakness enabled access to protected reports, recoverable PDF passwords allowed the reports to be opened, and a metadata clue led to a publicly accessible database backup containing sensitive personnel and shareholder information.

## Remediation summary

| Area | Recommended action |
|---|---|
| Authentication and input handling | Implement parameterized queries, strict server-side validation and secure authentication controls |
| Error handling | Prevent SQL/database error details from reaching end users; log diagnostic information securely |
| Sensitive document protection | Use strong, randomly generated passwords and a documented password policy; do not rely only on PDF passwords |
| Backup security | Keep database backups outside the public web root, disable directory listing and apply least-privilege permissions |
| Backup encryption | Encrypt backups using modern authenticated encryption and maintain keys separately |
| Exposure monitoring | Check for exposed backups, directory listings, sensitive files and accidental web-root deployment |
| Secure deployment | Remove obsolete migration files and temporary directories before production deployment |
| Periodic testing | Perform recurring security assessments and regression testing for SQL injection and information disclosure |

**Source:** Week4_Mediroza_Penetration_Testing_Report, Sections 4–6 and pages 2, 10–11.
