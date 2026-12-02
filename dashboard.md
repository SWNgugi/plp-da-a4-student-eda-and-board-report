# Duka Electronics Dashboard (Looker Studio)

**Live dashboard (public):** https://datastudio.google.com/reporting/b72a9e47-a93d-4855-b6ee-d8cbf01a8187

[Open the live dashboard](https://datastudio.google.com/reporting/b72a9e47-a93d-4855-b6ee-d8cbf01a8187)

## What it shows
- **Scorecards:** total revenue, number of orders and average order value.
- **Trend:** monthly revenue, January to June 2026.
- **Breakdowns:** revenue by branch and revenue by product.
- **Filters:** a date range control and a channel drop-down; every chart responds to both.

## Default view (full H1 2026)
Total revenue KES 71.8M from 1,000 orders, average order value KES 71.8K. Nairobi earns 36% of revenue, laptops generate 58%, and revenue peaked in April (KES 13.5M).

## Screenshots
![Dashboard overview](screenshots/dashboard_overview.png)

![Dashboard filtered to the Online channel](screenshots/dashboard_filtered_online.png)

## Design notes
Grey and redberry (#8E0000) keep attention on the key numbers, with green (#0BA184) as the accent. Insight titles describe the full H1 view, units are labelled in KES, and a source line sits at the bottom.

## Data
Duka Electronics sales, January to June 2026 (1,000 orders), exported from duka_sales.csv with a revenue column (quantity x unit price) and loaded through Google Sheets.
