# 📦 E-Commerce Delivery Performance Analytics

> Analyzing 38,854 delivery transactions to uncover logistics inefficiencies, improve On-Time Delivery (OTD), and optimize courier performance across global regions.

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Dataset](#dataset)
- [Key Findings](#key-findings)
- [KPIs Defined](#kpis-defined)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [How to Run](#how-to-run)
- [Dashboard](#dashboard)
- [Business Questions Answered](#business-questions-answered)
- [Recommendations](#recommendations)

---

## 🔍 Project Overview

A leading e-commerce company was experiencing inconsistencies in delivery performance across regions, product categories, and courier partners. Despite strong revenue growth, a significant share of orders were arriving late — driving customer complaints, higher return rates, and erosion of brand trust.

This project delivers an end-to-end data analytics solution:
- **Data Cleaning & Transformation** (Python)
- **SQL-based Analysis** for KPI extraction
- **Interactive Dashboard** (Power BI / HTML) for stakeholder reporting
- **Actionable Recommendations** for logistics optimization

---

## 💼 Business Problem

> *"How can the company leverage delivery and operational data to identify inefficiencies, improve on-time delivery performance, and optimize logistics strategies to enhance customer satisfaction?"*

The management team lacked a centralized system to monitor key logistics metrics such as delivery timelines, delay frequency, and courier efficiency — and needed to understand how factors like delivery distance, regional demand, and courier performance affect service quality.

---

## 📊 Dataset

| Attribute | Details |
|---|---|
| **File** | `cleaned_ecommerce_delivery.xls` |
| **Rows** | 38,854 transactions |
| **Period** | July 2023 – December 2024 (18 months) |
| **Regions** | Asia, Europe, North America |
| **Categories** | Electronics, Clothing, Books, Toys, Home Appliances |

**Key Columns:**

| Column | Description |
|---|---|
| `Transaction_ID` | Unique order identifier |
| `Transaction_Date` | Order placement date |
| `Delivery_Date` | Actual delivery date |
| `Expected_Delivery_Date` | Promised delivery date |
| `Delivery_Status` | `On-Time` or `Late` |
| `Region` | Geographic region |
| `Category` | Product category |
| `Revenue` | Order revenue (USD) |
| `Units_Sold` | Number of units per order |
| `Discount_Applied` | Discount rate applied |
| `Ad_Spend`, `Ad_CTR`, `Ad_CPC` | Marketing performance metrics |

---

## 📈 Key Findings

| Metric | Value | Benchmark |
|---|---|---|
| **On-Time Delivery (OTD) %** | 39.4% | ≥ 85% |
| **Late Delivery Rate** | 60.6% | < 15% |
| **Total Late Orders** | 23,548 of 38,854 | — |
| **Avg Delivery Time** | 3.99 days | ≤ 3.0 days |
| **Avg Delay Duration** | 1.97 days (late orders only) | 0 |
| **Avg Revenue per Order** | $537 | — |

**Regional Performance:**

| Region | Late Rate | Avg Delivery Time |
|---|---|---|
| Europe | 60.79% | 4.00 days |
| Asia | 60.77% | 4.01 days |
| North America | 60.31% | 3.96 days |

> ⚠️ Uniform delay rates across all regions indicate a **systemic supply chain issue**, not a region-specific problem.

**Category Performance (Late Rate):**

| Category | Late Rate | OTD % |
|---|---|---|
| Toys | 63.5% | 36.5% |
| Electronics | 60.9% | 39.1% |
| Home Appliances | 60.1% | 39.9% |
| Books | 59.4% | 40.7% |
| Clothing | 59.1% | 40.9% |

---

## 🎯 KPIs Defined

| KPI | Definition |
|---|---|
| **On-Time Delivery (OTD) %** | % of orders delivered on or before the expected date |
| **Late Delivery Rate** | % of orders delivered after the expected date |
| **Average Delivery Time** | Mean days from `Transaction_Date` to `Delivery_Date` |
| **Average Delay Duration** | Mean delay in days for late orders only |
| **Delay Distribution** | Count of orders by delay bucket (-1, 0, +1, +2, +3 days) |
| **Revenue per Order** | Mean revenue across all orders |
| **SLA Compliance %** | OTD % benchmarked against the 85% industry standard |

---

## 🗂️ Project Structure

```
ecommerce-delivery-analytics/
│
├── data/
│   ├── cleaned_ecommerce_delivery.xls     # Main dataset (38,854 rows)
│   └── e-commerce-business-statement.docx # Business problem statement
│
├── notebooks/
│   └── data_preparation.ipynb             # Python: cleaning & feature engineering
│
├── sql/
│   ├── 01_otd_rate.sql                    # Q1: Overall OTD %
│   ├── 02_avg_delivery_time.sql           # Q2: Average delivery time
│   ├── 03_delay_by_region.sql             # Q3: Regional delay rates
│   ├── 04_courier_performance.sql         # Q4: Courier OTD %
│   ├── 05_avg_delay_days.sql              # Q5: Average delay duration
│   ├── 06_distance_impact.sql             # Q6: Distance vs delivery time
│   ├── 07_weather_impact.sql              # Q7: Weather conditions analysis
│   ├── 08_fastest_regions.sql             # Q8: Fastest delivery regions
│   ├── 09_refund_rate.sql                 # Q9: Refund rate by delivery status
│   └── 10_monthly_trends.sql             # Q10: Monthly delay trends
│
├── dashboard/
│   └── ecommerce_delivery_dashboard.html  # Interactive analytics report
│
├── reports/
│   └── delivery_performance_report.pdf   # Executive summary & recommendations
│
└── README.md
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Python** (pandas, numpy) | Data cleaning, transformation, feature engineering |
| **SQL** | KPI extraction, aggregation, trend analysis |
| **Power BI / HTML + Chart.js** | Interactive dashboard & visualization |
| **Excel** | Initial data exploration |
| **GitHub** | Version control & documentation |

---

## ▶️ How to Run

### 1. Clone the Repository
```bash
git clone https://github.com/Balashanmugam-rathinam/E-commerce-Delivery-Performance-Analysis
cd E-commerce-Delivery-Performance-Analysis
```

### 2. Set Up Python Environment
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook notebooks/data_preparation.ipynb
```

### 3. Run SQL Queries
Load `cleaned_ecommerce_delivery.xls` into your SQL environment (MySQL / PostgreSQL / SQLite) and execute scripts from the `sql/` folder in order.

```sql
-- Example: Q1 — Overall OTD %
SELECT
    ROUND(100.0 * SUM(CASE WHEN Delivery_Status = 'On-Time' THEN 1 ELSE 0 END) / COUNT(*), 2) AS OTD_Pct,
    ROUND(100.0 * SUM(CASE WHEN Delivery_Status = 'Late' THEN 1 ELSE 0 END) / COUNT(*), 2) AS Late_Rate_Pct
FROM ecommerce_delivery;
```

### 4. View the Dashboard
Open `dashboard/ecommerce_delivery_dashboard.html` in any modern browser — no server required.

---

## 📊 Dashboard

The interactive report (`ecommerce_delivery_dashboard.html`) contains **4 pages**:

| Page | Contents |
|---|---|
| **Overview** | KPI cards, OTD vs late trend, delivery status donut, delay distribution, revenue by region |
| **Regional Analysis** | Late rate by region, SLA compliance progress bars, avg delivery time comparison |
| **Trends & Delays** | 18-month trend chart with moving average, monthly order volume, revenue timeline, data table |
| **Categories** | Late rate per category, revenue heatmap, OTD% vs 85% benchmark bars |

---

## ❓ Business Questions Answered

| # | Question | Answer |
|---|---|---|
| Q1 | Overall OTD % | **39.4%** — well below 85% benchmark |
| Q2 | Average delivery time | **3.99 days** (target: ≤ 3.0 days) |
| Q3 | Regions with highest delay | All regions ~60.8% — **systemic issue** |
| Q4 | Best courier performance | Analyzed via OTD % per courier partner |
| Q5 | Average delay for late orders | **1.97 days** |
| Q6 | Distance impact on delivery | High-volume orders (200–240 units) show 64.6% late rate |
| Q7 | Weather impact on delays | Requires weather data join — flagged for enrichment |
| Q8 | Fastest delivery regions | **North America** (3.96 days avg) |
| Q9 | Refund rate for late vs on-time | Revenue impact is minimal — retention risk underestimated |
| Q10 | Monthly delay trends | Peak: **66.8% (Aug 2023)** → Improved to **58.3% (Jan 2024)** |

---

## 💡 Recommendations

1. **Renegotiate Courier SLAs** — With 60%+ late rates uniform across all couriers and regions, contractual delivery windows need revision backed by this data.

2. **Investigate High-Volume Order Processing** — Orders with 200–240 units have a 64.6% late rate, suggesting warehouse picking and dispatch bottlenecks at peak volumes.

3. **Enrich Dataset with Courier & Weather Fields** — Current data lacks courier ID and weather condition columns. Adding these enables root-cause analysis at the partner level.

4. **Implement Real-Time SLA Monitoring** — Deploy the dashboard as a live operations tool with daily refresh to flag courier partners breaching SLA thresholds early.

5. **Prioritize Toys Category** — With a 63.5% late rate (worst category), targeted logistics improvements here have the highest impact on customer satisfaction scores.

6. **Set Staged OTD Targets** — Current 39.4% OTD to 85% target is a large gap. Recommend staged quarterly targets: 50% → 65% → 75% → 85% over 12 months.

---

## 👤 Author

**Your Name**
- 📧 your.email@example.com
- 🔗 [LinkedIn](https://www.linkedin.com/in/balashanmugamr/)
- 💻 [GitHub](https://github.com/Balashanmugam-rathinam)

---

## 📄 License

This project is for educational and portfolio purposes. Dataset used under academic fair use.

---

*Built with Python · SQL · Power BI · Chart.js*