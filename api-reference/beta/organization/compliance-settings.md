---
title: "Compliance Settings (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/compliance_settings
description: "Get Compliance Settings, Update Compliance Settings"
---

# Compliance Settings (Beta)

## Get Compliance Settings

**GET** `/v1/organizations/compliance_settings`

Retrieve your organization's Compliance Settings.

Compliance Settings is a singleton resource: there is exactly one per
organization, addressed without an identifier. The `state` field reflects
whether the Compliance API is enabled. An organization with a parent
organization reads the state inherited from the parent's configuration.

[Parameters, response and examples](compliance-settings/retrieve.md)

## Update Compliance Settings

**POST** `/v1/organizations/compliance_settings`

Update your organization's Compliance Settings.

Setting `state` to `enabled` turns on the Compliance API and begins
capturing organization activity events. Setting it to `disabled` turns
both off. Access Transparency events are an exception: they are still
captured while the Compliance API is disabled, and the Compliance API
activity feed returns them once it is enabled again. `state` reflects
whether the Compliance API is enabled.

A request that sets `state` to its current value succeeds and leaves the
resource unchanged. Automated provisioning never disables compliance
settings.

A `disabled` request that would turn the Compliance API off can be refused
with a 400 error (`error_code` `compliance_api_in_use`) if the organization
has a feature that requires it. The error message says which feature.

[Parameters, response and examples](compliance-settings/update.md)

## Domain types

### Beta Access Transparency

- `BetaAccessTransparency object`

  Whether Access Transparency is on. Read-only.

  - `type: "disabled" or "enabled"`
    - `"disabled"`
    - `"enabled"`

### Beta Compliance Settings

- `BetaComplianceSettings object`
  - `type: "compliance_settings"`

    default: compliance_settings

  - `state: BetaComplianceSettingsState`

    Whether the Compliance API is enabled for this organization.

    - `BetaComplianceSettingsStateEnabled object`
      - `type: "enabled"`

        default: enabled

    - `BetaComplianceSettingsStateDisabled object`
      - `type: "disabled"`

        default: disabled

  - `access_transparency: optional BetaAccessTransparency`

    Read-only. Whether Access Transparency is on for the organization. Returned only when the request sends the `anthropic-beta: efs-2026-10-01` header and Access Transparency is available to the organization; otherwise omitted. If the status can't be read, getting Compliance Settings returns an error; an update still saves, but then reports `disabled` whatever the real status, so get the settings again to check it.

    - `type: "disabled" or "enabled"`
      - `"disabled"`
      - `"enabled"`

### Beta Compliance Settings State

- `BetaComplianceSettingsState = BetaComplianceSettingsStateEnabled or BetaComplianceSettingsStateDisabled`
  - `BetaComplianceSettingsStateEnabled object`
    - `type: "enabled"`

      default: enabled

  - `BetaComplianceSettingsStateDisabled object`
    - `type: "disabled"`

      default: disabled

### Beta Compliance Settings State Disabled

- `BetaComplianceSettingsStateDisabled object`
  - `type: "disabled"`

    default: disabled

### Beta Compliance Settings State Disabled Param

- `BetaComplianceSettingsStateDisabledParam object`
  - `type: "disabled"`

### Beta Compliance Settings State Enabled

- `BetaComplianceSettingsStateEnabled object`
  - `type: "enabled"`

    default: enabled

### Beta Compliance Settings State Enabled Param

- `BetaComplianceSettingsStateEnabledParam object`
  - `type: "enabled"`

### Beta Compliance Settings State Param

- `BetaComplianceSettingsStateParam = BetaComplianceSettingsStateEnabledParam or BetaComplianceSettingsStateDisabledParam`
  - `BetaComplianceSettingsStateEnabledParam object`
    - `type: "enabled"`
  - `BetaComplianceSettingsStateDisabledParam object`
    - `type: "disabled"`
