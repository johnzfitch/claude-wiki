---
title: "Access audit logs | Claude Help Center"
source_url: "https://support.claude.com/en/articles/9970975-how-to-access-audit-logs"
category: "13-Enterprise-Admin"
fetched_at: "2026-12-22T06:27:59Z"
tags: ["enterprise"]
---

# Access audit logs

Updated today


Audit logs are available for Enterprise organizations only.

Organization Owners and Primary Owners can export data within **[Organization settings \> Data and Privacy](https://claude.ai/admin-settings/data-privacy-controls)** and clicking the "Export logs" button. Upon triggering this export, all audit logs for the organization within the date range you select will be aggregated. You can select 30, 90, or 180 days, or custom dates within the past 180 days. 30 days is selected by default. The Owner who requested the export will receive an email containing a download link, which is active for 24 hours. Note that there may be a delay between triggering the export and receiving the email as logs are aggregated.

If your organization runs Claude Desktop on a third-party provider (3P) and manages it from the Enterprise Admin Console, it doesn't have the Data and Privacy page. Instead, open Organization settings, go to the Telemetry & updates page under Desktop 3P, and click the "Export logs" button under Compliance. In that case, the file leaves out some administrator changes, such as new API keys and saves of the Claude Desktop configuration and permission policies. The Compliance API's Activity Feed records these changes, starting when the Primary Owner turns on the Compliance API switch.

Please note that title and content of chats and projects are not available to be exported in audit logs (only their unique identifiers will be exported). However, chat inputs/outputs will be exportable by Primary Owners via **[data exports](https://support.claude.com/en/articles/9450526-how-can-i-export-my-claude-data)**.

**Note:**

- If your organization uses customer-managed encryption keys, you can use the "Export logs" button, and the export file is encrypted with your key. Export isn't available yet for some encryption key setups. Audit log events are also available in the Compliance API. For more information, refer to **[Access the Compliance API](https://support.claude.com/en/articles/13015708-access-the-compliance-api)**.

- Audit log exports don't include the new version of projects (beta) or changes to its setting. They also don't include Claude Duet activity or changes to its setting. The Compliance API activity feed records projects on the new version under the same events as classic projects.

## Log Structure

Audit logs consist of the following columns:

[TABLE]

## Entities

The entities that can be affected by events. Entity info follows this structure:

[TABLE]

[TABLE]

## Recorded Events

[TABLE]
