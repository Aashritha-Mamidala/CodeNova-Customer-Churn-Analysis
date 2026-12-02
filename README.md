# Customer Churn Analysis & Exploration

## Project Overview

This project focuses on analyzing customer churn in a telecommunications company using Exploratory Data Analysis (EDA).

The main objective is to identify patterns and factors associated with customer churn and understand how customer characteristics and service choices relate to customer retention.

## Dataset

- **Dataset:** Telco Customer Churn
- **Total Records:** 7,043 customers
- **Total Features:** 21 columns
- **Target Variable:** Churn

The dataset contains customer information, including:
- Customer demographics
- Account information
- Services subscribed
- Contract types
- Payment methods
- Monthly and total charges
- Customer churn status

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Cleaning and Preparation

The following preprocessing steps were performed:

1. Loaded the dataset using Pandas.
2. Inspected the dataset structure and data types.
3. Converted the `TotalCharges` column from text to numeric format.
4. Handled missing values created during numeric conversion by filling them with 0.
5. Generated descriptive statistics to understand the numerical features.

## Exploratory Data Analysis

The following analyses and visualizations were performed:

1. **Customer Churn Distribution** – Examined the percentage of customers who stayed and those who left.
2. **Contract-Wise Churn** – Compared churn percentages across month-to-month, one-year, and two-year contracts.
3. **Correlation Heatmap** – Studied relationships between numerical variables.
4. **Tenure vs Churn** – Compared customer tenure between churned and retained customers.
5. **Monthly Charges vs Churn** – Examined monthly charges across churn groups.
6. **Payment Method vs Churn** – Analyzed churn percentages across different payment methods.
7. **Internet Service vs Churn** – Compared churn percentages across internet service types.

## Key Findings

- Overall customer churn is approximately **26.54%**.
- Month-to-month contracts have a higher churn rate of approximately **42.71%**.
- Customers who churned have a median tenure of approximately **10 months**, compared with approximately **38 months** for customers who stayed.
- Customers who churned generally have higher monthly charges.
- Electronic check users have a churn rate of approximately **45.29%**.
- Fiber optic customers have a churn rate of approximately **41.89%**.
- Tenure and TotalCharges show a strong positive correlation of approximately **0.83**.

## Business Insights and Recommendations

Based on the analysis:

- Introduce loyalty benefits and discounts to encourage longer-term contracts.
- Improve onboarding and customer support for new customers.
- Review pricing plans and investigate whether higher monthly charges are associated with customer dissatisfaction.
- Encourage automatic payment methods where appropriate.
- Investigate service quality, pricing, and customer satisfaction among fiber optic users.

These findings represent patterns and associations in the dataset and do not establish causation.

## Project Structure

```text
CodeNova_Task1_Customer_Churn/
│
├── Customer_Churn_Analysis.ipynb
├── Telco-Customer-Churn.csv
├── Customer_Churn_Distribution.png
├── Contract_Wise_Churn.png
├── Correlation_Heatmap.png
├── Tenure_vs_Churn.png
├── MonthlyCharges_vs_Churn.png
├── Payment_Method_Churn.png
├── Internet_Service_Churn.png
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
python -m pip install pandas numpy matplotlib seaborn jupyter
```

3. Open the project folder.
4. Launch Jupyter Notebook:

```bash
python -m notebook
```

5. Open `Customer_Churn_Analysis.ipynb`.
6. Run the notebook cells from top to bottom.

## Conclusion

This project uses Exploratory Data Analysis to identify customer churn patterns in a telecommunications dataset.

The analysis highlights contract type, tenure, monthly charges, payment method, and internet service as useful areas for understanding customer churn.

The insights can help businesses develop data-driven customer retention strategies.