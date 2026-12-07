# Online Retail Sales Analysis: DAX Measures

All DAX used in the Power BI model: the date table, the calculated columns, the customer scoring and the report measures. For the project background see [overview.md](overview.md), and for the findings see [insights.md](insights.md).

## Model Reference

- **Sales:** fact table with Revenue, Transaction Type, Order Date, Hour, Invoice, Customer ID and Quantity
- **Calendar:** date table, marked as a date table
- **Customers:** one row per identified customer

## 1. Calendar Table

**Purpose:** One row per day from the first sale to the end of 2011, with labels used for sorting and for the year-on-year comparison. Weekday No uses Monday as day 1.

```dax
Calendar =
ADDCOLUMNS (
    CALENDAR ( DATE ( 2009, 12, 1 ), DATE ( 2011, 12, 31 ) ),
    "Year", YEAR ( [Date] ),
    "Month", FORMAT ( [Date], "MMM" ),
    "Month No", MONTH ( [Date] ),
    "Year Month", FORMAT ( [Date], "YYYY-MM" ),
    "Weekday", FORMAT ( [Date], "ddd" ),
    "Weekday No", WEEKDAY ( [Date], 2 ),
    "Trading Year",
        SWITCH (
            TRUE (),
            [Date] <= DATE ( 2010, 11, 30 ), "Year 1",
            [Date] <= DATE ( 2011, 11, 30 ), "Year 2",
            "Partial"
        )
)
```

## 2. Calculated Columns on Sales

**Time Slot:** Groups the hour of the day into eight 3-hour windows.

```dax
Time Slot =
SWITCH (
    INT ( Sales[Hour] / 3 ),
    0, "00-03",
    1, "03-06",
    2, "06-09",
    3, "09-12",
    4, "12-15",
    5, "15-18",
    6, "18-21",
    7, "21-24"
)
```

**Time Slot No:** Sort column so the slots appear in time order.

```dax
Time Slot No = INT ( Sales[Hour] / 3 )
```

**Months Since First:** How many months after a customer's first purchase each order happened, used for cohort and retention views.

```dax
Months Since First =
DATEDIFF ( RELATED ( Customers[First Purchase] ), Sales[Order Date], MONTH )
```

## 3. Calculated Columns on Customers

**First Purchase and Last Purchase:** First and latest order date for each customer.

```dax
First Purchase = CALCULATE ( MIN ( Sales[Order Date] ) )
```

```dax
Last Purchase = CALCULATE ( MAX ( Sales[Order Date] ) )
```

**Recency Days:** Days between the customer's last order and the last date in the data.

```dax
Recency Days =
DATEDIFF (
    Customers[Last Purchase],
    MAXX ( ALL ( Sales ), Sales[Order Date] ),
    DAY
)
```

**Frequency:** Number of separate sale invoices per customer.

```dax
Frequency =
CALCULATE (
    DISTINCTCOUNT ( Sales[Invoice] ),
    Sales[Transaction Type] = "Sale"
)
```

**Monetary:** Total net spend per customer.

```dax
Monetary = CALCULATE ( SUM ( Sales[Revenue] ) )
```

**Cohort:** Month of first purchase, used to group customers into cohorts.

```dax
Cohort = FORMAT ( Customers[First Purchase], "YYYY-MM" )
```

## 4. RFM Scores and Segment

**R Score:** 5 for the most recent buyers down to 1 for the longest silent.

```dax
R Score =
SWITCH (
    TRUE (),
    Customers[Recency Days] <= 30, 5,
    Customers[Recency Days] <= 90, 4,
    Customers[Recency Days] <= 180, 3,
    Customers[Recency Days] <= 365, 2,
    1
)
```

**F Score:** 5 for ten or more orders down to 1 for a single order.

```dax
F Score =
SWITCH (
    TRUE (),
    Customers[Frequency] >= 10, 5,
    Customers[Frequency] >= 5, 4,
    Customers[Frequency] >= 3, 3,
    Customers[Frequency] = 2, 2,
    1
)
```

