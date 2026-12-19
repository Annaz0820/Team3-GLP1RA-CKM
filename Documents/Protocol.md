# GLP-1 Receptor Agonists and Cardiovascular-Kidney-Metabolic Health

**Team 3  |  Research protocol  |  Working draft 0.1  |  December 16, 2026**

## Table of contents

[Abstract](#abstract) · [List of abbreviations](#list-of-abbreviations) · [Responsible parties](#responsible-parties) · [Amendments and updates](#amendments-and-updates) · [Milestones](#milestones) · [Rationale and background](#rationale-and-background) · [Study objectives](#study-objectives) · [Research methods](#research-methods) · [Data analysis plan](#data-analysis-plan) · [Study diagnostics](#study-diagnostics) · [Strengths and limitations](#strengths-and-limitations) · [Protection of human subjects](#protection-of-human-subjects) · [Management and reporting of adverse events and adverse reactions](#management-and-reporting-of-adverse-events-and-adverse-reactions) · [Dissemination and communication](#dissemination-and-communication) · [Appendix](#appendix) · [References](#references)

# Abstract

We will study glucagon-like peptide-1 receptor agonist (GLP-1 RA) use among adults with cardiovascular-kidney-metabolic (CKM) syndrome. We will describe treatment sequences, compare cardiovascular outcomes after initiation of a GLP-1 RA or a dipeptidyl peptidase-4 inhibitor (DPP-4i), and predict individual 90-day risk of acute kidney injury (AKI). The first two analyses focus on type 2 diabetes (T2D). Broader CKM staging and AKI prediction will include eligible adults without T2D. Before analysis, we will assess how missing kidney measurements, cardiac imaging and mortality data affect classification and outcome ascertainment.

# List of abbreviations

| Term | Meaning |
|---|---|
| CAC | Coronary artery calcium |
| CKD | Chronic kidney disease |
| CVD | Cardiovascular disease |
| eGFR | Estimated glomerular filtration rate |
| MACE | Major adverse cardiovascular events |
| MI | Myocardial infarction |
| OMOP CDM | Observational Medical Outcomes Partnership Common Data Model |

# Responsible parties

**Team 3**  
 Shimei (Anna) Zhang, Xinlin Ye and Yufan Ren. Funding and disclosures await confirmation.

# Amendments and updates

Version 0.1, December 16, 2026. This working draft incorporates the team's CKM staging discussion. The time windows and analysis choices below are proposals for feasibility review.

# Milestones

| Milestone | Status |
|---|---|
| Research questions and initial concept sets | Drafted |
| ATLAS entry rules and CKM phenotypes | Drafted |
| Cohort checks and analyses | Drafted |

# Rationale and background

CKM stage captures differences in metabolic, kidney and cardiovascular health that may influence both drug selection and outcomes [1]. LEGEND-T2DM compared second-line therapies in metformin users with established CVD [2]. We will examine a broader range of CKM stages and assess whether patients starting either drug class have comparable baseline risk.

# Study objectives

- **Q1 · Utilization.** Which GLP-1 RAs do adults with T2D use, and how do other glucose-lowering therapies precede or follow them?
- **Q2 · Comparative effectiveness.** Among adults with T2D and CKM syndrome, is GLP-1 RA initiation associated with lower one-year MACE risk than DPP-4i initiation?
- **Q3 · Safety prediction.** Among adults with CKM syndrome starting a GLP-1 RA, what is each patient’s 90-day risk of AKI?

**Primary hypothesis.** Q2 cardiovascular risk will be lower among GLP-1 RA initiators. The secondary hypothesis is that this association varies by baseline CKM stage. Stage-specific comparisons are exploratory. Q1 describes use and Q3 estimates risk.

# Research methods

## Data source and population

We plan to use electronic health records mapped to the OMOP CDM. We will confirm the database, study years, medication record types, encounter linkage and mortality coverage before locking definitions. We propose including adults aged 18 or older with 365 days of continuous prior observation. For Q1 and Q2, require a T2D diagnosis before index.

## CKM staging

We will develop adult phenotypes independently of diabetes status. We will assign the highest supported stage and flag incomplete assessments. Missing tests will not count as normal findings [1,3].

| Stage | Proposed classification |
|---|---|
| 0 | Adequate assessment shows no CKM risk factors or CVD. |
| 1 | Excess or dysfunctional adiposity without additional metabolic risk factors, CKD or higher-stage disease. |
| 2 | Metabolic risk factors, such as T2D or hypertension, or moderate-to-high-risk CKD. |
| 3 | Subclinical CVD with CKM risk factors, or a risk equivalent such as very-high-risk CKD or 10-year PREVENT-CVD risk of at least 20% when calculable. |
| 4 | Coronary heart disease, heart failure, stroke, peripheral arterial disease or atrial fibrillation, plus excess or dysfunctional adiposity, another metabolic risk factor or CKD. |

**Preliminary Stage 2 (ATLAS 1552).** ATLAS selects the earliest T2D diagnosis recorded at age 18 or older after at least 365 days of continuous observation. The screen excludes recorded clinical CVD through that date. During days −365 through 0, any of the following findings also excludes a person from the screen.

- B-type natriuretic peptide (BNP) ≥35 pg/mL or NT-proBNP ≥125 pg/mL.
- High-sensitivity troponin T ≥14 ng/L in women or ≥22 ng/L in men, or high-sensitivity troponin I ≥10 ng/L in women or ≥12 ng/L in men.
- eGFR <30 mL/min/1.73 m².
- eGFR <60 mL/min/1.73 m² and a same-day urine albumin-to-creatinine ratio (UACR) ≥300 mg/g.
- eGFR <45 mL/min/1.73 m² and a same-day UACR ≥30 mg/g.

For the shared adult phenotype, we will evaluate T2D, hypertension, hypertriglyceridemia, metabolic syndrome or moderate-to-high-risk CKD at a common staging date [1,3]. For Q1, we will reassess stage using the year before the first eligible GLP-1 RA record, ending on day −1. An earlier stage assignment may have changed by the time of treatment.

**Preliminary Stage 4.** Stage 4b requires kidney failure, indicated by eGFR below 15 mL/min/1.73 m² with supporting chronicity evidence or chronic kidney replacement therapy. We will review prior measurements and kidney failure diagnoses to distinguish acute changes [3]. Stage 4a requires adequate evidence against kidney failure. Insufficient or conflicting evidence leaves the subtype undetermined.

For a separate imaging assessment, we will count adults with echocardiography, CAC scores and both. We will anchor measurements to the first of either test, from one year before through one month after. Drug analyses require no imaging and use only pre-index information for staging.

## Study design, exposures and time windows

Q1 describes treatment pathways, Q2 compares new users of active treatments, and Q3 predicts individual risk. Day 0 is the index date. Baseline spans days −365 to −1. Each participant contributes one index date per question.

| Question | Index and eligibility | Observation window |
|---|---|---|
| Q1 | First eligible GLP-1 RA record in adults with T2D and CKM stages 2–4. Report stages 2–3 separately pending scope review. | Examine other therapies from day −365 through day 365. |
| Q2 | First eligible start of either class after 365 days free of both. Require documented T2D, which itself meets a stage 2 metabolic criterion. Exclude same-day dual starts and index-day MI or stroke. | Days 1–365, retaining the initial group after switching or discontinuation. |
| Q3 | First eligible GLP-1 RA start after 90 days without this class in adults with CKM stages 1–4. Exclude active AKI at initiation. | Days 1–90. |

Observation ends at loss of recorded follow-up or database cutoff. For Q2 and Q3, follow-up also ends at the first qualifying event or death. We will assess death as a competing event when it falls outside the endpoint and is reliably captured.

## Outcomes and covariates

**Q2.** The intended composite includes nonfatal MI, nonfatal stroke and cardiovascular death. If cause of death is unreliable, we will report acute MI or stroke as a two-component outcome and label the question accordingly. We will require an inpatient or emergency encounter and exclude historical diagnoses and sequelae [4].

**Q3.** We will identify the first recorded AKI diagnosis during follow-up and compare it with creatinine-based ascertainment if serial measurements permit.

Baseline variables include age, sex, calendar year, CKM stage, prior CVD and AKI, kidney function, body mass index, glycated hemoglobin, medications and healthcare use. We will summarize missingness by group and use only information available before initiation.

# Data analysis plan

**Q1.** Tabulate GLP-1 RA ingredients and common treatment sequences by stage. Separate metformin, SGLT2 inhibitors, DPP-4 inhibitors, sulfonylureas and insulin. Treat same-day starts as concurrent and report denominators with available follow-up.

**Q2.** Match initiators on propensity scores estimated from baseline variables. Report matched counts and cause-specific Cox hazard ratios with 95% confidence intervals accounting for matched pairs. Where death capture permits, estimate one-year cumulative incidence and absolute risk differences accounting for competing deaths. Repeat the analysis using inpatient events only.

**Q3.** Fit a penalized logistic model using pre-index predictors and evaluate it in a held-out patient sample [5]. Report the area under the receiver operating characteristic curve and a calibration plot. Patients lost before day 90 without known outcomes will not be coded as event-free. For absolute risk, classify known deaths before AKI as no AKI by day 90. If death or follow-up data are inadequate, defer model fitting.

**Evidence evaluation.** Interpret estimates alongside precision, balance and sensitivity analyses. Report each database separately. No pooling is planned.

# Study diagnostics

Check cohort attrition, event counts, follow-up, laboratory coverage and plausible units. Use observed counts to assess precision, power and prediction feasibility. Compare propensity score overlap and target absolute standardized differences below 0.10 after matching. Withhold poorly supported subgroup estimates. Examine negative controls for residual bias.

**Stage 2 checks.** We will report unique people at entry and after each exclusion. For each measurement we will check the recorded units, the proportion with a usable result and the proportion with no result. We will quantify how often eGFR and UACR occur on the same day. We will compare assignments across stages on the same date and review any overlap. We will report incomplete assessments separately.

# Strengths and limitations

A common data model supports reproducible definitions. Comparing new users aligns follow-up. Treatment selection, incomplete imaging, unrecorded outside care and uncertain medication adherence may still bias results.

**Stage 2 limitations.** The preliminary screen requires a recorded T2D diagnosis. People with missing tests can pass the exclusions, while people with isolated acute abnormalities can be excluded. The screen omits coronary calcium, echocardiographic findings and PREVENT-CVD risk. Its count cannot establish Stage 2 prevalence in all adults.

# Protection of human subjects

Confirm institutional review and data-use requirements before accessing patient records. Keep patient-level information in the approved environment.

# Management and reporting of adverse events and adverse reactions

The study assigns no treatment. We will follow applicable institutional reporting procedures for safety findings.

# Dissemination and communication

Share the protocol, reviewed definitions and permitted aggregate findings through the study repository and course presentation.

# Appendix

## Preliminary ATLAS definitions

| Question | ATLAS cohorts and remaining work |
| --- | --- |
| Q1 — Treatment utilization | #1509 other glucose-lowering therapies and #1512 GLP-1 RA exposure. |
| Q2 — Comparative effectiveness | #1511 GLP-1 RA new users, #1513 DPP-4i new users, and #1514 MACE. |
| Q3 — Treatment safety | #1550 GLP-1 RA new users (draft target cohort) and #1515 AKI outcome. Confirm that #1550 implements the protocol's 365-day GLP-1 RA washout, CKM stages 1–4 eligibility, and exclusion of active AKI at initiation. Confirm that T2D is not required. |

See [Cohort Definitions](../CohortDefinitions/) for cohort exports and
[Phenotype Definitions](../PhenotypeDefinitions/) for the CKM Stage 3 measurement concept sets.

## Preliminary ATLAS definitions

| Question | Existing ATLAS IDs and remaining work |
|---|---|
| Q1 | 1509 other therapies and 1512 GLP-1 RA exposure. Separate drug classes for sequencing. |
| Q2 | 1511 GLP-1 RA and 1513 DPP-4i initiators, with 1514 cardiovascular events. Complete washout and acute encounter rules. |
| Q3 | 1515 AKI. Adapt 1511 to remove the T2D requirement for Q3 only. |

The six exports contain concept sets. Entry criteria and inclusion rules remain under development.

## Negative controls

Candidate Q2 outcomes include deviated nasal septum and epidermoid cyst [4]. Review biological plausibility, detection bias and frequency before use. Neither has been validated locally.

# References

1. Ndumele CE, et al. [Cardiovascular-kidney-metabolic health](https://doi.org/10.1161/CIR.0000000000001184). *Circulation*. 2023.
2. Khera R, et al. [Comparative effectiveness of second-line antihyperglycemic agents for cardiovascular outcomes](https://doi.org/10.1016/j.jacc.2024.05.069). *J Am Coll Cardiol*. 2024.
3. KDIGO CKD Work Group. [Clinical practice guideline for the evaluation and management of chronic kidney disease](https://doi.org/10.1016/j.kint.2023.10.018). *Kidney Int*. 2024.
4. OHDSI. [LEGEND-T2DM study protocol](https://ohdsi-studies.github.io/LegendT2dm/Protocol.html). Appendices B and C.
5. Reps JM, et al. [Design and implementation of a standardized framework to generate and evaluate patient-level prediction models using observational healthcare data](https://doi.org/10.1093/jamia/ocy032). *J Am Med Inform Assoc*. 2018.
