# Supply Chain Recommendations

Actions drawn from the stockout, supplier, spoilage and forecasting analysis
of 52 weeks of store-product data.

## 1. Review Suppliers With the Highest Stockout Rates

| Supplier | Stockout rate | Reliability | Lead time (days) |
|---|---|---|---|
| SUP003 | 3.4% | 0.85 | 10 |
| SUP007 | 2.9% | 0.89 | 6 |
| SUP002 | 2.3% | 0.92 | 21 |

Both reliability (-0.44) and lead time (-0.45) have a moderate negative
correlation with stockout rate. With only 10 suppliers, neither is strong
enough to show which one drives stockouts.

**Recommendation:** Start with SUP003 and SUP007. Check their delivery records
and the reorder points of their products before renegotiating or switching.

## 2. Check Reorder Points for Packaged Foods

Packaged Foods has the highest stockout rate (2.2%); Personal Care has the
lowest (1.3%). Relative to average weekly sales, Packaged Foods has a lower
reorder point (about 2.4 weeks) than Personal Care (about 2.8 weeks).

**Recommendation:** Raise Packaged Foods reorder points on a few products
first and compare the results.

## 3. Reduce Perishables Spoilage

Perishables account for about 75% of spoilage cost (4.68M of 6.20M). They are
supplied by SUP001 and SUP002.

**Recommendation:** Test smaller, more frequent orders in a few stores. Track
both spoilage and stockouts before changing safety stock chain-wide.

## 4. Look Into West and North Stores

West has the highest stockout rate (1.9%), closely followed by North. The gap
to East and South (1.6%) is small. West buys from much the same supplier mix
as other regions, so supplier allocation is unlikely to explain the difference.

**Recommendation:** Compare ordering practice and demand swings by store.

## 5. Extend Demand Forecasting, With Care

A 4-week moving average had about 7% error (MAPE) for the highest-volume
product, Energy Drink Can, using sales totalled across all stores. Accuracy
for individual stores or other products has not been tested.

A moving average reacts after demand changes, so it cannot anticipate spikes
such as the one in October.

**Recommendation:** Test it per store and product, and plan seasonal peaks
separately.

## Next Steps

- Set safety stock using demand variability, lead time and reliability. It is
  currently about 0.4 weeks of average sales in every category.
- Add supplier cost data before deciding to switch suppliers.
- Trial changes on a few stores before rolling them out.

---
*Note: The dataset is synthetically generated for portfolio and demonstration
purposes and does not represent a real business.*
