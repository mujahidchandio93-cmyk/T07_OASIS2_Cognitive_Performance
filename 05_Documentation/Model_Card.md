# Model Card

**Project:** Baseline Clinical Dementia Rating and Subsequent Cognitive Performance in Older Adults: A Longitudinal Study Using OASIS-2  
**Course:** UCAS Data Science, Fall 2026 | Team T07

## 1. Model purpose

**Research question:** Is baseline Clinical Dementia Rating (CDR) associated with subsequent cognitive performance in older adults, after accounting for age and baseline MMSE?

The intended stakeholder is a cognitive ageing research team considering whether baseline CDR should be retained as a candidate variable in future longitudinal studies. The model estimates an adjusted association; it is not designed or validated for clinical diagnosis, patient-level forecasting or treatment decisions.

## 2. Model specification

Multiple linear regression is fitted by ordinary least squares (OLS), using Python and `statsmodels.formula.api.ols`.

```text
MMSE_fu ~ CDR_base + Age_base + MMSE_base
```

The model includes an intercept. It uses 149 complete participant-level visit pairs. Baseline CDR is ordinal but entered numerically (0, 0.5, 1); this assumes a constant expected MMSE difference for equally spaced CDR levels, conditional on the other covariates. Coefficients are unstandardised.

- Primary outcome: next-visit MMSE.
- Primary explanatory variable: baseline CDR.
- Adjustment variables: baseline age and baseline MMSE.
- Null hypothesis: adjusted CDR coefficient = 0.
- Alternative hypothesis: adjusted CDR coefficient differs from 0; expected direction is negative.
- Inference: conventional, nonrobust OLS standard errors and two-sided 95% confidence intervals.

## 3. Evaluation design

All 149 observations are used to estimate the model and describe its in-sample fit. No training–test split, cross-validation, external validation or predictive accuracy assessment was performed for this revised analysis. The group summaries, Pearson and Spearman correlations, and adjusted partial correlation provide supporting descriptive evidence. The primary evidence is the adjusted CDR coefficient, its uncertainty and regression diagnostics.

## 4. Main results

| Term | Coefficient (β) | 95% CI | p-value |
|---|---:|---|---:|
| Intercept | 4.720 | −1.486 to 10.926 | 0.135 |
| Baseline CDR | −2.563 | −4.069 to −1.057 | 0.0009831 |
| Baseline age | 0.007 | −0.040 to 0.054 | 0.777 |
| Baseline MMSE | 0.813 | 0.648 to 0.979 | <0.001 |

| Statistic | Result |
|---|---:|
| Pearson r, unadjusted | −0.671 |
| Spearman ρ, unadjusted | −0.671 |
| Partial r, adjusting for age and baseline MMSE | −0.269 |
| In-sample R² | 0.667 |
| Adjusted R² | 0.660 |
| Overall F-statistic | F(3, 145) = 96.91 |
| VIF: CDR | 1.93 |
| VIF: age | 1.01 |
| VIF: baseline MMSE | 1.92 |
| Jarque–Bera p-value | 2.04 × 10⁻¹¹ |
| Cook's distance screening threshold | 4/149 ≈ 0.027 |

All reported model statistics above are from the saved outputs in the final analysis notebook; no new model fitting was performed to prepare this card. The partial correlation is reported descriptively: the notebook's residual-based Pearson p-value does not adjust the degrees of freedom for the two covariates, so the adjusted OLS coefficient is used as the primary inferential result.

## 5. Interpretation

At the same baseline age and MMSE, a one-unit higher baseline CDR is associated with a follow-up MMSE score approximately 2.56 points lower. A half-unit difference in CDR corresponds to approximately 1.28 points lower under the numeric-CDR model. The unadjusted relationship becomes weaker after adjustment but remains negative and meets the conventional OLS significance criterion. Baseline MMSE is positively associated with subsequent MMSE; an independent age association is not statistically significant in this specific adjusted model. This does not demonstrate that age is unrelated to cognition.

R² describes the proportion of observed variation explained by the model in the same sample used for estimation. It must not be interpreted as externally validated predictive accuracy. The coefficient is a conditional difference in follow-up scores between participants, not a rate of cognitive decline or a causal effect.

## 6. Diagnostics, limitations and failure cases

- Uneven residual dispersion suggests possible heteroscedasticity.
- Residuals depart from normality, particularly in the lower tail.
- Cook's distance identifies potentially influential observations, including one near 0.18. All 149 participants were retained.
- Low VIF values do not indicate substantial multicollinearity among model predictors.
- Treating CDR numerically may not capture different associations between its ordinal levels.
- MMSE is bounded at 0–30, and ceiling effects may affect model fit.
- The sample is relatively small and CDR groups are uneven; CDR 1 has only 13 participants.
- Follow-up duration, education, sex and other potential covariates were not modelled.
- No robust covariance estimator, categorical-CDR sensitivity model or influential-case refit is documented in the final notebook. Conventional confidence intervals and p-values must therefore be interpreted cautiously.
- No external validation or subgroup-specific reliability assessment was performed.

## 7. Supported use and next steps

The evidence supports retaining baseline CDR as a candidate factor for further longitudinal research, with additional checks of the adjusted association. Suggested next steps are HC3 robust standard errors, categorical CDR modelling, sensitivity checks for influential observations, inclusion of relevant covariates and visit intervals, and replication in an independent cohort. These are proposed analyses, not completed findings.

## 8. Analysis source

- `final code data.ipynb` (final revised CDR-focused notebook).
- See the [Data Card](Data_Card.md) for cohort construction and permitted use.
- See the project [README](../README.md) for execution and figure filenames.

**Software citation:** Seabold, S., & Perktold, J. (2010). Statsmodels: Econometric and statistical modeling with Python. *Proceedings of the 9th Python in Science Conference*, 92–96. https://doi.org/10.25080/Majora-92bf1922-011
