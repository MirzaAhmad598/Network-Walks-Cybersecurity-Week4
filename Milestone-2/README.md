# Milestone 2 — Crack the Encryption / Data Extraction

## Objective

Evaluate the strength of the password protection applied to the three patient PDF reports retrieved during Milestone 1.

## Activities performed

The submitted report states that John the Ripper / Johnny was used to recover passwords for all three PDF files. Recovery was verified by successfully creating decrypted working copies. The solution reference describes extracting PDF hashes, trying the built-in wordlist, using the instructor-provided JTR wordlist where the initial list did not succeed, and creating a decrypted copy with `qpdf`.

The report does not reproduce the recovered password list. This repository therefore does not include passwords or extracted hashes.

## Outcome

All three PDF passwords were recovered in the authorized assessment, and decrypted working copies were successfully created. The report rates recoverable PDF password protection **High**.

## Evidence

| Repository file | Report evidence ID | Report figure | Description |
|---|---|---|---|
| `Evidence/M2-01-pdf-password-recovery.png` | M2-01 | Figure 4.3 | Password recovery evidence for the first PDF |
| `Evidence/M2-02-pdf-password-recovery.png` | M2-02 | Figure 4.3 | Password recovery evidence for the second PDF |
| `Evidence/M2-03-pdf-password-recovery.png` | M2-03 | Figure 4.3 | Password recovery evidence for the third PDF |

The three supplied screenshots are separate raw evidence items corresponding to M2-01 through M2-03. Together they support the report's Figure 4.3, which summarizes recovery of all three PDF passwords.

## Security recommendation

Use strong, randomly generated and unique passwords for encrypted reports. Prefer centrally managed access controls for sensitive documents instead of relying solely on PDF passwords, and review the encryption and password policy used by the reporting system.
