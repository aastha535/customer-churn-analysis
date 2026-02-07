###Project Overview

This project presents an end-to-end customer churn analysis using Python for data analysis and predictive modeling and Power BI for interactive visualization.
The goal is to identify key churn drivers, understand high-risk customer segments, and provide actionable business recommendations.

----Dataset-------

Telecom Customer Churn Dataset

~7,000 customer records

Features include contract type, tenure, monthly charges, services, and churn status

###Data Preparation (Python – Jupyter Notebook)####

Inspected data structure and summary statistics

Handled missing values (null values in TotalCharges)

Converted TotalCharges to numeric format

Created tenure groups for customer segmentation

Encoded categorical variables for modeling

####Exploratory Data Analysis#####

Calculated and visualized overall churn rate

Analyzed churn by contract type and tenure group

Examined relationship between monthly charges and churn

Analyzed average monthly spend by service type

Used correlation heatmap to identify key churn drivers

###Predictive Modeling###

Built a Logistic Regression churn prediction model

Performed train-test split

Evaluated model performance using accuracy, precision, and recall

Analyzed feature importance to identify key churn predictors

Key predictors identified:
Contract type, tenure, and monthly charges

####Power BI Dashboard####

An interactive Power BI dashboard was created to communicate insights clearly to stakeholders.

##Dashboard Highlights:###

KPI cards: Total Customers, Churned Customers, Churn Rate

Churn Rate by Contract Type

Churn by Tenure Group

Monthly Charges vs Churn

Contract-type slicer for dynamic analysis

Concise insights and business recommendations

-------Key Insights------

Month-to-month customers have the highest churn rate (~43%), significantly higher than long-term contracts

Customers in the first 0–6 months show the highest churn risk

Higher monthly charges are associated with increased churn

Fiber optic service users exhibit higher churn

Predictive modeling confirms contract type, tenure, and charges as primary churn drivers

_____Business Recommendations___________

Encourage migration to long-term contracts through incentives

Improve early customer onboarding and engagement

Reassess pricing and value perception for high-charge customers

Investigate service experience issues for fiber optic users

---Tools & Technologies-----

Python: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

Visualization: Power BI

Modeling: Logistic Regression

Environment: Jupyter Notebook

Project Structure
├── data/
├── churn_analysis.ipynb
├── powerbi_dashboard.pbix
├── screenshots/
└── README.md

Conclusion

This project demonstrates a complete analytics workflow — from data cleaning and exploratory analysis to predictive modeling and business storytelling through dashboards — reflecting practical, real-world data analysis skills.
