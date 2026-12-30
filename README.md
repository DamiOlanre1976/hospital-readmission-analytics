# Hospital Readmission Analytics | Power BI

A three-page healthcare analytics project examining 30-day hospital readmissions, eligible admissions, readmission timing and differences across patient and service categories. The report is designed for operational monitoring, service-level investigation and admission-level review.

**Tools:** Power BI Desktop · DAX · Power Query · dimensional data modeling · interactive reporting

## Business problem

A hospital operations team needs to know how often eligible admissions are followed by a return within 30 days, where readmission rates are concentrated, and which cases warrant further review. Counting all admissions without considering eligibility can distort the rate. Comparing counts alone can also overlook differences in admission volume between departments.

This report addresses four questions:

- How frequently do eligible admissions lead to a 30-day readmission?
- How do admissions and readmission rates change over time?
- Which departments and patient/admission categories have comparatively high observed rates or volumes?
- Which admission records contribute to the reported metrics, and what eligibility or follow-up status do they have?

## Dashboard 1 — Overview

![Hospital readmission overview dashboard, filtered to 2025](screenshots/overview.webp)

The overview combines interactive slicers, KPI cards, monthly trend lines, a readmission-timing distribution and breakdowns by department and admission category. It helps managers distinguish service workload from the frequency of readmissions.

### 2025 snapshot

| KPI | Reported value |
|---|---:|
| Total admissions | 5,781 |
| Eligible admissions | 4,960 |
| 30-day readmissions | 1,351 |
| 30-day readmission rate | 27.2% |
| Unplanned readmission rate | 20.6% |
| Average length of stay | 5.28 days |
| Median days to readmission | 8 days |

The 1,351 readmissions come from the total row on the Drivers dashboard. Dividing 1,351 by 4,960 gives 27.24%, consistent with the displayed 27.2%. Admissions are events, not necessarily unique people. The unplanned rate is a displayed value subject to the reconciliation check in the validation notes.

## Dashboard 2 — Drivers

![Hospital readmission drivers dashboard, filtered to 2025](screenshots/drivers.webp)

The Drivers page compares readmission rates across department, admission type, primary diagnosis, recorded sex, discharge destination and length-of-stay group. A department-level table adds eligible volume, number of readmissions and share of all readmissions. A stacked bar chart distinguishes planned, unplanned and unclassified readmissions.

### Findings and operational implications

| Observation (2025) | Why it matters |
|---|---|
| Respiratory Medicine: 285 readmissions from 911 eligible admissions (31.3%); 21.1% of readmissions. | A comparatively high rate and sizeable volume make this department a useful priority for further review. |
| Geriatrics and Cardiology both display 30.7% readmission rates. | Comparable rates merit comparison of eligible volume, case mix and discharge pathways. |
| General Surgery displays 21.6% (161 of 747). | A lower observed rate is a comparison point, not proof of better care. |
| Approximately 38% of recorded readmissions occur within seven days (37.97% displayed). | Early returns are a useful starting point for reviewing transition-of-care processes and follow-up. |
| Emergency admissions display 27.7%; elective admissions 26.9%. | Compare admission types with their denominators before prioritizing action. |

These are descriptive patterns from the report. They do not establish causes, avoidability, or clinical performance. Differences may reflect case mix and other factors not controlled for in this dashboard.

## Dashboard 3 — Patient Details

The third report page supports case-level review through year-month, department, eligibility status, readmission status and readmission timing slicers. It includes four KPI cards and a detailed table with admission identifiers, diagnosis, admission/discharge dates, next admission date and timing/status fields.

The supplied screenshot with all slicers set to All displays:

| KPI | Reported value |
|---|---:|
| Total admissions | 16,603 |
| Eligible admissions | 14,954 |
| 30-day readmissions | 3,918 |
| 30-day readmission rate | 26.2% |

The detailed screenshot and original report file are not distributed in this portfolio package because they may contain individual-level healthcare data. This page is documented without displaying patient records.

## Analytical approach

1. Analyze admission-level events using a central fact table and supporting dimension tables.
2. Distinguish total admission events from eligible admission events when interpreting readmission rates.
3. Use next-admission dates, discharge dates, eligibility/status fields, readmission timing groups and length-of-stay groups to support the report's analysis.
4. Present monthly admission trends and discharge-based readmission trends separately, then compare rates and counts across cohorts.
5. Provide interactive exploration at overview, category and admission-record levels.

The PBIX model diagram contains **Fact Admissions**, **CalendarTable**, five descriptive dimensions and four measure tables. The report contains three pages, 14 distinct measures referenced by visuals, and 48 visual elements (including slicers, headers and navigation controls).

**Technical evidence:** [Model and measure documentation](docs/model-and-measures.md) · [Complete visual field inventory](docs/visual-inventory.csv) · [Metric validation and limitations](docs/validation.md)

## Project files

| Path | Contents |
|---|---|
| screenshots/ | Original aggregate screenshots of the Overview and Drivers pages. |
| docs/model-and-measures.md | Model table names, measure inventory, intended interpretation and extraction limitations. |
| docs/visual-inventory.csv | Extracted visual types and field/measure bindings for all three report pages. |
| docs/validation.md | Screenshot-based KPI reconciliation, department breakdown and follow-up checks. |

## Reproducibility and data protection

This repository is a portfolio presentation of an existing Power BI report, not a runnable distribution of its model or a clinical benchmarking product. Source-data provenance, data-sharing authorization, exact DAX/M expressions, active relationships and data refresh settings have not yet been independently verified. The screenshot values are report outputs, not independently recalculated from source records. The PBIX, patient-level data and patient-details screenshot are withheld until sharing permission and data safety are confirmed.

To reproduce the analysis, obtain an authorized or genuinely synthetic dataset and the corresponding reviewed Power BI model. See the technical documentation for the items that remain to be validated.
