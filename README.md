# Sales & Profit Analysis Dashboard (Power BI)

An interactive one-page Power BI dashboard that tracks revenue, profit and margin
by month, country, product category and sales representative.

![Sales Overview Dashboard](images/dashboard-overview.png)

## Business questions

- How much revenue and profit did we make, and at what margin?
- Which months, countries and product categories drive the most revenue?
- Which products are the top sellers?
- How is each sales representative performing month by month?

## Key insights (Aug–Oct 2023 data)

| KPI | Value |
| --- | --- |
| Revenue | $11.3K |
| Profit | $3,142.3 |
| Profit margin | 29.9% |
| Orders | 152 |

- **August was the strongest month** with $4,032 in revenue and $1,129 in profit.
- **The USA is the largest market**, bringing in 29.0% of revenue ($3.3K) and the
  highest profit ($902).
- **Furniture ($2.0K), Gardening ($1.8K) and Home Decor ($1.6K)** are the top
  three categories by revenue.
- **Electric Water Heater** is the best-selling single product ($410).

## What's inside the dashboard

- **KPI cards:** revenue, profit, profit margin and order count
- **Filters:** date, country, sales representative and product category, plus a
  reset-filters button
- **Visuals:** revenue and profit by month, revenue by category, top 10 products,
  revenue by country, profit by country (treemap), revenue and profit trend, and
  sales representative performance by month

## DAX highlights

A calendar table for time intelligence and a safe profit-margin measure
(full code in [`dax/measures.dax`](dax/measures.dax)):

```DAX
Profit Margin =
DIVIDE(
    SUM(Sales[Profit]),
    SUM(Sales[Net Revenue]),
    0
)
```

## Tools

Power BI Desktop · Power Query · DAX

## Repository structure

```text
├── dashboard/
│   └── sales-overview-dashboard.pbix   ← open in Power BI Desktop
├── dax/
│   └── measures.dax                    ← calendar table and measures
├── docs/
│   └── sales-overview-dashboard.pdf    ← PDF export of the dashboard
├── images/
│   └── dashboard-overview.png          ← screenshot used above
└── README.md
```

## How to use

1. Download or clone this repository.
2. Open `dashboard/sales-overview-dashboard.pbix` in
   [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. Use the filters at the top to explore by month, country, rep or category.

No Power BI? Open [`docs/sales-overview-dashboard.pdf`](docs/sales-overview-dashboard.pdf).

## About me

I'm Md Rashadul Islam, a data analyst who builds Power BI and Looker Studio
dashboards with SQL and Python. Open to freelance dashboard and data analysis
projects.
