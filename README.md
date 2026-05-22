# Loan Interest Rate Analysis Using Python-Based Data Analytics

This project focuses on analysing the factors affecting loan interest rates using Python-based data analytics and regression modelling techniques. The study uses a Lending Club dataset containing 10,000 observations and 55 variables related to borrower financial behaviour, loan characteristics, and credit risk indicators.

---

## Project Overview

The main objective of this project is to identify how borrower-related financial variables influence loan interest rates. The project applies:

- Data Cleaning and Preparation
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Regression Analysis
- Statistical Interpretation and Financial Insights

The analysis was performed using Python in Google Colab.

---

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn

---

## Dataset Information

- Dataset Source: Lending Club Loan Dataset
- Total Observations: 10,000
- Original Variables: 55
- Cleaned Variables Used: 15
- Final Cleaned Dataset Shape: (9182, 15)

The dataset includes variables such as:

- Interest Rate
- Annual Income
- Loan Amount
- Debt-to-Income Ratio
- Credit Utilisation
- Bankruptcy History
- Loan Grade
- Homeownership
- Verified Income Status

---

## Project Structure

```bash
├── data/
│   └── lending_club_dataset.csv
├── notebooks/
│   └── loan_interest_analysis.ipynb
├── images/
│   ├── correlation_heatmap.png
│   ├── regression_plots.png
│   └── residual_distribution.png
├── report/
│   └── final_report.docx
├── requirements.txt
└── README.md


---

Key Analysis Performed

1. Data Preparation

Removed missing values

Selected financially relevant variables

Cleaned and transformed dataset


2. Exploratory Data Analysis (EDA)

Performed:

Correlation Heatmaps

Histograms

Scatterplots

Boxplots

Frequency Distribution Analysis


3. Feature Engineering

Created:

Credit Utilisation Ratio

Bankruptcy Dummy Variable


4. Regression Models

Built multiple regression models to predict interest rates:

Model	Description

Model 1	Debt-to-Income Ratio
Model 2	Bankruptcy Indicator
Model 3	Verified Income Categories
Model 4	Multiple Regression
Model 5	Full Regression Specification



---

Key Findings

Higher debt-to-income ratios are associated with higher interest rates.

Borrowers with previous bankruptcy history tend to receive higher loan interest rates.

Credit utilisation significantly affects lending costs.

Loan grade is one of the strongest predictors of interest rates.

Model 5 achieved the highest predictive accuracy with an R² value of 0.952.



---

Visualisations Included

Correlation Heatmap

Interest Rate Distribution

Income Distribution

Scatterplots of Financial Variables

Boxplots by Loan Grade

Residual Distribution Plots

Actual vs Predicted Regression Graphs



---

Results Summary

Model	R² Value

Model 1	0.022
Model 2	0.002
Model 3	0.066
Model 4	0.080
Model 5	0.952


The results indicate that adding more financial and categorical variables significantly improves predictive performance.


---

How to Run the Project

1. Clone Repository

git clone https://github.com/your-username/loan-interest-rate-analysis.git

2. Install Dependencies

pip install -r requirements.txt

3. Run Notebook

Open Jupyter Notebook or Google Colab and run:

loan_interest_analysis.ipynb


---

Conclusion

This project demonstrates how Python-based data analytics and regression modelling can effectively analyse borrower risk and predict loan interest rates. The findings highlight the importance of borrower financial behaviour, credit history, and loan grading in institutional lending decisions.
