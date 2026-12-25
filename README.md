# Power BI – Sales & Profit Analysis

**Module End Evaluation (Total Marks: 15)**  
**Dataset:** `SalesData_1000Rows_WithIssues_copy.csv`

This repository contains my Power BI project built to clean raw sales data, create meaningful visualizations, and perform DAX calculations for deeper business insights.

---

## Project Objectives & Tasks Completed

### Q1: Data Cleaning and Loading (5 Marks)
Imported the raw dataset (`SalesData_1000Rows_WithIssues_copy.csv`) containing missing values, duplicate entries, and inconsistent date formats into **Power Query Editor** and performed the following steps:
- Handled missing values across columns.
- Removed duplicate order rows.
- Standardized the `OrderDate` column to a consistent date format.
- Loaded the cleaned dataset into the Power BI data model.

---

### Q2: Visualizations and Insights (5 Marks)
Created an interactive dashboard page (**Sales & Profit Overview**) arranged in a clean 2×2 grid layout:

1. **Orders by Region (Pie Chart)**
   - Displays order distribution across regions.
   - **Breakdown:** East (`26.2%`), South (`25.5%`), West (`23%`), North (`22.9%`), and Unknown (`2.4%`).

2. **Top 5 Products by Orders (Column Chart)**
   - Displays the top 5 trending products based on the number of times each product was ordered.
   - **Products:** `Monitor`, `Laptop`, `Bookshelf`, `Cabinet`, and `Headphones`.

3. **Profit Trend by Year (Line Chart)**
   - Tracks profit trends over time from ~1970 to 2020+.
   - Formatted with clear data labels (values only, e.g., `142K`, `140K`, `136K`, etc.) and readable axes.

---

### Q3: DAX Calculations (5 Marks)
Applied DAX to build calculated model elements:

#### a) Calculated Table — `EastRegionOrders`
Filters and displays only the orders from the **East** region (**262 rows**).

    EastRegionOrders =
    FILTER(
        SalesData_1000Rows_WithIssues_copy,
        SalesData_1000Rows_WithIssues_copy[Region] = "East"
    )

#### b) Calculated Column — `ProfitCostDifference`
Computes the row-level difference between the `Profit` and `Cost` columns.

    ProfitCostDifference =
    SalesData_1000Rows_WithIssues_copy[Profit] - SalesData_1000Rows_WithIssues_copy[Cost]

#### c) Calculated Measure — `TotalProfit`
Calculates the total profit earned across the dataset (verified via a **Total Profit** KPI Card showing **`5.14M`**).

    TotalProfit = SUM(SalesData_1000Rows_WithIssues_copy[Profit])

---

## Dashboard Layout (`Sales & Profit Overview`)

| Position | Visual Title | Visual Type | Key Metric / Insight |
| :--- | :--- | :--- | :--- |
| **Top-Left** | Total Profit | KPI Card | `5.14M` |
| **Top-Right** | Orders by Region | Pie Chart | Regional share (`East` highest at `26.2%`) |
| **Bottom-Left** | Profit Trend by Year | Line Chart | Annual profit fluctuations (~1970–2020+) |
| **Bottom-Right** | Top 5 Products by Orders | Column Chart | `Monitor`, `Laptop`, `Bookshelf`, `Cabinet`, `Headphones` |

---

## Tools & Technologies
- **Microsoft Power BI Desktop** (Power Query Editor, Data Modeling, DAX, Report View)
- **Dataset:** `SalesData_1000Rows_WithIssues_copy.csv`
