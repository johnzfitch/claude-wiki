---
title: "Revenue by region: Q4 to date"
source_url: https://assets.claude.ai/brand/artifacts/product/artifacts/dashboards/revenue-dashboard.html
description: "Demo shown on “Artifacts”"
updated: 2026-12-28
---

# Revenue by region: Q4 to date

Fernbrook · Aug 1 – Oct 4, 2026 · 27 days left  
BigQuery Live  
Share  
Share dashboard

Viewers see each chart's query and refresh time.

Anyone at Fernbrook can view  
Copy link  
Revenue to date  
$3.21M  
+8.6% vs. Q3 at this point  
Quarter pace  
$4.54M  
Q3 closed at $4.45M  
Top region  
Mountain West  
23% of revenue · +14%

## Revenue by region

Q4 to date and change vs. Q3  
\</> Query

```
select region,
  sum(if(qtr = 'FY26Q4', amount, 0)) as q4,
  sum(if(qtr = 'FY26Q3', amount, 0)) as q3
from finance.revenue_daily
where day_of_qtr <= 65 group by region;
```

Refreshed 9:42 AM · 1.1 s · 48,310 rows

## Week by week

Trend: last 10 weeks  
\</> Query

| Region | Q4 | vs. Q3 | Trend |
| --- | --- | --- | --- |
| Mountain West | $742K | +14% |  |
| Pacific Northwest | $618K | +9% |  |
| Southwest | $571K | +11% |  |
| Midwest | $494K | +6% |  |
| Southeast | $455K | +7% |  |
| Northeast | $330K | −3% |  |

```
select region, week, sum(amount)
from finance.revenue_daily
where day >= '2026-07-27'
group by region, week
order by region, week;
```

Refreshed 9:40 AM · 0.8 s · 26,040 rows
