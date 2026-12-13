# Why do people cancel Netflix? (Zotflix)

A team marketing analytics project for **BANA 205: Foundations of Marketing** (UC Irvine, MS in Business Analytics, Fall 2026, Team 6 "Zotflix").

## The business question

Netflix keeps raising prices and has cracked down on password sharing. **What actually pushes subscribers to cancel, and which kinds of customers are most at risk?**

## Data

- **Our own survey** of 97 current and former Netflix subscribers: price satisfaction, why they joined, how likely they are to cancel, age, gender, how long they have subscribed.
- **App store reviews** of Netflix (Apple and Google), tagged by theme (pricing, content, account) and sentiment: `App_Reviews.xlsx`.

The raw survey answers are **not** included here, to protect the people who answered.

## What we did

- **Logistic regression** to find what predicts saying "I'm likely to cancel" if (a) Netflix charges a password-sharing fee, or (b) a favorite show leaves. We report odds ratios, p-values and confidence intervals.
- **Spearman correlations** to see which attitudes move together.
- **K-means clustering** to group subscribers into segments, choosing the number of groups with the silhouette score.

## Key findings

- **Poor value for price is the strongest cancellation driver.** Each 1-point drop in price satisfaction raises the odds of cancelling by about **2.6 times**.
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

Crescent Zhang · Evan Lerman · Khushboo Sinha · Wendy Gonzalez. My role: **Data & Analysis Lead.**
