---
title: "Update Compliance Settings (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/compliance_settings/update
description: "POST /v1/organizations/compliance_settings"
---

# Update Compliance Settings (Beta)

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

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  Optional. Send `efs-2026-10-01` in this header to use this endpoint's beta features: additional parameters, accepted values and response fields.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

## Body parameters

- `state: BetaComplianceSettingsStateParam`

  Desired state. Accepts the string shorthand "enabled" or "disabled" in place of the object form; the response always returns the canonical object form.

  - `BetaComplianceSettingsStateEnabledParam object`
    - `type: "enabled"`
  - `BetaComplianceSettingsStateDisabledParam object`
    - `type: "disabled"`

## Returns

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

## Errors

Any method can also return the general [HTTP errors](../../../errors.md).

Each code below is the value of `error.details.error_code` in the response body.

- `compliance_api_in_use` (HTTP status 400)

  The Compliance API can't be disabled because the organization has a feature that requires it. The error message says which feature. For help, contact Anthropic support.

- `sandbox_egress_restricted` (HTTP status 403)

  The request came from a Claude sandbox with restricted network access, which is not allowed to make this request. Send it from outside the sandbox, or from a sandbox with unrestricted network access.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/compliance_settings \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -d '{
          "state": {
            "type": "enabled"
          }
        }'
```

### Response (200)

```json
{
  "state": {
    "type": "enabled"
  },
  "type": "compliance_settings",
  "access_transparency": {
    "type": "disabled"
  }
}
```

## Example (Claude Platform on AWS)

```bash
curl https://aws-external-anthropic.$AWS_REGION.api.aws/v1/organizations/compliance_settings \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    --aws-sigv4 "aws:amz:$AWS_REGION:aws-external-anthropic" \
    --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
    -H "anthropic-workspace-id: $ANTHROPIC_AWS_WORKSPACE_ID" \
    -d '{
          "state": {
            "type": "enabled"
          }
        }'
```
