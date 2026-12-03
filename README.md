**Business Insights 360: AtliQ Hardware Power BI Report**
A multi-page Power BI report that gives AtliQ Hardware, a fictional computer-hardware company, one place to track finance, sales, marketing, supply chain and executive-level performance.
I built this as a hands-on project while following the Codebasics Power BI course. It simulates a real analytics engagement, from the kick-off questions to a published report.
🔗 [Live Report Link]([https://app.powerbi.com/view?r=YOUR_REPORT_URL](https://app.powerbi.com/view?r=eyJrIjoiNzQ2YjEyNDgtMTUxOS00Y2MxLWIwZjMtMzgyNjAzOWRjZmFiIiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9)

---
**Business context**
AtliQ Hardware sells computers and accessories through three channels: Retailers, Direct and Distributors. It sells across 27 markets and 4 regions.
After a costly store opening in the US that was based on surveys, instinct and basic Excel analysis, the company decided to build proper analytics and move to data-driven decisions. This report is the first step.

**What the report answers**
How are net sales, gross margin and net profit trending, and how do they compare with last year and the benchmark?
Which customers, products, markets and channels drive the most (and least) revenue and margin?
How accurate is the sales forecast, and where is there a risk of stock-outs or excess inventory?
What does the full P&L look like for any customer, market or time period?

**Report pages**
Home	          :     Landing page with navigation to every view
Info	          :     User guide for the report
Finance         :    	P&L statement, net sales trend, top and bottom products and customers
Sales	          :     Customer, product and market performance, unit economics, gross margin analysis
Marketing	      :     Product performance by division, region and market, with profitability metrics
Supply Chain	  :     Forecast accuracy, net error and absolute error, with out-of-stock and excess-inventory risk flags
Executive	      :     Top-level view of revenue by division and channel, trends and key insights by sub-zone
Support         :    	Contact route for issues
> 📸 Add your GIFs or screenshots here, for example `![Overall report](images/overall.gif)`

**Tools used**
MySQL: source databases
Power BI Desktop: modelling and report design
DAX: measures and calculated columns
Power Query (M): date table and data preparation
DAX Studio: performance tuning
Excel: supporting data and checks
Power BI Service: publishing and refresh
Git and GitHub LFS: version control for large files

**Data**
The data comes from two MySQL databases.
Dimensions: customers (75 customers, 2 platforms: brick-and-mortar and e-commerce), markets (27 markets, 7 sub-zones, 4 regions) and products (3 divisions, 14 categories with multiple variants).
Facts: monthly sales quantity and monthly forecast quantity, both stored as denormalised warehouse tables with month-start dates.
Cost and price tables: gross price, manufacturing cost, freight cost, pre-invoice deductions and post-invoice deductions.

**Data model**
Dimension tables connect to the fact and cost tables through a layered relational model, following Power BI modelling best practices to keep the report fast and the measures simple. `<add a screenshot of your model view here>`

Key business logic
The finance views follow the usual P&L waterfall:
```
Gross Price → less Pre-Invoice Deductions → Net Invoice Sales
→ less Post-Invoice Deductions → Net Sales
→ less COGS → Gross Margin → less Operating Expenses → Net Profit
```
Time views include YTD (Year to Date) and YTG (Year to Go), plus comparisons with last year (LY) and a benchmark (BM).

**Power BI techniques practised**
Calculated columns and DAX measures, with `DIVIDE()` to avoid divide-by-zero errors
Data modelling and relationship design
Date table built in Power Query (M)
KPI indicators and conditional formatting (icons and colours)
Dynamic titles driven by slicer selections
Bookmarks to toggle between visuals
Button-based page navigation
Data validation checks against the source
Performance optimisation with DAX Studio
Publishing to Power BI Service, scheduled refresh through a gateway, workspace and access setup, and app creation
Storing large files with Git LFS

**Before the build: kick-off questions**
The course starts with the questions to ask stakeholders before touching any data, such as:
What is the goal of the dashboard, and how will success be measured?
Who will use it, and for what decisions?
What are the deadlines, expectations and concerns?
What data and inputs are needed, and are there design mock-ups?

**Outcome**
The finished report lets stakeholders move from a headline number to the "why" behind it by slicing by region, market, customer, product and time period.

`<add your LinkedIn / portfolio link>`

