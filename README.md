# Customer Churn & Retention Analysis

A Python-based exploratory data analysis project investigating customer churn patterns, comparing customer groups, and summarizing segments that may need further retention attention.

## Project at a Glance

| Item | Details |
|---|---|
| Project type | Exploratory Data Analysis |
| Domain | Customer analytics |
| Language | Python |
| Libraries | Pandas, NumPy, Matplotlib, Seaborn |
| Environment | Jupyter Notebook / Google Colab |

## Objectives

- Understand the distribution of churned and retained customers.
- Compare churn rates across contract, tenure, satisfaction, payment, and other customer groups.
- Summarize customer segments and identify groups with relatively higher churn.
- Communicate findings through charts and concise aggregate outputs.

## Analysis Workflow

1. Load the customer dataset into Pandas.
2. Inspect columns, data types, and dataset structure.
3. Prepare data for analysis and review data quality.
4. Perform exploratory analysis of churn distribution.
5. Compare churn rates across relevant customer attributes.
6. Summarize and rank customer segments.
7. Create visualizations and export aggregate result tables.

## Key Findings

The analysis reported the following group-level churn rates:

| Customer group | Churn rate |
|---|---:|
| Month-to-month contract | 24.22% |
| Low-satisfaction group | 14.97% |
| 0–12 months tenure group | 10.41% |
| High Risk segment | 12.62% |
| Electronic-check payment group | 10.24% |

The High Risk segment contained 461 churned customers out of 3,653 customers. These are descriptive findings from the analyzed dataset. They show associations, not proof that any attribute causes churn.

## Visualizations

Charts created with Matplotlib and Seaborn:

### Customer churn distribution
![Customer churn distribution](images/churn%20distribution.png)

### Churn rate by contract group
![Churn rate by contract group](images/churn%20rate%20by%20contract%20group.png)

### Churn rate by age group
![Churn rate by age group](images/churn%20rate%20by%20age%20group.png)

The notebook also exports a separate tenure-group chart when it is rerun with the source CSV.

### Churn rate by payment method
![Churn rate by payment method](images/Churn%20Rate%20by%20Payment%20Method.png)

### Churn rate by monthly charge group
![Churn rate by monthly charge group](images/Churn%20Rate%20by%20Monthly%20Charge%20Group.png)

### Correlation heatmap
![Correlation heatmap](images/heatmap.png)

### Monthly charges by churn status
![Monthly charges by churn status](images/monthly%20charges%20by%20churn%20status.png)

### Senior citizen churn rate
![Senior citizen churn rate](images/senior%20citizen%20churn%20rate.png)

### Tenure vs. monthly charge
![Tenure vs monthly charge](images/tenure%20vs%20monthly%20charges.png)

## Repository Contents

| File or folder | Purpose |
|---|---|
| [Analysis notebook](Customer_Churn_%26_Retention_Analysis.ipynb) | Main Python analysis |
| [Churn comparison](churn_comparison.csv) | Aggregate comparisons for churned and retained customers |
| [Churn insight summary](churn_insight_summary.csv) | Summary of higher-churn groups |
| [Customer segment ranking](customer_segment_ranking.csv) | Segment ranking by churn rate |
| [Customer segment summary](customer_segment_summary.csv) | Aggregate metrics by segment |
| [images/](images/) | Charts used in the project documentation |

## Dataset & Privacy Note

The notebook expects a source file named `customer_churn_1M.csv` in the runtime environment. The original customer-level dataset is not included in this repository. Only aggregate analysis outputs are published in the current branch.

To rerun the notebook, obtain the source data from a source that permits your intended use and upload it to your notebook environment. The original dataset source and licence have not been independently verified. Do not publish personal, confidential, or otherwise restricted customer-level information.

**Git history and privacy note:** Notebook cell outputs have been cleared from the current version so sample customer rows are no longer displayed. A customer-level derived CSV was also removed from the current branch. Older commits may still contain prior notebook outputs or customer-level files; deleting files from the latest version does not remove them from Git history. A history rewrite would be required to purge them completely.

## What This Project Demonstrates

- Python data analysis using Pandas and NumPy
- Exploratory Data Analysis and group-based comparisons
- Customer segmentation and churn-rate analysis
- Data visualization with Matplotlib and Seaborn
- Converting analysis results into readable summaries

## Author

**Jaykumar Patel**  
Aspiring Data Analyst  
[GitHub Profile](https://github.com/jaykumar-analyst)
