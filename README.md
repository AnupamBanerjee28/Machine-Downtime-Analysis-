# Machine-Downtime-Analysis

## Project Overview
This project analyzes operational factory data to understand the major causes of machine downtime and builds a Linear Regression model to predict future downtime based on key operational variables such as Temperature and Production Volume.
The goal is to shift the organization’s maintenance strategy from reactive to predictive, thereby improving Overall Equipment Efficiency (OEE) and reducing unplanned failures.

------------
## Key Objectives
1. Understand Downtime Behavior
•	Quantify total downtime.
•	Identify most frequent failure reasons.
•	Analyze trends across days and operational conditions.
2. Build a Predictive Model
•	Use operational variables to predict Downtime_Minutes.
•	Evaluate model performance using MAE, MSE, RMSE, and R².
•	Extract actionable insights from model coefficients.
3. Provide Insights for Maintenance Optimization
•	Reveal how temperature and production volume affect downtime.
•	Support data-driven preventive maintenance scheduling.

------------
## Tools & Technologies Used
Programming
•	Python (Jupyter Notebook)
Libraries
•	pandas, numpy – Data wrangling
•	matplotlib, seaborn – Visualization
•	scikit-learn – Machine Learning (Linear Regression)
Concepts Applied
•	Data Cleaning & Preprocessing
•	Exploratory Data Analysis (EDA)
•	Correlation Analysis
•	Predictive Modeling
•	Model Interpretation

------------
## Exploratory Data Analysis (Summary)
The dataset contained daily operational logs including:
•	Temperature
•	Production Volume
•	Downtime Minutes
•	Downtime Reason
•	Machine ID
•	Date
Key Findings:
•	Downtime reasons such as Overheating, Mechanical Failure, and Power Fluctuations were the most frequent.
•	Higher production days often showed more stable machine behavior.
•	Temperatures fluctuated moderately but did not show extreme values.

------------
## Predictive Modeling (Linear Regression)
Features Used
•	Temperature
•	Production Volume
Target
•	Downtime_Minutes

------------ 
## Model Performance
Metric	Value	Meaning
MAE	18.19	Prediction is off by ~18 minutes on average
MSE	540.83	Average squared error
RMSE	23.26	Typical error size is ~23 minutes
R²	0.213	Model explains 21% of downtime variation

------------
## Model Insights (Coefficients)

**Feature	Coefficient	Meaning
Temperature	–0.188	Higher temperature slightly reduces downtime
Production Volume	–0.094	Higher production reduces downtime a bit
Intercept	158.59	Baseline downtime when features = 0
Plain Language Meaning
•	Machines run more smoothly during higher production and warmer stable temperatures.
•	Downtime likely occurs during low workload periods or cooler startup conditions.
•	Small coefficient values suggest temperature and production have weak influence, and other factors should be included for stronger predictions.**
------------

