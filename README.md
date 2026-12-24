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

## Reproduce the analysis

Download `adult24csv.zip` (Sample Adult) and `adultinc24csv.zip` (Adult Income Imputation) from the CDC page above and place them in `data/` at the repository root. Install the R dependencies and run:

```r
install.packages(c("knitr", "survey", "mitools"))
knitr::purl("Regression2_Analysis.Rmd", output = tempfile(fileext = ".R")) |> source()
```

The [R Markdown source](Regression2_Analysis.Rmd) contains data preparation, descriptive analysis, survey-weighted modeling and internal validation. Set `NHIS_DATA_DIR` to use a different data directory and `REGRESSION2_OUTPUT` to redirect generated results.
