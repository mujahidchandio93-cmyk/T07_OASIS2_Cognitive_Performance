# Data Card

**Project:** Baseline Clinical Dementia Rating and Subsequent Cognitive Performance in Older Adults: A Longitudinal Study Using OASIS-2  
**Course:** UCAS Data Science, Fall 2026 | Team T07

## 1. Dataset and provenance

The Open Access Series of Imaging Studies (OASIS-2) is a longitudinal dataset containing clinical, demographic and structural MRI information for older adults. The original cohort comprises 150 participants aged 60–96 years and 373 imaging sessions, with two or more visits per participant. This project uses the accompanying tabular clinical and demographic workbook, not raw MRI images.

- Dataset: OASIS-2, Longitudinal MRI Data in Nondemented and Demented Older Adults.
- Provider: OASIS, Washington University in St. Louis.
- Official dataset page: https://sites.wustl.edu/oasisbrains/datasets/
- Data access and use terms: https://sites.wustl.edu/oasisbrains/request-access/
- Source workbook used by the notebook: `oasis_longitudinal_demographics-8d83e569fa2e2d30 (1).xlsx`.

**Dataset citation:** Marcus, D. S., Fotenos, A. F., Csernansky, J. G., Morris, J. C., & Buckner, R. L. (2010). Open access series of imaging studies: longitudinal MRI data in nondemented and demented older adults. *Journal of Cognitive Neuroscience, 22*(12), 2677–2684. https://doi.org/10.1162/jocn.2009.21407

## 2. Analysis population and observation unit

| Item | Description |
|---|---|
| Original cohort | 150 participants |
| Original imaging sessions | 373 |
| Final analysis | 149 participants |
| Observation unit | One participant, with one baseline-to-follow-up pair |
| Baseline | First available recorded visit |
| Follow-up | Second available recorded visit |
| Exclusion | One fewer participant remained after merging visits and removing incomplete eligible observations. The specific missing field is not identified in the saved notebook outputs. |

The first and second recorded visits were selected after sorting by subject identifier and visit number. Follow-up intervals were not modelled; the outcome therefore represents cognitive performance at the next observed visit, not at a fixed time horizon.

## 3. Analysis variables

| Workbook field | Analysis field | Role | Description |
|---|---|---|---|
| Subject ID | Subject ID | Record linkage | Pseudonymous participant identifier; not used as a predictor |
| Visit | Visit | Ordering | Used to identify baseline and follow-up |
| CDR (first visit) | CDR_base | Primary explanatory variable | Ordinal Clinical Dementia Rating: 0, 0.5 or 1 in the analysed sample |
| Age (first visit) | Age_base | Covariate | Age in years |
| MMSE (first visit) | MMSE_base | Covariate | Baseline Mini-Mental State Examination score, 0–30 |
| MMSE (second visit) | MMSE_fu | Outcome | Next-visit MMSE score, 0–30 |
| M/F (first visit) | Sex_base | Available but not modelled | Encoded M=1, F=0 in the notebook; not included in the OLS model |

Education, socioeconomic status and MRI-derived measures were not used in this revised model. No future clinical label, follow-up CDR or participant identifier was used as a predictor.

## 4. Preprocessing and missingness

The workbook is sorted by `Subject ID` and `Visit`. Baseline and follow-up records are merged by subject identifier. The analysis excludes rows missing next-visit MMSE, baseline CDR, baseline MMSE or baseline age. No missing values in the model variables are imputed. There is no feature scaling or transformation in the primary OLS model. Sex is encoded but is not used in that model.

The notebook's saved output establishes the final sample size and group summaries below; a complete missingness audit or independent source-data audit is not documented.

| Baseline CDR | n | Follow-up MMSE (mean ± SD) | Median |
|---|---:|---:|---:|
| 0 | 85 | 28.98 ± 1.16 | 29 |
| 0.5 | 51 | 25.12 ± 3.90 | 27 |
| 1 | 13 | 21.31 ± 4.73 | 21 |

## 5. Appropriate use and limitations

This subset is suitable for an exploratory, participant-level study of the association between baseline CDR and next-visit MMSE after adjusting for baseline age and MMSE. It is not representative of all older adults or all dementia stages. The CDR groups are uneven in size, particularly CDR 1 (n = 13), and no higher CDR levels are represented in the analysed sample. MMSE is bounded and may exhibit ceiling effects. Two visits do not establish individual cognitive trajectories or a rate of decline. Complete-case selection, unmodelled visit intervals and omitted covariates may affect interpretation.

## 6. Privacy, access and acknowledgement

Use the data only for permitted research purposes under the OASIS data-use terms. Do not attempt participant identification or contact. Do not redistribute the underlying workbook without the provider's permission. Retain data securely and share code and aggregate outputs rather than individual-level records. The original dataset is available subject to the provider's access conditions; this documentation package does not include participant-level data.

**Acknowledgement:** Data were provided by OASIS-2 (Longitudinal). Principal Investigators: D. Marcus, R. Buckner, J. Csernansky and J. Morris; grant support: P50 AG05681, P01 AG03991, P01 AG026276, R01 AG021910, P20 MH071616 and U24 RR021382.
