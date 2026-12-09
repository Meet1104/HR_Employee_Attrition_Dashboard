# 📊 HR Analytics – Employee Attrition Dashboard

## 📌 Project Overview

The **HR Analytics Dashboard** is an Excel-based data analytics project focused on analyzing employee attrition and understanding workforce trends.

The project uses Python for data cleaning and preprocessing, followed by Microsoft Excel for PivotTables, PivotCharts, interactive slicers, and dashboard development.

The dashboard helps identify employee attrition patterns across departments, gender, age groups, salary categories, job roles, and other HR factors.

## 🎯 Project Objectives

- Analyze overall employee attrition.
- Identify departments with higher attrition rates.
- Understand attrition patterns across age groups and gender.
- Analyze attrition by salary category and job role.
- Explore the impact of overtime and marital status.
- Build an interactive HR dashboard for data-driven decision-making.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning and preprocessing |
| Pandas | Data manipulation |
| NumPy | Numerical operations and category creation |
| Microsoft Excel | Data analysis and dashboard creation |
| PivotTables | Employee attrition analysis |
| PivotCharts | Data visualization |
| Slicers | Interactive dashboard filtering |
| GitHub | Project documentation and version control |

## 📂 Dataset Information

**Dataset:** IBM HR Employee Attrition Dataset

- Total Records: 1,470 employees
- Original Columns: 35
- Columns After Cleaning: 32
- Final Columns: 38 (including derived columns)

The dataset contains employee information such as:

- Age and Gender
- Department and Job Role
- Monthly Income
- Job Satisfaction
- Years at Company
- Work-Life Balance
- OverTime
- Attrition Status

*Note: This is a synthetic dataset intended for analytics and learning purposes.*

## 🧹 Data Cleaning & Preprocessing

Python was used exclusively for preparing the dataset before importing it into Excel.

The cleaning process included:

1. Loading and inspecting the dataset.
2. Checking missing values.
3. Identifying duplicate records.
4. Checking unique and invalid values.
5. Detecting potential outliers using the IQR method.
6. Removing unnecessary constant columns.
7. Cleaning text values.
8. Renaming columns.
9. Creating age groups.
10. Creating experience and company tenure groups.
11. Creating salary categories.
12. Calculating annual income.
13. Creating an attrition flag.
14. Validating and exporting the cleaned dataset.

**Output File:** `HR_Employee_Attrition_Cleaned.csv`

## 📈 Excel Data Analysis

After cleaning, the dataset was imported into Excel and converted into an Excel Table.

PivotTables were created to analyze:

- Overall Employee Attrition
- Attrition by Department
- Attrition Rate by Department
- Attrition by Gender
- Attrition by Age Group
- Attrition by Salary Category
- Attrition by Job Role
- Attrition by Marital Status
- Attrition by Overtime

## 📊 Key Dashboard KPIs

| KPI | Result |
|---|---:|
| Total Employees | 1,470 |
| Employees Stayed | 1,233 |
| Employees Left | 237 |
| Overall Attrition Rate | 16.12% |
| Employee Retention Rate | 83.88% |
| Average Monthly Income | ₹6,503 |
| Average Years at Company | 7.01 |

## 🔍 Key Insights

- Overall employee attrition is **16.12%**.
- The Sales department has the highest attrition rate among the three departments at **20.63%**.
- Employees aged 18–25 have the highest age-group attrition rate at **25.80%**.
- Sales Representatives have the highest job-role attrition rate at **39.76%**.
- Employees working overtime have a higher attrition rate (**31.82%**) than employees not working overtime (**10.41%**).
- Employees in the Low Salary Category have a higher attrition rate (**24.32%**) than those in the Medium and High categories.

## 🎨 Dashboard Features

- Modern and minimalist dashboard design.
- KPI cards for key HR metrics.
- Attrition overview doughnut chart.
- Department-wise attrition analysis.
- Gender-wise attrition analysis.
- Age-group attrition analysis.
- Job-role attrition analysis.
- Salary-category attrition analysis.
- Interactive slicers for filtering.
- Multiple PivotCharts for data visualization.

## 🖼️ Dashboard Preview

<img width="1000" height="572" alt="image" src="https://github.com/user-attachments/assets/131b1715-59e9-4682-8fe7-7db9809c500f" />


## 📁 Project Structure

```text
HR-Analytics-Employee-Attrition/
│
├── Dataset/
│   └── WA_Fn-UseC_-HR-Employee-Attrition.csv
│
├── Python/
│   └── HR_Analytics.ipynb
│
├── Cleaned_Data/
│   └── HR_Employee_Attrition_Cleaned.csv
│
├── Dashboard/
│   └── HR_Analytics_Dashboard.xlsx
│
├── images/
│   └── hr-analytics-dashboard.png
│
└── README.md
```

## 🚀 Project Workflow

```text
Raw HR Dataset
      ↓
Python Data Cleaning
      ↓
Data Preprocessing
      ↓
Cleaned CSV Export
      ↓
Excel Data Import
      ↓
PivotTables
      ↓
PivotCharts
      ↓
Interactive Slicers
      ↓
HR Analytics Dashboard
```

## 💡 Conclusion

This project demonstrates how Python and Microsoft Excel can be combined to build an effective HR analytics solution.

By analyzing employee attrition across different workforce categories, the dashboard provides useful insights into employee retention patterns and helps HR teams understand potential areas of concern.

---

**Project Category:** Data Analytics | HR Analytics | Excel Dashboard

**Tools:** Python, Pandas, NumPy, Microsoft Excel

**Dataset:** IBM HR Employee Attrition Dataset
