---
title: "Ask-the-company agent: the result"
source_url: https://assets.claude.ai/brand/artifacts/product/overview/overview-films__ask-the-company__0.html
description: "Demo shown on “Claude”"
updated: 2026-12-28
---

# Ask-the-company agent: the result

## #ask-the-company

**Elena Barna** 10:42 AM

Quick one before I open a PR — **who owns the `orders` table?** I need to add a column for the refunds work and I don’t know who has to review the migration.

**Claude** AGENT 10:43 AM

**@commerce-platform owns it, and migrations get a second review from @data-platform.** The trail:

- The table lives in `orders-service` — `/services/orders/` is owned by **@commerce-platform**, with Angela Patel as the named individual owner (CODEOWNERS, line 3).
- Anything under `/services/orders/migrations/` also requires **@data-platform** — added three weeks ago in `8c41e7d`, “Add data-platform as co-owner of order migrations.”
- The warehouse copy, `analytics.orders`, is a dbt model maintained by data-platform (marts/orders.yml, line 12 · Confluence — Orders data model).

So: open the PR against `orders-service` and expect two reviews — @Angela Patel for the schema change, plus one data-platform reviewer for the migration.

One thing I’m *not* sure about: whether warehouse backfills follow the same path. Angela made the last ownership change and would know.

Answered from 3 sources · GitHub, dbt, Confluence · every link opens to the exact line

Open session in Claude

**Elena Barna** 10:45 AM

Exactly what I needed — tagging Angela now. That would’ve been a day of archaeology 🙏

**Claude** AGENT 10:46 AM

Saved this as a shared skill: anyone in this channel can now run `/who-owns <table>` and get the same answer — each part cited to its source, or a named person to ask when the docs run out.
