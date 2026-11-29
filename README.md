# Amazon Sales Analysis in Tableau

An interactive two-page Tableau dashboard that analyses Amazon sales data across regions, countries, sales channels and time. It tracks the core business KPIs and shows where profit comes from.

![Homepage](homepage.png)

---

## 📌 Project Overview

The aim was to turn a raw sales CSV into a dashboard a business leader can read at a glance. The dashboard answers four questions:

- How much revenue and profit did the business generate?
- Which regions and countries drive the most profit?
- How does revenue split between online and offline channels?
- How have orders trended over time, and how long does shipping take?

---

## 📊 Key KPIs

| KPI | Value |
|---|---|
| 💰 Total Profit | **$797M** |
| 📈 Total Revenue | **$2.4B** |
| 📦 Units Sold | **9.1M** |
| 🚚 Average Shipping Time | **24.3 days** |

---

## 🗂️ Dashboard Pages

### 1. Homepage: Profit Overview
- KPI cards for profit, revenue, units sold and average shipping time
- **Profit by Region** bar chart
- **Profit by Country** filled map

### 2. Executive Page: Channel and Order Trends
- **Revenue by Sales Channel** (Online vs Offline)
- **Orders by Priority** (Critical, High, Medium, Low)
- **Orders per Year** by order date and ship date

![Executive Page](Executive%20Page.png)

---

## 🔍 Key Insights

- **Offline sales dominate:** the offline channel drove **~59% of total revenue**.
- **Orders peaked in 2012:** order volume reached its highest point in 2012 and declined in the years after.
- **Sub-Saharan Africa leads profit:** it is the most profitable region in the dataset.
- **Shipping takes about 3.5 weeks:** orders take an average of **24.3 days** from order date to ship date.

---

## 🧮 Calculations Used

| Field | Tableau Logic |
|---|---|
| Profit | `SUM([Total Revenue]) - SUM([Total Cost])` |
| Shipping Days | `DATEDIFF('day', [Order Date], [Ship Date])` |
| Average Shipping Time | `AVG([Shipping Days])` |
| Order Count | `COUNTD([Order ID])` |

> **Note:** "Shipping time" measures the gap between order date and ship (dispatch) date. The dataset does not include delivery dates.

---

## 🗃️ Dataset

**File:** `Amazon Sales data_Amazon Sales data.csv`

**Key columns:** Order ID, Order Date, Ship Date, Region, Country, Sales Channel, Order Priority, Units Sold, Total Revenue, Total Cost

**Coverage:** 2010 to 2017, multiple regions and 76 countries

---

## 🛠️ Tools

- **Tableau:** dashboard design, calculated fields, maps
- **CSV:** data source

---


## ▶️ How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/dalalaadi30/Amazon-Sales-Analysis-in-Tableau.git
   ```
2. Open `Amazon Dashboard.twb` in **Tableau Desktop** or **Tableau Public**.
3. If prompted, point the data source to `Amazon Sales data_Amazon Sales data.csv`.
4. Switch between the **Homepage** and **Executive Page** tabs to explore.

---
