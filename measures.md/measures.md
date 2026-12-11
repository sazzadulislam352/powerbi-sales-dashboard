# DAX measures — powerbi-sales-dashboard

All measures below are defined on the `Sales` fact table in the Power BI model described in the README. Create each one with **Modeling → New measure** and paste the DAX. Format currency measures as currency ($) and percentage measures as percentages.

## Core measures

### Total Sales

Total revenue across all sales in the current filter context.

```dax
Total Sales = SUM(Sales[sales_amount])
```

### Total Orders

Number of distinct sales (orders).

```dax
Total Orders = DISTINCTCOUNT(Sales[sale_id])
```

### Total Quantity

Total units sold.

```dax
Total Quantity = SUM(Sales[quantity])
```

### Average Order Value

Average revenue per order.

```dax
Average Order Value = DIVIDE([Total Sales], [Total Orders])
```

### Average Unit Price

Average price per unit sold.

```dax
Average Unit Price = DIVIDE([Total Sales], [Total Quantity])
```

## Time intelligence

These measures need a marked Date table (or Power BI's auto date/time) with a `Date[date]` column related to `Sales[sale_date]`.

### Sales YTD

Sales year to date.

```dax
Sales YTD = TOTALYTD([Total Sales], 'Date'[date])
```

### Sales LY

Sales in the same period last year.

```dax
Sales LY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[date]))
```

### YoY Growth %

Year-over-year growth in sales.

```dax
YoY Growth % = DIVIDE([Total Sales] - [Sales LY], [Sales LY])
```

### Sales MTD

Sales month to date.

```dax
Sales MTD = TOTALMTD([Total Sales], 'Date'[date])
```

## Product and customer measures

### Top Product Sales

Sales of the best-selling product in the current context.

```dax
Top Product Sales =
MAXX(TOPN(1, VALUES(Sales[product]), [Total Sales]), [Total Sales])
```

### Top 10 Products Share %

Share of total sales from the 10 best-selling products.

```dax
Top 10 Products Share % =
DIVIDE(
    CALCULATE([Total Sales], TOPN(10, VALUES(Sales[product]), [Total Sales])),
    CALCULATE([Total Sales], ALL(Sales[product]))
)
```

### Sales per Customer

Average sales per distinct customer.

```dax
Sales per Customer =
DIVIDE([Total Sales], DISTINCTCOUNT(Sales[customer]))
```

### Category Share %

Share of total sales from the category in context.

```dax
Category Share % =
DIVIDE([Total Sales], CALCULATE([Total Sales], ALL(Sales[category])))
```

## Notes

- `DIVIDE` is used instead of `/` so a measure returns blank (not an error) when its denominator is zero.
- Time-intelligence measures compare like-for-like periods; check the Date table is marked as a date table before using them in a report.
- Keep base measures (`Total Sales`, `Total Orders`) as the building blocks: every other measure above reuses them, so a change to the definition only needs to be made once.
