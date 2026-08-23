# Superstore Sales Analysis — AnalystLab Africa Data Analytics Internship

**Weeks 2–3: Business Intelligence Dashboard, Advanced Analysis & KPI Development**

## Project Overview

This project analyzes the **Sample Superstore Sales Dataset** (9,994 order line items, 5,009 orders, 793 customers, 2014–2017) to identify sales, profitability, and business performance trends for a retail business, and to build an interactive Power BI dashboard for stakeholder decision-making.

The project continues across two internship stages:
- **Week 2:** Initial exploration, KPI cards, and a foundational Power BI dashboard.
- **Week 3:** Advanced analysis, additional KPIs and DAX measures, time-based analysis, business problem investigation, and an updated interactive dashboard with insights and recommendations.

## Headline Finding

Six separate lines of investigation — category profitability, regional performance, discount analysis, customer segments, and growth trends — all trace back to a **single root cause**: orders discounted above ~20% are unprofitable across nearly every category, region, and customer segment in the dataset. This single insight explains the Furniture/Tables losses, the Texas/Illinois regional underperformance, and the worst-performing individual customers.

**Full recommendation:** implement a business-wide discount approval threshold at 20%, prioritizing Furniture (Tables/Bookcases), Texas and Illinois, and high-volume Consumer-segment accounts.

## Key Metrics

| Metric | Value |
|---|---|
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Overall Profit Margin | 12.47% |
| Total Orders | 5,009 |
| Total Customers | 793 |
| Sales Growth (2017 vs 2016) | +20.4% |
| Profit Growth (2017 vs 2016) | +14.2% |
| Average Discount | 15.62% |
| Loss-Making Orders | 1,022 of 5,009 (20.4%) |

## Repository Structure

```
├── README.md
├── dashboard/
│   └── Superstore_clean.pbix          # Power BI dashboard (Week 2 + Week 3)
├── documentation/
│   ├── Part1_Project_Continuity_Summary.docx
│   ├── Part2_Advanced_Business_Analysis.docx
│   ├── Part4_DAX_Measures_Documentation.docx
│   ├── Part5_Time_Based_Analysis.docx
│   ├── Part6_Business_Problem_Investigation.docx
│   ├── Part8_Business_Insights_and_Recommendations.docx
│   └── DAX_Measures.md                # All DAX measures, copy-paste ready
└── screenshots/
    ├── page1_dashboard.png
    └── page2_executive_summary.png
```

## Tools Used

- **Microsoft Power BI Desktop** — data modeling, DAX, dashboard
- **Power Query / DAX** — calculated measures and transformations
- **Microsoft Excel** — supporting data checks
- **GitHub** — version control and portfolio hosting

## Dataset

Sample Superstore Sales Dataset — US retail orders, 2014–2017, covering 3 categories (Furniture, Office Supplies, Technology), 17 sub-categories, 4 regions, and 3 customer segments (Consumer, Corporate, Home Office).

## Dashboard

Two-page interactive Power BI dashboard:
- **Page 1 — Dashboard:** KPI cards (Total Sales, Total Profit, Profit Margin, Total Orders, Average Order Value, Sales Growth %, Profit Growth %, Average Discount, Loss-Making Orders %), Sales by Region, Profit by Sub-Category, Sales by Month, Sales by Category, Discount Impact chart, Profit by State, filled map, and slicers for Year, Region, Category, and Segment.
- **Page 2 — Insights & Recommendations:** Executive summary covering key insights, business risks, and opportunities.
  # DAX Measures — Superstore Sales Dashboard

All measures live on the `superstore_clean` table. To use: in Power BI Desktop, right-click the table in the **Fields** pane → **New measure** → paste the formula → Enter.

---

## Existing Measures (Week 2)

### Total Sales
```dax
Total Sales = SUM(superstore_clean[Sales])
```

### Total Profit
```dax
Total Profit = SUM(superstore_clean[Profit])
```

### Total Orders
```dax
Total Orders = DISTINCTCOUNT(superstore_clean[Order ID])
```

### Total Quantity
```dax
Total Quantity = SUM(superstore_clean[Quantity])
```

### Total Customers
```dax
Total Customers = DISTINCTCOUNT(superstore_clean[Customer ID])
```

