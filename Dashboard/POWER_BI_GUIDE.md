# Power BI Dashboard Build Guide

Three dashboard pages built from one flat table, `powerbi_dataset.csv`:
17,160 rows, 16 stores, 30 products, 10 suppliers and 52 weeks of 2025.

## 1. Import the Data

1. **Get Data → Text/CSV**, select `powerbi_dataset.csv`, then **Transform Data**.
2. Rename the table to `Inventory`.
3. Set `week_start` to **Date** (if it fails, use **Change Type → Using Locale**).
4. **Close & Apply**, then format `week_start` as **Short date**.

## 2. DAX Measures

Add each one with **New measure** on the `Inventory` table.

```dax
Revenue = SUMX(Inventory, Inventory[units_sold] * Inventory[unit_price])

Total COGS = SUM(Inventory[cogs])

Gross Margin = [Revenue] - [Total COGS]

Margin % = DIVIDE([Gross Margin], [Revenue])

Spoilage = SUM(Inventory[spoilage_cost])

Lost Sales = SUM(Inventory[lost_sales_value])

Stockout Rate = AVERAGE(Inventory[stockout_flag])

Stock Value =
VAR LastWk = MAX(Inventory[week_start])
RETURN CALCULATE(SUM(Inventory[inventory_value]), Inventory[week_start] = LastWk)

Weeks of Cover =
DIVIDE([Stock Value], DIVIDE([Total COGS], DISTINCTCOUNT(Inventory[week_start])))

Items Below Reorder =
VAR LastWk = MAX(Inventory[week_start])
RETURN COUNTROWS(FILTER(Inventory,
    Inventory[week_start] = LastWk && Inventory[closing_stock] <= Inventory[reorder_point]))

Current Stock =
VAR LastWk = MAX(Inventory[week_start])
RETURN CALCULATE(SUM(Inventory[closing_stock]), Inventory[week_start] = LastWk)

Reorder Level =
VAR LastWk = MAX(Inventory[week_start])
RETURN CALCULATE(SUM(Inventory[reorder_point]), Inventory[week_start] = LastWk)
```

Format `Margin %` and `Stockout Rate` as percentages.

## 3. Common Layout (All Pages)

- Canvas: **16:9** (1280 × 720), light background.
- Title banner across the top.
- Slicers on the left: `region`, `store_type`, `category`, Month (from `week_start`).
- **Reset** button below the slicers.
- Header colours: red (page 1), orange (page 2), purple (page 3).

## 4. Page 1 — Sales Overview

- **Cards**: `Revenue`, `Gross Margin`, `Margin %`
- **Line chart**: `Revenue` by `week_start` (not the date hierarchy)
- **Bar chart**: `Revenue` by `category`
- **Bar chart**: `Revenue` by `store_name`
- **Bar chart**: `Revenue` by `product_name`
- **Matrix**: `region` (rows) × `store_type` (columns), values `Revenue`

## 5. Page 2 — Inventory Health

- **Cards**: `Stock Value`, `Weeks of Cover`, `Stockout Rate`, `Items Below Reorder`
- **Line chart**: `Stockout Rate` by Month
- **Bar chart**: `Stock Value` by `category`
- **Table** (Items to Reorder, Latest Week): `store_name`, `product_name`,
  `Current Stock`, `Reorder Level`
- **Table filter**: `Items Below Reorder` is greater than 0

## 6. Page 3 — Waste & Suppliers

- **Cards**: `Spoilage`, `Lost Sales`, Lost Sales Units (sum of `lost_sales_units`)
- **Scatter chart**: Values = `supplier_id`, X = average `reliability_score`,
  Y = `Stockout Rate`, category labels on
- **Table** (Supplier Summary): `supplier_id`, average `avg_lead_time_days`,
  `Spoilage`, `Stockout Rate`
- **Bar chart**: `Spoilage` by `category`
- **Bar chart**: `Spoilage` by `product_name`
- **Bar chart**: `Lost Sales` by `store_name`

## 7. Check Your Numbers (No Slicers Selected)

| Measure | Expected |
|---|---|
| Revenue | 345.26M |
| Gross Margin | 126.04M |
| Margin % | 36.5% |
| Stock Value | 15.30M |
| Weeks of Cover | 3.6 |
| Stockout Rate | 1.77% |
| Items Below Reorder | 87 |
| Reorder table totals (stock / level) | 4,402 / 8,820 |
| Spoilage | 6.20M |
| Lost Sales | 2.12M |
| Lost Sales Units | 4,238 |

The dataset does not name a currency, so confirm it before adding a symbol.

## 8. Things to Watch

- Don't sum `inventory_value` or `closing_stock` across weeks.
- Don't add `units_received` to `opening_stock`; it is already included.
- Use **Average** for `reliability_score` and `avg_lead_time_days`.

## 9. Key Insights

- Household Essentials is the top category by revenue.
- Perishables cause about 75% of spoilage cost (4.68M of 6.20M).
- 87 store-product items are at or below reorder level in the latest week.

## 10. Save and Share

Save with **Ctrl+S**. Use **File → Export → Export to PDF** for a copy, or
**Home → Publish** to push it to the Power BI Service.
