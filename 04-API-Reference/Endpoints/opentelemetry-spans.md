---
title: "OpenTelemetry span reference - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/api/opentelemetry/spans"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-16T06:21:16Z"
tags: ["api"]
---

# OpenTelemetry span reference

Copy page



The OpenTelemetry spans and span attributes that the Claude API and the Anthropic SDK emit.

Copy page



[OpenTelemetry](../Other/manage-claude-opentelemetry.md)

Beta

- [Models](../Other/manage-claude-opentelemetry.md#feature-availability) 
  - All models
- [APIs](../Other/manage-claude-opentelemetry.md#feature-availability) 
  - Messages API
  - Managed Agents
- [Cloud platforms](../Other/manage-claude-opentelemetry.md#feature-availability) 
  - All platforms



OpenTelemetry export is in beta. It’s provided under your agreement with Anthropic, including the Beta Services section of the [Service Specific Terms](https://www.anthropic.com/legal/service-specific-terms). Span names and attributes can change during the beta.

To get spans, see [Set up OpenTelemetry with the Anthropic SDK](../Other/manage-claude-opentelemetry-sdk.md) and [Set up OpenTelemetry with the Claude API](../Other/manage-claude-opentelemetry-api.md).

## Span names and kinds

[TABLE]

- **Spans for requests** have the name of the request’s API method: `anthropic.` followed by the method’s path in the API reference, with dots instead of slashes and without `beta`. For example, `client.beta.sessions.events.send()` sends a request to [send session events](beta-sessions-events-send.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return., and its spans have the name [`anthropic.sessions.events.send`](#anthropic-sessions-events-send).
- **Tool spans** have a fixed name, a space, and the tool name, for example [`anthropic.tool_use bash`](#anthropic-tool-use-anthropic-mcp-tool-use-and-anthropic-custom-tool-use).

## Span status

- **`OK`:** The step completed.
- **`ERROR`:** The step failed.
- **Unset:** The step stopped without completing or failing, for example when the application sent a [`user.interrupt`](beta-sessions-events.md#beta_managed_agents_user_interrupt_event)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. event.

A stream’s span ends when the stream ends. If the application closes the stream before the API does, the span’s status is unset. If the API closes the stream without a failure, the API span is `OK`. The SDK span for a stream that never completes, such as [`anthropic.sessions.events.stream`](#anthropic-sessions-method), has the status unset, or `ERROR` if the stream fails.

## Attributes

Attributes use the [OpenTelemetry semantic conventions for generative AI](https://github.com/open-telemetry/semantic-conventions-genai) (`gen_ai.*`) where one exists. Anthropic attributes start with `anthropic.`. The spans follow the conventions at commit [`e57c543b`](https://github.com/open-telemetry/semantic-conventions-genai/tree/e57c543b4889619eb2a05702471937db5119165d) of September 24, 2026. The conventions are still in development.

### Common attributes

Spans can have the following attributes:

[TABLE]

### Request span attributes

Every span for a request also has the following attributes, except where a description says otherwise:

[TABLE]

API spans for requests sent through a cloud platform, such as Claude Platform on AWS, don’t have `server.address`, `server.port`, or `url.full`.

### Session attributes

In a Managed Agents session, spans have the following attributes. A session’s spans can be in more than one trace, so to assemble a view of the session, such as a transcript, [group its spans by these IDs](../Other/manage-claude-opentelemetry.md#a-managed-agents-session).

[TABLE]

### Content attributes

Attributes tagged with Content are only on spans with [Full content](../Other/manage-claude-opentelemetry.md#choose-a-content-mode), from the SDK and the API alike. When this content is too large, the SDK and the API shorten it to fit the [content limits](../Other/manage-claude-opentelemetry.md#content-limits) and set `anthropic.content.truncated` to `true`. If Anthropic’s safeguards withhold content from a response, the API’s spans don’t include that content either.

The message attributes are JSON strings in the message format of the OpenTelemetry GenAI conventions. Each Anthropic content block becomes one GenAI conventions message part, on the Messages API and in Managed Agents message events such as `agent.message`:

[TABLE]

Each Managed Agents tool use or tool result event also becomes one GenAI conventions message part:

[TABLE]

### Token usage

The spans that have the following attributes say so in their sections. The values are for the span’s own step, for example the request or the model request. To count each token once, see [how to count tokens in the guide](../Other/manage-claude-opentelemetry.md#count-tokens).

[TABLE]

For a Messages API request, the token counts can differ between the API spans and the SDK span:

- **API spans:** The token counts can include tokens that aren’t billed. For example, a [refusal before any output](../Guides/build-with-claude-refusals-and-fallback.md#how-refusals-are-billed) isn’t billed in some categories, but its span still has its tokens. The counts are kept even when the application cancels the request.
- **SDK span:** The token counts are the ones that the response reports. For a failed or canceled request, they can be lower than on the API span, or absent.

## Spans

A span can come from the SDK in the application or from the API, so each span in this reference lists its sources. Descriptions that start with **Messages API:** or **Managed Agents:** are for that product’s spans. Attribute descriptions that start with a source, such as **SDK:** or **API:**, are for that source’s spans.

### `anthropic.messages.create`

- **Source:** The SDK and the API.
- **Kind:** `CLIENT` from the SDK, `SERVER` from the API.
- **Parent of the SDK span:** The span that is current in the application when it calls the method. If no span is current, there’s no parent.
- **Parent of the API span:** The span in the request’s `traceparent` header, which is the SDK span when the request comes from the SDK. Without the header, the API span has no parent. See [how to send the `traceparent` header](../Other/manage-claude-opentelemetry-api.md#connect-api-spans-to-your-own-traces).
- **Children of the SDK span:** The API span for that request.
- **Children of the API span:**
  - [`anthropic.model_request`](#anthropic-model-request) spans.
  - A [tool span](#anthropic-tool-use-anthropic-mcp-tool-use-and-anthropic-custom-tool-use) for each use of a server tool or an MCP connector tool that the API runs in the request.
  - [MCP client spans](#mcp-client-spans), except those for tool calls.
  - An [`anthropic.compaction`](#anthropic-compaction) span for each compaction.

The SDK emits this span for each Messages request, streamed or not.

The API emits this span for each [`POST /v1/messages`](messages-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. request that it authenticates.

The API emits one span for a request, even when a [fallback model](../Guides/build-with-claude-refusals-and-fallback.md) serves it.

The span has the [request span attributes](#request-span-attributes) and the [token usage attributes](#token-usage). The SDK span also has the attributes of every [SDK span for a request](#anthropic-resources-method).

[TABLE]

A request’s spans don’t have the response’s server tool usage counts, such as `web_search_requests`. Instead, the API emits a [tool span](#anthropic-tool-use-anthropic-mcp-tool-use-and-anthropic-custom-tool-use) for each use of a server tool.

### `anthropic.messages.create` for a request in a Message Batch

The same as the API’s [`anthropic.messages.create`](#anthropic-messages-create) span, except for the following differences and additional attributes:

- **Source:** The API, when it processes a request in a [Message Batch](../Guides/build-with-claude-batch-processing.md).
- **Parent:** None.
- **Absent attributes:** `user.id`, `anthropic.request.service_tier`, and the [request span attributes](#request-span-attributes) other than `error.type`.

[TABLE]

The API can process a request more than once, so a request can have more than one span, each in its own trace. If an attempt fails and the API retries it, that attempt’s span can have the status `ERROR` even though the request succeeds later. The batch’s results have each request’s outcome. With [Full content](../Other/manage-claude-opentelemetry.md#choose-a-content-mode), only the trace for the attempt that produces the result has the reply and the content on tool spans.

A large batch can send many spans. If your destination can’t keep up, the API drops these spans before the spans for your other requests. To turn off these spans for a batch, send its create request with a [`traceparent` header](../Other/manage-claude-opentelemetry-api.md#connect-api-spans-to-your-own-traces) with the sampled flag off, for example `traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-00`. In the SDK, the flag follows your sampler.

### `anthropic.chat.completions.create`

The same as the API’s [`anthropic.messages.create`](#anthropic-messages-create) span, except for the following source, children, and attributes:

- **Source:** The API, for each authenticated request to the [OpenAI-compatible endpoint](../Other/cli-sdks-libraries-libraries-openai-sdk.md), `POST /v1/chat/completions`.
- **Children:** An [`anthropic.model_request`](#anthropic-model-request) span for each model request.

[TABLE]

The endpoint translates your request into a Messages API request, so what this page says about Messages API requests applies here too. Other attributes that come from a field of the request or the response have the Messages API value, which can differ from what you sent or received. For example, `anthropic.thinking.type` is `adaptive` when the endpoint [converts `enabled` to adaptive thinking](../Other/cli-sdks-libraries-libraries-openai-sdk.md#thinking-support).

### `anthropic.messages.count_tokens`

- **Source:** The SDK and the API, for [`POST /v1/messages/count_tokens`](platform-claude-com-messages-count-tokens.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. requests.
- **Kind and parent:** The same as for [`anthropic.messages.create`](#anthropic-messages-create).
- **Children of the SDK span:** The API span for that request.
- **Children of the API span:** None.

[TABLE]

### `anthropic.sessions.create`

The same as [`anthropic.sessions.<method>`](#anthropic-sessions-method), except for the following children and attributes:

- **Children of the SDK span:** The API span for that request.
- **Children of the API span:** The [`anthropic.session.turn`](#anthropic-session-turn) span for the first turn and any retry of it, when the request has non-empty [`initial_events`](beta-sessions-create.md#create.initial_events)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return., plus [MCP client spans](#mcp-client-spans).

[TABLE]

### `anthropic.sessions.events.send`

The same as [`anthropic.sessions.<method>`](#anthropic-sessions-method), except for the API span’s children.

- **Children of the SDK span:** The API span for that request.
- **Children of the API span:** The [`anthropic.session.turn`](#anthropic-session-turn) span for each turn that starts because of the request’s events, plus [MCP client spans](#mcp-client-spans).

### `anthropic.sessions.update`

The same as [`anthropic.sessions.<method>`](#anthropic-sessions-method), except for the API span’s children.

- **Children of the SDK span:** The API span for that request.
- **Children of the API span:** The [`anthropic.session.turn`](#anthropic-session-turn) span for each turn that resumes because the request raises or removes the [session budget](../Other/managed-agents-budgets.md#resume-a-session-at-its-budget), plus [MCP client spans](#mcp-client-spans).

### `anthropic.session.turn`

A turn is the work that the agent does on a [session thread](../Other/managed-agents-session-threads.md) for one trigger, such as a message. It starts when the thread enters the `running` state and ends when the thread leaves it. If the agent reads a new message during a turn, that turn ends and another one starts. On a thread that uses [async tools](https://platform.claude.com/docs/en/managed-agents/async-tools), the message joins the current turn instead.

- **Source:** The API, for Managed Agents sessions.
- **Kind:** `INTERNAL`.
- **Parent:** Depends on what starts the turn, as the table after this list shows.
- **Children:**
  - [`anthropic.model_request`](#anthropic-model-request) spans.
  - An [`anthropic.compaction`](#anthropic-compaction) span for each compaction that completes in the turn.
  - A tool span each time the API runs a tool in the turn, except in the [cases listed in the tool span section](#anthropic-tool-use-anthropic-mcp-tool-use-and-anthropic-custom-tool-use).
  - [MCP client spans](#mcp-client-spans), except those for tool calls.
  - An `anthropic.session.turn` span for each turn on another thread that this turn or its reply starts.
  - An [`anthropic.session.outcome_evaluation`](#anthropic-session-outcome-evaluation) span for each iteration of an outcome evaluation that this turn starts.

| What starts the turn | Parent span |
|----|----|
| A request that creates a session with [`initial_events`](beta-sessions-create.md#create.initial_events)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. | The [`anthropic.sessions.create`](#anthropic-sessions-create) span for that request |
| An event that a request sends, such as a [`user.message`](beta-sessions-events.md#beta_managed_agents_user_message_event)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. | The [`anthropic.sessions.events.send`](#anthropic-sessions-events-send) span for that request. If the turn reads several messages, the span for the first message’s request. |
| A request that raises or removes the session budget | The [`anthropic.sessions.update`](#anthropic-sessions-update) span for that request |
| A turn on another thread, which starts this turn or whose reply starts it | The `anthropic.session.turn` span for that turn |
| A retry after a [`session.thread_status_rescheduled`](beta-sessions-events.md#beta_managed_agents_session_thread_status_rescheduled_event)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. event | The parent of the retried turn’s span |
| Anything else, such as the end of a [workflow run](../Other/managed-agents-workflow-runs.md) | None, so the span starts a new trace |

The status is unset when a `user.interrupt` event ends the turn or when a new message ends it before the agent gives its final response.

A turn’s spans follow the [sampled flag](../Other/manage-claude-opentelemetry-api.md#connect-api-spans-to-your-own-traces) of the request that led to the turn. The API still emits a turn that starts when a workflow run ends, even when the session’s requests had the flag off. When a new message ends a turn that the API didn’t emit, it doesn’t emit the next turn either.

A turn’s span has [`user.id`](#user.id) only if all of the turn’s messages have the same one. After a message with a different ID, the spans under the turn don’t have it either.

[TABLE]

### `anthropic.model_request`

- **Source:** The API, for Messages API requests and Managed Agents sessions.
- **Kind:** `INTERNAL`.
- **Parent:** The span of the step that makes the model request:
  - The API request’s span, such as [`anthropic.messages.create`](#anthropic-messages-create).
  - An [`anthropic.session.turn`](#anthropic-session-turn) span.
  - An [`anthropic.compaction`](#anthropic-compaction) span.
  - A [tool span](#anthropic-tool-use-anthropic-mcp-tool-use-and-anthropic-custom-tool-use) on the Messages API, if the tool calls a model, such as the [advisor tool](../Agents-Tools/agents-and-tools-tool-use-advisor-tool.md).
- **Children:** None.

A model request is one run of a model. An API request can have several, for example one before and one after the API runs a server tool.

The span has the [token usage attributes](#token-usage). On an API request’s span, these attributes are the total for only the model requests directly under it.

[TABLE]

### `anthropic.tool_use`, `anthropic.mcp_tool_use`, and `anthropic.custom_tool_use`

- **Source:** The SDK and the API.
- **Name:** `anthropic.tool_use <tool>`, `anthropic.mcp_tool_use <tool>`, or `anthropic.custom_tool_use <tool>`, where `<tool>` is the tool’s name.
- **Kind:** `INTERNAL`.
- **Parent of the SDK span:** The span that is current in the application when the tool starts, which in the Messages tool runner is the [`anthropic.messages.tool_runner`](#anthropic-messages-tool-runner) span. If no span is current, there’s no parent.
- **Parent of the API span:**
  - **Messages API:** The [`anthropic.messages.create`](#anthropic-messages-create) span for the request in which the API runs the tool.
  - **Managed Agents without async tools:** The [`anthropic.session.turn`](#anthropic-session-turn) span for the turn in which the tool runs. For a tool use that waits for a [`user.tool_confirmation`](beta-sessions-events.md#beta_managed_agents_user_tool_confirmation_event)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. event, that is the turn that starts because of the confirmation.
  - **Managed Agents with [async tools](https://platform.claude.com/docs/en/managed-agents/async-tools):** The `anthropic.session.turn` span for the turn in which the tool runs. The script that the agent writes to call its tools has no span. If the thread is `running` when it reads a `user.tool_confirmation`, no turn span starts. The tool use and its confirmation can then be in one turn span. If the confirmation takes an idle thread to `running`, it starts a turn span, even when other calls still wait on the application.
  - For a tool use from code that another tool runs, the tool span for that tool. On the Messages API, that tool is the [code execution tool](../Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md).
- **Children of the SDK span:** The spans that the tool’s code starts.
- **Children of the API span:** The spans for steps within the tool use, such as a tool span for `web_search` when code that the code execution tool runs uses it, or the [MCP client spans](#mcp-client-spans) for an MCP tool’s call.

The span name prefix depends on the type of tool:

- `anthropic.tool_use <tool>` is the span for each use of a [server tool](../Agents-Tools/agents-and-tools-tool-use-server-tools.md) on the Messages API or of a tool from the agent toolset of Managed Agents. The API runs the agent toolset tools, except in a [self-hosted sandbox](../Other/manage-claude-opentelemetry-sdk.md#trace-a-self-hosted-sandbox), where the environment worker runs them.
- `anthropic.mcp_tool_use <tool>` is the span for each use of an MCP tool, in the SDK, on the Messages API, and on Managed Agents. In the SDK, it’s a tool from an MCP helper that the [Messages tool runner](../Agents-Tools/agents-and-tools-tool-use-tool-runner.md) or the [session tool runner](../Other/managed-agents-self-hosted-sandboxes-reference.md#session-tool-runner) runs. On the Messages API, the tool comes from the [MCP connector](../Agents-Tools/agents-and-tools-mcp-connector.md). On Managed Agents, if the [connection to the MCP server fails](../Other/managed-agents-mcp-connector.md#handle-connection-and-authentication-failures), the span name doesn’t include the tool name.
- `anthropic.custom_tool_use <tool>` is the span for each use of a tool that the application defines and a tool runner runs. Only the SDK emits this span.

The API doesn’t emit a tool span in the following cases:

- The model asks to use a tool that the application runs, such as a [custom tool](../Other/managed-agents-tools.md). If a tool runner in the SDK runs the tool, the tool runner emits its span.
- **Managed Agents:** The agent uses a tool that runs in a self-hosted sandbox. The worker in the SDK, which runs the tool, emits its span. See [how to trace a self-hosted sandbox](../Other/manage-claude-opentelemetry-sdk.md#trace-a-self-hosted-sandbox).
- **Managed Agents:** The agent uses a [multiagent](../Other/managed-agents-multiagent-orchestration.md) tool or the [advisor tool](../Other/managed-agents-multiagent-orchestration.md#give-the-session-an-advisor).
- **Managed Agents:** The agent asks to use a tool, but the server denies the use under the [`auto` permission policy](../Other/managed-agents-permission-policies.md#let-the-server-evaluate-each-call-with-auto), or the application denies it in a [`user.tool_confirmation`](beta-sessions-events.md#beta_managed_agents_user_tool_confirmation_event)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. event.

[TABLE]

### MCP client spans

- **Source:** The API, for each request or notification that it sends to an MCP server through the [Messages API’s MCP connector](../Agents-Tools/agents-and-tools-mcp-connector.md) or the [Managed Agents MCP connector](../Other/managed-agents-mcp-connector.md).
- **Name:** The MCP method, for example `initialize` or `tools/list`. For a tool call, `tools/call <tool>`, where `<tool>` is the tool’s name.
- **Kind:** `CLIENT`.
- **Parent:** For a `tools/call` request and any message about it, such as its cancellation, the [`anthropic.mcp_tool_use`](#anthropic-tool-use-anthropic-mcp-tool-use-and-anthropic-custom-tool-use) span for that tool use. For other messages:
  - **Messages API:** The [`anthropic.messages.create`](#anthropic-messages-create) span for the request.
  - **Managed Agents, during a turn:** The [`anthropic.session.turn`](#anthropic-session-turn) span.
  - **Managed Agents, while a turn is starting:** The parent of that turn’s span, if it has one.
  - **Managed Agents, before the session’s first event:** The [`anthropic.sessions.create`](#anthropic-sessions-create) span.
  - **Managed Agents, at any other time:** None.
- **Children:** None from the API. Your MCP server can [add its own spans](../Other/manage-claude-opentelemetry-api.md#trace-context-for-mcp-servers).

[TABLE]

A failed message’s `error.type` comes from the first row that applies:

[TABLE]

A `server/discover` request’s status is unset when the API then connects with `initialize` instead, even if the server returned an error.

### `anthropic.compaction`

- **Source:** The API, for Messages API requests and Managed Agents sessions.
- **Kind:** `INTERNAL`.
- **Parent:** The span of the request or turn in which the API compacts the context: [`anthropic.messages.create`](#anthropic-messages-create) or [`anthropic.session.turn`](#anthropic-session-turn).
- **Children:** An [`anthropic.model_request`](#anthropic-model-request) span for each of the compaction’s model requests.

The compaction’s model and [token usage](#token-usage) are on its `anthropic.model_request` spans.

[TABLE]

### `anthropic.session.outcome_evaluation`

- **Source:** The API, for Managed Agents sessions.
- **Kind:** `INTERNAL`.
- **Parent:** The [`anthropic.session.turn`](#anthropic-session-turn) span for the turn that started the iteration, even if that turn ends before the iteration.
- **Children:** None.

The status is unset when the result is `interrupted` and `OK` for any other result.

The span has the four `gen_ai.usage.*` [token usage attributes](#token-usage).

[TABLE]

### `anthropic.messages.tool_runner`

- **Source:** The SDK.
- **Kind:** `INTERNAL`.
- **Parent:** The span that is current in the application when the loop starts, or none if no span is current.
- **Children:** The [`anthropic.messages.create`](#anthropic-messages-create) span for each request in the loop and the [tool span](#anthropic-tool-use-anthropic-mcp-tool-use-and-anthropic-custom-tool-use) for each tool use that the runner runs.

The span ends with the loop. If the application stops the runner, the status is unset. If a tool’s code raises an error, its tool span has the status `ERROR` and the loop continues. The span doesn’t have usage attributes, so read the usage from its [`anthropic.messages.create`](#anthropic-messages-create) children.

[TABLE]

### `anthropic.messages.batches.<method>`

- **Source:** The SDK and the API, for [Message Batches API](../Guides/build-with-claude-batch-processing.md#message-batches-api) requests.
- **Kind and parent:** The same as for [`anthropic.messages.create`](#anthropic-messages-create).
- **Children of the SDK span:** The API span for that request.
- **Children of the API span:** None.

The SDK span also has the attributes of every [SDK span for a request](#anthropic-resources-method).

[TABLE]

### `anthropic.sessions.<method>`

- **Source:** The SDK and the API.
- **Kind:** `CLIENT` from the SDK, `SERVER` from the API.
- **Parent of the SDK span:** The span that is current in the application when it calls the method, or none if no span is current.
- **Parent of the API span:** The span in the request’s [`traceparent` header](../Other/manage-claude-opentelemetry-api.md#connect-api-spans-to-your-own-traces), which is the SDK span when the request comes from the SDK, or none without the header.
- **Children of the SDK span:** The API span for that request.
- **Children of the API span:** None.

The API emits an `anthropic.sessions.<method>` span for each authenticated request to an endpoint of the [Sessions API](../Other/managed-agents-sessions.md). Requests that the platform sends on a user’s behalf, such as a message sent in the Claude Console or a session that a [scheduled deployment](../Other/managed-agents-scheduled-deployments.md) starts, also have one, each in a new trace.

### Span names and endpoints

[TABLE]

The span has the [session attributes](#session-attributes). The SDK span also has the attributes of every [SDK span for a request](#anthropic-resources-method).

[TABLE]

### `anthropic.environment.work`

- **Source:** The CLI and the SDK in Python, TypeScript, and Go.
- **Kind:** `INTERNAL`.
- **Parent:** The span that is current in the application when the environment worker or the work poller gets the work item, or none if no span is current. In `ant beta:worker poll`, the span is a root span.
- **Children:** The spans for the requests that the environment worker sends while it handles the work item and the [tool span](#anthropic-tool-use-anthropic-mcp-tool-use-and-anthropic-custom-tool-use) for each tool that it runs for the work item.

The environment worker and the work poller are the [SDK helpers](../Other/managed-agents-self-hosted-sandboxes-reference.md#sdk-helpers) that claim work items in a self-hosted sandbox. They emit one `anthropic.environment.work` span for each work item, from when a poll returns the work item until its handling ends.

[TABLE]

### `anthropic.<resources>.<method>`

- **Source:** The SDK.
- **Kind:** `CLIENT`.
- **Parent:** The span that is current in the application when it calls the method, or none if no span is current.
- **Children:** None.

Each SDK method that sends a request and doesn’t have a section on this page emits an `anthropic.<resources>.<method>` span, for example `anthropic.models.list` or `anthropic.files.upload`. The request for each later page of a list has its own span.

A span covers its whole request, retries included, and has each attribute of the same-named API span when the SDK has the value. The SDK sets `http.request.method` and `http.route` when it starts the span, so a sampler can use them.

Every SDK span for a request, including [`anthropic.messages.create`](#anthropic-messages-create), [`anthropic.messages.count_tokens`](#anthropic-messages-count-tokens), and [`anthropic.messages.batches.<method>`](#anthropic-messages-batches-method), has the following attributes:

[TABLE]
