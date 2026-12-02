# Survey Weighting and Nonresponse Bias in R

## Question
A survey over-represents some groups, and people who use the service are likelier to answer. How far off is the raw estimate, how much do post-stratification and raking fix, and what bias is left?

## Key findings
*(Fill in from your own run — see `reports/report.qmd`.)*

## What is in it
- Synthetic population of 200,000 adults with a known outcome rate (mobile-money use)
- Biased sampling: response depends on age, education, region and, in part, on the outcome itself
- Messy raw survey export: duplicates, label variants, missing education, unusable outcomes, with a cleaning log
- Post-stratification, raking (iterative proportional fitting) and weight trimming, written from scratch
- Diagnostics: margin match, weight range, Kish design effect and effective sample size
- Bootstrap intervals checked against the known truth
- 200-sample simulation study of bias, RMSE and coverage, and a sweep of how outcome-dependent response limits what weighting can fix

## Tools
R, dplyr, tibble, tidyr, Quarto.

## Reproduce
```r
install.packages(c("dplyr", "tibble", "tidyr", "knitr"))
source("R/00_simulate_data.R"); source("R/01_clean_explore.R")
source("R/02_weights.R"); source("R/03_simulation_study.R")
# then render reports/report.qmd
```

## Project structure
```
R/            functions and numbered scripts 00-03
data/raw/     simulated survey responses
data/clean/   population, cleaned data and results (.rds)
reports/      report.qmd
```

## Limitations
Simulated data; weighting corrects only observed imbalance; intervals use an approximate variance.
