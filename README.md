# GLP-1 Receptor Agonists and Cardiovascular-Kidney-Metabolic Health

<img src="https://img.shields.io/badge/Study%20Status-Started-blue.svg" alt="Study Status: Started">

**Team 3 · Working protocol draft 0.1 · December 16, 2026**

[Study protocol](Documents/Protocol.md) · [ATLAS cohorts](CohortDefinitions/README.md) · [CKM concept sets](PhenotypeDefinitions/README.md)

We are studying how adults with cardiovascular-kidney-metabolic (CKM) syndrome use glucagon-like peptide-1 receptor agonists (GLP-1 RAs). We will describe treatment sequences, compare cardiovascular outcomes in people starting two different drug classes, and predict an individual's risk of acute kidney injury (AKI) after starting a GLP-1 RA. The first two analyses focus on adults with type 2 diabetes (T2D). The prediction study also includes eligible adults without T2D.

## Study information

- **Analytics use cases** — Characterization, Population-Level Estimation, Patient-Level Prediction
- **Study type** — Clinical Application. Observational study using electronic health records mapped to the OMOP Common Data Model.
- **Tags** — GLP-1 RA, CKM, T2D, DPP-4i, MACE, AKI
- **Study team** — Shimei (Anna) Zhang, Xinlin Ye, and Yufan Ren
- **Study lead and OHDSI forum handle** — Pending team confirmation
- **Study start and end dates** — Pending confirmation
- **Protocol** — [Working draft 0.1](Documents/Protocol.md)
- **Phenotype development** — In progress. [Stage definitions](CohortDefinitions/README.md#ckm-staging) and [concept sets](PhenotypeDefinitions/README.md)
- **Phenotype evaluation** — Preliminary ATLAS generation completed for stages 4a and 4b. Formal validation and selection of reference cohorts pending.
- **Cohort diagnostics** — Pending. [Planned checks](Documents/Protocol.md#study-diagnostics)
- **Study analysis package and HADES package selection** — Pending
- **Data partners** — Pending confirmation. Preliminary feasibility work used the JHM OMOP data source in ATLAS.
- **Publications** — None to date
- **Results explorer** — Pending

## Research questions and study design

```mermaid
flowchart TD
    A["Adults with CKM syndrome in OMOP data"] --> B["Q1 · Characterization"]
    A --> C["Q2 · Population-level estimation"]
    A --> D["Q3 · Patient-level prediction"]
    B --> E["Treatment sequences around GLP-1 RA use"]
    C --> F["One-year cardiovascular risk by treatment"]
    D --> G["Individual 90-day AKI risk"]
```

The [working design](Documents/Protocol.md#study-design-exposures-and-time-windows) proposes one index date per person for each question. Day 0 is the treatment index date. Baseline spans days −365 through −1.

| Research question | Population and index date | Planned analysis |
|---|---|---|
| **Q1 · Utilization** — Which GLP-1 RAs do patients use, and which therapies precede or follow them? | Adults with T2D and CKM stages 2–4 at their first eligible GLP-1 RA record. | Describe ingredients and sequences by CKM stage from day −365 through day 365. Count same-day starts as concurrent. |
| **Q2 · Comparative effectiveness** — How does the one-year risk of major adverse cardiovascular events (MACE) compare between drug classes? | Adults with T2D and CKM starting a GLP-1 RA or a dipeptidyl peptidase-4 inhibitor (DPP-4i) after 365 days free of both classes. | Match new users on propensity scores. Compare time to first event on days 1–365 and report hazard ratios with 95% confidence intervals. |
| **Q3 · Safety prediction** — What is an individual's 90-day risk of AKI after starting a GLP-1 RA? | Adults with CKM stages 1–4 starting a GLP-1 RA, excluding active AKI at initiation. Washout duration pending confirmation. | Fit a penalized logistic model using pre-index predictors. Evaluate discrimination and calibration in a held-out sample for AKI on days 1–90. |

### Outcome definitions

- **Q2.** The intended MACE composite includes nonfatal myocardial infarction (MI), nonfatal stroke, and cardiovascular death. If cause of death is unreliable, the endpoint will be labeled **acute MI or stroke**. The protocol requires an inpatient or emergency encounter for acute MI or stroke and excludes historical diagnoses and sequelae.
- **Q3.** We will identify the first recorded AKI diagnosis during follow-up and compare it with creatinine-based ascertainment if serial measurements permit. Patients lost to follow-up before day 90 with unknown outcomes will remain unclassified.

## ATLAS cohort inventory

Each ID links to an export. A **concept-set draft** contains codes but no entry event in the saved file. Live ATLAS edits may be newer. The [cohort inventory](CohortDefinitions/README.md) lists the inclusion rules and remaining checks.

| Use | Definition and ATLAS ID | Status in this repository |
|---|---|---|
| Q1 | [1512 · GLP-1 RA exposure](CohortDefinitions/1512.json) and [1509 · other glucose-lowering therapies](CohortDefinitions/1509.json) | Concept-set drafts |
| Q2 | [1511 · GLP-1 RA initiators](CohortDefinitions/1511.json) and [1513 · DPP-4i initiators](CohortDefinitions/1513.json) | Concept-set drafts |
| Q2 | [1514 · Cardiovascular events](CohortDefinitions/1514.json) | Draft MI/stroke outcome with inpatient and emergency visit filters. Cardiovascular death is not captured. Review historical diagnoses and sequelae before analysis. |
| Q3 | [1550 · GLP-1 RA initiators](CohortDefinitions/Q3_GLP1RA_New_Users_1550_draft.json) and [expanded CKM eligibility draft](CohortDefinitions/Q3_GLP1RA_New_Users_CKM_eligibility_draft.json) | Two drafts with different eligibility rules. Final selection pending. |
| Q3 | [1515 · Acute kidney injury](CohortDefinitions/1515.json) | Concept-set draft |

## CKM phenotype development

The [staging protocol](Documents/Protocol.md#ckm-staging) proposes assigning the highest stage supported by pre-index evidence. We will flag incomplete assessments and avoid treating missing tests as normal findings.

| Stage | Current definition | Remaining work |
|---|---|---|
| 0–1 | Proposed criteria in the protocol | Standalone definitions pending. |
| 2 | [1552](CohortDefinitions/CKM_Stage_2_1552.json) is a preliminary CKM stage 2 screen in adults with documented T2D. It applies exclusions for higher-stage disease. | Review coverage of people who meet stage 2 criteria without T2D. |
| 3 | [Six measurement concept sets](PhenotypeDefinitions/README.md) cover BNP, NT-proBNP, high-sensitivity troponins I and T, eGFR, and UACR. | Standalone stage 3 cohort pending. |
| 4a | [1554](CohortDefinitions/CKM_Stage_4a_1554.json) requires clinical cardiovascular disease (CVD), CKM risk factors, and documented kidney function without qualifying kidney failure. | Initial generation completed. Formal evaluation pending. |
| 4b | [1553](CohortDefinitions/CKM_Stage_4b_1553.json) requires clinical CVD and evidence of chronic kidney failure. | Initial generation completed. Formal evaluation pending. |

## Next steps before analysis

1. **Align the Q3 timeline.** The [protocol methods](Documents/Protocol.md#study-design-exposures-and-time-windows) and both Q3 exports use a 90-day drug washout. The [appendix](Documents/Protocol.md#appendix) and [R Markdown draft](Documents/Protocol.Rmd) specify 365 days. Confirm washout separately from baseline observation and the 90-day outcome window.
2. **Review eligibility.** Reconcile the Q3 drafts and verify pre-index CKM criteria and active-AKI exclusion. For Q2, check washout for both classes and exclusions for same-day dual initiation and index-day MI or stroke.
3. **Evaluate the phenotypes.** Compare the standalone and embedded CVD concept sets. Review stage overlap at a common index date, laboratory units, missing measurements, imaging coverage, and cause-of-death availability.
4. **Assess feasibility.** Check attrition, event counts, and follow-up completeness before fitting models. See the [analysis plan](Documents/Protocol.md#data-analysis-plan) and [study diagnostics](Documents/Protocol.md#study-diagnostics) for balance, precision, and sensitivity checks.

The protocol requires patient-level information to remain in the approved study environment. The team will review data-use requirements before releasing aggregate findings.
