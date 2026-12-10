# Customer Churn Analysis

## Project Overview

A Python-based customer churn and retention analysis project that explores customer behaviour, compares churn patterns across key customer groups, and summarizes segment-level differences. The analysis uses Pandas and NumPy for data preparation and analysis, and Matplotlib and Seaborn to communicate findings through visualizations. It includes a Jupyter notebook, supporting CSV summaries, and selected charts to help identify customer groups with comparatively higher churn rates and support further retention investigation.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Data Analysis

## Project Files

| File | Description |
|---|---|
| `Customer_Churn_&_Retention_Analysis.ipynb` | Python notebook containing the customer churn analysis |
| `churn_comparison.csv` | Compares average customer attributes for churned and non-churned customers |
| `churn_insight_summary.csv` | Summarizes the groups with the highest churn rates across selected categories |
| `customer_churn_final.csv` | Final customer-level analysis dataset |
| `customer_segment_ranking.csv` | Ranks customer segments by churn rate |
| `customer_segment_summary.csv` | Summarizes customer counts, charges, tenure, satisfaction, and churn by segment |

## Key Business Insights

- **Contract:** Month-to-month customers have the highest churn rate among contract groups at **24.22%**.
- **Customer satisfaction:** The low-satisfaction group has the highest churn rate among satisfaction groups at **14.97%**.
- **Tenure:** Customers with **0–12 months** of tenure have the highest churn rate among tenure groups at **10.41%**.
- **Customer segment:** The **High Risk** segment has the highest segment churn rate at **12.62%** (461 churned customers out of 3,653).
- **Payment method:** Electronic-check customers have the highest churn rate among payment-method groups at **10.24%**.

These are descriptive findings from the project's summary files. They show associations in the analyzed data and do not, by themselves, establish causes of churn.

## Visualizations

The following charts were created using Python, Matplotlib, and Seaborn.

### Customer Churn Distribution
![Customer churn distribution](images/churn%20distribution.png)

### Churn Rate by Contract Group
![Churn rate by contract group](images/churn%20rate%20by%20contract%20group.png)

### Churn Rate by Tenure Group
![Churn rate by tenure group](images/churn%20rate%20by%20tenure%20group.png)

### Churn Rate by Payment Method
![Churn rate by payment method](images/Churn%20Rate%20by%20Payment%20Method.png)

### Churn Rate by Monthly Charge Group
![Churn rate by monthly charge group](images/Churn%20Rate%20by%20Monthly%20Charge%20Group.png)

### Correlation Heatmap
![Correlation heatmap](images/heatmap.png)

### Churn State
![Churn state chart](images/churn%20state.png)

### Senior Citizen Churn Rate
![Senior citizen churn rate](images/senior%20citizen%20churn%20rate.png)

### Tenure vs. Monthly Charge
![Tenure versus monthly charge](images/tenure%20vs%20monthly%20chrage.png)

## Project Workflow

1. **Data Loading** – Loaded the customer churn dataset using Pandas.
2. **Data Understanding** – Reviewed dataset structure, columns, and data types.
3. **Data Cleaning** – Checked data quality and prepared the data for analysis.
4. **Exploratory Data Analysis (EDA)** – Compared churned and non-churned customers.
5. **Customer Segmentation** – Analyzed and ranked customer segments based on churn rates.
6. **Insight Generation** – Identified important churn patterns and summarized business findings.
7. **Output Preparation** – Exported comparison, insight, and segment summary files as CSV.

## Analysis Objectives
- Analyze customer churn patterns.
- Compare churned and non-churned customer characteristics.
- Evaluate churn across customer groups.
- Rank customer segments by churn rate.
- Summarize findings that can support customer-retention discussions.

## Project Outcome
The project provides a structured summary of churn patterns and segment-level differences to support further investigation of customer retention.

## Author
**Jaykumar Patel**

Aspiring Data Analyst
