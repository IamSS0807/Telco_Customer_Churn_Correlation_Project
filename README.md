# Telco Customer Churn — Correlation Analysis in Python

## Project Overview
This project explores the **Telco Customer Churn** dataset using Python to uncover which customer attributes, service subscriptions, and billing factors correlate most strongly with customer churn.

## Tools & Libraries Used
* **Python 3** (Jupyter Notebook)
* **Pandas & NumPy** — Data cleaning, type conversion, and correlation matrix calculations
* **Matplotlib & Seaborn** — Regression plots and correlation heatmaps

## Key Steps Performed
1. **Data Cleaning & Formatting:**
   * Identified and resolved 11 hidden missing values (`" "`) in the `TotalCharges` column by converting the field to numeric (`float64`).
   * Standardized `SeniorCitizen` values from binary (`0`/`1`) to readable labels (`No`/`Yes`) for consistent exploratory analysis.
   * Sorted records by `TotalCharges` and verified there were no duplicate customer entries.
2. **Exploratory Visualization:**
   * Built scatter and regression plots (`sns.regplot`) to verify positive linear trends between `tenure` and `TotalCharges`.
   * Generated correlation heatmaps (`sns.heatmap`) for both numerical features and the full encoded dataset.
3. **Categorical Encoding & Correlation Filtering:**
   * Converted categorical text features (`Contract`, `InternetService`, `PaymentMethod`, `Churn`, etc.) into numeric category codes (`cat.codes`).
   * Unstacked and sorted the full correlation matrix to isolate the strongest positive and negative drivers of churn.

## Key Findings
* **Contract Type (`-0.40`):** Month-to-month contracts have the strongest link to churn; customers on one- or two-year contracts are significantly more likely to stay.
* **Tenure (`-0.35`):** New customers have the highest churn risk, while long-term customers rarely leave.
* **Value-Added Services (`-0.28` to `-0.29`):** Customers with **Tech Support** and **Online Security** churn at much lower rates.
* **Monthly Charges (`+0.19`):** Higher monthly bills show a modest positive correlation with customer churn.
