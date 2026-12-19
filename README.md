# GLP-1 Receptor Agonists and Cardiovascular-Kidney-Metabolic Health

<img src="https://img.shields.io/badge/Study%20Status-Started-blue.svg" alt="Study Status: Started">

**Team 3 · Working Protocol Draft · December 2026**

[Study Protocol](Documents/Protocol.md) · [Phenotype Definitions](PhenotypeDefinitions/README.md) · [Cohort Definitions](CohortDefinitions/README.md)

## 1. Study Overview

This study investigates the utilization, comparative effectiveness and safety of glucagon-like peptide-1 receptor agonists (GLP-1 RAs) among adults with cardiovascular-kidney-metabolic (CKM) syndrome.

Using electronic health records mapped to the Observational Medical Outcomes Partnership (OMOP) Common Data Model (CDM), we aim to characterize treatment patterns across CKM stages, compare cardiovascular outcomes between glucose-lowering therapies and predict individual risk of acute kidney injury (AKI) following GLP-1 RA initiation.

The project integrates CKM phenotype development with three observational health research applications using the OHDSI framework.

## 2. Study Information

| Item | Description |
|---|---|
| Study Team | Shimei (Anna) Zhang, Xinlin Ye and Yufan Ren |
| Study Type | Retrospective observational cohort study |
| Study Category | Clinical Application |
| Data Source | Electronic health records mapped to the OMOP CDM |
| Preliminary Feasibility Assessment | Johns Hopkins Medicine (JHM) OMOP data source |
| Analytics Use Cases | Characterization, Population-Level Estimation and Patient-Level Prediction |
| Phenotype and Cohort Development | OHDSI ATLAS |
| Statistical Analysis and Predictive Modeling | R |
| Study Status | Protocol development and preliminary cohort implementation |

## 3. Research Questions and Planned Analyses

The study addresses three complementary research questions. Q1 and Q2 focus on adults with type 2 diabetes (T2D), while Q3 also includes eligible adults without T2D.

| Research Question | Objective | Analytical Approach |
|---|---|---|
| **Q1 — Treatment Utilization** | Which GLP-1 RAs are used among adults with T2D and CKM syndrome, and how are other glucose-lowering medications used before and after GLP-1 RA exposure? | Characterization using descriptive statistics and treatment pathway analysis |
| **Q2 — Comparative Effectiveness** | Among adults with T2D and CKM syndrome, how does the one-year risk of myocardial infarction or stroke compare between GLP-1 RA and dipeptidyl peptidase-4 inhibitor (DPP-4i) initiators? | Population-level estimation using an active-comparator new-user design, propensity score matching and Cox regression |
| **Q3 — Treatment Safety and Risk Prediction** | Among adults with CKM indicators initiating a GLP-1 RA, what is the individual risk of developing AKI within 90 days? | Patient-level prediction using penalized logistic regression and assessment of model discrimination and calibration |

OHDSI ATLAS is used for phenotype development, cohort construction and preliminary feasibility assessment. Comparative effectiveness analyses and patient-level predictive modeling will be conducted directly in R using data derived from the OMOP CDM.

## 4. CKM Phenotype and Cohort Development

The project uses the CKM staging framework to characterize cardiovascular, kidney and metabolic health. Four preliminary staging cohorts have been implemented in ATLAS.

| CKM Stage | Current Operational Definition |
|---|---|
| Stage 2 | T2D without recorded clinical cardiovascular disease (CVD) or qualifying Stage 3 measurement findings |
| Stage 3 | T2D with qualifying cardiac biomarker or very-high-risk kidney disease indicators, without recorded clinical CVD |
| Stage 4a | Clinical CVD and CKM risk factors without qualifying evidence of chronic kidney failure |
| Stage 4b | Clinical CVD with qualifying evidence of chronic kidney failure |

The current Stage 2 and Stage 3 definitions require T2D. Broader CKM phenotype development, including Stages 0 and 1 and classification independent of diabetes status, remains under evaluation.

The repository contains **23 concept sets** and **11 cohort definitions** exported from ATLAS.

| Component | Number of Definitions |
|---|---:|
| CKM staging cohorts | 4 |
| Q1 treatment utilization cohorts | 2 |
| Q2 comparative effectiveness cohorts | 3 |
| Q3 treatment safety cohorts | 2 |
| **Total cohort definitions** | **11** |

Detailed clinical concepts and cohort eligibility criteria are available in the [Phenotype Definitions](PhenotypeDefinitions/README.md) and [Cohort Definitions](CohortDefinitions/README.md) folders.

## 5. Repository Structure

| Folder or File | Description |
|---|---|
| [Documents](Documents/) | Study protocol and supporting documentation |
| [Protocol.md](Documents/Protocol.md) | Working study protocol in Markdown format |
| [Protocol.Rmd](Documents/Protocol.Rmd) | R Markdown version of the study protocol |
| [PhenotypeDefinitions](PhenotypeDefinitions/) | ATLAS concept set JSON files covering CKM indicators, laboratory measurements, medications and clinical outcomes |
| [CohortDefinitions](CohortDefinitions/) | ATLAS cohort JSON files for CKM staging and the three research questions |

## 6. Project Status and Next Steps

The research questions, preliminary phenotype definitions and ATLAS cohort definitions have been developed. The study protocol and analytical plans are under refinement.

| Study Component | Status |
|---|---|
| Research question development | Completed |
| Initial concept set development | Completed |
| Preliminary ATLAS cohort implementation | Completed |
| Study protocol | Working draft |
| Data feasibility assessment | In progress |
| Formal phenotype evaluation | Planned |
| Cohort diagnostics | Planned |
| Statistical analyses and model evaluation | Planned |

### Next Steps

- **CKM stage classification:** Check whether patients meet multiple CKM stage definitions at the same index date and determine how missing laboratory measurements affect stage assignment.

- **Cohort eligibility and sample size:** Report the number of patients remaining after each inclusion and exclusion criterion. Assess whether each study population contains enough eligible patients and outcome events to support the planned analyses.

- **Q1 — Treatment utilization:** Distinguish individual glucose-lowering medication classes and examine which therapies patients receive before and after GLP-1 RA exposure across CKM stages.

- **Q2 — Comparative effectiveness:** Compare baseline characteristics of GLP-1 RA and DPP-4 inhibitor initiators, assess covariate balance after propensity score matching and estimate differences in cardiovascular outcomes using R.

- **Q3 — Treatment safety:** Determine how many patients develop AKI within 90 days of GLP-1 RA initiation, evaluate the completeness of follow-up data and develop and validate an individual AKI risk prediction model using R.

## 7. Data Privacy and Governance

Patient-level data will remain within the approved study environment. This repository contains study documentation and cohort and concept set definitions.

Any future dissemination of aggregate findings will follow applicable institutional policies and data-use agreements.
