# Data

## The real extract is not in this repository

The audit log data analysed in the manuscript are **not** openly available. Audit log
records pair coded employee identifiers with coded patient and encounter identifiers and
second-level timestamps. That combination carries a re-identification risk for both
pharmacists and patients, and release could also enable punitive use of individual
pharmacist performance metrics. Access to the complete logs requires a data use
agreement.

To request access, contact Taylor L. Watterson (tlwatt@uic.edu).

## Expected schema

The pipeline expects a single CSV with one row per audit log event and the following
columns.

| Column | Type | Description |
|---|---|---|
| `SESSION_ID` | character | Unique Epic cache process per user login instance |
| `ANON_PAT_ID` | integer | Coded identifier for each patient |
| `ANON_EMP_ID` | integer | Coded identifier for each pharmacy employee |
| `ANON_CSN_ID` | integer | Coded identifier for each patient visit, call or interaction |
| `METRIC_NAME` | character | The action performed within the EHR |
| `METRIC_GROUP` | character | Where in the EHR the action took place (the "event area") |
| `ACCESS_TIME` | character | Timestamp the action completed, formatted `%Y-%m-%dT%H:%M:%SZ` (UTC) |

The published analysis used an extract of 7,500,203 events covering 384 unique metric
names for 14 pharmacists between January and December 2024.

## Synthetic example

`example/audit_log_example.csv` holds 200 synthetic events for five fictional employee
identifiers. It was generated to match the schema above so the pipeline can be run and
inspected without access to the real data. It is **not** a sample of the real extract and
does not reproduce the published results.
