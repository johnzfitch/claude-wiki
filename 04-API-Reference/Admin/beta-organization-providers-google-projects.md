---
title: "Projects - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/organization/providers/google/projects"
category: "04-API-Reference/Admin"
fetched_at: "2026-12-01T06:25:41Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](../Endpoints/http.md)
2.  [Beta](../Endpoints/platform-claude-com-http-beta.md)
3.  [Organization](platform-claude-com-http-beta-organization.md)
4.  [Providers](https://platform.claude.com/docs/en/api/http/beta/organization/providers)
5.  [Google](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google)

# Projects

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

#### Projects[Data Controls](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls)

##### [Get Google-Managed Project Data Controls](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls/retrieve)

GET/v1/organizations/providers/google/projects/{project_number}/data_controls

Requires `anthropic-beta: ``google-managed-data-controls-2026-09-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Get a Google Cloud project's encryption keys and storage buckets for Claude on Google Cloud's Agent Platform, with each region's status.

##### [Update Google-Managed Project Data Controls](https://platform.claude.com/docs/en/api/http/beta/organization/providers/google/projects/data_controls/update)

POST/v1/organizations/providers/google/projects/{project_number}/data_controls

Requires `anthropic-beta: ``google-managed-data-controls-2026-09-01`. Learn [how to send beta headers](../Endpoints/beta-headers.md).

Turn a control on or off, or change the key or bucket set for a region. Controls and regions that you leave out stay as they are.
