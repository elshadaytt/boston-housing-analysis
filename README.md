# Boston Housing Analysis

Business analytics project using Python to identify which factors drive home values in Boston and to recommend building sites for David Weekly Homes' expansion into the urban housing market.

## Business Question
Which urban neighborhoods possess the optimal combination of high median income and low nitric oxide levels to maximize home value for David Weekley's builds?

## Approach
- Cleaned and analyzed 519 Boston housing records
- Ran correlation analysis and multiple regression to measure how each factor affects home value
- Built a custom site-sourcing model that ranks neighborhoods
- Presented recommended building sites and strategy to the client

## Key Findings

**Pollution and socioeconomic status are linked.**
- NOX and LSTAT have a correlation of 0.59 (p < 0.001), and NOX alone explains about 35% of the variation in LSTAT (R² = 0.348). Neighborhoods with higher nitric oxide levels tend to have more lower-status residents.
**Data quality problems were material.**
- Cleaning reduced 519 records to 496 by removing 13 duplicates and 10 records with missing home values. It also corrected 10 impossible negative NOX readings and standardized inconsistent river-location labels.
**Site scoring model.**
- We built an Ideal Site Score combining affluence and air quality, and flagged "Prime Target Neighborhoods" as those in the best 25% for both. We also built a regression-weighted score across six predictors (NOX, LSTAT, RM, CRIM, TAX, PTRATIO) to rank neighborhoods.

## Tools
Python (pandas, matplotlib, seaborn)

## Files
## Files
- [group_project_notebook.py](group_project_notebook.py): full analysis code
- [boston_DAmodified.csv](boston_DAmodified.csv): raw dataset
## Author
Group Project by Richele Allen, Tryston Anderson, Tracy Nguyen and Elshaday Teferi | [LinkedIn](https://www.linkedin.com/in/elshaday-teferi)
