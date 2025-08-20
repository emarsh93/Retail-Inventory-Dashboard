# Retail-Inventory-Dashboard

## Overview
This project analyzes retail transactions and inventory records to identify stockouts, overstocks, and inventory aging. It demonstrates data cleaning, SQL querying, and dashboarding with Power BI.


## Files
- `data/transactions.csv` — raw transaction data (sample)
- `sql/queries.sql` — key SQL queries used for aggregation and analysis
- `powerbi/Retail_Inventory.pbix` — Power BI report (or exported visuals)
- `notebooks/data_prep.ipynb` — optional Python notebook for cleaning


## Steps to reproduce
1. Load `transactions.csv` into a database or local environment.
2. Run the queries in `sql/queries.sql` to produce summary tables (sales by SKU, stock aging).
3. Open the Power BI file and connect visuals to the summary tables.


## Key insights
- Top 10 SKUs account for ~X% of sales.
- Identified [number] SKUs with aging inventory > 90 days.


## Tools
SQL, Power BI, Excel, Python (pandas) — optional


## License
MIT
