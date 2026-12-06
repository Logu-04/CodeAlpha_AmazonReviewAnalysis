# CodeAlpha Data Analytics Internship - Amazon Review Analysis

Dataset: Amazon Fine Food Reviews (Kaggle, by SNAP). Random sample of 50,000 reviews from 568,454.

## Task 2: Exploratory Data Analysis
- Rating distribution, trends over time, review length analysis
- Hypothesis test: 1-star reviews are significantly longer than 5-star reviews (Mann-Whitney U, p < 0.05)
- Data issues: class imbalance, outliers, duplicates, partial year

## Questions explored
- How are ratings distributed across reviews?
- How has review volume changed over time?
- Do longer reviews tend to have lower ratings?
- Do unhappy customers write longer reviews than happy ones?
- Are there data quality issues to fix before further analysis?

## Approach
- Explored structure and data types (shape, info, describe)
- Cleaned the data: removed 24 duplicate reviews and 1 invalid helpfulness record, converted timestamps to dates, created review length and year columns
- Analyzed ratings, yearly trends and review length
- Tested a hypothesis with the Mann-Whitney U test (review length is skewed, so a non-parametric test fits)

## Key findings
- 64% of reviews are 5-star, and 1-star (9.0%) outnumbers 2-star (5.2%), so opinions are polarized
- Average rating fell from about 4.55 (2005) to about 4.14 (2012) while review volume grew
- Review length is right-skewed (median 56 words, mean 79.9, max 1,901)
- 1-star reviews are significantly longer than 5-star reviews (mean 85.1 vs 74.2 words, p < 0.05)
- 3-star reviews are the longest (about 94 words)
- Most reviews receive no helpfulness votes (median = 0)

## Data issues identified
- Class imbalance (64% 5-star), which can bias sentiment models
- Extreme outliers in review length
- Duplicates and an invalid helpfulness record (removed)
- 2012 is a partial year, and early years (2000-2003) have very few reviews
- Analysis uses a sample, not the full dataset

## Tools
Python, pandas, numpy, matplotlib, seaborn, scipy

## Files
- EDA_project.ipynb: full analysis notebook

## Dataset
https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews
