---
title: "Compliance teams can now get transcripts of Cowork sessions started on web or mobile"
source_url: https://claude.com/changelog/compliance-api-cowork-cloud-sessions
description: "Claude Enterprise organizations can retrieve transcripts of Cowork sessions started on web or mobile. In beta."
published: 2026-08-03
---

# Compliance teams can now get transcripts of Cowork sessions started on web or mobile

Claude Enterprise organizations can retrieve transcripts of Cowork sessions started on web or mobile. In beta.

Cowork sessions that start on claude.ai web or mobile are now available through the Compliance API, so you can include them in your audit process. Claude Enterprise organizations can retrieve the transcripts, in beta.

`GET /v1/compliance/apps/sessions/remote` lists sessions, and `GET /v1/compliance/apps/sessions/remote/{session_id}/messages` returns one transcript. The [Compliance Access Key](https://claude.ai/admin-settings/api-access) you already have works, with the `read:compliance_user_data` scope.

- **Launch stage:** Beta
- **Product:** Claude
- **Feature:** Security and compliance
- **Surface:** Web, Mobile
- **Department:** Security, Legal
- **Account type:** Enterprise
- **Related links:** [Docs](../../api-guides/manage-claude/compliance-sessions.md#sessions-in-the-cloud-remote-sessions), [Compliance API docs](../../api-guides/manage-claude/compliance-api.md), [Release notes](../../api-guides/release-notes/overview.md#august-3-2026)
