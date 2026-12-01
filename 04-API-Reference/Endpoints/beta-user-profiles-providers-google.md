---
title: "Google - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/user_profiles/providers/google"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-01T06:26:08Z"
tags: ["api"]
---

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](http.md)
2.  [Beta](platform-claude-com-http-beta.md)
3.  [User Profiles](platform-claude-com-http-beta-user-profiles.md)
4.  [Providers](https://platform.claude.com/docs/en/api/http/beta/user_profiles/providers)

# Google

Copy page



API version 2026-10-21

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

#### Google[Data Controls](https://platform.claude.com/docs/en/api/http/beta/user_profiles/providers/google/data_controls)

##### [Get Google-Managed Data Controls](https://platform.claude.com/docs/en/api/http/beta/user_profiles/providers/google/data_controls/retrieve)

GET/v1/user_profiles/{user_profile_id}/providers/google/data_controls

Requires `anthropic-beta: ``google-managed-data-controls-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Get the profile's encryption keys and storage buckets for Claude on Google Cloud's Agent Platform, with each region's status.

##### [Update Google-Managed Data Controls](https://platform.claude.com/docs/en/api/http/beta/user_profiles/providers/google/data_controls/update)

POST/v1/user_profiles/{user_profile_id}/providers/google/data_controls

Requires `anthropic-beta: ``google-managed-data-controls-2026-09-01`. Learn [how to send beta headers](beta-headers.md).

Turn a control on or off, or change the key or bucket set for a region. Controls and regions that you leave out stay as they are.
