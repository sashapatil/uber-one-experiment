# Uber One Student: Testing a 30-Day Free Trial

A randomized experiment analysis of whether offering a 30-day free trial of
Uber One to students increases paid subscriptions at day 60, and whether the
offer pays for itself.

**GB 740 Final Project, Team 4**
Ndinda Kasyoka, Sasha Patil, Yulin Zhu, Lihao Zu

## Question
Does offering students a free trial increase paid subscriptions, and is the
effect large enough to cover the cost of the trial?

## Key findings
- [One-line result: effect of the offer, in percentage points]
- [One-line result: break-even and net value per student offered]
- [One-line result: any differences by age or gender]

## What's in this repo
| File | Description |
|------|-------------|
| `GB_740_Final_Project.ipynb` | Full analysis; reproduces every table and figure in the report |
| `report/` | Final project report (PDF) |
| `data/` | [Dataset, or instructions for getting it] |

## Methods
- Covariate balance checks between treatment and control
- Intent-to-treat effect on day-60 paid subscription (OLS, robust HC1 standard errors)
- Models with and without controls for age and gender
- Treatment-by-gender and treatment-by-age interaction effects
- Take-up and compliance analysis, including the effect for students who started the trial
- Break-even and net value per student offered

## How to run
1. Open the notebook in Google Colab.
2. Run the setup cell.
3. Upload `team_04_data.csv` when prompted.
4. Run the remaining cells in order.

## Tools
Python, pandas, NumPy, SciPy, statsmodels, matplotlib
