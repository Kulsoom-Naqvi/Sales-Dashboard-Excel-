# Sales-Dashboard-Excel-
Interactive Excel sales dashboard built with Power Pivot, Data Modelling, PivotTables/PivotCharts, and cross-connected slicers — analyzing orders, sales, profit, shipping, and returns across regions.
# Sales Performance Dashboard — Excel Power Pivot

Interactive sales dashboard built on an Excel Data Model (Power Pivot), analyzing orders, sales, profit, shipping, and returns across regions.

## Data
Three tables loaded into the Data Model:
- **Orders** — sales, profit, discount, shipping, region, dates, etc.
- **Returns** — Order ID, Status
- **Users** — Region, Manager

**Relationships:** Orders[Order ID] → Returns[Order ID], Orders[Region] → Users[Region]

## Charts (5 PivotCharts)
| Chart | Type | Measure(s) |
|---|---|---|
| Shipping Mode Analysis | Combo area + column | Sum of Shipping Cost, Count of Ship Mode |
| Sales Performance by Manager | Pie | Sum of Sales |
| Sales and Profit Trends by Month | Combo column + line | Sum of Sales, Sum of Profit |
| Percentage of Orders by Region | Doughnut | Order Count |
| Top 5 States by Total Sales | Bar | Sum of Sales |

All measures are **implicit DAX** (auto-generated SUM/COUNT from dragging fields into Values) — no custom DAX formulas.

## Slicers
Discount Band, Product Category, Product Container — each connected to multiple charts for cross-filtering.

## Build Steps
1. Load tables into Excel → Add to Data Model
2. Create relationships (Orders↔Returns, Orders↔Users)
3. Build PivotTables/PivotCharts from the Data Model
4. Add slicers, connect to multiple charts via Report Connections
5. Arrange on Dashboard sheet
