# 🛒 Sales Uplift: Strategy Insights from Multi-Region Retail Data

> A comprehensive data analytics case study analyzing retail transaction data across multiple regions, categories, and sales channels — using SQL, Python/Jupyter Notebook, and Power BI.

---

## 📊 Dashboard Preview

![Retail Sales Dashboard](./dashboard.png)

*Power BI dashboard showcasing KPIs, sales trends, channel performance, and regional distribution.*

---

## 📁 Project Structure

```
📦 RetailCaseStudy/
├── 📄 README.md                  — Project overview and documentation
├── 📄 LICENSE.txt                — MIT License
├── 📓 Case_Study.ipynb           — Jupyter Notebook with SQL analysis & insights
├── 📝 Case_Study.docx            — Full case study report with findings
├── 📊 Case_study.pbix            — Power BI dashboard file
├── 📂 RetailTransactions.csv     — Source dataset (123 transactions)
└── 🖼️ dashboard.png              — Dashboard screenshot
```

---

## 📋 Dataset Overview

**File:** `RetailTransactions.csv`  
**Records:** 123 transactions | **Period:** May – July 2026

| Column | Description |
|---|---|
| `TransactionID` | Unique identifier for each transaction |
| `Date` | Date of transaction (YYYY-MM-DD) |
| `ProductName` | Name of the product sold |
| `Category` | Product category (Electronics, Fitness, Fashion, Home Decor) |
| `Region` | Geographic region (North, South, East, West) |
| `SalesChannel` | Online or Offline |
| `Quantity` | Units sold |
| `UnitPrice` | Price per unit (USD) |
| `TotalAmount` | Total transaction value (USD) |
| `PaymentMode` | Payment method (Cash, UPI, Credit Card, Net Banking) |
| `CustomerID` | Unique customer identifier |

---

## 🔍 Key Insights & SQL Analysis

### 1. 💰 Total Sales Amount Per Region (Last Quarter)

| Region | Total Sales |
|---|---|
| 🥇 South | $1,904.00 |
| 🥈 West | $1,840.00 |
| 🥉 East | $1,413.00 |
| 4️⃣ North | $1,202.00 |

---

### 2. 🏆 Top 5 Products by Revenue

| Rank | Product | Revenue |
|---|---|---|
| 1 | Elliptical Machine | $500.00 |
| 2 | Graphic Card | $450.00 |
| 3 | Dumbbell Rack | $250.00 |
| 4 | Smartwatch | $200.00 |
| 5 | Mini Fridge | $180.00 |

---

### 3. 📈 Monthly Sales Trend

| Month | Total Sales |
|---|---|
| May 2026 | $65.00 |
| Jun 2026 | $135.00 |
| Jul 2026 | $100.00 |

---

### 4. 🗺️ Region-Wise Contribution to Sales

| Region | Sales | Contribution |
|---|---|---|
| South | $1,904.00 | 29.94% |
| West | $1,840.00 | 28.94% |
| East | $1,413.00 | 22.22% |
| North | $1,202.00 | 18.90% |

---

### 5. 🖥️ Online vs Offline Sales

| Month | Channel | Sales | Transactions |
|---|---|---|---|
| May 2026 | Offline | $15.00 | 1 |
| May 2026 | Online | $50.00 | 1 |
| Jun 2026 | Offline | $90.00 | 1 |
| Jun 2026 | Online | $45.00 | 1 |
| Jul 2026 | Online | $100.00 | 2 |

---

### 6. 📉 Sales Trend by Category (Rising or Falling?)

| Category | Period 1 | Period 2 | Change | Trend |
|---|---|---|---|---|
| Fitness | $625.00 | $1,215.00 | +$590.00 | 📈 Rising |
| Electronics | $779.00 | $1,175.00 | +$396.00 | 📈 Rising |
| Fashion | $798.00 | $615.00 | -$183.00 | 📉 Falling |
| Home Decor | $770.00 | $382.00 | -$388.00 | 📉 Falling |

---

## 📊 Dashboard Highlights

The Power BI dashboard (`Case_study.pbix`) includes:

- **KPI Cards** — Total Sales (7K), Transactions (123), Customers (123), Quantity (184)
- **Line Chart** — Sales amount trend by date (May–July 2026)
- **Bar Chart** — Online vs Offline channel comparison
- **Treemap** — Payment mode distribution (Cash, Net Banking, Credit Card, UPI)
- **Area Chart** — Sales distribution by category
- **Bar Chart** — Top 5 products by revenue
- **Donut Chart** — Regional sales percentage breakdown

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| 🐍 Python / Jupyter Notebook | SQL queries, data exploration & analysis |
| 🗃️ SQL (SQLite / Pandas) | Data querying and aggregation |
| 📊 Power BI | Interactive dashboard and visualization |
| 📄 Microsoft Word | Case study documentation |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab
- Power BI Desktop (to view `.pbix` file)

### Run the Notebook

```bash
# 1. Clone or download the project
git clone https://github.com/your-username/retail-case-study.git
cd retail-case-study

# 2. Install required Python packages
pip install pandas numpy matplotlib seaborn sqlite3

# 3. Launch Jupyter Notebook
jupyter notebook Case_Study.ipynb
```

### View the Dashboard

Open `Case_study.pbix` in **Power BI Desktop** to explore the interactive dashboard.

---

## 📌 Case Study Objectives

1. Identify top-performing regions and products
2. Analyze monthly sales trends and seasonality
3. Compare Online vs Offline sales channels
4. Understand payment mode preferences
5. Evaluate category-wise growth and decline patterns
6. Provide actionable recommendations for sales uplift

---

## 📜 License

This project is licensed under the **MIT License** — see [LICENSE.txt](./LICENSE.txt) for details.

---

## 👤 Author

**Retail Analytics Case Study**  
*Built with 💡 data-driven insights using Python, SQL & Power BI*

---

> 📬 For questions or feedback, please open an issue or reach out via GitHub.