**M Score:** Ranks customers by spend and splits them into five equal groups, 5 for the top fifth.

```dax
M Score =
VAR RankPos =
    RANKX ( ALL ( Customers ), Customers[Monetary], , DESC )
RETURN
    6 - ROUNDUP ( DIVIDE ( RankPos, COUNTROWS ( ALL ( Customers ) ) ) * 5, 0 )
```

**Segment:** Turns the scores into a label marketing can act on.

```dax
Segment =
SWITCH (
    TRUE (),
    Customers[R Score] >= 4 && Customers[F Score] >= 4, "Champions",
    Customers[R Score] >= 3 && Customers[F Score] >= 3, "Loyal",
    Customers[R Score] >= 4, "New or Promising",
    Customers[R Score] <= 2 && Customers[F Score] >= 3, "At Risk",
    Customers[R Score] = 1, "Lost",
    "Needs Attention"
)
```

| Segment | Rule |
|---|---|
| Champions | Recent and frequent buyers (R and F of 4 or 5) |
| Loyal | Reasonably recent with 3 or more orders |
| New or Promising | Recent buyers with few orders |
| At Risk | Used to order often but have gone quiet |
| Lost | Not seen for over a year |
| Needs Attention | Everyone else |

## 5. Report Measures

### Revenue

**Gross Sales:** Value of sales before cancellations.

```dax
Gross Sales =
CALCULATE ( SUM ( Sales[Revenue] ), Sales[Transaction Type] = "Sale" )
```

**Cancelled Value:** Value of cancelled invoices, shown as a positive number.

```dax
Cancelled Value =
- CALCULATE ( SUM ( Sales[Revenue] ), Sales[Transaction Type] = "Cancelled" )
```

**Net Revenue:** Sales after cancellations.

```dax
Net Revenue = SUM ( Sales[Revenue] )
```

**Cancellation %:** Share of gross sales that was cancelled.

```dax
Cancellation % = DIVIDE ( [Cancelled Value], [Gross Sales] )
```

### Orders and Customers

**Orders:** Count of sale invoices.

```dax
Orders =
CALCULATE (
    DISTINCTCOUNT ( Sales[Invoice] ),
    Sales[Transaction Type] = "Sale"
)
```

**Customers Count:** Distinct identified customers in the current filter.

```dax
Customers Count = DISTINCTCOUNT ( Sales[Customer ID] )
```

**Avg Order Value:** Gross sales per order.

```dax
Avg Order Value = DIVIDE ( [Gross Sales], [Orders] )
```

**Units Sold:** Items sold, excluding cancellations.

```dax
Units Sold =
CALCULATE ( SUM ( Sales[Quantity] ), Sales[Transaction Type] = "Sale" )
```

### Growth

**Sales LY:** Net revenue for the same period one year earlier.

```dax
Sales LY =
CALCULATE ( [Net Revenue], DATEADD ( 'Calendar'[Date], -1, YEAR ) )
```

**YoY %:** Year-on-year growth in net revenue.

```dax
YoY % = DIVIDE ( [Net Revenue] - [Sales LY], [Sales LY] )
```

### Customers and Segments

**Repeat Customer %:** Share of customers who ordered more than once.

```dax
Repeat Customer % =
DIVIDE (
    COUNTROWS ( FILTER ( Customers, Customers[Frequency] > 1 ) ),
    COUNTROWS ( Customers )
)
```

**Segment Customers:** Number of customers in the current segment.

```dax
Segment Customers = COUNTROWS ( Customers )
```

**Segment Value:** Total spend of the current segment.

```dax
Segment Value = SUM ( Customers[Monetary] )
```

## Notes

- Cancelled invoices start with "C" and are kept in the data on purpose, so cancellations can be measured.
- Net Revenue works because cancelled rows carry negative revenue.
- Year-on-year comparisons skip the partial December 2011.