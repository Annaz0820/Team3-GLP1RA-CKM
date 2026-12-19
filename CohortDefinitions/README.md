# Team 3 Cohort Definitions

[Study overview](../README.md) · [Protocol](../Documents/Protocol.md) · [CKM concept sets](../PhenotypeDefinitions/README.md)

## CKM staging

Stage 2 uses a type 2 diabetes diagnosis as the entry event. Stages 4a and 4b use visits. All three require age 18 or older and at least 365 days of prior observation. The [analysis plan](../Documents/Protocol.md#ckm-staging) calls for staging at treatment initiation. Check each person's evidence at that common date before assigning a stage. A person may meet different stage definitions at different visits.

| Stage | ATLAS export | Entry and classification |
|---|---|---|
| 2 | [1552](CKM_Stage_2_1552.json) | Preliminary screen in adults with documented type 2 diabetes. Excludes evidence of higher-stage disease. Coverage of adults without type 2 diabetes remains under review. |
| 3 | Pending | [Measurement concept sets](../PhenotypeDefinitions/README.md) are available. A standalone stage 3 cohort is pending. |
| 4a | [1554](CKM_Stage_4a_1554.json) | Adult visit with clinical cardiovascular disease (CVD) history, CKM risk factors, no qualifying evidence of chronic kidney failure and at least one eGFR ≥15 mL/min/1.73 m² with no value below 15 in the 90 days before or on the visit date. |
| 4b | [1553](CKM_Stage_4b_1553.json) | Adult visit with clinical CVD history and evidence of chronic kidney failure. |

Stages 4a and 4b have been generated in ATLAS. Formal evaluation is pending. Review the embedded CVD codes, repeated kidney measurements, dialysis timing and missing data before interpreting counts.

## Treatment and outcome cohorts

Each row shows the intended use and the rules saved in the export. A concept-set draft contains codes but lacks an entry event.

| Study question | ATLAS ID | Cohort role and file | Current implementation |
|---|---|---|---|
| Q1 · Utilization | 1512 | [GLP-1 RA exposure](1512.json) | Concept-set draft |
| Q1 · Utilization | 1509 | [Other glucose-lowering therapies](1509.json) | Concept-set draft |
| Q2 · Comparative effectiveness | 1511 | [GLP-1 RA new users](1511.json) | Concept-set draft |
| Q2 · Comparative effectiveness | 1513 | [DPP-4 inhibitor new users](1513.json) | Concept-set draft |
| Q2 · Comparative effectiveness | 1514 | [MACE outcome draft](1514.json) | MI or stroke diagnoses in inpatient, emergency or combined emergency and inpatient visits. Cardiovascular death is not captured. |
| Q3 · Treatment safety | 1550 | [GLP-1 RA new users](Q3_GLP1RA_New_Users_1550_draft.json) | Adult drug entry and 90-day washout |
| Q3 · Treatment safety | Pending confirmation | [GLP-1 RA new users with CKM eligibility](Q3_GLP1RA_New_Users_CKM_eligibility_draft.json) | Adult drug entry, 90-day washout and a draft CKM measurement rule |
| Q3 · Treatment safety | 1515 | [Acute kidney injury](1515.json) | Concept-set draft |

## Checks before analysis

- **Q1.** Separate medication classes for sequencing and identify same-day starts.
- **Q2.** Confirm the washout for both drug classes and exclude concurrent initiation. The 1514 draft uses visit IDs 9201, 9203 and 262, with exit one day after the event starts. Review historical diagnoses, sequelae and event timing relative to treatment. Verify cause-of-death coverage before reporting a three-component MACE outcome.
- **Q3.** The outcome window is days 1–90 after GLP-1 RA initiation. Both target drafts require 90 days of prior observation and a 90-day drug washout. The protocol proposes 365 days of baseline observation. Confirm washout separately, reconcile CKM eligibility and check active AKI at initiation before selecting a final draft.
