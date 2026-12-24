# Cost-Related Unmet Medical Needs Among U.S. Adults

An individual NYU Linear Regression II project using **32,308 adults** from the 2024 National Health Interview Survey (NHIS). I estimated the prevalence of going without needed medical care because of cost, examined associated factors, and tested how well a model could identify groups with more reported unmet need.

| Measure | Result |
| --- | --- |
| Survey-weighted prevalence | **7.4%** (95% CI 7.0%–7.8%) |
| Adjusted odds ratio, uninsured vs. insured | **4.58** (95% CI 3.89–5.40) |
| Held-out AUROC, demographics only vs. full predictor set | **0.639 → 0.767** |
| Share of reported cases in the higher-score group | **53.5%**, in a group representing 19.8% of adults after weighting |

The analysis used survey-weighted logistic regression, pooled estimates across ten income imputations, and five-fold cross-validation grouped by survey cluster. The odds ratios describe adjusted associations in a cross-sectional survey. Using the model for outreach would require validation in the population being served.

- [Full report and appendices](report.pdf)
- [CDC 2024 NHIS data and documentation](https://www.cdc.gov/nchs/nhis/documentation/2024-nhis.html)

This repository is a report and methods portfolio. The original analysis script is not included.
