# Cohort Definitions

This folder contains 11 ATLAS cohort definitions developed for cardiovascular-kidney-metabolic (CKM) staging and three research questions examining GLP-1 receptor agonist (GLP-1 RA) utilization, comparative effectiveness and treatment safety.

Each JSON file contains the cohort entry events, embedded concept sets, inclusion criteria and cohort exit rules. The number at the end of each filename corresponds to its ATLAS cohort ID.

The underlying clinical concepts are documented in [Phenotype Definitions](../PhenotypeDefinitions/README.md). Detailed temporal definitions, including baseline observation periods, treatment washout periods, follow-up windows and censoring rules, are described in the [Study Protocol](../Documents/Protocol.md).

## 1. CKM Staging

The four CKM staging cohorts represent the current definitions of Stages 2, 3, 4a and 4b in adults aged 18 years or older.

| ATLAS ID | Cohort | Index Event | Eligibility Criteria |
|---|---|---|---|
| 1552 | [CKM Stage 2](./CKM%20Stage%202%201552.json) | T2D diagnosis | Type 2 diabetes (T2D) without recorded clinical cardiovascular disease (CVD) or qualifying Stage 3 measurement findings |
| 1551 | [CKM Stage 3](./CKM%20Stage%203%201551.json) | T2D diagnosis | T2D with at least one qualifying cardiac biomarker or very-high-risk kidney disease indicator, without recorded clinical CVD |
| 1554 | [CKM Stage 4a](./CKM%20Stage%204a%201554.json) | Qualifying visit | Clinical CVD and CKM risk factors, with documented kidney function and no qualifying evidence of chronic kidney failure |
| 1553 | [CKM Stage 4b](./CKM%20Stage%204b%201553.json) | Qualifying visit | Clinical CVD and qualifying evidence of chronic kidney failure |

### Implementation Notes

- Stages 2 and 3 currently require T2D, while Stages 4a and 4b use broader eligibility criteria.
- Stage 3 incorporates cardiac biomarkers and kidney measurements. Coronary artery calcium scores, echocardiographic findings and PREVENT-CVD risk calculations remain outside the current implementation.
- Stages 4a and 4b incorporate kidney failure diagnoses, dialysis records and estimated glomerular filtration rate (eGFR) measurements to distinguish kidney failure status.
- Missing laboratory measurements may affect stage classification and will be evaluated during study diagnostics.

Because the staging cohorts use different index events, CKM stage assignment will be reassessed at a common treatment index date for the research analyses.

## 2. Q1 — Treatment Utilization

**Research question:** Which GLP-1 RAs are used among adults with T2D and CKM syndrome, and how are other glucose-lowering medications used before and after GLP-1 RA exposure?

| ATLAS ID | Cohort | Role | Definition |
|---|---|---|---|
| 1512 | [GLP-1 RA Exposure in Adults with T2D](./GLP-1%20RA%20Exposure%20in%20Adults%20with%20T2D%201512.json) | Target population | Adults with a documented T2D diagnosis before their first eligible GLP-1 RA exposure |
| 1509 | [Other Glucose-Lowering Medication Exposure](./%20Other%20glucose-lowering%20medication%20exposure%201509.json) | Medication events | Exposure to metformin, SGLT2 inhibitors, sulfonylureas, insulins or DPP-4 inhibitors |

These cohorts support the characterization of medication utilization and treatment sequences across CKM stages. Cohort 1509 currently combines five medication classes. Class-specific exposure information will be required to distinguish individual treatment pathways.

## 3. Q2 — Comparative Effectiveness

**Research question:** Among adults with T2D and CKM syndrome, is GLP-1 RA initiation associated with a lower risk of myocardial infarction or stroke compared with DPP-4 inhibitor initiation?

| ATLAS ID | Cohort | Role | Definition |
|---|---|---|---|
| 1511 | [GLP-1 RA New Users](./GLP-1%20RA%20new%20users%20with%20T2D%201511.json) | Target | Adults with prior T2D initiating a GLP-1 RA |
| 1513 | [DPP-4 Inhibitor New Users](./%20DPP-4%20inhibitor%20new%20users%20with%20T2D%201513.json) | Active comparator | Adults with prior T2D initiating a DPP-4 inhibitor |
| 1514 | [Acute Myocardial Infarction or Stroke](./MI%20or%20Stroke%201514.json) | Outcome | Acute myocardial infarction or stroke recorded during an emergency or inpatient encounter |

The current cardiovascular outcome is a two-component composite of acute myocardial infarction and stroke. Cardiovascular death is not included because its ascertainment feasibility remains under evaluation.

## 4. Q3 — Treatment Safety and Risk Prediction

**Research question:** Among adults with CKM indicators initiating a GLP-1 RA, what is the individual risk of developing acute kidney injury (AKI)?

| ATLAS ID | Cohort | Role | Definition |
|---|---|---|---|
| 1550 | [GLP-1 RA New Users with CKM Indicators](./%20GLP-1%20RA%20New%20Users%20with%20CKM%20Indicators%201550.json) | Target population | Adults initiating a GLP-1 RA with qualifying CKM indicators and without active AKI at initiation |
| 1556 | [Acute Kidney Injury](./AKI%201556.json) | Outcome | Diagnosis-based identification of AKI using the corresponding condition concept and its descendants |

CKM eligibility is established through a prior T2D diagnosis or qualifying cardiac biomarker or kidney measurement criteria. Individuals without T2D may qualify through laboratory evidence.

The current AKI outcome uses diagnosis records. The feasibility of incorporating serum creatinine-based AKI criteria will be evaluated during phenotype refinement.

## 5. Implementation Status

All 11 cohort definitions have been exported from ATLAS. Further evaluation will address cohort counts, measurement completeness, CKM stage classification, treatment group overlap and outcome ascertainment.

For detailed study design, analytical methods and diagnostic procedures, refer to the [Study Protocol](../Documents/Protocol.md).
