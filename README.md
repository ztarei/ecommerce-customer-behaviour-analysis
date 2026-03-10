# E-Commerce Customer Behaviour Analysis

> This is an end-to-end Python analytics project analysing customer spending, segmentation, churn risk, and discount optimisation to drive data-informed retention and revenue strategies.

---

## Executive Summary

This project analyses e-commerce customer behaviour across five analytical notebooks — from raw data cleaning through to actionable discount strategy recommendations. Using RFM segmentation, churn risk modelling, and price elasticity analysis, the project identifies which customers drive the most revenue, which are at risk of leaving, and how discounts should be deployed to maximise net revenue rather than simply gross spend.

Key outcomes include a customer segmentation framework, a churn risk classification system, and a customer-level discount recommendation engine — all built on a single behavioural dataset and ready to integrate into CRM or marketing automation workflows.

---

## Business Problem

E-commerce businesses often apply blanket discount strategies without understanding how different customers actually respond to price incentives. This creates two costly failure modes: discounting high-value customers who would have bought anyway (margin erosion), and not discounting at-risk customers who needed the nudge to stay (lost revenue).

This project addresses four core business questions:

1. Which customers generate the most revenue and why?
2. Which customers are showing early signs of churn, and what is the revenue at stake?
3. Do discounts actually increase spend, or do they just reduce margin?
4. What is the optimal discount rate per customer segment to maximise net revenue?

---

## Methodology

The project is structured across five sequential notebooks:

**Notebook 01 — Data Cleaning & Validation**
Standardised column names, handled missing values in `satisfaction_level` using fill with `"Unknown"`, validated age and rating ranges, and encoded boolean fields. Output: a clean, analysis-ready CSV.

**Notebook 02 — Exploratory Data Analysis**
Examined spend distributions, membership tier revenue contribution, satisfaction levels, purchase recency patterns, and the effect of discounts at a high level. Identified Gold members as the top revenue tier and flagged that discounts do not uniformly lift spend.

**Notebook 03 — Customer Segmentation (RFM)**
Built a Recency, Frequency, Monetary (RFM) scoring model to classify customers into five segments: Champions, Loyal Customers, At Risk, Potential, and Lost Customers. Quantified revenue contribution per segment.

**Notebook 04 — Loyalty & Churn Analysis**
Applied a rule-based churn risk classification (Active / Medium Risk / High Risk) based on days since last purchase. Cross-referenced churn risk with membership type and satisfaction level to identify priority retention targets.

**Notebook 05 — Price Sensitivity & Discount Optimisation**
Calculated segment-level discount uplift, estimated price elasticity across assumed discount rates, modelled net revenue curves to find the revenue-maximising discount per segment, computed discount efficiency ratios, and generated a customer-level discount recommendation output.

---

## Skills & Tools

| Category | Detail |
|---|---|
| **Language** | Python 3 |
| **Core Libraries** | pandas, numpy, matplotlib, seaborn |
| **Statistical Analysis** | scipy (t-tests, elasticity modelling) |
| **Segmentation** | RFM scoring, rule-based classification |
| **Optimisation** | Net revenue curve modelling, efficiency ratio analysis |
| **Environment** | Jupyter Notebooks |
| **Output Formats** | CSV (clean data, recommendations), PNG charts |

---

## Results & Business Recommendations

### Customer Segmentation
RFM analysis revealed that **Champions** and **Loyal Customers** account for the majority of revenue despite being a minority of the customer base — consistent with a Pareto distribution. **At Risk** and **Lost** segments represent a significant recoverable revenue opportunity if re-engaged early.

### Churn Risk
A meaningful proportion of customers, including high-spend individuals, fall into Medium and High churn risk categories based on purchase recency. High-value customers in the High Risk bucket are the single most important retention priority.

### Discount Effectiveness
Discounts do **not** uniformly increase spend across all segments. Champions and Loyal Customers show low price sensitivity — discounting them erodes margin without driving incremental behaviour. At Risk and Lost customers are the most price-responsive and represent the most ROI-efficient use of discount budget.

### Optimal Discount Policy

| Segment | Recommended Discount | Rationale |
|---|---|---|
| Champions (Active) | 0–5% | Already engaged; heavy discounting cheapens the brand |
| Champions (At Risk) | 10–15% | High-value win-back; strongly ROI positive |
| Loyal Customers | 5–10% | Sustain engagement without unnecessary margin erosion |
| Loyal Customers (High Risk) | 10–20% | Prevent defection of established customers |
| At Risk | 15–20% | Most price-sensitive segment; discounts drive measurable uplift |
| Potential | 10–15% | Incentivise repeat purchase to build loyalty |
| Lost Customers | 20–25% or none | Deep re-activation offer or deprioritise spend |

Discount efficiency ratios confirmed that for most segments, every £1 spent on discounts only returns meaningful uplift when targeted — blanket discount campaigns consistently destroy value in high-tier segments.

---

## Next Steps

The following analyses have been identified as high-value extensions to this project:

**Customer Lifetime Value (CLV) Projection** — Model forward-looking CLV by segment to enable more sophisticated acquisition and retention budget allocation. This would allow discount decisions to be weighted by long-term value, not just current spend.

**Predictive Churn Model** — Replace the rule-based churn classifier with a machine learning model (e.g. logistic regression or gradient boosting) using all available features. This would improve churn prediction accuracy and allow probability scoring at the individual customer level.

**Product & Category Analysis** — Investigate which product categories drive revenue, which are associated with high satisfaction, and which correlate with churn. This is currently a blind spot in the analysis and is essential for merchandising and inventory decisions.

**Channel Attribution** — Analyse customer acquisition source to determine which channels bring in the highest-value, lowest-churn customers. This would allow more efficient marketing spend allocation.

**Cohort & Time-Series Analysis** — Examine whether customer value, satisfaction, and churn risk are improving or worsening over time. Cohort analysis would reveal whether newer customers behave differently from older ones.

**A/B Test Discount Recommendations** — Validate the segment-level discount rates from Notebook 05 through controlled experiments before full deployment. Monitor discount efficiency ratios monthly and recalibrate if they fall below 1.0 for any segment.

---

## Repository Structure

| File | Description |
|---|---|
| `01_data_cleaning.ipynb` | Data cleaning and validation |
| `02_exploratory_analysis.ipynb` | Exploratory data analysis |
| `03_customer_segmentation.ipynb` | RFM customer segmentation |
| `04_loyalty_churn_analysis.ipynb` | Loyalty and churn risk analysis |
| `05_price_sensitivity_discount_optimization.ipynb` | Price sensitivity and discount optimisation |
| `ecommerce_customer_behavior_clean.csv` | Clean dataset generated by notebook 01 |
| `discount_recommendations.csv` | Customer-level discount recommendations generated by notebook 05 |
| `README.md` | Project documentation |

---

## Data Source

The dataset used in this project is publicly available on Kaggle:

**[E-Commerce Customer Behavior Dataset](https://www.kaggle.com/datasets/uom190346a/e-commerce-customer-behavior-dataset)** — Kaggle

Contains customer-level records with fields including demographics, membership type, purchase frequency, total spend, satisfaction level, discount usage, and days since last purchase.

---

*Analysis conducted on the E-Commerce Customer Behavior dataset sourced from Kaggle. All monetary values in USD.*
