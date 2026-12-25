---
title: "Test a Telemetry Destination (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/organization/telemetry_destinations/test
description: "POST /v1/organizations/telemetry_destinations/{destination_id}/test"
---

# Test a Telemetry Destination (Beta)

**POST** `/v1/organizations/telemetry_destinations/{destination_id}/test`

Send one test span, named `anthropic.test`, to the destination with its registered headers, once and without retries, and report the destination's answer. The response is 200 whether or not the destination answered with a 2xx status: its `result` has the type `success`, or the type `failure` and the reason in `error`. The destination's configuration, `state` and `delivery_health` do not change. A disabled destination can be tested too. Wait 10 seconds between tests of one destination; a request that comes sooner may be answered with status 429.

## Path parameters

- `destination_id: string`

  ID of the destination to test (starts with `tdst_`).

## Headers

- `"anthropic-version": optional string`

  The version of the Claude API you want to use.

  Read more about versioning and our version history [here](../../../versioning.md).

- `"anthropic-beta": optional array of AnthropicBeta`

  Optional header to specify the beta version(s) you want to use.

  All values: [Anthropic Beta](../../../beta.md#anthropic-beta)

## Returns

- `BetaTelemetryDestinationTestResponse object`

  The result of one test span sent to a destination.

  - `type: "telemetry_destination_test"`
  - `result: BetaTelemetryDestinationTestResult`

    How the test went: `success` when the destination answered with a 2xx status, else `failure` with the reason.

    - `BetaTelemetryDestinationTestSuccess object`

      The destination answered the test span with a 2xx status.

      - `type: "success"`
    - `BetaTelemetryDestinationTestFailure object`

      The test span was not delivered.

      - `type: "failure"`
      - `error: string`

        A message that describes why the test span was not delivered, including the HTTP status code when the destination returned one. Examples: `HTTP error (status 403)`, `timeout`, `TLS failure`. It has the same form as the destination's `delivery_health.last_error` and never contains the destination's response body, any header value, a network address, or TLS details.

## Example

```bash
curl https://api.anthropic.com/v1/organizations/telemetry_destinations/$DESTINATION_ID/test \
    -X POST \
    -H 'Content-Length: 0' \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY"
```

### Response (200)

```json
{
  "result": {
    "type": "success"
  },
  "type": "telemetry_destination_test"
}
```

## Example (Claude Platform on AWS)

```bash
curl https://aws-external-anthropic.$AWS_REGION.api.aws/v1/organizations/telemetry_destinations/$DESTINATION_ID/test \
    -X POST \
    -H 'anthropic-version: 2026-10-21' \
    --aws-sigv4 "aws:amz:$AWS_REGION:aws-external-anthropic" \
    --user "$AWS_ACCESS_KEY_ID:$AWS_SECRET_ACCESS_KEY" \
    -H "x-amz-security-token: $AWS_SESSION_TOKEN" \
    -H "anthropic-workspace-id: $ANTHROPIC_AWS_WORKSPACE_ID"
```

## Example (Google Cloud, Anthropic managed)

```bash
curl https://claude.googleapis.com/v1/projects/$ANTHROPIC_GOOGLE_CLOUD_PROJECT/locations/global/claudeOrganization/invoke/v1/organizations/telemetry_destinations/$DESTINATION_ID/test \
    -X POST \
    -H 'Content-Length: 0' \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $(gcloud auth application-default print-access-token)"
```
