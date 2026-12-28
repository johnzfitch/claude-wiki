---
title: "Q3 revenue story"
source_url: https://assets.claude.ai/brand/artifacts/product/artifacts/c5ac2de39e/bd3590fbe312.html
description: "Demo shown on “Artifacts”"
updated: 2026-12-28
---

# Q3 revenue story

Data story For the Nov 12 leadership review  
BigQuery  
Refreshes when opened  
Refresh schedule

Numbers refresh when someone opens the story.

Day  
Mon  
Tue  
Wed  
Thu  
Fri  
Sat  
Sun  
Time  
6:00 AM  
7:00 AM  
8:00 AM  
9:00 AM  
Next run **Mon, Nov 9, 7:00 AM**  
Share  
Share data story

Viewers see the latest numbers each time they open it.

Anyone at Fernbrook can view  
Copy link

## Q3 revenue grew 9%, led by Mountain West

Fernbrook · Q3 FY26, Jul 1 – Sep 30 · Updated Mon, Nov 2, 7:00 AM

Revenue reached **$4.45M** in Q3, up **9%** on Q2 and **31%** on a year ago.

**Mountain West** added **$125K** after the Denver office opened, a third of the growth. **Northeast** slipped **3%** as two renewals moved into Q4.

What moved revenue  
+$160K Enterprise expansion  
+$125K Mountain West, Denver office  
+$125K Pro price increase  
−$40K Northeast renewals moved to Q4  
+$370K Q2 to Q3  
Continues: regions, retention, Q4 outlook ↓

### Revenue by quarter

$M · certified metric  
revenue_recognized  
\</> Query  
Certified metric · Beta  
revenue_recognized  
**Owner** Finance data team  
**Source** BigQuery  
**Table** finance.revenue_recognized

```
select fiscal_quarter,
  sum(amount) as revenue
from finance.revenue_recognized  -- certified
group by 1 order by 1;
```

Refreshed Mon 7:00 AM · 0.9 s
