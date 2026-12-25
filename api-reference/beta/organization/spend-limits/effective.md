---
title: "Effective (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/spend_limits/effective
description: "List Effective Spend Limits"
---

# Effective (Beta)

## List Effective Spend Limits

**GET** `/v1/organizations/spend_limits/effective`

List each member's effective spend limit and period-to-date spend.

Returns one row per (member, period) the member resolves a spend limit
for, with the `source` scope the spend limit was inherited from.
Paginates by member, so a member's periods never split across pages.
Supported for Claude Enterprise organizations only, not for Claude Console
organizations.

[Parameters, response and examples](effective/list.md)
