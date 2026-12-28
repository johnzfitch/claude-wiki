---
title: "Signups — this week vs. last month"
source_url: https://assets.claude.ai/brand/artifacts/product/artifacts/dashboards/signups-dashboard.html
description: "Demo shown on “Artifacts”"
updated: 2026-12-28
---

# Signups — this week vs. last month

## Signups: this week vs. last month

Sep 28 – Oct 4 vs. September · Snowflake  
Live · refreshed 2 min ago  
Share  
Signups this week  
412  
+30% vs. 317 a week in Sept  
Daily average  
59  
+14 vs. 45 in Sept  
Trial to paid, 7-day  
18.4%  
+1.3 pts vs. 17.1% in Sept

### Daily signups

\</> Query  
This week Sept, same weekday avg

```
select date(created_at) as day,
       count(*) as signups
from trial_signups
where created_at >= '2026-09-01'
group by day order by day;
```

### Signups by channel

\</> Query  
This week Sept, avg week

```
select channel, count(*) as signups
from trial_signups
where created_at >= '2026-09-28'
group by 1 order by 2 desc;
```
