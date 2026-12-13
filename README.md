# Canadian Fuel Consumption Analysis

A comprehensive statistical analysis of the factors associated with vehicle fuel consumption in Canada using the 2025 Fuel Consumption Ratings dataset published by Natural Resources Canada (NRCan).

## 1. Project Overview

Vehicle fuel consumption has important economic and environmental implications for consumers, manufacturers, and policymakers. Understanding the characteristics associated with fuel consumption can support more informed vehicle comparisons and provide insights into differences in fuel efficiency.

This project applies regression analysis to investigate the relationships between vehicle characteristics and combined fuel consumption. The analysis emphasizes statistical inference, model adequacy, hypothesis testing, model selection, and practical interpretation.

**Research question:**

To what extent are engine characteristics, vehicle class, transmission type, and fuel type associated with the combined fuel consumption of 2025 model-year vehicles in Canada?

## 2. Dataset

The dataset is publicly available through the Government of Canada's Open Government Portal and is published by Natural Resources Canada.

| Characteristic | Description |
|---|---|
| Source | Natural Resources Canada (NRCan) |
| Dataset | 2025 Fuel Consumption Ratings |
| Observations | 701 vehicle configurations |
| Original variables | 15 |
| Distinct make-model combinations | 600 |
| Model year | 2025 |
| Geographical coverage | Canada |
| Data structure | Cross-sectional |
| File format | CSV |

