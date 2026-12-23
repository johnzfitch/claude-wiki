---
title: "Set up OpenTelemetry with the Claude API - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/opentelemetry/api"
category: "04-API-Reference/Other"
fetched_at: "2026-12-23T06:25:41Z"
tags: ["api"]
---

2.  [OpenTelemetry](manage-claude-opentelemetry.md)

# Set up OpenTelemetry with the Claude API

Add a destination to send OpenTelemetry traces of your Messages API requests and Managed Agents sessions to your observability platform.

Claude API

Collector

Feature of  
- [OpenTelemetry](manage-claude-opentelemetry.md)

Models  
- All models

APIs  
- Messages API
- Managed Agents

Platforms  
- Claude API
- Claude Platform on AWS
- Google CloudAnthropic managed

ZDR  
- Eligible

HIPAA  
- Not eligible

[Availability details](#feature-availability)[Details](#feature-availability)

With OpenTelemetry, the Claude API can emit a span for each model request and each tool use that it runs. You can view these spans in your observability platform without changing your code.

To receive these spans, add a *destination*. A destination tells the API your observability platform’s OTLP endpoint and how to authenticate with it.

## What you need

- **The admin role** in a Claude Console organization, to add and change destinations. The developer role can view them.
- **An OTLP/HTTP endpoint** that accepts protobuf encoding at an HTTPS URL on port 443. An [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)’s OTLP/HTTP receiver listens on port 4318 by default. Set it to accept HTTPS on port 443, or put a load balancer or reverse proxy in front of it.
- **Credentials for the endpoint**, such as an API key.

On Claude Platform on AWS, sign in to the Console through the AWS Console, as [Signing in](../Guides/build-with-claude-claude-platform-on-aws.md#signing-in) describes. On Claude Models on Google Cloud (Anthropic managed), your [IAM role](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#iam-roles) sets what you can do. `roles/claude.admin` lets you [open the Console](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#using-the-claude-console) and add and change destinations. `roles/claude.user` lets you view them with the API.

## 1. Add a destination



When you add a telemetry destination, Anthropic will send traces of Claude Platform activity in your organization to the third-party provider’s OTLP/HTTP endpoint that you specify, in accordance with your provider terms and access controls. After delivery, the data is held by the service that you chose, outside Anthropic, under that service’s retention and access controls.

1.  In the Console, open your organization’s [OpenTelemetry settings page](https://platform.claude.com/settings/opentelemetry) and click **Add destination**.

2.  Configure the destination:

    | Field | What to enter |
    |----|----|
    | **Provider** | Your observability platform, or **Custom** if it isn’t listed. If you select a listed platform, the Console asks for its details, such as an API key, instead of the **OTLP endpoint URL**, **Request headers**, and **Traces endpoint URL**. |
    | **Name** | Optional. For example, “Acme’s observability platform.” |
    | **OTLP endpoint URL** | The base HTTPS URL of your observability platform’s OTLP/HTTP endpoint, with a hostname, not an IP address. It can have a path prefix, for example `https://gateway.example.com/otlp`. Don’t add `/v1/traces`, because the API adds it. If you set a **Traces endpoint URL**, the API uses that URL instead. |
    | **Request headers** | The headers that the API sends with each request, for example your observability platform’s API key header. Put credentials only in header values. After you save, the Console doesn’t show the values again. |
    | **Span content** | In the **Traces** section. **Metadata only** or **Full content**. See [how the content modes differ](manage-claude-opentelemetry.md#choose-a-content-mode). |
    | **Workspaces** | The workspaces whose spans the destination receives: **All**, **Selected**, or **All except**. See [Choose workspaces for a destination](#choose-workspaces-for-a-destination). |
    | **Traces endpoint URL** | Optional, under **Advanced** in the **Traces** section. The full URL of your observability platform’s traces endpoint, for example `https://gateway.example.com/custom/traces`. Set it when the platform receives traces at a URL other than the OTLP endpoint URL plus `/v1/traces`. It must have the same host as the OTLP endpoint URL. |
    | **Maximum content size in MB** | Optional, under **Advanced** in the **Traces** section when **Span content** is **Full content**. The most content that the API sends in each span. The Console fills it in based on the **Provider** you select. Change it to fit what your observability platform accepts. Leave it empty to send as much as the API allows. See [Content limits](manage-claude-opentelemetry.md#content-limits). |

3.  Click **Add destination** to save.

4.  Click **Send test** on the destination’s page, which opens after you save. A message says that the destination received the test span, or how the delivery failed (see [Delivery errors](#delivery-errors)).

5.  Check that the `anthropic.test` span arrived in your observability platform.

### Admin API and CLI

To add a destination with the [Admin API](manage-claude-admin-api.md), use admin credentials for your platform:

- **Claude API:** Sign in to the CLI as an admin, or use an [`org:admin` token](manage-claude-wif-admin-api.md#workload-ci-and-automation) for a service account with the admin role. An API key from the Claude Console, including an Admin API key, can only view and test destinations. A job that uses one to rotate the credentials in a destination’s headers is refused. The destination’s deliveries then fail once your observability platform revokes the old credentials.
- **Claude Platform on AWS:** Sign the requests with your AWS credentials and send them to `https://aws-external-anthropic.{region}.api.aws`, as in [Making requests](../Guides/build-with-claude-claude-platform-on-aws.md#making-requests). Your [IAM policy](../Endpoints/claude-platform-on-aws-iam-actions.md) determines who can manage destinations.
- **Claude Models on Google Cloud (Anthropic managed):** Use your Google Cloud credentials with the SDK, the CLI, or HTTP requests, as [Making requests on Google Cloud](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#making-requests) describes. With the CLI, don’t sign in with `ant auth login`, and clear the CLI credentials that [Credential precedence](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#credential-precedence) lists, such as `--profile` and `ANTHROPIC_API_KEY`. For HTTP requests, such as with cURL, use the base URL for organization-level routes, which ends in `/claudeOrganization/invoke`.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

Terraform

LanguagePython

Python



```python
client = anthropic.Anthropic()

destination = client.organization.telemetry_destinations.create(
    endpoint_url="https://gateway.example.com/otlp",
    headers={"authorization": "Bearer YOUR_OBSERVABILITY_API_KEY"},
    traces={"content_mode": "metadata_only"},
    workspaces={"type": "all"},
)

print(destination.id)
```

Signing in with `--profile` makes that profile the [active profile](manage-claude-wif-reference.md#active-profile). SDK clients and `ant` commands that don’t name a profile then use it, unless `ANTHROPIC_API_KEY` is set. To switch back, run `ant profile activate` with the profile that was active before. The sign-in prints that profile’s name.

In the request, enter your observability platform’s endpoint URL and headers, and set `traces.max_content_bytes` to a size in bytes that your observability platform accepts (see [Content limits](manage-claude-opentelemetry.md#content-limits)). To list, test, change, or delete destinations, or to add or remove one workspace, use the other methods of the [telemetry destinations API](../Admin/beta-organization-telemetry-destinations.md).

## 2. Choose workspaces for a destination

A destination receives the spans of the workspaces that it covers. Choose them when you add the destination. For **Workspaces**, select one of the following:

- **All:** Every workspace in the organization, including the [Default Workspace](manage-claude-workspaces.md#how-workspaces-work) and workspaces created later.
- **Selected:** Only the workspaces that you select.
- **All except:** Like **All**, but without the workspaces that you select.

For **Selected** or **All except**, select the workspaces in the search box that appears under the options. To change a destination’s workspaces later, click the destination on the [OpenTelemetry settings page](https://platform.claude.com/settings/opentelemetry) in the Console while the **Workspace** filter shows **All**, change its **Workspaces** section, and click **Save**.

If you have the developer role in the organization and the Workspace Admin role in a workspace, you can add that workspace to a **Selected** destination or remove it. Set the **Workspace** filter to that workspace, then open the **More actions** menu in the destination’s row. On Claude Platform on AWS, the Console has no Workspace Admin role. There, your [IAM policy](../Endpoints/claude-platform-on-aws-iam-actions.md) determines who can add a workspace to a destination or remove it. An Admin API request on Claude Platform on AWS can include only the workspaces of your AWS account in the Region that the request goes to.

The API sends spans to every enabled destination that covers the [workspace where the request or session runs](manage-claude-workspaces.md#api-keys-and-resource-scoping).

## 3. Check that spans arrive

1.  In the Console, select a workspace that the destination covers and send a Messages API request in [playground](spending-rate-limits.md). You can also send a Messages API request from your application or start a Managed Agents session in that workspace. To start a session, you can follow the steps in [Get started with Claude Managed Agents](managed-agents-quickstart.md).
2.  In the Console, on the [OpenTelemetry settings page](https://platform.claude.com/settings/opentelemetry), check that the **Delivery** column shows **Healthy** for the destination. This can take about a minute.
3.  In your observability platform, filter on `service.name` = `claude-platform` to find the request’s spans.

If the column shows **Failing**, hover over it to see the last error. To find the likely cause, see [Delivery errors](#delivery-errors).

## 4. Connect API spans to your own traces

By default, API spans are in their own traces. Connect them to your application’s traces so that they nest under your own spans.

The API reads each request’s trace context from the W3C [`traceparent` header](https://www.w3.org/TR/trace-context/). If the sampled flag in the header is off, the API doesn’t emit the request’s span or the spans under it.

With the Anthropic SDKWith the Anthropic SDK

With other clientsWith other clients

With the Anthropic SDK

To connect the API spans, [set up SDK tracing](manage-claude-opentelemetry-sdk.md) in your application and call the SDK from inside one of your own spans. Your span then contains the SDK span, which contains the API span. Send all of these spans to the same observability platform, so that it can show them as one trace. See the example traces of [a Messages API request](manage-claude-opentelemetry.md#a-messages-api-request) and [a Managed Agents session](manage-claude-opentelemetry.md#a-managed-agents-session).

The following example sends a user message to a session inside your own span:

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

Python



```python
from opentelemetry import trace

tracer = trace.get_tracer("my-service")

with tracer.start_as_current_span("summarize_issues"):
    client.beta.sessions.events.send(
        session.id,
        events=[
            {
                "type": "user.message",
                "content": [{"type": "text", "text": "Summarize the open issues"}],
            },
        ],
    )
```

The SDK writes the `traceparent` header with your application’s propagator, and the sampled flag in it follows your sampler. If your application uses a propagator other than W3C trace context, such as B3, also add the W3C trace context propagator.

With other clients

Copy the current span’s trace context into the request headers, for example when you create a Managed Agents session or send a user message:

cURL

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

Python



```python
import os
import httpx2
from opentelemetry.trace.propagation.tracecontext import TraceContextTextMapPropagator

headers = {
    "x-api-key": os.environ["ANTHROPIC_API_KEY"],
    "anthropic-version": "2026-10-21",
    "anthropic-beta": "managed-agents-2026-04-01",
    "content-type": "application/json",
}
# Copy the active span's trace context into the request headers.
TraceContextTextMapPropagator().inject(headers)

httpx2.post(
    f"https://api.anthropic.com/v1/sessions/{os.environ['SESSION_ID']}/events",
    headers=headers,
    json={
        "events": [
            {
                "type": "user.message",
                "content": [{"type": "text", "text": "Summarize the open issues"}],
            },
        ],
    },
)
```

## Next steps



[Set up SDK tracing](manage-claude-opentelemetry-sdk.md)

Get observability into your client.

[See example traces](manage-claude-opentelemetry.md#example-traces-and-how-to-read-them)

Follow a request from your client into the Claude API.

## Migrate from the beta

Requests that send the `anthropic-beta: telemetry-destinations-2026-08-11` header keep working, including those from the SDK and CLI versions released during the beta. Their responses keep the beta’s field names. To migrate, remove the header and use the new names:

| In the beta | Without the header |
|----|----|
| `delivery_health.last_error` | `delivery_health.traces.last_error` |
| `delivery_health.last_success_at` | `delivery_health.traces.last_success_at` |
| `delivery_health.last_error_at` | `delivery_health.traces.last_error_at` |
| `id` in the response to a delete request | `telemetry_destination_id` |

If you use the SDK or the CLI, upgrade it and move your calls out of `beta`. In the upgraded versions, the methods under `beta` remain but send no header, so they also return only the new names.

To migrate queries that read a compaction’s model or token usage from [`anthropic.compaction`](../Endpoints/opentelemetry-spans.md#anthropic-compaction) spans, use the [`anthropic.model_request`](../Endpoints/opentelemetry-spans.md#anthropic-model-request) spans under them.

## Delivery and health

The following rules apply to the spans that the API sends to your destinations.

- **At least once:** A destination can receive the same span more than once. To remove duplicates, use the trace ID and span ID.
- **Best effort:** A span can be lost before delivery. The API can’t send a lost span again.
- **Compression:** The API compresses requests with gzip and sets the header `Content-Encoding: gzip`. If your endpoint answers a compressed request with a `400`, `406`, `415`, or `422` response, the API sends the same spans again right away without compression. It then usually sends that destination’s later requests without compression for about a day.
- **Retries:** The API retries a delivery later, a limited number of times, after a timeout, a connection, TLS, or DNS failure, an invalid address, or a `408`, `429`, or `5xx` response. It doesn’t retry other failures.
- **Source addresses:** On Claude Platform on AWS, the IP addresses that deliveries come from can change. Authenticate deliveries with a request header, not an IP allowlist.
- **Timeouts:** For each request, your endpoint must complete the TLS handshake within 5 seconds and send the response headers within 5 seconds. Each delivery times out after 10 seconds in total, including any resend.
- **User agent:** Each request has the header `User-Agent: Claude-Platform`.

The **Delivery** column shows each destination’s state. The state can be up to a minute late.

| Delivery state | Meaning |
|----|----|
| **Healthy** | The last delivery succeeded. |
| **Failing** | The last delivery failed. To see the error, hover over **Failing**. |
| **No data** | The API hasn’t tried a delivery yet. |
| **Disabled** | The destination doesn’t receive spans. To see why, hover over **Disabled**. |

The API disables a destination when:

- The endpoint sends a `3xx` redirect.
- All deliveries fail for 24 hours.

While a destination is disabled, the API drops the spans for it, and they aren’t sent after you enable it again. To resume export, fix the cause, then click the destination on the [OpenTelemetry settings page](https://platform.claude.com/settings/opentelemetry) in the Console while the **Workspace** filter shows **All**. Check the fix with **Send test**, then click **Enable**. Export starts again within about a minute. Until the next delivery, the **Delivery** column can still show **Failing** with the old error.

To change a destination, open its page the same way, change its settings, and click **Save**. You can also click **Disable** or **Enable** there, or **Delete** in the **More actions** menu. Deliveries stop within about a minute after you disable or delete a destination. If you change the host of the **OTLP endpoint URL**, enter the header values again. If the destination has a **Traces endpoint URL**, give it the same new host, or clear it.

### Email notifications

Your organization’s admins can get an email when someone adds a destination or changes where or what it sends. They can also get one when a destination’s deliveries keep failing or the API disables it.

## Limits

| Limit | Value |
|----|----|
| Destinations for each organization, including disabled ones | 10 |
| Workspaces that you select for a destination | 1,000 |
| Request headers for each destination | 20 |
| Length of a header name | 128 bytes |
| Length of a header value | 4,096 bytes |
| Length of all header names and values together | 16,384 bytes |
| Length of an endpoint URL | 2,048 characters |

## Troubleshooting

| Problem | What to check |
|----|----|
| No API spans | The workspace needs an enabled destination that covers it. See [Choose workspaces for a destination](#choose-workspaces-for-a-destination). After a destination starts covering a workspace, spans from that workspace can take up to a minute to arrive. The API emits no span for a request whose `traceparent` header has the sampled flag off. |
| On the Claude API, the API refuses a request to add or change a destination | Leave `ANTHROPIC_API_KEY` unset, because the SDK and the CLI send it instead of your sign-in or token. |
| The **Delivery** column shows **Failing** | Hover over it to see the last error. To find the likely cause, see [Delivery errors](#delivery-errors). |
| The **Delivery** column shows **Disabled** | Hover over it to see why. For the reasons, see [when the API disables a destination](#delivery-and-health). |
| Spans have no prompts or responses, but the destination is set to **Full content** | Your organization might have a HIPAA or FERPA data-handling restriction with Anthropic. See [Content modes](manage-claude-opentelemetry.md#choose-a-content-mode). |

### Delivery errors

When a delivery fails, the **Delivery** column shows **Failing**. Hover over it to see the error, then find the likely cause:

| Error | Likely cause |
|----|----|
| HTTP error (status 401) or HTTP error (status 403) | A wrong authentication header |
| HTTP error (status 404) | A wrong path in the **OTLP endpoint URL** or the **Traces endpoint URL** |
| Invalid address | The endpoint’s hostname doesn’t exist or doesn’t resolve to a public IP address |
| Temporary DNS failure | The DNS lookup of the endpoint’s hostname failed, for example because its DNS server returned an error |
| TLS failure | A TLS problem, for example with the endpoint’s certificate |
| Timeout | The endpoint didn’t respond in time. See [the delivery timeouts](#delivery-and-health) |
| Connection failure | The API couldn’t connect to the endpoint |
| Redirect (status 3xx) | The endpoint redirected the request. The API doesn’t follow redirects, so use the URL it redirects to |
| HTTP error (status 408, 429, or 5xx) | The endpoint was overloaded, limited the rate of requests, or had an error |
| HTTP error (another 4xx status) | The endpoint refused the request, for example because of its size or format |

## Technical details

### Trace context for MCP servers

To put your MCP server’s spans under the API’s spans, use the W3C `traceparent` that the API sends in [`params._meta`](../../06-MCP-Tools/SEPs/seps-414-request-meta.md) of requests such as `tools/call`. In a `tools/call` request, it references the [MCP client span](../Endpoints/opentelemetry-spans.md#mcp-client-spans).

This works for servers that you connect with the [Messages API’s MCP connector](../Agents-Tools/agents-and-tools-mcp-connector.md) or the [Managed Agents MCP connector](managed-agents-mcp-connector.md). The API sends the `traceparent` when your request has a `traceparent` header or a destination receives its spans. If your header’s sampled flag is off, the API still sends the `traceparent` and keeps the flag. Your server can then tell whether to record its own spans.

## Availability

Cloud platform  
Cloud platform: Claude API

Availability requirements for API tracing are the same across all supported platforms.

Claude API

APIs  
- Messages API
- Managed Agents

Models  
- All models

Claude Platform on AWS

APIs  
- Messages API
- Managed Agents

Models  
- All models

Claude Models on Google Cloud (Anthropic managed)

APIs  
- Messages API
- Managed Agents

Models  
- All models

### Data handling

[Data handling overview](manage-claude-api-and-data-retention.md#feature-eligibility)

Endpoints  
- `/v1/messages`

Zero data retention  
EligibleRestrictions apply to [Covered Models](manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements)Spans have the same ZDR eligibility as the feature that produces them. HIPAA organizations can export metadata. SDK spans go directly from your environment to your exporter. After delivery, the data is held by the service that you chose, outside Anthropic, under that service’s retention and access controls.

HIPAA  
Not eligibleHIPAA organizations can export metadata.

Claude Managed Agents isn’t eligible for zero data retention.

[PreviousGet Anthropic SDK spans](manage-claude-opentelemetry-sdk.md)[NextAPI and data retention](manage-claude-api-and-data-retention.md)
