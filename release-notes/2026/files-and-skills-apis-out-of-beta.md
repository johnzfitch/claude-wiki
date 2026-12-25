---
title: "Files API, Skills API, and Enterprise user management are now out of beta"
source_url: https://claude.com/changelog/files-and-skills-apis-out-of-beta
description: "The Files API, the Skills API, and Enterprise user management are now stable APIs."
published: 2026-08-19
---

# Files API, Skills API, and Enterprise user management are now out of beta

The Files API, the Skills API, and Enterprise user management are now stable APIs.

The Files API, the Skills API, and Enterprise user management are now out of beta, so you can build on all three as stable APIs.

Requests to `/v1/files` and `/v1/skills` no longer need beta headers, though requests that still send them keep working. The Admin API's group and custom role endpoints no longer need the `ce-user-management` header.

Files also gain page-based pagination and an optional expiration, after which the file's content can't be retrieved through the API.

- **Launch stage:** Generally available
- **Product:** Claude, Claude Platform
- **Feature:** Plugins, Admin controls
- **Department:** Engineering, IT and admins
- **Account type:** Enterprise, API
- **Related links:** [Files API docs](../../api-guides/build-with-claude/files.md), [Skills API docs](../../api-guides/build-with-claude/skills-guide.md), [User management docs](../../api-guides/manage-claude/user-management.md)
