
# Automotive Fuel Efficiency Analysis

## Project Overview

A statistical analysis of 2025 automotive data using R to explore the relationships between vehicle characteristics, pricing, and fuel efficiency.

Originally developed as an academic statistics project at Sewanee: The University of the South.

## Objectives

- Explore distributions and identify outliers.
- Estimate average highway fuel efficiency using bootstrap sampling.
- Examine relationships between vehicle characteristics.
- Apply statistical hypothesis testing.
- Develop and compare linear regression models.

## Dataset

The Cars2025 dataset from the Lock5Data R package contains:

- 107 vehicle observations
- 21 variables
- Vehicle pricing
- Fuel tank capacity
- City and highway fuel efficiency
- Vehicle weight, size, and type

## Tools & Technologies

- R
- RStudio
- R Markdown
- Lock5Data
- Statistical modeling
- Data visualization

## Statistical Methods

- Exploratory data analysis
- Boxplots and histograms
- Interquartile range and outlier detection
- Bootstrap confidence intervals
- Chi-square tests of independence
- Analysis of variance (ANOVA)
- Simple linear regression
- Multiple linear regression

## Key Findings

- Estimated average highway fuel efficiency was approximately 33.86 MPG.
- The 95% bootstrap confidence interval ranged from 32.49 to 35.21 MPG.
- Fuel tank capacity demonstrated a negative linear relationship with highway fuel efficiency.
- Vehicle size and vehicle type demonstrated a statistically significant association.
- Vehicle weight and city MPG were statistically significant predictors in the multiple regression model.

## Model Comparison

| Model | Explanatory Variables | R-squared |
|---|---|---:|
| Simple Linear Regression | Fuel Capacity | 0.5042 |
| Multiple Linear Regression | Fuel Capacity, Weight, City MPG | 0.7649 |

The multiple regression model explained 76.49% of the observed variability in highway fuel efficiency, compared to 50.42% for the simple regression model.

Including vehicle weight and city MPG increased the proportion of explained variability by 26.07 percentage points.

## Limitations

- Models were evaluated using their fit to the observed dataset rather than independent test data.
- The ANOVA equal variance assumption was not satisfied.
- Statistical associations do not necessarily establish causation.

## Repository Contents

| File | Description |
|---|---|
| [analysis R code.Rmd](analysis%20R%20code.Rmd) | R source code and statistical analysis |
| [Project Report-3.pdf](Project%20ReportAA.pdf) | Project results, visualizations, and interpretations |
| README.md | Project documentation |


**Note:** If the PDF report does not preview within GitHub, select the download option to view the complete report in your preferred PDF reader.


## How to Run

Install the required R packages:

```r
install.packages(c("Lock5Data", "rmarkdown"))
```

Open `analysis R code.Rmd` in RStudio and select Knit to HTML to reproduce the analysis.

Alternatively, view the project report for a summary of the statistical methods, visualizations, and findings.

## Data Source

Cars2025 dataset, provided through the Lock5Data R package.

## Author

**Ansley Alexander**

Bachelor of Science in Computer Science — Expected May 2027

Sewanee: The University of the South

Interests: Business Analytics, Sports Analytics, Statistical Modeling, and Data Visualization

[GitHub Profile](https://github.com/AnsAlexander)
