# Phenotype Definitions

This folder contains the 23 ATLAS concept sets used in our [11 cohort definitions](../CohortDefinitions/). The number at the end of each filename is the ATLAS concept set ID. The cohort files define thresholds, units, time windows and exclusions.

## 1. Cardiovascular-Kidney-Metabolic (CKM) Staging and Kidney Failure

| Set ID | Concept Set | OMOP Domain | Cohort IDs |
|---|---|---|---|
| 975 | [Type 2 diabetes](CKM_Type_2_Diabetes_ConceptSet_975.json) | Condition | 1511, 1512, 1513, 1550, 1551, 1552 |
| 1018 | [Clinical cardiovascular disease (CVD)](CKM_Stage_4_Clinical_CVD_ConceptSet_1018.json) | Condition | 1551, 1552, 1553, 1554 |
| 1031 | [Stage 4a risk factor diagnoses](CKM_Stage_4a_Risk_Factors_ConceptSet_1031.json) | Condition | 1554 |
| 1032 | [Body mass index (BMI)](CKM_BMI_ConceptSet_1032.json) | Measurement | 1554 |
| 1036 | [Overweight](CKM_Overweight_ConceptSet_1036.json) | Observation | 1554 |
| 1024 | [Kidney failure and end-stage kidney disease](CKM_Kidney_Failure_and_ESKD_ConceptSet_1024.json) | Condition | 1553, 1554 |
| 1025 | [Dialysis dependence](CKM_Dialysis_Dependence_ConceptSet_1025.json) | Observation | 1553, 1554 |
| 1026 | [Dialysis procedures](CKM_Dialysis_Procedures_ConceptSet_1026.json) | Procedure | 1553, 1554 |

Stages 2 and 3 (1552 and 1551) exclude recorded clinical CVD. Stages 4a and 4b (1554 and 1553) require it.

Stage 4a uses three sources of risk factor evidence. Set 1031 covers type 2 diabetes, essential hypertension, hypertriglyceridemia, metabolic syndrome, chronic kidney disease, obesity and prediabetes. Sets 1032 and 1036 capture BMI measurements and overweight observations separately.

## 2. Cardiac and Kidney Measurements

| Set ID | Concept Set | OMOP Concept ID | LOINC | Cohort IDs |
|---|---|---|---|---|
| 1016 | [BNP](CKM_BNP_ConceptSet_1016.json) | 3011960 | 30934-4 | 1550, 1551, 1552 |
| 1019 | [NT-proBNP](CKM_NT_proBNP_ConceptSet_1019.json) | 3029187 | 33762-6 | 1550, 1551, 1552 |
| 1020 | [High-sensitivity cardiac troponin T](CKM_hs_cTnT_ConceptSet_1020.json) | 40769783 | 67151-1 | 1550, 1551, 1552 |
| 1021 | [High-sensitivity cardiac troponin I](CKM_hs_cTnI_ConceptSet_1021.json) | 36306105 | 89579-7 | 1550, 1551, 1552 |
| 1023 | [Urine albumin-to-creatinine ratio (UACR)](CKM_UACR_ConceptSet_1023.json) | 3034485 | 9318-7 | 1550, 1551, 1552 |
| 1027 | [Estimated glomerular filtration rate (eGFR)](CKM_eGFR_ConceptSet_1027.json) | 1619025 / 40764999 / 46236952 | 98979-8 / 62238-1 / 77147-7 | 1550, 1551, 1552, 1553, 1554 |

Set 1027 covers CKD-EPI 2021, CKD-EPI and MDRD in the order shown.

The Stage 2 screen can include patients with missing test results. The absence of recorded abnormalities does not establish normal values.

## 3. Medication Exposures

| Set ID | Concept Set | Coverage | Cohort IDs |
|---|---|---|---|
| 977 | [GLP-1 receptor agonists](GLP1RA_ConceptSet_977.json) | Semaglutide, liraglutide and dulaglutide | 1511, 1512, 1513, 1550 |
| 978 | [DPP-4 inhibitors](DPP4_Inhibitors_ConceptSet_978.json) | Sitagliptin, saxagliptin, linagliptin and alogliptin | 1509, 1511, 1513 |
| 979 | [Metformin](Metformin_ConceptSet_979.json) | Metformin | 1509 |
| 980 | [SGLT2 inhibitors](SGLT2_Inhibitors_ConceptSet_980.json) | Canagliflozin, dapagliflozin, empagliflozin and ertugliflozin | 1509 |
| 981 | [Sulfonylureas](Sulfonylureas_ConceptSet_981.json) | Chlorpropamide, glimepiride, glipizide, gliquidone, glyburide, tolazamide and tolbutamide | 1509 |
| 982 | [Insulins and analogues](Insulins_ConceptSet_982.json) | ATC A10A and descendants | 1509 |
| 1033 | [GLP-1 RA or DPP-4 inhibitor](GLP1RA_or_DPP4_Inhibitors_ConceptSet_1033.json) | Combined sets 977 and 978 for Q2 entry and washout | 1511, 1513 |

Q1 uses cohort 1512 for GLP-1 RA exposure and cohort 1509 for the other five drug classes.

Q2 cohorts 1511 and 1513 select the first eligible start of either study class after a 365-day washout and exclude same-day dual initiation.

## 4. Clinical Outcomes

| Set ID | Concept Set | Use | Cohort IDs |
|---|---|---|---|
| 1034 | [Acute myocardial infarction or stroke](Acute_MI_or_Stroke_ConceptSet_1034.json) | Q2 index-day exclusion and outcome | 1511, 1513, 1514 |
| 1035 | [Acute kidney injury (AKI)](AKI_ConceptSet_1035.json) | Q3 active AKI exclusion and diagnosis-based outcome | 1550, 1556 |

Q2 cohort 1514 captures acute myocardial infarction or stroke in emergency and inpatient encounters. Cardiovascular death is outside this composite.

Q3 uses AKI diagnosis dates from cohort 1556 to identify events on days 1–90 after GLP-1 RA initiation in cohort 1550.
