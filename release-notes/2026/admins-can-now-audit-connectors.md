---
title: "Manage connector requests through the APIs"
source_url: https://claude.com/changelog/admins-can-now-audit-connectors
description: "In beta, admins on Enterprise plans can now manage connector requests and list their organization's connectors with the Admin API."
published: 2026-12-09
---

# Manage connector requests through the APIs

In beta, admins on Enterprise plans can now manage connector requests and list their organization's connectors with the Admin API.

You can now use the Admin API to list your organization's connectors and connector requests, including who asked for each one. You can also approve or deny a request, and choose whether a denial also blocks the connector. Reads accept the `read:connectors`, `read:org_audit`, or `read:compliance_org_data` scope, and writes need `write:connector_requests`.

You can also set and remove blocks, and every change you make through the API is recorded on the compliance activity feed.

The connector endpoints are in beta on Enterprise plans. HIPAA organizations aren't included.

- **Launch stage:** Beta
- **Product:** Claude
- **Feature:** Plugins, Admin controls, Security and compliance
- **Department:** IT and admins, Security
- **Account type:** Enterprise
- **Related links:** [Blog](../../blog/2026/microsoft-purview-sensitivity-labels.md), [Docs](../../api-reference/beta/organization/connector-requests.md)
