# Customer Churn & Retention Analysis — Python

## Project Overview

A data analysis project focused on exploring customer churn and retention patterns. Using Python, I compared churned and non-churned customers, examined churn rates across customer groups, and summarized segment-level patterns to identify areas for further retention investigation.

## Tools & Technologies

- **Programming:** Python
- **Data analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

## Quick Access

- [Open the complete Jupyter Notebook](Customer_Churn_%26_Retention_Analysis.ipynb)
- [View project visualizations](images/)
- [View churn comparison results](churn_comparison.csv)
- [View churn insight summary](churn_insight_summary.csv)
- [View customer segment ranking](customer_segment_ranking.csv)
- [View customer segment summary](customer_segment_summary.csv)
- [View final customer-level analysis dataset](customer_churn_final.csv)

## Analysis Workflow

1. **Data loading:** Loaded the customer dataset using Pandas.
2. **Data understanding:** Reviewed the dataset structure, columns, and data types.
3. **Data preparation:** Checked data quality and prepared the data for analysis.
4. **Exploratory data analysis:** Compared churned and non-churned customers.
5. **Group analysis:** Examined churn patterns across contract, tenure, satisfaction, payment method, and other customer groups.
6. **Customer segmentation:** Summarized and ranked customer segments by churn rate.
7. **Insight generation:** Exported comparison, insight, and segment summaries as CSV files and created visualizations.

## Key Findings

- **Contract:** Month-to-month customers had a churn rate of **24.22%**, the highest among the contract groups analyzed.
- **Customer satisfaction:** The low-satisfaction group had a churn rate of **14.97%**, the highest among the satisfaction groups analyzed.
- **Tenure:** Customers in the **0–12 months** tenure group had a churn rate of **10.41%**, the highest among the tenure groups analyzed.
- **Customer segment:** The **High Risk** segment had a churn rate of **12.62%** (461 churned customers out of 3,653).
- **Payment method:** Electronic-check customers had a churn rate of **10.24%**, the highest among the payment-method groups analyzed.

These findings describe patterns in the analyzed dataset. They indicate associations and should not be interpreted as proof that any factor causes customer churn.

## Visualizations

The charts below were created using Matplotlib and Seaborn.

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

## Project Files

| File | Description |
|---|---|
| [Customer_Churn_&_Retention_Analysis.ipynb](Customer_Churn_%26_Retention_Analysis.ipynb) | Notebook containing the analysis |
| [churn_comparison.csv](churn_comparison.csv) | Comparison of selected attributes for churned and non-churned customers |
| [churn_insight_summary.csv](churn_insight_summary.csv) | Summary of groups with higher churn rates |
| [customer_churn_final.csv](customer_churn_final.csv) | Final customer-level analysis dataset |
| [customer_segment_ranking.csv](customer_segment_ranking.csv) | Customer segments ranked by churn rate |
| [customer_segment_summary.csv](customer_segment_summary.csv) | Summary metrics by customer segment |
| [images/](images/) | Exported charts used in this README |

## Project Outcome

This project demonstrates a Python-based workflow for customer churn analysis, exploratory data analysis, customer segmentation, data visualization, and communicating business findings. The results can support further investigation and discussion of customer-retention strategies.

## Author

**Jaykumar Patel**  
Aspiring Data Analyst  
[GitHub Profile](https://github.com/jaykumar-analyst)
