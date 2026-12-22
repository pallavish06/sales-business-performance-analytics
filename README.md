# Sales & Business Performance Analytics

Practice project on a sample sales dataset (synthetic data) to find which regions and products drive sales and profit.

## Tools
Excel, SQL (SQLite), Python (pandas), Power BI, DAX, Jira

## What I did
1. Wrote the problem statement, KPIs and stakeholders, and managed epics and user stories in Jira.
2. Checked the data in Excel: 5,025 rows, 25 duplicates and 15 blank profit values.
3. Cleaned the data with Python, leaving 4,985 rows.
4. Used SQL to total sales and profit by region and by product.
5. Estimated the revenue opportunity from the weak regions.
6. Built a Power BI dashboard with DAX measures, region and year slicers, and a monthly trend.

## Key findings
- Total sales 316.9M, total profit 54.46M, profit margin 17.2%
- West has the lowest sales (55.7M) and the lowest margin (13.1%); East is also below average
- If East and West reached the average regional sales, revenue would rise by about 10.3% (a scenario estimate)
- Laptops bring in over half of all sales
- Monthly sales fluctuate without a clear long-term trend

## Files
- `sales_day2.csv`: raw data
- `sales_clean.csv`: cleaned data
- `Sales_Data_Cleaning.ipynb`: Python cleaning
- `SQL_Analysis.ipynb`: SQL queries
- `Sales_dashboard.pbix`: Power BI dashboard
- `Requirements_Note.docx`: requirements, data checks and recommendations
