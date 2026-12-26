📊 Telecom Customer Churn Analysis & Prediction

An end-to-end exploratory data analysis (EDA) and machine learning classification project that identifies key drivers of customer attrition and predicts subscriber churn across 7,043 telecom records.

📁 Dataset Overview

• Total Records: 7,043 customer accounts
• Key Attributes: Contract type (Month-to-month, One year, Two year), customer tenure, billing method, internet/phone services, monthly charges, and Churn status.

🔍 Methodology & Workflow

1. Data Cleaning & Preprocessing: Handled missing values, encoded categorical variables, and prepared features for statistical analysis and modeling.
2. Exploratory Data Analysis (EDA): Segmented subscribers by contract category and tenure bands, building 11 statistical visualizations (correlation heatmaps, box plots, histograms) to isolate high-risk customer groups.
3. Predictive Modeling: Built and evaluated supervised classification models using Scikit-learn to predict customer churn likelihood.

💡 Key Results & Business Recommendations

• Model Performance: Achieved ~78% accuracy in predicting customer churn.
• Early-Tenure Vulnerability: Identified that 38% of churned customers were on month-to-month contracts with less than 3 months of tenure.
• Actionable Strategy: Recommended launching targeted 6-month onboarding discounts and retention incentives during the first 90 days to reduce early subscriber drop-off.

🧰 Tech Stack

• Language: Python 3
• Libraries: Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
• Environment: Jupyter Notebook / Google Colab
