# Online Retail Sales Analysis: Where Should Marketing Spend Next?

An interactive Power BI dashboard built on the Online Retail II dataset. It helps a UK online giftware retailer decide which months, customers, products and countries should get the next campaign budget.

## Project Overview

### Business Problem

This is an illustrative scenario built on real data. Sales grew only 2.5% year on year, and the Marketing Head wants to know which customers, products, countries and months to target to restart growth.

The dashboard answers five questions:

1. When do sales peak and dip, and is the business really growing?
2. Which customers bring the most money, and which are slipping away?
3. Which products drive revenue, and which get cancelled most?
4. Which countries outside the UK deserve investment?
5. What should marketing do next quarter?

### Dataset

- **Source:** Online Retail II, transactions from a UK-based online retailer
- **Period:** 1 December 2009 to 9 December 2011
- **Size:** about 1.07 million rows across two sheets (Year 2009-2010 and Year 2010-2011)
- **Columns:** Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country

### Tools Used

- Power BI Desktop
- Power Query (M) for cleaning and new columns
- DAX for the date table, customer scoring and measures

## Dashboard Pages

The report has five pages. In Power BI Desktop, hold **Ctrl** and click a page name in the navigator to open it. On the Power BI web service, a normal click works.

### Sales Performance

![](Images/Screenshot%202026-12-07%20214147%20-%20Copy.png)

- **Headline numbers** show net revenue, orders, customers, average order value and cancellation rate.
- **A monthly sales trend** and a year-on-year comparison by month show whether the business is really growing.
- **A UK versus international split** shows how much of the business depends on the home market.

### Customer Ordering Patterns: When to Run Campaigns

![](Images/Screenshot%202026-12-07%20214214%20-%20Copy.png)

- **Sales by day of the week** shows the strongest and weakest trading days.
- **Orders by hour** compares UK and international buying times.
- **A day and hour heatmap** pinpoints the busiest ordering windows.
- **Average order value by month** shows when customers spend most per order.

### Customer Segments: Who to Reward and Win Back

![](Images/Screenshot%202026-12-07%20214254%20-%20Copy.png)

- **Customers are scored on recency, frequency and spend** and placed into segments such as Champions, Loyal, At Risk and Lost.
- **Bar charts compare each segment** by number of customers and by total spend.
- **A win-back table** lists at-risk customers with their recency, order count and spend.

### Product Performance: What to Promote and Fix

![](Images/Screenshot%202026-12-07%20214740.png)

- **Top 10 charts** rank products by net revenue, units sold and cancelled value.
- **A product detail table** shows sales, cancellations and cancellation rate side by side.

### Country Markets: Where to Expand

![](Images/Screenshot%202026-12-07%20214932.png)

- **International markets are ranked by sales**, with the UK filtered out.
- **A monthly trend** shows how each country's sales move over time.
- **A market table** compares orders, customers and average order value per country.

## Data Preparation

The two yearly sheets were combined and cleaned in Power Query.

| Step | Rows after |
|---|---|
| Appended both sheets | 1,067,371 |
| Removed exact duplicate rows (the sheets overlap in early December 2010) | 1,033,036 |
| Removed zero and negative prices | 1,027,017 |
| Kept real products only and dropped stock adjustments such as postage, fees and negative quantities that are not cancellations | 1,021,128 |

Cancelled invoices (starting with "C") were kept on purpose so cancellations could be measured.

**New columns added in Power Query**

| Column | Purpose |
|---|---|
| Transaction Type | Separates sales from cancellations |
| Is Product | Flags postage, fees and other non-product codes |
| Keep Row | Keeps product sales and product cancellations |
| Revenue | Quantity x Price, negative for cancellations |
| Order Date | Date without time, links to the date table |
| Hour | Hour of the day for timing analysis |
| Market | UK or International |
| Customer Type | Identified or Guest or Unknown |

## Data Model

Three tables connected with one-to-many relationships and single-direction filters:

- **Sales:** the fact table
- **Calendar:** the date table, marked as a date table
- **Customers:** one row per identified customer, with recency, frequency and spend scores and a segment

## Notes

- The business scenario is illustrative. The data is real, but the decisions described are an exercise.
- About 13% of sales have no Customer ID, so customer analysis covers identified buyers only.
- December 2011 is incomplete (the data stops on 9 December), so it is left out of year comparisons.