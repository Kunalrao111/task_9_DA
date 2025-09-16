# Task 9 — Sales Trend Analysis Using Aggregations

## **Overview**
This project performs a detailed time‑based analysis of online sales data using **SQLite** within a **Jupyter Notebook**.  
The goal is to identify monthly revenue and order volume trends, uncover peak sales periods, and understand customer buying patterns over time.

---

## **Dataset**
- **Rows:** 240 transactions
- **Columns:**
  - `Transaction ID` — unique order identifier
  - `Date` — transaction date (ISO format)
  - `Product Category` — category of product sold
  - `Product Name` — specific product sold
  - `Units Sold` — quantity sold
  - `Unit Price` — price per unit
  - `Total Revenue` — transaction revenue
  - `Region` — geographic region
  - `Payment Method` — payment type

---

## **Steps Performed**
1. **Data Import**
   - Loaded CSV into SQLite database (`sales.db`) using Pandas.
   - Normalized `Date` column to ISO format for compatibility with `strftime()`.

2. **Monthly Aggregations**
   - Calculated **total revenue** and **distinct order count** per month.
   - Identified **top months** by revenue.

3. **Category Breakdown**
   - Grouped by both month and product category.
   - Created a pivot table for month × category revenue.

4. **Visualization**
   - Generated a **Seaborn heatmap** showing monthly revenue by product category.

---

## **Key Insights**
- **Peak Months:** January and March had the highest revenues, driven by Electronics and Home Appliances.
- **Category Leaders:** Electronics consistently dominated revenue, with strong contributions from Home Appliances.
- **Seasonality:** Early‑year months outperformed mid‑year months, suggesting seasonal demand or promotions.

---

## **Technologies Used**
- Python (Pandas, SQLite3, Seaborn, Matplotlib)
- SQLite
- Jupyter Notebook

---

## **How to Run**
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/task_9_DA.git
