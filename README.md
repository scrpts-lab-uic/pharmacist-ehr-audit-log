# Pharmacist EHR Audit Log Analysis

Analysis code for **"Examining Pharmacists' Digital Work Patterns Using Electronic Health
Record Audit Log Data"** (manuscript under review).

This repository contains the full analytic pipeline used to characterise how pharmacists
in a health-system outpatient pharmacy spend their time inside the electronic health
record, using Epic audit log data from the 2024 calendar year.

## What the code does

| Stage | Description |
|---|---|
| 1. Classification crosswalk | Maps every unique `METRIC_GROUP` / `METRIC_NAME` pair to one of seven mutually exclusive task categories using a two-stage hierarchical rule set, followed by manual refinements |
| 2. Analytic cohort | Restricts the extract to the 14 pharmacists in the analytic cohort |
| 3. Active time estimation | Derives active EHR time from successive event timestamps, with 5-, 10- and 15-minute inactivity thresholds |
| 4. Aggregation | Rolls active time up to pharmacist-day and pharmacist-week level |
| 5. Outputs | Produces the published figure and the threshold sensitivity analysis |

The seven task categories are: Orders & medication management; Clinical review &
charting; Communication & workflow coordination; Reporting, analytics & dashboards;
Documentation, images & media; Patient administration & scheduling; and Billing &
financial operations.

## Repository structure

```
analysis/
  audit-log-analysis.qmd      Full pipeline, classification through figure
data/
  README.md                   Data access terms and the expected schema
  example/
    audit_log_example.csv     Small synthetic extract (200 rows, same columns)
```

## Data availability

The audit log extract analysed in the manuscript **cannot be shared openly**. Because
audit log records combine employee identifiers with patient encounter identifiers and
precise timestamps, the data carry a re-identification risk for both pharmacists and
patients even after coding. Access to the complete logs requires a data use agreement.
See [`data/README.md`](data/README.md) for the schema and how to request access.

A small **synthetic** example extract is provided so the pipeline can be read, run and
adapted without access to the real data. It is generated, not sampled from the real
extract, and reproduces the column structure only — not the published results.

## Requirements

- R 4.5.1 or later
- R packages: `data.table`, `ggplot2`
- Quarto (to render the `.qmd`; the chunks can also be run interactively in RStudio)

```r
install.packages(c("data.table", "ggplot2"))
```

## Running the analysis

Against the bundled synthetic example:

```bash
quarto render analysis/audit-log-analysis.qmd
```

Against a real extract:

```bash
quarto render analysis/audit-log-analysis.qmd -P data_path:/path/to/AuditLogAll.csv
```

The data path is a Quarto parameter, so no file paths need to be edited in the document.

## Notes on the analysis

- Weeks are defined as Monday-start calendar weeks. Days and weeks with no recorded EHR
  activity are excluded, so "active days" and "active weeks" are days and weeks with
  audit log events rather than independently verified days worked.
- The analytic cohort is defined by a hard-coded vector of 14 coded employee
  identifiers. These are site-specific and meaningless outside the source extract.

## Citation

If you use this code, please cite the manuscript. A `CITATION.cff` file is included and
will be updated with the full reference once the article is published.

## Funding

This project was funded, in part, by the University of Illinois Chicago Retzky College of
Pharmacy Hans W. Vahlteich Research Scholar award. The project leveraged services
supported by the National Center for Advancing Translational Sciences, National
Institutes of Health, through Grant Award Number UM1TR005438.

## Authors

Johnson Osei, Sodam Kim, Gianna V. Marino, Jennifer Halsey, Andrew Donnelly, and
Taylor L. Watterson.

Correspondence: Taylor L. Watterson, PharmD, PhD — tlwatt@uic.edu
