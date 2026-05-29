# 📊 Marketing Funnel & Conversion Analysis Dashboard

![Python](https://img.shields.io/badge/Python-3.14-3776AB?style=flat\&logo=python\&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=flat\&logo=pandas\&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-F2C811?style=flat\&logo=powerbi\&logoColor=black)
![Future Interns](https://img.shields.io/badge/Future_Interns-Task_3-blue?style=flat)

> An end-to-end Marketing Funnel & Conversion Analytics project built using Python and Power BI. The project focuses on funnel analysis, customer conversion tracking, campaign performance evaluation, and interactive dashboard development for business decision-making.

---

## 📌 Project Overview

This project analyzes marketing campaign data from the Bank Marketing Dataset to understand customer behavior across different stages of the marketing funnel.

The goal is to:

* Analyze visitor-to-lead conversion
* Analyze lead-to-customer conversion
* Identify funnel drop-off points
* Evaluate campaign effectiveness
* Track conversion KPIs
* Build an interactive Power BI dashboard

---

## ✨ Features

| Feature                      | Description                                 |
| ---------------------------- | ------------------------------------------- |
| 🎯 Funnel Analysis           | Track Visitors → Leads → Customers          |
| 📈 Conversion Tracking       | Measure conversion rates across stages      |
| 💼 Job Role Analysis         | Customer conversion by occupation           |
| 🎓 Education Analysis        | Conversion rate by education level          |
| 🏠 Housing Loan Analysis     | Customer segmentation analysis              |
| 📢 Campaign Outcome Analysis | Evaluate campaign effectiveness             |
| 📅 Monthly Trends            | Analyze monthly conversion patterns         |
| 🎛 Interactive Filters       | Dynamic dashboard filtering                 |
| 📊 KPI Cards                 | Visitors, Leads, Customers, Conversion Rate |

---

## 🛠 Tech Stack

### Python

* Pandas
* NumPy
* Jupyter Notebook

### Power BI

* KPI Cards
* Funnel Chart
* Bar Charts
* Column Charts
* Donut Charts
* Line Charts
* Slicers

---

## 🔄 Project Workflow

### 1. Data Collection

Dataset:

* Bank Marketing Dataset
* 45,211 customer records

### 2. Data Cleaning & Validation

Performed using Python:

* Inspected dataset structure
* Checked missing values
* Checked duplicate records
* Validated data quality

### 3. Data Transformation

Converted target variable:

```python
df['y'] = df['y'].map({'yes': 1, 'no': 0})
```

Created funnel metrics:

```python
df['Visitors'] = 1
df['Leads'] = df['duration'].apply(lambda x: 1 if x > 100 else 0)
df['Customers'] = df['y']
```

### 4. Funnel Analysis

Calculated:

* Total Visitors
* Total Leads
* Total Customers
* Conversion Rate

### 5. Dashboard Development

Created interactive Power BI dashboard with:

* Funnel Overview
* Customers by Job Role
* Conversion Rate by Education
* Customers by Housing Loan
* Campaign Outcome Analysis
* Monthly Trend Analysis

---

## 📁 Project Structure

```text
marketing-funnel-conversion-analysis/
│
├── dashboard/
│   └── Marketing_Funnel_Dashboard.pbix
│
├── data/
│   ├── raw/
│   │   └── marketing_funnel_raw.csv
│   │
│   └── cleaned/
│       └── marketing_funnel_cleaned.csv
│
├── notebooks/
│   └── marketing_funnel_cleaning.ipynb
│
├── screenshots/
│   ├── dashboard_overview.png
│   ├── funnel_analysis.png
│   └── kpi_cards.png
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🖼 Dashboard Preview

### Final Dashboard

![Dashboard](screenshots/dashboard_overview2.png)

### Funnel Analysis

![Funnel](screenshots/funnel_analysis.png)

### KPI Cards

![KPIs](screenshots/kpi_cards.png)

---

## 📊 Key Insights

* Total Visitors: 45,211
* Total Customers: 5,289
* Overall Conversion Rate: 11.7%
* Management and Technician roles showed strong customer conversions.
* Customers with different education levels exhibited varying conversion patterns.
* Campaign outcomes significantly influenced customer acquisition.
* Monthly trends revealed fluctuations in conversion performance.

---

## 🚀 How to Run

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Open Jupyter Notebook

```bash
jupyter notebook
```

### Run Analysis

Open:

```text
notebooks/marketing_funnel_cleaning.ipynb
```

---

## 👨‍💻 Author

**Sathvik**

Future Interns – Data Science & Analytics Internship

**Task 3: Marketing Funnel & Conversion Performance Analysis**
