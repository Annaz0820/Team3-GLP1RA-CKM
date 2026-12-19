
# GLP-1 Receptor Agonists and Cardiovascular-Kidney-Metabolic Health

<img src="https://img.shields.io/badge/Study%20Status-Repo%20Created-lightgray.svg" alt="Study Status: Repo Created">

- Analytics use case(s): **Characterization, Population-Level Estimation, Patient-Level Prediction**
- Study type: **Clinical Application**
- Tags: **GLP-1 RA, Type 2 Diabetes, CKM, MACE, AKI**
- Study lead: **TBD**
- Study team: **Shimei (Anna) Zhang, Xinlin Ye, Yufan Ren**
- Study lead forums tag: **TBD**
- Study start date: **TBD**
- Study end date:
- Protocol: **Under development**
- Phenotype Development: **Preliminary ATLAS definitions developed**
- Phenotype Evaluation: **Pending**
- Study Analysis Package: **Under development**
- Data Partners: **TBD**
- Publications: **None**
- Results explorer: **Not yet available**

## Study Description

This study aims to investigate the utilization, comparative effectiveness, and safety of glucagon-like peptide-1 receptor agonists (GLP-1 RAs) among patients with cardiovascular-kidney-metabolic (CKM) syndrome using observational health data standardized to the OMOP Common Data Model.

## Study Materials

- [Study protocol and supporting documents](Documents/)
- [Phenotype definitions and OMOP concept IDs](PhenotypeDefinitions/)
- [ATLAS cohort definitions for Q1–Q3](CohortDefinitions/)

## Research Questions

| Question | Focus |
|---|---|
| Q1 — Treatment utilization | Describe GLP-1 RA use and sequencing with other glucose-lowering therapies. |
| Q2 — Comparative effectiveness | Compare MACE risk among new users of GLP-1 RAs and DPP-4 inhibitors. |
| Q3 — Treatment safety | Estimate the 90-day risk of AKI after GLP-1 RA initiation. |

The Q3 target cohort is a draft pending confirmation of CKM eligibility at treatment initiation.
## Research Questions

### Q1. Treatment Utilization

Among adults with type 2 diabetes and CKM stages 2–4, which GLP-1 receptor agonists were patients exposed to, and in what sequence relative to other glucose-lowering therapies?

### Q2. Comparative Effectiveness

Among adults with type 2 diabetes and CKM syndrome, does initiation of GLP-1 receptor agonists, compared with DPP-4 inhibitors, reduce the risk of major adverse cardiovascular events (MACE)?

### Q3. Treatment Safety

For a given patient with CKM syndrome who newly initiates a GLP-1 receptor agonist, what is the probability of developing acute kidney injury within 90 days of treatment initiation?

## Preliminary Study Design

| Research Question | Study Design |
|---|---|
| Q1 | Descriptive characterization of drug utilization and treatment sequences |
| Q2 | Active-comparator new-user cohort study |
| Q3 | Patient-level prediction of 90-day AKI risk following GLP-1 RA initiation |

Detailed eligibility criteria, baseline periods, follow-up windows, and analysis specifications will be refined during protocol development.

## Preliminary Cohort Definitions

| ATLAS ID | Cohort Definition |
|---|---|
| 1509 | Other glucose-lowering medication exposure with T2D and CKM |
| 1511 | GLP-1 RA new users with T2D and CKM |
| 1512 | GLP-1 RA exposure with T2D and CKM |
| 1513 | DPP-4 inhibitor new users with T2D and CKM |
| 1514 | Major adverse cardiovascular events (MACE) |
| 1515 | Acute kidney injury (AKI) |
| [1552](CohortDefinitions/1552.json) | Preliminary CKM Stage 2 screen in adults with documented T2D |

## Preliminary Phenotype Definitions

- Type 2 diabetes: Adults aged 18 years or older with documented T2D.
- CKM syndrome: Defined using metabolic risk factors, kidney function, and cardiovascular disease status.
- GLP-1 RA exposure: Exposure to GLP-1 receptor agonists.
- GLP-1 RA new users: Initiation without prior GLP-1 RA use during a predefined baseline period.
- Other glucose-lowering medications: Metformin, SGLT2 inhibitors, DPP-4 inhibitors, sulfonylureas, and insulin.
- DPP-4 inhibitor new users: Initiation without prior DPP-4 inhibitor use during a predefined baseline period.
- MACE: Nonfatal myocardial infarction, nonfatal stroke, or cardiovascular death, subject to data availability.
- AKI: Acute kidney injury identified using diagnosis codes or available creatinine measurements.

## Current Challenges

- Missing kidney function measurements.
- Limited capture of subclinical cardiovascular disease.
- Limited availability of cardiovascular cause-of-death information.
- Potential differences in baseline cardiovascular risk and follow-up between treatment groups.
- Operational definition of CKM stages 2–4.
- Alignment of the Q3 study population with the available exposure cohorts.

## Next Steps

- Obtain feedback from project points of contact.
- Refine CKM staging and phenotype definitions.
- Finalize cohort eligibility and temporal criteria.
- Export ATLAS cohort definitions.
- Develop cohort diagrams and the study protocol.
- Conduct phenotype evaluation and cohort diagnostics.
