# GLP-1 Receptor Agonists and Cardiovascular-Kidney-Metabolic Health

**Team 3 · Research protocol · Working draft 0.2 · December 18, 2026**

## Table of contents

1. [Abstract](#abstract)
2. [Responsible parties](#responsible-parties)
3. [List of abbreviations](#list-of-abbreviations)
4. [Amendments and updates](#amendments-and-updates)
5. [Milestones](#milestones)
6. [Rationale and background](#rationale-and-background)
7. [Study objectives](#study-objectives)
8. [Research methods](#research-methods)
9. [Data analysis plan](#data-analysis-plan)
10. [Study diagnostics](#study-diagnostics)
11. [Strengths and limitations](#strengths-and-limitations)
12. [Protection of human subjects](#protection-of-human-subjects)
13. [Adverse events and adverse reactions](#adverse-events-and-adverse-reactions)
14. [Dissemination plan](#dissemination-plan)
15. [Appendix](#appendix)
16. [References](#references)

## Abstract

This retrospective cohort study will use electronic health records to examine glucagon-like peptide-1 receptor agonist (GLP-1 RA) use, cardiovascular outcomes and kidney safety among adults with cardiovascular-kidney-metabolic (CKM) indicators.

Among adults with type 2 diabetes (T2D), we will describe which GLP-1 RAs patients receive and how use of other glucose-lowering medications varies by CKM stage before and after GLP-1 RA exposure. We will compare the one-year risk of acute myocardial infarction or stroke between new users of GLP-1 RAs and dipeptidyl peptidase-4 inhibitors. We will also develop a model to predict each patient’s risk of recorded acute kidney injury (AKI) within 90 days of GLP-1 RA initiation. Patients without T2D can enter the prediction cohort through qualifying laboratory findings.

We have exported 23 concept sets and 11 preliminary cohort definitions from ATLAS. Before conducting the analyses in R, we will assess how missing measurements affect staging, whether treatment groups are comparable and how many patients have adequate follow-up.

## Responsible parties

**Team 3.** Shimei (Anna) Zhang, Xinlin Ye and Yufan Ren. Funding and disclosures await confirmation.

## List of abbreviations

| Term | Meaning |
| --- | --- |
| AKI | Acute kidney injury |
| BMI | Body mass index |
| BNP | B-type natriuretic peptide |
| CAC | Coronary artery calcium |
| CKD | Chronic kidney disease |
| CKM | Cardiovascular-kidney-metabolic |
| CVD | Cardiovascular disease |
| DPP-4i | Dipeptidyl peptidase-4 inhibitor |
| eGFR | Estimated glomerular filtration rate |
| GLP-1 RA | Glucagon-like peptide-1 receptor agonist |
| hs-cTnT / hs-cTnI | High-sensitivity cardiac troponin T / I |
| MI | Myocardial infarction |
| NT-proBNP | N-terminal pro-B-type natriuretic peptide |
| OHDSI | Observational Health Data Sciences and Informatics |
| OMOP CDM | Observational Medical Outcomes Partnership Common Data Model |
| SGLT2 | Sodium-glucose cotransporter 2 |
| T2D | Type 2 diabetes |
| UACR | Urine albumin-to-creatinine ratio |

## Amendments and updates

| Version and date | Scope |
| --- | --- |
| 0.1 · Dec 16, 2026 | Initial study questions, draft phenotypes and proposed study designs. |
| 0.2 · Dec 18, 2026 | Aligned the protocol with all 11 exports. Specified the two-component Q2 outcome, the 365-day Q3 washout and the 90-day AKI window. Updated the analysis plan for R. |

## Milestones

| Status | Work |
| --- | --- |
| Completed | Drafted three research questions and exported the initial concept sets and cohorts. |
| In progress | Check data availability and reconcile the staging rules at treatment initiation. |
| Before analysis | Confirm the data source, dates, approvals, counts and outcome coverage. Finalize the analysis plan. |
| Planned | Run the analyses in R, evaluate the prediction model and report approved aggregate results. |

## Rationale and background

The CKM framework brings metabolic risk, kidney disease and cardiovascular disease into one staging system [1]. Two adults with T2D may have very different treatment histories. One may have no recorded evidence of CVD. Another may have heart failure and advanced kidney disease. If one drug class is used more often in patients with advanced disease, a simple comparison of event rates could reflect baseline risk as well as treatment choice.

The LEGEND-T2DM study compared second-line glucose-lowering treatments in people with established CVD who had been taking metformin alone [2]. Our study will include adults with T2D across a wider range of CKM stages and prior therapies. We will first describe how patients reached GLP-1 RA treatment, then assess whether patients starting either study drug class have comparable baseline characteristics.

The safety question concerns individual risk after initiation. Diagnosis codes may miss AKI detected by changes in creatinine [3]. We will describe the outcome as recorded AKI and assess whether serial creatinine results can support a second definition.

## Study objectives

| Question | Objective |
| --- | --- |
| Q1 · Utilization | Which GLP-1 RA ingredients are recorded, and which glucose-lowering drug classes appear before and after exposure in adults with T2D, by baseline CKM stage? |
| Q2 · Comparative effectiveness | Among adults with T2D, how does the one-year risk of acute MI or stroke differ between GLP-1 RA and DPP-4i initiators? |
| Q3 · Safety prediction | Among GLP-1 RA initiators with qualifying CKM indicators, what is the individual probability of recorded AKI within 90 days? |

**Q2 hypothesis.** GLP-1 RA initiators will have a lower one-year risk of acute MI or stroke than comparable DPP-4i initiators. Differences by CKM stage are exploratory. Q1 describes use and Q3 predicts risk.

## Research methods

### Setting and population

This retrospective cohort study uses electronic health records mapped to the OMOP CDM. Preliminary feasibility work uses the Johns Hopkins Medicine OMOP source (JHM_OMOP_NoId). The final database, calendar years, cutoff date and mortality linkage remain open.

Each treatment cohort requires age 18 or older and at least 365 days of continuous observation before the index date. No minimum post-index observation is required for entry. We use OHDSI ATLAS for cohort design and feasibility checks. We will conduct characterization (Q1), population-level estimation (Q2) and patient-level prediction (Q3) directly in R in the approved environment.

### How the four ATLAS staging cohorts work

The four exports are study-specific screens adapted from the CKM framework [1]. All require age 18 or older and 365 days of prior observation. Days are inclusive. Here, day 0 is the staging event. Any record of coronary disease, heart failure, stroke or its sequelae, peripheral arterial disease or atrial fibrillation through day 0 qualifies as clinical CVD (set 1018).

| Stage and ID | Rule at the staging event |
| --- | --- |
| Stage 2 · 1552 | At the earliest eligible T2D diagnosis, no recorded clinical CVD and no positive finding on the measurement screen below. |
| Stage 3 · 1551 | At the earliest eligible T2D diagnosis, no recorded clinical CVD and at least one positive finding on the same screen. |
| Stage 4a · 1554 | First qualifying visit with clinical CVD, a CKM risk factor, documented kidney function and none of the Stage 4b kidney failure indicators. |
| Stage 4b · 1553 | First qualifying visit with clinical CVD and at least one kidney failure indicator. Neither Stage 4 cohort requires T2D. |

### Stage 3 measurement screen

Any one finding below on days −365 through 0 qualifies. For paired criteria, both tests must occur on the same calendar day. Troponin thresholds use recorded sex. We will flag results we cannot evaluate.

| Measurement | Qualifying result |
| --- | --- |
| BNP or NT-proBNP | BNP ≥35 pg/mL or NT-proBNP ≥125 pg/mL. |
| hs-cTnT | ≥14 ng/L for females or ≥22 ng/L for males. |
| hs-cTnI | ≥10 ng/L for females or ≥12 ng/L for males. |
| eGFR alone | <30 mL/min/1.73 m². |
| eGFR with same-day UACR | eGFR <60 with UACR ≥300 mg/g, or eGFR <45 with UACR ≥30 mg/g. Both eGFR thresholds use mL/min/1.73 m². |

Missing values can allow someone to pass the Stage 2 screen. We will flag incomplete testing. A single abnormal result can reflect an acute change and does not establish chronic disease [4]. CAC, echocardiography and PREVENT-CVD scores are outside these exports.

### Stage 4 kidney and risk factor rules

**Stage 4b.** A stage 5 CKD or end-stage kidney disease diagnosis, or dialysis dependence, qualifies on days −365 to 0. Alternatively, a recent eGFR <15 mL/min/1.73 m² or dialysis procedure on days −90 to 0 must have an earlier finding of the same type 90–365 days before that recent record. The earlier record can fall outside the baseline year.

**Stage 4a.** Require at least one eGFR ≥15 mL/min/1.73 m² and none below 15 on days −90 to 0. In addition, require a risk factor diagnosis in set 1031, BMI ≥25 kg/m² or a recorded overweight observation on days −365 to 0. Set 1031 covers T2D, hypertension, high triglycerides, metabolic syndrome, CKD, obesity and prediabetes.

### Treatment dates and follow-up

For the three research questions, day 0 is the treatment date. Each patient contributes at most one index date per question and may enter more than one question. The baseline year runs from day −365 through day −1. Q1 and Q2 accept any recorded T2D diagnosis before day 0 within the available observation history.

| Study | Index and washout | Period assessed |
| --- | --- | --- |
| Q1 | First eligible GLP-1 RA exposure. Prior GLP-1 RA use is allowed. | Medication records on days −365 to +365, with day 0 shown separately. |
| Q2 | First eligible start of a GLP-1 RA or DPP-4i after 365 days free of both classes. | First acute MI or stroke on days 1–365. |
| Q3 | First eligible GLP-1 RA start after 365 days free of GLP-1 RAs. | First recorded AKI on days 1–90. |

In Q2 and Q3, exposure to a restricted drug counts as prior use if any part of the exposure overlaps the washout period.

**Q1.** Set 977 includes semaglutide, liraglutide and dulaglutide. Because there is no washout, the index can represent ongoing use. We will verify whether drug records reflect orders, dispensing or administration and report the source of the dates.

**Q2.** Use the combined set 1033 to find the earliest eligible start across both classes. Exclude dates with both classes or a qualifying acute MI or stroke. Assign the patient once to the class started that day and keep that assignment after switching or stopping. A history of MI or stroke before day 0 is allowed.

**Q3.** Require a T2D diagnosis or at least one positive Stage 3 measurement finding on days −365 to −1. Patients can qualify without T2D. Exclude any AKI record overlapping day 0. Earlier resolved AKI is allowed. Q3 eligibility alone does not establish CKM Stage 3.

### Outcome ascertainment

**Cardiovascular outcome.** Cohort 1514 captures acute MI or stroke linked to an emergency, inpatient or combined emergency and inpatient visit. The concept set excludes old MI and stroke sequelae. Cardiovascular death is outside the composite. MI and stroke count regardless of survival.

**Kidney outcome.** Cohort 1556 captures the AKI condition concept (OMOP 197320) and its descendants in any encounter setting. We will use the first qualifying diagnosis date after initiation. Creatinine-based events will be evaluated separately if data permit.

### End of follow-up

Follow-up ends at the earliest of the study horizon, end of observation, data cutoff or known death. For Q2 and Q3, follow-up also ends at the first qualifying outcome. We will check events recorded on the date of death and count a documented qualifying event that day before classifying a competing death.

## Data analysis plan

### Assigning one CKM stage at treatment

The four ATLAS cohorts use different entry dates. We will reassess the evidence in R for each treatment date, using only information through day −1. The following hierarchy is proposed for analysis. Use days −365 to −1 for laboratory screening, Stage 4 risk factors and kidney diagnoses or dialysis dependence. Use days −90 to −1 for recent kidney results or procedures and all available prior history for clinical CVD. For repeated eGFR measurements or dialysis procedures, the more recent record must occur within 90 days before treatment initiation. An earlier qualifying record of the same type must occur 90–365 days before the more recent record.

With clinical CVD, assess 4b first and then 4a. If neither rule is supported, record “clinical CVD, subtype uncertain.” Without clinical CVD, assign patients with prior T2D to Stage 3 if the screen is positive and otherwise to Stage 2, flagging missing tests. Keep other patients unclassified. Retain uncertain and unclassified patients in overall analyses when eligible. Stages 0 and 1 remain outside the current implementation.

### Q1 · Medication use and treatment sequences

We will report patient counts and percentages for each GLP-1 RA ingredient and each other drug class before, on and after day 0, overall and by stage. Cohort 1509 pools five classes. We will identify individual classes from the underlying drug records using sets 978–982 for DPP-4i, metformin, SGLT2 inhibitors, sulfonylureas and insulin.

Order records by date, group same-day classes together and collapse consecutive repeats of the same class pattern. For example, two metformin records followed by insulin count as one metformin-to-insulin sequence. Report common sequences and time to the next class. A sequence of records alone cannot establish switching or adherence. Use patients observed in each period as the denominator and report follow-up duration. Repeat full-year summaries among those observed through day 365.

### Q2 · Comparing new users

We will estimate the one-year risk difference by subtracting the risk in matched DPP-4i initiators from the risk in GLP-1 RA initiators. Baseline covariates include age, sex, index year, CKM stage, prior CVD, AKI, kidney function, BMI, glycated hemoglobin, medication history and healthcare use. Use the most recent valid baseline value for each continuous measure and document missingness by group.

We propose estimating propensity scores by logistic regression and matching each GLP-1 RA initiator to one DPP-4i initiator without replacement. Limit the matching distance to 0.2 standard deviations of the logit of the propensity score [5]. Check covariate balance before comparing outcomes.

With reliable death dates, estimate Aalen–Johansen cumulative incidence for each group, treating death before MI or stroke as competing [6]. Report the day-365 difference in percentage points with a 95% confidence interval from resampling matched pairs. Also report a cause-specific Cox hazard ratio with a pair-clustered 95% confidence interval. If death capture is inadequate, defer the competing-risk estimate and report follow-up limitations.

### Q3 · Predicting recorded AKI within 90 days

At GLP-1 RA initiation, we will estimate each patient’s probability of a recorded AKI over the next 90 days. A prediction cannot establish whether the drug caused an event.

| Follow-up status | Proposed outcome label |
| --- | --- |
| AKI on days 1–90 | Event, even if observation ends soon afterward. |
| Observed through day 90 without AKI | No recorded event. |
| Confirmed death before AKI by day 90 | Competing death. For the binary risk of AKI before death by day 90, code as no AKI and report deaths separately. |
| Observation ends early without AKI or known death | Unknown. Report separately and exclude from the primary binary model. Assess whether loss differs by baseline risk. |

We propose using penalized logistic regression to predict each patient’s risk of AKI within 90 days of GLP-1 RA initiation. Candidate predictors include demographic characteristics (age and sex), clinical history (prior AKI and cardiovascular and metabolic conditions), kidney function measurements, medication history, and healthcare utilization. Only information available before treatment initiation will be used. We will compare its predictions with the overall event rate in the training sample.

Reserve a patient-level test set before model fitting. Within the training set, use cross-validation to select the penalty. Learn imputation values and scaling in each training fold, then refit on the full training set and evaluate once on the held-out patients [7]. Exclude records after initiation from all predictors.

## Study diagnostics

### Cohort counts and measurement coverage

For each cohort, count unique people before selection and after each eligibility rule. Report exclusions, final sample size, available follow-up and outcome counts. Compare the exported rules with the R implementation on the same dates and review any discrepancies.

For each staging test, report the percentage of eligible patients with a numeric result in a usable unit. Count same-day eGFR and UACR pairs and check how often the repeated Stage 4 rule lacks enough earlier history. Repeat the Stage 2 count among patients with a same-day eGFR and UACR pair and at least one cardiac biomarker. Report overlap and uncertain stages before applying the hierarchy.

For imaging feasibility, count adults with echocardiography, a CAC record, both, and usable numerical results for each. In this separate review, the proposed window runs from one year before the first echocardiogram or CAC assessment to one month afterward. Only pre-treatment information can inform treatment analyses.

### Q1 checks

Reconcile class-specific medication records with the pooled event cohort. Quantify records assigned to more than one class, incomplete follow-up and patients with no other recorded treatment.

### Q2 checks

Check that the two initiation groups have no shared patients. Report eligible and matched patients, unmatched GLP-1 RA initiators, follow-up time, early losses, deaths and cardiovascular events by group. Use group sizes and event counts to estimate the smallest risk difference the study could reliably detect before interpreting subgroup differences.

Inspect propensity score overlap and absolute standardized mean differences before and after matching. Aim for differences below 0.10. If important imbalance remains, revise the matching approach without inspecting effect estimates. Withhold comparisons when groups lack adequate overlap.

Check proportional hazards and repeat the outcome analysis using inpatient events only. Compare measurement completeness between groups. We propose imputing missing baseline covariates using multiple imputation, repeating matching within each imputed dataset and pooling estimates with their uncertainty. Repeat in complete cases where feasible. Never impute eligibility or outcome events.

To check for residual bias, we will consider deviated nasal septum and epidermoid cyst as candidate negative control outcomes from the LEGEND-T2DM protocol [8]. Check that neither treatment is expected to cause the outcome, and review its frequency and recording patterns. We will repeat the matched comparison for each suitable control and investigate unexpected associations.

### Q3 checks

Where serial creatinine measurements are available, compare diagnosis-based AKI with a rise of at least 0.3 mg/dL within 48 hours or a rise to at least 1.5 times baseline within seven days [9]. Report how many people can be assessed and how often the two definitions agree. The primary outcome remains diagnosis-based.

Assess sample size using the event rate, number of candidate predictor parameters and anticipated model performance [10]. Quantify unknown outcomes, compare patients with and without complete follow-up and review death capture. Defer model fitting if event counts or outcome coverage are inadequate.

Report the area under the receiver operating characteristic curve, a calibration plot, calibration intercept and slope, and the Brier score with uncertainty intervals. Compare observed and predicted risks by T2D status and CKM stage where counts permit. This is internal validation.

## Strengths and limitations

Shared concept sets let reviewers trace eligibility rules to the underlying codes. Using one treatment date for both Q2 groups aligns the start of follow-up. Separate rules for Q1 allow ongoing users to contribute to the description of treatment patterns.

Missing tests may place patients in Stage 2 despite unobserved disease. The present definitions cannot estimate CKM prevalence in all adults. Treatment selection, adherence and care outside the system may affect comparisons. The diagnosis-based AKI model may partly predict who gets tested. Its performance in other health systems will require independent evaluation.

## Protection of human subjects

Before patient-level analysis, the team will confirm the required institutional review, permitted data uses and access permissions. Review status and any consent determination remain to be confirmed. Authorized analysts will work within the approved environment using only necessary data.

Patient records, identifiers and row-level predictions will stay in that environment. We will review aggregate outputs for small cells and other disclosure risks under the applicable data-use rules before release.

## Adverse events and adverse reactions

The study observes recorded care and assigns no treatment. We will report MI, stroke and AKI as study outcomes. A recorded event following treatment does not establish an adverse drug reaction. The team will follow institutional procedures for any finding or incident that requires reporting.

## Dissemination plan

The project repository will contain the protocol, concept sets and cohort definitions. After review, we plan to present aggregate findings, cohort flow counts, diagnostic checks and limitations. We will document changes to the protocol and save the cohort versions, R package versions and analysis code so that the work can be reproduced within authorized environments.

## Appendix

### ATLAS cohort inventory

| Purpose | Cohort IDs | Role in the study |
| --- | --- | --- |
| CKM | 1552, 1551 | T2D-based Stage 2 and Stage 3 screens, respectively. |
| CKM | 1554, 1553 | Visit-based Stage 4a and Stage 4b screens, respectively. |
| Q1 | 1512, 1509 | GLP-1 RA exposure and pooled other glucose-lowering medications. |
| Q2 | 1511, 1513, 1514 | GLP-1 RA initiators, DPP-4i initiators and acute MI or stroke. |
| Q3 | 1550, 1556 | GLP-1 RA initiators with CKM indicators and recorded AKI. |

The [cohort definitions](../CohortDefinitions/README.md) link to all 11 ATLAS exports. The [phenotype definitions](../PhenotypeDefinitions/README.md) list the 23 concept sets used in those exports. Cohort IDs and concept set IDs are separate identifiers.

## References

1. Ndumele CE, Rangaswami J, Chow SL, et al. [Cardiovascular-Kidney-Metabolic Health: A Presidential Advisory From the American Heart Association](https://doi.org/10.1161/CIR.0000000000001184). *Circulation*. 2023 · 148, 1606–1635.
2. Khera R, Aminorroaya A, Dhingra LS, et al. [Comparative Effectiveness of Second-Line Antihyperglycemic Agents for Cardiovascular Outcomes: A Multinational, Federated Analysis of LEGEND-T2DM](https://doi.org/10.1016/j.jacc.2024.05.069). *J Am Coll Cardiol*. 2024 · 84, 904–917.
3. Grams ME, Waikar SS, MacMahon B, et al. [Performance and Limitations of Administrative Data in the Identification of AKI](https://doi.org/10.2215/CJN.07650713). *Clin J Am Soc Nephrol*. 2014 · 9, 682–689.
4. KDIGO CKD Work Group. [KDIGO 2024 Clinical Practice Guideline for the Evaluation and Management of Chronic Kidney Disease](https://doi.org/10.1016/j.kint.2023.10.018). *Kidney Int*. 2024 · 105, S117–S314.
5. Austin PC. [Optimal caliper widths for propensity-score matching when estimating differences in means and differences in proportions in observational studies](https://doi.org/10.1002/pst.433). *Pharm Stat*. 2011 · 10, 150–161.
6. Austin PC, Lee DS, Fine JP. [Introduction to the Analysis of Survival Data in the Presence of Competing Risks](https://doi.org/10.1161/CIRCULATIONAHA.115.017719). *Circulation*. 2016 · 133, 601–609.
7. Reps JM, Schuemie MJ, Suchard MA, et al. [Design and implementation of a standardized framework to generate and evaluate patient-level prediction models using observational healthcare data](https://doi.org/10.1093/jamia/ocy032). *J Am Med Inform Assoc*. 2018 · 25, 969–975.
8. OHDSI. [Large-scale evidence generation and evaluation across a network of databases for type 2 diabetes mellitus](https://ohdsi-studies.github.io/LegendT2dm/Protocol.html). *LEGEND-T2DM research protocol, version 1.1.0*.
9. KDIGO Acute Kidney Injury Work Group. [KDIGO Clinical Practice Guideline for Acute Kidney Injury](https://kdigo.org/wp-content/uploads/2019/01/KDIGO-2012-AKI-Guideline-English.pdf). *Kidney Int Suppl*. 2012 · 2, 1–138.
10. Riley RD, Ensor J, Snell KIE, et al. [Calculating the sample size required for developing a clinical prediction model](https://doi.org/10.1136/bmj.m441). *BMJ*. 2020 · 368, m441.
