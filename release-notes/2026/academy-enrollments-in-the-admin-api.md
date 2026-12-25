---
title: "Admin API now returns Claude Academy enrollments"
source_url: https://claude.com/changelog/academy-enrollments-in-the-admin-api
description: "Through the Admin API, eligible Claude Enterprise organizations can now read their current members' Claude Academy enrollments, status, and completion dates for courses that count toward the organization."
published: 2026-12-21
---

# Admin API now returns Claude Academy enrollments

Through the Admin API, eligible Claude Enterprise organizations can now read their current members' Claude Academy enrollments, status, and completion dates for courses that count toward the organization.

The Admin API now has a read-only endpoint, `GET /v1/organizations/academy/enrollments`, that lets your organization's own software read nearly the same enrollment records that people with analytics access can already see and download on Claude Academy's Org reports page. To start, your organization's primary owner creates an Admin API key with the new `read:academy` permission.

Generally available on Enterprise plans. The key doesn't expire and isn't tied to a person. That way, your systems can read these records without anyone signed in. Each record also shows when it last changed, which can tell you when someone started or withdrew from a course.

- **Launch stage:** Generally available
- **Product:** Claude
- **Feature:** Admin controls
- **Department:** IT and admins
- **Account type:** Enterprise
- **Related links:** [Admin API docs](../../api-guides/manage-claude/admin-api.md), [Docs](../../api-guides/manage-claude/academy-enrollments.md)
