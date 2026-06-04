# 🛒 Retail Sales Performance Analysis

> An end-to-end data analytics project analyzing sales, profit, and discount patterns across product categories, regions, and customer segments using **Power BI** and **Excel**.

---

![alt text](image.png)

## 📌 Project Overview 

This project simulates the role of a data analyst at a mid-size retail chain. The objective is to identify which products, regions, and time periods drive revenue and where underperformance exists to support data-driven decision making.

**Core business question:**
> *"Where is the business making money, where is it losing it, and why?"*

---

## 🔍 Key Findings

- 📈 **Technology** is the most profitable category, delivering high margins despite moderate discounting
- 📉 **Furniture** (especially Tables and Bookcases) consistently generates losses due to aggressive discounting
- 🌍 The **West region** leads in total sales, but **Central** shows stronger margin efficiency (Technology Category)
- 💸 A clear negative correlation exists between **discount rate and profit** every 10% increase in discount reduces profit margin significantly
- 🏢 **Home Office** customers generate higher average order values than Consumer or Corporate segments

![alt text](image-1.png)

---

## 🗂️ Project Structure

```
Store/
│
├── data/
│   └── superstore.csv          # Original dataset (Kaggle Superstore)
│
├── powerbi/
│   └── StoreProject.pbix # Final Power BI dashboard
│
└── README.md
```

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Excel** | Initial data exploration, pivot tables, KPI validation |
| **Power Query** | Data cleaning, transformation, and shaping (inside Power BI) |
| **DAX** | Calculated measures and KPIs |
| **Power BI Desktop** | Dashboard design and data storytelling |

---

## 📊 Dashboard Pages

### Page 1 — Executive Overview
High-level snapshot of business performance:
- KPI cards: Total Sales, Total Profit, Profit Margin %, Total Orders, Avg Order Value
- Sales & Profit trend by month (dual-axis line chart)
- Sales breakdown by Category and Region
- Top 10 products by profit

### Page 2 — Deep Dive Analysis
Diagnostic layer to identify problems and opportunities:
- Profit Margin by Sub-Category (color-coded: `#2ECC71` positive / `#E74C3C` negative)
- Discount vs Profit scatter plot with trend line
- Sales by Customer Segment
- Bottom 3 Sub-Categories by Profit
- TOP 3 Sub-Categories by Profit

---

## 🧹 Data Cleaning Steps (Power Query)


1. Corrected data types (dates, decimals, integers)
2. Renamed columns for consistency (e.g. `Sub-Category` → `Sub_Category`)
3. Created a `Profit Margin %` calculated column
4. Extracted `Year` and `Month` from `Order Date` for time intelligence

---

## 📐 DAX Measures

```dax
Total Sales = SUM('Orders'[Sales])

Total Profit = SUM('Orders'[Profit])

Profit Margin % = DIVIDE(SUM('Orders'[Profit]), SUM('Orders'[Sales]), 0)

Avg Discount = AVERAGE('Orders'[Discount])

Avg Order Value = DIVIDE([Total Sales], DISTINCTCOUNT('Orders'[Order ID]), 0)

```

---

## 📁 Dataset

**Source:** [Kaggle — Sample Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

| Field | Description |
|-------|-------------|
| Order ID | Unique order identifier |
| Order Date | Date of purchase |
| Category / Sub-Category | Product classification |
| Sales | Revenue per line item |
| Profit | Profit per line item |
| Discount | Discount applied (0–1 scale) |
| Region | US geographic region |
| Segment | Customer type (Consumer / Corporate / Home Office) |

---

## 💡 Business Recommendations

1. **Re-evaluate the Furniture pricing strategy**  Tables and Bookcases should have discount caps or be re-priced to recover margin
2. **Prioritize Technology upsell** — highest ROI category with low discount dependency
3. **Audit Central region operations** — strong margin efficiency suggests best practices worth replicating elsewhere
4. **Limit discounts above 30%** — scatter analysis shows profit turns negative beyond this threshold for most sub-categories

---

## 👤 Author

**Aiman-Said Chebli**
Operations Analyst | Data Analytics Enthusiast

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://www.linkedin.com/in/aiman-said-chebli-952935283/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black)](https://github.com/AimanSaidChebli)

---

*Last updated: June 2026*