# India Sales Performance Dashboard (Tableau) 

Sales and profit analysis of 3,000 orders from 8 Indian states (2025-2026).

> The dataset is **synthetic**, created for practice. The findings do not describe a real business.

![Dashboard](Dashboard.jpeg)

## Objective
- How do sales change over time?
- Which regions and states sell the most?
- Which sub-categories earn the most profit?
- How does discount affect profit?

## Summary
| Metric | Value |
|---|---|
| Total Sales | ₹4.49 crore |
| Total Profit | ₹45.04 lakh |
| Profit Margin | 10.0% |
| Orders | 3,000 |

## Charts
### Monthly Sales Trend
![Monthly sales trend](Monthly_sales_trend.jpeg)

### Sales by State
![Sales by state](Sales_by_state.jpeg)

### Sales by Region
![Sales by region](Sales_by_region.jpeg)

### Profit by Sub-Category
![Profit by subcategory](Profit_by_subcategory.jpeg)

Colour shows Category: blue = Electronics, orange = Furniture, red = Office Supplies.

## Observations
1. **Seasonality:** the best months are around October-November. July 2026 was the weakest month.
2. **Yearly change:** sales fell about 13% in 2026 (₹2.40 crore to ₹2.09 crore) and profit about 15%.
3. **Region:** East (₹1.20 crore) and North lead. South and West are about 12% behind East.
4. **State:** Bihar sells the most and Gujarat the least. Gujarat also has the lowest margin (9.0%).
5. **Product:** Phones give over half of total sales and profit. Paper contributes the least.
6. **Discount (from the CSV, not a dashboard chart):** margin is 17.8% with no discount, 1.9% at 20% and -6.5% at 30%.

## Recommendations
- Avoid 30% discounts and review 20% discounts.
- Plan stock and campaigns before October-November.
- Investigate the 2026 fall and the low margin in Gujarat.

## Tools
Tableau (line chart, bar charts, dashboard), CSV data

## Files
- `India_Sales_Dashboard.twbx`: Tableau workbook
- `india_sales.csv`: dataset
- 5 `.png` files: dashboard and chart screenshots
