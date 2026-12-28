---
title: "Build from the thread — interactive demo"
source_url: https://assets.claude.ai/brand/artifacts/product/tag/tag-auth-bugfix.html
description: "Demo shown on “Tag Claude in Slack”"
updated: 2026-12-28
---

# Build from the thread — interactive demo

## #eng-tickets

**Nathan Wilson** 9:02 AM

Auth is throwing 502s on token refresh since the deploy. Looks like a race condition in `services/auth`.

**Elena Barna** 9:04 AM

@Claude fix the bug in this thread and open a draft PR.

**Claude** 9:06 AM

Found it — race in `services/auth/token_cache.go`. Concurrent refreshes for the same subject both miss cache and the slower one overwrites the fresh token with a stale one → next request gets a 502. Deploy `a3f9c1e` exposed it by dropping the per-request mutex.

Draft PR: #48217 · CI green · +71 −12  
Open session in Claude
