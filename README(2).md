# Online Retail Sales Analysis: Key Insights

What the dashboard says about when, who, what and where marketing should spend next. For the project background and data cleaning steps, see [overview.md](overview.md).

## Sales Performance

![](Images/Screenshot%202026-12-07%20214147%20-%20Copy.png)

- **Sales are heavily seasonal, not steadily growing.** September to November brings in about 36% of the whole year's sales, and November alone is about 15%.
- **November is the peak in both years.** It reached about 1.43M in 2010 and 1.45M in 2011, almost level, which explains why growth looks so flat at 2.5%.
- **February and April are the weakest months,** at roughly 0.5M each, less than half of November.
- **The home market carries the business.** International customers add only about 14% of sales, so the UK decides most results.
- **Cancellations are small overall.** About 3.6% of gross sales (0.72M of 19.64M) was cancelled, so returns are not the main growth problem.

## Customer Ordering Patterns: When to Run Campaigns

![](Images/Screenshot%202026-12-07%20214214%20-%20Copy.png)

- **Weekdays are where the money is.** Thursday is the strongest day, followed by Tuesday, with Friday the weakest weekday.
- **Sundays trade at about half the level of a normal weekday,** and Saturday has almost no orders, so weekend campaigns are not worth the budget.
- **Orders cluster around midday.** About 43% of orders land between 12 pm and 3 pm and another 31% between 9 am and 12 pm, so roughly three quarters come before 3 pm.
- **Before 9 am and after 6 pm are quiet,** each holding only about 2% of orders. This looks like a business-buyer pattern rather than late-night consumer shopping.

## Customer Segments: Who to Reward and Win Back

![](Images/Screenshot%202026-12-07%20214254%20-%20Copy.png)

- **A small group drives most of the revenue.** Champions are about 27% of customers but bring about 75% of all spend, roughly 12.2M.
- **Spend is concentrated.** The top 20% of customers account for about 77% of total spend.
- **Loyalty is already decent.** About 72% of identified customers have ordered more than once.
- **There is a clear win-back pool.** At Risk customers number around 735 and have spent about 1.44M, but have been silent for 350 days on average.
- **Lost customers are low value.** About 1,200 customers (21%) generate only about 3% of spend, so they are a poor target for heavy discounts.
- **New or Promising customers are still small,** at about 2% of spend, which shows how few first-time buyers become regulars.

## Product Performance: What to Promote and Fix

![](Images/Screenshot%202026-12-07%20214740.png)

- **A handful of gift items lead sales.** The Regency Cakestand 3 Tier (about 314K) and the White Hanging Heart T-Light Holder (about 252K) are far ahead, followed by Party Bunting, Jumbo Bag Red Retrospot and Assorted Colour Bird Ornament at roughly 130K to 150K each.
- **The top sellers are also cancelled often in absolute terms,** but their cancellation rates stay low, so they are safe to promote.
- **Two products show an extreme cancellation pattern.** Paper Craft, Little Birdie (about 168K) and Medium Ceramic Top Storage Jar (about 77K) were cancelled almost completely, which points to single bulk orders that were reversed rather than a product quality issue.
- **Cancelled value should be read next to sales.** A big cancelled number only matters when the cancellation rate is also high.

## Country Markets: Where to Expand

![](Images/Screenshot%202026-12-07%20214932.png)

- **EIRE and the Netherlands lead international sales** at about 623K and 550K, but both depend on very few buyers (3 and 22 customers).
- **Germany and France are the broad-based markets.** They bring about 383K and 311K from 107 and 93 customers, which makes them steadier targets.
- **Order values differ widely.** The Netherlands averages about 2,545 per order and Australia about 1,885, against about 510 in Germany and France, so these look like wholesale accounts.
- **Australia is small but valuable,** with only 15 customers and about 168K in sales.

## Recommendations for Marketing

1. **Prepare for the autumn peak early.** Start campaigns in September and stock the best sellers before October.
2. **Fill the weak months.** Use targeted offers in February and April, when sales fall to about half of peak levels.
3. **Send emails and promotions on Tuesday and Thursday mornings,** ahead of the midday ordering window.
4. **Protect Champions first.** Reward the 1,600 or so Champions with early access and loyalty offers, since they carry about three quarters of spend.
5. **Run a win-back campaign for At Risk customers,** the group with the best return on effort, and avoid heavy spend on Lost customers.
6. **Grow Germany and France through more customers,** and manage the Netherlands, EIRE and Australia as key accounts.
7. **Promote the top five gift products** and review any item with a cancellation rate above normal.

## Notes

- Figures are rounded and based on the cleaned data (duplicates, zero prices and non-product codes removed).
- Segment numbers cover identified customers only, about 5,850 in total.
- December 2011 is incomplete, so it is not used for year comparisons.