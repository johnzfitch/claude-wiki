---
title: "Open opportunities — Mountain West"
source_url: https://assets.claude.ai/brand/artifacts/product/artifacts/dashboards/pipeline-dashboard.html
description: "Demo shown on “Artifacts”"
updated: 2026-12-28
---

# Open opportunities — Mountain West

## Open opportunities

Fernbrook · Mountain West region  
Salesforce Live · refreshed 2 min ago  
Share  
Open pipeline  
$2.41M  
48 deals  
Weighted forecast  
$1.02M  
+6% vs. $960K target  
Closing this month  
14 deals  
$1.16M · 48% of pipeline

### Pipeline by stage

Open amount in each stage  
\</> Query  
Open amount · deal count

```
SELECT StageName, SUM(Amount), COUNT(Id)
FROM Opportunity
WHERE IsClosed = false
  AND Region__c = 'Mountain West'
GROUP BY StageName
```

Refreshed 2 min ago · Syncs every 5 min

### Largest open deals

Top 5 by amount  
\</> Query

| Account | Amount | Stage |
| --- | --- | --- |
| Varnoke Mechanical | $185K | Security review |
| Cendrow Plumbing Co. | $142K | Negotiation |
| Ombrisk Home Services | $96K | Security review |
| Tolvesk Roofing | $88K | Proposal |
| Morvish Pest Control | $74K | Demo |
| Kestavo HVAC | $66K | Demo |

Ombrisk moved to Security review 42 min ago

```
SELECT Account.Name, Amount, StageName
FROM Opportunity
WHERE IsClosed = false
  AND Region__c = 'Mountain West'
ORDER BY Amount DESC LIMIT 5
```

Refreshed 2 min ago · Top 5 of 48 open deals
