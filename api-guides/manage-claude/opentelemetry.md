---
title: "OpenTelemetry tracing for the Claude API"
source_url: https://platform.claude.com/docs/en/manage-claude/opentelemetry
description: "Trace your Messages API requests, tool uses, and Managed Agents sessions with OpenTelemetry spans from the Anthropic SDK and the Claude API."
updated: 2026-12-18
---

# OpenTelemetry tracing for the Claude API

*[Video: Trace agents with OpenTelemetry on the Claude Platform]*

The Claude API and the SDK can trace your Messages API requests, tool uses, and Managed Agents sessions with [OpenTelemetry](https://opentelemetry.io/) (OTel). You can view these traces in the observability platform you already have. Use them to debug failed or slow requests, track token spend and latency, and build evals from real traffic. You can also see each request inside your application’s own traces, linked to the user or feature that sent it.

OpenTelemetry is a vendor-neutral standard that most observability platforms support. A *trace* is the full record of one request through your system. A *span* is one step in a trace, such as a model request or a tool use. The API and the SDK use attributes from the [GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai), so platforms that support the conventions can recognize the spans without extra setup.

## Get started

You can set up SDK tracing, API tracing, or both. Set up both to see a request’s SDK and API spans in one trace, as in the [example traces](#example-traces-and-how-to-read-them).

Let Claude Code set up this feature for you

```text
Set up OpenTelemetry tracing with the Claude API and Anthropic SDK
```

- [Set up SDK tracing](opentelemetry/sdk.md): Install the SDK and register a tracer provider.
- [Set up API tracing](opentelemetry/api.md): Add a destination in the Claude Console or with the Admin API.
- [Span reference](../../api-reference/opentelemetry/spans.md): Look up spans and their attributes.

| What you get | SDK tracing | API tracing | Both together |
| --- | --- | --- | --- |
| [Messages API](../../api-reference/messages/create.md) requests | ✅ | ✅ | ✅ |
| [Message Batches API](../build-with-claude/batch-processing.md#message-batches-api) requests | ✅ | ✅ | ✅ |
| [Sessions API](../managed-agents/sessions.md) requests | ✅ | ✅ | ✅ |
| Token usage (see [Counting tokens](#counting-tokens)) | ✅ | ✅ | ✅ |
| Each model run within a request | — | ✅ | ✅ |
| [Managed Agents](../managed-agents/overview.md) turns | — | ✅ | ✅ |
| [Server tools](../agents-and-tools/tool-use/server-tools.md), run by the API | — | ✅ | ✅ |
| [MCP connector](../agents-and-tools/mcp-connector.md) tools, run by the API | — | ✅ | ✅ |
| Client tools, run by the [tool runner](../agents-and-tools/tool-use/tool-runner.md) | ✅ | — | ✅ |
| Tools in a [self-hosted sandbox](opentelemetry/sdk.md#tracing-a-managed-agents-self-hosted-sandbox) | ✅ | — | ✅ |
| Other requests from the SDK, such as uploading files | ✅ | — | ✅ |
| Setup | [SDK setup in code](opentelemetry/sdk.md) | [Console or Admin API](opentelemetry/api.md) | Both |
| Required permission | None | [Admin](opentelemetry/api.md#what-you-need) | [Admin](opentelemetry/api.md#what-you-need) |
| Coverage | Clients using the SDK | Any client, including the [OpenAI SDK](../cli-sdks-libraries/libraries/openai-sdk.md) | Any client, including the [OpenAI SDK](../cli-sdks-libraries/libraries/openai-sdk.md) |
| Cloud platform support | See [Availability of SDK tracing](opentelemetry/sdk.md#availability) | Claude API<br>Claude Platform on AWS<br>Claude Models on Google Cloud (Anthropic managed) | Claude API<br>Claude Platform on AWS<br>Claude Models on Google Cloud (Anthropic managed) |

For Claude Code, the Agent SDK, or Cowork, see [Claude Code monitoring](../../claude-code/monitoring-usage.md), [Agent SDK observability](../../agent-sdk/observability.md), or [Cowork activity monitoring](../../help/cowork/monitor-cowork-activity-opentelemetry.md).

## Send traces to a partner platform

Send traces to any platform that accepts the OpenTelemetry Protocol (OTLP), including these partners:

- [Amazon CloudWatch Omni](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch-OTLP-ClaudePlatformTraces.html): Build, observe, evaluate, and optimize your agents.
- [Arize AI](https://arize.com/docs/ax/integrations/platforms/claude-managed-agents/claude-managed-agents-tracing): Unified observability and evaluation platform for AI.
- [Braintrust](https://www.braintrust.dev/docs/integrations/ai-providers/anthropic#export-opentelemetry-traces-from-the-claude-api): Active observability platform for agents.
- [Databricks](https://docs.databricks.com/aws/en/ai-gateway/trace-claude-requests): Unified AI control plane for observability and evaluation.
- [Datadog](https://docs.datadoghq.com/llm_observability/instrument/otel_instrumentation/?tab=python#using-claude-managed-agents): AI-powered observability and security.
- [Dynatrace](https://docs.dynatrace.com/docs/observe/dynatrace-for-ai-observability/integrations/claude-platform): Observability built for the age of AI.
- [Elastic](https://www.elastic.co/docs/reference/opentelemetry/motlp): Observability built on open source.
- [Grafana Cloud](https://grafana.com/docs/grafana-cloud/observe-and-act/agent-observability/guides/send-claude-platform-traces/): Fully managed open observability platform.
- [Honeycomb](https://docs.honeycomb.io/send-data/use-cases/claude-platform): Observability platform for the new shape of software.
- [Langfuse](https://langfuse.com/integrations/model-providers/claude-platform): Open-source agent observability and evaluation platform.
- [LangSmith](https://docs.langchain.com/langsmith/trace-anthropic): LangSmith agent engineering platform.
- [Mixpanel](https://docs.mixpanel.com/docs/agent-intelligence/integrations/claude): Send Claude OTel traces to Mixpanel, tied to your users.
- [New Relic](https://docs.newrelic.com/docs/ai-monitoring/opentelemetry-ai-monitoring/#anthropic): Intelligent observability platform.
- [PostHog](https://posthog.com/docs/ai-observability/installation/anthropic?tab=Claude+Platform): All-in-one platform for building successful products.
- [Pydantic Logfire](https://pydantic.dev/docs/logfire/integrations/llms/claude-platform/): Production-grade AI & general observability.
- [Raindrop](https://www.raindrop.ai/docs/integrations/claude-opentelemetry/): Agent monitoring and simulations.
- [Sentry](https://sentry.io/cookbook/trace-claude-platform-with-opentelemetry/): Debug your broken code and misbehaving agents.
- [Snowflake](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-ai-gateway/observability#trace-claude-requests): Agentic control plane with built-in observability and governance.
- [Splunk](https://agent-observability-docs.splunk.com/sdk-api/third-party-integrations/claude): Observe, evaluate, and secure agents.

## Content modes

Each destination and each SDK client has a content mode, which sets whether spans include model prompts and responses. Set it when you [add a destination](opentelemetry/api.md#1-add-a-destination) or [configure the SDK](opentelemetry/sdk.md#4-configure-the-sdk).

* **Metadata only** (`metadata_only` in the SDK): The default. Spans include identifiers, timing, status, token counts, and text that you choose, such as the names and descriptions of your agents and tools and the names of your MCP servers.
* **Full content** (`content` in the SDK): Most visibility. Spans include model prompts and responses, and everything in Metadata only.

With Full content, you can also see why a run failed or was slow, read full conversations, and build evals from real traces. In the [OpenTelemetry span reference](../../api-reference/opentelemetry/spans.md), attributes that hold prompts and responses are tagged Content.

> [!NOTE]
> Your observability platform stores this content under its own access and retention settings, so check that they meet your organization’s requirements.

If your organization has a HIPAA or FERPA data-handling restriction with Anthropic, destinations export only metadata regardless of their content mode. They also leave out `user.id`, batch requests’ `custom_id`, and refusal categories. SDK spans aren’t affected.

With [zero data retention](api-and-data-retention.md), you can still use Full content. For Messages API requests, the API holds the exported content only in memory until it delivers it to the destination. [Claude Managed Agents](../managed-agents/overview.md) isn’t eligible for zero data retention, and its data retention stays the same when you use OpenTelemetry.

### Content limits

With Full content, each span holds up to 0.75 MB of content by default. That fits a 200k-token context window of English text and stays below the 1 MB request limit of many observability platforms and proxies. If you select a partner platform as the **Provider**, the Console sets a limit that the platform accepts.

When content is over the limit, the SDK or the API shortens it and sets `anthropic.content.truncated` to `true`. Request spans drop the system prompt and the earliest messages first, and tool spans drop blocks from the end of the result. Images and documents appear only as their type.

Change the limit in these cases:

* **Your observability platform accepts larger payloads:** Raise or remove the limit to keep long prompts and responses whole. A full 1M-token context window needs about 4 MB.
* **Your observability platform or a proxy in front of it rejects large requests:** Lower the limit.

In the SDK, set `traces.max_content_bytes` (typescript, java, php: `traces.maxContentBytes`; csharp: `Traces.MaxContentBytes`; go: `option.WithOpenTelemetryTracesMaxContentBytes()`). In the Console, set **Span content** to **Full content** when you [add a destination](opentelemetry/api.md#1-add-a-destination), then set **Maximum content size in MB** under **Advanced** in the **Traces** section.

## Example traces and how to read them

### A Messages API request

Under the API span for a request that [creates a message](../../api-reference/messages/create.md), the API adds a span for each model request and a tool span for each use of a server tool or an MCP connector tool that the API runs.

In this example, your application calls the [tool runner](../agents-and-tools/tool-use/tool-runner.md), the SDK helper that runs your tools and sends their results back to Claude. Each request that the tool runner sends has a client span from the SDK and a server span from the API. The spans appear in the following order:

1. Your application starts the `answer_question` span and calls the Messages tool runner inside it (shown as the [`anthropic.messages.tool_runner`](../../api-reference/opentelemetry/spans.md#anthropicmessagestool_runner) span).
2. The tool runner sends the first request (shown as the first [`anthropic.messages.create`](../../api-reference/opentelemetry/spans.md#anthropicmessagescreate) client span and the spans under it). In this request, the API runs the web search tool between two model requests.
3. In the second model request, the model asks to use the custom `get_weather` tool, so the first request ends.
4. The tool runner runs `get_weather` (shown as the `anthropic.custom_tool_use get_weather` span).
5. The tool runner sends the second request with the tool result (shown as the second `anthropic.messages.create` client span and the spans under it).
6. In the second request, the model gives the final answer.

*[Image: Example Messages tool runner trace: two requests with client and server spans, model requests, web_search, and get_weather]*

A timeline with one row per span, indented under its parent span. The root span answer_question, from your code, lasts the whole trace. Under it, anthropic.messages.tool_runner from the SDK runs for most of that time and holds three spans, one after another. The first is an anthropic.messages.create CLIENT span from the SDK, which asks to use a tool. It holds a SERVER span of the same name from the API, and that holds, in order, an anthropic.model_request, an anthropic.tool_use web_search where the API runs the tool, and a second anthropic.model_request. The second is a short anthropic.custom_tool_use get_weather span from the SDK, which runs your tool. The third is another anthropic.messages.create CLIENT span, for the final answer, holding a SERVER span with one anthropic.model_request. The third span ends just before tool_runner does.

The SDK in your application emits the [`anthropic.messages.tool_runner`](../../api-reference/opentelemetry/spans.md#anthropicmessagestool_runner) span, the [`anthropic.custom_tool_use`](../../api-reference/opentelemetry/spans.md#anthropictool_use-anthropicmcp_tool_use-and-anthropiccustom_tool_use) span, and each request’s client span. To get these spans, [set up SDK tracing](opentelemetry/sdk.md).

Each request has its token usage on several of its spans. To count each token once, see [Counting tokens](#counting-tokens).

With [Full content](#content-modes), the `anthropic.messages.create` server span has the prompt and the response. The system prompt is in `gen_ai.system_instructions`, the request’s messages in `gen_ai.input.messages`, and the response in `gen_ai.output.messages`.

For each span and its attributes, see the [OpenTelemetry span reference](../../api-reference/opentelemetry/spans.md).

### A Managed Agents session

A session has a span for each Sessions API request and a turn span for each agent turn. A turn that a request starts is a child of that request’s span. A turn contains a span for each model request and each tool that the API runs, except in the [cases listed in the tool span reference](../../api-reference/opentelemetry/spans.md#anthropictool_use-anthropicmcp_tool_use-and-anthropiccustom_tool_use). It also contains a span for each outcome evaluation.

This example follows one chat request, in which your application sends a message to a session and runs a custom tool. The trace has spans from both your application and the API, in the following order:

1. Your application receives a `POST /chat` request from a user.
2. Your application starts the SDK’s session tool runner, which lists and streams the session’s events (shown as the `anthropic.sessions.events.stream` and `anthropic.sessions.events.list` spans).
3. Your application sends the user’s message to the session by calling `sessions.events.send`.
4. A turn starts and includes model requests, a `bash` tool use, and a turn on another thread (shown as the first `anthropic.session.turn` span and the spans under it).
5. The model asks to use the [custom tool](../managed-agents/tools.md) `list_issues`, so the turn ends with the stop reason `requires_action`.
6. The session tool runner runs `list_issues` (shown as the `anthropic.custom_tool_use list_issues` span) and sends its result by calling `sessions.events.send`.
7. A second turn starts with the tool result (shown as the last `anthropic.session.turn` span).

*[Image: Example Managed Agents session trace: POST /chat, four session event requests, three turns, a bash tool use, and list_issues]*

A timeline with one row per span, indented under its parent span. POST /chat, a SERVER span from your code, lasts the whole trace. Under it are SDK CLIENT spans for four requests, each with an API SERVER span of the same name as its child, and one SDK tool span. anthropic.sessions.events.stream runs nearly the whole trace, and anthropic.sessions.events.list runs briefly at the start. Then anthropic.sessions.events.send sends a user message. Its server span starts an anthropic.session.turn that runs on after that span ends, and stops with stop reason requires_action. The turn holds, in order, an anthropic.model_request, an anthropic.tool_use bash with gen_ai.tool.name = bash, an anthropic.session.turn on another thread with its own anthropic.model_request, and a last anthropic.model_request. After the turn, the SDK span anthropic.custom_tool_use list_issues runs your tool, with a list_issues span from your code inside it. Last, a second anthropic.sessions.events.send sends the tool result. Its server span starts a second anthropic.session.turn, which also runs on after that span ends and holds one long anthropic.model_request that runs almost to the end of the trace.

The SDK in your application emits the [`anthropic.custom_tool_use`](../../api-reference/opentelemetry/spans.md#anthropictool_use-anthropicmcp_tool_use-and-anthropiccustom_tool_use) span and each request’s client span. To get these spans, [set up SDK tracing](opentelemetry/sdk.md).

A session’s spans can be in several traces, for example when you send a later request from a new root trace. With [multiagent orchestration](../managed-agents/multiagent-orchestration.md) on, a session can also have several threads. To find the spans you need, group them by an ID.

* **One thread:** Group spans by `gen_ai.conversation.id`, which holds the session thread ID. Sort them by start time to read the thread as a transcript.
* **A whole session, with all its threads:** Group spans by `anthropic.session.id`, across traces.

With [Full content](#content-modes), you can read a session’s content from its spans.

* To read a turn’s content, use its [turn span](../../api-reference/opentelemetry/spans.md#anthropicsessionturn). The system prompt is in `gen_ai.system_instructions` on a thread’s first turn span, the input in `gen_ai.input.messages` (your messages and tool results, `system.message` events, and messages from other threads), and the output in `gen_ai.output.messages` (the agent’s messages, tool uses, and tool results).
* To see the arguments and result of a tool use, read its [tool span](../../api-reference/opentelemetry/spans.md#anthropictool_use-anthropicmcp_tool_use-and-anthropiccustom_tool_use). The arguments are in `gen_ai.tool.call.arguments`, and the result is in `anthropic.tool_result.content`.

For each span and its attributes, see the [OpenTelemetry span reference](../../api-reference/opentelemetry/spans.md).

## Counting tokens

A request’s tokens can be on several of its spans. To count each token once, sum `gen_ai.usage.input_tokens` and `gen_ai.usage.output_tokens` on only the following spans:

* **API spans:** [`anthropic.model_request`](../../api-reference/opentelemetry/spans.md#anthropicmodel_request), [`anthropic.compaction`](../../api-reference/opentelemetry/spans.md#anthropiccompaction), and [`anthropic.session.outcome_evaluation`](../../api-reference/opentelemetry/spans.md#anthropicsessionoutcome_evaluation).
* **SDK spans:** [`anthropic.messages.create`](../../api-reference/opentelemetry/spans.md#anthropicmessagescreate) with the kind `CLIENT`, but only for requests that have no API spans. If the API [compacts a request’s context](../build-with-claude/compaction.md), also add the span’s `anthropic.usage.compaction.input_tokens` and `anthropic.usage.compaction.output_tokens`.

The input tokens already include the tokens read from and written to the prompt cache, so don’t add the cache attributes. For all usage attributes, see [Token usage](../../api-reference/opentelemetry/spans.md#token-usage).

Spans can arrive more than once, for example when a delivery is retried. If your observability platform doesn’t remove duplicates, count each span once by its trace ID and span ID.

Don’t rely on spans for a complete record of your API usage. Their delivery is [best effort](opentelemetry/api.md#delivery-and-health), and a caller can leave out a request’s spans by turning off the sampled flag in its [`traceparent` header](opentelemetry/api.md#4-connect-api-spans-to-your-own-traces). The [Usage and Cost Analytics API](usage-cost-analytics-api.md) also counts requests without spans, typically [within 4 hours](usage-cost-analytics-api.md#data-freshness). To track each Developer API key’s usage there, for example to spot a leaked key, group by `api_key_id`.

## Availability

OpenTelemetry is available on every model.

### API support

#### Claude API, [Claude Platform on AWS](../build-with-claude/claude-platform-on-aws.md), [Claude Models on Google Cloud (Anthropic managed)](../build-with-claude/google-cloud/anthropic-managed.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../build-with-claude/working-with-messages.md) | Available | [All models](../models/overview.md) |
| [Managed Agents](../managed-agents/overview.md) | Available | All models |

#### [Amazon Bedrock](../build-with-claude/claude-in-amazon-bedrock.md), [Amazon Bedrock (bedrock-runtime)](../build-with-claude/claude-on-amazon-bedrock-legacy.md), [Claude Models on Google Cloud (Google managed)](../build-with-claude/google-cloud/google-managed.md), [Microsoft Foundry](../build-with-claude/claude-in-microsoft-foundry.md)

| API | Status | Models |
| --- | --- | --- |
| [Messages API](../build-with-claude/working-with-messages.md) | Available | All models |
