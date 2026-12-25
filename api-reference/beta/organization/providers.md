---
title: "Providers (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/providers
description: "Google"
updated: 2026-12-01
---

# Providers (Beta)

## Providers › Google › Projects › Data Controls

### Get Google-Managed Project Data Controls

**GET** `/v1/organizations/providers/google/projects/{project_number}/data_controls`

Get a Google Cloud project's encryption keys and storage buckets for Claude on Google Cloud's Agent Platform, with each region's status.

Your organization must have proved that it owns the project.

[Parameters, response and examples](providers/google/projects/data-controls/retrieve.md)

### Update Google-Managed Project Data Controls

**POST** `/v1/organizations/providers/google/projects/{project_number}/data_controls`

Turn a control on or off, or change the key or bucket set for a region. Controls and regions that you leave out stay as they are.

Your organization must have proved that it owns the project. Only one organization at a time can have controls turned on for a project.

**Requires a credential that identifies a user or a service account**: an OAuth access token with the `org:admin` scope, or an organization-scoped API key that belongs to a user or service account whose organization role can update these controls. The `admin`, `owner` and `primary_owner` roles can. An Admin API key gets a `403` error.

[Parameters, response and examples](providers/google/projects/data-controls/update.md)
