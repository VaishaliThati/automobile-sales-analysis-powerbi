# Automobile Sales Analysis Dashboard | Power BI

A 3-page interactive Power BI dashboard on automobile sales: revenue trends, product performance and customer behaviour.

![Sales overview](images/sales-overview.PNG)

## Project Overview

I built this to see what drives revenue in an automobile sales business and how much it depends on a few products, countries and customers. I wanted to answer:

- Which product lines, countries and deal sizes bring in the most revenue?
- When do sales peak?
- How dependent is the business on a few big customers?

**Short version:** Classic Cars drive 39% of sales, November is the peak month (21% of all sales), and the top 5 customers account for 22% of revenue. Customer loyalty isn't the issue, since 88 of 89 customers ordered more than once. The risk is how much depends on a few large accounts.

## Key Findings

- **Classic Cars alone are 39% of the 9.76M total sales.** The top three product lines (Classic Cars, Vintage Cars, Trucks and Buses) make up 69%, while Trains are just 2%.
- **November is the peak month.** It accounts for 21% of all sales, and Q4 as a whole is 38%. The peak shows up in both full years (31% of 2018 sales and 23% of 2019 sales came in November).
- **The USA is 34% of sales,** followed by Spain (12.5%) and France (11.4%). The top three countries make up 58% of sales across 19 countries.
- **A few accounts carry a lot of revenue.** The top 5 customers are 22% of sales, and the top two (Euro Shopping Channel and Mini Gifts Distributors) alone are 16%. Almost every customer comes back (88 of 89 ordered more than once, median 3 orders), so retention isn't the problem. Dependence on large accounts is.
- **Medium deals bring in 61% of sales.** Large deals are only 5.5% of order lines but 12.9% of sales.
- **Sales are growing.** 2019 sales were 39% higher than 2018, and Jan to May 2020 is 35% above Jan to May 2019.

## Dashboard Pages

**1. Sales Overview:** total sales, orders, customers and average order value; monthly sales by year; sales by product line, deal size and city; slicers for year, product line, deal size and country.

![Sales overview](images/sales-overview.PNG)

**2. Product Performance:** top products, sales by product line, sales vs quantity and sales vs MSRP, best product line, top product contribution % and product count.

![Product performance](images/product-performance.PNG)

**3. Customer Analysis:** new and repeat customers, sales per customer, top 5 customer contribution, average orders per customer, average purchase gap, customer type segments, and new customers by month.

![Customer analysis](images/customer-analysis.PNG)

## DAX Measures

| Measure | What it shows |
| --- | --- |
| Total Sales, Total Orders, Total Customers | Core totals |
| Average Order Value | Sales per order |
| Best Productline, Top Product Contribution %, Product Count | Product concentration |
| New Customer, Repeat Customers | Customer mix |
| Sales per Customer, Average Orders per Customer | Customer value and frequency |
| Top 5 Contribution % | Share of sales from the 5 largest customers |
| Average Purchase Gap | Average days between purchases |

## Dataset

- **Source:** public automobile sales sample dataset (`Auto Sales data.csv`, included in this repo)
- 2,747 order lines, 298 orders, 89 customers, 19 countries, Jan 2018 to May 2020
- Checked for nulls and duplicates (none found) and prepared date fields in Power Query

## Limitations

- 2020 covers only Jan to May, so full-year comparisons use 2018 and 2019 only
- There are only two full Novembers, so the seasonal pattern is suggestive, not proven
- The data has sales but no cost or profit, so I can't comment on margins
- It's a public sample dataset, not real company data

## Tools

Power BI · Power Query · DAX

## Repository Contents

- `Automobile Sales Analysis.pbix`: the dashboard
- `Auto Sales data.csv`: the dataset
- `ASA Project Report.docx`: project report
- `images/`: dashboard screenshots
