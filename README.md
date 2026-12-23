# Retail Inventory & Supply Chain Analytics

An end-to-end analysis of weekly inventory data using **Python, SQL and Power BI**,
covering sales, stockouts, spoilage and supplier performance.

**Data:** 16 stores, 30 products, 10 suppliers, 52 weeks of 2025 (17,160 rows after cleaning).

> **Note:** The dataset is synthetic and used for portfolio and demonstration purposes. It does not represent a real business.

## Objectives

- How often do stores run out of stock, and where?
- Which categories and products lose money through spoilage or lost sales?
- Do supplier lead time and reliability relate to stockouts?
- How well can a simple method forecast demand?

## Project Structure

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

## How to Run

**1. Python** (requires pandas 2.2 or later)

```bash
pip install pandas numpy matplotlib
python Analysis.py
```

Create the `Charts/` and `data/Processed/` folders first. The script uses
Windows-style paths, so change them to `/` on macOS or Linux.

**2. SQL**

Uncomment the schema in `Business_Analysis.sql`, load the four tables and run the queries.
The file mixes dialects: `CREATE DATABASE` / `USE` are MySQL-style, while Q8 uses
SQLite's `strftime`. In MySQL, use `DATE_FORMAT(week_start, '%Y-%m')`. In SQLite,
skip the database lines.

**3. Power BI**

Import `data/Processed/powerbi_dataset.csv` and follow `POWER_BI_GUIDE.md`.

## Method

- **Cleaning:** removed duplicates, standardized category text, filled missing
  `units_received` with 0.
- **KPIs:** fill rate, stockout rate, inventory turnover, days of inventory,
  spoilage cost and lost sales value.
- **Forecast:** 4-week moving average, using only earlier weeks.

## Dashboard Pages

| Page | Focus |
|---|---|
| Sales Overview | Revenue, gross margin, sales by category, store and product |
| Inventory Health | Stock value, weeks of cover, stockouts, reorder list |
| Waste & Suppliers | Spoilage, lost sales, supplier performance |

## Key Results

| Metric | Value |
|---|---|
| Revenue | 345.26M |
| Gross margin | 126.04M (36.5%) |
| Fill rate / stockout rate | 98.2% / 1.8% |
| Lost sales value | 2.12M |
| Spoilage cost | 6.20M |
| Forecast error (MAPE), Energy Drink Can | 7.2% |

*Fill rate here means the share of store-product weeks without a stockout.*

## Insights

- **Perishables** account for about 75% of spoilage cost.
- **Packaged Foods** has the highest stockout rate (2.2%).
- **West** is the region with the highest stockout rate (1.9%).
- **Household Essentials** turns over fastest (about 15 days of inventory);
  Beverages is slowest (about 33 days).
- Lead time and reliability each show a moderate negative correlation with stockout
  rate (about -0.45). With only 10 suppliers, this is not enough to draw a conclusion.

## Recommendations

- Restock the items at or below their reorder level (87 in the latest week).
- Review order quantities for perishable products.
- Check reorder points for Packaged Foods.

## Known Limitations

- The dataset does not name a currency.
- The SQL schema declares `unit_cost`, `unit_price` and `reliability_score` as
  integers, but the values have decimals. Change them to `DECIMAL(10,2)` before loading.
- SQL Q6 and Q10 use `<` for stock thresholds, while the dashboard uses `<=` for
  reorder level, so counts can differ slightly.
