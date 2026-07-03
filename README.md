# Bank Customer Churn Analysis Dashboard

An interactive Power BI dashboard analyzing churn behavior across ~10,000 bank customers, built to identify high-risk customer segments and support data-driven retention strategy.

## 📊 Overview

This dashboard explores customer churn patterns using demographic, financial, and engagement data. It combines DAX-driven KPIs with interactive visuals to let users explore churn drivers dynamically, without needing separate charts for each dimension.

## 🎯 Key Features

- **KPI Cards:** Churn Rate, Total Balance, Total Points Earned, and Credit Card Usage Rate — all calculated using custom DAX measures
- **Dynamic Axis Switching:** Implemented using Power BI Field Parameters, allowing users to toggle the x-axis (e.g., Age, Tenure) without duplicating visuals
- **Demographic Breakdowns:** Customer distribution by Gender and Geography (pie charts)
- **Churn Analysis by Age Group:** Combo chart showing customer count alongside churn rate trends across age groups
- **Engagement Insights:** Donut charts showing exited customers and active member rate by gender
- **Interactive Filtering:** Slicers for Geography, Card Type, Gender, and Customer ID

## 🛠️ Tools & Techniques

- **Power BI Desktop** — dashboard design and visualization
- **DAX** — custom measures for Churn Rate, Active Member Rate, Credit Card Usage Rate
- **Power Query** — data cleaning and transformation
- **Field Parameters** — dynamic, user-controlled axis switching

## 📁 Dataset

The dataset contains ~10,000 bank customer records including fields such as Customer ID, Geography, Gender, Age, Tenure, Balance, Card Type, Points Earned, and Exited status (churn flag).

## 📌 Key Insight

Churn rate rises sharply with age — customers in the 51–70 age bracket show a noticeably higher churn rate compared to younger age groups, despite lower customer volume in that segment. This suggests retention efforts should focus on engaging older customers rather than assuming younger, higher-volume segments are the primary risk.

## 📎 Files

- `customer.pbix` — full Power BI project file (open in Power BI Desktop to explore)

---
**Author:** Sakshi Sahu
