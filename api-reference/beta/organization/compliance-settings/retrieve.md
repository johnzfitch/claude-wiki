---
title: "Get Compliance Settings (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/compliance_settings/retrieve
description: "GET /v1/organizations/compliance_settings"
---

# Get Compliance Settings (Beta)

**GET** `/v1/organizations/compliance_settings`

Retrieve your organization's Compliance Settings.

Compliance Settings is a singleton resource: there is exactly one per
organization, addressed without an identifier. The `state` field reflects
whether the Compliance API is enabled. An organization with a parent
organization reads the state inherited from the parent's configuration.

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  Optional. Send `efs-2026-10-01` in this header to use this endpoint's beta features: additional parameters, accepted values and response fields.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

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

## Example

```bash
curl https://api.anthropic.com/v1/organizations/compliance_settings \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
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
    -H 'anthropic-version: 2026-10-21' \
    --aws-sigv4 "aws:amz:$AWS_REGION:aws-external-anthropic" \
    --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
    -H "anthropic-workspace-id: $ANTHROPIC_AWS_WORKSPACE_ID"
```
