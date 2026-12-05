qq1  `# Olist Supply Chain & Delivery Analysis

Power BI analysis of delivery performance, using the Olist Brazilian e-commerce public dataset (99,441 orders, Sep 2016 to Aug 2018).

## Objective
Measure how reliably orders are delivered, find where deliveries are late, and show how late delivery affects customer satisfaction.

## Tools
Excel, Power Query, Power BI (DAX)

## Dashboard

### Overview
![Overview](screenshots/overview.png)

### Delivery Performance
![Delivery Performance](screenshots/delivery-performance.png)

## Key KPIs
| KPI | Value |
|---|---|
| Total orders | 99,441 |
| On-time delivery % | 91.9% |
| Average delivery time | 12.5 days |
| Average review score | 4.09 |
| Total revenue (sum of item prices) | about 14M (Brazilian reals) |

## Key findings
1. **Alagoas (AL) has the weakest delivery performance:** 76.1% on-time across 413 orders, about 16 points below the overall rate. Maranhão (MA, 80.3%, 747 orders) and Piauí (PI, 84.0%, 495 orders) follow.
2. **Late delivery hurts reviews:** late orders average a review score of about 2.6, compared with about 4.3 for on-time orders.
3. **Late orders peaked in March 2018** (about 1,500 late orders), with an earlier peak in November 2017 (about 1,050), which coincides with periods of high order volume.

## Recommendations
- Review estimated delivery times and carrier performance for the lowest-performing states (AL, MA, PI).
- Monitor late orders monthly and plan extra capacity ahead of demand peaks.
- Track the review score of late orders as an early signal of customer dissatisfaction.

## Method
1. **Cleaning:** standardized formats, checked duplicates, missing values and delivery timestamps in Excel and Power Query. Blank delivery dates for cancelled or undelivered orders were kept blank.
2. **Data model:** 7 linked tables (orders, order_items, customers, sellers, products, order_reviews, category_translation) plus a DAX Calendar table. One review is kept per order.
3. **Calculated columns (orders):** Purchase Date, Delivery Days, Delay Days, Is Late, Delivery Status.
4. **DAX measures:** Total Orders, Late Orders, On-Time Delivery %, Avg Delivery Days, Avg Delay Days (Late Orders), Cancellation Rate, Total Revenue, Freight Cost, Freight % of Revenue, Avg Review Score.
5. **Dashboard:** KPI cards, on-time % by state, monthly orders and late orders, review score by delivery status, and a state slicer.

### Definitions
- **Late order:** delivered after the estimated delivery date.
- **On-Time Delivery %:** on-time delivered orders divided by all delivered orders. Cancelled and undelivered orders are excluded.

### Limitations
- Monthly trends use full months only (Jan 2017 to Aug 2018). Earlier and later months have very few orders.
- State comparisons ignore states with fewer than about 100 orders, because small samples distort percentages.
- This is a public dataset, so findings describe this data and not any real company's performance.

## AI assistance
This project was built with AI assistance (Claude). I defined the analysis goals and KPIs, used AI to help generate the Power BI project structure and DAX formulas, then tested the results against the data and corrected errors (for example, a measure that returned over 100% on-time delivery because blank values were counted as zero). I reviewed every measure and can explain how each one works.

## How to open
1. Download this repository.
2. Open `Olist_Supply_Chain.pbix` in Power BI Desktop, or open `Olist_Supply_Chain/Olist.pbip` (keep the `Olist.SemanticModel` and `Olist.Report` folders next to it).
3. If the data does not load, go to Home > Transform data > Edit parameters, set `DataFolder` to the path of the `data` folder, then click Close & Apply and Refresh.

## Repository structure
README.md
screenshots/        dashboard screenshots
data/               cleaned CSV files
Olist_Supply_Chain/ Power BI project (.pbip)
Olist_Supply_Chain.pbix

## Data source
Olist Brazilian E-Commerce Public Dataset (Kaggle).
