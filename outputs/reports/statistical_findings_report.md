
# E-commerce Customer Behavior Statistical Analysis

## 1. Executive Summary

This project analyzes historical e-commerce transaction data
from the UCI Online Retail dataset.

The analysis includes data cleaning, descriptive statistics,
purchase behavior, outlier detection, correlation analysis,
normality assessment, five business hypotheses,
confidence intervals, A/B testing simulation and regression.

## 2. Dataset Overview

- Cleaned sales lines: 524,878
- Invoices: 19,960
- Identified customers: 4,338
- Total revenue: GBP 10,642,110.80

## 3. Descriptive Statistics

- Average invoice value: GBP 533.17
- Median invoice value: GBP 303.30
- Revenue standard deviation: GBP 1,780.41
- Revenue skewness: 51.078
- Revenue excess kurtosis: 4236.633

## 4. Customer Behavior

- Average customer spending: GBP 2,048.69
- Repeat customer percentage: 65.58%

## 5. Outlier Analysis

- IQR-flagged invoices: 1,811
- Z-score-flagged invoices: 136
- Modified Z-score-flagged invoices: 1,528

Outlier flags were treated as investigation indicators,
not automatic reasons for deletion.

## 6. Normality Assessment

- Shapiro-Wilk p-value: 6.19712e-84
- D'Agostino p-value: 0

These tests assess raw invoice revenue, not regression
residual normality. Their results must be interpreted
alongside visual diagnostics and sample size.

## 7. Hypothesis Testing

| Hypothesis                     | Test                 |    Statistic |     P_value | Significant_0.05   |   FDR_Adjusted_P | FDR_Significant   |
|:-------------------------------|:---------------------|-------------:|------------:|:-------------------|-----------------:|:------------------|
| UK vs non-UK AOV               | Welch t-test         | -8.2942      | 1.79844e-16 | True               |      4.4961e-16  | True              |
| Weekend vs weekday order value | Mann-Whitney U       |  1.80456e+07 | 2.47283e-09 | True               |      4.12138e-09 | True              |
| Repeat vs one-time AOV         | Welch t-test         |  0.159605    | 0.873204    | False              |      0.968714    | False             |
| Product count vs revenue       | Spearman correlation |  0.553743    | 0           | True               |      0           | True              |
| Region vs repeat status        | Chi-square           |  0.00153829  | 0.968714    | False              |      0.968714    | False             |

## 8. Confidence Intervals

- Mean invoice revenue 95% t interval:
  [508.47, 557.87]

- Bootstrap mean invoice revenue 95% interval:
  [510.50, 559.51]

- UK minus non-UK mean invoice revenue bootstrap interval:
  [-430.99, -268.85]

## 9. A/B Testing Simulation

- Control conversion rate: 0.1774
- Treatment conversion rate: 0.2042
- Absolute lift: 0.0268
- Relative lift: 15.11%
- Z-statistic: 3.4103
- P-value: 0.000649006
- Conversion difference 95% CI: [0.0114, 0.0422]
- Estimated sample size per group for the separate
  18%-to-20% target experiment: 6036

These are simulated experiment results, not historical
results from the UCI dataset.

## 10. Regression Analysis

|                            |   Coefficient |     P_Value |   CI_Lower |     CI_Upper | Significant_0.05   |
|:---------------------------|--------------:|------------:|-----------:|-------------:|:-------------------|
| Intercept                  |   -0.495684   | 2.3828e-101 | -0.54114   | -0.450229    | True               |
| np.log1p(TotalQuantity)    |    0.911821   | 0           |  0.905745  |  0.917897    | True               |
| np.log1p(UniqueProducts)   |    0.0336502  | 5.37488e-23 |  0.026971  |  0.0403294   | True               |
| np.log1p(AverageUnitPrice) |    1.0296     | 0           |  1.01636   |  1.04284     | True               |
| OrderHour                  |   -0.0026979  | 0.00325661  | -0.004495  | -0.000900812 | True               |
| IsWeekend                  |   -0.00989561 | 0.116049    | -0.0222368 |  0.00244554  | False              |
| IsUK                       |    0.137537   | 2.38961e-58 |  0.120798  |  0.154276    | True               |

- R-squared: 0.9393
- MAE on log revenue: 0.2221
- RMSE on log revenue: 0.2970

The model is exploratory and uses in-sample evaluation.
The predictors are closely related to the construction
of invoice revenue. Coefficients should not be interpreted
as causal effects.

## 11. Business Interpretation

1. Use average and median invoice values together when
   evaluating customer spending.
2. Investigate extreme transactions before excluding them.
3. Use country and customer-level analysis to identify
   potential segmentation opportunities.
4. Use adjusted p-values when testing multiple hypotheses.
5. Evaluate experiment effect size and financial impact,
   not just statistical significance.
6. Validate assumptions and model diagnostics before
   using results to make business decisions.

## 12. Limitations

- The dataset is historical and covers 2010-2011.
- It represents a UK-based online retailer, not all e-commerce.
- Missing customer identifiers limit customer-level coverage.
- Revenue is not profit; cost and margin information is unavailable.
- The dataset contains no randomized checkout experiment.
- The A/B test is a simulation.
- Observational relationships do not establish causality.
- Regression metrics are in-sample.

## 13. Conclusion

This project demonstrates a complete statistical analysis
workflow, from transaction-level cleaning through statistical
inference, experimentation, regression and business reporting.

All statistical conclusions should be evaluated in the context
of data quality, assumptions, uncertainty and business relevance.
