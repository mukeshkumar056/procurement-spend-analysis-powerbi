# Procurement Spend Analysis Dashboard (Power BI)

An interactive one-page Power BI dashboard that analyzes purchase orders (POs) and procurement spend by supplier, stock item, packaging type and time period.

![Dashboard](images/dashboard.png)

## Business Questions Answered
- How much did we purchase in total, and how many purchase orders (POs) were placed?
- How many POs are finalized vs. not finalized?
- How do ordered and received quantities (outers) compare?
- Which suppliers and stock items drive the most spend?
- How does spend change month by month?
- Which buying packages and item colors account for the most purchases?

## Dashboard Features
- **KPI cards:** Total Purchase, Total Qty, Total POs, Order Outers, Received Outers, Total Final PO, Total Non-Final PO
- **Slicers (filters):** Calendar Year, Quarter, Month, ISO Week Number
- **Charts:** monthly trend (column + line combo), donut charts by buying package, bar chart by item color
- **Tables:** spend by supplier and by stock item
- Custom green theme, 1920 x 1080 canvas

## Data
- **Source:** Wide World Importers sample dataset (Microsoft)
- **Period covered:** 1 Jan 2013 to 31 May 2016
- **Purchase table:** 8,367 rows, 7 suppliers, 227 stock items
- **Tables used:** Purchase (fact table), Supplier, Stock Item, Date (dimension tables)
- The full dataset is large, so this repo contains a trimmed sample file with the four tables above (`data/`).

## Tools Used
Power BI Desktop, DAX, Power Query, Excel

## Data Model
Star schema: the `Purchase` fact table connects to `Supplier`, `Stock Item` and `Date` through key columns.

## Key Insights
- **Two suppliers dominate:** Fabrikam, Inc. (1,055 POs) and Litware, Inc. (985 POs) together account for about 98% of the 2,074 purchase orders. Fabrikam alone accounts for about 65% of the total ordered quantity.
- **Steady ordering volume:** about 605 POs were placed each year in 2013, 2014 and 2015 (2016 covers only January to May).
- **January is the busiest month:** it has the most POs of any calendar month across the years (225 POs in total).
- **Almost all orders are finalized:** only 2 of 2,074 POs (0.1%) were not finalized, and for finalized orders the received outers match the ordered outers.

## How to Open the Dashboard
The `.pbix` file is about 200 MB, which is above GitHub's file size limit, so it is hosted outside this repo:

**Download:** [Procurement_Spend_Analysis_Dashboard.pbix](https://drive.google.com/file/d/1cEpDgljxqFUuR05T1A6eNt3HWCwPcDbH/view?usp=sharing)

Open it with the free Power BI Desktop app.

## Repository Structure
procurement-spend-analysis-powerbi/
├── README.md
├── data/
│   └── Procurement_Spend_Analysis_sample_data.xlsx
└── images/
    └── dashboard.png

## Author
Mukesh Kumar | Aspiring Data Analyst | [LinkedIn](https://lnkd.in/p/dg2gFwxg)
