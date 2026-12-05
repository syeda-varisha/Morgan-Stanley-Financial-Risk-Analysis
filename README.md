# Morgan Stanley | Financial Risk Analysis with Python

## Project Overview
This project analyzes banking transaction data to understand customer financial behaviour, identify potential financial risks, and generate insights for risk monitoring and business decision-making.

## Dashboard Preview
### Dashboard 1
![Dashboard 1](https://raw.githubusercontent.com/syeda-varisha/Morgan-Stanley-Financial-Risk-Analysis/main/dashboard/screenshots/Morgan%20Stanley%20Financial%20Risk%20Dashboard%201.png)

### Dashboard 2
![Dashboard 2](https://raw.githubusercontent.com/syeda-varisha/Morgan-Stanley-Financial-Risk-Analysis/main/dashboard/screenshots/Morgan%20Stanley%20Financial%20Risk%20Dashboard%202.png)

### Dashboard 3
![Dashboard 3](https://raw.githubusercontent.com/syeda-varisha/Morgan-Stanley-Financial-Risk-Analysis/main/dashboard/screenshots/Morgan%20Stanley%20Financial%20Risk%20Dashboard%203.png)

## Tools & Technologies
- Python
- Pandas & NumPy
- Matplotlib & Seaborn
- SciPy
- Plotly
- Streamlit
- Google Colab

## Project Workflow

### 1. Data Cleaning & Formatting
- Checked missing values and duplicate records.
- Converted transaction dates into datetime format.
- Reviewed transaction amounts, account balances, and categorical fields.

### 2. Descriptive Transaction Analysis
- Monthly and yearly credit and debit analysis.
- Net transaction volume calculation.
- Account-level net inflow analysis.
- Identification of dormant accounts.

### 3. Customer Profiling
- Customer activity segmentation.
- Average balance and transaction volume analysis.
- Identification of high-net-inflow and high-frequency low-balance accounts.

### 4. Financial Risk Identification
- Frequent large withdrawal analysis.
- Overdraft monitoring.
- Account balance volatility analysis.
- Anomaly detection using Z-scores.
- Identification of unusual transaction behaviour.

### 5. Exploratory Data Analysis
- Transaction trends and distributions.
- Region-wise transaction analysis.
- Account type distribution.
- Balance and transaction amount comparisons.
- Correlation analysis.

### 6. Hypothesis Testing
- Independent t-test to compare average balances across transaction activity groups.
- One-way ANOVA to compare transaction amounts across account types.

## Key Findings
- Debit transactions exceeded credit transactions in most months.
- Some accounts showed inactivity gaps of two months or more.
- A small number of accounts experienced repeated overdrafts.
- Two transactions were identified as anomalies using the Z-score method.
- Customer activity and average balance did not always move together.

## Business Recommendations
- Monitor accounts with repeated overdrafts and large withdrawals.
- Implement automated anomaly detection.
- Re-engage dormant customers through targeted campaigns.
- Develop personalized services for high-value customers.
- Use regional transaction patterns to improve business strategies.

## Repository Structure
- `data/` – Processed transaction dataset.
- `notebooks/` – Financial risk analysis and dashboard notebooks.
- `dashboard/` – Dashboard screenshots.
- `requirements.txt` – Project dependencies.

## Disclaimer
This is an independent portfolio project for educational and analytical purposes. It is not affiliated with or an official project of Morgan Stanley.

## Dataset Disclaimer

The dataset used in this project has not been included in this repository due to data ownership and redistribution considerations.

The dataset was obtained from an external source. I do not own the original dataset or claim ownership of it. All rights and ownership of the original data belong to their respective owner.

The Python code, data processing, financial risk analysis, visualizations, and overall project implementation were carried out by me.
