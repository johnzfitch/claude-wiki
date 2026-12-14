---
title: "Count tokens in a Message - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/messages/count_tokens"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-14T06:30:17Z"
tags: ["api"]
---

Claude PlatformAmazon BedrockClaude Platform

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](http.md)
2.  [Beta](platform-claude-com-http-beta.md)
3.  [Messages](platform-claude-com-http-beta-messages.md)

# Count tokens in a Message

Copy page



API version 2026-10-21

Claude PlatformAmazon BedrockClaude Platform

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

POST/v1/messages/count_tokens

Count the number of tokens in a Message.

The Token Count API can be used to count the number of tokens in a Message, including tools, images, and documents, without creating it.

Learn more about token counting in our [user guide](../Guides/build-with-claude-token-counting.md)

##### Headers



"anthropic-version": optional string



The version of the Claude API you want to use.

Read more about versioning and our version history [here](versioning.md).



"anthropic-beta": optional array of [AnthropicBeta](platform-claude-com-http-beta.md#anthropic_beta)



Optional header to specify the beta version(s) you want to use.

One of the following:

string



"computer-use-2024-10-22"



"computer-use-2025-01-24"



"output-128k-2025-02-19"



"mcp-client-2025-04-04"



"mcp-client-2025-11-20"



"dev-full-thinking-2025-05-14"



"interleaved-thinking-2025-05-14"



"code-execution-2025-05-22"



"context-1m-2025-08-07"



"context-management-2025-06-27"



"model-context-window-exceeded-2025-08-26"



"fast-mode-2026-02-01"



"output-300k-2026-03-24"



"user-profiles-2026-03-24"



"user-profiles-2026-08-18"



"user-profiles-2026-09-04"



"advisor-tool-2026-03-01"



"managed-agents-2026-04-01"



"dreaming-2026-04-21"



"thinking-token-count-2026-05-13"



"server-side-fallback-2026-06-01"



"server-side-fallback-2026-07-01"



"fallback-credit-2026-06-01"



"fallback-credit-2026-07-01"



"agent-memory-2026-07-22"



"mid-conversation-tool-changes-2026-07-01"



"compact-2026-01-12"



"computer-use-2025-11-24"



"mcp-tunnels-2026-06-22"



"structured-outputs-2025-11-13"



"task-budgets-2026-03-13"



"thinking-display-updates-2026-08-18"



"mid-conversation-output-config-2026-07-01"



"thinking-binding-controls-2026-08-01"



"mid-conversation-system-clear-at-2026-08-21"



"compact-2026-09-04"



"inline-tools-2026-09-15"



"mcp-client-2026-09-15"



"ce-plugins-2026-09-01"



"spend-limit-reads-2026-09-26"



"telemetry-destinations-2026-08-11"



"webhooks-2026-10-07"



"admin-user-sign-out-2026-10-08"



"message-threads-2026-08-12"



"analytics-usage-cost-2026-08-24"



"experimental-claude-tag-2026-10-21"



"admin-ip-allowlist-2026-10-22"



"ce-claude-code-managed-settings-2026-10-06"



"ce-connectors-2026-09-16"



"ce-project-tags-2026-10-09"



"efs-2026-10-01"



"google-managed-data-controls-2026-09-01"



"platform-efs-attestation-2026-11-05"



"user-profiles-billing-2026-10-01"





"message-batches-2024-09-24"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"prompt-caching-2024-07-31"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"pdfs-2024-09-25"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"token-counting-2024-11-01"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"token-efficient-tools-2025-02-19"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"files-api-2025-04-14"⁠Deprecated



Sending this value selects the beta response shapes. Removing it moves you to the current shapes, so follow the migration steps: <https://platform.claude.com/docs/en/build-with-claude/files#migrate-from-files-api-2025-04-14>



"extended-cache-ttl-2025-04-11"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"skills-2025-10-02"⁠Deprecated



Sending this value selects the beta response shapes. Removing it moves you to the current shapes, so follow the migration steps: <https://platform.claude.com/docs/en/build-with-claude/skills-guide#migrate-from-skills-2025-10-02>



"cache-diagnosis-2026-04-07"⁠Deprecated



This value is no longer needed. Remove it from your requests.



"ce-user-management-2026-07-13"⁠Deprecated



This value is no longer needed. Remove it from your requests.

"anthropic-user-profile-id": optional string



The user profile ID to attribute this request to. Use when acting on behalf of a party other than your organization.



"anthropic-workspace-id": optional string



Optional header to select the Workspace for this request. The value is a Workspace ID (for example, `wrkspc_011CZkZaBF1tNoB5wlCeusgy`).

Only needed for credentials that can act on more than one Workspace. A credential that belongs to a specific Workspace may omit it; if sent, it must match that Workspace.

##### Body



messages: array of [BetaMessageParam](platform-claude-com-http-beta-messages.md#beta_message_param)



Input messages.

Our models are trained to operate on alternating `user` and `assistant` conversational turns. When creating a new `Message`, you specify the prior conversational turns with the `messages` parameter, and the model then generates the next `Message` in the conversation. Consecutive `user` or `assistant` turns in your request will be combined into a single turn.

Each input message must be an object with a `role` and `content`. You can specify a single `user`-role message, or you can include multiple `user` and `assistant` messages.

If the final message uses the `assistant` role, the response content will continue immediately from the content in that message. This can be used to constrain part of the model's response. This is called prefill. On models that don't support prefill, creating a message that ends with a partial `assistant` response returns a 400 error. See [Prefill not supported](errors.md#prefill-not-supported).

Example with a single `user` message:

```python
[{"role": "user", "content": "Hello, Claude"}]
```



Example with multiple conversational turns:

```python
[
  {"role": "user", "content": "Hello there."},
  {"role": "assistant", "content": "Hi, I'm Claude. How can I help you?"},
  {"role": "user", "content": "Can you explain LLMs in plain English?"},
]
```



Example with a partially-filled response from Claude, for models that support prefill:

```python
[
  {"role": "user", "content": "What's the Greek name for Sun? (A) Sol (B) Helios (C) Sun"},
  {"role": "assistant", "content": "The best answer is ("},
]
```



Each input message `content` may be either a single `string` or an array of content blocks, where each block has a specific `type`. Using a `string` for `content` is shorthand for an array of one content block of type `"text"`. The following input messages are equivalent:

```python
{"role": "user", "content": "Hello, Claude"}
```



```python
{"role": "user", "content": [{"type": "text", "text": "Hello, Claude"}]}
```



See [input examples](../Guides/build-with-claude-working-with-messages.md).

Note that if you want to include a [system prompt](../../10-Prompting-Guides/build-with-claude-prompt-engineering-claude-prompting-best-practices.md#give-claude-a-role), you can use the top-level `system` parameter.

There is a limit of 100,000 messages in a single request.

One of the following:



BetaUserMessageParam object{ content, role }





content: [BetaMessageContentParam](platform-claude-com-http-beta-messages.md#beta_message_content_param)



One of the following:

role: "user"





BetaAssistantMessageParam object{ content, role }





content: [BetaMessageContentParam](platform-claude-com-http-beta-messages.md#beta_message_content_param)



One of the following:

role: "assistant"





BetaSystemMessageParam object{ role, clear_at, content, output_config }





model: [Model](https://platform.claude.com/docs/en/api/http/messages#model)



The model that will complete your prompt.

See [models](https://docs.anthropic.com/en/docs/models-overview) for additional details and options.

One of the following:

"claude-fable-5-2"



Built for the most ambitious work in coding, enterprise workflows, and the sciences

"claude-mythos-5-2"



Built for the most demanding cybersecurity and life sciences research, available through verification programs

"claude-haiku-5-5"



Fastest model for high-volume, real-time tasks

"claude-sonnet-5-5"



Efficient model for coding and agents

"claude-fable-5-1"



Frontier intelligence for ambitious tasks across coding, scientific discovery, and enterprise workflows

"claude-opus-5-5"



Powerful intelligence for coding, knowledge work, and long-running agents

"claude-mythos-5-1"



Our most capable model for cybersecurity and biology research, available through trusted access programs

"claude-sonnet-5"



Efficient model for coding and agents

"claude-fable-5"



Next generation of intelligence for the hardest knowledge work and coding problems

"claude-mythos-5"



Most capable model for cybersecurity and biology research

"claude-opus-5"



Powerful intelligence for long-running agents and coding

"claude-opus-4-8"



Powerful intelligence for long-running agents and coding

"claude-opus-4-7"



Powerful intelligence for long-running agents and coding

"claude-opus-4-6"



Powerful intelligence for long-running agents and coding

"claude-sonnet-4-6"



Best combination of speed and intelligence

"claude-haiku-4-5"



"claude-haiku-4-5-20251001"





"claude-opus-4-5"⁠Deprecated



Powerful intelligence for long-running agents and coding

Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit <https://docs.anthropic.com/en/docs/resources/model-deprecations> for more information.



"claude-opus-4-5-20251101"⁠Deprecated



Powerful intelligence for long-running agents and coding

Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit <https://docs.anthropic.com/en/docs/resources/model-deprecations> for more information.

string





billing_policy: optional [BetaBillingPolicy](platform-claude-com-http-beta-messages.md#beta_billing_policy) { type: "billing_policy", bill_to } or null

⁠





Declares which organization is billed when this body is sent to `/v1/messages`. Accepted here so that you can count the tokens of the exact body you will send, and otherwise ignored: counting tokens bills nobody, so no user profile is required.

type: "billing_policy"





bill_to: optional [BetaBillTo](platform-claude-com-http-beta-messages.md#beta_bill_to)



Who is billed. `self`, the default, bills your organization, as if `billing_policy` were omitted. `user_profile` bills the customer behind the user profile the request names; if that customer has not linked an Anthropic organization to the profile, or has not allowed your organization to bill it, the request is rejected rather than billed to you.

One of the following:

"self"



"user_profile"





cache_control: optional [BetaCacheControlEphemeral](platform-claude-com-http-beta-messages.md#beta_cache_control_ephemeral) { type: "ephemeral", ttl } or null



Top-level cache control automatically applies a cache_control marker to the last cacheable block in the request.

type: "ephemeral"





ttl: optional "5m" or "1h"



The time-to-live for the cache control breakpoint.

This may be one the following values:

- `5m`: 5 minutes
- `1h`: 1 hour

Defaults to `5m`. See [prompt caching pricing](../Guides/build-with-claude-prompt-caching.md) for details.

One of the following:

"5m"



"1h"





compaction: optional [BetaCompactionConfig](platform-claude-com-http-beta-messages.md#beta_compaction_config) { type: "summarize", instructions } or null

⁠





Compaction configuration.

When set on `POST /v1/messages`, the request is a compaction request: the conversation in `messages` is summarized and the response holds only the resulting `compaction` block (`stop_reason` `"compaction"`), which later requests send first in `messages` in place of the messages it summarizes. `POST /v1/messages/count_tokens` accepts this parameter and ignores it: the count it returns is for the conversation in `messages` as sent. Cannot be combined with `context_management`.

type: "summarize"





instructions: optional string or null



Replaces the server's default summarization prompt for this request. An empty or whitespace-only value counts as absent.

maxLength16384



context_management: optional [BetaContextManagementConfig](platform-claude-com-http-beta-messages.md#beta_context_management_config) { edits } or null

⁠





Context management configuration.

This allows you to control how Claude manages context across multiple requests, such as whether to clear function results or not.



mcp_servers: optional array of [BetaRequestMCPServerURLDefinition](platform-claude-com-http-beta-messages.md#beta_request_mcp_server_url_definition) { type: "url", name, url, 2 more }

⁠





MCP servers to be utilized in this request

maxItems20

type: "url"



name: string



url: string



authorization_token: optional string or null





tool_configuration: optional [BetaRequestMCPServerToolConfiguration](platform-claude-com-http-beta-messages.md#beta_request_mcp_server_tool_configuration) { allowed_tools, enabled } or null



allowed_tools: optional array of string or null



enabled: optional boolean or null





output_config: optional [BetaOutputConfig](platform-claude-com-http-beta-messages.md#beta_output_config) { effort, format, task_budget }



Configuration options for the model's output, such as the output format.



speed: optional "standard" or "fast" or null



The inference speed mode for this request. `"fast"` enables high output-tokens-per-second inference.

Some models require the `fast-mode-2026-02-01` beta header when `speed` is `"fast"`. See [fast mode](../Guides/build-with-claude-fast-mode.md) for which models.

One of the following:

"standard"



"fast"





system: optional string or array of [BetaTextBlockParam](platform-claude-com-http-beta-messages.md#beta_text_block_param)



System prompt.

A system prompt is a way of providing context and instructions to Claude, such as specifying a particular goal or role. See our [guide to system prompts](../../10-Prompting-Guides/build-with-claude-prompt-engineering-claude-prompting-best-practices.md#give-claude-a-role).

One of the following:

string





array of [BetaTextBlockParam](platform-claude-com-http-beta-messages.md#beta_text_block_param) { type: "text", text, cache_control, citations }



type: "text"





text: string



minLength1



cache_control: optional [BetaCacheControlEphemeral](platform-claude-com-http-beta-messages.md#beta_cache_control_ephemeral) { type: "ephemeral", ttl } or null



Create a cache control breakpoint at this content block.

type: "ephemeral"





ttl: optional "5m" or "1h"



The time-to-live for the cache control breakpoint.

This may be one the following values:

- `5m`: 5 minutes
- `1h`: 1 hour

Defaults to `5m`. See [prompt caching pricing](../Guides/build-with-claude-prompt-caching.md) for details.

One of the following:

"5m"



"1h"





citations: optional array of [BetaTextCitationParam](platform-claude-com-http-beta-messages.md#beta_text_citation_param) or null



One of the following:



BetaCitationCharLocationParam object{ type: "char_location", cited_text, document_index, 3 more }



type: "char_location"



cited_text: string





document_index: number



minimum0



document_title: string or null



minLength1

maxLength500

end_char_index: number





start_char_index: number



minimum0



BetaCitationPageLocationParam object{ type: "page_location", cited_text, document_index, 3 more }



type: "page_location"



cited_text: string





document_index: number



minimum0



document_title: string or null



minLength1

maxLength500

end_page_number: number





start_page_number: number



minimum1



BetaCitationContentBlockLocationParam object{ type: "content_block_location", cited_text, document_index, 3 more }



type: "content_block_location"





cited_text: string



The full text of the cited block range, concatenated.

Always equals the contents of `content[start_block_index:end_block_index]` joined together. The text block is the minimal citable unit; this field is never a substring of a single block. Not counted toward output tokens, and not counted toward input tokens when sent back in subsequent turns.



document_index: number



minimum0



document_title: string or null



minLength1

maxLength500



end_block_index: number



Exclusive 0-based end index of the cited block range in the source's `content` array.

Always greater than `start_block_index`; a single-block citation has `end_block_index = start_block_index + 1`.



start_block_index: number



0-based index of the first cited block in the source's `content` array.

minimum0



BetaCitationWebSearchResultLocationParam object{ type: "web_search_result_location", cited_text, encrypted_index, 2 more }



type: "web_search_result_location"



cited_text: string



encrypted_index: string





title: string or null



minLength1

maxLength512



url: string



minLength1



BetaCitationSearchResultLocationParam object{ type: "search_result_location", cited_text, end_block_index, 4 more }



type: "search_result_location"





cited_text: string



The full text of the cited block range, concatenated.

Always equals the contents of `content[start_block_index:end_block_index]` joined together. The text block is the minimal citable unit; this field is never a substring of a single block. Not counted toward output tokens, and not counted toward input tokens when sent back in subsequent turns.



end_block_index: number



Exclusive 0-based end index of the cited block range in the source's `content` array.

Always greater than `start_block_index`; a single-block citation has `end_block_index = start_block_index + 1`.



search_result_index: number



0-based index of the cited search result among all `search_result` content blocks in the request, in the order they appear across messages and tool results.

Counted separately from `document_index`; server-side web search results are not included in this count.

minimum0

source: string





start_block_index: number



0-based index of the first cited block in the source's `content` array.

minimum0

title: string or null





thinking: optional [BetaThinkingConfigParam](platform-claude-com-http-beta-messages.md#beta_thinking_config_param)



Configuration for Claude's thinking.

With `{"type": "adaptive"}`, Claude decides when and how much to think. With `{"type": "enabled"}` (manual extended thinking), you set a `budget_tokens` of at least 1,024. Thinking tokens count toward your `max_tokens` limit.

Which `type` values are accepted, and what happens when you omit `thinking`, depend on the model. See [thinking](../Guides/build-with-claude-thinking.md#configuring-thinking) for each model's behavior.

One of the following:



tool_choice: optional [BetaToolChoice](platform-claude-com-http-beta-messages.md#beta_tool_choice)



How the model should use the provided tools. The model can use a specific tool, any available tool, decide by itself, or not use tools at all.

One of the following:



tools: optional array of [BetaTool](platform-claude-com-http-beta-messages.md#beta_tool) or [BetaToolBash20241022](platform-claude-com-http-beta-messages.md#beta_tool_bash_20241022) or [BetaToolBash20250124](platform-claude-com-http-beta-messages.md#beta_tool_bash_20250124) or 26 more



Definitions of tools that the model may use.

If you include `tools` in your API request, the model may return `tool_use` content blocks that represent the model's use of those tools. You can then run those tools using the tool input generated by the model and then optionally return results back to the model using `tool_result` content blocks.

There are two types of tools: **client tools** and **server tools**. The behavior described below applies to client tools. For [server tools](../Agents-Tools/agents-and-tools-tool-use-server-tools.md), see their individual documentation as each has its own behavior (e.g., the [web search tool](../Agents-Tools/agents-and-tools-tool-use-web-search-tool.md)).

Each tool definition includes:

- `name`: Name of the tool.
- `description`: Optional, but strongly-recommended description of the tool.
- `input_schema`: [JSON schema](https://json-schema.org/draft/2020-12) for the tool `input` shape that the model will produce in `tool_use` output content blocks.

For example, if you defined `tools` as:

```python
[
  {
    "name": "get_stock_price",
    "description": "Get the current stock price for a given ticker symbol.",
    "input_schema": {
      "type": "object",
      "properties": {
        "ticker": {
          "type": "string",
          "description": "The stock ticker symbol, e.g. AAPL for Apple Inc."
        }
      },
      "required": ["ticker"]
    }
  }
]
```



And then asked the model "What's the S&P 500 at today?", the model might produce `tool_use` content blocks in the response like this:

```python
[
  {
    "type": "tool_use",
    "id": "toolu_01D7FLrfh4GYq7yT1ULFeyMV",
    "name": "get_stock_price",
    "input": { "ticker": "^GSPC" }
  }
]
```



You might then run your `get_stock_price` tool with `{"ticker": "^GSPC"}` as an input, and return the following back to the model in a subsequent `user` message:

```python
[
  {
    "type": "tool_result",
    "tool_use_id": "toolu_01D7FLrfh4GYq7yT1ULFeyMV",
    "content": "259.75 USD"
  }
]
```



Tools can be used for workflows that include running client-side tools and functions, or more generally whenever you want the model to produce a particular JSON structure of output.

See our [guide](../Agents-Tools/agents-and-tools-tool-use-overview.md) for more details.

One of the following:



BetaTool object{ type, input_schema, name, 7 more }





BetaToolBash20241022 object{ type: "bash_20241022", name, allowed_callers, 4 more }

⁠







BetaToolBash20250124 object{ type: "bash_20250124", name, allowed_callers, 4 more }





BetaCodeExecutionTool20250522 object{ type: "code_execution_20250522", name, allowed_callers, 3 more }





BetaCodeExecutionTool20250825 object{ type: "code_execution_20250825", name, allowed_callers, 3 more }





BetaCodeExecutionTool20260120 object{ type: "code_execution_20260120", name, allowed_callers, 3 more }



A `tools` entry for the code execution tool, version `code_execution_20260120`. It adds REPL state persistence to version `code_execution_20250825`.

REPL state persistence applies with programmatic tool calling. With it, the Python interpreter state, such as variable bindings, persists across requests that reuse the container.

See the [code execution tool guide](../Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md#tool-versions) to learn what each tool version adds.



BetaCodeExecutionTool20260521 object{ type: "code_execution_20260521", name, allowed_callers, 3 more }



Code execution tool with REPL state persistence.



BetaBrowserToolset20260801 object{ type: "browser_toolset_20260801", cache_control, configs }



The browser toolset: a single `tools[]` entry (carrying no `name`) that declares the browser tool family. The model is served the family's tool with any members disabled via `configs` removed from its schema.



BetaToolComputerUse20241022 object{ type: "computer_20241022", display_height_px, display_width_px, 7 more }

⁠







BetaMemoryTool20250818 object{ type: "memory_20250818", name, allowed_callers, 4 more }





BetaToolComputerUse20250124 object{ type: "computer_20250124", display_height_px, display_width_px, 7 more }

⁠







BetaToolTextEditor20241022 object{ type: "text_editor_20241022", name, allowed_callers, 4 more }

⁠







BetaToolComputerUse20251124 object{ type: "computer_20251124", display_height_px, display_width_px, 8 more }

⁠







BetaComputerToolset20260801 object{ type: "computer_toolset_20260801", cache_control, configs }



The computer toolset: a single `tools[]` entry (carrying no `name`) that declares the computer tool family. The model is served the family's tool with any members disabled via `configs` removed from its schema. Every member is enabled by default, zoom included. The single-tool options `display_number` and `enable_zoom` are not fields of a toolset entry — it carries only `type`, `configs`, and `cache_control`; zoom is controlled via `configs.zoom.enabled`.



BetaToolTextEditor20250124 object{ type: "text_editor_20250124", name, allowed_callers, 4 more }





BetaToolTextEditor20250429 object{ type: "text_editor_20250429", name, allowed_callers, 4 more }





BetaToolTextEditor20250728 object{ type: "text_editor_20250728", name, allowed_callers, 5 more }





BetaWebSearchTool20250305 object{ type: "web_search_20250305", name, allowed_callers, 7 more }





BetaWebFetchTool20250910 object{ type: "web_fetch_20250910", name, allowed_callers, 9 more }





BetaWebSearchTool20260209 object{ type: "web_search_20260209", name, allowed_callers, 7 more }





BetaWebFetchTool20260209 object{ type: "web_fetch_20260209", name, allowed_callers, 9 more }





BetaWebFetchTool20260309 object{ type: "web_fetch_20260309", name, allowed_callers, 10 more }



Web fetch tool with use_cache parameter for bypassing cached content.



BetaWebSearchTool20260318 object{ type: "web_search_20260318", name, allowed_callers, 8 more }





BetaWebFetchTool20260318 object{ type: "web_fetch_20260318", name, allowed_callers, 11 more }





BetaAdvisorTool20260301 object{ type: "advisor_20260301", model, name, 7 more }

⁠







BetaToolSearchToolBM25_20251119 object{ type, name, allowed_callers, 3 more }





BetaToolSearchToolRegex20251119 object{ type, name, allowed_callers, 3 more }





BetaMCPToolset object{ type: "mcp_toolset", mcp_server_name, cache_control, 3 more }

⁠





Configuration for a group of tools from an MCP server.

Allows configuring enabled status and defer_loading for all tools from an MCP server, with optional per-tool overrides.



BetaWaitTool20261101 object{ type: "wait_20261101", name, cache_control, max_wait_seconds }



The tool that the model calls when it has nothing to do until a running tool call has a result.

Declare it from the first request of a conversation, so that `tools` does not change midway. A request must declare it once `messages` holds a `tool_result` whose `status` is `running`, or a later result for the same call.

The API does not wait. After a `wait` call, send your next request when a result is ready, or when any `timeout_seconds` in the `wait` call's input or your `max_wait_seconds` has passed. In that request, answer the `wait` call with a `tool_result` of its own, and send each ready result as a `tool_result` with the `tool_use_id` of the call that it belongs to.



output_format: optional [BetaJSONOutputFormat](platform-claude-com-http-beta-messages.md#beta_json_output_format) { type: "json_schema", schema } or null⁠Deprecated



A schema to specify Claude's output format in responses. `output_config.format` replaces this parameter. See [structured outputs](../Guides/build-with-claude-structured-outputs.md)

Use `output_config.format` instead. This parameter will be removed in a future release.

type: "json_schema"



schema: map\[unknown\]



The JSON schema of the format

##### Returns



BetaMessageTokensCount object{ context_management, input_tokens }





context_management: [BetaCountTokensContextManagementResponse](platform-claude-com-http-beta-messages.md#beta_count_tokens_context_management_response) { original_input_tokens } or null

⁠





Information about context management applied to the message.

original_input_tokens: number



The original token count before context management was applied

input_tokens: number



The total number of tokens across the provided list of messages, system prompt, and tools.

##### Errors

Any method can also return the general [HTTP errors](errors.md).

Each code below is the value of `error.details.error_code` in the response body.



HTTP status 400error_code: "available_tools_limit_exceeded"



The tools available after a message exceed a limit on their number or their size.



HTTP status 400error_code: "claude_code_key_creator_not_member"



The API key belongs to the Claude Code workspace, and the user who created it is no longer a member of the organization or of that workspace.



HTTP status 400error_code: "compaction_block_ambiguous"



`messages` holds more than one `compaction` block with content. Send only the block the conversation returned last.



HTTP status 400error_code: "compaction_block_misplaced"



The `compaction` block is not the first block of the conversation, or is in a `system` message.



HTTP status 400error_code: "compaction_content_mismatch"



The `compaction` block's `content` differs from the text its `signature` recorded.



HTTP status 400error_code: "compaction_nothing_to_summarize"



`messages` holds no `user` or `assistant` content to summarize or adopt.



HTTP status 400error_code: "compaction_signature_invalid"



The `compaction` block's `signature` does not verify.



HTTP status 400error_code: "compaction_tool_changes_mismatch"



The `compaction` block's `tool_changes` differs from what was returned with the block.



HTTP status 400error_code: "document_text_limit_exceeded"



The request's PDFs hold too much text, or its cited documents and web search results could be split into too many sentences. Send less text.



HTTP status 400error_code: "mcp_server_name_invalid"



The model does not accept the name of an MCP server that the request names, in `mcp_servers` or in an `mcp_tool_use` block. Rename the server everywhere the request names it, then retry.



HTTP status 400error_code: "media_processing_failed"



The content of one or more images or documents in the request is corrupt, is not the kind of file that the block takes, or cannot be rendered. Replace or remove each block in `paths`, then retry. Token counting stops at the first PDF that fails, and then lists only that block.



HTTP status 400error_code: "organization_on_hold"



Anthropic has disabled the organization for trust and safety reasons. An organization disabled for any other reason, such as billing, does not get this code. `appeal_url`, when present, is where the organization can appeal.



HTTP status 400error_code: "organization_url_fetch_disabled"



Anthropic has turned off URL image and document sources, the `web_fetch` tool and `mcp_servers` for the organization, so the request cannot use them.



HTTP status 400error_code: "request_body_encoding_invalid"



The request body is not valid for its `Content-Encoding`.



HTTP status 400error_code: "request_body_encoding_unsupported"



The request's `Content-Encoding` is not supported.



HTTP status 400error_code: "request_json_values_limit_exceeded"



The request body holds more JSON values than the limit. Each string, number, boolean, null, array and object counts, at any depth; object keys do not. Send a request with fewer values.



HTTP status 400error_code: "tool_name_conflict"



A tool made available in `messages` takes a name that an available tool of another kind, or of another MCP server, already holds.



HTTP status 400error_code: "tool_reference_unresolved"



A tool change or MCP tool listing references a tool or MCP server that is not defined at that position in the conversation.



HTTP status 413error_code: "request_body_too_large_after_decoding"



The compressed request body exceeds the request size limit once decoded.



HTTP status 429error_code: "enforced_spend_limit_reached"



The organization has crossed the monthly API usage threshold of its API tier.



HTTP status 529error_code: "compaction_unavailable"



The compaction could not be completed for a transient server reason. Retry the request.

Count tokens in a Message

cURL



```python
curl https://api.anthropic.com/v1/messages/count_tokens \
    -H 'Content-Type: application/json' \
    -H 'anthropic-version: 2026-10-21' \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -d '{
          "messages": [
            {
              "content": "Hello, world",
              "role": "user"
            }
          ],
          "model": "claude-opus-5-5",
          "system": [
            {
              "text": "Today'\''s date is 2024-06-01.",
              "type": "text"
            }
          ],
          "thinking": {
            "type": "adaptive"
          },
          "tools": [
            {
              "input_schema": {
                "type": "object",
                "properties": {
                  "location": {
                    "description": "The city and state, e.g. San Francisco, CA",
                    "type": "string"
                  },
                  "unit": {
                    "description": "Unit for the output - one of (celsius, fahrenheit)",
