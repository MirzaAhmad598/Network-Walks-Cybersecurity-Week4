# Milestone 3 — Deep Reconnaissance / Critical Data Exposure

## Objective

Analyze the recovered PDF material for information that could reveal additional exposed resources within the authorized target, then assess the discovered backup exposure.

## Activities performed

The submitted report states that metadata from the third decrypted PDF contained a comment pointing to a database backup moved to `/old`. The `/old/` directory was then found to have public directory listing enabled, exposing `mediroza_db_backup_2019.sql`.

The report describes the SQL backup as containing a staff table with monthly salary information and a shareholders table with ownership information. It records that unnecessary personal identifiers such as contact numbers, email addresses and national identification numbers were not reproduced in the report.

## Outcome

A publicly accessible database backup was identified. The report assesses the exposed database backup as **Critical** because it made personnel compensation and corporate ownership information accessible through the web server without requiring database credentials.

## Evidence

| Repository file | Report evidence ID / figure | Description |
|---|---|---|
| `Evidence/M3-01-pdf-metadata.png` | M3-01; Figure 4.4 | PDF metadata showing the comment that points to the `/old` backup location |
| `Evidence/M3-02-exposed-backup-directory.png` | M3-02; Figure 4.5 | Public directory listing showing the exposed SQL backup file |
| `Evidence/M3-03-shareholder-data.png` | Figure 4.6 | SQL evidence showing the shareholders table and ownership data |

**Reference note:** Figure 4.6 is included as the supplied shareholder-table evidence image. The report's evidence-handling table groups Figures 4.4–4.6 under Milestone 3. The report separately labels M3-01 as the metadata clue and M3-02 as directory exposure; it does not assign a separate M3 evidence ID to Figure 4.6.

## Security recommendation

Remove database backups from web-accessible directories, disable directory listing, store backups outside the web document root, apply least-privilege access controls, encrypt sensitive backups, and maintain appropriate backup inventory and retention procedures.

## Data handling

The shareholder screenshot contains business ownership information. Review authorization and disclosure requirements before publishing this repository publicly. The raw SQL backup and full personnel records are not included in this repository.
