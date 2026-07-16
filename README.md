# HR Employee Attrition Analysis

An end-to-end **Data Analytics** project that analyzes employee attrition using **Python, Pandas, NumPy, Matplotlib, Seaborn, and Power BI**. The project demonstrates the complete analytics workflow, including data cleaning, exploratory data analysis (EDA), feature engineering, interactive dashboard development, and business recommendations.

---

## Project Overview

Employee attrition is a major concern for organizations because it increases recruitment costs, affects productivity, and impacts overall business performance.

This project analyzes HR employee data to identify the factors contributing to employee attrition and provides data-driven business recommendations using Python and Power BI.

---

## Project Objectives

- Clean and prepare the HR dataset for analysis.
- Perform Exploratory Data Analysis (EDA).
- Identify key factors influencing employee attrition.
- Build meaningful visualizations.
- Develop an interactive Power BI dashboard.
- Generate actionable business insights and recommendations.

---

## Dataset Information

| Attribute | Details |
|-----------|---------|
| Dataset | IBM HR Employee Attrition Dataset |
| Total Employees | 1470 |
| Features | 35 |
| Target Variable | Attrition Status |

The dataset includes information such as:

- Employee Age
- Department
- Job Role
- Monthly Income
- Overtime
- Business Travel
- Job Satisfaction
- Work-Life Balance
- Performance Rating
- Years at Company
- Education
- Marital Status

---

## Technologies Used

| Tool | Purpose |
|------|----------|
| Python | Data Analysis |
| Pandas | Data Cleaning & Manipulation |
| NumPy | Numerical Computing |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Jupyter Notebook | Analysis & Development |
| Power BI | Interactive Dashboard |

---

# Project Workflow

```
Raw Dataset
      │
      ▼
Data Understanding
      │
      ▼
Data Cleaning
      │
      ▼
Feature Engineering
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Business Insights
      │
      ▼
Power BI Dashboard
      │
      ▼
Business Recommendations
```

---

# Repository Structure

```
HR-Employee-Attrition-Analysis
│
├── Dashboard
│   └── HR Attrition Employee Analysis.pbix
│
├── Data
│   ├── HR_Attrition_Analysis.csv
│   └── HR_Attrition_Analysis_Cleaned.csv
│
├── Images
│   ├── dashboard_page1.png
│   ├── dashboard_page2.png
│   ├── dashboard_page3.png
│   ├── overall_attrition.png
│   ├── job_role_attrition.png
│   ├── overtime_attrition.png
│   ├── income_boxplot.png
│   ├── age_distribution.png
│   ├── worklife_balance.png
│   ├── business_travel.png
│   └── correlation_heatmap.png
│
├── Notebook
│   └── HR Attrition Employee Analysis.ipynb
│
├── Report
│   └── HR Attrition Employee Analysis.pdf
│
├── requirements.txt
├── LICENSE
└── README.md
```

---

# Dashboard Preview

## Executive Dashboard

![Dashboard Page 1](Images/dashboard_page1.png)

---

## Employee Insights Dashboard

![Dashboard Page 2](Images/dashboard_page2.png)

---

## Business Recommendations Dashboard

![Dashboard Page 3](Images/dashboard_page3.png)

---

# Exploratory Data Analysis (EDA)

## Overall Attrition

![Overall Attrition](Images/overall_attrition.png)

---

## Correlation Heatmap

![Correlation Heatmap](Images/correlation_heatmap.png)

---

## Job Role Attrition

![Job Role Attrition](Images/job_role_attrition.png)

---

## Overtime Analysis

![Overtime Analysis](Images/overtime_attrition.png)

---

## Monthly Income Distribution

![Income Distribution](Images/income_boxplot.png)

---

## Employee Age Distribution

![Age Distribution](Images/age_distribution.png)

---

## Work-Life Balance Analysis

![Work-Life Balance](Images/worklife_balance.png)

---

## Business Travel Analysis

![Business Travel](Images/business_travel.png)

---

# Data Cleaning

The following preprocessing steps were performed:

- Checked for missing values
- Verified duplicate records
- Removed constant columns
- Renamed columns for better readability
- Standardized categorical values
- Outlier analysis using the IQR method
- Feature engineering
  - Attrition Flag
  - Age Band
  - Income Band

---

# Key Insights

- Overall employee attrition rate is **16.12%**.
- Employees working overtime have significantly higher attrition.
- Sales Representatives have the highest attrition rate.
- Younger employees (18–25 years) are more likely to leave the organization.
- Employees with lower monthly income show higher attrition.
- Lower work-life balance is associated with increased employee turnover.
- Frequent business travel contributes to higher attrition.
- Lower job satisfaction is linked to increased attrition.

---

# Business Recommendations

- Reduce excessive overtime to improve employee retention.
- Improve work-life balance initiatives.
- Enhance compensation strategies for lower-income employees.
- Create targeted retention programs for younger employees.
- Provide clear career growth opportunities.
- Conduct regular employee satisfaction surveys.
- Strengthen employee engagement initiatives.
- Monitor high-risk departments and job roles.

---

# How to Run the Project

## Clone the Repository

```bash
git clone https://github.com/LakavathKeerthi/HR-Employee-Attrition-Analysis.git
```

---

## Install Required Libraries

```bash
pip install -r requirements.txt
```

---

## Open the Notebook

```
Notebook/HR Attrition Employee-Keerthi.ipynb
```

---

## Open the Dashboard

```
Dashboard/HR Attrition Employee.pbix
```

---

# Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Statistical Analysis
- Data Visualization
- Dashboard Development
- Business Intelligence
- Business Insight Generation
- Python Programming
- Power BI Reporting

---

# Author

**Lakavath Keerthi**

**Data Analytics | Python | SQL | Power BI | Excel**

If you found this project useful, consider giving it a ⭐ on GitHub.
