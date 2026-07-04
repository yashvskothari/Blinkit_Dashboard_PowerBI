# 🛒 Blinkit Sales Analysis Dashboard

An interactive Business Intelligence dashboard built in **Power BI** to analyze Blinkit's sales performance, customer satisfaction, and inventory distribution. This project transforms raw retail data into meaningful business insights through interactive visualizations and KPI-driven analytics.

---
**Disclaimer :**
The dataset used in this project has not been independently verified and should not be considered an authoritative source for real-world analysis. It was used solely for learning, practice, and demonstrating Power BI dashboard development, data visualization, and analytical skills.
---

## Project Overview

The objective of this project is to perform a comprehensive analysis of Blinkit's retail data to identify trends, evaluate outlet performance, understand customer preferences, and support data-driven decision-making.

The dashboard enables users to interactively explore sales across outlet types, locations, item categories, fat content, and establishment years.

---

##  Business Objectives

- Analyze overall sales performance
- Measure customer satisfaction using ratings
- Study inventory distribution across outlet sizes
- Compare outlet performance based on location and type
- Identify top-performing product categories
- Build an interactive dashboard for business users

---

##  Key Performance Indicators (KPIs)

- 💰 Total Sales
- 💵 Average Sales
- 📦 Number of Items Sold
- ⭐ Average Customer Rating

---

##  Dashboard Features

### Sales Analysis
- Total Sales by Fat Content
- Total Sales by Item Type
- Total Sales by Outlet Establishment Year
- Sales by Outlet Location
- Percentage Sales by Outlet Size

### Outlet Analysis
- Outlet Type Comparison
- Outlet Location Performance
- Outlet Size Distribution

### Customer Analysis
- Average Rating
- Product Category Performance

### Interactive Features
- Dynamic Slicers
- Bookmark-based Reset Filters
- Interactive Navigation
- Responsive Visualizations

---

## 🛠 Tech Stack

| Tool             | Purpose                        |
|------------------|--------------------------------|
| Power BI Desktop | Dashboard Development ---------|
| Power Query      | Data Cleaning & Transformation-|
| DAX              | KPI Calculations---------------|
| SQL Server       | Data Analysis & Validation-----|
| Bookmarks        | Reset Filter Functionality-----|

---

##  Data Cleaning

Before visualization, the dataset was cleaned using SQL.

Data cleaning included:
- Standardizing Fat Content values
- Removing inconsistent category names
- Data validation
- Preparing aggregated datasets for reporting

Example:

```sql
UPDATE blinkit_data
SET Item_Fat_Content =
CASE
WHEN Item_Fat_Content IN ('LF','low fat') THEN 'Low Fat'
WHEN Item_Fat_Content='reg' THEN 'Regular'
ELSE Item_Fat_Content
END;
```

---

##  SQL Analysis Performed

The project includes SQL queries for:

- Total Sales
- Average Sales
- Number of Items
- Average Rating
- Sales by Item Type
- Sales by Outlet Type
- Sales by Outlet Size
- Sales by Outlet Location
- Pivot Analysis (Fat Content vs Outlet Location)

---

##  Business Insights

Some important insights derived from the dashboard include:

- Medium-sized outlets generated the highest overall sales.
- Tier 3 locations contributed significantly to total revenue.
- Fruits & Vegetables and Snack Foods were among the highest-selling product categories.
- Low Fat products slightly outperformed Regular products in overall sales.
- Supermarket Type 1 outlets consistently delivered the highest sales.
- Customer ratings remained consistently high across most outlet categories.

---

## Project Structure

```
Blinkit-Sales-Analysis/
│
├── Blinkit Dashboard.pbix
├── Blinkit_Data.xlsx
├── README.md
├── Query Documentation.docx
├── Business Requirement.pptx
└── images/
      dashboard.png
```

##  Skills Demonstrated

- Business Intelligence
- Power BI Dashboard Design
- Data Visualization
- SQL
- Power Query
- DAX
- Data Cleaning
- Data Modeling
- Dashboard UI/UX
- Business Analytics

---

##  Author

**Yash Vardhan Singh Kothari**
