# 📊 Amazon Sales Analysis in Tableau

An interactive two-page Tableau dashboard on Amazon sales data. It tracks the core business KPIs (profit, revenue, units sold and shipping time) and breaks profit down by region, country, sales channel and year.

![Homepage](homepage.png)

---

## 📌 Project Overview

The goal was to turn a raw sales CSV into a dashboard a business leader can read at a glance. It answers four questions:

1. How much revenue and profit did the business generate?
2. Which regions and countries drive the most profit?
3. How does revenue split between online and offline channels?
4. How have orders trended over time, and how long does shipping take?

---

## 🎯 Key KPIs

| KPI | Value |
|---|---|
| 💰 Total Profit | **$797M** |
| 📈 Total Revenue | **$2.4B** |
| 📦 Units Sold | **9.1M** |
| 🚚 Average Shipping Time | **24.3 days** |

> Figures are computed on all 1,710 rows of the source file, matching the dashboard. See [Data Validation](#-data-validation) for the deduplicated values.

---

## 🔍 Key Insights

- **🌍 Sub-Saharan Africa leads regional profit.** It is the most profitable region on the dashboard, and the profit map shows how profit is distributed across countries.
- **🏬 Offline drives the business.** The offline channel generated **~59% of total revenue**, compared with ~41% online.
- **📅 Orders peaked in 2012.** Order volume reached its highest point in 2012 and declined in the following years.
- **🚚 Shipping takes about 3.5 weeks.** Orders take an average of **24.3 days** from order date to ship date.

---

## 🗂️ Dashboard Pages

### 1. Homepage: Profit Overview
- KPI cards: profit, revenue, units sold, average shipping time
- **Profit by Region** bar chart
- **Profit by Country** filled map

### 2. Executive Page: Channel and Order Trends
- **Revenue by Sales Channel** (Online vs Offline)
- **Orders by Priority** (Critical, High, Medium, Low)
- **Orders per Year** by order date and ship date

![Executive Page](Executive%20Page.png)

---

## 🧮 Calculated Fields

| Field | Tableau Logic |
|---|---|
| Profit | `SUM([Total Revenue]) - SUM([Total Cost])` |
| Revenue | `SUM([Total Revenue])` |
| Units Sold | `SUM([Units Sold])` |
| Shipping Days | `DATEDIFF('day', [Order Date], [Ship Date])` |
| Average Shipping Time | `AVG([Shipping Days])` |
| Order Count | `COUNTD([Order ID])` |

> "Shipping time" measures order date to ship (dispatch) date. The dataset has no delivery date.

---

## ✅ Data Validation

Before finalising the analysis, I checked the grain of the data (one row per order):

| Check | Finding |
|---|---|
| Total rows | 1,710 |
| Unique Order IDs | 100 |
| Exact duplicate rows | 1,610 |
| Region labels | Angola and Senegal are tagged with the region "India" |

**Impact on KPIs:**

| KPI | All rows (dashboard) | Deduplicated (100 orders) |
|---|---|---|
| Profit | $797.1M | $44.2M |
| Revenue | $2,409.7M | $137.3M |
| Units Sold | 9,092,169 | 512,871 |
| Avg Shipping Days | 24.31 | 23.36 |

**What holds either way:** offline is the larger channel, and orders peak in 2012.
**What changes:** the regional ranking. Deduplicated, Europe narrowly leads Sub-Saharan Africa. Reassigning the two mislabeled orders puts Sub-Saharan Africa back in first place.

**Takeaway:** a dashboard is only as reliable as its data grain. Checking `COUNT` against `COUNTD([Order ID])` is now my first step on any dataset.

---

## 🗃️ Dataset

- **File:** `Amazon Sales data_Amazon Sales data.csv`
- **Columns:** Order ID, Order Date, Ship Date, Region, Country, Item Type, Sales Channel, Order Priority, Units Sold, Unit Price, Unit Cost, Total Revenue, Total Cost, Total Profit
- **Coverage:** February 2010 to June 2017, 76 countries

---

## 🛠️ Tools

- **Tableau:** dashboard design, calculated fields, maps, KPI cards
- **CSV:** data source

---

## 📁 Repository Structure

```
├── Amazon Dashboard.twb                     # Tableau workbook
├── Amazon Sales data_Amazon Sales data.csv  # Source dataset
├── homepage.png                             # Homepage dashboard screenshot
├── Executive Page.png                       # Executive page screenshot
├── LICENSE                                  # Apache-2.0
└── README.md
```

---

## ▶️ How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/dalalaadi30/Amazon-Sales-Analysis-in-Tableau.git
   ```
2. Open `Amazon Dashboard.twb` in **Tableau Desktop** or **Tableau Public**.
3. If prompted, point the data source to `Amazon Sales data_Amazon Sales data.csv`.
4. Switch between the **Homepage** and **Executive Page** tabs.

---

## 🚀 Future Improvements

- Add interactive filters for region, year and item type
- Analyse profit margin by item type
- Connect to a live data source instead of a static CSV

---

## 📄 License

Licensed under the Apache-2.0 License. See [LICENSE](LICENSE).
