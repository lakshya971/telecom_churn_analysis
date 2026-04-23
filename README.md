# Telecom Customer Churn Analysis

A complete exploratory data analysis and business-focused churn study on a telecom customer dataset. This project investigates which customer attributes and service choices are most strongly associated with churn, and translates those findings into retention-oriented business recommendations.

---

## Overview

Customer churn is one of the most important business problems for subscription-based companies. In this project, I analyzed a telecom churn dataset to identify the major behavioral and service-related factors influencing churn.

The notebook focuses on:
- understanding churn distribution
- comparing churn across customer segments
- analyzing service adoption patterns
- identifying high-risk churn groups
- deriving business recommendations from visual and categorical analysis

---

## Objective

The main objective of this project is to answer:

- Which customer groups are more likely to churn?
- Which telecom services are linked with lower retention?
- Which features appear to be the strongest churn drivers?
- What actionable business strategies can reduce churn?

---

## Dataset Features Used

The analysis includes customer and service-related variables such as:

- `Churn`
- `SeniorCitizen`
- `PhoneService`
- `MultipleLines`
- `InternetService`
- `OnlineSecurity`
- `OnlineBackup`
- `DeviceProtection`
- `TechSupport`
- `StreamingTV`
- `StreamingMovies`

---

## Key Analysis Performed

### 1. Churn Distribution
Initial count-based and percentage-based analysis was performed to understand the overall churn imbalance in the dataset.

### 2. Senior Citizen vs Churn
A normalized stacked bar chart was used to compare churn percentage across senior and non-senior customers.

### 3. Service-wise Churn Comparison
Countplots and grouped visualizations were created for major telecom services to compare churn behavior across categories.

### 4. Multi-plot Service Dashboard
Subplots were generated for the following features:
- PhoneService
- MultipleLines
- InternetService
- OnlineSecurity
- OnlineBackup
- DeviceProtection
- TechSupport
- StreamingTV
- StreamingMovies

This allowed feature-by-feature comparison of churn patterns in one visual dashboard.

---

## Major Insights

- **Internet service is the strongest churn driver**, with fiber optic customers showing the highest churn.
- **Customers without OnlineSecurity and TechSupport show significantly higher churn**, making support services critical for retention.
- **OnlineBackup and DeviceProtection are associated with lower churn**, suggesting that value-added services improve customer stickiness.
- **Streaming services have relatively weak influence on churn**, compared to support and protection-related services.
- **Basic telephony services such as PhoneService and MultipleLines do not strongly impact churn**, indicating they are not primary churn drivers.

---

## Business Conclusion

The analysis suggests that customer churn is driven more by **service quality, support availability, and bundled utility features** than by entertainment or basic calling services.

From a business perspective:
- fiber optic users should be treated as a high-risk segment
- customers without security/support services should be targeted for retention campaigns
- service bundling strategies can improve long-term retention
- support-centric upselling may be more effective than entertainment-based upselling

---

## Tools and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Example Visualizations Included

- Countplots
- Grouped bar charts
- Normalized stacked bar charts
- Multi-panel subplot dashboard

---

## Project Structure

```bash
Telecom-Churn-Analysis/
│
├── tele_churn_analysis.ipynb
├── README.md
└── telecom_churn_analysis_report.pdf
