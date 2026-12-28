# 🛒 Supermart Grocery Sales Dashboard

> An interactive Microsoft Excel dashboard built on a 9,994-row retail sales dataset, delivering actionable insights across sales performance, product categories, regional distribution, and profitability.

---

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [Project Objectives](#project-objectives)
3. [Tools & Technologies](#tools--technologies)
4. [Key Features & Dashboard KPIs](#key-features--dashboard-kpis)
5. [Analysis Sections](#analysis-sections)
6. [Dashboard Preview](#dashboard-preview)
7. [Project Folder Structure](#project-folder-structure)
8. [Dataset Description & Data Fields](#dataset-description--data-fields)
9. [How to Download & Use the Dashboard](#how-to-download--use-the-dashboard)
10. [Key Business Insights & Project Outcomes](#key-business-insights--project-outcomes)

---

## 📌 Project Overview

The **Supermart Grocery Sales Dashboard** is a comprehensive retail analytics project that transforms raw transactional grocery data into a visually compelling, interactive Excel dashboard. The dataset covers grocery sales transactions from a supermart chain operating across multiple Indian states and regions, containing **9,994 order records** spanning categories such as Beverages, Snacks, Bakery, Dairy, and more.

This project demonstrates end-to-end data analytics skills — from raw data cleaning and transformation, through exploratory analysis, to a polished, presentation-ready dashboard — using **Microsoft Excel alone**, without any third-party BI tool.

---

## 🎯 Project Objectives

- Analyse total sales revenue, profit, and discount patterns across time, region, and product category.
- Identify the top-performing and underperforming product sub-categories.
- Understand geographic sales distribution at both state and regional levels.
- Measure the impact of discount strategies on profit margins.
- Deliver a single-screen, interactive dashboard suitable for business stakeholders and portfolio showcasing.

---

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| **Microsoft Excel** | Primary tool for data storage, cleaning, analysis, and dashboard creation |
| **Excel PivotTables** | Data aggregation and cross-tabulation |
| **Excel PivotCharts** | Dynamic charting linked to PivotTables |
| **Excel Slicers & Timelines** | Interactive filtering by category, region, and date |
| **Conditional Formatting** | Visual highlighting of KPI thresholds |
| **Excel Formulas** | SUMIFS, COUNTIFS, IF, VLOOKUP, INDEX-MATCH for custom metrics |
| **Data Visualisation** | Bar charts, pie/donut charts, line charts, map charts |
| **Data Analytics** | Trend analysis, profitability analysis, geographic analysis |

---

## 📊 Key Features & Dashboard KPIs

### Interactive Controls
- **Category Slicer** — filter the entire dashboard by product category.
- **Region Slicer** — drill down into North, South, East, or West regional performance.
- **Date Timeline** — filter data by order date range (monthly / quarterly / yearly).

### Headline KPI Cards
| KPI | Description |
|---|---|
| **Total Sales** | Aggregate revenue across all orders |
| **Total Profit** | Net profit after discounts |
| **Total Orders** | Count of unique order transactions |
| **Average Discount (%)** | Mean discount applied across orders |
| **Profit Margin (%)** | Profit as a percentage of total sales |

---

## 🔍 Analysis Sections

### 1. Sales Analysis
- Monthly and yearly sales trend (line chart) to identify seasonality.
- Top 10 cities by total sales revenue.
- Sales split by region (North / South / East / West).
- Year-over-year sales growth comparison.

### 2. Product Analysis
- Sales and profit contribution by **Category** (Beverages, Snacks, Bakery, Dairy, etc.).
- Sub-category level breakdown to pinpoint high-revenue SKUs.
- Best-selling vs. low-selling product groups (bar chart ranking).

### 3. Profit & Discount Analysis
- Profit distribution by category and sub-category.
- Discount band analysis — correlation between discount depth and profit margin erosion.
- Identification of categories where heavy discounting hurts profitability.
- Profit margin comparison across regions.

### 4. Geographic Analysis
- State-wise sales heatmap / distribution chart.
- Region-wise total sales and profit comparison.
- Top 5 states by revenue contribution.
- Identification of underperforming geographies for targeted strategy.

---

## 📸 Dashboard Preview

![Supermart Grocery Sales Dashboard](dashboard/Supermart_Grocery_Sales_Dashboard.png)

> *Interactive slicers for Category, Region, and Date allow dynamic filtering of all charts and KPIs simultaneously.*

---

## 📁 Project Folder Structure

```
supermart-grocery-sales/
│
├── data/
│   └── Supermart_Grocery_Sales_Raw_Data.csv    # Original raw transactional dataset (9,994 rows)
│
├── dashboard/
│   ├── Supermart_Dashboard_Manik_Dey.xlsx       # Interactive Excel dashboard (main deliverable)
│   └── Supermart_Grocery_Sales_Dashboard.png   # Static screenshot/preview of the dashboard
│
├── reports/
│   └── Supermart_Grocery_Sales_Dashboard.pdf   # PDF export of the finished dashboard
│
├── .gitignore                                   # Excludes temp files, lock files, OS artefacts
└── README.md                                    # Project documentation (this file)
```

### File Descriptions

| File | Description |
|---|---|
| `data/Supermart_Grocery_Sales_Raw_Data.csv` | The source dataset containing all 9,994 order transactions with 11 fields per record. This is the unmodified raw data used as input to the dashboard. |
| `dashboard/Supermart_Dashboard_Manik_Dey.xlsx` | The main project deliverable — a fully interactive Excel workbook containing the cleaned data, PivotTables, PivotCharts, slicers, and the final dashboard sheet. |
| `dashboard/Supermart_Grocery_Sales_Dashboard.png` | A high-resolution static image of the completed dashboard for quick preview without opening Excel. |
| `reports/Supermart_Grocery_Sales_Dashboard.pdf` | A PDF export of the dashboard for sharing with stakeholders who do not have Excel. |
| `.gitignore` | Prevents Excel temporary lock files (`~$*.xlsx`), OS cache files, and other non-essential artefacts from being committed. |
| `README.md` | Complete project documentation covering objectives, methodology, file structure, and business insights. |

---

## 📂 Dataset Description & Data Fields

**File:** `data/Supermart_Grocery_Sales_Raw_Data.csv`  
**Records:** 9,994 orders  
**Source:** Supermart retail chain, India

| Field | Data Type | Description |
|---|---|---|
| `Order ID` | Text | Unique identifier for each sales transaction (e.g., OD1, OD2) |
| `Customer Name` | Text | Name of the customer who placed the order |
| `Category` | Text | High-level product category (e.g., Beverages, Oil & Masala, Snacks) |
| `Sub Category` | Text | More granular product grouping within a category (e.g., Health Drinks, Masalas) |
| `City` | Text | City where the order was placed / delivered |
| `Order Date` | Date | Date the order was placed (DD-MM-YYYY format) |
| `Region` | Text | Geographic region — North, South, East, or West |
| `Sales` | Numeric | Gross sales revenue for the order (INR) |
| `Discount` | Numeric | Discount applied as a decimal fraction (e.g., 0.12 = 12%) |
| `Profit` | Numeric | Net profit earned on the order after discount (INR) |
| `State` | Text | Indian state where the order originated |

---

## 💾 How to Download & Use the Dashboard

### Option 1 — Download from GitHub
1. Navigate to the repository: [github.com/manik-dey-89/supermart-grocery-sales](https://github.com/manik-dey-89/supermart-grocery-sales)
2. Click the green **`<> Code`** button → **Download ZIP**.
3. Extract the ZIP to any local folder.
4. Open `dashboard/Supermart_Dashboard_Manik_Dey.xlsx` in **Microsoft Excel 2016 or later** (Excel 365 recommended for full slicer and chart compatibility).

### Option 2 — Clone via Git
```bash
git clone https://github.com/manik-dey-89/supermart-grocery-sales.git
cd supermart-grocery-sales
```
Then open `dashboard/Supermart_Dashboard_Manik_Dey.xlsx`.

### Using the Dashboard
1. **Enable Content / Macros** if prompted (required for slicers to function).
2. Navigate to the **Dashboard** sheet tab.
3. Use the **Category**, **Region**, and **Date** slicers to filter all visuals simultaneously.
4. Hover over chart elements for detailed tooltips.
5. The raw data lives in the **Data** sheet — do not modify column headers or data structure, as PivotTables reference named ranges.

> **Note:** The dashboard is read-only by design. All calculations are Excel-native (PivotTables + formulas) — no macros or external data connections are required.

---

## 💡 Key Business Insights & Project Outcomes

### Business Insights

1. **Beverages & Snacks are revenue leaders** — these two categories consistently contribute the largest share of total sales, making them priority focus areas for supply chain and marketing investment.

2. **Southern region drives the highest sales volume**, while the Northern region shows higher average profit margins per order — indicating different pricing and discount strategies are in play.

3. **Discount depth beyond 20% significantly erodes margins** — several sub-categories show negative or near-zero profit when discounts exceed 25%, suggesting a need to cap promotional discounting.

4. **Top 5 states account for a disproportionate share of revenue** — Tamil Nadu, Karnataka, Maharashtra, Telangana, and Andhra Pradesh together generate the majority of sales, pointing to geographic concentration risk.

5. **Q4 seasonal uplift is visible** — sales volumes spike in October–December, likely driven by festive season demand, providing a clear signal for inventory planning.

6. **Oil & Masala sub-category (Masalas)** has a healthy profit margin despite moderate sales volume, making it an efficient contributor to overall profitability.

### Project Outcomes

- Delivered a **single-screen, fully interactive dashboard** that consolidates 9,994 transaction records into actionable business intelligence.
- Demonstrated proficiency in **Excel-based data analytics** without reliance on external BI tools such as Power BI or Tableau.
- Produced a **portfolio-ready project** showcasing skills in data cleaning, PivotTable design, chart creation, dashboard layout, and business storytelling.
- Created **reusable documentation** (this README) suitable for professional GitHub portfolios and job applications in Data Analytics roles.

---

## 👤 Author

**Manik Dey**  
Data Analyst | Microsoft Excel | Data Visualisation  
📂 [GitHub Profile](https://github.com/manik-dey-89)

---

## 📄 License

This project is shared for educational and portfolio purposes. The dataset is used for academic analysis only.

---

*Last updated: December 2026*
