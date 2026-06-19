# 📊 FinSight — Finance Analytics Dashboard

> **Real-time insights into transactions, customers & risk**  
> Built with Power BI · Dataset: 50,000+ transactions · 5,000+ customers

---

## 🔍 Project Overview

A financial organization needed a centralized analytical solution to monitor and analyze overall financial transactions, customer behavior, fees, taxes, and transaction performance across different business segments and regions.

This **interactive Power BI dashboard** solves that by providing stakeholders with:
- Real-time KPI monitoring
- Year-over-Year (YoY) performance tracking
- Regional & demographic breakdowns
- Transaction type profitability analysis

---

## 📌 Key KPIs

| KPI | Value | YoY Change |
|-----|-------|------------|
| 💰 Total Amount | ₹137.53M | +1.41% |
| 🔄 Total Transactions | 14.94K | -0.57% |
| 📈 Avg Transaction Value | ₹9.20K | +1.98% |
| 🏷️ Total Fees | ₹216.94K | -0.17% |
| 🧾 Total Tax | ₹39.04K | -0.26% |

---

## 📊 Dashboard Pages

### 1. Overview Analysis
- **Total Amount by Month** — Area/line chart showing seasonal trends across Jan–Dec
- **Total Amount by Transaction Status** — Donut chart (Success 85.4% · Failed 10.4% · Pending 4.2%)
- **Total Amount by Customer Segment** — Horizontal bar (Retail ₹76M · Premium ₹26M · SME ₹21M · Corporate ₹9M · Wealth ₹6M)
- **Total Amount by State** — Regional bar chart (Top: Maharashtra ₹22M · Karnataka ₹16M · Gujarat ₹15M)
- **Transaction Type Analysis** — Heatmap matrix with Amount, Fees, Tax, and Transactions per type
- **Total Amount by Gender** — Donut chart (Male 52.8% · Female 47.2%)

### 2. Transactions
- Detailed transaction-level drill-down view

---

## 🎛️ Dynamic Filters / Slicers

| Filter | Options |
|--------|---------|
| 📅 Year | 2023, 2024, 2025 |
| 📐 Dynamic Measure | Total Amount, Total Transactions, Avg Transaction Value, Total Fees, Total Tax |
| 👔 Occupation | All / Salaried / Business / Retired / etc. |
| 🗂️ Category | All / specific merchant categories |

---

## 🗃️ Dataset Details

### `finance_transactions.csv` — ~50,000 rows
| Column | Description |
|--------|-------------|
| `transaction_id` | Unique transaction ID |
| `transaction_date` | Date of transaction |
| `account_id` | Account reference |
| `customer_id` | Linked customer |
| `transaction_type` | Bill Payment, Transfer, Loan EMI, etc. |
| `channel` | UPI, Mobile App, Net Banking, etc. |
| `merchant_category` | Groceries, Food Delivery, etc. |
| `amount` | Transaction amount (INR) |
| `fee_amount` | Fee charged |
| `tax_amount` | Tax applied |
| `currency` | INR |
| `transaction_status` | Success / Failed / Pending |
| `is_fraud` | Yes / No |
| `risk_score` | 0–100 |
| `reference_no` | Reference number |

### `customers.csv` — ~5,000 rows
| Column | Description |
|--------|-------------|
| `customer_id` | Unique customer ID |
| `first_name` / `second_name` | Customer name |
| `gender` | Male / Female |
| `date_of_birth` | DOB |
| `city` / `state` | Location |
| `occupation` | Job type |
| `customer_segment` | Retail / Premium / SME / Corporate / Wealth |
| `annual_income` | Annual income (INR) |
| `join_date` | Date of joining |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Power BI Desktop** | Dashboard development |
| **DAX** | Calculated measures & KPIs |
| **Power Query (M)** | Data transformation & cleaning |
| **CSV** | Raw data source |

---

## 💡 Key Insights

- **Loan EMI** is the highest transaction type by amount (₹40M) and fees (₹64K)
- **Maharashtra** leads all states with ₹22M in transactions
- **85.4%** of all transactions are successful — strong operational efficiency
- **Retail segment** dominates with ₹76M, nearly 3× more than Premium (₹26M)
- Slight **female-to-male imbalance** — 47.2% vs 52.8%
