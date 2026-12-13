# Why do people cancel Netflix? (Zotflix)

A team marketing analytics project for **BANA 205: Foundations of Marketing** (UC Irvine, MS in Business Analytics, Fall 2026, Team 6 "Zotflix").

## The business question

Netflix keeps raising prices and has cracked down on password sharing. **What actually pushes subscribers to cancel, and which kinds of customers are most at risk?**

## Data

- **Our own survey** (Oct–Nov 2026) of 97 people: 68 current subscribers, 18 who cancelled and 11 who never subscribed: price satisfaction, why they joined, how likely they are to cancel, age, gender, how long they have subscribed.
- **App store reviews** of Netflix (Apple and Google), tagged by theme (pricing, content, account) and sentiment: `App_Reviews.xlsx`.

The raw survey answers are **not** included here, to protect the people who answered.

## What we did

- **Logistic regression** to find what predicts saying "I'm likely to cancel" if (a) Netflix charges a password-sharing fee, or (b) a favorite show leaves. We report odds ratios, p-values and confidence intervals.
- **Spearman correlations** to see which attitudes move together.
- **K-means clustering** to group subscribers into segments, choosing the number of groups with the silhouette score.

## Key findings

![Odds ratios from logistic regression: price dissatisfaction raises the odds of cancelling about 2.6-2.8 times](chart_odds_of_cancelling.png)

*What raises the odds of cancelling (logistic regression, 68 current subscribers; red = statistically significant).*

- **Poor value for price is the strongest cancellation driver.** Each 1-point drop in price satisfaction raises the odds of cancelling by about **2.6–2.8 times**.
- **Sharing matters:** 68% of subscribers would likely cancel if sharing cost extra. People who joined because family or friends use Netflix had **3.7 times** the odds of leaving over a sharing fee, while people who joined for one specific show were far less bothered.
- **Price and content add up:** 29% would cancel if their favourite show left, rising to 52% among those already unhappy with the price.
- Subscribers fall into **3 clear segments** with different reasons to stay, which call for different retention offers.
- We turned these into **retention recommendations** for Netflix.

## Files

| File | What it is |
|---|---|
| `Marketing_Final_Project.ipynb` | Python code: logistic regression, correlations, k-means |
| `App_Reviews.xlsx` | Netflix app reviews coded by theme and sentiment |

## Tools

Python · pandas · statsmodels · scikit-learn · SciPy · Excel

## Team

Crescent Zhang · Evan Lerman · Khushboo Sinha · Wendy Gonzalez. My role: **Data & Analysis Lead.** I presented the survey, data cleaning and what drives cancelling.
