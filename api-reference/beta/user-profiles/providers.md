---
title: "Providers (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/user_profiles/providers
description: "Google"
updated: 2026-12-01
---

# Providers (Beta)

## Providers › Google › Data Controls

### Get Google-Managed Data Controls

**GET** `/v1/user_profiles/{user_profile_id}/providers/google/data_controls`

Get the profile's encryption keys and storage buckets for Claude on Google Cloud's Agent Platform, with each region's status.

[Parameters, response and examples](providers/google/data-controls/retrieve.md)

### Update Google-Managed Data Controls

**POST** `/v1/user_profiles/{user_profile_id}/providers/google/data_controls`

Turn a control on or off, or change the key or bucket set for a region. Controls and regions that you leave out stay as they are.

[Parameters, response and examples](providers/google/data-controls/update.md)
