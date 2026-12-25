---
title: "Settings"
source_url: https://platform.claude.com/docs/en/api/compliance/organizations/settings
description: "Get effective organization settings"
---

# Settings

## Get effective organization settings

**GET** `/v1/compliance/organizations/{organization_id}/settings`

Retrieve the effective settings for an organization.

Returns the settings currently in force for the given organization — the
enforced state after all policies are applied, which may differ from what
is configured in the admin console. Limits from a member's role are not
reflected. Settings an organization's
administrators cannot change (for example, ones controlled by Anthropic
policy or not available to the organization) are omitted from the list.
Settings that report a compliance arrangement with Anthropic are the
exception. The HIPAA compliance and Access Transparency settings are always
included. The API zero data retention setting is reported for Claude Console
organizations. The Claude Code zero data retention, customer-managed
encryption keys (CMEK) and US-only inference settings are reported for
Claude Enterprise organizations, as is the HIPAA configuration for Claude
Code and Cowork. Each reports whether the arrangement is in place at the
organization level; a retention setting on an individual workspace is not
reflected.

The organization must belong to the API key's organization hierarchy;
unknown organizations and organizations outside the hierarchy return 404.
The verified_domains, identity_providers, organization_creation_blocked,
connector_domain_guard_enabled and centralized_management_enabled settings
describe the whole parent organization and are returned only to API keys
that are not restricted to a single organization. The
organization_creation_blocked and connector_domain_guard_enabled settings are
true only while the parent organization has a verified domain. The
compliance_api_logging_enabled setting reports whether compliance logging is
on for this organization, and is omitted on plans without the Compliance API.

[Parameters, response and examples](settings/retrieve.md)

## Domain types

### Setting Retrieve Response

- `SettingRetrieveResponse object`

  The resolved settings in force for one organization at read time.

  Settings appear at most once each, in a fixed relative order, and values
  reflect the enforced state. Limits from a member's role are not reflected.
  A setting the organization's administrators
  cannot change — for example, one controlled by Anthropic policy or not
  available to the organization — is omitted from the list. Settings that
  report a compliance arrangement with Anthropic are the exception. The HIPAA
  compliance and Access Transparency settings are always included. The API
  zero data retention setting is reported for Claude Console organizations.
  The Claude Code zero data retention, customer-managed encryption keys (CMEK)
  and US-only inference settings are reported for Claude Enterprise
  organizations, as is the HIPAA configuration for Claude Code and Cowork.
  Each reports whether the arrangement is in place at the organization level;
  a retention setting on an individual workspace is not reflected.

  Fields: see [Get effective organization settings](settings/retrieve.md).
