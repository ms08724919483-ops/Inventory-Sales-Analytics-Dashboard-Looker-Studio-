# Inventory & Sales Analytics Dashboard (Looker Studio)

## 📊 Project Overview

This project analyzes inventory and sales performance using a real-world retail dataset and visualizes business insights through an interactive Looker Studio dashboard.

The goal is to monitor revenue trends, inventory health, and stock risks to support data-driven decision making.

---

## 📁 Project Structure

```
inventory-sales-looker-studio-dashboard/
│
├── data/
│   ├── inventory_sales_raw.csv
│   └── inventory_sales_cleaned.csv
│
├── reports/
│   └── Sales_Overview_Dashboard.pdf
│
└── README.md
```

---

## 🧹 Data Cleaning Performed

The raw dataset was cleaned before analysis using Excel / Power Query:

* Removed duplicate records
* Handled missing/null values
* Converted date columns to proper date format
* Standardized numeric data types
* Calculated Revenue = Units Sold × Unit Price
* Created inventory health metrics:

### Days of Cover Formula

```
DaysOfCover = OnHandStock / UnitsSold
```

### Low Stock Flag Logic

```
LowStockFlag = 1 if DaysOfCover < 7
LowStockFlag = 0 otherwise
```

---

## 📈 Dashboard KPIs

The Looker Studio dashboard includes:

* Total Revenue
* Total Orders
* Average Days of Cover
* Low Stock Count
* Revenue by Category
* Profit by Category
* Monthly Revenue Trend
* Inventory Health Table

## 📊 Dashboards
<img width="786" height="591" alt="image" src="https://github.com/user-attachments/assets/2ee754e1-e99e-46e7-9c77-514ecda253d1" />
<img width="787" height="586" alt="image" src="https://github.com/user-attachments/assets/fdcb8fd1-346f-4186-8b7d-d20dcca35c9a" />


## 💡 Key Insights

* Certain product categories generate the majority of revenue
* Inventory risk is visible through low Days of Cover SKUs
* Monthly revenue shows upward trend patterns
* Some SKUs require urgent replenishment

---

## 🛠 Tools Used

* Excel / Power Query (Data Cleaning)
* Looker Studio (Data Visualization)
* GitHub (Project Version Control)

---


## Business Recommendations
- Replenish SKUs with DaysOfCover < 7 immediately
- Focus marketing on high-profit categories
- Monitor slow-moving inventory to reduce holding cost

## 🚀 How to Reproduce

1. Load `inventory_sales_cleaned.csv` into Looker Studio
2. Use Date field for time-series charts
3. Aggregate Revenue using SUM
4. Create calculated metrics for inventory analysis

---

## 📬 Contact
**Manish Sharma**  
🔗 LinkedIn: https://www.linkedin.com/in/manish-sharma-552b892b7/  
🔗 GitHub: https://github.com/ms08724919483-ops

This project is part of my data analytics portfolio.


