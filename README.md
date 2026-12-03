# ADA FP6: Final Project Code

## Project Description
This repository contains the R Markdown analysis code and documentation for 
examining the association between insufficient sleep and persistent feelings of 
sadness or hopelessness among U.S. high school students using data from the 2025 
CDC Youth Risk Behavior Survey (YRBS), adjusting for age, sex, grade level, and 
race/ethnicity.

## Files Included
- `XXH2025_YRBS_Data.dat`: 2025 CDC YRBS fixed-width survey dataset (place in 
the same directory as the `.Rmd` file, or update the path in `read_fwf()`)
- `ADAFinalProjectCode.Rmd`: R Markdown file containing data import, re-coding, 
descriptive summaries, and unweighted and survey-weighted logistic regression 
models
- `README.md`: Project overview and instructions for running the analysis

## What the Code Does
- Loads required R packages (`readr`, `dplyr`, `broom`, `survey`)
- Reads selected variables (`age`, `sex`, `grade`, `Q26`, `Q83`, `QN26`, 
`QN83`, `weight`, `stratum`, `psu`, `raceeth`) from `XXH2025_YRBS_Data.dat` 
using `read_fwf()`
- Recodes derived variables into binary indicators (`sad_hopeless` and 
`insufficient_sleep`) and filters out missing outcome/exposure values
- Generates descriptive summaries and converts covariates (`age`, `sex`, 
`grade`, `raceeth`) to factors
- Fits unweighted crude and covariate-adjusted logistic regression models 
(`glm()`) and computes odds ratios and 95% confidence intervals
- Prepares survey design variables (`weight`, `stratum`, `psu`), defines a 
`svydesign()` object, and fits survey-weighted crude and covariate-adjusted 
logistic regression models (`svyglm()`) with odds ratios and 95% confidence 
intervals
- Tests all relevant assumptions
- Generates figures and tables portraying demographic information, model test
results, and assumption test results. 

## How to Run the Code
1. Download or clone this repository to your computer.
2. Ensure `XXH2025_YRBS_Data.dat` is placed in the same folder as 
`ADAFinalProjectCode.Rmd` (or update the file path in `read_fwf()` if stored 
elsewhere).
3. Install the required R packages if not already installed: 
`install.packages(c("readr", "dplyr", "broom", "survey"))`.
4. Open `ADAFinalProjectCode.Rmd` in RStudio and run the chunks or knit the 
document.

## Author
- **Name:** Halima Larhdiri
- **Course:** Advanced Data Analysis
- **Date:** December 2026