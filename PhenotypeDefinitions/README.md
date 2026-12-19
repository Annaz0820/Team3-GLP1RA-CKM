# CKM concept sets

[Study overview](../README.md) · [Staging protocol](../Documents/Protocol.md#ckm-staging) · [ATLAS cohort definitions](../CohortDefinitions/README.md)

This folder contains reusable lists of codes. The [stage 2, 4a and 4b cohort exports](../CohortDefinitions/README.md#ckm-staging) specify entry events, timing and inclusion rules. The measurement sets below support stage 3 development. A standalone stage 3 cohort is pending.

## Measurement concept sets

| Measurement and export | ATLAS concept set ID | OMOP concept ID | LOINC |
|---|---:|---:|---|
| [BNP](CKM_BNP_ConceptSet.json) | — | 3011960 | 30934-4 |
| [NT-proBNP](CKM_NT_proBNP_ConceptSet.json) | — | 3029187 | 33762-6 |
| [High-sensitivity troponin T](CKM_hs_cTnT_ConceptSet.json) | — | 40769783 | 67151-1 |
| [High-sensitivity troponin I](CKM_hs_cTnI_ConceptSet.json) | — | 36306105 | 89579-7 |
| [UACR](CKM_UACR_ConceptSet.json) | — | 3034485 | 9318-7 |
| [eGFR (CKD-EPI 2021)](CKM_eGFR_ConceptSet.json) | 1027 | 1619025 | 98979-8 |
| [eGFR (CKD-EPI)](CKM_eGFR_ConceptSet.json) | — | 40764999 | 62238-1 |
| [eGFR (MDRD)](CKM_eGFR_ConceptSet.json) | — | 46236952 | 77147-7 |

An em dash marks an unverified ATLAS concept set ID. The team inventory lists 1027 for CKD-EPI 2021. All three eGFR rows link to a single export. Confirmation of the ATLAS ID for that combined set is pending.

## CKM stage 4 clinical CVD

The team inventory identifies [clinical cardiovascular disease](CKM_Stage_4_Clinical_CVD_ConceptSet.json) as ATLAS concept set 1018. This standalone file has seven starting concepts. [Stage 4a](../CohortDefinitions/CKM_Stage_4a_1554.json) and [stage 4b](../CohortDefinitions/CKM_Stage_4b_1553.json) each embed five starting concepts for clinical CVD. Compare the expanded code lists before treating these definitions as equivalent.
