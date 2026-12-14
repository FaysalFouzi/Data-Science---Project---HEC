# Predictive Modelling of Hospital Stay Durations

A data-driven framework for Swiss healthcare: predicting whether a hospital stay will be long or short from Swiss Federal Statistical Office data.

**Course:** Data Science, Université de Lausanne (UNIL), 2025
**Team (Group X):** Anouk Beer, Vanessa Galbiati, Mirco Giombetti, Faysal Fouzi
**Date:** 20 December 2025

## Files

| File | Content |
|---|---|
| [`final_X.qmd`](final_X.qmd) | Full report with all the Python code (Quarto) |
| [`final_X.html`](final_X.html) | Rendered report: open it in a browser to read the analysis with charts (code folded) |
| [`Predictive_Modeling_of_Hospital_Stay_Durations_-_Group_X_-_PPT.pdf`](Predictive_Modeling_of_Hospital_Stay_Durations_-_Group_X_-_PPT.pdf) | Final presentation (14 slides) |
| [`su-f-14.04.01.02-ICD.zip`](su-f-14.04.01.02-ICD.zip) | Dataset (Swiss Federal Statistical Office), zipped |

To run the report, unzip the dataset next to `final_X.qmd` and render it with Quarto (Python: pandas, numpy, matplotlib, seaborn, scikit-learn).

## The question

In Switzerland, hospitals are paid per case under the SwissDRG system, so a stay that lasts longer than expected costs money (between CHF 450 and CHF 8,670 per additional day). We asked: **can we predict how long a hospital stay will last from the patient's age, the diagnosis and the year, and which of these matters most?**

The dataset is the Federal Statistical Office's hospitalisation statistics for 2014 to 2023: 317,429 rows, each giving, for one diagnosis (ICD-10 code), one age group and one year, the number of cases and the mean, median and standard deviation of the length of stay.

---

## Step 1. Describe the dataset (report section 3.1)

We loaded the file and profiled it: 11,573 ICD-10 codes, five age groups (0-14, 15-39, 40-69, 70+ and "Total"), case counts that are very skewed (median 7, maximum 56,926), and an average stay of 9.3 days. We found that 29.6% of the rows have no duration data at all, and that the three duration columns are always missing together.

## Step 2. Understand the missing data (section 3.2)

We checked when the duration is missing. The rule turned out to be exact: whenever a diagnosis has only 1 or 2 cases, the duration is hidden (100% missing); from 3 cases upwards it is always there (0% missing). This is a privacy rule of the Federal Statistical Office, so the data is "not missing at random" and cannot be filled in by imputation. We therefore removed the 93,967 rows with fewer than 3 cases.

## Step 3. Remove the "Total" rows (section 3.3)

The "Total" age group turned out to be the sum of the four real age groups: every one of its rows duplicates other rows. Keeping it would count patients twice, so we dropped it. This leaves 152,771 rows for the analysis.

## Step 4. Explore age and diagnosis (section 3.4)

Stays get longer with age: about 7.2 days for children against 10.5 days for patients aged 70 and over. The diagnosis matters even more: mental and behavioural disorders have the longest stays, while eye conditions or pregnancy have short ones. The number of cases has no link with the length of stay.

## Step 5. Look at the trend over time (section 3.5)

Between 2014 and 2023 the average stay fell in every age group, by 23% to 32% (the largest drop, -32%, for ages 15-39). Because time clearly matters, the model needs time variables.

## Step 6. Handle extreme values (section 3.6)

Most stays are short (84% last 1 to 14 days), but a few last more than 100 days. These are real cases, so we did not delete them: we capped them at the 99th percentile (winsorization) so they do not distort the model.

## Step 7. Build the features (section 3.7)

We defined the target as "long stay" = longer than the median of 5.6 days, which splits the data in two halves. We built six predictors:

| Type | Predictors |
|---|---|
| Age | Child (0-14), young adult (15-39), elderly (70+), compared with middle-aged (40-69) |
| Diagnosis | ICD-10 chapter (the letter of the code, 23 chapters) |
| Time | Post-COVID period (2020 onwards), year |

The number of cases was tested and left out, because its correlation with the length of stay is almost zero (r = 0.036).

## Step 8. Compare diagnoses (section 3.8)

The share of long stays varies enormously between ICD-10 chapters, from 0.5% to 98.8%. For example, 91.5% of mental disorder stays are long, against 55.7% for musculoskeletal conditions. This confirmed that the diagnosis chapter belongs in the model.

## Step 9. Train and test the model (section 3.9)

We trained a logistic regression, a simple model whose results can be read directly as odds ratios, on 75% of the data and tested it on the remaining 25% (38,193 rows).

| Result | Value |
|---|---|
| Accuracy | 71.4% (cross-validation 70.9% ± 1.4%) |
| AUC | 0.785 |
| Improvement over always guessing the majority class | +42.8% |
| Gain from adding the diagnosis chapter | +7.7 points of accuracy |
| Long stays correctly found | 13,287 (69.7% recall) |

The diagnosis is the strongest predictor: a mental disorder multiplies the odds of a long stay by 6.3. Age comes second: patients aged 70+ have 2.7 times the odds of middle-aged patients.

---

## Conclusion

Swiss public hospital statistics are good enough to predict long stays, even with privacy suppression and aggregated data. The diagnosis matters more than age, and stays have become shorter over the decade. The method (handling the privacy threshold, removing duplicate totals, capping extremes, and keeping the model interpretable) can be reused on other Swiss health data. Next steps would be richer clinical data (comorbidities, severity), more complex models such as gradient boosting, and validation on later years or other hospitals.

## Data source

Swiss Federal Statistical Office (FSO), hospital statistics by ICD-10 diagnosis, 2014-2023 (`su-f-14.04.01.02-ICD.csv`).
