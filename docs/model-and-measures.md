# Model and measure documentation

## Evidence and scope

The original PBIX was inspected as a local archive. Its report layout and diagram metadata were readable. The model payload uses XPress9 compression; the exact measure definitions, calculated columns, partition/Power Query expressions, source credentials, refresh configuration and relationship cardinalities could not be extracted with the available tooling. This document records actual model/table names and measure references, not reconstructed DAX or M code.

## Data model

The diagram contains the following 11 table names:

| Table | Role inferred from its name and report field references |
|---|---|
| Fact Admissions | Central admission-level analysis; visible fields include patient/admission IDs, admission/discharge/next admission dates, length of stay, days to readmission, timing and eligibility statuses. |
| CalendarTable | Time dimension; Year and Year-Month used for slicers and trend axes. |
| Dim Admission Type | AdmissionType and AdmissionCategory. |
| Dim Department | DepartmentName. |
| Dim Discharge Destination | DischargeDestination. |
| Dim Patient | RecordedSex. |
| Dim Primary Diagnosis | PrimaryDiagnosis and DiagnosisShortName. |
| _Measures | Core admission, eligibility, readmission and rate measures. |
| _Monthly Measures | Measures for monthly admission and readmission trends. |
| _Time Measures | Length-of-stay and readmission-timing metrics. |
| _Timing Group and Share Measures | Timing-distribution and readmission-share metrics. |

The model resembles a fact-and-dimension design. The diagram alone does not prove which relationships exist, their active/inactive state, cross-filter direction or cardinality. Confirm these in Model view before describing the model as a specific star schema.

## DAX measure references

All 14 references below were found in the actual report's visual queries. The final column describes their apparent reporting purpose; it is **not** a recovered DAX expression.

| Measure table | Measure | Used on | Interpretation |
|---|---|---|---|
| _Measures | 30-Day Readmission Rate | Drivers, Overview, Patient Details | Percentage of eligible admissions reported as readmitted within 30 days; reconciled against screenshot totals. |
| _Measures | Total 30-Day Readmissions | Drivers, Overview, Patient Details | Reported count of admissions meeting the 30-day readmission criterion. |
| _Measures | Total Admissions | Overview, Patient Details | Number of admission events in the relevant filter context. |
| _Measures | Total Eligible Admissions | Drivers, Overview, Patient Details | Reported count of admission events included in the eligible population. |
| _Measures | Total Planned Readmissions | Drivers | Reported count of planned 30-day readmissions, used in the department breakdown. |
| _Measures | Total Unclassified Readmissions | Drivers | Reported count of readmissions with unclassified planning status. |
| _Measures | Total Unplanned Readmissions | Drivers | Reported count of unplanned readmissions, used in the department breakdown. |
| _Measures | Unplanned Readmission Rate | Overview | Displayed percentage for unplanned readmissions; verify the exact eligible denominator and categorization. |
| _Monthly Measures | Monthly Admissions | Overview | Admission volume by month, labeled by arrival date on the report. |
| _Monthly Measures | Monthly Readmissions | Overview | Monthly readmissions shown as a tooltip on the discharge-date rate trend. |
| _Time Measures | Average Length of Stay | Overview | Reported average stay duration in days; verify eligible population and null handling. |
| _Time Measures | Median Days to Readmission | Overview | Reported middle value of the days-to-return distribution; verify status filters. |
| _Timing Group and Share Measures | Readmission Timing Group Percentage | Overview | Reported distribution of readmissions across timing groups. |
| _Timing Group and Share Measures | Share of Readmissions | Drivers | Department contribution to the overall readmission volume within the selected report scope. |

## Power Query and calculation lineage: what to verify

| Business logic | Evidence in the report | Verification still needed |
|---|---|---|
| Grain and data quality | AdmissionID and PatientID are present in the details table. | Confirm one row per admission, unique AdmissionID and duplicate-resolution rules. |
| Next admission | NextAdmissionDate and DaysToReadmission appear in details. | Verify patient-level ordering, tie handling, treatment of same-day returns and whether next admission is the first subsequent eligible event. |
| Eligibility | EligibilityStatus slicer; eligible/not-eligible and insufficient-follow-up examples in original screenshot. | Document transfer exclusions, death/other exclusions if applicable, follow-up window and dataset end date exactly as implemented. |
| Readmission classification | ReadmissionStatus, ReadmissionTimingGroup and departmental planned/unplanned/unclassified measures. | Confirm 30-day boundary, status labels, missing dates and whether planning status refers to the index or return admission. |
| Length of stay | LengthOfStay and LengthOfStayGroup; average length-of-stay KPI. | Verify date arithmetic, grouping boundaries and population used by the average. |
| Date context | CalendarTable Year and Year-Month, chart labels for arrival/discharge dates. | Inspect actual date relationships and DAX to confirm how arrival vs discharge filtering is applied. |
| Rate and share measures | Department rate and readmission-share columns; timing distribution. | Verify exact denominators and which filters each measure retains/removes. |

Do not present a proposed calculation as the original expression. Recover the exact DAX, calculated columns and M code from an authorized model export before using this repository as a reproducible build.

## Report layout

| Page | Visual elements | Main purpose |
|---|---:|---|
| Overview | 19 | Slicers, six KPI cards, two lines, one column chart, two bar charts and navigation/header. |
| Drivers | 16 | Slicers, six rate comparisons, one stacked comparison, summary table and navigation/header. |
| Patient Details | 13 | Slicers, four KPI cards, detail table and navigation/header. |

The complete field-binding inventory is in [visual-inventory.csv](visual-inventory.csv). It contains field and measure names, not patient data.
