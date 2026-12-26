# UCAS Data Science — Team T07

**Project title:** Baseline Clinical Dementia Rating and Subsequent Cognitive Performance in Older Adults: A Longitudinal Study Using OASIS-2  
**Semester:** Fall 2026  
**Instructor:** Prof. Tiejian Luo  
**Team members:** Mujahid Hussain, Ayaz Ali and Sohail Abbas

## 1. Research question

Is baseline Clinical Dementia Rating (CDR) associated with subsequent cognitive performance in older adults, after accounting for age and baseline MMSE?

This revised project uses one baseline-to-follow-up pair per participant from OASIS-2. It examines an adjusted association using multiple linear regression estimated by ordinary least squares (OLS). The earlier machine-learning and MRI-ablation analyses are not part of the revised project.

## 2. Dataset

OASIS-2 originally comprises 150 participants and 373 imaging sessions. The final model includes 149 participants with complete eligible observations. The first recorded visit is baseline and the second recorded visit provides the outcome, next-visit MMSE.

- Official dataset: https://sites.wustl.edu/oasisbrains/datasets/
- Access and data-use terms: https://sites.wustl.edu/oasisbrains/request-access/
- Dataset reference: Marcus et al. (2010), *Journal of Cognitive Neuroscience, 22*(12), 2677–2684. https://doi.org/10.1162/jocn.2009.21407

Obtain the clinical/demographic workbook through the permitted access route. The documentation package does not redistribute the participant-level dataset.

## 3. Main submission materials

The project should be submitted with the final Word/PDF report, revised presentation, final Python notebook, saved statistical figures and these supporting files. The documentation layout is:

```text
README.md
requirements.txt
05_Documentation/
├── Data_Card.md
├── Model_Card.md
├── AI_Use_Disclosure.md
└── Team_Contributions.md
```

The original notebook was supplied as `final code data.ipynb` (some copies have upload suffixes). Place the documentation files at the project root and in the `05_Documentation/` directory as shown. The notebook, presentation, report and figures should be retained in their existing submission locations.

## 4. Run the analysis

The supplied notebook metadata records Python 3.13.9 and the Python 3 (ipykernel) kernel. Exact installed library versions were not recorded in its outputs. The provided requirements file lists the dependencies rather than claiming an exact version-pinned environment.

1. Install Python and create a virtual environment:

   ```bash
   python -m venv .venv
   ```

2. Activate the environment:

   - Windows PowerShell: `.\.venv\Scripts\Activate.ps1`
   - macOS/Linux: `source .venv/bin/activate`

3. Install dependencies from the project root:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Start Jupyter Notebook:

   ```bash
   python -m notebook
   ```

5. Open the final CDR-analysis notebook. Update `OASIS_PATH` and `OUT_DIR` at the beginning of the notebook to valid local paths. For example:

   ```python
   OASIS_PATH = r"path/to/oasis_longitudinal_demographics.xlsx"
   OUT_DIR = r"path/to/results"
   ```

6. Run the notebook from beginning to end. Check the cohort summary, group means, regression coefficients, confidence intervals, p-values, VIF and diagnostic plots. The notebook creates the results directory if needed and saves the six PNG plots.

The exact workbook filename in the supplied notebook is `oasis_longitudinal_demographics-8d83e569fa2e2d30 (1).xlsx`; use the path to your authorised copy. The notebook contains an absolute Windows path that must be changed for a different computer. The point jitter and seaborn confidence-band bootstrap are not explicitly seeded, so their appearance may vary slightly between runs. The OLS fit itself is deterministic for the same data and software.

## 5. Analysis workflow

1. Sort observations by subject identifier and visit.
2. Select the first and second recorded visits.
3. Merge baseline clinical variables and the follow-up MMSE score.
4. Drop observations missing any outcome or model variable.
5. Summarise follow-up MMSE by baseline CDR group.
6. Calculate Pearson, Spearman and adjusted partial correlations.
7. Fit the OLS model: `MMSE_fu ~ CDR_base + Age_base + MMSE_base`.
8. Examine coefficients, conventional confidence intervals, model fit, VIF, residuals, Q–Q plot and Cook's distance.

## 6. Expected findings from the saved notebook

| Result | Value |
|---|---:|
| Final participants | 149 |
| Baseline CDR groups (0 / 0.5 / 1) | 85 / 51 / 13 |
| Pearson r | −0.671 |
| Spearman ρ | −0.671 |
| Adjusted partial r | −0.269 |
| Adjusted CDR coefficient | −2.563 |
| CDR 95% confidence interval | −4.069 to −1.057 |
| Conventional CDR p-value | 0.0009831 |
| In-sample R² | 0.667 |
| Adjusted R² | 0.660 |

Higher baseline CDR was associated with lower next-visit MMSE at the same baseline age and MMSE. This is an observational association, not a causal finding or clinically validated prediction. Uneven residual dispersion, non-normal tails and influential observations warrant caution regarding conventional OLS inference. No held-out or external validation was conducted. See the [Model Card](05_Documentation/Model_Card.md) for further details.

## 7. Figure outputs

These are the exact filenames generated by the notebook and their corresponding report figure numbers.

| Notebook output | Report figure |
|---|---|
| `03_MMSE_by_CDR.png` | Figure 1 — MMSE distribution by baseline CDR |
| `04_CDR_vs_MMSE_regression.png` | Figure 2 — unadjusted CDR/MMSE relationship |
| `05_Coefficient_Forest_Plot.png` | Figure 3 — adjusted coefficients and 95% confidence intervals |
| `06_Observed_vs_Fitted.png` | Figure 4 — observed versus fitted MMSE |
| `01_Diagnostics.png` | Figure 5 — residual versus fitted and normal Q–Q plots |
| `02_Cooks_Distance.png` | Figure 6 — Cook's distance |

Group summaries, correlations, coefficient tables, model summary and VIF are displayed in the notebook outputs. The notebook does not explicitly export these tables as CSV files.

## 8. Documentation and reproducibility

- [Data Card](05_Documentation/Data_Card.md): provenance, cohort, variables and data-use limitations.
- [Model Card](05_Documentation/Model_Card.md): model specification, results, diagnostics and appropriate use.
- [AI Use Disclosure](05_Documentation/AI_Use_Disclosure.md): known AI assistance and research accountability.
- [Team Contributions](05_Documentation/Team_Contributions.md): documented team roles.
- [Dependencies](requirements.txt): packages needed to run the notebook.

For exact environment reproducibility, record the original installed package versions from the analyst's environment, if available. The requirements file does not imply that those exact versions were independently verified. The team should confirm the contribution statement and disclose any additional AI use before submission.

## 9. Acknowledgement

Data were provided by OASIS-2 (Longitudinal). Principal Investigators: D. Marcus, R. Buckner, J. Csernansky and J. Morris; grant support: P50 AG05681, P01 AG03991, P01 AG026276, R01 AG021910, P20 MH071616 and U24 RR021382.