### Profit Margin
```dax
Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)
```

### Average Order Value
```dax
Average Order Value = DIVIDE([Total Sales], [Total Orders], 0)
```

---

## New Measures (Week 3)

### Sales Growth % (YoY)
```dax
Sales Growth % (YoY) = 
VAR LatestYear =
    CALCULATE ( MAX ( 'superstore_clean'[Order Date].[Year] ), ALL ( 'superstore_clean' ) )
VAR CurrentSales =
    CALCULATE ( [Total Sales], 'superstore_clean'[Order Date].[Year] = LatestYear )
VAR PriorSales =
    CALCULATE ( [Total Sales], 'superstore_clean'[Order Date].[Year] = LatestYear - 1 )
RETURN
    DIVIDE ( CurrentSales - PriorSales, PriorSales, 0 )
```

### Profit Growth % (YoY)
```dax
Profit Growth % (YoY) = 
VAR LatestYear =
    CALCULATE ( MAX ( 'superstore_clean'[Order Date].[Year] ), ALL ( 'superstore_clean' ) )
VAR CurrentProfit =
    CALCULATE ( [Total Profit], 'superstore_clean'[Order Date].[Year] = LatestYear )
VAR PriorProfit =
    CALCULATE ( [Total Profit], 'superstore_clean'[Order Date].[Year] = LatestYear - 1 )
RETURN
    DIVIDE ( CurrentProfit - PriorProfit, PriorProfit, 0 )
```

### Average Discount
```dax
Average Discount = AVERAGE ( 'superstore_clean'[Discount] )
```

### Loss-Making Orders (Count)
```dax
Loss-Making Orders (Count) = 
VAR OrderProfit =
    SUMMARIZE (
        'superstore_clean',
        'superstore_clean'[Order ID],
        "OrderProfit", CALCULATE ( [Total Profit] )
    )
RETURN
    COUNTROWS ( FILTER ( OrderProfit, [OrderProfit] < 0 ) )
```

### Loss-Making Orders %
```dax
Loss-Making Orders % = 
DIVIDE ( [Loss-Making Orders (Count)], [Total Orders] )
```

---

## Formatting Notes

- Set **Sales Growth % (YoY)**, **Profit Growth % (YoY)**, **Profit Margin**, **Average Discount**, and **Loss-Making Orders %** to **Percentage format, 1 decimal place** (Format pane → Format → Percentage).
- The YoY growth measures use an explicit Year filter (not `SAMEPERIODLASTYEAR`) so they always compare the latest full year against the prior year, even without a Year slicer applied on the page.
- The `, 0` third argument in `DIVIDE` ensures cards show **0%** instead of disappearing when a slicer selection has no prior-year data to compare against.

## Current Values (full dataset, no filters)

| Measure | Value |
|---|---|
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Total Orders | 5,009 |
| Total Quantity | 37,873 |
| Total Customers | 793 |
| Profit Margin | 12.47% |
| Average Order Value | $458.61 |
| Sales Growth % (YoY, 2017 vs 2016) | +20.4% |
| Profit Growth % (YoY, 2017 vs 2016) | +14.2% |
| Average Discount | 15.62% |
| Loss-Making Orders (Count) | 1,022 |
| Loss-Making Orders % | 20.4% |

## Business Insights (Summary)

1. Discounting above ~20% is the single biggest threat to profitability.
2. Furniture is a profitable category being undermined by its own discounting.
3. Texas and Illinois are dragging down an otherwise healthy Central region.
4. Profit growth is decelerating even as sales growth holds strong.
5. Q4 is a reliable, repeating growth window — Q1/February consistently underperforms.
6. Consumer segment drives the most revenue but the thinnest margin.

Full detail, evidence, and recommendations for each insight are in [`documentation/Part8_Business_Insights_and_Recommendations.docx`](documentation/Part8_Business_Insights_and_Recommendations.docx).

## Author

**Georgina** — Data Analyst | Data Analytics Intern, AnalystLab Africa
[LinkedIn](https://www.linkedin.com/in/georgina-wawira-0a2782340) · [GitHub](https://github.com/Wawidata) · [Portfolio](https://Wawidata.github.io)

---
*Data Analytics Internship Programme — AnalystLab Africa · #AnalystLabAfrica*