**Official dataset:** [2025 Fuel Consumption Ratings](https://open.canada.ca/data/en/dataset/98f1a129-f628-4ce4-b24d-6f16bf24dd64/resource/d589f2bc-9a85-4f65-be2f-20f17debfcb1)

### Response Variable

- Combined fuel consumption (L/100 km)

### Explanatory Variables

- Engine size (L)
- Number of cylinders
- Vehicle class
- Transmission type
- Fuel type

The dataset contains standardized fuel consumption ratings rather than actual on-road fuel consumption measurements.

## 3. Research Objectives

- Examine the distribution and variability of vehicle fuel consumption.
- Investigate the relationships between engine characteristics and fuel consumption.
- Assess conditional differences across vehicle classes, transmission types, and fuel types.
- Develop and compare alternative regression model specifications.
- Evaluate regression assumptions and identify potential statistical issues.
- Investigate appropriate remedial measures and assess the robustness of the findings.
- Estimate fuel consumption and quantify the uncertainty associated with model estimates.

## 4. Methodology

### Data Preparation and Exploratory Analysis

- Data quality assessment
- Missing value and duplicate record analysis
- Variable selection and transformation
- Categorical variable encoding
- Descriptive statistics
- Distribution analysis
- Correlation analysis
- Visualization of numerical and categorical relationships

### Regression Modeling

- Simple linear regression
- Multiple linear regression
- Polynomial regression
- Ordinary least squares (OLS)
- Weighted least squares (WLS)
- Logarithmic response transformation

### Statistical Inference

- Individual coefficient t-tests
- Overall F-tests
- Partial F-tests
- Robust Wald hypothesis tests
- Confidence interval estimation
- HC3 heteroscedasticity-robust standard errors
- Cluster-robust standard errors

### Model Diagnostics

- Residual analysis
- Normal Q-Q plots
- Scale-location plots
- Shapiro-Wilk normality tests
- Breusch-Pagan heteroscedasticity tests
- Variance inflation factors (VIF and GVIF)
- Studentized residuals
- Leverage analysis
- Cook's distance
- Sensitivity analysis of influential observations
- Assessment of potential within-group dependence

### Model Comparison and Selection

Candidate models are evaluated using:

- R-squared
- Adjusted R-squared
- Residual standard error
- Sum of squared errors (SSE)
- Root mean squared error (RMSE)
- Mean absolute error (MAE)
- Akaike information criterion (AIC)
- Bayesian information criterion (BIC)
- Statistical significance
- Diagnostic adequacy
- Sensitivity to influential observations
- Practical interpretability

## 5. Final Model

The selected model is a polynomial multiple linear regression model estimated using ordinary least squares.

The specification includes:

- Centered engine size and its quadratic term
- Centered cylinder count and its quadratic term
- Vehicle class
- Transmission type
- Fuel type

Cluster-robust standard errors are used for statistical inference, with observations clustered according to their make-model combinations to account for heteroscedasticity and potential within-group error dependence.

All 701 vehicle configurations are retained in the final model.

### Model Results

| Metric | Simple Linear Regression | Multiple Linear Regression | Final Polynomial Model |
|---|---:|---:|---:|
| R-squared | 0.5968 | 0.7715 | 0.7773 |
| Adjusted R-squared | 0.5962 | 0.7645 | 0.7698 |
| Residual standard error | 1.7879 | 1.3655 | 1.3501 |
| Regression coefficients | 2 | 22 | 24 |
| Observations | 701 | 701 | 701 |

The final model explains approximately **77.73% of the observed variability in combined fuel consumption**.

These statistics describe in-sample model fit rather than independently validated predictive performance.

## 6. Key Findings

- Engine size alone explains approximately 59.7% of the observed variability in combined fuel consumption.
- Engine size and cylinder count exhibit substantial multicollinearity, but both provide additional explanatory information.
- The joint inclusion of quadratic terms is supported by conventional and robust hypothesis tests.
- The estimated conditional association between engine size and fuel consumption decreases as engine displacement increases.
- Estimated differences in fuel consumption associated with cylinder count become larger at higher cylinder counts.
- Standard pickup trucks are associated with approximately 2.30 L/100 km higher fuel consumption than compact vehicles, holding other modeled characteristics constant.
- Continuously variable transmissions are associated with approximately 2.25 L/100 km lower fuel consumption than conventional automatic transmissions, holding other modeled characteristics constant.
- Logarithmic transformation does not resolve the identified heteroscedasticity.
- Weighted least squares provides modest improvements in residual variance consistency but limited overall diagnostic improvement.
- Sensitivity analyses support retaining the complete dataset rather than automatically removing influential observations.

## 7. Repository Structure

```
Canadian-Fuel-Consumption-Analysis/
├── data/
│   └── fuel_consumption_2025.csv
├── report.Rmd
├── report.pdf
├── README.md
└── .gitignore
```

| File | Description |
|---|---|
| `data/fuel_consumption_2025.csv` | Original fuel consumption dataset |
| `report.Rmd` | Complete reproducible statistical analysis and report source |
| `report.pdf` | Final rendered statistical report |
| `README.md` | Project documentation |
| `.gitignore` | Git exclusion rules |

## 8. Technologies and Tools

- R
- R Markdown
- Tidyverse
- ggplot2
- car
- lmtest
- sandwich
- broom
- knitr
- Pandoc
- LaTeX / TinyTeX
- Git and GitHub

## 9. Reproducing the Analysis

### Prerequisites

Ensure that the following software is installed:

- R
- Pandoc
- A LaTeX distribution, such as TinyTeX
- Git (optional, for cloning the repository)

### Step 1: Clone the Repository

```bash
git clone https://github.com/Laalahmi/Canadian-Fuel-Consumption-Analysis.git

cd Canadian-Fuel-Consumption-Analysis
```

### Step 2: Install the Required R Packages

Run the following command in the R console:

```r
install.packages(c(
  "rmarkdown",
  "knitr",
  "tidyverse",
  "car",
  "lmtest",
  "sandwich",
  "broom",
  "tinytex"
))
```

If a LaTeX distribution is not already installed, install TinyTeX:

```r
tinytex::install_tinytex()
```

### Step 3: Verify the Dataset

Ensure that the dataset is available at:

```
data/fuel_consumption_2025.csv
```

If necessary, download the original dataset from the official source and rename it accordingly.

### Step 4: Generate the Report

From the repository root directory, run:

```bash
Rscript -e "rmarkdown::render('report.Rmd')"
```

Alternatively, open `report.Rmd` in RStudio and select **Knit to PDF**.

The analysis generates the statistical tables, figures, regression results, diagnostic plots, and final PDF report.

## 10. Study Limitations

- The observational nature of the dataset prevents causal conclusions.
- The analysis is restricted to the 2025 model year.
- Standardized fuel consumption ratings may differ from actual driving conditions.
- Important characteristics, such as vehicle weight, aerodynamics, and detailed powertrain specifications, are not explicitly included.
- Some vehicle categories and engine configurations have limited representation.
- Multicollinearity remains between engine-related predictors.
- Cluster-robust inference addresses certain covariance-related issues but does not eliminate all model limitations.
- Prediction examples are illustrative and do not constitute independent out-of-sample validation.

## 11. Academic Context

This project was developed as part of the Regression Models course in the Master of Data Science program at Memorial University of Newfoundland.

- **Institution:** Memorial University of Newfoundland
- **Program:** Master of Data Science
- **Course:** DSCI 6619 / STAT 6519 — Regression Models
- **Semester:** Fall 2026

## 12. Author

**Mohammed Laalahmi**

Master of Data Science  
Memorial University of Newfoundland, Canada

GitHub: [Laalahmi](https://github.com/Laalahmi)

## 13. References and Data Attribution

The dataset is provided by Natural Resources Canada through the Government of Canada's Open Government Portal.

The complete academic references, statistical methodology, mathematical formulations, results, and interpretations are available in the final [project report](report.pdf).