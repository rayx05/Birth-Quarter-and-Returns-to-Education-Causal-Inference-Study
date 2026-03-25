# Birth Quarter and Returns to Education — Causal Inference Study

Estimating the causal effect of education on earnings using birth quarter 
as an instrumental variable, applied to a 329,509-record census dataset.

## Research Question

Does education causally increase earnings — and by how much? Standard OLS 
estimates are biased by ability and selection. This study uses quarter of 
birth as an instrument to isolate exogenous variation in education levels 
and produce unbiased causal estimates.

## Dataset

- **Source:** U.S. Census data
- **Size:** 329,509 individuals born 1930–1939
- **Variables:** Years of education, log wage, quarter of birth, year of 
birth, state of residence, marital status, metropolitan area status, 
race, region

## Methods

**Exploratory Analysis**
- Documented a consistent seasonal pattern: individuals born in Q1 
  receive less education on average than those born in Q4 of the 
  prior year — Q1 birth predicts lower education in 100% of cohorts
- Visualized quarter-over-quarter change in average education across 
  40 year-quarter cohorts

**OLS Regression**
- Regressed years of education on quarter of birth dummies, 
  controlling for centered year of birth
- Q1 birth associated with −0.148 fewer years of education 
  (p < 0.01) relative to Q4

**Two-Stage Least Squares (2SLS)**
- Stage 1: Instrumented years of education using quarter of birth, 
  year of birth fixed effects, and state fixed effects
- Stage 2: Estimated causal effect of instrumented education on 
  log wages, controlling for metropolitan area, marital status, 
  race, and region

## Key Results

| Model | Return to Education (log wage) |
|---|---|
| OLS (baseline) | 0.067*** |
| TSLS (baseline) | 0.104*** |
| OLS (full controls) | 0.063*** |
| TSLS (full controls) | 0.096*** |

TSLS estimates consistently exceed OLS estimates — consistent with 
downward ability bias in OLS. Each additional year of education 
increases earnings by approximately 9.6–10.4% after controlling 
for endogeneity.

## Tools

R, regression modeling, instrumental variables, fixed effects, 
data visualization

## How to View

Open the presentation PDF in this repository for full methodology, 
visualizations, and regression output tables.
