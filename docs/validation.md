# Metric validation and interpretation

## Scope

The numbers below are transcribed from the supplied dashboard screenshots. The Overview and Drivers screenshots show the Year slicer set to 2025, consistent with the stored PBIX report layout. Patient Details shows the year-month slicer set to All. The underlying compressed model was not executed, so the values were not independently recomputed from admission data.

## Admission and readmission reconciliation

| Check | 2025 (Overview / Drivers) | All period (Patient Details) |
|---|---:|---:|
| Total admissions displayed | 5,781 | 16,603 |
| Eligible admissions displayed | 4,960 | 14,954 |
| Difference (total minus eligible) | 821 | 1,649 |
| 30-day readmissions displayed | 1,351 | 3,918 |
| Recalculated rate from displayed counts | 27.24% | 26.20% |
| Displayed rate | 27.2% | 26.2% |

The recalculated rates reconcile to their one-decimal display formatting. The difference is an arithmetic comparison of the cards; it does not independently establish every exclusion rule. The yearly and all-period values must not be mixed.

## Department breakdown: 2025

| Department | Eligible | 30-day readmissions | Rate (displayed) | Share (displayed) |
|---|---:|---:|---:|---:|
| Cardiology | 909 | 279 | 30.7% | 20.7% |
| General Medicine | 760 | 170 | 22.4% | 12.6% |
| General Surgery | 747 | 161 | 21.6% | 11.9% |
| Geriatrics | 862 | 265 | 30.7% | 19.6% |
| Orthopaedics | 771 | 191 | 24.8% | 14.1% |
| Respiratory Medicine | 911 | 285 | 31.3% | 21.1% |
| **Total** | **4,960** | **1,351** | **27.2%** | **100.0%** |

Check: eligible admissions and readmissions sum exactly to the reported totals. The total readmission rate is the ratio of the totals, not an arithmetic average of department rates. The readmission share is distinct from the department rate: for Respiratory Medicine, 285 / 1,351 is 21.1%, while 285 / 911 is 31.3%.

## Timing example

The Overview displays 37.97% in the within-seven-days category, 25.91% in the 8–14-day category and 36.12% in the 15–30-day category (100% combined). Confirm the precise boundary and the population used by the DAX measure before publishing methodological claims.

## Important follow-up: unplanned readmissions

There is a useful reconciliation question in the supplied screenshots. The Overview's admission-category chart displays 984 unplanned, 356 planned and 11 unclassified readmissions (1,351 total). Its unplanned-readmission-rate card displays 20.6%. If the 984 count were the numerator and 4,960 were the denominator, the rate would instead be 19.8%.

In contrast, the visible unplanned bars on the Drivers page total 1,022 (199 + 223 + 220 + 122 + 113 + 145), which gives 20.6% when divided by 4,960.

The PBIX metadata confirms distinct visual bindings: the Overview chart groups Total 30-Day Readmissions by Dim Admission Type[AdmissionCategory]; the Drivers stacked chart uses separately named planned/unplanned/unclassified measures. These may be grouping different admission events or using different filtering logic. That is a hypothesis, not a confirmed cause. Reconcile the classification definitions, filter contexts and denominator before calling the 20.6% value a validated unplanned rate or interpreting the category chart as the same population.

## Operational interpretation

- Counts quantify workload; rates quantify readmissions relative to eligible volume; shares quantify contribution to the total readmission count.
- A high readmission rate and a high readmission count can identify priorities for investigation, but do not demonstrate poor care or avoidability.
- Use trend labels and date slicers carefully: the report labels admissions by arrival date and readmission rate by discharge date, but its actual relationship activation has not been verified.
- Compare cohort sample sizes, follow-up completeness and case mix before drawing conclusions.
- This portfolio is not a clinical decision tool. No external clinical benchmark or risk adjustment has been established.
