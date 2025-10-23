# 🧾 Vendor Sales & Inventory Analysis

A complete **data engineering and analytics project** that integrates vendor purchase, sales, and inventory data into a unified warehouse, followed by in-depth **exploratory data analysis (EDA)** and **statistical insights**.  

This project demonstrates how to build an **ETL (Extract, Transform, Load)** pipeline using Python, SQL, and Pandas — transforming raw transactional data into business-ready insights for **vendor performance**, **profitability**, and **inventory optimization**.

---

## 🧱 Project Overview

The workflow automates:
1. **Data ingestion** from multiple source tables (`purchases`, `sales`, `vendor_invoice`, and `purchase_prices`).
2. **Data cleaning** and **feature engineering** to create a consolidated vendor summary.
3. **Exploratory analysis** and **visual storytelling** through Jupyter notebooks.

The resulting SQLite database (`inventory.db`) acts as a single source of truth for all downstream analytics.

---

## 📁 Project Structure

| File | Description |
|------|--------------|
| `get_vendor_summary.py` | Core ETL pipeline — reads from multiple tables, performs SQL joins and transformations, cleans the data, creates new features, and writes the final table (`vendor_sales_summary`) back to the SQLite database. |
| `analysis.ipynb` | Jupyter notebook performing EDA, visualization, and hypothesis testing on the cleaned dataset. |
| `logs/` | Contains log files generated during ETL (`logs/get_vendor_summary.log`). |
| `data/` | Folder where raw CSV files are stored (e.g., `purchases.csv`, `sales.csv`, `vendor_invoice.csv`, `purchase_prices.csv`). |
| `inventory.db` | SQLite database generated after ETL completion. |

---

## ⚙️ Data Pipeline (ETL)

### 🧩 1. SQL Data Consolidation
The `create_vendor_summary()` function uses a **Common Table Expression (CTE)** query to merge and aggregate data:

- **FreightSummary:** Freight cost per vendor (`vendor_invoice`)
- **PurchaseSummary:** Purchase metrics, joined with price and volume (`purchases`, `purchase_prices`)
- **SalesSummary:** Sales quantity, dollars, price, and tax (`sales`)

These are joined into a single vendor-level summary table.

---

### 🧼 2. Data Cleaning & Feature Engineering

The `clean_data()` function standardizes data types, fills nulls, trims whitespace, and adds analytical fields:

| Column | Formula | Description |
|--------|----------|-------------|
| `GrossProfit` | `TotalSalesDollars - TotalPurchaseDollars` | Profit before overhead costs |
| `ProfitMargin` | `(GrossProfit / TotalSalesDollars) * 100` | Percentage margin |
| `StockTurnover` | `TotalSalesQuantity / TotalPurchaseQuantity` | Inventory movement speed |
| `SalesToPurchaseRatio` | `TotalSalesDollars / TotalPurchaseDollars` | Revenue-to-cost ratio |

---

### 🗄️ 3. Database Ingestion

The cleaned DataFrame is ingested into the SQLite database as the table `vendor_sales_summary`.  
Existing tables are replaced to maintain data freshness.

Logging captures each pipeline step in `logs/get_vendor_summary.log`.

---

## 📊 Exploratory Data Analysis (EDA)

Performed in `analysis.ipynb` using **Pandas**, **Seaborn**, and **Matplotlib**.

### 🔝 1. Top Vendors & Brands
- Identify the top 10 vendors and brands by total sales.
- Visualized with bar charts and dynamic labels (in millions or thousands).

### 🧮 2. Vendor Contribution (Pareto Analysis)
- Calculates each vendor’s contribution to total purchase dollars.
- Reveals that **top 10 vendors contribute ~65.69%** of total purchases.
- Visualized with a **Pareto chart** (bar for contribution %, line for cumulative contribution) and a **donut chart**.

### 💰 3. Brand Profitability
- Classifies brands using a **2×2 performance matrix**:
  - High/Low Profit Margin
  - High/Low Sales Volume  
- Identifies *target brands* — high-margin but low-sales opportunities.

### 📦 4. Bulk Purchasing & Cost Efficiency
- Tests whether larger purchase quantities yield lower unit prices.
- Uses a **boxplot** across “Small”, “Medium”, and “Large” purchase bins.

### 🏬 5. Inventory Insights
- Computes **UnsoldInventoryValue** to quantify locked capital.
- Example finding: **$2.71M** tied up in slow-moving stock.
- Highlights vendors with the largest unsold inventory.

### 🧠 6. Hypothesis Testing: Profit Margin vs. Sales
- **Question:** Do top-performing vendors have higher profit margins?
- **Method:** Welch’s t-test (unequal variance).
- **Result:** Determines if sales volume significantly affects profit margin.
- Visualized with overlaid **histograms** and **confidence intervals**.

---

## 🧰 Tech Stack

| Category | Tools |
|-----------|-------|
| **Language** | Python 3 |
| **Data Handling** | pandas, numpy |
| **Database** | sqlite3 |
| **Visualization** | matplotlib, seaborn |
| **Statistics** | scipy.stats |
| **Logging** | logging |
| **Environment** | Jupyter Notebook |

---

## 🚀 How to Run the Project

### 1️⃣ Install Dependencies
```bash
pip install pandas numpy matplotlib seaborn scipy
