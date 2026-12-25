---
title: "Compliance Settings"
source_url: https://platform.claude.com/docs/en/api/organization/compliance_settings
description: "Get Compliance Settings, Update Compliance Settings"
updated: 2026-12-11
---

# Compliance Settings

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

### Compliance API In Use Error Details

- `ComplianceAPIInUseErrorDetails object`
  - `error_code: "compliance_api_in_use"`

### Compliance Settings State

- `ComplianceSettingsState = ComplianceSettingsStateEnabled or ComplianceSettingsStateDisabled`
  - `ComplianceSettingsStateEnabled object`
    - `type: "enabled"`

      default: enabled

  - `ComplianceSettingsStateDisabled object`
    - `type: "disabled"`

      default: disabled

### Compliance Settings State Disabled

- `ComplianceSettingsStateDisabled object`
  - `type: "disabled"`

    default: disabled

### Compliance Settings State Disabled Param

- `ComplianceSettingsStateDisabledParam object`
  - `type: "disabled"`

### Compliance Settings State Enabled

- `ComplianceSettingsStateEnabled object`
  - `type: "enabled"`

    default: enabled

### Compliance Settings State Enabled Param

- `ComplianceSettingsStateEnabledParam object`
  - `type: "enabled"`

### Compliance Settings State Param

- `ComplianceSettingsStateParam = ComplianceSettingsStateEnabledParam or ComplianceSettingsStateDisabledParam`
  - `ComplianceSettingsStateEnabledParam object`
    - `type: "enabled"`
  - `ComplianceSettingsStateDisabledParam object`
    - `type: "disabled"`

### Organization Compliance Settings

- `OrganizationComplianceSettings object`
  - `type: "compliance_settings"`

    default: compliance_settings

  - `state: ComplianceSettingsState`

    Whether the Compliance API is enabled for this organization.

    - `ComplianceSettingsStateEnabled object`
      - `type: "enabled"`

        default: enabled

    - `ComplianceSettingsStateDisabled object`
      - `type: "disabled"`

        default: disabled

## Errors

### compliance_api_in_use

HTTP status 400

- `error_code: "compliance_api_in_use"`

  The Compliance API can't be disabled because the organization has a feature that requires it. The error message says which feature. For help, contact Anthropic support.

  - `details: ComplianceAPIInUseErrorDetails`
    - `error_code: "compliance_api_in_use"`
