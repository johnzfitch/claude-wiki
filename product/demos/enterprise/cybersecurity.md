---
title: "Cybersecurity: review a pull request for injection risks"
source_url: https://assets.claude.ai/brand/artifacts/solutions/enterprise/v5/cybersecurity.html
description: "Demo shown on “Claude Enterprise”"
updated: 2026-12-28
---

# Cybersecurity: review a pull request for injection risks

New  
Projects New  
Artifacts  
Customize  
More  
Pinned  
Plan the billing API migration  
Recents  
Compare vendor contracts  
Review PR 482 for injection risks  
Summarize trial safety findings  
Draft the credit memo  
Build the support agent  
Dana Okafor  
orders-api/Review PR 482 for injection risks

Review this pull request for injection risks and suggest a patch for each one.

I’ll trace every place user input reaches a query, a shell call, or a template.

just now  
Read 14 changed files  
Ran 2 commands

**3 findings**, each confirmed with a test request:

just now

- search.py:27 — SQL injection, high
- csv.py:54 — formula injection, medium
- notify.py:12 — unescaped template, medium

#482 orders-api claude/patch-injection-r7Qm CI  
Auto  
Opus  
Extra high  
PR 482, suggested patches

## 1. SQL injection in order search *High* Apply patch

api/orders/search.py

```
 26 def search(term):
 27 - q = f"SELECT * FROM orders
 28 - WHERE name LIKE '%{term}%'"
 29 - return db.run(q)
 30 + q = "SELECT * FROM orders
 31 + WHERE name LIKE %s"
 32 + return db.run(q, [f"%{term}%"])
```

## 2. Formula injection in export *Medium* Apply patch

api/export/csv.py

```
 53 for row in rows:
 54 - writer.writerow(row)
 55 + writer.writerow(map(escape, row))
```

## 3. Unescaped template *Medium* Apply patch

api/notify.py

```
 12 - body = tpl.format(**data)
 13 + body = tpl.render(data)
```

Open preview
