# powerbi-sales-dashboard

A sales analytics dataset and Power BI dashboard that turns raw sales data into clear, decision-ready visuals.

## What this project does

This project documents a Power BI sales dashboard built on a clean, modelled dataset. It answers the questions a sales team asks every week: how much are we selling, what is driving it, where is it growing, and which products and customers matter most?

## Data source

- **Source:** a cleaned sales dataset (`sales` table) produced by the companion projects in this profile — the `python-etl-pipeline` (extract/transform/load) and the `sql-data-warehouse` (star schema). The same fields can be loaded from a CSV export or a SQL query.
- **Grain:** one row per sale — `sale_id`, `sale_date`, `product`, `category`, `quantity`, `unit_price`, `sales_amount`, `customer`, `city`, `state`.
- **Refresh:** the dataset is refreshed from the cleaned source on a scheduled refresh in the Power BI Service; the ETL pipeline is re-run first so the dashboard always shows the latest clean data.

## Data model

A star schema, modelled in Power BI with one fact table and shared dimensions:

| Table | Type | Key fields |
| --- | --- | --- |
| `Sales` | Fact | `sale_id`, `sale_date`, `product`, `category`, `quantity`, `unit_price`, `sales_amount` |
| `Date` | Dimension | `date`, `year`, `quarter`, `month`, `month_name` |
| `Product` | Dimension | `product`, `category`, `brand` |
| `Customer` | Dimension | `customer`, `city`, `state` |

Relationships are single-direction, one-to-many from each dimension to `Sales`, so slicers on date, product or customer filter every visual consistently.

## Dashboard pages

1. **Overview** — KPI cards (total sales, total orders, average order value), monthly sales trend, sales by category and top 10 products.
2. **Sales by region** — map of sales by state/city, sales by customer segment, and a matrix of category by region.
3. **Product performance** — product ranking, quantity vs. revenue scatter, and year-over-year growth by category.

Slicers on every page: year, quarter, category and region.

## DAX measures

The full list, with definitions, is in [`measures.md`](measures.md). Highlights:

- `Total Sales` — `SUM(Sales[sales_amount])`
- `Total Orders` — distinct count of `sale_id`
- `Average Order Value` — `Total Sales / Total Orders`
- `Sales YTD` and `Sales LY` — year-to-date and same period last year
- `YoY Growth %` — `(Sales YTD - Sales LY) / Sales LY`
- `Top Product Sales` — sales of the best-selling product in context

## Insights

- **Accessories lead on volume, Electronics lead on value:** Accessories sell the most units, but Electronics contribute the largest share of revenue because of their higher unit prices.
- **Sales are seasonal:** the monthly trend shows a clear lift in the final quarter, so inventory and promotions should be planned ahead of that peak.
- **A small set of customers drives most revenue:** the top 10 customers account for a disproportionate share of sales, which makes retention and repeat-purchase campaigns the highest-leverage work.
- **Baltimore and Washington are the strongest markets:** regional sales concentrate in these two cities, so they are the best places to test new products and offers.

## How to reproduce it

1. Get the cleaned `sales` table from `python-etl-pipeline` (SQLite `sales.db`) or from `sql-data-warehouse`.
2. In Power BI Desktop: **Get Data → SQLite / SQL Server / CSV** and load the `sales` table.
3. Build the Date, Product and Customer dimensions (or use Power BI's auto date/time plus a Calendar table) and set the relationships above.
4. Add the measures from `measures.md` (Modeling → New measure).
5. Build the three pages above, publish to the Power BI Service and schedule a refresh.

## Skills demonstrated

- Power BI data modelling (star schema, relationships, calculated columns)
- DAX measures: aggregation, time intelligence (YTD, previous year) and context-aware calculations
- Dashboard design: KPI cards, slicers, drill-through and clear visual hierarchy
- Turning analysis into decisions: documenting insights, not just charts
