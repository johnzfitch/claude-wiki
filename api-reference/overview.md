---
title: "API overview"
source_url: https://platform.claude.com/docs/en/api/overview
description: "Understand the Claude API's available endpoints, authentication headers, client SDKs, pagination, rate limits, and cloud platform access options."
updated: 2026-12-06
---

# API overview

The Claude API is a RESTful API at `https://api.anthropic.com` that lets your own code use Claude models and Claude Managed Agents. For example, your code can send messages to Claude or run agent sessions in managed cloud sandboxes.

> [!NOTE]
> **New to Claude?** For direct model access, start with [Get started with Claude](../api-guides/get-started.md) and [Using the Messages API](../api-guides/build-with-claude/working-with-messages.md). For managed agent infrastructure, see [Get started with Claude Managed Agents](../api-guides/managed-agents/quickstart.md).

## Prerequisites

To use the Claude API, you need:

* A [Claude Console account](../api-guides/home.md)
* A way to authenticate (see [Authentication](../api-guides/manage-claude/authentication.md))

For step-by-step setup instructions, see [Get started with Claude](../api-guides/get-started.md). To try the API in your browser first, use [playground in the Claude Console](https://platform.claude.com/playground) (`platform.claude.com/playground`).

## Available APIs

The Claude API includes the following APIs:

* **[Messages API](messages/create.md):** Send messages to Claude for conversational interactions (`POST /v1/messages`)
* **[Message Batches API](messages/batches/create.md):** Process large volumes of Messages requests asynchronously with a 50 percent cost reduction (`POST /v1/messages/batches`)
* **[Token Counting API](messages/count-tokens.md):** Count tokens in a message before sending to manage costs and rate limits (`POST /v1/messages/count_tokens`)
* **[Models API](models/list.md):** List available Claude models and their details (`GET /v1/models`)
* **[Files API](files/upload.md):** Upload and manage files for use across multiple API calls (`POST /v1/files`, `GET /v1/files`)
* **[Skills API](skills/create.md):** Create and manage custom agent skills (`POST /v1/skills`, `GET /v1/skills`)

The following APIs are in beta:

* **[Agents API](../api-guides/managed-agents/agent-setup.md):** Define reusable, versioned agent configurations for Claude Managed Agents (`POST /v1/agents`, `GET /v1/agents`)
* **[Sessions API](../api-guides/managed-agents/sessions.md):** Run stateful agent sessions in managed cloud sandboxes (`POST /v1/sessions`, `GET /v1/sessions/{id}/events/stream`)
* **[Environments API](../api-guides/managed-agents/environments.md):** Configure sandbox templates for agent sessions (`POST /v1/environments`, `GET /v1/environments`)

For the complete API reference with all endpoints, parameters, and response schemas, explore the API reference pages listed in the navigation. To access beta features, see [Beta headers](beta-headers.md).

## Authentication

Choose how to authenticate by where your code runs:

* **On your own computer:** [Sign in with the CLI](../api-guides/manage-claude/authentication.md#sign-in-with-the-cli) by running `ant auth login`. For a direct HTTP request, that section of the Authentication page shows how to get an access token and send it.
* **In CI or on a server with an identity provider:** Use [Workload Identity Federation](../api-guides/manage-claude/workload-identity-federation.md). For a direct HTTP request, that page’s [Construct the SDK client](../api-guides/manage-claude/workload-identity-federation.md#construct-the-sdk-client) section shows how to get an access token and send it.
* **Anywhere else:** For other methods, such as App Attest for an iOS or macOS app or a Developer API key, see [Authentication](../api-guides/manage-claude/authentication.md). To create a key, see [Get your Claude API key](../api-guides/get-api-key.md).

To manage an organization through the Admin API or the Compliance API, see [Admin API keys and tokens](../api-guides/manage-claude/admin-api-keys.md).

For direct HTTP requests that call Claude, send these headers:

| Header | Value | Required |
| --- | --- | --- |
| `Authorization` | `Bearer <token>`, where `<token>` is an access token or a Developer API key | Yes, unless `x-api-key` is set |
| `x-api-key` | A Developer API key. Legacy fallback for `Authorization`. Access tokens don’t go in this header. | No |
| `anthropic-workspace-id` | ID of the workspace the request runs in (for example, `wrkspc_01AbCdEfGhJkLmNpQrStUvWx`). See [Select a workspace](../api-guides/manage-claude/api-keys.md#select-a-workspace) on the Developer API keys page. | With a Developer API key scoped to the organization |
| `anthropic-version` | API version (for example, `2026-10-21`) | Yes |
| `content-type` | `application/json` | Yes |

If you use the [client SDK](#client-sdks), it sends the authentication, version, and content-type headers for you. With a Developer API key scoped to the organization, pass `anthropic-workspace-id` yourself.

For API versioning details, see [API versions](versioning.md).

On a [cloud platform](#claude-api-versus-cloud-platforms), use that platform’s own credentials.

## Client SDKs

Anthropic provides official SDKs that simplify API integration by handling authentication, request formatting, error handling, and more.

**Benefits:**

* Automatic header management (authentication, `anthropic-version`, `content-type`)
* Type-safe request and response handling
* Built-in retry logic and error handling
* Streaming support
* Request timeouts and connection management

For a list of client SDKs, see [SDKs, CLI, and libraries](../api-guides/cli-sdks-libraries/overview.md).

## Claude API versus cloud platforms

Claude is available through the first-party Claude API and through cloud platforms. Choose based on your infrastructure, feature availability, compliance requirements, and pricing preferences.

### Claude API

* **Direct access** to the latest models and features
* **Anthropic billing and support**
* **Best for:** New integrations, full feature access, direct relationship with Anthropic

### Cloud platform APIs

Access Claude through AWS, Google Cloud, or Microsoft Azure:

* **Integrated** with cloud provider billing and IAM
* **Feature availability varies by platform:** Anthropic-operated platforms include [Claude Platform on AWS](../api-guides/build-with-claude/claude-platform-on-aws.md), [Claude Models on Google Cloud (Anthropic managed)](../api-guides/build-with-claude/google-cloud/anthropic-managed.md), and [Microsoft Foundry](../api-guides/build-with-claude/claude-in-microsoft-foundry.md); partner-operated platforms include Claude Models on Google Cloud (Google managed) and Amazon Bedrock. See each platform’s page for feature availability and timing.
* **Best for:** Existing cloud commitments, specific compliance requirements, consolidated cloud billing

| Platform | Provider | Documentation |
| --- | --- | --- |
| Claude Models on Google Cloud (Google managed) | Google Cloud | [Claude Models on Google Cloud (Google managed)](../api-guides/build-with-claude/google-cloud/google-managed.md) |
| Amazon Bedrock | AWS | [Claude in Amazon Bedrock (`bedrock-mantle`)](../api-guides/build-with-claude/claude-in-amazon-bedrock.md) and [Claude on Amazon Bedrock (`bedrock-runtime`)](../api-guides/build-with-claude/claude-on-amazon-bedrock-legacy.md) |
| Claude Platform on AWS | AWS (Anthropic-operated) | [Claude Platform on AWS](../api-guides/build-with-claude/claude-platform-on-aws.md) |
| Claude Models on Google Cloud (Anthropic managed) | Google Cloud (Anthropic-operated) | [Claude Models on Google Cloud (Anthropic managed)](../api-guides/build-with-claude/google-cloud/anthropic-managed.md) |
| Microsoft Foundry | Microsoft Azure (Anthropic-operated) | [Claude in Microsoft Foundry](../api-guides/build-with-claude/claude-in-microsoft-foundry.md) |

> [!NOTE]
> Claude Managed Agents is available through the first-party Claude API, [Amazon Bedrock](../api-guides/managed-agents/amazon-bedrock.md), [Claude Platform on AWS](../api-guides/build-with-claude/claude-platform-on-aws.md), and [Claude Models on Google Cloud (Anthropic managed)](../api-guides/build-with-claude/google-cloud/anthropic-managed.md). For feature availability across platforms, see the [Features overview](../api-guides/build-with-claude/overview.md).

## Request and response format

### Request size limits

The first-party Claude API enforces these request size limits:

| Endpoint | Maximum request size |
| --- | --- |
| Messages, Token Counting | 128 MB |
| Message Batches API (see [Batch processing](../api-guides/build-with-claude/batch-processing.md)) | 256 MB |
| [Files API](../api-guides/build-with-claude/files.md) | 500 MB |
| Sessions, Agents, Environments | 32 MB |

If you exceed these limits, you’ll receive a 413 `request_too_large` error.

> [!NOTE]
> Partner-operated platforms have their own request size limits: Bedrock limits requests to 20 MB, and Claude Models on Google Cloud (Google managed) limits requests to 30 MB. Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), and Microsoft Foundry support Messages and Token Counting requests of up to 32 MB. Consult your platform’s documentation for current values.

### Response headers

The Claude API includes the following headers in its responses:

| Header | Description |
| --- | --- |
| `request-id` | A globally unique identifier for the request, such as `req_018EeWyXxfu5pfWkrYcMdjWG`. Include it when you contact support about a specific request. See [Request ID](errors.md#request-id). |
| `anthropic-organization-id` | The ID of the organization that the request’s credential belongs to. |
| `anthropic-workspace-id` | The ID of the workspace that the request’s credential resolved to, such as `wrkspc_01AbCdEfGhJkLmNpQrStUvWx`. |

The `anthropic-workspace-id` header is present even when the workspace is your organization’s default workspace.

For the rate limit headers, see [Response headers](rate-limits.md#response-headers) in Rate limits. For examples that read a response header by name with each SDK, see [Identify the workspace behind an API response](../api-guides/manage-claude/workspaces.md#identify-the-workspace-behind-an-api-response) on the Workspaces page.

> [!NOTE]
> Claude Platform on AWS adds an AWS request ID (`x-amzn-requestid`) alongside the standard `request-id` header. See [Request IDs](../api-guides/build-with-claude/claude-platform-on-aws.md#request-ids) for the dual-ID handling pattern.

## Pagination

List endpoints return results in pages. Each response holds one page of results in a `data` array. Many list endpoints use the `page` and `next_page` cursors described in the following table.

| Name | Location | Description |
| --- | --- | --- |
| `limit` | Query parameter | Maximum number of items to return per page. |
| `page` | Query parameter | Opaque cursor from a previous response. Pass a `next_page` or `prev_page` value here to fetch the adjacent page. |
| `order` | Query parameter | Sort direction for the results (`asc` or `desc`), on list endpoints that support sorting. A `page` cursor is only valid with the `order` it was created with. |
| `next_page` | Response field | Cursor for the next page or `null` if there are no more results. |
| `prev_page` | Response field | Cursor for the previous page or `null` on the first page. Only `GET /v1/sessions` returns this field. |

For an example that pages forward and back through `GET /v1/sessions`, see [Listing sessions](../api-guides/managed-agents/session-operations.md#listing-sessions).

The SDK provides an auto-paginating iterator that follows `next_page` for you. For example, `for session in client.beta.sessions.list()` (typescript: `for await (const session of client.beta.sessions.list())`; go: `client.Beta.Sessions.ListAutoPaging()`; java: `client.beta().sessions().list().autoPager()`; csharp: `(await client.Beta.Sessions.List()).Paginate()`; php: `$client->beta->sessions->list()->pagingEachItem()`; ruby: `client.beta.sessions.list.auto_paging_each`) walks through every session. SDK auto-pagination is forward-only; to go back a page, read `prev_page` from the response and pass it back as the `page` parameter yourself. See [SDKs, CLI, and libraries](../api-guides/cli-sdks-libraries/overview.md) for details.

> [!NOTE]
> Some list endpoints use a different cursor scheme. The Message Batches API (see [Batch processing](../api-guides/build-with-claude/batch-processing.md)), the [Models API](models/list.md), and several [Admin API](../api-guides/manage-claude/admin-api.md) endpoints take `after_id` and `before_id` query parameters instead of `page`. Their responses return `has_more`, `first_id`, and `last_id` instead of `next_page`. See the reference page for each endpoint for its exact pagination fields.

## Rate limits and availability

### Rate limits

The API enforces rate limits and spend limits to prevent misuse and manage capacity. Limits are organized into usage tiers; your organization is placed on a tier automatically and can move to a higher tier over time. Each tier has:

* **Spend limits:** Maximum monthly cost for API usage
* **Rate limits:** Maximum number of requests per minute (RPM) and tokens per minute (TPM)

To check or raise your limits:

* **View rate limits:** Go to [Rate limits in the Claude Console](https://platform.claude.com/spending/rate-limits).
* **View spend limits:** Go to [Spend limits in the Claude Console](https://platform.claude.com/spending/spend-limits).
* **Request higher limits:** See [Requesting higher limits](rate-limits.md#requesting-higher-limits).

For detailed information about limits, tiers, and the token bucket algorithm used for rate limiting, see [Rate limits](rate-limits.md).

### Availability

The Claude API is available in [many countries and regions](supported-regions.md) worldwide. Check the supported regions page to confirm availability in your location.

## Next steps

- [Messages API reference](messages/create.md): Complete API specification for direct model interactions
- [Claude Managed Agents reference](../api-guides/managed-agents/sessions.md): Agents, Sessions, and Environments endpoints
- [Client SDKs](../api-guides/cli-sdks-libraries/overview.md): Python, TypeScript, C#, Go, Java, PHP, Ruby, and Rust (in beta)
- [Rate limits](rate-limits.md): Usage tiers, requesting higher limits, and the token bucket algorithm
