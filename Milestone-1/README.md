# Milestone 1 — Initial Access

## Objective

Assess the patient portal's authentication behavior and determine whether the restricted patient-report area could be reached without valid credentials.

## Activities performed

According to the submitted report, authentication testing produced a database syntax error when malformed input was submitted to the patient portal. The report describes this behavior as evidence of unsafe SQL query handling. The weakness was sufficient to reach the restricted reporting area, where three encrypted patient PDF reports were available.

The solution reference describes the wider workflow as reconnaissance, locating the patient login page, comparing login responses, testing SQL error behavior, and accessing the report portal. This repository records the result and evidence references stated in the final report.

## Findings and outcome

- SQL error behavior was disclosed during authentication testing.
- The restricted patient-report area was reached.
- Three encrypted PDF reports were available for download.

The report rates the SQL injection / authentication weakness **Critical**.

## Evidence

| Repository file | Report evidence ID | Report figure | Description |
|---|---|---|---|
| `Evidence/M1-01-sql-error.png` | M1-01 | Figure 4.1 | SQL syntax error returned by the patient portal during authentication testing |
| `Evidence/M1-02-report-portal.png` | M1-02 | Figure 4.2 | Successful access to the restricted report area showing three encrypted reports |

## Security recommendation

Use parameterized queries or prepared statements, validate authentication inputs server-side, and avoid returning raw database errors to users. Detailed diagnostic errors should be logged securely on the server.
