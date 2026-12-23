<div align="center">

# 📦 Retail Inventory & Supply Chain Analytics

**From weekly inventory records to stockout, spoilage and supplier insights**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

🏬 **16** stores  •  🛒 **30** products  •  🚚 **10** suppliers  •  📅 **52** weeks of 2025  •  🧾 **17,160** clean rows

</div>

> [!NOTE]
> The dataset is **synthetic** and used for portfolio and demonstration purposes. It does not represent a real business.

---

## 📊 Headline Results

<div align="center">

| 💰 Revenue | 📈 Gross Margin | ✅ Fill Rate | ⚠️ Stockout Rate |
|:---:|:---:|:---:|:---:|
| **345.26M** | **126.04M** (36.5%) | **98.2%** | **1.8%** |

| 🛑 Lost Sales | 🗑️ Spoilage Cost | 🔮 Forecast Error (MAPE, Energy Drink Can) |
|:---:|:---:|:---:|
| **2.12M** | **6.20M** | **7.2%** |

</div>

<sub>Fill rate here means the share of store-product weeks without a stockout.</sub>

---

## 🎯 Questions This Project Answers

- 🔍 How often do stores run out of stock, and where?
- 🥬 Which categories and products lose money through spoilage or lost sales?
- 🤝 Do supplier lead time and reliability relate to stockouts?
- 🔮 How well can a simple method forecast demand?

---

## 🔄 Workflow

```mermaid
flowchart LR
    A[📁 Raw CSVs] --> B[🐍 Python<br/>Clean, KPIs, Forecast]
    B --> C[📈 Charts and<br/>summary metrics]
    B --> D[📊 Power BI<br/>Dashboard]
    A --> E[🗄️ SQL<br/>10 business questions]
```

| Step | What happens |
|---|---|
| 🧹 **Cleaning** | Removed duplicates, standardised category text, filled missing `units_received` with 0 |
| 📐 **KPIs** | Fill rate, stockout rate, inventory turnover, days of inventory, spoilage cost, lost sales value |
| 🔮 **Forecast** | 4-week moving average, using only earlier weeks |

---

## 🖥️ Dashboard Pages

<!-- Add dashboard screenshots here, e.g. ![Sales Overview](images/sales_overview.png) -->

| Page | Focus |
|---|---|
| 💵 **Sales Overview** | Revenue, gross margin, sales by category, store and product |
| 📦 **Inventory Health** | Stock value, weeks of cover, stockouts, reorder list |
| ♻️ **Waste & Suppliers** | Spoilage, lost sales, supplier performance |

---

## 💡 Key Insights

| | Insight |
|:---:|---|
| 🥬 | **Perishables** account for about **75%** of spoilage cost. |
| 🥫 | **Packaged Foods** has the highest stockout rate (**2.2%**). |
| 🧭 | **West** is the region with the highest stockout rate (**1.9%**). |
| ⚡ | **Household Essentials** turns over fastest (about **15 days** of inventory); **Beverages** is slowest (about **33 days**). |
| 🚚 | Lead time and reliability each show a moderate negative correlation with stockout rate (about **-0.45**). With only 10 suppliers, this is not enough to draw a conclusion. |

## ✅ Recommendations

1. 🔁 **Restock** the items at or below their reorder level (87 in the latest week).
2. 🥗 **Review order quantities** for perishable products.
3. 📏 **Check reorder points** for Packaged Foods.

---

## 🗂️ Project Structure

```
├── data/
│   ├── Raw/              # inventory_ledger, stores, products, suppliers (CSV)
│   └── Processed/        # cleaned CSVs and powerbi_dataset.csv
├── Charts/               # charts saved by Analysis.py
├── Analysis.py           # cleaning, KPIs, forecast, charts, export
├── Business_Analysis.sql # schema and 10 business questions
├── summary_metrics.csv   # headline results
├── POWER_BI_GUIDE.md     # dashboard build steps
└── README.md
```

---

## 🚀 How to Run

### 1️⃣ Python (pandas 2.2 or later)

```bash
pip install pandas numpy matplotlib
python Analysis.py
```

> [!IMPORTANT]
> Create the `Charts/` and `data/Processed/` folders first. The script uses Windows-style paths, so change them to `/` on macOS or Linux.

### 2️⃣ SQL

Uncomment the schema in `Business_Analysis.sql`, load the four tables and run the queries.

> [!WARNING]
> The file mixes dialects: `CREATE DATABASE` / `USE` are MySQL-style, while Q8 uses SQLite's `strftime`. In MySQL, use `DATE_FORMAT(week_start, '%Y-%m')`. In SQLite, skip the database lines.

### 3️⃣ Power BI

Import `data/Processed/powerbi_dataset.csv` and follow `POWER_BI_GUIDE.md`.

---

## 🚧 Known Limitations

- The dataset does not name a currency.
- The SQL schema declares `unit_cost`, `unit_price` and `reliability_score` as integers, but the values have decimals. Change them to `DECIMAL(10,2)` before loading.
- SQL Q6 and Q10 use `<` for stock thresholds, while the dashboard uses `<=` for reorder level, so counts can differ slightly.

---

<div align="center">

⭐ **If you found this project useful, consider starring the repo!**

</div>
