# E-Commerce Sales Analysis (Power BI)

**Author:** Ilir Pajo
**Tools:** Power BI, Power Query, DAX
**Project type:** Data analytics for e-commerce

I built this project to see what a large set of e-commerce transactions can tell a business. The dataset covers 2021 to 2025 and includes revenue, orders, quantity sold, profitability, customers, marketing, delivery and reviews. The goal is simple: turn raw sales data into insights that different teams can use to make better decisions.

The final result is a six-page Power BI report with a cleaned data model, custom navigation, a synchronized filter panel and a page of key insights and recommendations.

## Table of contents

1. [Project overview](#1-project-overview)
2. [Stakeholders and business questions](#2-stakeholders-and-business-questions)
3. [Dataset](#3-dataset)
4. [Data cleaning](#4-data-cleaning)
5. [Data model](#5-data-model)
6. [Dashboard pages](#6-dashboard-pages)
7. [Key insights](#7-key-insights)
8. [Recommendations](#8-recommendations)
9. [Limitations and notes](#9-limitations-and-notes)
10. [Repository structure and how to reproduce](#10-repository-structure-and-how-to-reproduce)

---

## 1. Project overview

The report answers questions about sales, customers, products, delivery and marketing. It is organized in pages, one for each area, so each team can go straight to what matters to them.

| Page | What it covers |
|---|---|
| Executive Summary | Sales, profit and margin, channels, categories and countries |
| Customer Analysis | Loyalty, age groups, segments and top customers |
| Delivery Performance | On-time delivery, delays and their effect on ratings |
| Product & Category | Revenue concentration, margins and top products |
| Marketing and Reviews | Campaigns, coupons, sentiment and key influencers |
| Insights | Findings and recommendations for every page |

---

## 2. Stakeholders and business questions

The report is written for the people who would use it to make decisions:

| Stakeholder | Question they ask |
|---|---|
| CEO | Is the company growing, and what are the risks? |
| Sales Manager | What sells, where, and through which channel? |
| Marketing Department | Are campaigns worth the budget if they do not raise order value? |
| Operations Department | Why are about 15% of delivered orders late, and how much does that affect ratings? |
| CRM Manager | How do we grow new customers when about 94% of sales come from loyal ones? |
| Product / Merchandising Manager | Why do the biggest categories earn lower margins? |

---

## 3. Dataset

**E-Commerce Sales Analytics Dataset: 150K+ transactions, 2021 to 2025.** It follows the full e-commerce cycle: customers, products, revenue, profit, discounts, marketing, delivery, returns and loyalty.

Source link: _add the link here_

After loading, the data has:

- **138,116 orders** in the order table (the file is named "150k", but this is the real count)
- **about 398K order lines** in the order items table
- **4 source tables:** orders, order items, customers and products

---

## 4. Data cleaning

All cleaning was done in **Power Query**, so the process repeats automatically when the data refreshes.

### General rules

| Rule | Why |
|---|---|
| IDs (order, customer, product) are stored as **Text** | Stops IDs from being treated as numbers |
| Dates are **Date**, amounts **Decimal Number**, quantities **Whole Number** | Correct totals and time calculations |
| **Trim** and **Clean** only on text columns | Applying them to dates or numbers causes errors |
| Nulls are handled by business meaning | Replacing with zero would distort averages |
| Full column profiling used only for quality checks | Keeps the editor fast while working |

### 4.1 ecommerce_sales (order level, 138,116 rows)

One row per order: status, dates, delivery, rating, campaign and return information.

| # | Issue found | Action | Validation |
|---|---|---|---|
| 1 | Wrong data types | Dates to Date, IDs to Text, decimals to Decimal Number | 0% errors in Column quality |
| 2 | `customer_rating` showed 100% empty | The cause was the decimal separator. Used **Change Type using Locale** | About 18% empty, values between 1 and 5 |
| 3 | `order_date` errors after Trim and Clean | Removed the date column from that step | No errors left |
| 4 | About 93% nulls in `return_status` and `return_reason` | Replaced with "Not Returned" and "N/A" | Only returned orders have a reason |
| 5 | About 80% nulls in `coupon_code`, about 60% in `campaign_name` | Replaced with "No Coupon" and "No Campaign" | Used later to compare orders with and without a campaign |
| 6 | Nulls in `delivery_days` | Kept as null. They belong to orders that were not delivered, and zero would lower the average | Cross-checked with `order_status` |
| 7 | Possible duplicate orders | Checked `order_id`, nothing removed | Row count equals the source (138,116) |
| 8 | Item-level columns duplicated `order_items` | Removed `quantity`, `gross_sales`, `discount_amount`, `tax_amount`, `shipping_cost`, `net_sales`, `product_cost`, `profit`, `profit_margin_percentage` | Sales figures now come only from `order_items` |
| 9 | Customer attributes duplicated `customer_master` | Removed name, city, state, country, postal code, segment, age, gender and region. Kept `customer_id` | A merge check showed identical values |

**A detail worth knowing:** `delivery_status = Cancelled` (24,557) is not the same as `order_status = Cancelled` (8,398). It combines Cancelled (8,398), Pending (6,697) and Returned (9,462). That is why the KPI is called **Not Delivered**.

### 4.2 order_items (item level, about 398K rows)

One row per product inside an order. This is the source for Net Sales, Profit and Quantity.

| # | Issue found | Action | Validation |
|---|---|---|---|
| 1 | Wrong data types | Amounts to Decimal Number, quantity to Whole Number | No errors |
| 2 | Decimal separator issues | Locale conversion where needed | No nulls or errors in value columns |
| 3 | **Remove Duplicates was deleting valid rows** | Removed that step | Order counts match `ecommerce_sales` (138K) |
| 4 | `discount_percentage` | Set to Percentage (values from 0 to 0.6) | Maximum is 60%, no scaling needed |
| 5 | Negative `profit` | Kept. Every case has net sales below product cost because of heavy discounts | Checked the discount level on those rows |

### 4.3 customer_master (one row per customer)

| # | Issue found | Action | Validation |
|---|---|---|---|
| 1 | Data types | IDs to Text, age to Whole Number | No errors |
| 2 | Text inconsistencies | Trim, Clean and Capitalize Each Word | Categories checked with "Load more" |
| 3 | Capitalization broke abbreviations | Replace Values: "Usa" to "USA", "Uk" to "UK", "Uae" to "UAE" | Charts and maps show correct names |
| 4 | Relationship key | Confirmed `customer_id` is unique | Distinct equals Unique |

### 4.4 product_catalog (one row per product)

| # | Issue found | Action | Validation |
|---|---|---|---|
| 1 | Data types | `product_id` to Text, prices to Decimal Number | No errors |
| 2 | Text inconsistencies | Trim and Clean on text columns | Categories checked |
| 3 | Relationship key | Confirmed `product_id` is unique | Distinct equals Unique |
| 4 | Product names can repeat | Charts and filters use `product_id` or a combined label | Top N results are correct |

### 4.5 Dim_Date (created with DAX)

A calendar table built from the first to the last `order_date`, marked as a date table and related to `order_date`. Month is sorted by Month Number so months appear in the right order.

```dax
Dim_Date =
ADDCOLUMNS(
    CALENDAR(
        MIN(ecommerce_sales_customer_analytics_150k[order_date]),
        MAX(ecommerce_sales_customer_analytics_150k[order_date])
    ),
    "Year", YEAR([Date]),
    "Month Number", MONTH([Date]),
    "Month", FORMAT([Date], "MMM"),
    "Quarter", "Q" & QUARTER([Date])
)
```

---

## 5. Data model

I used a star schema. `customer_master` and `Dim_Date` filter the orders table, the orders table filters `order_items`, and `product_catalog` filters `order_items`. All relationships are one-to-many.

![Data model](Image/Data_Model.png)

Three rules keep the numbers trustworthy:

- **No double counting:** sales, profit and quantity come only from `order_items`. Delivery, ratings, returns and campaign metrics come only from the orders table.
- **Reconciliation:** order counts match between the two tables (138K).
- **Net Sales excludes cancelled orders.** Returned and pending orders are still included (see the notes at the end).

---

## 6. Dashboard pages

Every page has the same layout: a title, a navigation panel with icons, a **Filter** button and a synchronized filter panel (Year, Quarter, Month, Customer Segment, Customer Country, Payment Method and Brand). A filter chosen on one page applies to all pages.

### 6.1 Executive Summary

![Executive Summary Dashboard](Image/Executive_Summary_Dashboard.png)

**What is on the page**

- Five KPI cards: Net Sales, Total Orders, Quantity, Profit and Profit Margin, each with a comparison against the previous year
- Area chart of Net Sales and Profit by month
- Pie chart of Net Sales by sales channel
- Treemaps of Net Sales by product category and by customer country

**Core measures**

```dax
Net Sales =
CALCULATE(
    SUM(order_items[net_sales]),
    ecommerce_sales_customer_analytics_150k[order_status] <> "Cancelled"
)

Total Orders =
CALCULATE(
    DISTINCTCOUNT(ecommerce_sales_customer_analytics_150k[order_id]),
    ecommerce_sales_customer_analytics_150k[order_status] <> "Cancelled"
)

Quantity =
CALCULATE(
    SUM(order_items[quantity]),
    ecommerce_sales_customer_analytics_150k[order_status] <> "Cancelled"
)

Profit =
CALCULATE(
    SUM(order_items[profit]),
    ecommerce_sales_customer_analytics_150k[order_status] <> "Cancelled"
)

Profit Margin = DIVIDE([Profit], [Net Sales])
```

**Year-over-year comparison.** The cards show a coloured arrow and the change against the same period last year. It only appears when a single year is selected. Otherwise a total across all years compared against a shifted period would give a number with no business meaning.

```dax
Net Sales Trend Label =
VAR PY = CALCULATE([Net Sales], SAMEPERIODLASTYEAR(Dim_Date[Date]))
VAR c = IF(HASONEVALUE(Dim_Date[Year]), DIVIDE([Net Sales] - PY, PY))
RETURN
IF(ISBLANK(c), "Select a year to compare",
   IF(c >= 0, "▲ ", "▼ ") & FORMAT(ABS(c), "0.0%") & " vs last year")
```

**What I found**

- Net Sales is **180.10M**, with **76.32M** profit and a **42.38%** margin.
- Mobile App (72.03M, 40%) and Website (62.87M, 34.91%) bring in about 75% of sales. Marketplace adds 27.04M (15.01%) and Social Media 18.16M (10.08%).
- Electronics is the largest category at 38.48M. The top three categories (Electronics, Jewelry, Home Appliances) make up about 48% of sales.
- The USA alone generates 104.36M, around 58% of sales and more than all other countries combined.
- November and December bring about 46M, roughly a quarter of the year. December is more than double February.
- Margin falls in the last quarter. Monthly totals suggest about 50% in the early months against roughly 33% in November and December. I suspect heavier discounting, but I have not tested that yet.

### 6.2 Customer Analysis

![Customer Analysis](Image/Customer_Analysis.png)

**What is on the page:** Net Sales by month and customer type, Net Sales by product category, donuts for age group and customer segment, and a Top 10 customers table.

**What I found**

- Loyal customers drive about 94% of monthly sales. New customers contribute only a tiny fraction.
- Age groups are fairly even (about 17% to 18% each), except 18 to 24, which is the weakest at 12.3%.
- By segment, Consumer is 55% of sales, Premium 25%, Business 10% and VIP 10%.
- Sales are not concentrated in a few buyers: the Top 10 customers total about 306K, around 0.2% of Net Sales.

The Top 10 table uses `customer_id`, not `customer_name`. Names repeat across different customers, so filtering by name would merge unrelated people and give wrong totals.

### 6.3 Delivery Performance

![Delivery Performance](Image/Delivery_Performance.png)

**What is on the page:** ten KPI cards, Average Delivery Days against Estimated Days by month, the top five warehouses by delay rate, delivery status by shipping method, average rating by delivery status, and a donut of orders by delivery status.

**Key measures**

```dax
Delivered Orders =
CALCULATE(
    DISTINCTCOUNT(ecommerce_sales_customer_analytics_150k[order_id]),
    ecommerce_sales_customer_analytics_150k[delivery_status] IN { "Delayed", "On Time", "Early" }
)

Delayed Rate = DIVIDE([Delayed Orders], [Delivered Orders])
```

**What I found**

- Of **114K delivered orders**, 76.54% arrived on time, 8.59% early and 14.87% late.
- Actual delivery takes **4.56 days** against **4.30 promised**. The gap of about 0.26 days is stable all year.
- Delay rates are almost the same across warehouses (15.2% to 15.8%) and shipping methods (14.5% to 15.0%). Express and Same Day are no faster than Economy.
- Delays hurt ratings: **3.2** for delayed orders, **3.7** on time and **4.0** early.

### 6.4 Product & Category Performance

![Product and Category Performance](Image/Product_Category.png)

**What is on the page:** a Pareto chart (products ranked by revenue with a running share), a scatter plot of Net Sales against Profit Margin by category, a treemap of Net Sales and Profit by category, and a Top 10 products table.

**What I found**

- Revenue is spread across many products. The Top 10 sell about 8.5M together, under 5% of total sales.
- The biggest categories earn lower margins. Electronics sits at about 33%, while several smaller categories reach 45% to 55%.
- The Top 10 products average a margin of about 32%, well under the overall 42%.

### 6.5 Marketing and Reviews

![Marketing and Reviews](Image/Marketing_Reviews.png)

**What is on the page:** campaign KPIs, orders with a campaign by month, Net Sales by campaign, Net Sales and Profit by marketing channel, a coupon table, review sentiment, average rating by channel and a Key Influencers visual.

**What I found**

- About **55K orders (40%)** use a campaign, yet average order value is the same with or without one (**1.38K** against **1.39K**). Total discounts reach **35.48M**.
- Channels differ in volume (Organic Search about 36M, YouTube about 5M), but margin (about 42%) and average rating (3.7) are the same in every channel.
- One campaign, Default_Campaign, brings about 29M. Each named campaign brings only 2M to 3M.
- Reviews: 56.5% positive, 25% neutral, 17.8% without feedback and under 1% negative.
- Key Influencers shows that on-time delivery makes a positive review about **2.9 times** more likely, and a late delivery makes a negative review about **30 times** more likely. Negative reviews are very rare, so this is a large ratio on a small base.

### 6.6 Insights

A dedicated page that gathers the findings and recommendations for each page of the report, so a busy reader can skip the charts and read the conclusions.

---

## 7. Key insights

1. **Sales peak at the end of the year.** November and December are about a quarter of annual sales, but margin drops in the same months.
2. **Sales depend on a few places.** The USA brings about 58% of revenue, and the Mobile App and Website bring about 75%.
3. **Delays cost customer satisfaction.** Late orders score 3.2 against 4.0 for early ones, and delay rates do not depend on the warehouse or shipping method.
4. **Big categories earn less per sale.** Electronics sells the most but has one of the lowest margins.
5. **Campaigns do not raise order value.** Orders with a campaign are about as large as those without, while discounts total 35.48M.
6. **Loyal customers carry the business.** New customers contribute very little.

---

## 8. Recommendations

1. **Reduce delays.** Either align the promised delivery time with actual performance or fix the process behind the systematic 0.26-day gap. Then find out why faster shipping methods show no advantage.
2. **Protect margin during discounts.** Set a minimum price so items do not sell below cost, and review discount depth in November and December.
3. **Prepare for the peak.** Plan stock, delivery capacity and campaigns before November.
4. **Evaluate campaign return.** If campaigns do not lift order value, test whether the discount budget is better spent elsewhere.
5. **Review Electronics pricing and bundles.** It is the biggest category, so a small margin gain there matters most.
6. **Grow beyond the loyal base.** Test acquisition offers for new customers and targeted campaigns for the 18 to 24 group.
7. **Reduce dependence on the USA.** Grow the UK and Germany, the next two markets.

These are suggestions drawn from the data. The final decisions depend on business context that the data cannot show.

---

## 9. Limitations and notes

- **The data looks synthetic** (random names and cities), so the findings show the analysis approach rather than real business performance.
- **Monthly charts combine all years.** January, for example, adds up January of 2021 to 2025.
- **Net Sales excludes cancelled orders only.** Returned and pending orders are still counted. A stricter definition would also exclude returns.
- **Product filters and order-level metrics.** `product_catalog` connects only to `order_items`, so filtering by category or brand does not change rating, delivery or return metrics, which live in the orders table.
- **Key Influencers shows association, not cause.** A late delivery and a bad review travel together, which does not prove it is the only reason.
- **Negative profit is real, not an error.** Every negative case is an item sold below its cost after a heavy discount.

---

## 10. Repository structure and how to reproduce

```
.
├── README.md
├── E-commerce.pbix
├── data/
│   ├── customer_master.csv
│   ├── dataset_statistics.csv
│   ├── ecommerce_sales_customer_analytics_150k.csv
│   ├── order_items.csv
│   └── product_catalog.csv
├── Image/
│   ├── Data_Model.png
│   ├── Executive_Summary_Dashboard.png
│   ├── Customer_Analysis.png
│   ├── Delivery_Performance.png
│   ├── Product_Category.png
│   └── Marketing_Reviews.png
├── theme/
│   └── Ecommerce_Light_Vibrant_Theme.json
└── nav_icons/
    └── (logo and navigation icons)
```

**To reproduce the report**

1. Download the dataset and place the four source files in the `data` folder.
2. Open `E-commerce.pbix` in Power BI Desktop.
3. Go to **Transform data → Data source settings** and point each source to your local file path.
4. Click **Refresh**. Power Query applies the cleaning steps automatically.
5. Check the relationships in **Model view** and make sure `Dim_Date` is marked as a date table.
6. Optional: import the theme from **Design → Themes → Browse for themes**.

**Notes on the report features:** the filter panel and the Insights page use bookmarks and navigation buttons. Hold **Ctrl** and click to test them in Power BI Desktop. In **Reading view** or Power BI Service, a normal click works.