---
title: "Messages (Beta)"
source_url: https://platform.claude.com/docs/en/api/beta/messages
description: "Batches, Count tokens in a Message, Create a Message"
updated: 2026-12-14
---

# Messages (Beta)

## Create a Message

**POST** `/v1/messages`

Send a structured list of input messages with text and/or image content, and the model will generate the next message in the conversation.

The Messages API can be used for either single queries or stateless multi-turn conversations.

Learn more about the Messages API in our [user guide](../../api-guides/get-started.md)

[Parameters, response and examples](messages/create.md)

## Count tokens in a Message

**POST** `/v1/messages/count_tokens`

Count the number of tokens in a Message.

The Token Count API can be used to count the number of tokens in a Message, including tools, images, and documents, without creating it.

Learn more about token counting in our [user guide](../../api-guides/build-with-claude/token-counting.md)

[Parameters, response and examples](messages/count-tokens.md)

## Domain types

### Beta Advisor Message Iteration Usage

- `BetaAdvisorMessageIterationUsage object`

  Token usage for an advisor sub-inference iteration.

  - `type: "advisor_message"`

    Usage for an advisor sub-inference iteration

    default: advisor_message

  - `cache_creation: BetaCacheCreation or null`

    Breakdown of cached tokens by TTL

    - `ephemeral_1h_input_tokens: number`

      The number of input tokens used to create the 1 hour cache entry.

      default: 0, minimum: 0

    - `ephemeral_5m_input_tokens: number`

      The number of input tokens used to create the 5 minute cache entry.

      default: 0, minimum: 0

  - `cache_creation_input_tokens: number`

    The number of input tokens used to create the cache entry.

    default: 0, minimum: 0

  - `cache_read_input_tokens: number`

    The number of input tokens read from the cache.

    default: 0, minimum: 0

  - `input_tokens: number`

    The number of input tokens which were used.

    minimum: 0

  - `model: Model`

    The model that will complete your prompt.

    See [models](../../api-guides/models/overview.md) for additional details and options.

    - `"claude-opus-5-6"`

      Powerful intelligence for coding, knowledge work, and long-running agents

    - `"claude-sonnet-5-6"`

      Efficient model for coding and agents

    - `"claude-fable-5-2"`

      Built for the most ambitious work in coding, enterprise workflows, and the sciences

    - `"claude-mythos-5-2"`

      Built for the most demanding cybersecurity and life sciences research, available through verification programs

    - `"claude-haiku-5-5"`

      Fastest model for high-volume, real-time tasks

    - `"claude-sonnet-5-5"`

      Efficient model for coding and agents

    - `"claude-fable-5-1"`

      Frontier intelligence for ambitious tasks across coding, scientific discovery, and enterprise workflows

    - `"claude-opus-5-5"`

      Powerful intelligence for coding, knowledge work, and long-running agents

    - `"claude-mythos-5-1"`

      Our most capable model for cybersecurity and biology research, available through trusted access programs

    - `"claude-sonnet-5"`

      Efficient model for coding and agents

    - `"claude-fable-5"`

      Next generation of intelligence for the hardest knowledge work and coding problems

    - `"claude-mythos-5"`

      Most capable model for cybersecurity and biology research

    - `"claude-opus-5"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-8"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-7"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-6"`

      Powerful intelligence for long-running agents and coding

    - `"claude-sonnet-4-6"`

      Best combination of speed and intelligence

    - `"claude-haiku-4-5"`
    - `"claude-haiku-4-5-20251001"`
    - `"claude-opus-4-5"`

      **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-5-20251101"`

      **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

      Powerful intelligence for long-running agents and coding

    - `string`
  - `output_tokens: number`

    The number of output tokens which were used.

    minimum: 0

### Beta Advisor Redacted Result Block

- `BetaAdvisorRedactedResultBlock object`
  - `type: "advisor_redacted_result"`

    default: advisor_redacted_result

  - `encrypted_content: string`

    Opaque blob containing the advisor's output. Round-trip verbatim; do not inspect or modify.

  - `stop_reason: string or null`

    The advisor sub-inference's stop reason (same values as the top-level message `stop_reason`).

### Beta Advisor Redacted Result Block Param

- `BetaAdvisorRedactedResultBlockParam object`
  - `type: "advisor_redacted_result"`
  - `encrypted_content: string`

    Opaque blob produced by a prior response; must be round-tripped verbatim.

  - `stop_reason: optional string or null`

### Beta Advisor Result Block

- `BetaAdvisorResultBlock object`
  - `type: "advisor_result"`

    default: advisor_result

  - `stop_reason: string or null`

    The advisor sub-inference's stop reason (same values as the top-level message `stop_reason`). `max_tokens` indicates the advisor's output was truncated at the tool's `max_tokens` value or the advisor model's policy cap.

  - `text: string`

### Beta Advisor Result Block Param

- `BetaAdvisorResultBlockParam object`
  - `type: "advisor_result"`
  - `text: string`
  - `stop_reason: optional string or null`

### Beta Advisor Tool 20260301

- `BetaAdvisorTool20260301 object`
  - `type: "advisor_20260301"`
  - `model: Model`

    The model that will complete your prompt.

    See [models](../../api-guides/models/overview.md) for additional details and options.

    - `"claude-opus-5-6"`

      Powerful intelligence for coding, knowledge work, and long-running agents

    - `"claude-sonnet-5-6"`

      Efficient model for coding and agents

    - `"claude-fable-5-2"`

      Built for the most ambitious work in coding, enterprise workflows, and the sciences

    - `"claude-mythos-5-2"`

      Built for the most demanding cybersecurity and life sciences research, available through verification programs

    - `"claude-haiku-5-5"`

      Fastest model for high-volume, real-time tasks

    - `"claude-sonnet-5-5"`

      Efficient model for coding and agents

    - `"claude-fable-5-1"`

      Frontier intelligence for ambitious tasks across coding, scientific discovery, and enterprise workflows

    - `"claude-opus-5-5"`

      Powerful intelligence for coding, knowledge work, and long-running agents

    - `"claude-mythos-5-1"`

      Our most capable model for cybersecurity and biology research, available through trusted access programs

    - `"claude-sonnet-5"`

      Efficient model for coding and agents

    - `"claude-fable-5"`

      Next generation of intelligence for the hardest knowledge work and coding problems

    - `"claude-mythos-5"`

      Most capable model for cybersecurity and biology research

    - `"claude-opus-5"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-8"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-7"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-6"`

      Powerful intelligence for long-running agents and coding

    - `"claude-sonnet-4-6"`

      Best combination of speed and intelligence

    - `"claude-haiku-4-5"`
    - `"claude-haiku-4-5-20251001"`
    - `"claude-opus-4-5"`

      **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-5-20251101"`

      **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

      Powerful intelligence for long-running agents and coding

    - `string`
  - `name: "advisor"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `caching: optional BetaCacheControlEphemeral or null`

    Caching for the advisor's own prompt. When set, each advisor call writes a cache entry at the given TTL so subsequent calls in the same conversation read the stable prefix. When omitted, the advisor prompt is not cached.

  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `max_tokens: optional number or null`

    Bounds the advisor's total output (thinking + text) per call. When the advisor hits this cap, the returned advisor_result or advisor_redacted_result block carries stop_reason='max_tokens', and a truncation note is appended to the advice text the worker model sees (inside the encrypted blob in redacted mode). When set, the API also passes the advisor its remaining-token budget, so the advisor shapes its output toward the cap. When omitted, the advisor model's default output cap applies and the API doesn't pass a budget.

    minimum: 1024

  - `max_uses: optional number or null`

    Maximum number of times the tool can be used in the API request.

    minimum: 1

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Beta Advisor Tool Result Block

- `BetaAdvisorToolResultBlock object`
  - `type: "advisor_tool_result"`

    default: advisor_tool_result

  - `content: BetaAdvisorToolResultErrorObject or BetaAdvisorResultBlock or BetaAdvisorRedactedResultBlock`
    - `BetaAdvisorToolResultErrorObject object`
      - `type: "advisor_tool_result_error"`

        default: advisor_tool_result_error

      - `error_code: "max_uses_exceeded" or "prompt_too_long" or "too_many_requests" or 4 more`
        - `"max_uses_exceeded"`
        - `"prompt_too_long"`
        - `"too_many_requests"`
        - `"overloaded"`
        - `"unavailable"`
        - `"execution_time_exceeded"`
        - `"model_not_found"`
    - `BetaAdvisorResultBlock object`, described above
    - `BetaAdvisorRedactedResultBlock object`, described above
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Advisor Tool Result Block Param

- `BetaAdvisorToolResultBlockParam object`
  - `type: "advisor_tool_result"`
  - `content: BetaAdvisorToolResultErrorParam or BetaAdvisorResultBlockParam or BetaAdvisorRedactedResultBlockParam`
    - `BetaAdvisorToolResultErrorParam object`
      - `type: "advisor_tool_result_error"`
      - `error_code: "max_uses_exceeded" or "prompt_too_long" or "too_many_requests" or 4 more`
        - `"max_uses_exceeded"`
        - `"prompt_too_long"`
        - `"too_many_requests"`
        - `"overloaded"`
        - `"unavailable"`
        - `"execution_time_exceeded"`
        - `"model_not_found"`
    - `BetaAdvisorResultBlockParam object`
      - `type: "advisor_result"`
      - `text: string`
      - `stop_reason: optional string or null`
    - `BetaAdvisorRedactedResultBlockParam object`
      - `type: "advisor_redacted_result"`
      - `encrypted_content: string`

        Opaque blob produced by a prior response; must be round-tripped verbatim.

      - `stop_reason: optional string or null`
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`

### Beta Advisor Tool Result Error Object

- `BetaAdvisorToolResultErrorObject object`, described above

### Beta Advisor Tool Result Error Param

- `BetaAdvisorToolResultErrorParam object`, described above

### Beta All Thinking Turns

- `BetaAllThinkingTurns object`
  - `type: "all"`

### Beta Assistant Message Param

- `BetaAssistantMessageParam object`
  - `content: BetaMessageContentParam`
    - `string`
    - `array of BetaContentBlockParam`
      - `BetaTextBlockParam object`
        - `type: "text"`
        - `text: string`

          minLength: 1

        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

          - `type: "ephemeral"`
          - `ttl: optional "5m" or "1h"`

            The time-to-live for the cache control breakpoint.

            This may be one the following values:

            - `5m`: 5 minutes
            - `1h`: 1 hour

            Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

            - `"5m"`
            - `"1h"`
        - `citations: optional array of BetaTextCitationParam or null`
          - `BetaCitationCharLocationParam object`
            - `type: "char_location"`
            - `cited_text: string`
            - `document_index: number`

              minimum: 0

            - `document_title: string or null`

              minLength: 1, maxLength: 500

            - `end_char_index: number`
            - `start_char_index: number`

              minimum: 0

          - `BetaCitationPageLocationParam object`
            - `type: "page_location"`
            - `cited_text: string`
            - `document_index: number`

              minimum: 0

            - `document_title: string or null`

              minLength: 1, maxLength: 500

            - `end_page_number: number`
            - `start_page_number: number`

              minimum: 1

          - `BetaCitationContentBlockLocationParam object`
            - `type: "content_block_location"`
            - `cited_text: string`

              The full text of the cited block range, concatenated.

              Always equals the contents of `content[start_block_index:end_block_index]` joined together. The text block is the minimal citable unit; this field is never a substring of a single block. Not counted toward output tokens, and not counted toward input tokens when sent back in subsequent turns.

            - `document_index: number`

              minimum: 0

            - `document_title: string or null`

              minLength: 1, maxLength: 500

            - `end_block_index: number`

              Exclusive 0-based end index of the cited block range in the source's `content` array.

              Always greater than `start_block_index`; a single-block citation has `end_block_index = start_block_index + 1`.

            - `start_block_index: number`

              0-based index of the first cited block in the source's `content` array.

              minimum: 0

          - `BetaCitationWebSearchResultLocationParam object`
            - `type: "web_search_result_location"`
            - `cited_text: string`
            - `encrypted_index: string`
            - `title: string or null`

              minLength: 1, maxLength: 512

            - `url: string`

              minLength: 1

          - `BetaCitationSearchResultLocationParam object`
            - `type: "search_result_location"`
            - `cited_text: string`

              The full text of the cited block range, concatenated.

              Always equals the contents of `content[start_block_index:end_block_index]` joined together. The text block is the minimal citable unit; this field is never a substring of a single block. Not counted toward output tokens, and not counted toward input tokens when sent back in subsequent turns.

            - `end_block_index: number`

              Exclusive 0-based end index of the cited block range in the source's `content` array.

              Always greater than `start_block_index`; a single-block citation has `end_block_index = start_block_index + 1`.

            - `search_result_index: number`

              0-based index of the cited search result among all `search_result` content blocks in the request, in the order they appear across messages and tool results.

              Counted separately from `document_index`; server-side web search results are not included in this count.

              minimum: 0

            - `source: string`
            - `start_block_index: number`

              0-based index of the first cited block in the source's `content` array.

              minimum: 0

            - `title: string or null`
      - `BetaImageBlockParam object`
        - `type: "image"`
        - `source: BetaBase64ImageSource or BetaURLImageSource or BetaFileImageSource`
          - `BetaBase64ImageSource object`
            - `type: "base64"`
            - `data: string`

              format: byte

            - `media_type: "image/jpeg" or "image/png" or "image/gif" or "image/webp"`
              - `"image/jpeg"`
              - `"image/png"`
              - `"image/gif"`
              - `"image/webp"`
          - `BetaURLImageSource object`
            - `type: "url"`
            - `url: string`
          - `BetaFileImageSource object`
            - `type: "file"`
            - `file_id: string`
        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `transformations: optional BetaImageTransformationsParam or null`

          Configures the transformations the server applies to this image before the model observes it. Each key names a condition the server transforms images for; its value selects the transformation applied. Omitted keys keep their default behavior, and an empty object is equivalent to omitting the field.

          - `oversized_image: optional "downsize" or "error"`

            What the server does when this image exceeds the model's maximum image size. `"downsize"` (the default) scales the image down to fit, which changes the dimensions the model observes without telling you. `"error"` instead rejects the request with a 400 error naming the image's dimensions and the largest dimensions that fit, so you can scale the image deliberately — your image is never silently scaled down.

            - `"downsize"`
            - `"error"`
      - `BetaRequestDocumentBlock object`
        - `type: "document"`
        - `source: BetaBase64PDFSource or BetaPlainTextSource or BetaContentBlockSource or 2 more`
          - `BetaBase64PDFSource object`
            - `type: "base64"`
            - `data: string`

              format: byte

            - `media_type: "application/pdf"`
          - `BetaPlainTextSource object`
            - `type: "text"`
            - `data: string`
            - `media_type: "text/plain"`
          - `BetaContentBlockSource object`
            - `type: "content"`
            - `content: string or array of BetaContentBlockSourceContent`
              - `string`
              - `BetaContentBlockSourceContent = array of BetaContentBlockSourceContent`
                - `BetaTextBlockParam object`
                - `BetaImageBlockParam object`
          - `BetaURLPDFSource object`
            - `type: "url"`
            - `url: string`
          - `BetaFileDocumentSource object`
            - `type: "file"`
            - `file_id: string`
        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `citations: optional BetaCitationsConfigParam or null`
          - `enabled: optional boolean`
        - `context: optional string or null`

          minLength: 1

        - `title: optional string or null`

          minLength: 1, maxLength: 500

      - `BetaSearchResultBlockParam object`
        - `type: "search_result"`
        - `content: array of BetaTextBlockParam`
          - `type: "text"`
          - `text: string`

            minLength: 1

          - `cache_control: optional BetaCacheControlEphemeral or null`

            Create a cache control breakpoint at this content block.

          - `citations: optional array of BetaTextCitationParam or null`
        - `source: string`
        - `title: string`
        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `citations: optional BetaCitationsConfigParam`
      - `BetaThinkingBlockParam object`
        - `type: "thinking"`
        - `signature: string`

          The `signature` value of this thinking block, exactly as returned by the API in a previous response. Used to verify that the block was generated by Claude.

          Thinking blocks must be passed back unmodified and in their original order; a modified block results in a 400 `invalid_request_error`.

        - `thinking: string`

          The `thinking` text of this block as returned by the API.

      - `BetaRedactedThinkingBlockParam object`
        - `type: "redacted_thinking"`
        - `data: string`

          The `data` value of this redacted thinking block, exactly as returned by the API in a previous response. Opaque and encrypted; pass it back unchanged.

      - `BetaToolUseBlockParam object`
        - `type: "tool_use"`
        - `id: string`

          pattern: `^[a-zA-Z0-9_-]+$`

        - `input: map[unknown]`
        - `name: string`

          minLength: 1, maxLength: 200

        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `caller: optional BetaDirectCaller or BetaServerToolCaller or BetaServerToolCaller20260120`
          - `BetaDirectCaller object`

            Tool invocation directly from the model.

            - `type: "direct"`
          - `BetaServerToolCaller object`

            Tool invocation generated by a server-side tool.

            - `type: "code_execution_20250825"`
            - `tool_id: string`

              pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

          - `BetaServerToolCaller20260120 object`
            - `type: "code_execution_20260120"`
            - `tool_id: string`

              pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

        - `toolset_name: optional string or null`

          For a toolset member tool_use, the toolset family this member belongs to.

          minLength: 1, maxLength: 64, pattern: `^[a-zA-Z0-9_-]+$`

      - `BetaToolResultBlockParam object`
        - `type: "tool_result"`
        - `tool_use_id: string`

          pattern: `^[a-zA-Z0-9_-]+$`

        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `content: optional string or array of BetaTextBlockParam or BetaImageBlockParam or BetaSearchResultBlockParam or 3 more`
          - `string`
          - `array of BetaTextBlockParam or BetaImageBlockParam or BetaSearchResultBlockParam or 3 more`
            - `BetaTextBlockParam object`
            - `BetaImageBlockParam object`
            - `BetaSearchResultBlockParam object`
            - `BetaRequestDocumentBlock object`
            - `BetaToolReferenceBlockParam object`

              Tool reference block that can be included in tool_result content.

              - `type: "tool_reference"`
              - `tool_name: string`

                minLength: 1, maxLength: 256, pattern: `^[a-zA-Z0-9_-]{1,256}$`

              - `cache_control: optional BetaCacheControlEphemeral or null`

                Create a cache control breakpoint at this content block.

            - `BetaBrowserStateBlockParam object`

              The caller's browser state after a browser toolset member call —
              the full inventory of open tabs, which tab is active, and any side
              effects (tabs opened, download state changes) the call produced.

              At most one per `tool_result`, only on a non-error result answering a
              browser toolset member `tool_use`. The server renders the
              model-visible text from it; the model never sees the raw fields.

              - `type: "browser_state"`
              - `tabs: array of BetaBrowserStateTabEntry`

                All tabs open in the browser after this call — the full inventory, not a delta. May be empty. Whenever non-empty, exactly one entry carries `active: true`.

                maxItems: 100

                - `tab_id: string`

                  The caller-assigned identifier for this tab, unique within the inventory.

                  minLength: 1, maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

                - `title: string`

                  The title of the page the tab is showing. May be empty.

                  maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

                - `url: string`

                  The URL of the page the tab is showing. May be empty.

                  maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

                - `active: optional boolean`

                  Whether this tab is the active tab after this call. Whenever `tabs` is non-empty, exactly one entry is marked `active: true`.

              - `cache_control: optional BetaCacheControlEphemeral or null`

                Create a cache control breakpoint at this content block.

              - `state_changes: optional array of BetaBrowserStateChange or null`

                Tabs opened and download state changes during this call. "Nothing to report" is expressed by omitting the field, never by an empty list.

                minItems: 1, maxItems: 200

                - `BetaBrowserStateChangeTabOpened object`

                  A tab this call's execution opened that remains open at its end —
                  the creation delta of the `tabs` inventory, not an event log.

                  Carries only the `tab_id`; the tab's `title` and `url` live on its
                  `tabs` entry, which must include the same `tab_id`. A tab opened
                  during a failed call gets no deferred `tab_opened`; it simply appears
                  in the next result's `tabs` inventory.

                  - `type: "tab_opened"`
                  - `tab_id: string`

                    The `tab_id` of the opened tab, present in `tabs`.

                    minLength: 1, maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

                - `BetaBrowserStateChangeDownloadStarted object`

                  A file download that started during this call.

                  - `type: "download_started"`
                  - `download_id: string`

                    The caller-assigned identifier for this download, stable across the state changes reporting it.

                    minLength: 1, maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

                  - `url: string`

                    The final post-redirect URL the download was served from.

                    maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

                - `BetaBrowserStateChangeDownloadCompleted object`

                  A file download that finished during this call, reported with the
                  same `download_id` as its `download_started` — or without a prior
                  `download_started`, when the download finished during the call that
                  started it (at most one state change per `download_id` per result).

                  - `type: "download_completed"`
                  - `download_id: string`

                    The caller-assigned identifier for this download, stable across the state changes reporting it.

                    minLength: 1, maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

                  - `url: string`

                    The final post-redirect URL the download was served from.

                    maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

                  - `path: optional string or null`

                    Where the executor saved the file, on the executor's filesystem. Only included when another tool in the same environment can read the file at that path.

                    maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

                  - `size_bytes: optional number or null`

                    The completed download's size.

                    minimum: 0

                - `BetaBrowserStateChangeDownloadFailed object`

                  A file download that failed — or was cancelled — during this call.

                  - `type: "download_failed"`
                  - `download_id: string`

                    The caller-assigned identifier for this download, stable across the state changes reporting it.

                    minLength: 1, maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

                  - `url: string`

                    The final post-redirect URL the download was served from.

                    maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

                  - `error: optional string or null`

                    The failure or cancellation detail, when known.

                    maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

        - `is_error: optional boolean`
        - `status: optional "running" or "completed" or "failed"`

          The state of the tool call after this result. `running` keeps the call open, so that later `user` messages can send more results for it. `running` works only for a call to a custom tool that the request defines, and only when the model made that call directly, not from code execution. The request must then declare the `wait_20261101` tool. `completed` and `failed` end the call, and `failed` means the same as `is_error: true`. `status` and `is_error` cannot be sent together. Without `status`, the call ends as `failed` if `is_error` is true, and as `completed` otherwise.

          - `"running"`
          - `"completed"`
          - `"failed"`
        - `toolset_name: optional string or null`

          For a toolset member tool_result, the toolset family of the paired tool_use.

          minLength: 1, maxLength: 64, pattern: `^[a-zA-Z0-9_-]+$`

      - `BetaServerToolUseBlockParam object`
        - `type: "server_tool_use"`
        - `id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

        - `input: map[unknown]`
        - `name: "advisor" or "web_search" or "web_fetch" or 5 more`
          - `"advisor"`
          - `"web_search"`
          - `"web_fetch"`
          - `"code_execution"`
          - `"bash_code_execution"`
          - `"text_editor_code_execution"`
          - `"tool_search_tool_regex"`
          - `"tool_search_tool_bm25"`
        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `caller: optional BetaDirectCaller or BetaServerToolCaller or BetaServerToolCaller20260120`
          - `BetaDirectCaller object`

            Tool invocation directly from the model.

          - `BetaServerToolCaller object`

            Tool invocation generated by a server-side tool.

          - `BetaServerToolCaller20260120 object`
      - `BetaWebSearchToolResultBlockParam object`
        - `type: "web_search_tool_result"`
        - `content: BetaWebSearchToolResultBlockParamContent`
          - `ResultBlock = array of BetaWebSearchResultBlockParam`
            - `type: "web_search_result"`
            - `encrypted_content: string`
            - `title: string`
            - `url: string`
            - `page_age: optional string or null`
          - `BetaWebSearchToolRequestErrorObject object`
            - `type: "web_search_tool_result_error"`
            - `error_code: BetaWebSearchToolResultErrorCode`
              - `"invalid_tool_input"`
              - `"unavailable"`
              - `"max_uses_exceeded"`
              - `"too_many_requests"`
              - `"query_too_long"`
              - `"request_too_large"`
        - `tool_use_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `caller: optional BetaDirectCaller or BetaServerToolCaller or BetaServerToolCaller20260120`
          - `BetaDirectCaller object`

            Tool invocation directly from the model.

          - `BetaServerToolCaller object`

            Tool invocation generated by a server-side tool.

          - `BetaServerToolCaller20260120 object`
      - `BetaWebFetchToolResultBlockParam object`
        - `type: "web_fetch_tool_result"`
        - `content: BetaWebFetchToolResultErrorBlockParam or BetaWebFetchBlockParam`
          - `BetaWebFetchToolResultErrorBlockParam object`
            - `type: "web_fetch_tool_result_error"`
            - `error_code: BetaWebFetchToolResultErrorCode`
              - `"invalid_tool_input"`
              - `"url_too_long"`
              - `"url_not_allowed"`
              - `"url_not_in_prior_context"`
              - `"url_not_accessible"`
              - `"unsupported_content_type"`
              - `"too_many_requests"`
              - `"max_uses_exceeded"`
              - `"unavailable"`
              - `"content_too_large"`
          - `BetaWebFetchBlockParam object`
            - `type: "web_fetch_result"`
            - `content: BetaRequestDocumentBlock`
            - `url: string`

              Fetched content URL

            - `retrieved_at: optional string or null`

              ISO 8601 timestamp when the content was retrieved

        - `tool_use_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `caller: optional BetaDirectCaller or BetaServerToolCaller or BetaServerToolCaller20260120`
          - `BetaDirectCaller object`

            Tool invocation directly from the model.

          - `BetaServerToolCaller object`

            Tool invocation generated by a server-side tool.

          - `BetaServerToolCaller20260120 object`
      - `BetaAdvisorToolResultBlockParam object`
        - `type: "advisor_tool_result"`
        - `content: BetaAdvisorToolResultErrorParam or BetaAdvisorResultBlockParam or BetaAdvisorRedactedResultBlockParam`
          - `BetaAdvisorToolResultErrorParam object`, described above
          - `BetaAdvisorResultBlockParam object`
            - `type: "advisor_result"`
            - `text: string`
            - `stop_reason: optional string or null`
          - `BetaAdvisorRedactedResultBlockParam object`
            - `type: "advisor_redacted_result"`
            - `encrypted_content: string`

              Opaque blob produced by a prior response; must be round-tripped verbatim.

            - `stop_reason: optional string or null`
        - `tool_use_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

      - `BetaCodeExecutionToolResultBlockParam object`
        - `type: "code_execution_tool_result"`
        - `content: BetaCodeExecutionToolResultBlockParamContent`
          - `BetaCodeExecutionToolResultErrorParam object`
            - `type: "code_execution_tool_result_error"`
            - `error_code: BetaCodeExecutionToolResultErrorCode`
              - `"invalid_tool_input"`
              - `"unavailable"`
              - `"too_many_requests"`
              - `"execution_time_exceeded"`
          - `BetaCodeExecutionResultBlockParam object`
            - `type: "code_execution_result"`
            - `content: array of BetaCodeExecutionOutputBlockParam`
              - `type: "code_execution_output"`
              - `file_id: string`
            - `return_code: number`
            - `stderr: string`
            - `stdout: string`
          - `BetaEncryptedCodeExecutionResultBlockParam object`

            The output and exit code of Python code that Claude ran with the code execution tool, with standard output in encrypted form, sent back in a later request.

            - `type: "encrypted_code_execution_result"`
            - `content: array of BetaCodeExecutionOutputBlockParam`
              - `type: "code_execution_output"`
              - `file_id: string`
            - `encrypted_stdout: string`
            - `return_code: number`
            - `stderr: string`
        - `tool_use_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

      - `BetaBashCodeExecutionToolResultBlockParam object`
        - `type: "bash_code_execution_tool_result"`
        - `content: BetaBashCodeExecutionToolResultErrorParam or BetaBashCodeExecutionResultBlockParam`
          - `BetaBashCodeExecutionToolResultErrorParam object`
            - `type: "bash_code_execution_tool_result_error"`
            - `error_code: "invalid_tool_input" or "unavailable" or "too_many_requests" or 2 more`
              - `"invalid_tool_input"`
              - `"unavailable"`
              - `"too_many_requests"`
              - `"execution_time_exceeded"`
              - `"output_file_too_large"`
          - `BetaBashCodeExecutionResultBlockParam object`
            - `type: "bash_code_execution_result"`
            - `content: array of BetaBashCodeExecutionOutputBlockParam`
              - `type: "bash_code_execution_output"`
              - `file_id: string`
            - `return_code: number`
            - `stderr: string`
            - `stdout: string`
        - `tool_use_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

      - `BetaTextEditorCodeExecutionToolResultBlockParam object`
        - `type: "text_editor_code_execution_tool_result"`
        - `content: BetaTextEditorCodeExecutionToolResultErrorParam or BetaTextEditorCodeExecutionViewResultBlockParam or BetaTextEditorCodeExecutionCreateResultBlockParam or BetaTextEditorCodeExecutionStrReplaceResultBlockParam`
          - `BetaTextEditorCodeExecutionToolResultErrorParam object`
            - `type: "text_editor_code_execution_tool_result_error"`
            - `error_code: "invalid_tool_input" or "unavailable" or "too_many_requests" or 2 more`
              - `"invalid_tool_input"`
              - `"unavailable"`
              - `"too_many_requests"`
              - `"execution_time_exceeded"`
              - `"file_not_found"`
            - `error_message: optional string or null`
          - `BetaTextEditorCodeExecutionViewResultBlockParam object`
            - `type: "text_editor_code_execution_view_result"`
            - `content: string`
            - `file_type: "text" or "image" or "pdf"`
              - `"text"`
              - `"image"`
              - `"pdf"`
            - `num_lines: optional number or null`
            - `start_line: optional number or null`
            - `total_lines: optional number or null`
          - `BetaTextEditorCodeExecutionCreateResultBlockParam object`
            - `type: "text_editor_code_execution_create_result"`
            - `is_file_update: boolean`
          - `BetaTextEditorCodeExecutionStrReplaceResultBlockParam object`
            - `type: "text_editor_code_execution_str_replace_result"`
            - `lines: optional array of string or null`
            - `new_lines: optional number or null`
            - `new_start: optional number or null`
            - `old_lines: optional number or null`
            - `old_start: optional number or null`
        - `tool_use_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

      - `BetaToolSearchToolResultBlockParam object`
        - `type: "tool_search_tool_result"`
        - `content: BetaToolSearchToolResultErrorParam or BetaToolSearchToolSearchResultBlockParam`
          - `BetaToolSearchToolResultErrorParam object`
            - `type: "tool_search_tool_result_error"`
            - `error_code: "invalid_tool_input" or "unavailable" or "too_many_requests" or "execution_time_exceeded"`
              - `"invalid_tool_input"`
              - `"unavailable"`
              - `"too_many_requests"`
              - `"execution_time_exceeded"`
            - `error_message: optional string or null`
          - `BetaToolSearchToolSearchResultBlockParam object`
            - `type: "tool_search_tool_search_result"`
            - `tool_references: array of BetaToolReferenceBlockParam`
              - `type: "tool_reference"`
              - `tool_name: string`

                minLength: 1, maxLength: 256, pattern: `^[a-zA-Z0-9_-]{1,256}$`

              - `cache_control: optional BetaCacheControlEphemeral or null`

                Create a cache control breakpoint at this content block.

        - `tool_use_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

      - `BetaMCPToolUseBlockParam object`
        - `type: "mcp_tool_use"`
        - `id: string`

          pattern: `^[a-zA-Z0-9_-]+$`

        - `input: map[unknown]`
        - `name: string`
        - `server_name: string`

          The name of the MCP server

        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

      - `BetaRequestMCPToolResultBlockParam object`
        - `type: "mcp_tool_result"`
        - `tool_use_id: string`

          pattern: `^[a-zA-Z0-9_-]+$`

        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `content: optional string or array of BetaMCPToolResultContentParam`
          - `string`
          - `BetaMCPToolResultBlockParamContent = array of BetaMCPToolResultContentParam`
            - `BetaTextBlockParam object`
            - `BetaMCPToolResultImageBlockParam object`

              An image from an MCP tool's result, sent back from an earlier response.

              - `type: "image"`
              - `source: BetaBase64ImageSource`

                The image's media type and base64 data.

                - `BetaBase64ImageSource object`
              - `transformations: optional BetaImageTransformationsParam or null`

                Configures the transformations the server applies to this image before the model observes it.

        - `is_error: optional boolean`
      - `BetaContainerUploadBlockParam object`

        A content block that represents a file to be uploaded to the container
        Files uploaded via this block will be available in the container's input directory.

        - `type: "container_upload"`
        - `file_id: string`
        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

      - `BetaCompactionBlockParam object`

        A compaction block containing summary of previous context.

        Users should round-trip these blocks from responses to subsequent requests
        to maintain context across compaction boundaries.

        When content is None, the block represents a failed compaction. The server
        treats these as no-ops. Empty string content is not allowed.

        - `type: "compaction"`
        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `content: optional string or null`

          Summary of previously compacted content, or null if compaction failed

        - `encrypted_content: optional string or null`

          Opaque metadata from prior compaction, to be round-tripped verbatim

        - `signature: optional string or null`

          The block's signature as returned, to be sent back verbatim

        - `tool_changes: optional array of BetaRequestToolAdditionBlock or BetaRequestToolRemovalBlock or null`

          The tool changes of the compacted range, as the server returned them on this block: the `tool_addition` and `tool_removal` entries that take the request's `tools` to the tool set in effect at the end of the range. Send them back unchanged with the block.

          - `BetaRequestToolAdditionBlock object`

            Mid-conversation directive to make a tool available.

            `tool` is a reference to a tool (or MCP toolset) declared in the
            request's `tools`. Under the `inline-tools-2026-09-15` beta it may
            instead be a reference to a tool defined earlier in `messages`, or a
            `tool_definition` object that carries an inline tool definition in
            `definition` (the same object a `tools` entry holds). An `mcp_toolset`
            definition also requires `mcp-client-2026-09-15` or a later MCP beta. The tool is
            offered to the model from this point in the conversation onward.

            - `type: "tool_addition"`
            - `tool: BetaToolChangeToolReference or BetaToolChangeMCPToolReference or BetaToolChangeMCPToolsetReference or BetaToolChangeToolDefinitionParam`
              - `BetaToolChangeToolReference object`

                Reference to a single tool, by the name the model uses to call it: a
                tool declared in `tools` or defined by an earlier `tool_addition`
                block. Does not accept the composed `{server}_{name}` form the server
                assigns to MCP-resolved tools; use `mcp_tool_reference` or
                `mcp_toolset_reference` for those.

                - `type: "tool_reference"`
                - `name: string`

                  pattern: `^[a-zA-Z0-9_-]{1,128}$`

              - `BetaToolChangeMCPToolReference object`

                Reference to a single MCP tool by its server and remote name; the
                same `server_name`/`name` pair `mcp_tool_use` carries.

                - `type: "mcp_tool_reference"`
                - `name: string`
                - `server_name: string`
              - `BetaToolChangeMCPToolsetReference object`

                Reference to every tool in the named MCP server's toolset.

                - `type: "mcp_toolset_reference"`
                - `server_name: string`
              - `BetaToolChangeToolDefinitionParam object`

                A tool defined by value: `definition` is a `tools` entry (any kind
                `tools` accepts, an MCP toolset included). An `mcp_toolset` given here
                also requires `mcp-client-2026-09-15` or a later MCP beta.

                - `type: "tool_definition"`
                - `definition: BetaToolUnion`
                  - `BetaTool object`
                    - `type: optional "custom" or null`
                    - `input_schema: object`

                      [JSON schema](https://json-schema.org/draft/2020-12) for this tool's input.

                      This defines the shape of the `input` that your tool accepts and that the model will produce.

                      - `type: "object"`
                      - `properties: optional map[unknown] or null`
                      - `required: optional array of string or null`
                    - `name: string`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                      minLength: 1, maxLength: 128, pattern: `^[a-zA-Z0-9_-]{1,128}$`

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `description: optional string`

                      Description of what this tool does.

                      Tool descriptions should be as detailed as possible. The more information that the model has about what the tool is and how to use it, the better it will perform. You can use natural language descriptions to reinforce important aspects of the tool input JSON schema.

                    - `eager_input_streaming: optional boolean or null`

                      Enable eager input streaming for this tool. When true, tool input parameters will be streamed incrementally as they are generated, and types will be inferred on-the-fly rather than buffering the full JSON output. When false, streaming is disabled for this tool even if the fine-grained-tool-streaming beta is active. When null (default), uses the default behavior based on beta headers.

                    - `input_examples: optional array of map[unknown]`
                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaToolBash20241022 object`
                    - `type: "bash_20241022"`
                    - `name: "bash"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `input_examples: optional array of map[unknown]`
                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaToolBash20250124 object`
                    - `type: "bash_20250124"`
                    - `name: "bash"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `input_examples: optional array of map[unknown]`
                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaCodeExecutionTool20250522 object`
                    - `type: "code_execution_20250522"`
                    - `name: "code_execution"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaCodeExecutionTool20250825 object`
                    - `type: "code_execution_20250825"`
                    - `name: "code_execution"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaCodeExecutionTool20260120 object`

                    A `tools` entry for the code execution tool, version `code_execution_20260120`. It adds REPL state persistence to version `code_execution_20250825`.

                    REPL state persistence applies with programmatic tool calling. With it, the Python interpreter state, such as variable bindings, persists across requests that reuse the container.

                    See the [code execution tool guide](../../api-guides/agents-and-tools/tool-use/code-execution-tool.md#tool-versions) to learn what each tool version adds.

                    - `type: "code_execution_20260120"`
                    - `name: "code_execution"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaCodeExecutionTool20260521 object`

                    Code execution tool with REPL state persistence.

                    - `type: "code_execution_20260521"`
                    - `name: "code_execution"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaBrowserToolset20260801 object`

                    The browser toolset: a single `tools[]` entry (carrying no
                    `name`) that declares the browser tool family. The model is served
                    the family's tool with any members disabled via `configs` removed
                    from its schema.

                    - `type: "browser_toolset_20260801"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `configs: optional BetaBrowserToolsetConfigs or null`

                      Sparse per-member overrides, keyed by member name. Absent, null, and {} are equivalent; a member's defaults apply wherever its key is absent.

                      - `type: optional BetaBrowserTypeConfig or null`

                        `type`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `close_tab: optional BetaBrowserCloseTabConfig or null`

                        `close_tab`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `double_click: optional BetaBrowserDoubleClickConfig or null`

                        `double_click`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `file_upload: optional BetaBrowserFileUploadConfig or null`

                        `file_upload`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `find: optional BetaBrowserFindConfig or null`

                        `find`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `form_input: optional BetaBrowserFormInputConfig or null`

                        `form_input`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `get_page_text: optional BetaBrowserGetPageTextConfig or null`

                        `get_page_text`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `hold_key: optional BetaBrowserHoldKeyConfig or null`

                        `hold_key`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `hover: optional BetaBrowserHoverConfig or null`

                        `hover`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `javascript_exec: optional BetaBrowserJavaScriptExecConfig or null`

                        `javascript_exec`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `key: optional BetaBrowserKeyConfig or null`

                        `key`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `left_click: optional BetaBrowserLeftClickConfig or null`

                        `left_click`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `left_click_drag: optional BetaBrowserLeftClickDragConfig or null`

                        `left_click_drag`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `left_mouse_down: optional BetaBrowserLeftMouseDownConfig or null`

                        `left_mouse_down`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `left_mouse_up: optional BetaBrowserLeftMouseUpConfig or null`

                        `left_mouse_up`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `list_tabs: optional BetaBrowserListTabsConfig or null`

                        `list_tabs`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `middle_click: optional BetaBrowserMiddleClickConfig or null`

                        `middle_click`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `mouse_move: optional BetaBrowserMouseMoveConfig or null`

                        `mouse_move`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `navigate: optional BetaBrowserNavigateConfig or null`

                        `navigate`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `new_tab: optional BetaBrowserNewTabConfig or null`

                        `new_tab`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `read_console: optional BetaBrowserReadConsoleConfig or null`

                        `read_console`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `read_network: optional BetaBrowserReadNetworkConfig or null`

                        `read_network`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `read_page: optional BetaBrowserReadPageConfig or null`

                        `read_page`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `right_click: optional BetaBrowserRightClickConfig or null`

                        `right_click`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `screenshot: optional BetaBrowserScreenshotConfig or null`

                        `screenshot`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `scroll: optional BetaBrowserScrollConfig or null`

                        `scroll`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `scroll_to: optional BetaBrowserScrollToConfig or null`

                        `scroll_to`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `switch_tab: optional BetaBrowserSwitchTabConfig or null`

                        `switch_tab`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `triple_click: optional BetaBrowserTripleClickConfig or null`

                        `triple_click`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `wait: optional BetaBrowserWaitConfig or null`

                        `wait`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `zoom: optional BetaBrowserZoomConfig or null`

                        `zoom`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                  - `BetaToolComputerUse20241022 object`
                    - `type: "computer_20241022"`
                    - `display_height_px: number`

                      The height of the display in pixels.

                      minimum: 1

                    - `display_width_px: number`

                      The width of the display in pixels.

                      minimum: 1

                    - `name: "computer"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `display_number: optional number or null`

                      The X11 display number (e.g. 0, 1) for the display.

                      minimum: 0

                    - `input_examples: optional array of map[unknown]`
                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaMemoryTool20250818 object`
                    - `type: "memory_20250818"`
                    - `name: "memory"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `input_examples: optional array of map[unknown]`
                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaToolComputerUse20250124 object`
                    - `type: "computer_20250124"`
                    - `display_height_px: number`

                      The height of the display in pixels.

                      minimum: 1

                    - `display_width_px: number`

                      The width of the display in pixels.

                      minimum: 1

                    - `name: "computer"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `display_number: optional number or null`

                      The X11 display number (e.g. 0, 1) for the display.

                      minimum: 0

                    - `input_examples: optional array of map[unknown]`
                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaToolTextEditor20241022 object`
                    - `type: "text_editor_20241022"`
                    - `name: "str_replace_editor"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `input_examples: optional array of map[unknown]`
                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaToolComputerUse20251124 object`
                    - `type: "computer_20251124"`
                    - `display_height_px: number`

                      The height of the display in pixels.

                      minimum: 1

                    - `display_width_px: number`

                      The width of the display in pixels.

                      minimum: 1

                    - `name: "computer"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `display_number: optional number or null`

                      The X11 display number (e.g. 0, 1) for the display.

                      minimum: 0

                    - `enable_zoom: optional boolean`

                      Whether to enable an action to take a zoomed-in screenshot of the screen.

                    - `input_examples: optional array of map[unknown]`
                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaComputerToolset20260801 object`

                    The computer toolset: a single `tools[]` entry (carrying no
                    `name`) that declares the computer tool family. The model is
                    served the family's tool with any members disabled via `configs`
                    removed from its schema. Every member is enabled by default, zoom
                    included. The single-tool options `display_number` and
                    `enable_zoom` are not fields of a toolset entry — it carries only
                    `type`, `configs`, and `cache_control`; zoom is controlled
                    via `configs.zoom.enabled`.

                    - `type: "computer_toolset_20260801"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `configs: optional BetaComputerToolsetConfigs or null`

                      Sparse per-member overrides, keyed by member name. Absent, null, and {} are equivalent; a member's defaults apply wherever its key is absent.

                      - `type: optional BetaComputerTypeConfig or null`

                        `type`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `cursor_position: optional BetaComputerCursorPositionConfig or null`

                        `cursor_position`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `double_click: optional BetaComputerDoubleClickConfig or null`

                        `double_click`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `hold_key: optional BetaComputerHoldKeyConfig or null`

                        `hold_key`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `key: optional BetaComputerKeyConfig or null`

                        `key`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `left_click: optional BetaComputerLeftClickConfig or null`

                        `left_click`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `left_click_drag: optional BetaComputerLeftClickDragConfig or null`

                        `left_click_drag`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `left_mouse_down: optional BetaComputerLeftMouseDownConfig or null`

                        `left_mouse_down`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `left_mouse_up: optional BetaComputerLeftMouseUpConfig or null`

                        `left_mouse_up`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `middle_click: optional BetaComputerMiddleClickConfig or null`

                        `middle_click`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `mouse_move: optional BetaComputerMouseMoveConfig or null`

                        `mouse_move`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `right_click: optional BetaComputerRightClickConfig or null`

                        `right_click`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `screenshot: optional BetaComputerScreenshotConfig or null`

                        `screenshot`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `scroll: optional BetaComputerScrollConfig or null`

                        `scroll`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `triple_click: optional BetaComputerTripleClickConfig or null`

                        `triple_click`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `wait: optional BetaComputerWaitConfig or null`

                        `wait`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                      - `zoom: optional BetaComputerZoomConfig or null`

                        `zoom`'s config overrides.

                        - `defer_loading: optional boolean or null`

                          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

                        - `enabled: optional boolean or null`

                          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

                  - `BetaToolTextEditor20250124 object`
                    - `type: "text_editor_20250124"`
                    - `name: "str_replace_editor"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `input_examples: optional array of map[unknown]`
                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaToolTextEditor20250429 object`
                    - `type: "text_editor_20250429"`
                    - `name: "str_replace_based_edit_tool"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `input_examples: optional array of map[unknown]`
                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaToolTextEditor20250728 object`
                    - `type: "text_editor_20250728"`
                    - `name: "str_replace_based_edit_tool"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `input_examples: optional array of map[unknown]`
                    - `max_characters: optional number or null`

                      Maximum number of characters to display when viewing a file. If not specified, defaults to displaying the full file.

                      minimum: 1

                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaWebSearchTool20250305 object`
                    - `type: "web_search_20250305"`
                    - `name: "web_search"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `allowed_domains: optional array of string or null`

                      If provided, only these domains will be included in results. Cannot be used alongside `blocked_domains`.

                    - `blocked_domains: optional array of string or null`

                      If provided, these domains will never appear in results. Cannot be used alongside `allowed_domains`.

                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `max_uses: optional number or null`

                      Maximum number of times the tool can be used in the API request.

                      minimum: 1

                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                    - `user_location: optional BetaUserLocation or null`

                      Parameters for the user's location. Used to provide more relevant search results.

                      - `type: "approximate"`
                      - `city: optional string or null`

                        The city of the user.

                        minLength: 1, maxLength: 255

                      - `country: optional string or null`

                        The two letter [ISO country code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) of the user.

                        minLength: 2, maxLength: 2

                      - `region: optional string or null`

                        The region of the user.

                        minLength: 1, maxLength: 255

                      - `timezone: optional string or null`

                        The [IANA timezone](https://nodatime.org/TimeZones) of the user.

                        minLength: 1, maxLength: 255

                  - `BetaWebFetchTool20250910 object`
                    - `type: "web_fetch_20250910"`
                    - `name: "web_fetch"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `allowed_domains: optional array of string or null`

                      List of domains to allow fetching from

                    - `blocked_domains: optional array of string or null`

                      List of domains to block fetching from

                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `citations: optional BetaCitationsConfigParam or null`

                      Citations configuration for fetched documents. Citations are disabled by default.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `max_content_tokens: optional number or null`

                      Maximum number of tokens used by including web page text content in the context. The limit is approximate and does not apply to binary content such as PDFs.

                      minimum: 1

                    - `max_uses: optional number or null`

                      Maximum number of times the tool can be used in the API request.

                      minimum: 1

                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                    - `url_sources: optional BetaWebFetchURLSources or null`

                      Which sources contribute to the set of URLs the tool may fetch. Omitted means every source.

                      - `client_tool_results: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone or BetaWebFetchURLSourceOnly or BetaWebFetchURLSourceExcept`

                        Which client tools' results contribute fetchable URLs: "all", "none", or an only or except list of client tool names from tools[].

                        - `BetaWebFetchURLSourceAll object`

                          The `url_sources` variant under which a source contributes in
                          full: every result of the tool filter's source, or all user input.

                          - `type: "all"`
                        - `BetaWebFetchURLSourceNone object`

                          The `url_sources` variant under which a source contributes nothing:
                          no result of the tool filter's source, or no user input.

                          - `type: "none"`
                        - `BetaWebFetchURLSourceOnly object`

                          The tool filter variant under which only the named tools' results
                          contribute.

                          - `type: "only"`
                          - `tools: array of BetaWebFetchURLSourceToolReference`
                            - `type: "tool_reference"`
                            - `name: string`
                        - `BetaWebFetchURLSourceExcept object`

                          The tool filter variant under which every result but the named
                          tools' contributes.

                          - `type: "except"`
                          - `tools: array of BetaWebFetchURLSourceToolReference`
                            - `type: "tool_reference"`
                            - `name: string`
                      - `server_tool_results: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone or BetaWebFetchURLSourceOnly or BetaWebFetchURLSourceExcept`

                        Which server tools' results contribute fetchable URLs: "all", "none", or an only or except list of server tool names from tools[]; only web_search and web_fetch results ever contribute.

                        - `BetaWebFetchURLSourceAll object`

                          The `url_sources` variant under which a source contributes in
                          full: every result of the tool filter's source, or all user input.

                        - `BetaWebFetchURLSourceNone object`

                          The `url_sources` variant under which a source contributes nothing:
                          no result of the tool filter's source, or no user input.

                        - `BetaWebFetchURLSourceOnly object`

                          The tool filter variant under which only the named tools' results
                          contribute.

                        - `BetaWebFetchURLSourceExcept object`

                          The tool filter variant under which every result but the named
                          tools' contributes.

                      - `user_input: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone`

                        Whether URLs in user messages are fetchable: "all" or "none".

                        - `BetaWebFetchURLSourceAll object`

                          The `url_sources` variant under which a source contributes in
                          full: every result of the tool filter's source, or all user input.

                        - `BetaWebFetchURLSourceNone object`

                          The `url_sources` variant under which a source contributes nothing:
                          no result of the tool filter's source, or no user input.

                  - `BetaWebSearchTool20260209 object`
                    - `type: "web_search_20260209"`
                    - `name: "web_search"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `allowed_domains: optional array of string or null`

                      If provided, only these domains will be included in results. Cannot be used alongside `blocked_domains`.

                    - `blocked_domains: optional array of string or null`

                      If provided, these domains will never appear in results. Cannot be used alongside `allowed_domains`.

                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `max_uses: optional number or null`

                      Maximum number of times the tool can be used in the API request.

                      minimum: 1

                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                    - `user_location: optional BetaUserLocation or null`

                      Parameters for the user's location. Used to provide more relevant search results.

                  - `BetaWebFetchTool20260209 object`
                    - `type: "web_fetch_20260209"`
                    - `name: "web_fetch"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `allowed_domains: optional array of string or null`

                      List of domains to allow fetching from

                    - `blocked_domains: optional array of string or null`

                      List of domains to block fetching from

                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `citations: optional BetaCitationsConfigParam or null`

                      Citations configuration for fetched documents. Citations are disabled by default.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `max_content_tokens: optional number or null`

                      Maximum number of tokens used by including web page text content in the context. The limit is approximate and does not apply to binary content such as PDFs.

                      minimum: 1

                    - `max_uses: optional number or null`

                      Maximum number of times the tool can be used in the API request.

                      minimum: 1

                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                    - `url_sources: optional BetaWebFetchURLSources or null`

                      Which sources contribute to the set of URLs the tool may fetch. Omitted means every source.

                  - `BetaWebFetchTool20260309 object`

                    Web fetch tool with use_cache parameter for bypassing cached content.

                    - `type: "web_fetch_20260309"`
                    - `name: "web_fetch"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `allowed_domains: optional array of string or null`

                      List of domains to allow fetching from

                    - `blocked_domains: optional array of string or null`

                      List of domains to block fetching from

                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `citations: optional BetaCitationsConfigParam or null`

                      Citations configuration for fetched documents. Citations are disabled by default.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `max_content_tokens: optional number or null`

                      Maximum number of tokens used by including web page text content in the context. The limit is approximate and does not apply to binary content such as PDFs.

                      minimum: 1

                    - `max_uses: optional number or null`

                      Maximum number of times the tool can be used in the API request.

                      minimum: 1

                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                    - `url_sources: optional BetaWebFetchURLSources or null`

                      Which sources contribute to the set of URLs the tool may fetch. Omitted means every source.

                    - `use_cache: optional boolean`

                      Whether to use cached content. Set to false to bypass the cache and fetch fresh content. Only set to false when the user explicitly requests fresh content or when fetching rapidly-changing sources.

                  - `BetaWebSearchTool20260318 object`
                    - `type: "web_search_20260318"`
                    - `name: "web_search"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `allowed_domains: optional array of string or null`

                      If provided, only these domains will be included in results. Cannot be used alongside `blocked_domains`.

                    - `blocked_domains: optional array of string or null`

                      If provided, these domains will never appear in results. Cannot be used alongside `allowed_domains`.

                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `max_uses: optional number or null`

                      Maximum number of times the tool can be used in the API request.

                      minimum: 1

                    - `response_inclusion: optional "full" or "excluded"`

                      How this tool's result blocks appear in the API response when the result was consumed by a completed code_execution call in the same turn. 'full' returns the complete content (default). 'excluded' drops the nested server_tool_use and result block pair entirely. Results from direct calls, or from code_execution calls that paused before completing, are always returned in full so they can be sent back on the next turn.

                      - `"full"`
                      - `"excluded"`
                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                    - `user_location: optional BetaUserLocation or null`

                      Parameters for the user's location. Used to provide more relevant search results.

                  - `BetaWebFetchTool20260318 object`
                    - `type: "web_fetch_20260318"`
                    - `name: "web_fetch"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `allowed_domains: optional array of string or null`

                      List of domains to allow fetching from

                    - `blocked_domains: optional array of string or null`

                      List of domains to block fetching from

                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `citations: optional BetaCitationsConfigParam or null`

                      Citations configuration for fetched documents. Citations are disabled by default.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `max_content_tokens: optional number or null`

                      Maximum number of tokens used by including web page text content in the context. The limit is approximate and does not apply to binary content such as PDFs.

                      minimum: 1

                    - `max_uses: optional number or null`

                      Maximum number of times the tool can be used in the API request.

                      minimum: 1

                    - `response_inclusion: optional "full" or "excluded"`

                      How this tool's result blocks appear in the API response when the result was consumed by a completed code_execution call in the same turn. 'full' returns the complete content (default). 'excluded' drops the nested server_tool_use and result block pair entirely. Results from direct calls, or from code_execution calls that paused before completing, are always returned in full so they can be sent back on the next turn.

                      - `"full"`
                      - `"excluded"`
                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                    - `url_sources: optional BetaWebFetchURLSources or null`

                      Which sources contribute to the set of URLs the tool may fetch. Omitted means every source.

                    - `use_cache: optional boolean`

                      Whether to use cached content. Set to false to bypass the cache and fetch fresh content. Only set to false when the user explicitly requests fresh content or when fetching rapidly-changing sources.

                  - `BetaAdvisorTool20260301 object`
                    - `type: "advisor_20260301"`
                    - `model: Model`

                      The model that will complete your prompt.

                      See [models](../../api-guides/models/overview.md) for additional details and options.

                      - `"claude-opus-5-6"`

                        Powerful intelligence for coding, knowledge work, and long-running agents

                      - `"claude-sonnet-5-6"`

                        Efficient model for coding and agents

                      - `"claude-fable-5-2"`

                        Built for the most ambitious work in coding, enterprise workflows, and the sciences

                      - `"claude-mythos-5-2"`

                        Built for the most demanding cybersecurity and life sciences research, available through verification programs

                      - `"claude-haiku-5-5"`

                        Fastest model for high-volume, real-time tasks

                      - `"claude-sonnet-5-5"`

                        Efficient model for coding and agents

                      - `"claude-fable-5-1"`

                        Frontier intelligence for ambitious tasks across coding, scientific discovery, and enterprise workflows

                      - `"claude-opus-5-5"`

                        Powerful intelligence for coding, knowledge work, and long-running agents

                      - `"claude-mythos-5-1"`

                        Our most capable model for cybersecurity and biology research, available through trusted access programs

                      - `"claude-sonnet-5"`

                        Efficient model for coding and agents

                      - `"claude-fable-5"`

                        Next generation of intelligence for the hardest knowledge work and coding problems

                      - `"claude-mythos-5"`

                        Most capable model for cybersecurity and biology research

                      - `"claude-opus-5"`

                        Powerful intelligence for long-running agents and coding

                      - `"claude-opus-4-8"`

                        Powerful intelligence for long-running agents and coding

                      - `"claude-opus-4-7"`

                        Powerful intelligence for long-running agents and coding

                      - `"claude-opus-4-6"`

                        Powerful intelligence for long-running agents and coding

                      - `"claude-sonnet-4-6"`

                        Best combination of speed and intelligence

                      - `"claude-haiku-4-5"`
                      - `"claude-haiku-4-5-20251001"`
                      - `"claude-opus-4-5"`

                        **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

                        Powerful intelligence for long-running agents and coding

                      - `"claude-opus-4-5-20251101"`

                        **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

                        Powerful intelligence for long-running agents and coding

                      - `string`
                    - `name: "advisor"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `caching: optional BetaCacheControlEphemeral or null`

                      Caching for the advisor's own prompt. When set, each advisor call writes a cache entry at the given TTL so subsequent calls in the same conversation read the stable prefix. When omitted, the advisor prompt is not cached.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `max_tokens: optional number or null`

                      Bounds the advisor's total output (thinking + text) per call. When the advisor hits this cap, the returned advisor_result or advisor_redacted_result block carries stop_reason='max_tokens', and a truncation note is appended to the advice text the worker model sees (inside the encrypted blob in redacted mode). When set, the API also passes the advisor its remaining-token budget, so the advisor shapes its output toward the cap. When omitted, the advisor model's default output cap applies and the API doesn't pass a budget.

                      minimum: 1024

                    - `max_uses: optional number or null`

                      Maximum number of times the tool can be used in the API request.

                      minimum: 1

                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaToolSearchToolBM25_20251119 object`
                    - `type: "tool_search_tool_bm25_20251119" or "tool_search_tool_bm25"`
                      - `"tool_search_tool_bm25_20251119"`
                      - `"tool_search_tool_bm25"`
                    - `name: "tool_search_tool_bm25"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaToolSearchToolRegex20251119 object`
                    - `type: "tool_search_tool_regex_20251119" or "tool_search_tool_regex"`
                      - `"tool_search_tool_regex_20251119"`
                      - `"tool_search_tool_regex"`
                    - `name: "tool_search_tool_regex"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                      - `"direct"`
                      - `"code_execution_20250825"`
                      - `"code_execution_20260120"`
                      - `"code_execution_20260521"`
                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `defer_loading: optional boolean`

                      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

                    - `strict: optional boolean`

                      When true, guarantees schema validation on tool names and inputs

                  - `BetaMCPToolset object`

                    Configuration for a group of tools from an MCP server.

                    Allows configuring enabled status and defer_loading for all tools
                    from an MCP server, with optional per-tool overrides.

                    - `type: "mcp_toolset"`
                    - `mcp_server_name: string`

                      Name of the MCP server to configure tools for

                      minLength: 1, maxLength: 255

                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `configs: optional map[BetaMCPToolConfig] or null`

                      Configuration overrides for specific tools, keyed by tool name

                      - `defer_loading: optional boolean`
                      - `enabled: optional boolean`
                    - `default_config: optional BetaMCPToolDefaultConfig`

                      Default configuration applied to all tools from this server

                      - `defer_loading: optional boolean`
                      - `enabled: optional boolean`
                    - `tools: optional array of BetaMCPToolParam or null`

                      The server's tool listing, pinned: when present, the server is not asked for its tools before sampling and exactly these entries, with `default_config` and `configs` applied, are the toolset's tools. Copy it from the `mcp_tool_listing` block of an earlier response.

                      - `input_schema: map[unknown]`

                        The tool's input schema as the MCP server lists it, verbatim.

                      - `name: string`

                        The tool's name as the MCP server lists it (not prefixed with the server name).

                        minLength: 1

                      - `description: optional string or null`

                        The tool's description as the MCP server lists it.

                  - `BetaWaitTool20261101 object`

                    The tool that the model calls when it has nothing to do until a running
                    tool call has a result.

                    Declare it from the first request of a conversation, so that `tools` does not
                    change midway. A request must declare it once `messages` holds a `tool_result`
                    whose `status` is `running`, or a later result for the same call.

                    The API does not wait. After a `wait` call, send your next request when a
                    result is ready, or when any `timeout_seconds` in the `wait` call's input or
                    your `max_wait_seconds` has passed. In that request, answer the `wait` call
                    with a `tool_result` of its own, and send each ready result as a `tool_result`
                    with the `tool_use_id` of the call that it belongs to.

                    - `type: "wait_20261101"`
                    - `name: "wait"`

                      Name of the tool.

                      This is how the tool will be called by the model and in `tool_use` blocks.

                    - `cache_control: optional BetaCacheControlEphemeral or null`

                      Create a cache control breakpoint at this content block.

                    - `max_wait_seconds: optional number`

                      The longest that one wait may last, in seconds. The model is told this limit. The API does not enforce it, so your code must end the wait.

                      minimum: 1, maximum: 86400

            - `cache_control: optional BetaCacheControlEphemeral or null`

              Create a cache control breakpoint at this content block.

          - `BetaRequestToolRemovalBlock object`

            Mid-conversation directive to withdraw a tool.

            `tool` references a tool (or MCP toolset) by name: one declared in the
            request's `tools` or defined earlier in `messages`. It is no longer
            offered to the model from this point in the conversation onward.

            - `type: "tool_removal"`
            - `tool: BetaToolChangeToolReference or BetaToolChangeMCPToolReference or BetaToolChangeMCPToolsetReference`
              - `BetaToolChangeToolReference object`

                Reference to a single tool, by the name the model uses to call it: a
                tool declared in `tools` or defined by an earlier `tool_addition`
                block. Does not accept the composed `{server}_{name}` form the server
                assigns to MCP-resolved tools; use `mcp_tool_reference` or
                `mcp_toolset_reference` for those.

              - `BetaToolChangeMCPToolReference object`

                Reference to a single MCP tool by its server and remote name; the
                same `server_name`/`name` pair `mcp_tool_use` carries.

              - `BetaToolChangeMCPToolsetReference object`

                Reference to every tool in the named MCP server's toolset.

            - `cache_control: optional BetaCacheControlEphemeral or null`

              Create a cache control breakpoint at this content block.

      - `BetaRequestToolAdditionBlock object`

        Mid-conversation directive to make a tool available.

        `tool` is a reference to a tool (or MCP toolset) declared in the
        request's `tools`. Under the `inline-tools-2026-09-15` beta it may
        instead be a reference to a tool defined earlier in `messages`, or a
        `tool_definition` object that carries an inline tool definition in
        `definition` (the same object a `tools` entry holds). An `mcp_toolset`
        definition also requires `mcp-client-2026-09-15` or a later MCP beta. The tool is
        offered to the model from this point in the conversation onward.

      - `BetaRequestToolRemovalBlock object`

        Mid-conversation directive to withdraw a tool.

        `tool` references a tool (or MCP toolset) by name: one declared in the
        request's `tools` or defined earlier in `messages`. It is no longer
        offered to the model from this point in the conversation onward.

      - `BetaMCPToolListingBlockParam object`

        The tool listing an MCP server returned while an earlier response was
        produced, as that response carried it. Send the assistant message back
        unchanged, this block included, and the server uses this listing for the
        matching `mcp_toolset` instead of asking the MCP server again.

        - `type: "mcp_tool_listing"`
        - `mcp_server_name: string`

          The name of the MCP server this listing came from, as `mcp_servers` declares it.

          minLength: 1, maxLength: 255

        - `tools: array of BetaMCPToolParam`

          The server's tools, exactly as the response listed them.

          - `input_schema: map[unknown]`

            The tool's input schema as the MCP server lists it, verbatim.

          - `name: string`

            The tool's name as the MCP server lists it (not prefixed with the server name).

            minLength: 1

          - `description: optional string or null`

            The tool's description as the MCP server lists it.

      - `BetaFallbackBlockParam object`

        A `fallback` block echoed back from a prior response.

        Accepted in `messages[].content` and not rendered into the prompt; not
        validated against the request's `fallbacks` chain or top-level `model`.

        When you send the assistant turn back, keep this block in its
        original position. The block marks the boundary between content produced
        before and after a fallback hop, and the server relies on that boundary
        to validate the turn: when thinking runs flank the boundary, omitting
        the block merges them into one span the server cannot validate (the
        request is rejected), and moving it into the middle of a single run is
        likewise rejected; between non-thinking blocks the block's placement has
        no effect on thinking validation.

        Some blocks from before the turn's final `fallback` block must be left
        out when you send the turn back, and no `tool_result` is sent for a
        `tool_use` block you left out.

        See the [refusals and fallback guide](../../api-guides/build-with-claude/refusals-and-fallback.md#continuing-the-conversation) to learn which blocks to keep.

        - `type: "fallback"`
        - `from: BetaFallbackInfoParam`

          Identifies one hop of a fallback transition.

          - `model: Model`

            The model that will complete your prompt.

            See [models](../../api-guides/models/overview.md) for additional details and options.

        - `to: BetaFallbackInfoParam`

          Identifies one hop of a fallback transition.

        - `trigger: optional unknown`

          The response block's `trigger`, echoed verbatim. Accepted and ignored by the server; any object or `null` is allowed.

  - `role: "assistant"`

### Beta Base64 Image Source

- `BetaBase64ImageSource object`, described above

### Beta Base64 PDF Source

- `BetaBase64PDFSource object`
  - `type: "base64"`
  - `data: string`

    format: byte

  - `media_type: "application/pdf"`

### Beta Bash Code Execution Output Block

- `BetaBashCodeExecutionOutputBlock object`
  - `type: "bash_code_execution_output"`

    default: bash_code_execution_output

  - `file_id: string`

### Beta Bash Code Execution Output Block Param

- `BetaBashCodeExecutionOutputBlockParam object`
  - `type: "bash_code_execution_output"`
  - `file_id: string`

### Beta Bash Code Execution Result Block

- `BetaBashCodeExecutionResultBlock object`
  - `type: "bash_code_execution_result"`

    default: bash_code_execution_result

  - `content: array of BetaBashCodeExecutionOutputBlock`
    - `type: "bash_code_execution_output"`

      default: bash_code_execution_output

    - `file_id: string`
  - `return_code: number`
  - `stderr: string`
  - `stdout: string`

### Beta Bash Code Execution Result Block Param

- `BetaBashCodeExecutionResultBlockParam object`, described above

### Beta Bash Code Execution Tool Result Block

- `BetaBashCodeExecutionToolResultBlock object`
  - `type: "bash_code_execution_tool_result"`

    default: bash_code_execution_tool_result

  - `content: BetaBashCodeExecutionToolResultErrorObject or BetaBashCodeExecutionResultBlock`
    - `BetaBashCodeExecutionToolResultErrorObject object`
      - `type: "bash_code_execution_tool_result_error"`

        default: bash_code_execution_tool_result_error

      - `error_code: "invalid_tool_input" or "unavailable" or "too_many_requests" or 2 more`
        - `"invalid_tool_input"`
        - `"unavailable"`
        - `"too_many_requests"`
        - `"execution_time_exceeded"`
        - `"output_file_too_large"`
    - `BetaBashCodeExecutionResultBlock object`, described above
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Bash Code Execution Tool Result Block Param

- `BetaBashCodeExecutionToolResultBlockParam object`
  - `type: "bash_code_execution_tool_result"`
  - `content: BetaBashCodeExecutionToolResultErrorParam or BetaBashCodeExecutionResultBlockParam`
    - `BetaBashCodeExecutionToolResultErrorParam object`, described above
    - `BetaBashCodeExecutionResultBlockParam object`, described above
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`

### Beta Bash Code Execution Tool Result Error Object

- `BetaBashCodeExecutionToolResultErrorObject object`, described above

### Beta Bash Code Execution Tool Result Error Param

- `BetaBashCodeExecutionToolResultErrorParam object`, described above

### Beta Bill To

- `BetaBillTo = "self" or "user_profile"`

  Who is billed for a request.

  - `"self"`
  - `"user_profile"`

### Beta Billing Policy

- `BetaBillingPolicy object`

  Declares which organization is billed for the request.

  - `type: "billing_policy"`
  - `bill_to: optional BetaBillTo`

    Who is billed. `self`, the default, bills your organization, as if `billing_policy` were omitted. `user_profile` bills the customer behind the user profile the request names; if that customer has not linked an Anthropic organization to the profile, or has not allowed your organization to bill it, the request is rejected rather than billed to you.

    - `"self"`
    - `"user_profile"`

### Beta Browser Click Target

- `BetaBrowserClickTarget = BetaBrowserCoordinateTarget or BetaBrowserRefTarget`

  Where to act: either a viewport coordinate or an element reference.

  - `BetaBrowserCoordinateTarget object`

    A point in the browser viewport, in viewport pixels (the same frame as a
    full-viewport screenshot).

    - `type: "coordinate"`
    - `x: number`

      Pixels from the left edge of the viewport.

      minimum: 0

    - `y: number`

      Pixels from the top edge of the viewport.

      minimum: 0

  - `BetaBrowserRefTarget object`

    An element on the page, identified by a reference from a prior `read_page` or
    `find` result. References are scoped to the tab that produced them and become
    stale after navigation or a major re-render.

    - `type: "ref"`
    - `ref: string`

      An element reference (e.g. "ref_7") returned by a prior `read_page` or `find` result.

### Beta Browser Close Tab Config

- `BetaBrowserCloseTabConfig object`

  `close_tab`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Close Tab Input

- `BetaBrowserCloseTabInput object`

  Close the tab with the given tab_id.

  - `tab_id: string`

    The tab to close.

### Beta Browser Close Tab Tool Use Block

- `BetaBrowserCloseTabToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserCloseTabInput`

    Close the tab with the given tab_id.

    - `tab_id: string`

      The tab to close.

  - `name: "close_tab"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Coordinate Target

- `BetaBrowserCoordinateTarget object`, described above

### Beta Browser Double Click Config

- `BetaBrowserDoubleClickConfig object`

  `double_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Double Click Input

- `BetaBrowserDoubleClickInput object`

  Double left-click at a viewport coordinate or on an element by reference.

  - `target: BetaBrowserClickTarget`

    Where to act: either a viewport coordinate or an element reference.

    - `BetaBrowserCoordinateTarget object`, described above
    - `BetaBrowserRefTarget object`, described above
  - `modifiers: optional string or null`

    Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Double Click Tool Use Block

- `BetaBrowserDoubleClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserDoubleClickInput`

    Double left-click at a viewport coordinate or on an element by reference.

    - `target: BetaBrowserClickTarget`

      Where to act: either a viewport coordinate or an element reference.

      - `BetaBrowserCoordinateTarget object`, described above
      - `BetaBrowserRefTarget object`, described above
    - `modifiers: optional string or null`

      Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "double_click"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser File Upload Config

- `BetaBrowserFileUploadConfig object`

  `file_upload`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser File Upload Input

- `BetaBrowserFileUploadInput object`

  Set the value of a file-input element to one or more files. The target must be an
  element reference; at least one of paths or document_ids is required.

  - `target: BetaBrowserRefTarget`

    An element on the page, identified by a reference from a prior `read_page` or
    `find` result. References are scoped to the tab that produced them and become
    stale after navigation or a major re-render.

    - `type: "ref"`
    - `ref: string`

      An element reference (e.g. "ref_7") returned by a prior `read_page` or `find` result.

  - `document_ids: optional array of string or null`

    References to files the harness has staged, for deployments where the browser executor cannot read the caller's filesystem.

    minItems: 1

  - `paths: optional array of string or null`

    File paths on the browser executor's filesystem.

    minItems: 1

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser File Upload Tool Use Block

- `BetaBrowserFileUploadToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserFileUploadInput`

    Set the value of a file-input element to one or more files. The target must be an
    element reference; at least one of paths or document_ids is required.

    - `target: BetaBrowserRefTarget`

      An element on the page, identified by a reference from a prior `read_page` or
      `find` result. References are scoped to the tab that produced them and become
      stale after navigation or a major re-render.

      - `type: "ref"`
      - `ref: string`

        An element reference (e.g. "ref_7") returned by a prior `read_page` or `find` result.

    - `document_ids: optional array of string or null`

      References to files the harness has staged, for deployments where the browser executor cannot read the caller's filesystem.

      minItems: 1

    - `paths: optional array of string or null`

      File paths on the browser executor's filesystem.

      minItems: 1

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "file_upload"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Find Config

- `BetaBrowserFindConfig object`

  `find`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Find Input

- `BetaBrowserFindInput object`

  Find elements matching a natural-language description (e.g. "search bar", "add to
  cart button") and return up to 20 matches with element references.

  - `query: string`

    Natural-language description of the element(s) to find.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Find Tool Use Block

- `BetaBrowserFindToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserFindInput`

    Find elements matching a natural-language description (e.g. "search bar", "add to
    cart button") and return up to 20 matches with element references.

    - `query: string`

      Natural-language description of the element(s) to find.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "find"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Form Input Config

- `BetaBrowserFormInputConfig object`

  `form_input`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Form Input Input

- `BetaBrowserFormInputInput object`

  Set the value of a form element (input, textarea, select, checkbox). Use a
  boolean for checkboxes, an option value or text for selects.

  - `target: BetaBrowserRefTarget`

    An element on the page, identified by a reference from a prior `read_page` or
    `find` result. References are scoped to the tab that produced them and become
    stale after navigation or a major re-render.

    - `type: "ref"`
    - `ref: string`

      An element reference (e.g. "ref_7") returned by a prior `read_page` or `find` result.

  - `value: BetaBrowserFormInputValue`

    The value to set.

    - `string`
    - `number`
    - `boolean`
  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Form Input Tool Use Block

- `BetaBrowserFormInputToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserFormInputInput`

    Set the value of a form element (input, textarea, select, checkbox). Use a
    boolean for checkboxes, an option value or text for selects.

    - `target: BetaBrowserRefTarget`

      An element on the page, identified by a reference from a prior `read_page` or
      `find` result. References are scoped to the tab that produced them and become
      stale after navigation or a major re-render.

      - `type: "ref"`
      - `ref: string`

        An element reference (e.g. "ref_7") returned by a prior `read_page` or `find` result.

    - `value: BetaBrowserFormInputValue`

      The value to set.

      - `string`
      - `number`
      - `boolean`
    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "form_input"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Form Input Value

- `BetaBrowserFormInputValue = string or number or boolean`
  - `string`
  - `number`
  - `boolean`

### Beta Browser Get Page Text Config

- `BetaBrowserGetPageTextConfig object`

  `get_page_text`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Get Page Text Input

- `BetaBrowserGetPageTextInput object`

  Return the page's visible text content as plain text, prioritizing article
  content. Suited to articles, documentation, and other text-heavy pages.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Get Page Text Tool Use Block

- `BetaBrowserGetPageTextToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserGetPageTextInput`

    Return the page's visible text content as plain text, prioritizing article
    content. Suited to articles, documentation, and other text-heavy pages.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "get_page_text"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Hold Key Config

- `BetaBrowserHoldKeyConfig object`

  `hold_key`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Hold Key Input

- `BetaBrowserHoldKeyInput object`

  Hold a key or key chord down for a duration, then release it. Uses the same key
  names and "+" chord syntax as the key action.

  - `duration: number`

    Seconds to hold the key down (maximum 30).

    minimum: 0, maximum: 30

  - `text: string`

    The key or chord to hold.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Hold Key Tool Use Block

- `BetaBrowserHoldKeyToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserHoldKeyInput`

    Hold a key or key chord down for a duration, then release it. Uses the same key
    names and "+" chord syntax as the key action.

    - `duration: number`

      Seconds to hold the key down (maximum 30).

      minimum: 0, maximum: 30

    - `text: string`

      The key or chord to hold.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "hold_key"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Hover Config

- `BetaBrowserHoverConfig object`

  `hover`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Hover Input

- `BetaBrowserHoverInput object`

  Move the cursor to a coordinate or element without clicking.

  - `target: BetaBrowserClickTarget`

    Where to act: either a viewport coordinate or an element reference.

    - `BetaBrowserCoordinateTarget object`, described above
    - `BetaBrowserRefTarget object`, described above
  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Hover Tool Use Block

- `BetaBrowserHoverToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserHoverInput`

    Move the cursor to a coordinate or element without clicking.

    - `target: BetaBrowserClickTarget`

      Where to act: either a viewport coordinate or an element reference.

      - `BetaBrowserCoordinateTarget object`, described above
      - `BetaBrowserRefTarget object`, described above
    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "hover"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser JavaScript Exec Config

- `BetaBrowserJavaScriptExecConfig object`

  `javascript_exec`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser JavaScript Exec Input

- `BetaBrowserJavaScriptExecInput object`

  Execute JavaScript in the page context and return the value of the last
  expression. The code runs with access to the DOM, `window`, and page variables.
  Write the expression you want evaluated — do NOT use `return`.

  - `text: string`

    JavaScript to execute in the page context.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser JavaScript Exec Tool Use Block

- `BetaBrowserJavaScriptExecToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserJavaScriptExecInput`

    Execute JavaScript in the page context and return the value of the last
    expression. The code runs with access to the DOM, `window`, and page variables.
    Write the expression you want evaluated — do NOT use `return`.

    - `text: string`

      JavaScript to execute in the page context.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "javascript_exec"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Key Config

- `BetaBrowserKeyConfig object`

  `key`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Key Input

- `BetaBrowserKeyInput object`

  Press a key or key chord. Use "+" to combine modifiers with a key (e.g. "ctrl+a",
  "cmd+shift+p") and space to sequence presses (e.g. "Backspace Backspace Delete").
  Common names like "Return", "Tab", "Escape", "BackSpace" are supported.

  - `text: string`

    The key, chord, or space-separated sequence to press.

  - `repeat: optional number or null`

    Number of times to repeat. Default 1.

    minimum: 1, maximum: 100

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Key Tool Use Block

- `BetaBrowserKeyToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserKeyInput`

    Press a key or key chord. Use "+" to combine modifiers with a key (e.g. "ctrl+a",
    "cmd+shift+p") and space to sequence presses (e.g. "Backspace Backspace Delete").
    Common names like "Return", "Tab", "Escape", "BackSpace" are supported.

    - `text: string`

      The key, chord, or space-separated sequence to press.

    - `repeat: optional number or null`

      Number of times to repeat. Default 1.

      minimum: 1, maximum: 100

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "key"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Left Click Config

- `BetaBrowserLeftClickConfig object`

  `left_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Left Click Drag Config

- `BetaBrowserLeftClickDragConfig object`

  `left_click_drag`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Left Click Drag Input

- `BetaBrowserLeftClickDragInput object`

  Press at `from`, drag to `target`, release. Both must be coordinate targets.

  - `from: BetaBrowserCoordinateTarget`

    A point in the browser viewport, in viewport pixels (the same frame as a
    full-viewport screenshot).

    - `type: "coordinate"`
    - `x: number`

      Pixels from the left edge of the viewport.

      minimum: 0

    - `y: number`

      Pixels from the top edge of the viewport.

      minimum: 0

  - `target: BetaBrowserCoordinateTarget`

    A point in the browser viewport, in viewport pixels (the same frame as a
    full-viewport screenshot).

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Left Click Drag Tool Use Block

- `BetaBrowserLeftClickDragToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserLeftClickDragInput`

    Press at `from`, drag to `target`, release. Both must be coordinate targets.

    - `from: BetaBrowserCoordinateTarget`

      A point in the browser viewport, in viewport pixels (the same frame as a
      full-viewport screenshot).

      - `type: "coordinate"`
      - `x: number`

        Pixels from the left edge of the viewport.

        minimum: 0

      - `y: number`

        Pixels from the top edge of the viewport.

        minimum: 0

    - `target: BetaBrowserCoordinateTarget`

      A point in the browser viewport, in viewport pixels (the same frame as a
      full-viewport screenshot).

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "left_click_drag"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Left Click Input

- `BetaBrowserLeftClickInput object`

  Left-click at a viewport coordinate or on an element by reference.

  - `target: BetaBrowserClickTarget`

    Where to act: either a viewport coordinate or an element reference.

    - `BetaBrowserCoordinateTarget object`, described above
    - `BetaBrowserRefTarget object`, described above
  - `modifiers: optional string or null`

    Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Left Click Tool Use Block

- `BetaBrowserLeftClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserLeftClickInput`

    Left-click at a viewport coordinate or on an element by reference.

    - `target: BetaBrowserClickTarget`

      Where to act: either a viewport coordinate or an element reference.

      - `BetaBrowserCoordinateTarget object`, described above
      - `BetaBrowserRefTarget object`, described above
    - `modifiers: optional string or null`

      Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "left_click"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Left Mouse Down Config

- `BetaBrowserLeftMouseDownConfig object`

  `left_mouse_down`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Left Mouse Down Input

- `BetaBrowserLeftMouseDownInput object`

  Press and hold the left mouse button at a viewport coordinate. Pair with
  left_mouse_up to perform a custom drag.

  - `target: BetaBrowserCoordinateTarget`

    A point in the browser viewport, in viewport pixels (the same frame as a
    full-viewport screenshot).

    - `type: "coordinate"`
    - `x: number`

      Pixels from the left edge of the viewport.

      minimum: 0

    - `y: number`

      Pixels from the top edge of the viewport.

      minimum: 0

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Left Mouse Down Tool Use Block

- `BetaBrowserLeftMouseDownToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserLeftMouseDownInput`

    Press and hold the left mouse button at a viewport coordinate. Pair with
    left_mouse_up to perform a custom drag.

    - `target: BetaBrowserCoordinateTarget`

      A point in the browser viewport, in viewport pixels (the same frame as a
      full-viewport screenshot).

      - `type: "coordinate"`
      - `x: number`

        Pixels from the left edge of the viewport.

        minimum: 0

      - `y: number`

        Pixels from the top edge of the viewport.

        minimum: 0

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "left_mouse_down"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Left Mouse Up Config

- `BetaBrowserLeftMouseUpConfig object`

  `left_mouse_up`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Left Mouse Up Input

- `BetaBrowserLeftMouseUpInput object`

  Release the left mouse button at a viewport coordinate.

  - `target: BetaBrowserCoordinateTarget`

    A point in the browser viewport, in viewport pixels (the same frame as a
    full-viewport screenshot).

    - `type: "coordinate"`
    - `x: number`

      Pixels from the left edge of the viewport.

      minimum: 0

    - `y: number`

      Pixels from the top edge of the viewport.

      minimum: 0

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Left Mouse Up Tool Use Block

- `BetaBrowserLeftMouseUpToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserLeftMouseUpInput`

    Release the left mouse button at a viewport coordinate.

    - `target: BetaBrowserCoordinateTarget`

      A point in the browser viewport, in viewport pixels (the same frame as a
      full-viewport screenshot).

      - `type: "coordinate"`
      - `x: number`

        Pixels from the left edge of the viewport.

        minimum: 0

      - `y: number`

        Pixels from the top edge of the viewport.

        minimum: 0

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "left_mouse_up"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser List Tabs Config

- `BetaBrowserListTabsConfig object`

  `list_tabs`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser List Tabs Input

- `BetaBrowserListTabsInput object`

  List all open tabs with each tab's tab_id, title, and URL.

### Beta Browser List Tabs Tool Use Block

- `BetaBrowserListTabsToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserListTabsInput`

    List all open tabs with each tab's tab_id, title, and URL.

  - `name: "list_tabs"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Middle Click Config

- `BetaBrowserMiddleClickConfig object`

  `middle_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Middle Click Input

- `BetaBrowserMiddleClickInput object`

  Middle-click at a viewport coordinate or on an element by reference.

  - `target: BetaBrowserClickTarget`

    Where to act: either a viewport coordinate or an element reference.

    - `BetaBrowserCoordinateTarget object`, described above
    - `BetaBrowserRefTarget object`, described above
  - `modifiers: optional string or null`

    Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Middle Click Tool Use Block

- `BetaBrowserMiddleClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserMiddleClickInput`

    Middle-click at a viewport coordinate or on an element by reference.

    - `target: BetaBrowserClickTarget`

      Where to act: either a viewport coordinate or an element reference.

      - `BetaBrowserCoordinateTarget object`, described above
      - `BetaBrowserRefTarget object`, described above
    - `modifiers: optional string or null`

      Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "middle_click"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Mouse Move Config

- `BetaBrowserMouseMoveConfig object`

  `mouse_move`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Mouse Move Input

- `BetaBrowserMouseMoveInput object`

  Move the pointer to a viewport coordinate without clicking.

  - `target: BetaBrowserCoordinateTarget`

    A point in the browser viewport, in viewport pixels (the same frame as a
    full-viewport screenshot).

    - `type: "coordinate"`
    - `x: number`

      Pixels from the left edge of the viewport.

      minimum: 0

    - `y: number`

      Pixels from the top edge of the viewport.

      minimum: 0

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Mouse Move Tool Use Block

- `BetaBrowserMouseMoveToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserMouseMoveInput`

    Move the pointer to a viewport coordinate without clicking.

    - `target: BetaBrowserCoordinateTarget`

      A point in the browser viewport, in viewport pixels (the same frame as a
      full-viewport screenshot).

      - `type: "coordinate"`
      - `x: number`

        Pixels from the left edge of the viewport.

        minimum: 0

      - `y: number`

        Pixels from the top edge of the viewport.

        minimum: 0

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "mouse_move"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Navigate Config

- `BetaBrowserNavigateConfig object`

  `navigate`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Navigate Input

- `BetaBrowserNavigateInput object`

  Navigate to a URL, or go back/forward/reload in history. The protocol may be
  omitted (defaults to https://).

  - `url: string`

    The URL to navigate to, or "back" / "forward" / "reload" for history navigation.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Navigate Tool Use Block

- `BetaBrowserNavigateToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserNavigateInput`

    Navigate to a URL, or go back/forward/reload in history. The protocol may be
    omitted (defaults to https://).

    - `url: string`

      The URL to navigate to, or "back" / "forward" / "reload" for history navigation.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "navigate"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser New Tab Config

- `BetaBrowserNewTabConfig object`

  `new_tab`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser New Tab Input

- `BetaBrowserNewTabInput object`

  Open a new empty tab and return its tab_id.

### Beta Browser New Tab Tool Use Block

- `BetaBrowserNewTabToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserNewTabInput`

    Open a new empty tab and return its tab_id.

  - `name: "new_tab"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Read Console Config

- `BetaBrowserReadConsoleConfig object`

  `read_console`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Read Console Input

- `BetaBrowserReadConsoleInput object`

  Return console output (log entries, errors, warnings) accumulated since the
  driver attached to the tab and since the last read, one line per entry. An empty
  result does not mean no traffic for a tab that predates attach.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Read Console Tool Use Block

- `BetaBrowserReadConsoleToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserReadConsoleInput`

    Return console output (log entries, errors, warnings) accumulated since the
    driver attached to the tab and since the last read, one line per entry. An empty
    result does not mean no traffic for a tab that predates attach.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "read_console"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Read Network Config

- `BetaBrowserReadNetworkConfig object`

  `read_network`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Read Network Input

- `BetaBrowserReadNetworkInput object`

  Return the network requests (method, URL, status, MIME type, timing) recorded
  since the driver attached to the tab and since the last read, one line per entry.
  An empty result does not mean no traffic for a tab that predates attach.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Read Network Tool Use Block

- `BetaBrowserReadNetworkToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserReadNetworkInput`

    Return the network requests (method, URL, status, MIME type, timing) recorded
    since the driver attached to the tab and since the last read, one line per entry.
    An empty result does not mean no traffic for a tab that predates attach.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "read_network"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Read Page Config

- `BetaBrowserReadPageConfig object`

  `read_page`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Read Page Filter

- `BetaBrowserReadPageFilter = "all" or "interactive"`
  - `"all"`
  - `"interactive"`

### Beta Browser Read Page Input

- `BetaBrowserReadPageInput object`

  Return a structured accessibility tree of the page (or the subtree rooted at
  `ref`), with element references like [ref_7] that can be used as targets on later
  actions. Output is capped at 50,000 characters — narrow with `ref` or a smaller
  `depth` when exceeded.

  - `depth: optional number or null`

    Maximum tree depth. Default 15.

    minimum: 1

  - `filter: optional BetaBrowserReadPageFilter or null`

    Which elements to include. Omitted: every visible element. "interactive": interactive elements only. "all": additionally includes off-viewport elements.

    - `"all"`
    - `"interactive"`
  - `ref: optional string or null`

    Element reference to read a subtree from. Omit to read from the page root.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Read Page Tool Use Block

- `BetaBrowserReadPageToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserReadPageInput`

    Return a structured accessibility tree of the page (or the subtree rooted at
    `ref`), with element references like [ref_7] that can be used as targets on later
    actions. Output is capped at 50,000 characters — narrow with `ref` or a smaller
    `depth` when exceeded.

    - `depth: optional number or null`

      Maximum tree depth. Default 15.

      minimum: 1

    - `filter: optional BetaBrowserReadPageFilter or null`

      Which elements to include. Omitted: every visible element. "interactive": interactive elements only. "all": additionally includes off-viewport elements.

      - `"all"`
      - `"interactive"`
    - `ref: optional string or null`

      Element reference to read a subtree from. Omit to read from the page root.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "read_page"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Ref Target

- `BetaBrowserRefTarget object`, described above

### Beta Browser Right Click Config

- `BetaBrowserRightClickConfig object`

  `right_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Right Click Input

- `BetaBrowserRightClickInput object`

  Right-click at a viewport coordinate or on an element by reference.

  - `target: BetaBrowserClickTarget`

    Where to act: either a viewport coordinate or an element reference.

    - `BetaBrowserCoordinateTarget object`, described above
    - `BetaBrowserRefTarget object`, described above
  - `modifiers: optional string or null`

    Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Right Click Tool Use Block

- `BetaBrowserRightClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserRightClickInput`

    Right-click at a viewport coordinate or on an element by reference.

    - `target: BetaBrowserClickTarget`

      Where to act: either a viewport coordinate or an element reference.

      - `BetaBrowserCoordinateTarget object`, described above
      - `BetaBrowserRefTarget object`, described above
    - `modifiers: optional string or null`

      Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "right_click"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Screenshot Config

- `BetaBrowserScreenshotConfig object`

  `screenshot`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Screenshot Input

- `BetaBrowserScreenshotInput object`

  Capture the current browser viewport.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Screenshot Tool Use Block

- `BetaBrowserScreenshotToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserScreenshotInput`

    Capture the current browser viewport.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "screenshot"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Scroll Config

- `BetaBrowserScrollConfig object`

  `scroll`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Scroll Direction

- `BetaBrowserScrollDirection = "up" or "down" or "left" or "right"`
  - `"up"`
  - `"down"`
  - `"left"`
  - `"right"`

### Beta Browser Scroll Input

- `BetaBrowserScrollInput object`

  Scroll at a viewport position. `target` must be a coordinate target.

  - `scroll_direction: BetaBrowserScrollDirection`
    - `"up"`
    - `"down"`
    - `"left"`
    - `"right"`
  - `target: BetaBrowserCoordinateTarget`

    A point in the browser viewport, in viewport pixels (the same frame as a
    full-viewport screenshot).

    - `type: "coordinate"`
    - `x: number`

      Pixels from the left edge of the viewport.

      minimum: 0

    - `y: number`

      Pixels from the top edge of the viewport.

      minimum: 0

  - `scroll_amount: optional number or null`

    Scroll-wheel notches (1–10). Default 3.

    minimum: 1, maximum: 10

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Scroll To Config

- `BetaBrowserScrollToConfig object`

  `scroll_to`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Scroll To Input

- `BetaBrowserScrollToInput object`

  Scroll an element into view.

  - `target: BetaBrowserRefTarget`

    An element on the page, identified by a reference from a prior `read_page` or
    `find` result. References are scoped to the tab that produced them and become
    stale after navigation or a major re-render.

    - `type: "ref"`
    - `ref: string`

      An element reference (e.g. "ref_7") returned by a prior `read_page` or `find` result.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Scroll To Tool Use Block

- `BetaBrowserScrollToToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserScrollToInput`

    Scroll an element into view.

    - `target: BetaBrowserRefTarget`

      An element on the page, identified by a reference from a prior `read_page` or
      `find` result. References are scoped to the tab that produced them and become
      stale after navigation or a major re-render.

      - `type: "ref"`
      - `ref: string`

        An element reference (e.g. "ref_7") returned by a prior `read_page` or `find` result.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "scroll_to"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Scroll Tool Use Block

- `BetaBrowserScrollToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserScrollInput`

    Scroll at a viewport position. `target` must be a coordinate target.

    - `scroll_direction: BetaBrowserScrollDirection`
      - `"up"`
      - `"down"`
      - `"left"`
      - `"right"`
    - `target: BetaBrowserCoordinateTarget`

      A point in the browser viewport, in viewport pixels (the same frame as a
      full-viewport screenshot).

      - `type: "coordinate"`
      - `x: number`

        Pixels from the left edge of the viewport.

        minimum: 0

      - `y: number`

        Pixels from the top edge of the viewport.

        minimum: 0

    - `scroll_amount: optional number or null`

      Scroll-wheel notches (1–10). Default 3.

      minimum: 1, maximum: 10

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "scroll"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser State Block Param

- `BetaBrowserStateBlockParam object`

  The caller's browser state after a browser toolset member call —
  the full inventory of open tabs, which tab is active, and any side
  effects (tabs opened, download state changes) the call produced.

  At most one per `tool_result`, only on a non-error result answering a
  browser toolset member `tool_use`. The server renders the
  model-visible text from it; the model never sees the raw fields.

  - `type: "browser_state"`
  - `tabs: array of BetaBrowserStateTabEntry`

    All tabs open in the browser after this call — the full inventory, not a delta. May be empty. Whenever non-empty, exactly one entry carries `active: true`.

    maxItems: 100

    - `tab_id: string`

      The caller-assigned identifier for this tab, unique within the inventory.

      minLength: 1, maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

    - `title: string`

      The title of the page the tab is showing. May be empty.

      maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

    - `url: string`

      The URL of the page the tab is showing. May be empty.

      maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

    - `active: optional boolean`

      Whether this tab is the active tab after this call. Whenever `tabs` is non-empty, exactly one entry is marked `active: true`.

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `state_changes: optional array of BetaBrowserStateChange or null`

    Tabs opened and download state changes during this call. "Nothing to report" is expressed by omitting the field, never by an empty list.

    minItems: 1, maxItems: 200

    - `BetaBrowserStateChangeTabOpened object`, described above
    - `BetaBrowserStateChangeDownloadStarted object`, described above
    - `BetaBrowserStateChangeDownloadCompleted object`, described above
    - `BetaBrowserStateChangeDownloadFailed object`, described above

### Beta Browser State Change

- `BetaBrowserStateChange = BetaBrowserStateChangeTabOpened or BetaBrowserStateChangeDownloadStarted or BetaBrowserStateChangeDownloadCompleted or BetaBrowserStateChangeDownloadFailed`
  - `BetaBrowserStateChangeTabOpened object`, described above
  - `BetaBrowserStateChangeDownloadStarted object`, described above
  - `BetaBrowserStateChangeDownloadCompleted object`, described above
  - `BetaBrowserStateChangeDownloadFailed object`, described above

### Beta Browser State Change Download Completed

- `BetaBrowserStateChangeDownloadCompleted object`, described above

### Beta Browser State Change Download Failed

- `BetaBrowserStateChangeDownloadFailed object`, described above

### Beta Browser State Change Download Started

- `BetaBrowserStateChangeDownloadStarted object`, described above

### Beta Browser State Change Tab Opened

- `BetaBrowserStateChangeTabOpened object`, described above

### Beta Browser State Tab Entry

- `BetaBrowserStateTabEntry object`

  One open browser tab reported in a `browser_state` block's `tabs`
  inventory.

  `tab_id` is the caller-assigned identifier for the tab; `title` and
  `url` describe the page the tab is currently showing and may be empty
  strings (a blank tab legitimately has both empty). `active` marks the
  tab that is active after this call; whenever `tabs` is non-empty,
  exactly one entry is marked.

  - `tab_id: string`

    The caller-assigned identifier for this tab, unique within the inventory.

    minLength: 1, maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

  - `title: string`

    The title of the page the tab is showing. May be empty.

    maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

  - `url: string`

    The URL of the page the tab is showing. May be empty.

    maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

  - `active: optional boolean`

    Whether this tab is the active tab after this call. Whenever `tabs` is non-empty, exactly one entry is marked `active: true`.

### Beta Browser Switch Tab Config

- `BetaBrowserSwitchTabConfig object`

  `switch_tab`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Switch Tab Input

- `BetaBrowserSwitchTabInput object`

  Make the tab with the given tab_id the active tab — the tab that actions without
  a tab_id apply to.

  - `tab_id: string`

    The tab to switch to.

### Beta Browser Switch Tab Tool Use Block

- `BetaBrowserSwitchTabToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserSwitchTabInput`

    Make the tab with the given tab_id the active tab — the tab that actions without
    a tab_id apply to.

    - `tab_id: string`

      The tab to switch to.

  - `name: "switch_tab"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Tool Use Block

- `BetaBrowserToolUseBlock = BetaBrowserNavigateToolUseBlock or BetaBrowserListTabsToolUseBlock or BetaBrowserNewTabToolUseBlock or 28 more`
  - `BetaBrowserNavigateToolUseBlock object`, described above
  - `BetaBrowserListTabsToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserListTabsInput`

      List all open tabs with each tab's tab_id, title, and URL.

    - `name: "list_tabs"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserNewTabToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserNewTabInput`

      Open a new empty tab and return its tab_id.

    - `name: "new_tab"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserSwitchTabToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserSwitchTabInput`

      Make the tab with the given tab_id the active tab — the tab that actions without
      a tab_id apply to.

      - `tab_id: string`

        The tab to switch to.

    - `name: "switch_tab"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserCloseTabToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserCloseTabInput`

      Close the tab with the given tab_id.

      - `tab_id: string`

        The tab to close.

    - `name: "close_tab"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserReadPageToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserReadPageInput`

      Return a structured accessibility tree of the page (or the subtree rooted at
      `ref`), with element references like [ref_7] that can be used as targets on later
      actions. Output is capped at 50,000 characters — narrow with `ref` or a smaller
      `depth` when exceeded.

      - `depth: optional number or null`

        Maximum tree depth. Default 15.

        minimum: 1

      - `filter: optional BetaBrowserReadPageFilter or null`

        Which elements to include. Omitted: every visible element. "interactive": interactive elements only. "all": additionally includes off-viewport elements.

        - `"all"`
        - `"interactive"`
      - `ref: optional string or null`

        Element reference to read a subtree from. Omit to read from the page root.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "read_page"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserGetPageTextToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserGetPageTextInput`

      Return the page's visible text content as plain text, prioritizing article
      content. Suited to articles, documentation, and other text-heavy pages.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "get_page_text"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserReadConsoleToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserReadConsoleInput`

      Return console output (log entries, errors, warnings) accumulated since the
      driver attached to the tab and since the last read, one line per entry. An empty
      result does not mean no traffic for a tab that predates attach.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "read_console"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserReadNetworkToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserReadNetworkInput`

      Return the network requests (method, URL, status, MIME type, timing) recorded
      since the driver attached to the tab and since the last read, one line per entry.
      An empty result does not mean no traffic for a tab that predates attach.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "read_network"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserFindToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserFindInput`

      Find elements matching a natural-language description (e.g. "search bar", "add to
      cart button") and return up to 20 matches with element references.

      - `query: string`

        Natural-language description of the element(s) to find.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "find"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserFormInputToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserFormInputInput`

      Set the value of a form element (input, textarea, select, checkbox). Use a
      boolean for checkboxes, an option value or text for selects.

      - `target: BetaBrowserRefTarget`

        An element on the page, identified by a reference from a prior `read_page` or
        `find` result. References are scoped to the tab that produced them and become
        stale after navigation or a major re-render.

        - `type: "ref"`
        - `ref: string`

          An element reference (e.g. "ref_7") returned by a prior `read_page` or `find` result.

      - `value: BetaBrowserFormInputValue`

        The value to set.

        - `string`
        - `number`
        - `boolean`
      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "form_input"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserFileUploadToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserFileUploadInput`

      Set the value of a file-input element to one or more files. The target must be an
      element reference; at least one of paths or document_ids is required.

      - `target: BetaBrowserRefTarget`

        An element on the page, identified by a reference from a prior `read_page` or
        `find` result. References are scoped to the tab that produced them and become
        stale after navigation or a major re-render.

      - `document_ids: optional array of string or null`

        References to files the harness has staged, for deployments where the browser executor cannot read the caller's filesystem.

        minItems: 1

      - `paths: optional array of string or null`

        File paths on the browser executor's filesystem.

        minItems: 1

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "file_upload"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserScrollToToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserScrollToInput`

      Scroll an element into view.

      - `target: BetaBrowserRefTarget`

        An element on the page, identified by a reference from a prior `read_page` or
        `find` result. References are scoped to the tab that produced them and become
        stale after navigation or a major re-render.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "scroll_to"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserScreenshotToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserScreenshotInput`

      Capture the current browser viewport.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "screenshot"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserZoomToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserZoomInput`

      Return a cropped screenshot of the given viewport region, scaled up for closer
      inspection — useful for small icons, buttons, or text. Coordinates are in the
      same viewport-pixel space as a full screenshot.

      - `region: array of number`

        [x0, y0, x1, y1] in viewport pixels.

        minItems: 4, maxItems: 4

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "zoom"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserLeftClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserLeftClickInput`

      Left-click at a viewport coordinate or on an element by reference.

      - `target: BetaBrowserClickTarget`

        Where to act: either a viewport coordinate or an element reference.

        - `BetaBrowserCoordinateTarget object`, described above
        - `BetaBrowserRefTarget object`

          An element on the page, identified by a reference from a prior `read_page` or
          `find` result. References are scoped to the tab that produced them and become
          stale after navigation or a major re-render.

      - `modifiers: optional string or null`

        Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "left_click"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserRightClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserRightClickInput`

      Right-click at a viewport coordinate or on an element by reference.

      - `target: BetaBrowserClickTarget`

        Where to act: either a viewport coordinate or an element reference.

      - `modifiers: optional string or null`

        Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "right_click"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserMiddleClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserMiddleClickInput`

      Middle-click at a viewport coordinate or on an element by reference.

      - `target: BetaBrowserClickTarget`

        Where to act: either a viewport coordinate or an element reference.

      - `modifiers: optional string or null`

        Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "middle_click"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserDoubleClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserDoubleClickInput`

      Double left-click at a viewport coordinate or on an element by reference.

      - `target: BetaBrowserClickTarget`

        Where to act: either a viewport coordinate or an element reference.

      - `modifiers: optional string or null`

        Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "double_click"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserTripleClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserTripleClickInput`

      Triple left-click at a viewport coordinate or on an element by reference
      (typically selects a line or paragraph).

      - `target: BetaBrowserClickTarget`

        Where to act: either a viewport coordinate or an element reference.

      - `modifiers: optional string or null`

        Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "triple_click"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserHoverToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserHoverInput`

      Move the cursor to a coordinate or element without clicking.

      - `target: BetaBrowserClickTarget`

        Where to act: either a viewport coordinate or an element reference.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "hover"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserLeftClickDragToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserLeftClickDragInput`

      Press at `from`, drag to `target`, release. Both must be coordinate targets.

      - `from: BetaBrowserCoordinateTarget`

        A point in the browser viewport, in viewport pixels (the same frame as a
        full-viewport screenshot).

      - `target: BetaBrowserCoordinateTarget`

        A point in the browser viewport, in viewport pixels (the same frame as a
        full-viewport screenshot).

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "left_click_drag"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserLeftMouseDownToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserLeftMouseDownInput`

      Press and hold the left mouse button at a viewport coordinate. Pair with
      left_mouse_up to perform a custom drag.

      - `target: BetaBrowserCoordinateTarget`

        A point in the browser viewport, in viewport pixels (the same frame as a
        full-viewport screenshot).

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "left_mouse_down"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserLeftMouseUpToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserLeftMouseUpInput`

      Release the left mouse button at a viewport coordinate.

      - `target: BetaBrowserCoordinateTarget`

        A point in the browser viewport, in viewport pixels (the same frame as a
        full-viewport screenshot).

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "left_mouse_up"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserMouseMoveToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserMouseMoveInput`

      Move the pointer to a viewport coordinate without clicking.

      - `target: BetaBrowserCoordinateTarget`

        A point in the browser viewport, in viewport pixels (the same frame as a
        full-viewport screenshot).

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "mouse_move"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserScrollToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserScrollInput`

      Scroll at a viewport position. `target` must be a coordinate target.

      - `scroll_direction: BetaBrowserScrollDirection`
        - `"up"`
        - `"down"`
        - `"left"`
        - `"right"`
      - `target: BetaBrowserCoordinateTarget`

        A point in the browser viewport, in viewport pixels (the same frame as a
        full-viewport screenshot).

      - `scroll_amount: optional number or null`

        Scroll-wheel notches (1–10). Default 3.

        minimum: 1, maximum: 10

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "scroll"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserTypeToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserTypeInput`

      Type a literal string at the current focus.

      - `text: string`

        The text to type.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "type"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserKeyToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserKeyInput`

      Press a key or key chord. Use "+" to combine modifiers with a key (e.g. "ctrl+a",
      "cmd+shift+p") and space to sequence presses (e.g. "Backspace Backspace Delete").
      Common names like "Return", "Tab", "Escape", "BackSpace" are supported.

      - `text: string`

        The key, chord, or space-separated sequence to press.

      - `repeat: optional number or null`

        Number of times to repeat. Default 1.

        minimum: 1, maximum: 100

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "key"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserHoldKeyToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserHoldKeyInput`

      Hold a key or key chord down for a duration, then release it. Uses the same key
      names and "+" chord syntax as the key action.

      - `duration: number`

        Seconds to hold the key down (maximum 30).

        minimum: 0, maximum: 30

      - `text: string`

        The key or chord to hold.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "hold_key"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserWaitToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserWaitInput`

      Pause for the given duration.

      - `duration: number`

        Seconds to wait (maximum 30).

        minimum: 0, maximum: 30

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "wait"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaBrowserJavaScriptExecToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaBrowserJavaScriptExecInput`

      Execute JavaScript in the page context and return the value of the last
      expression. The code runs with access to the DOM, `window`, and page variables.
      Write the expression you want evaluated — do NOT use `return`.

      - `text: string`

        JavaScript to execute in the page context.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "javascript_exec"`
    - `toolset_name: "browser"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

### Beta Browser Toolset 20260801

- `BetaBrowserToolset20260801 object`

  The browser toolset: a single `tools[]` entry (carrying no
  `name`) that declares the browser tool family. The model is served
  the family's tool with any members disabled via `configs` removed
  from its schema.

  - `type: "browser_toolset_20260801"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `configs: optional BetaBrowserToolsetConfigs or null`

    Sparse per-member overrides, keyed by member name. Absent, null, and {} are equivalent; a member's defaults apply wherever its key is absent.

    - `type: optional BetaBrowserTypeConfig or null`

      `type`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `close_tab: optional BetaBrowserCloseTabConfig or null`

      `close_tab`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `double_click: optional BetaBrowserDoubleClickConfig or null`

      `double_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `file_upload: optional BetaBrowserFileUploadConfig or null`

      `file_upload`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `find: optional BetaBrowserFindConfig or null`

      `find`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `form_input: optional BetaBrowserFormInputConfig or null`

      `form_input`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `get_page_text: optional BetaBrowserGetPageTextConfig or null`

      `get_page_text`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `hold_key: optional BetaBrowserHoldKeyConfig or null`

      `hold_key`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `hover: optional BetaBrowserHoverConfig or null`

      `hover`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `javascript_exec: optional BetaBrowserJavaScriptExecConfig or null`

      `javascript_exec`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `key: optional BetaBrowserKeyConfig or null`

      `key`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `left_click: optional BetaBrowserLeftClickConfig or null`

      `left_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `left_click_drag: optional BetaBrowserLeftClickDragConfig or null`

      `left_click_drag`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `left_mouse_down: optional BetaBrowserLeftMouseDownConfig or null`

      `left_mouse_down`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `left_mouse_up: optional BetaBrowserLeftMouseUpConfig or null`

      `left_mouse_up`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `list_tabs: optional BetaBrowserListTabsConfig or null`

      `list_tabs`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `middle_click: optional BetaBrowserMiddleClickConfig or null`

      `middle_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `mouse_move: optional BetaBrowserMouseMoveConfig or null`

      `mouse_move`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `navigate: optional BetaBrowserNavigateConfig or null`

      `navigate`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `new_tab: optional BetaBrowserNewTabConfig or null`

      `new_tab`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `read_console: optional BetaBrowserReadConsoleConfig or null`

      `read_console`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `read_network: optional BetaBrowserReadNetworkConfig or null`

      `read_network`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `read_page: optional BetaBrowserReadPageConfig or null`

      `read_page`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `right_click: optional BetaBrowserRightClickConfig or null`

      `right_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `screenshot: optional BetaBrowserScreenshotConfig or null`

      `screenshot`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `scroll: optional BetaBrowserScrollConfig or null`

      `scroll`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `scroll_to: optional BetaBrowserScrollToConfig or null`

      `scroll_to`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `switch_tab: optional BetaBrowserSwitchTabConfig or null`

      `switch_tab`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `triple_click: optional BetaBrowserTripleClickConfig or null`

      `triple_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `wait: optional BetaBrowserWaitConfig or null`

      `wait`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `zoom: optional BetaBrowserZoomConfig or null`

      `zoom`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Toolset Configs

- `BetaBrowserToolsetConfigs object`

  Per-member configuration for `browser_toolset_20260801`: one
  optional field per member tool, keyed by the member name — the same
  name the member's `tool_use` blocks carry. Every member is an
  accepted key, and a member's defaults apply wherever its key is
  absent. Unknown keys are rejected: the field set is this toolset
  version's complete member set.

  - `type: optional BetaBrowserTypeConfig or null`

    `type`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `close_tab: optional BetaBrowserCloseTabConfig or null`

    `close_tab`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `double_click: optional BetaBrowserDoubleClickConfig or null`

    `double_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `file_upload: optional BetaBrowserFileUploadConfig or null`

    `file_upload`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `find: optional BetaBrowserFindConfig or null`

    `find`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `form_input: optional BetaBrowserFormInputConfig or null`

    `form_input`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `get_page_text: optional BetaBrowserGetPageTextConfig or null`

    `get_page_text`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `hold_key: optional BetaBrowserHoldKeyConfig or null`

    `hold_key`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `hover: optional BetaBrowserHoverConfig or null`

    `hover`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `javascript_exec: optional BetaBrowserJavaScriptExecConfig or null`

    `javascript_exec`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `key: optional BetaBrowserKeyConfig or null`

    `key`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `left_click: optional BetaBrowserLeftClickConfig or null`

    `left_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `left_click_drag: optional BetaBrowserLeftClickDragConfig or null`

    `left_click_drag`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `left_mouse_down: optional BetaBrowserLeftMouseDownConfig or null`

    `left_mouse_down`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `left_mouse_up: optional BetaBrowserLeftMouseUpConfig or null`

    `left_mouse_up`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `list_tabs: optional BetaBrowserListTabsConfig or null`

    `list_tabs`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `middle_click: optional BetaBrowserMiddleClickConfig or null`

    `middle_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `mouse_move: optional BetaBrowserMouseMoveConfig or null`

    `mouse_move`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `navigate: optional BetaBrowserNavigateConfig or null`

    `navigate`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `new_tab: optional BetaBrowserNewTabConfig or null`

    `new_tab`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `read_console: optional BetaBrowserReadConsoleConfig or null`

    `read_console`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `read_network: optional BetaBrowserReadNetworkConfig or null`

    `read_network`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `read_page: optional BetaBrowserReadPageConfig or null`

    `read_page`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `right_click: optional BetaBrowserRightClickConfig or null`

    `right_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `screenshot: optional BetaBrowserScreenshotConfig or null`

    `screenshot`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `scroll: optional BetaBrowserScrollConfig or null`

    `scroll`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `scroll_to: optional BetaBrowserScrollToConfig or null`

    `scroll_to`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `switch_tab: optional BetaBrowserSwitchTabConfig or null`

    `switch_tab`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `triple_click: optional BetaBrowserTripleClickConfig or null`

    `triple_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `wait: optional BetaBrowserWaitConfig or null`

    `wait`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `zoom: optional BetaBrowserZoomConfig or null`

    `zoom`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Triple Click Config

- `BetaBrowserTripleClickConfig object`

  `triple_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Triple Click Input

- `BetaBrowserTripleClickInput object`

  Triple left-click at a viewport coordinate or on an element by reference
  (typically selects a line or paragraph).

  - `target: BetaBrowserClickTarget`

    Where to act: either a viewport coordinate or an element reference.

    - `BetaBrowserCoordinateTarget object`, described above
    - `BetaBrowserRefTarget object`, described above
  - `modifiers: optional string or null`

    Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Triple Click Tool Use Block

- `BetaBrowserTripleClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserTripleClickInput`

    Triple left-click at a viewport coordinate or on an element by reference
    (typically selects a line or paragraph).

    - `target: BetaBrowserClickTarget`

      Where to act: either a viewport coordinate or an element reference.

      - `BetaBrowserCoordinateTarget object`, described above
      - `BetaBrowserRefTarget object`, described above
    - `modifiers: optional string or null`

      Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "triple_click"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Type Config

- `BetaBrowserTypeConfig object`

  `type`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Type Input

- `BetaBrowserTypeInput object`

  Type a literal string at the current focus.

  - `text: string`

    The text to type.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Type Tool Use Block

- `BetaBrowserTypeToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserTypeInput`

    Type a literal string at the current focus.

    - `text: string`

      The text to type.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "type"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Wait Config

- `BetaBrowserWaitConfig object`

  `wait`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Wait Input

- `BetaBrowserWaitInput object`

  Pause for the given duration.

  - `duration: number`

    Seconds to wait (maximum 30).

    minimum: 0, maximum: 30

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Wait Tool Use Block

- `BetaBrowserWaitToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserWaitInput`

    Pause for the given duration.

    - `duration: number`

      Seconds to wait (maximum 30).

      minimum: 0, maximum: 30

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "wait"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Browser Zoom Config

- `BetaBrowserZoomConfig object`

  `zoom`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Browser Zoom Input

- `BetaBrowserZoomInput object`

  Return a cropped screenshot of the given viewport region, scaled up for closer
  inspection — useful for small icons, buttons, or text. Coordinates are in the
  same viewport-pixel space as a full screenshot.

  - `region: array of number`

    [x0, y0, x1, y1] in viewport pixels.

    minItems: 4, maxItems: 4

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Beta Browser Zoom Tool Use Block

- `BetaBrowserZoomToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaBrowserZoomInput`

    Return a cropped screenshot of the given viewport region, scaled up for closer
    inspection — useful for small icons, buttons, or text. Coordinates are in the
    same viewport-pixel space as a full screenshot.

    - `region: array of number`

      [x0, y0, x1, y1] in viewport pixels.

      minItems: 4, maxItems: 4

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "zoom"`
  - `toolset_name: "browser"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Cache Control Ephemeral

- `BetaCacheControlEphemeral object`
  - `type: "ephemeral"`
  - `ttl: optional "5m" or "1h"`

    The time-to-live for the cache control breakpoint.

    This may be one the following values:

    - `5m`: 5 minutes
    - `1h`: 1 hour

    Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

    - `"5m"`
    - `"1h"`

### Beta Cache Creation

- `BetaCacheCreation object`
  - `ephemeral_1h_input_tokens: number`

    The number of input tokens used to create the 1 hour cache entry.

    default: 0, minimum: 0

  - `ephemeral_5m_input_tokens: number`

    The number of input tokens used to create the 5 minute cache entry.

    default: 0, minimum: 0

### Beta Cache Miss Messages Changed

- `BetaCacheMissMessagesChanged object`

  A `cache_miss_reason` for a request whose `messages` differ from the previous request's in an earlier entry, instead of only having entries appended. The `model`, `system`, and `tools` match.

  See the [cache diagnostics guide](../../api-guides/build-with-claude/cache-diagnostics.md#cache-miss-reason-types) to learn what to change for each reason.

  - `type: "messages_changed"`

    default: messages_changed

  - `cache_missed_input_tokens: number`

    Approximate number of input tokens that would have been read from cache had the prefix matched the previous request.

### Beta Cache Miss Model Changed

- `BetaCacheMissModelChanged object`

  A `cache_miss_reason` for a request whose `model` or `speed` differs from the previous request's.

  See the [cache diagnostics guide](../../api-guides/build-with-claude/cache-diagnostics.md#cache-miss-reason-types) to learn what to change for each reason.

  - `type: "model_changed"`

    default: model_changed

  - `cache_missed_input_tokens: number`

    Approximate number of input tokens that would have been read from cache had the prefix matched the previous request.

### Beta Cache Miss Previous Message Not Found

- `BetaCacheMissPreviousMessageNotFound object`

  A `cache_miss_reason` for when the API doesn't have a stored record of the request that `diagnostics.previous_message_id` references.

  This doesn't mean that this request changed.

  See the [cache diagnostics guide](../../api-guides/build-with-claude/cache-diagnostics.md#cache-miss-reason-types) to learn what to change for each reason.

  - `type: "previous_message_not_found"`

    default: previous_message_not_found

### Beta Cache Miss Reason

- `BetaCacheMissReason = BetaCacheMissModelChanged or BetaCacheMissSystemChanged or BetaCacheMissToolsChanged or 3 more`
  - `BetaCacheMissModelChanged object`, described above
  - `BetaCacheMissSystemChanged object`

    A `cache_miss_reason` for a request whose `system` differs from the previous request's.

    See the [cache diagnostics guide](../../api-guides/build-with-claude/cache-diagnostics.md#cache-miss-reason-types) to learn what to change for each reason.

    - `type: "system_changed"`

      default: system_changed

    - `cache_missed_input_tokens: number`

      Approximate number of input tokens that would have been read from cache had the prefix matched the previous request.

  - `BetaCacheMissToolsChanged object`

    A `cache_miss_reason` for a request whose `tools` differ from the previous request's, for example because tools were added, removed, or reordered.

    See the [cache diagnostics guide](../../api-guides/build-with-claude/cache-diagnostics.md#cache-miss-reason-types) to learn what to change for each reason.

    - `type: "tools_changed"`

      default: tools_changed

    - `cache_missed_input_tokens: number`

      Approximate number of input tokens that would have been read from cache had the prefix matched the previous request.

  - `BetaCacheMissMessagesChanged object`, described above
  - `BetaCacheMissPreviousMessageNotFound object`, described above
  - `BetaCacheMissUnavailable object`

    A `cache_miss_reason` for when the API can't give a diagnosis. The request itself was processed normally.

    This includes a request whose `model`, `system`, and `tools` match the previous request's but whose other prompt-affecting parameters, such as `thinking` or `tool_choice`, differ.

    See the [cache diagnostics guide](../../api-guides/build-with-claude/cache-diagnostics.md#cache-miss-reason-types) to learn what to change for each reason.

    - `type: "unavailable"`

      default: unavailable

### Beta Cache Miss System Changed

- `BetaCacheMissSystemChanged object`, described above

### Beta Cache Miss Tools Changed

- `BetaCacheMissToolsChanged object`, described above

### Beta Cache Miss Unavailable

- `BetaCacheMissUnavailable object`, described above

### Beta Citation Char Location

- `BetaCitationCharLocation object`
  - `type: "char_location"`

    default: char_location

  - `cited_text: string`
  - `document_index: number`

    minimum: 0

  - `document_title: string or null`
  - `end_char_index: number`
  - `file_id: string or null`
  - `start_char_index: number`

    minimum: 0

### Beta Citation Char Location Param

- `BetaCitationCharLocationParam object`, described above

### Beta Citation Config

- `BetaCitationConfig object`
  - `enabled: boolean`

    default: false

### Beta Citation Content Block Location

- `BetaCitationContentBlockLocation object`
  - `type: "content_block_location"`

    default: content_block_location

  - `cited_text: string`

    The full text of the cited block range, concatenated.

    Always equals the contents of `content[start_block_index:end_block_index]` joined together. The text block is the minimal citable unit; this field is never a substring of a single block. Not counted toward output tokens, and not counted toward input tokens when sent back in subsequent turns.

  - `document_index: number`

    minimum: 0

  - `document_title: string or null`
  - `end_block_index: number`

    Exclusive 0-based end index of the cited block range in the source's `content` array.

    Always greater than `start_block_index`; a single-block citation has `end_block_index = start_block_index + 1`.

  - `file_id: string or null`
  - `start_block_index: number`

    0-based index of the first cited block in the source's `content` array.

    minimum: 0

### Beta Citation Content Block Location Param

- `BetaCitationContentBlockLocationParam object`, described above

### Beta Citation Page Location

- `BetaCitationPageLocation object`
  - `type: "page_location"`

    default: page_location

  - `cited_text: string`
  - `document_index: number`

    minimum: 0

  - `document_title: string or null`
  - `end_page_number: number`
  - `file_id: string or null`
  - `start_page_number: number`

    minimum: 1

### Beta Citation Page Location Param

- `BetaCitationPageLocationParam object`, described above

### Beta Citation Search Result Location

- `BetaCitationSearchResultLocation object`
  - `type: "search_result_location"`

    default: search_result_location

  - `cited_text: string`

    The full text of the cited block range, concatenated.

    Always equals the contents of `content[start_block_index:end_block_index]` joined together. The text block is the minimal citable unit; this field is never a substring of a single block. Not counted toward output tokens, and not counted toward input tokens when sent back in subsequent turns.

  - `end_block_index: number`

    Exclusive 0-based end index of the cited block range in the source's `content` array.

    Always greater than `start_block_index`; a single-block citation has `end_block_index = start_block_index + 1`.

  - `search_result_index: number`

    0-based index of the cited search result among all `search_result` content blocks in the request, in the order they appear across messages and tool results.

    Counted separately from `document_index`; server-side web search results are not included in this count.

    minimum: 0

  - `source: string`
  - `start_block_index: number`

    0-based index of the first cited block in the source's `content` array.

    minimum: 0

  - `title: string or null`

### Beta Citation Search Result Location Param

- `BetaCitationSearchResultLocationParam object`, described above

### Beta Citation Web Search Result Location Param

- `BetaCitationWebSearchResultLocationParam object`, described above

### Beta Citations Config Param

- `BetaCitationsConfigParam object`
  - `enabled: optional boolean`

### Beta Citations Delta

- `BetaCitationsDelta object`
  - `type: "citations_delta"`

    default: citations_delta

  - `citation: BetaCitationCharLocation or BetaCitationPageLocation or BetaCitationContentBlockLocation or 2 more`
    - `BetaCitationCharLocation object`, described above
    - `BetaCitationPageLocation object`, described above
    - `BetaCitationContentBlockLocation object`, described above
    - `BetaCitationsWebSearchResultLocation object`
      - `type: "web_search_result_location"`

        default: web_search_result_location

      - `cited_text: string`
      - `encrypted_index: string`
      - `title: string or null`

        maxLength: 512

      - `url: string`
    - `BetaCitationSearchResultLocation object`, described above

### Beta Citations Web Search Result Location

- `BetaCitationsWebSearchResultLocation object`, described above

### Beta Clear Thinking 20251015 Edit

- `BetaClearThinking20251015Edit object`
  - `type: "clear_thinking_20251015"`
  - `keep: optional BetaThinkingTurns or BetaAllThinkingTurns or "all"`

    Number of most recent assistant turns to keep thinking blocks for. Older turns will have their thinking blocks removed.

    - `BetaThinkingTurns object`
      - `type: "thinking_turns"`
      - `value: number`

        minimum: 1

    - `BetaAllThinkingTurns object`
      - `type: "all"`
    - `"all"`

### Beta Clear Thinking 20251015 Edit Response

- `BetaClearThinking20251015EditResponse object`
  - `type: "clear_thinking_20251015"`

    The type of context management edit applied.

    default: clear_thinking_20251015

  - `cleared_input_tokens: number`

    Number of input tokens cleared by this edit.

    minimum: 0

  - `cleared_thinking_turns: number`

    Number of thinking turns that were cleared.

    minimum: 0

### Beta Clear Tool Uses 20250919 Edit

- `BetaClearToolUses20250919Edit object`
  - `type: "clear_tool_uses_20250919"`
  - `clear_at_least: optional BetaInputTokensClearAtLeast or null`

    Minimum number of tokens that must be cleared when triggered. Context will only be modified if at least this many tokens can be removed.

    - `type: "input_tokens"`
    - `value: number`

      minimum: 0

  - `clear_tool_inputs: optional boolean or array of string or null`

    Whether to clear all tool inputs (bool) or specific tool inputs to clear (list)

    - `boolean`
    - `array of string`
  - `exclude_tools: optional array of string or null`

    Tool names whose uses are preserved from clearing

  - `keep: optional BetaToolUsesKeep`

    Number of tool uses to retain in the conversation

    - `type: "tool_uses"`
    - `value: number`

      minimum: 0

  - `trigger: optional BetaInputTokensTrigger or BetaToolUsesTrigger`

    Condition that triggers the context management strategy

    - `BetaInputTokensTrigger object`
      - `type: "input_tokens"`
      - `value: number`

        minimum: 1

    - `BetaToolUsesTrigger object`
      - `type: "tool_uses"`
      - `value: number`

        minimum: 1

### Beta Clear Tool Uses 20250919 Edit Response

- `BetaClearToolUses20250919EditResponse object`
  - `type: "clear_tool_uses_20250919"`

    The type of context management edit applied.

    default: clear_tool_uses_20250919

  - `cleared_input_tokens: number`

    Number of input tokens cleared by this edit.

    minimum: 0

  - `cleared_tool_uses: number`

    Number of tool uses that were cleared.

    minimum: 0

### Beta Code Execution Output Block

- `BetaCodeExecutionOutputBlock object`
  - `type: "code_execution_output"`

    default: code_execution_output

  - `file_id: string`

### Beta Code Execution Output Block Param

- `BetaCodeExecutionOutputBlockParam object`
  - `type: "code_execution_output"`
  - `file_id: string`

### Beta Code Execution Result Block

- `BetaCodeExecutionResultBlock object`
  - `type: "code_execution_result"`

    default: code_execution_result

  - `content: array of BetaCodeExecutionOutputBlock`
    - `type: "code_execution_output"`

      default: code_execution_output

    - `file_id: string`
  - `return_code: number`
  - `stderr: string`
  - `stdout: string`

### Beta Code Execution Result Block Param

- `BetaCodeExecutionResultBlockParam object`, described above

### Beta Code Execution Tool 20250522

- `BetaCodeExecutionTool20250522 object`
  - `type: "code_execution_20250522"`
  - `name: "code_execution"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Beta Code Execution Tool 20250825

- `BetaCodeExecutionTool20250825 object`
  - `type: "code_execution_20250825"`
  - `name: "code_execution"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Beta Code Execution Tool 20260120

- `BetaCodeExecutionTool20260120 object`

  A `tools` entry for the code execution tool, version `code_execution_20260120`. It adds REPL state persistence to version `code_execution_20250825`.

  REPL state persistence applies with programmatic tool calling. With it, the Python interpreter state, such as variable bindings, persists across requests that reuse the container.

  See the [code execution tool guide](../../api-guides/agents-and-tools/tool-use/code-execution-tool.md#tool-versions) to learn what each tool version adds.

  - `type: "code_execution_20260120"`
  - `name: "code_execution"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Beta Code Execution Tool 20260521

- `BetaCodeExecutionTool20260521 object`

  Code execution tool with REPL state persistence.

  - `type: "code_execution_20260521"`
  - `name: "code_execution"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Beta Code Execution Tool Result Block

- `BetaCodeExecutionToolResultBlock object`
  - `type: "code_execution_tool_result"`

    default: code_execution_tool_result

  - `content: BetaCodeExecutionToolResultBlockContent`
    - `BetaCodeExecutionToolResultErrorObject object`
      - `type: "code_execution_tool_result_error"`

        default: code_execution_tool_result_error

      - `error_code: BetaCodeExecutionToolResultErrorCode`
        - `"invalid_tool_input"`
        - `"unavailable"`
        - `"too_many_requests"`
        - `"execution_time_exceeded"`
    - `BetaCodeExecutionResultBlock object`, described above
    - `BetaEncryptedCodeExecutionResultBlock object`

      The output and exit code of Python code that Claude ran with the code execution tool, with standard output in encrypted form.

      The API returns this block in place of `code_execution_result` when the code called the web search tool.

      See the [programmatic tool calling guide](../../api-guides/agents-and-tools/tool-use/programmatic-tool-calling.md) to learn more about programmatic tool calling.

      - `type: "encrypted_code_execution_result"`

        default: encrypted_code_execution_result

      - `content: array of BetaCodeExecutionOutputBlock`
        - `type: "code_execution_output"`

          default: code_execution_output

        - `file_id: string`
      - `encrypted_stdout: string`
      - `return_code: number`
      - `stderr: string`
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Code Execution Tool Result Block Content

- `BetaCodeExecutionToolResultBlockContent = BetaCodeExecutionToolResultErrorObject or BetaCodeExecutionResultBlock or BetaEncryptedCodeExecutionResultBlock`
  - `BetaCodeExecutionToolResultErrorObject object`, described above
  - `BetaCodeExecutionResultBlock object`, described above
  - `BetaEncryptedCodeExecutionResultBlock object`, described above

### Beta Code Execution Tool Result Block Param

- `BetaCodeExecutionToolResultBlockParam object`
  - `type: "code_execution_tool_result"`
  - `content: BetaCodeExecutionToolResultBlockParamContent`
    - `BetaCodeExecutionToolResultErrorParam object`, described above
    - `BetaCodeExecutionResultBlockParam object`, described above
    - `BetaEncryptedCodeExecutionResultBlockParam object`, described above
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`

### Beta Code Execution Tool Result Block Param Content

- `BetaCodeExecutionToolResultBlockParamContent = BetaCodeExecutionToolResultErrorParam or BetaCodeExecutionResultBlockParam or BetaEncryptedCodeExecutionResultBlockParam`
  - `BetaCodeExecutionToolResultErrorParam object`, described above
  - `BetaCodeExecutionResultBlockParam object`, described above
  - `BetaEncryptedCodeExecutionResultBlockParam object`, described above

### Beta Code Execution Tool Result Error Code

- `BetaCodeExecutionToolResultErrorCode = "invalid_tool_input" or "unavailable" or "too_many_requests" or "execution_time_exceeded"`
  - `"invalid_tool_input"`
  - `"unavailable"`
  - `"too_many_requests"`
  - `"execution_time_exceeded"`

### Beta Code Execution Tool Result Error Object

- `BetaCodeExecutionToolResultErrorObject object`, described above

### Beta Code Execution Tool Result Error Param

- `BetaCodeExecutionToolResultErrorParam object`, described above

### Beta Compact 20260112 Edit

- `BetaCompact20260112Edit object`

  Automatically compact older context when reaching the configured trigger threshold.

  - `type: "compact_20260112"`
  - `instructions: optional string or null`

    Additional instructions for summarization.

  - `pause_after_compaction: optional boolean`

    Whether to pause after compaction and return the compaction block to the user.

  - `trigger: optional BetaInputTokensTrigger or null`

    When to trigger compaction. Defaults to 150000 input tokens.

    - `type: "input_tokens"`
    - `value: number`

      minimum: 1

### Beta Compaction Block

- `BetaCompactionBlock object`

  A summary that stands in for the messages it summarizes.

  A block that carries a `signature` (the compact-2026-09-04 beta) never has
  null content. A block without a `signature` has null content when no
  summary was produced. A block with null content can be sent back as
  returned, and the server ignores it.

  - `type: "compaction"`

    default: compaction

  - `content: string or null`

    The summary text, or null when no summary was produced. Never null on a block that carries a `signature`.

  - `encrypted_content: string or null`

    Opaque metadata from prior compaction, to be round-tripped verbatim

  - `signature: optional string or null`

    Signature over the summary, to be sent back with the block verbatim

  - `tool_changes: optional array of BetaResponseToolAdditionBlock or BetaResponseToolRemovalBlock or null`

    Under compact-2026-09-04, the `tool_addition` and `tool_removal` blocks that take the request's `tools` to the tool set in effect when the summarized messages end. Absent, never `[]`, when those messages held no tool block or the server did not record the changes. The request's `tools` then apply after the summary, and a caller that still needs the changes sends them itself in a `role: "system"` message after the block. Send the block back unchanged. `null` and `[]` sent back mean absent.

    - `BetaResponseToolAdditionBlock object`

      An entry of a `compaction` block's `tool_changes`: a tool the
      compacted range made available, as a reference to a `tools` entry or
      MCP toolset, or as the tool definition in effect at the end of the
      range, by value. Send it back unchanged.

      - `type: "tool_addition"`

        default: tool_addition

      - `tool: BetaResponseToolChangeToolReference or BetaResponseToolChangeMCPToolReference or BetaResponseToolChangeMCPToolsetReference or BetaToolChangeToolDefinition`

        The tool made available: a reference to a `tools` entry or MCP toolset, or a `tool_definition` carrying the definition by value.

        - `BetaResponseToolChangeToolReference object`

          Reference to a single tool, by the name the model uses to call it, as
          a `compaction` block's `tool_changes` entry reports it: a tool
          declared in `tools` or defined by an earlier `tool_addition` block.
          Send it back unchanged with the block.

          - `type: "tool_reference"`

            default: tool_reference

          - `name: string`
        - `BetaResponseToolChangeMCPToolReference object`

          Reference to a single MCP tool, by its server and its name on that
          server, as a `compaction` block's `tool_changes` entry reports it.
          Send it back unchanged with the block.

          - `type: "mcp_tool_reference"`

            default: mcp_tool_reference

          - `name: string`
          - `server_name: string`
        - `BetaResponseToolChangeMCPToolsetReference object`

          Reference to every tool in the named MCP server's toolset, as a
          `compaction` block's `tool_changes` entry reports it. Send it back
          unchanged with the block.

          - `type: "mcp_toolset_reference"`

            default: mcp_toolset_reference

          - `server_name: string`
        - `BetaToolChangeToolDefinition object`

          A tool defined by value, as a `compaction` block's `tool_changes` entry
          reports it: `definition` is the tool's definition as it was sent, in the
          form of a `tools` entry, without `cache_control`. Send it back unchanged
          with the block.

          - `type: "tool_definition"`

            default: tool_definition

          - `definition: BetaResponseToolUnion`
            - `BetaResponseTool object`

              A custom tool definition, as sent.

              - `type: optional "custom" or null`
              - `input_schema: BetaResponseToolInputSchema`

                [JSON schema](https://json-schema.org/draft/2020-12) for this tool's input.

                This defines the shape of the `input` that your tool accepts and that the model will produce.

                - `type: "object"`
                - `properties: optional map[unknown] or null`
                - `required: optional array of string or null`
              - `name: string`

                Name of the tool.

                This is how the tool will be called by the model and in `tool_use` blocks.

                minLength: 1, maxLength: 128, pattern: `^[a-zA-Z0-9_-]{1,128}$`

              - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                - `"direct"`
                - `"code_execution_20250825"`
                - `"code_execution_20260120"`
                - `"code_execution_20260521"`
              - `defer_loading: optional boolean`

                If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

              - `description: optional string`

                Description of what this tool does.

                Tool descriptions should be as detailed as possible. The more information that the model has about what the tool is and how to use it, the better it will perform. You can use natural language descriptions to reinforce important aspects of the tool input JSON schema.

              - `eager_input_streaming: optional boolean or null`

                Enable eager input streaming for this tool. When true, tool input parameters will be streamed incrementally as they are generated, and types will be inferred on-the-fly rather than buffering the full JSON output. When false, streaming is disabled for this tool even if the fine-grained-tool-streaming beta is active. When null (default), uses the default behavior based on beta headers.

              - `input_examples: optional array of map[unknown]`
              - `strict: optional boolean`

                When true, guarantees schema validation on tool names and inputs

            - `BetaToolBash20241022 object`
              - `type: "bash_20241022"`
              - `name: "bash"`

                Name of the tool.

                This is how the tool will be called by the model and in `tool_use` blocks.

              - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                - `"direct"`
                - `"code_execution_20250825"`
                - `"code_execution_20260120"`
                - `"code_execution_20260521"`
              - `cache_control: optional BetaCacheControlEphemeral or null`

                Create a cache control breakpoint at this content block.

                - `type: "ephemeral"`
                - `ttl: optional "5m" or "1h"`

                  The time-to-live for the cache control breakpoint.

                  This may be one the following values:

                  - `5m`: 5 minutes
                  - `1h`: 1 hour

                  Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

                  - `"5m"`
                  - `"1h"`
              - `defer_loading: optional boolean`

                If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

              - `input_examples: optional array of map[unknown]`
              - `strict: optional boolean`

                When true, guarantees schema validation on tool names and inputs

            - `BetaToolBash20250124 object`, described above
            - `BetaCodeExecutionTool20250522 object`, described above
            - `BetaCodeExecutionTool20250825 object`, described above
            - `BetaCodeExecutionTool20260120 object`, described above
            - `BetaCodeExecutionTool20260521 object`, described above
            - `BetaBrowserToolset20260801 object`, described above
            - `BetaToolComputerUse20241022 object`, described above
            - `BetaMemoryTool20250818 object`, described above
            - `BetaToolComputerUse20250124 object`, described above
            - `BetaToolTextEditor20241022 object`, described above
            - `BetaToolComputerUse20251124 object`, described above
            - `BetaComputerToolset20260801 object`, described above
            - `BetaToolTextEditor20250124 object`, described above
            - `BetaToolTextEditor20250429 object`, described above
            - `BetaToolTextEditor20250728 object`, described above
            - `BetaWebSearchTool20250305 object`, described above
            - `BetaWebFetchTool20250910 object`
              - `type: "web_fetch_20250910"`
              - `name: "web_fetch"`

                Name of the tool.

                This is how the tool will be called by the model and in `tool_use` blocks.

              - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
                - `"direct"`
                - `"code_execution_20250825"`
                - `"code_execution_20260120"`
                - `"code_execution_20260521"`
              - `allowed_domains: optional array of string or null`

                List of domains to allow fetching from

              - `blocked_domains: optional array of string or null`

                List of domains to block fetching from

              - `cache_control: optional BetaCacheControlEphemeral or null`

                Create a cache control breakpoint at this content block.

              - `citations: optional BetaCitationsConfigParam or null`

                Citations configuration for fetched documents. Citations are disabled by default.

                - `enabled: optional boolean`
              - `defer_loading: optional boolean`

                If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

              - `max_content_tokens: optional number or null`

                Maximum number of tokens used by including web page text content in the context. The limit is approximate and does not apply to binary content such as PDFs.

                minimum: 1

              - `max_uses: optional number or null`

                Maximum number of times the tool can be used in the API request.

                minimum: 1

              - `strict: optional boolean`

                When true, guarantees schema validation on tool names and inputs

              - `url_sources: optional BetaWebFetchURLSources or null`

                Which sources contribute to the set of URLs the tool may fetch. Omitted means every source.

                - `client_tool_results: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone or BetaWebFetchURLSourceOnly or BetaWebFetchURLSourceExcept`

                  Which client tools' results contribute fetchable URLs: "all", "none", or an only or except list of client tool names from tools[].

                  - `BetaWebFetchURLSourceAll object`

                    The `url_sources` variant under which a source contributes in
                    full: every result of the tool filter's source, or all user input.

                    - `type: "all"`
                  - `BetaWebFetchURLSourceNone object`

                    The `url_sources` variant under which a source contributes nothing:
                    no result of the tool filter's source, or no user input.

                    - `type: "none"`
                  - `BetaWebFetchURLSourceOnly object`, described above
                  - `BetaWebFetchURLSourceExcept object`, described above
                - `server_tool_results: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone or BetaWebFetchURLSourceOnly or BetaWebFetchURLSourceExcept`

                  Which server tools' results contribute fetchable URLs: "all", "none", or an only or except list of server tool names from tools[]; only web_search and web_fetch results ever contribute.

                  - `BetaWebFetchURLSourceAll object`

                    The `url_sources` variant under which a source contributes in
                    full: every result of the tool filter's source, or all user input.

                  - `BetaWebFetchURLSourceNone object`

                    The `url_sources` variant under which a source contributes nothing:
                    no result of the tool filter's source, or no user input.

                  - `BetaWebFetchURLSourceOnly object`

                    The tool filter variant under which only the named tools' results
                    contribute.

                  - `BetaWebFetchURLSourceExcept object`

                    The tool filter variant under which every result but the named
                    tools' contributes.

                - `user_input: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone`

                  Whether URLs in user messages are fetchable: "all" or "none".

                  - `BetaWebFetchURLSourceAll object`

                    The `url_sources` variant under which a source contributes in
                    full: every result of the tool filter's source, or all user input.

                  - `BetaWebFetchURLSourceNone object`

                    The `url_sources` variant under which a source contributes nothing:
                    no result of the tool filter's source, or no user input.

            - `BetaWebSearchTool20260209 object`, described above
            - `BetaWebFetchTool20260209 object`, described above
            - `BetaWebFetchTool20260309 object`, described above
            - `BetaWebSearchTool20260318 object`, described above
            - `BetaWebFetchTool20260318 object`, described above
            - `BetaAdvisorTool20260301 object`, described above
            - `BetaToolSearchToolBM25_20251119 object`, described above
            - `BetaToolSearchToolRegex20251119 object`, described above
            - `BetaMCPToolset object`, described above
            - `BetaWaitTool20261101 object`, described above
    - `BetaResponseToolRemovalBlock object`

      An entry of a `compaction` block's `tool_changes`: a tool of the
      request's `tools` (or an MCP tool or toolset) that the compacted range
      withdrew. Send it back unchanged.

      - `type: "tool_removal"`

        default: tool_removal

      - `tool: BetaResponseToolChangeToolReference or BetaResponseToolChangeMCPToolReference or BetaResponseToolChangeMCPToolsetReference`

        A reference to the withdrawn `tools` entry, MCP tool or MCP toolset.

        - `BetaResponseToolChangeToolReference object`

          Reference to a single tool, by the name the model uses to call it, as
          a `compaction` block's `tool_changes` entry reports it: a tool
          declared in `tools` or defined by an earlier `tool_addition` block.
          Send it back unchanged with the block.

        - `BetaResponseToolChangeMCPToolReference object`

          Reference to a single MCP tool, by its server and its name on that
          server, as a `compaction` block's `tool_changes` entry reports it.
          Send it back unchanged with the block.

        - `BetaResponseToolChangeMCPToolsetReference object`

          Reference to every tool in the named MCP server's toolset, as a
          `compaction` block's `tool_changes` entry reports it. Send it back
          unchanged with the block.

### Beta Compaction Block Param

- `BetaCompactionBlockParam object`

  A compaction block containing summary of previous context.

  Users should round-trip these blocks from responses to subsequent requests
  to maintain context across compaction boundaries.

  When content is None, the block represents a failed compaction. The server
  treats these as no-ops. Empty string content is not allowed.

  - `type: "compaction"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `content: optional string or null`

    Summary of previously compacted content, or null if compaction failed

  - `encrypted_content: optional string or null`

    Opaque metadata from prior compaction, to be round-tripped verbatim

  - `signature: optional string or null`

    The block's signature as returned, to be sent back verbatim

  - `tool_changes: optional array of BetaRequestToolAdditionBlock or BetaRequestToolRemovalBlock or null`

    The tool changes of the compacted range, as the server returned them on this block: the `tool_addition` and `tool_removal` entries that take the request's `tools` to the tool set in effect at the end of the range. Send them back unchanged with the block.

    - `BetaRequestToolAdditionBlock object`

      Mid-conversation directive to make a tool available.

      `tool` is a reference to a tool (or MCP toolset) declared in the
      request's `tools`. Under the `inline-tools-2026-09-15` beta it may
      instead be a reference to a tool defined earlier in `messages`, or a
      `tool_definition` object that carries an inline tool definition in
      `definition` (the same object a `tools` entry holds). An `mcp_toolset`
      definition also requires `mcp-client-2026-09-15` or a later MCP beta. The tool is
      offered to the model from this point in the conversation onward.

      - `type: "tool_addition"`
      - `tool: BetaToolChangeToolReference or BetaToolChangeMCPToolReference or BetaToolChangeMCPToolsetReference or BetaToolChangeToolDefinitionParam`
        - `BetaToolChangeToolReference object`, described above
        - `BetaToolChangeMCPToolReference object`, described above
        - `BetaToolChangeMCPToolsetReference object`

          Reference to every tool in the named MCP server's toolset.

          - `type: "mcp_toolset_reference"`
          - `server_name: string`
        - `BetaToolChangeToolDefinitionParam object`

          A tool defined by value: `definition` is a `tools` entry (any kind
          `tools` accepts, an MCP toolset included). An `mcp_toolset` given here
          also requires `mcp-client-2026-09-15` or a later MCP beta.

          - `type: "tool_definition"`
          - `definition: BetaToolUnion`
            - `BetaTool object`, described above
            - `BetaToolBash20241022 object`, described above
            - `BetaToolBash20250124 object`, described above
            - `BetaCodeExecutionTool20250522 object`, described above
            - `BetaCodeExecutionTool20250825 object`, described above
            - `BetaCodeExecutionTool20260120 object`, described above
            - `BetaCodeExecutionTool20260521 object`, described above
            - `BetaBrowserToolset20260801 object`, described above
            - `BetaToolComputerUse20241022 object`, described above
            - `BetaMemoryTool20250818 object`, described above
            - `BetaToolComputerUse20250124 object`, described above
            - `BetaToolTextEditor20241022 object`, described above
            - `BetaToolComputerUse20251124 object`, described above
            - `BetaComputerToolset20260801 object`, described above
            - `BetaToolTextEditor20250124 object`, described above
            - `BetaToolTextEditor20250429 object`, described above
            - `BetaToolTextEditor20250728 object`, described above
            - `BetaWebSearchTool20250305 object`, described above
            - `BetaWebFetchTool20250910 object`, described above
            - `BetaWebSearchTool20260209 object`, described above
            - `BetaWebFetchTool20260209 object`, described above
            - `BetaWebFetchTool20260309 object`, described above
            - `BetaWebSearchTool20260318 object`, described above
            - `BetaWebFetchTool20260318 object`, described above
            - `BetaAdvisorTool20260301 object`, described above
            - `BetaToolSearchToolBM25_20251119 object`, described above
            - `BetaToolSearchToolRegex20251119 object`, described above
            - `BetaMCPToolset object`, described above
            - `BetaWaitTool20261101 object`, described above
      - `cache_control: optional BetaCacheControlEphemeral or null`

        Create a cache control breakpoint at this content block.

    - `BetaRequestToolRemovalBlock object`, described above

### Beta Compaction Config

- `BetaCompactionConfig object`

  Compact the whole conversation and return a signed `compaction` block,
  alone, that a later request sends back first in `messages`, in place of
  the messages it summarizes. There is no trigger and no pause flag: sending
  the parameter compacts, and nothing is sampled after the block.

  The summarization prompt is the server's own unless `instructions` are
  given, which then replace it for this request; a value that is empty or
  only whitespace counts as absent.

  - `type: "summarize"`
  - `instructions: optional string or null`

    Replaces the server's default summarization prompt for this request. An empty or whitespace-only value counts as absent.

    maxLength: 16384

### Beta Compaction Content Block Delta

- `BetaCompactionContentBlockDelta object`
  - `type: "compaction_delta"`

    default: compaction_delta

  - `content: string or null`
  - `encrypted_content: string or null`

    Opaque metadata from prior compaction, to be round-tripped verbatim

### Beta Compaction Iteration Usage

- `BetaCompactionIterationUsage object`

  Token usage for a compaction iteration.

  - `type: "compaction"`

    Usage for a compaction iteration

    default: compaction

  - `cache_creation: BetaCacheCreation or null`

    Breakdown of cached tokens by TTL

    - `ephemeral_1h_input_tokens: number`

      The number of input tokens used to create the 1 hour cache entry.

      default: 0, minimum: 0

    - `ephemeral_5m_input_tokens: number`

      The number of input tokens used to create the 5 minute cache entry.

      default: 0, minimum: 0

  - `cache_creation_input_tokens: number`

    The number of input tokens used to create the cache entry.

    default: 0, minimum: 0

  - `cache_read_input_tokens: number`

    The number of input tokens read from the cache.

    default: 0, minimum: 0

  - `input_tokens: number`

    The number of input tokens which were used.

    minimum: 0

  - `output_tokens: number`

    The number of output tokens which were used.

    minimum: 0

### Beta Compaction Stop Details

- `BetaCompactionStopDetails object`

  The server compacted the conversation.

  - `type: "compaction"`

    default: compaction

### Beta Computer Cursor Position Config

- `BetaComputerCursorPositionConfig object`

  `cursor_position`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Cursor Position Input

- `BetaComputerCursorPositionInput object`

  Get the current (x, y) pixel coordinate of the cursor.

### Beta Computer Cursor Position Tool Use Block

- `BetaComputerCursorPositionToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaComputerCursorPositionInput`

    Get the current (x, y) pixel coordinate of the cursor.

  - `name: "cursor_position"`
  - `toolset_name: "computer"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Computer Double Click Config

- `BetaComputerDoubleClickConfig object`

  `double_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Double Click Input

- `BetaComputerDoubleClickInput object`

  Double-click the left mouse button at the specified (x, y) pixel coordinate, or
  the current cursor position if `coordinate` is omitted.

  - `coordinate: optional array of number or null`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

  - `text: optional string or null`

    Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

### Beta Computer Double Click Tool Use Block

- `BetaComputerDoubleClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaComputerDoubleClickInput`

    Double-click the left mouse button at the specified (x, y) pixel coordinate, or
    the current cursor position if `coordinate` is omitted.

    - `coordinate: optional array of number or null`

      (x, y): x pixels from the left edge, y pixels from the top edge.

      minItems: 2, maxItems: 2

    - `text: optional string or null`

      Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

  - `name: "double_click"`
  - `toolset_name: "computer"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Computer Hold Key Config

- `BetaComputerHoldKeyConfig object`

  `hold_key`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Hold Key Input

- `BetaComputerHoldKeyInput object`

  Hold down a key or key-combination for a specified duration. Uses the same key
  syntax as `key`.

  - `duration: number`

    Duration to hold the key, in seconds.

    maximum: 300

  - `text: string`

    The key or key-combination to hold.

### Beta Computer Hold Key Tool Use Block

- `BetaComputerHoldKeyToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaComputerHoldKeyInput`

    Hold down a key or key-combination for a specified duration. Uses the same key
    syntax as `key`.

    - `duration: number`

      Duration to hold the key, in seconds.

      maximum: 300

    - `text: string`

      The key or key-combination to hold.

  - `name: "hold_key"`
  - `toolset_name: "computer"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Computer Key Config

- `BetaComputerKeyConfig object`

  `key`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Key Input

- `BetaComputerKeyInput object`

  Press a key or key-combination on the keyboard. Use "+" to combine modifiers with
  a key (e.g. "ctrl+s", "alt+Tab", "ctrl+shift+Escape"). Key names are
  case-insensitive; common names like "Return", "Tab", "Escape", "Up", "Down",
  "Left", "Right", "Home", "End", "Page_Up", "Page_Down", "Delete", "BackSpace" are
  supported.

  - `text: string`

    The key or key-combination to press.

  - `repeat: optional number or null`

    Number of times to repeat the key press. Default is 1.

    minimum: 1, maximum: 100

### Beta Computer Key Tool Use Block

- `BetaComputerKeyToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaComputerKeyInput`

    Press a key or key-combination on the keyboard. Use "+" to combine modifiers with
    a key (e.g. "ctrl+s", "alt+Tab", "ctrl+shift+Escape"). Key names are
    case-insensitive; common names like "Return", "Tab", "Escape", "Up", "Down",
    "Left", "Right", "Home", "End", "Page_Up", "Page_Down", "Delete", "BackSpace" are
    supported.

    - `text: string`

      The key or key-combination to press.

    - `repeat: optional number or null`

      Number of times to repeat the key press. Default is 1.

      minimum: 1, maximum: 100

  - `name: "key"`
  - `toolset_name: "computer"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Computer Left Click Config

- `BetaComputerLeftClickConfig object`

  `left_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Left Click Drag Config

- `BetaComputerLeftClickDragConfig object`

  `left_click_drag`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Left Click Drag Input

- `BetaComputerLeftClickDragInput object`

  Click and drag the cursor from `start_coordinate` to `coordinate`.

  - `coordinate: array of number`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

  - `start_coordinate: array of number`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

  - `text: optional string or null`

    Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

### Beta Computer Left Click Drag Tool Use Block

- `BetaComputerLeftClickDragToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaComputerLeftClickDragInput`

    Click and drag the cursor from `start_coordinate` to `coordinate`.

    - `coordinate: array of number`

      (x, y): x pixels from the left edge, y pixels from the top edge.

      minItems: 2, maxItems: 2

    - `start_coordinate: array of number`

      (x, y): x pixels from the left edge, y pixels from the top edge.

      minItems: 2, maxItems: 2

    - `text: optional string or null`

      Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

  - `name: "left_click_drag"`
  - `toolset_name: "computer"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Computer Left Click Input

- `BetaComputerLeftClickInput object`

  Click the left mouse button at the specified (x, y) pixel coordinate, or the
  current cursor position if `coordinate` is omitted.

  - `coordinate: optional array of number or null`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

  - `text: optional string or null`

    Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

### Beta Computer Left Click Tool Use Block

- `BetaComputerLeftClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaComputerLeftClickInput`

    Click the left mouse button at the specified (x, y) pixel coordinate, or the
    current cursor position if `coordinate` is omitted.

    - `coordinate: optional array of number or null`

      (x, y): x pixels from the left edge, y pixels from the top edge.

      minItems: 2, maxItems: 2

    - `text: optional string or null`

      Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

  - `name: "left_click"`
  - `toolset_name: "computer"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Computer Left Mouse Down Config

- `BetaComputerLeftMouseDownConfig object`

  `left_mouse_down`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Left Mouse Down Input

- `BetaComputerLeftMouseDownInput object`

  Press and hold the left mouse button at the current cursor position.

### Beta Computer Left Mouse Down Tool Use Block

- `BetaComputerLeftMouseDownToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaComputerLeftMouseDownInput`

    Press and hold the left mouse button at the current cursor position.

  - `name: "left_mouse_down"`
  - `toolset_name: "computer"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Computer Left Mouse Up Config

- `BetaComputerLeftMouseUpConfig object`

  `left_mouse_up`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Left Mouse Up Input

- `BetaComputerLeftMouseUpInput object`

  Release the left mouse button.

### Beta Computer Left Mouse Up Tool Use Block

- `BetaComputerLeftMouseUpToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaComputerLeftMouseUpInput`

    Release the left mouse button.

  - `name: "left_mouse_up"`
  - `toolset_name: "computer"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Computer Middle Click Config

- `BetaComputerMiddleClickConfig object`

  `middle_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Middle Click Input

- `BetaComputerMiddleClickInput object`

  Click the middle mouse button at the specified (x, y) pixel coordinate, or the
  current cursor position if `coordinate` is omitted.

  - `coordinate: optional array of number or null`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

  - `text: optional string or null`

    Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

### Beta Computer Middle Click Tool Use Block

- `BetaComputerMiddleClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaComputerMiddleClickInput`

    Click the middle mouse button at the specified (x, y) pixel coordinate, or the
    current cursor position if `coordinate` is omitted.

    - `coordinate: optional array of number or null`

      (x, y): x pixels from the left edge, y pixels from the top edge.

      minItems: 2, maxItems: 2

    - `text: optional string or null`

      Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

  - `name: "middle_click"`
  - `toolset_name: "computer"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Computer Mouse Move Config

- `BetaComputerMouseMoveConfig object`

  `mouse_move`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Mouse Move Input

- `BetaComputerMouseMoveInput object`

  Move the cursor to a specified (x, y) pixel coordinate. Use this ONLY to hover
  without clicking; otherwise use a click action directly.

  - `coordinate: array of number`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

### Beta Computer Mouse Move Tool Use Block

- `BetaComputerMouseMoveToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaComputerMouseMoveInput`

    Move the cursor to a specified (x, y) pixel coordinate. Use this ONLY to hover
    without clicking; otherwise use a click action directly.

    - `coordinate: array of number`

      (x, y): x pixels from the left edge, y pixels from the top edge.

      minItems: 2, maxItems: 2

  - `name: "mouse_move"`
  - `toolset_name: "computer"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Computer Right Click Config

- `BetaComputerRightClickConfig object`

  `right_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Right Click Input

- `BetaComputerRightClickInput object`

  Click the right mouse button at the specified (x, y) pixel coordinate, or the
  current cursor position if `coordinate` is omitted.

  - `coordinate: optional array of number or null`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

  - `text: optional string or null`

    Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

### Beta Computer Right Click Tool Use Block

- `BetaComputerRightClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaComputerRightClickInput`

    Click the right mouse button at the specified (x, y) pixel coordinate, or the
    current cursor position if `coordinate` is omitted.

    - `coordinate: optional array of number or null`

      (x, y): x pixels from the left edge, y pixels from the top edge.

      minItems: 2, maxItems: 2

    - `text: optional string or null`

      Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

  - `name: "right_click"`
  - `toolset_name: "computer"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Computer Screenshot Config

- `BetaComputerScreenshotConfig object`

  `screenshot`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Screenshot Input

- `BetaComputerScreenshotInput object`

  Take a screenshot of the screen.

### Beta Computer Screenshot Tool Use Block

- `BetaComputerScreenshotToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaComputerScreenshotInput`

    Take a screenshot of the screen.

  - `name: "screenshot"`
  - `toolset_name: "computer"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Computer Scroll Config

- `BetaComputerScrollConfig object`

  `scroll`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Scroll Direction

- `BetaComputerScrollDirection = "up" or "down" or "left" or "right"`
  - `"up"`
  - `"down"`
  - `"left"`
  - `"right"`

### Beta Computer Scroll Input

- `BetaComputerScrollInput object`

  Scroll the screen at the specified (x, y) pixel coordinate, or the current cursor
  position if `coordinate` is omitted. Do NOT use PageUp/PageDown to scroll.

  - `scroll_amount: number`

    Number of 'clicks' of the scroll wheel.

  - `scroll_direction: BetaComputerScrollDirection`
    - `"up"`
    - `"down"`
    - `"left"`
    - `"right"`
  - `coordinate: optional array of number or null`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

  - `text: optional string or null`

    Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

### Beta Computer Scroll Tool Use Block

- `BetaComputerScrollToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaComputerScrollInput`

    Scroll the screen at the specified (x, y) pixel coordinate, or the current cursor
    position if `coordinate` is omitted. Do NOT use PageUp/PageDown to scroll.

    - `scroll_amount: number`

      Number of 'clicks' of the scroll wheel.

    - `scroll_direction: BetaComputerScrollDirection`
      - `"up"`
      - `"down"`
      - `"left"`
      - `"right"`
    - `coordinate: optional array of number or null`

      (x, y): x pixels from the left edge, y pixels from the top edge.

      minItems: 2, maxItems: 2

    - `text: optional string or null`

      Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

  - `name: "scroll"`
  - `toolset_name: "computer"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Computer Tool Use Block

- `BetaComputerToolUseBlock = BetaComputerKeyToolUseBlock or BetaComputerHoldKeyToolUseBlock or BetaComputerTypeToolUseBlock or 14 more`
  - `BetaComputerKeyToolUseBlock object`, described above
  - `BetaComputerHoldKeyToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaComputerHoldKeyInput`

      Hold down a key or key-combination for a specified duration. Uses the same key
      syntax as `key`.

      - `duration: number`

        Duration to hold the key, in seconds.

        maximum: 300

      - `text: string`

        The key or key-combination to hold.

    - `name: "hold_key"`
    - `toolset_name: "computer"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaComputerTypeToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaComputerTypeInput`

      Type a string of text on the keyboard.

      - `text: string`

        The text to type.

    - `name: "type"`
    - `toolset_name: "computer"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaComputerCursorPositionToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaComputerCursorPositionInput`

      Get the current (x, y) pixel coordinate of the cursor.

    - `name: "cursor_position"`
    - `toolset_name: "computer"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaComputerMouseMoveToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaComputerMouseMoveInput`

      Move the cursor to a specified (x, y) pixel coordinate. Use this ONLY to hover
      without clicking; otherwise use a click action directly.

      - `coordinate: array of number`

        (x, y): x pixels from the left edge, y pixels from the top edge.

        minItems: 2, maxItems: 2

    - `name: "mouse_move"`
    - `toolset_name: "computer"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaComputerLeftMouseDownToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaComputerLeftMouseDownInput`

      Press and hold the left mouse button at the current cursor position.

    - `name: "left_mouse_down"`
    - `toolset_name: "computer"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaComputerLeftMouseUpToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaComputerLeftMouseUpInput`

      Release the left mouse button.

    - `name: "left_mouse_up"`
    - `toolset_name: "computer"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaComputerLeftClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaComputerLeftClickInput`

      Click the left mouse button at the specified (x, y) pixel coordinate, or the
      current cursor position if `coordinate` is omitted.

      - `coordinate: optional array of number or null`

        (x, y): x pixels from the left edge, y pixels from the top edge.

        minItems: 2, maxItems: 2

      - `text: optional string or null`

        Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

    - `name: "left_click"`
    - `toolset_name: "computer"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaComputerLeftClickDragToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaComputerLeftClickDragInput`

      Click and drag the cursor from `start_coordinate` to `coordinate`.

      - `coordinate: array of number`

        (x, y): x pixels from the left edge, y pixels from the top edge.

        minItems: 2, maxItems: 2

      - `start_coordinate: array of number`

        (x, y): x pixels from the left edge, y pixels from the top edge.

        minItems: 2, maxItems: 2

      - `text: optional string or null`

        Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

    - `name: "left_click_drag"`
    - `toolset_name: "computer"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaComputerRightClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaComputerRightClickInput`

      Click the right mouse button at the specified (x, y) pixel coordinate, or the
      current cursor position if `coordinate` is omitted.

      - `coordinate: optional array of number or null`

        (x, y): x pixels from the left edge, y pixels from the top edge.

        minItems: 2, maxItems: 2

      - `text: optional string or null`

        Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

    - `name: "right_click"`
    - `toolset_name: "computer"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaComputerMiddleClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaComputerMiddleClickInput`

      Click the middle mouse button at the specified (x, y) pixel coordinate, or the
      current cursor position if `coordinate` is omitted.

      - `coordinate: optional array of number or null`

        (x, y): x pixels from the left edge, y pixels from the top edge.

        minItems: 2, maxItems: 2

      - `text: optional string or null`

        Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

    - `name: "middle_click"`
    - `toolset_name: "computer"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaComputerDoubleClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaComputerDoubleClickInput`

      Double-click the left mouse button at the specified (x, y) pixel coordinate, or
      the current cursor position if `coordinate` is omitted.

      - `coordinate: optional array of number or null`

        (x, y): x pixels from the left edge, y pixels from the top edge.

        minItems: 2, maxItems: 2

      - `text: optional string or null`

        Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

    - `name: "double_click"`
    - `toolset_name: "computer"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaComputerTripleClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaComputerTripleClickInput`

      Triple-click the left mouse button at the specified (x, y) pixel coordinate, or
      the current cursor position if `coordinate` is omitted.

      - `coordinate: optional array of number or null`

        (x, y): x pixels from the left edge, y pixels from the top edge.

        minItems: 2, maxItems: 2

      - `text: optional string or null`

        Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

    - `name: "triple_click"`
    - `toolset_name: "computer"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaComputerScrollToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaComputerScrollInput`

      Scroll the screen at the specified (x, y) pixel coordinate, or the current cursor
      position if `coordinate` is omitted. Do NOT use PageUp/PageDown to scroll.

      - `scroll_amount: number`

        Number of 'clicks' of the scroll wheel.

      - `scroll_direction: BetaComputerScrollDirection`
        - `"up"`
        - `"down"`
        - `"left"`
        - `"right"`
      - `coordinate: optional array of number or null`

        (x, y): x pixels from the left edge, y pixels from the top edge.

        minItems: 2, maxItems: 2

      - `text: optional string or null`

        Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

    - `name: "scroll"`
    - `toolset_name: "computer"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaComputerWaitToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaComputerWaitInput`

      Wait for a specified duration.

      - `duration: number`

        Duration to wait, in seconds.

        maximum: 300

    - `name: "wait"`
    - `toolset_name: "computer"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaComputerScreenshotToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaComputerScreenshotInput`

      Take a screenshot of the screen.

    - `name: "screenshot"`
    - `toolset_name: "computer"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaComputerZoomToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: BetaComputerZoomInput`

      Take a screenshot of a rectangular region. Region coordinates are in the
      full-screenshot space (not physical display pixels). The crop is scaled up to
      fill the image budget so fine details become legible.

      - `region: array of number`

        (x0, y0, x1, y1): The region to capture.

        minItems: 4, maxItems: 4

    - `name: "zoom"`
    - `toolset_name: "computer"`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

### Beta Computer Toolset 20260801

- `BetaComputerToolset20260801 object`

  The computer toolset: a single `tools[]` entry (carrying no
  `name`) that declares the computer tool family. The model is
  served the family's tool with any members disabled via `configs`
  removed from its schema. Every member is enabled by default, zoom
  included. The single-tool options `display_number` and
  `enable_zoom` are not fields of a toolset entry — it carries only
  `type`, `configs`, and `cache_control`; zoom is controlled
  via `configs.zoom.enabled`.

  - `type: "computer_toolset_20260801"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `configs: optional BetaComputerToolsetConfigs or null`

    Sparse per-member overrides, keyed by member name. Absent, null, and {} are equivalent; a member's defaults apply wherever its key is absent.

    - `type: optional BetaComputerTypeConfig or null`

      `type`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `cursor_position: optional BetaComputerCursorPositionConfig or null`

      `cursor_position`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `double_click: optional BetaComputerDoubleClickConfig or null`

      `double_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `hold_key: optional BetaComputerHoldKeyConfig or null`

      `hold_key`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `key: optional BetaComputerKeyConfig or null`

      `key`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `left_click: optional BetaComputerLeftClickConfig or null`

      `left_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `left_click_drag: optional BetaComputerLeftClickDragConfig or null`

      `left_click_drag`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `left_mouse_down: optional BetaComputerLeftMouseDownConfig or null`

      `left_mouse_down`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `left_mouse_up: optional BetaComputerLeftMouseUpConfig or null`

      `left_mouse_up`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `middle_click: optional BetaComputerMiddleClickConfig or null`

      `middle_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `mouse_move: optional BetaComputerMouseMoveConfig or null`

      `mouse_move`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `right_click: optional BetaComputerRightClickConfig or null`

      `right_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `screenshot: optional BetaComputerScreenshotConfig or null`

      `screenshot`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `scroll: optional BetaComputerScrollConfig or null`

      `scroll`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `triple_click: optional BetaComputerTripleClickConfig or null`

      `triple_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `wait: optional BetaComputerWaitConfig or null`

      `wait`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `zoom: optional BetaComputerZoomConfig or null`

      `zoom`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Toolset Configs

- `BetaComputerToolsetConfigs object`

  Per-member configuration for `computer_toolset_20260801`: one
  optional field per member tool, keyed by the member name — the same
  name the member's `tool_use` blocks carry. Every member is an
  accepted key, and a member's defaults apply wherever its key is
  absent. Unknown keys are rejected: the field set is this toolset
  version's complete member set.

  - `type: optional BetaComputerTypeConfig or null`

    `type`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `cursor_position: optional BetaComputerCursorPositionConfig or null`

    `cursor_position`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `double_click: optional BetaComputerDoubleClickConfig or null`

    `double_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `hold_key: optional BetaComputerHoldKeyConfig or null`

    `hold_key`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `key: optional BetaComputerKeyConfig or null`

    `key`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `left_click: optional BetaComputerLeftClickConfig or null`

    `left_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `left_click_drag: optional BetaComputerLeftClickDragConfig or null`

    `left_click_drag`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `left_mouse_down: optional BetaComputerLeftMouseDownConfig or null`

    `left_mouse_down`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `left_mouse_up: optional BetaComputerLeftMouseUpConfig or null`

    `left_mouse_up`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `middle_click: optional BetaComputerMiddleClickConfig or null`

    `middle_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `mouse_move: optional BetaComputerMouseMoveConfig or null`

    `mouse_move`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `right_click: optional BetaComputerRightClickConfig or null`

    `right_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `screenshot: optional BetaComputerScreenshotConfig or null`

    `screenshot`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `scroll: optional BetaComputerScrollConfig or null`

    `scroll`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `triple_click: optional BetaComputerTripleClickConfig or null`

    `triple_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `wait: optional BetaComputerWaitConfig or null`

    `wait`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `zoom: optional BetaComputerZoomConfig or null`

    `zoom`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Triple Click Config

- `BetaComputerTripleClickConfig object`

  `triple_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Triple Click Input

- `BetaComputerTripleClickInput object`

  Triple-click the left mouse button at the specified (x, y) pixel coordinate, or
  the current cursor position if `coordinate` is omitted.

  - `coordinate: optional array of number or null`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

  - `text: optional string or null`

    Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

### Beta Computer Triple Click Tool Use Block

- `BetaComputerTripleClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaComputerTripleClickInput`

    Triple-click the left mouse button at the specified (x, y) pixel coordinate, or
    the current cursor position if `coordinate` is omitted.

    - `coordinate: optional array of number or null`

      (x, y): x pixels from the left edge, y pixels from the top edge.

      minItems: 2, maxItems: 2

    - `text: optional string or null`

      Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

  - `name: "triple_click"`
  - `toolset_name: "computer"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Computer Type Config

- `BetaComputerTypeConfig object`

  `type`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Type Input

- `BetaComputerTypeInput object`

  Type a string of text on the keyboard.

  - `text: string`

    The text to type.

### Beta Computer Type Tool Use Block

- `BetaComputerTypeToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaComputerTypeInput`

    Type a string of text on the keyboard.

    - `text: string`

      The text to type.

  - `name: "type"`
  - `toolset_name: "computer"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Computer Wait Config

- `BetaComputerWaitConfig object`

  `wait`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Wait Input

- `BetaComputerWaitInput object`

  Wait for a specified duration.

  - `duration: number`

    Duration to wait, in seconds.

    maximum: 300

### Beta Computer Wait Tool Use Block

- `BetaComputerWaitToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaComputerWaitInput`

    Wait for a specified duration.

    - `duration: number`

      Duration to wait, in seconds.

      maximum: 300

  - `name: "wait"`
  - `toolset_name: "computer"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Computer Zoom Config

- `BetaComputerZoomConfig object`

  `zoom`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Beta Computer Zoom Input

- `BetaComputerZoomInput object`

  Take a screenshot of a rectangular region. Region coordinates are in the
  full-screenshot space (not physical display pixels). The crop is scaled up to
  fill the image budget so fine details become legible.

  - `region: array of number`

    (x0, y0, x1, y1): The region to capture.

    minItems: 4, maxItems: 4

### Beta Computer Zoom Tool Use Block

- `BetaComputerZoomToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: BetaComputerZoomInput`

    Take a screenshot of a rectangular region. Region coordinates are in the
    full-screenshot space (not physical display pixels). The crop is scaled up to
    fill the image budget so fine details become legible.

    - `region: array of number`

      (x0, y0, x1, y1): The region to capture.

      minItems: 4, maxItems: 4

  - `name: "zoom"`
  - `toolset_name: "computer"`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Container

- `BetaContainer object`

  Information about the container used in the request (for the code execution tool)

  - `id: string`

    Identifier for the container used in this request

  - `expires_at: string`

    The time at which the container will expire.

    format: date-time

  - `skills: array of BetaContainerSkill or null`

    Skills loaded in the container

    - `type: "anthropic" or "custom"`

      Type of skill - either 'anthropic' (built-in) or 'custom' (user-defined)

      - `"anthropic"`
      - `"custom"`
    - `skill_id: string`

      Skill ID

      minLength: 1, maxLength: 64

    - `version: string`

      The resolved version: a skill version ID for custom skills.

      minLength: 1, maxLength: 64

### Beta Container Params

- `BetaContainerParams object`

  Container parameters with skills to be loaded.

  - `id: optional string or null`

    Container id

  - `skills: optional array of BetaSkillParams or null`

    List of skills to load in the container

    maxItems: 20

    - `type: "anthropic" or "custom"`

      Type of skill - either 'anthropic' (built-in) or 'custom' (user-defined)

      - `"anthropic"`
      - `"custom"`
    - `skill_id: string`

      Skill ID

      minLength: 1, maxLength: 64

    - `version: optional string`

      Skill version or 'latest' for most recent version

      minLength: 1, maxLength: 64

### Beta Container Skill

- `BetaContainerSkill object`

  A skill that was loaded in a container (response model).

  - `type: "anthropic" or "custom"`

    Type of skill - either 'anthropic' (built-in) or 'custom' (user-defined)

    - `"anthropic"`
    - `"custom"`
  - `skill_id: string`

    Skill ID

    minLength: 1, maxLength: 64

  - `version: string`

    The resolved version: a skill version ID for custom skills.

    minLength: 1, maxLength: 64

### Beta Container Upload Block

- `BetaContainerUploadBlock object`

  Response model for a file uploaded to the container.

  - `type: "container_upload"`

    default: container_upload

  - `file_id: string`

### Beta Container Upload Block Param

- `BetaContainerUploadBlockParam object`

  A content block that represents a file to be uploaded to the container
  Files uploaded via this block will be available in the container's input directory.

  - `type: "container_upload"`
  - `file_id: string`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`

### Beta Content Block

- `BetaContentBlock = BetaTextBlock or BetaThinkingBlock or BetaRedactedThinkingBlock or 15 more`
  - `BetaTextBlock object`
    - `type: "text"`

      default: text

    - `citations: array of BetaTextCitation or null`

      Citations supporting the text block.

      The type of citation returned will depend on the type of document being cited. Citing a PDF results in `page_location`, plain text results in `char_location`, and content document results in `content_block_location`.

      - `BetaCitationCharLocation object`, described above
      - `BetaCitationPageLocation object`, described above
      - `BetaCitationContentBlockLocation object`, described above
      - `BetaCitationsWebSearchResultLocation object`, described above
      - `BetaCitationSearchResultLocation object`, described above
    - `text: string`
  - `BetaThinkingBlock object`
    - `type: "thinking"`

      default: thinking

    - `signature: string`

      A value used to verify that this thinking block was generated by Claude when it is passed back to the API.

      This is an opaque field and should not be interpreted or parsed. When passing thinking blocks back to the API (required when using tools with extended thinking), pass them back exactly as received, with this field intact.

      See [extended thinking](../../api-guides/build-with-claude/extended-thinking.md) for details.

    - `thinking: string`

      The text of Claude's thinking process for this block.

  - `BetaRedactedThinkingBlock object`
    - `type: "redacted_thinking"`

      default: redacted_thinking

    - `data: string`

      The contents of this redacted thinking block, returned when portions of the model's thinking were safety-redacted. This field is opaque and encrypted, with no readable content.

      Pass `redacted_thinking` blocks back to the API unchanged when continuing a multi-turn conversation.

      See [extended thinking](../../api-guides/build-with-claude/extended-thinking.md#redacted-thinking-blocks) for details.

  - `BetaToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: map[unknown]`
    - `name: string`

      minLength: 1

    - `caller: optional BetaDirectCaller or BetaServerToolCaller or BetaServerToolCaller20260120`
      - `BetaDirectCaller object`

        Tool invocation directly from the model.

        - `type: "direct"`
      - `BetaServerToolCaller object`

        Tool invocation generated by a server-side tool.

        - `type: "code_execution_20250825"`
        - `tool_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

      - `BetaServerToolCaller20260120 object`
        - `type: "code_execution_20260120"`
        - `tool_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `toolset_name: optional string or null`

      For a toolset member tool_use, the toolset family.

      minLength: 1, maxLength: 64, pattern: `^[a-zA-Z0-9_-]+$`

  - `BetaServerToolUseBlock object`
    - `type: "server_tool_use"`

      default: server_tool_use

    - `id: string`

      pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `input: map[unknown]`
    - `name: "advisor" or "web_search" or "web_fetch" or 5 more`
      - `"advisor"`
      - `"web_search"`
      - `"web_fetch"`
      - `"code_execution"`
      - `"bash_code_execution"`
      - `"text_editor_code_execution"`
      - `"tool_search_tool_regex"`
      - `"tool_search_tool_bm25"`
    - `caller: optional BetaDirectCaller or BetaServerToolCaller or BetaServerToolCaller20260120`
      - `BetaDirectCaller object`

        Tool invocation directly from the model.

      - `BetaServerToolCaller object`

        Tool invocation generated by a server-side tool.

      - `BetaServerToolCaller20260120 object`
  - `BetaWebSearchToolResultBlock object`
    - `type: "web_search_tool_result"`

      default: web_search_tool_result

    - `content: BetaWebSearchToolResultBlockContent`
      - `BetaWebSearchToolResultErrorObject object`
        - `type: "web_search_tool_result_error"`

          default: web_search_tool_result_error

        - `error_code: BetaWebSearchToolResultErrorCode`
          - `"invalid_tool_input"`
          - `"unavailable"`
          - `"max_uses_exceeded"`
          - `"too_many_requests"`
          - `"query_too_long"`
          - `"request_too_large"`
      - `array of BetaWebSearchResultBlock`
        - `type: "web_search_result"`

          default: web_search_result

        - `encrypted_content: string`
        - `page_age: string or null`
        - `title: string`
        - `url: string`
    - `tool_use_id: string`

      pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `caller: optional BetaDirectCaller or BetaServerToolCaller or BetaServerToolCaller20260120`
      - `BetaDirectCaller object`

        Tool invocation directly from the model.

      - `BetaServerToolCaller object`

        Tool invocation generated by a server-side tool.

      - `BetaServerToolCaller20260120 object`
  - `BetaWebFetchToolResultBlock object`
    - `type: "web_fetch_tool_result"`

      default: web_fetch_tool_result

    - `content: BetaWebFetchToolResultErrorBlock or BetaWebFetchBlock`
      - `BetaWebFetchToolResultErrorBlock object`
        - `type: "web_fetch_tool_result_error"`

          default: web_fetch_tool_result_error

        - `error_code: BetaWebFetchToolResultErrorCode`
          - `"invalid_tool_input"`
          - `"url_too_long"`
          - `"url_not_allowed"`
          - `"url_not_in_prior_context"`
          - `"url_not_accessible"`
          - `"unsupported_content_type"`
          - `"too_many_requests"`
          - `"max_uses_exceeded"`
          - `"unavailable"`
          - `"content_too_large"`
      - `BetaWebFetchBlock object`
        - `type: "web_fetch_result"`

          default: web_fetch_result

        - `content: BetaDocumentBlock`
          - `type: "document"`

            default: document

          - `citations: BetaCitationConfig or null`

            Citation configuration for the document

            - `enabled: boolean`

              default: false

          - `source: BetaBase64PDFSource or BetaPlainTextSource`
            - `BetaBase64PDFSource object`
              - `type: "base64"`
              - `data: string`

                format: byte

              - `media_type: "application/pdf"`
            - `BetaPlainTextSource object`
              - `type: "text"`
              - `data: string`
              - `media_type: "text/plain"`
          - `title: string or null`

            The title of the document

        - `retrieved_at: string or null`

          ISO 8601 timestamp when the content was retrieved

        - `url: string`

          Fetched content URL

    - `tool_use_id: string`

      pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `caller: optional BetaDirectCaller or BetaServerToolCaller or BetaServerToolCaller20260120`
      - `BetaDirectCaller object`

        Tool invocation directly from the model.

      - `BetaServerToolCaller object`

        Tool invocation generated by a server-side tool.

      - `BetaServerToolCaller20260120 object`
  - `BetaAdvisorToolResultBlock object`, described above
  - `BetaCodeExecutionToolResultBlock object`, described above
  - `BetaBashCodeExecutionToolResultBlock object`, described above
  - `BetaTextEditorCodeExecutionToolResultBlock object`
    - `type: "text_editor_code_execution_tool_result"`

      default: text_editor_code_execution_tool_result

    - `content: BetaTextEditorCodeExecutionToolResultErrorObject or BetaTextEditorCodeExecutionViewResultBlock or BetaTextEditorCodeExecutionCreateResultBlock or BetaTextEditorCodeExecutionStrReplaceResultBlock`
      - `BetaTextEditorCodeExecutionToolResultErrorObject object`
        - `type: "text_editor_code_execution_tool_result_error"`

          default: text_editor_code_execution_tool_result_error

        - `error_code: "invalid_tool_input" or "unavailable" or "too_many_requests" or 2 more`
          - `"invalid_tool_input"`
          - `"unavailable"`
          - `"too_many_requests"`
          - `"execution_time_exceeded"`
          - `"file_not_found"`
        - `error_message: string or null`
      - `BetaTextEditorCodeExecutionViewResultBlock object`
        - `type: "text_editor_code_execution_view_result"`

          default: text_editor_code_execution_view_result

        - `content: string`
        - `file_type: "text" or "image" or "pdf"`
          - `"text"`
          - `"image"`
          - `"pdf"`
        - `num_lines: number or null`
        - `start_line: number or null`
        - `total_lines: number or null`
      - `BetaTextEditorCodeExecutionCreateResultBlock object`
        - `type: "text_editor_code_execution_create_result"`

          default: text_editor_code_execution_create_result

        - `is_file_update: boolean`
      - `BetaTextEditorCodeExecutionStrReplaceResultBlock object`
        - `type: "text_editor_code_execution_str_replace_result"`

          default: text_editor_code_execution_str_replace_result

        - `lines: array of string or null`
        - `new_lines: number or null`
        - `new_start: number or null`
        - `old_lines: number or null`
        - `old_start: number or null`
    - `tool_use_id: string`

      pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `BetaToolSearchToolResultBlock object`
    - `type: "tool_search_tool_result"`

      default: tool_search_tool_result

    - `content: BetaToolSearchToolResultErrorObject or BetaToolSearchToolSearchResultBlock`
      - `BetaToolSearchToolResultErrorObject object`
        - `type: "tool_search_tool_result_error"`

          default: tool_search_tool_result_error

        - `error_code: "invalid_tool_input" or "unavailable" or "too_many_requests" or "execution_time_exceeded"`
          - `"invalid_tool_input"`
          - `"unavailable"`
          - `"too_many_requests"`
          - `"execution_time_exceeded"`
        - `error_message: string or null`
      - `BetaToolSearchToolSearchResultBlock object`
        - `type: "tool_search_tool_search_result"`

          default: tool_search_tool_search_result

        - `tool_references: array of BetaToolReferenceBlock`
          - `type: "tool_reference"`

            default: tool_reference

          - `tool_name: string`

            minLength: 1, maxLength: 256, pattern: `^[a-zA-Z0-9_-]{1,256}$`

    - `tool_use_id: string`

      pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `BetaMCPToolUseBlock object`
    - `type: "mcp_tool_use"`

      default: mcp_tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: map[unknown]`
    - `name: string`

      The name of the MCP tool

    - `server_name: string`

      The name of the MCP server

  - `BetaMCPToolResultBlock object`
    - `type: "mcp_tool_result"`

      default: mcp_tool_result

    - `content: string or array of BetaMCPToolResultContent`
      - `string`
      - `BetaMCPToolResultBlockContent = array of BetaMCPToolResultContent`
        - `BetaTextBlock object`
        - `BetaMCPToolResultImageBlock object`

          An image that an MCP tool returned. A `text` block takes the place of an image that is left out.

          - `type: "image"`

            default: image

          - `source: BetaBase64ImageSource`

            The image's media type and base64 data.

            - `BetaBase64ImageSource object`, described above
    - `is_error: boolean`

      default: false

    - `tool_use_id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

  - `BetaContainerUploadBlock object`

    Response model for a file uploaded to the container.

    - `type: "container_upload"`

      default: container_upload

    - `file_id: string`
  - `BetaCompactionBlock object`, described above
  - `BetaFallbackBlock object`

    Marks the point in `content` where one model's output gives way to the next.

    One block appears per hop where a preceding model actually ran this turn and
    declined. A turn where no preceding model ran and declined has no such
    boundary and carries no block — the signal for whether a fallback model
    served the response is the presence of a `fallback_message` entry in
    `usage.iterations`, not this block.

    The block is treated like a server-tool content block for streaming: it
    arrives via the standard `content_block_start` / `content_block_stop`
    pair and carries no deltas.

    - `type: "fallback"`

      default: fallback

    - `from: BetaFallbackInfo`

      The model whose output ends at this point — the model that declined at this hop. When the declining hop is the requested model, its `model` echoes the top-level `model` string the caller sent (alias or canonical); when the declining hop is a fallback model, its `model` is that model's canonical id.

      - `model: Model`

        The model that will complete your prompt.

        See [models](../../api-guides/models/overview.md) for additional details and options.

    - `to: BetaFallbackInfo`

      The fallback model producing the content that follows this block. Its `model` is always the canonical id.

    - `trigger: BetaFallbackRefusalTrigger`

      What caused the `from` model to hand over at this hop.

      - `type: "refusal"`

        default: refusal

      - `category: "cyber" or "bio" or "frontier_llm" or 3 more or null`

        The policy category that triggered the `from` model's refusal at this hop. `null` when the refusal doesn't map to a named category. Same vocabulary as `stop_details.category`.

        - `"cyber"`

          The request could enable cyber harm, such as malware or exploit development. Benign cybersecurity work can also trigger this category.

        - `"bio"`

          The request could enable biological harm, such as dangerous lab methods. Beneficial life sciences work can also trigger this category.

        - `"frontier_llm"`

          The request may involve work that could speed up frontier AI development. Adjacent AI research work can also trigger this category.

        - `"reasoning_extraction"`

          The request asks the model to reproduce its internal reasoning in the response text. To get reasoning in a structured form instead, use [adaptive thinking](../../api-guides/build-with-claude/thinking/adaptive.md).

        - `"general_harms"`

          The request could be related to an area that was determined as harmful. Benign work might sometimes trigger this category.

        - `"cryptanalysis"`

          The request could help with research aimed at breaking widely used cryptography deployed in real-world systems, including legacy or deprecated schemes, or at solving the math problems that this cryptography relies on. Benign math and cybersecurity work can also trigger this category.

  - `BetaMCPToolListingBlock object`

    The tool listing the server fetched from an MCP server while producing
    this response. Send the assistant message back unchanged, this block
    included, so later requests use this listing instead of asking the MCP
    server again.

    - `type: "mcp_tool_listing"`

      default: mcp_tool_listing

    - `mcp_server_name: string`
    - `tools: array of BetaMCPTool`
      - `input_schema: map[unknown]`
      - `name: string`
      - `description: optional string`

### Beta Content Block Param

- `BetaContentBlockParam = BetaTextBlockParam or BetaImageBlockParam or BetaRequestDocumentBlock or 21 more`
  - `BetaTextBlockParam object`, described above
  - `BetaImageBlockParam object`, described above
  - `BetaRequestDocumentBlock object`, described above
  - `BetaSearchResultBlockParam object`, described above
  - `BetaThinkingBlockParam object`, described above
  - `BetaRedactedThinkingBlockParam object`
    - `type: "redacted_thinking"`
    - `data: string`

      The `data` value of this redacted thinking block, exactly as returned by the API in a previous response. Opaque and encrypted; pass it back unchanged.

  - `BetaToolUseBlockParam object`, described above
  - `BetaToolResultBlockParam object`, described above
  - `BetaServerToolUseBlockParam object`, described above
  - `BetaWebSearchToolResultBlockParam object`, described above
  - `BetaWebFetchToolResultBlockParam object`, described above
  - `BetaAdvisorToolResultBlockParam object`, described above
  - `BetaCodeExecutionToolResultBlockParam object`, described above
  - `BetaBashCodeExecutionToolResultBlockParam object`, described above
  - `BetaTextEditorCodeExecutionToolResultBlockParam object`, described above
  - `BetaToolSearchToolResultBlockParam object`, described above
  - `BetaMCPToolUseBlockParam object`, described above
  - `BetaRequestMCPToolResultBlockParam object`, described above
  - `BetaContainerUploadBlockParam object`, described above
  - `BetaCompactionBlockParam object`, described above
  - `BetaRequestToolAdditionBlock object`, described above
  - `BetaRequestToolRemovalBlock object`

    Mid-conversation directive to withdraw a tool.

    `tool` references a tool (or MCP toolset) by name: one declared in the
    request's `tools` or defined earlier in `messages`. It is no longer
    offered to the model from this point in the conversation onward.

  - `BetaMCPToolListingBlockParam object`, described above
  - `BetaFallbackBlockParam object`, described above

### Beta Content Block Source

- `BetaContentBlockSource object`
  - `type: "content"`
  - `content: string or array of BetaContentBlockSourceContent`
    - `string`
    - `BetaContentBlockSourceContent = array of BetaContentBlockSourceContent`
      - `BetaTextBlockParam object`, described above
      - `BetaImageBlockParam object`, described above

### Beta Content Block Source Content

- `BetaContentBlockSourceContent = BetaTextBlockParam or BetaImageBlockParam`, described above

### Beta Context Management Config

- `BetaContextManagementConfig object`
  - `edits: optional array of BetaClearToolUses20250919Edit or BetaClearThinking20251015Edit or BetaCompact20260112Edit`

    List of context management edits to apply

    - `BetaClearToolUses20250919Edit object`, described above
    - `BetaClearThinking20251015Edit object`, described above
    - `BetaCompact20260112Edit object`

      Automatically compact older context when reaching the configured trigger threshold.

      - `type: "compact_20260112"`
      - `instructions: optional string or null`

        Additional instructions for summarization.

      - `pause_after_compaction: optional boolean`

        Whether to pause after compaction and return the compaction block to the user.

      - `trigger: optional BetaInputTokensTrigger or null`

        When to trigger compaction. Defaults to 150000 input tokens.

### Beta Context Management Response

- `BetaContextManagementResponse object`
  - `applied_edits: array of BetaClearToolUses20250919EditResponse or BetaClearThinking20251015EditResponse`

    List of context management edits that were applied.

    - `BetaClearToolUses20250919EditResponse object`, described above
    - `BetaClearThinking20251015EditResponse object`, described above

### Beta Count Tokens Context Management Response

- `BetaCountTokensContextManagementResponse object`
  - `original_input_tokens: number`

    The original token count before context management was applied

### Beta Diagnostics

- `BetaDiagnostics object`

  Request-level diagnostics: why the prompt cache could not fully reuse
  the prefix of the request named by `diagnostics.previous_message_id`.

  - `cache_miss_reason: BetaCacheMissReason or null`

    Explains why the prompt cache could not fully reuse the prefix from the request identified by `diagnostics.previous_message_id`. `null` means diagnosis is still pending — the response was serialized before the background comparison completed.

    - `BetaCacheMissModelChanged object`, described above
    - `BetaCacheMissSystemChanged object`, described above
    - `BetaCacheMissToolsChanged object`, described above
    - `BetaCacheMissMessagesChanged object`, described above
    - `BetaCacheMissPreviousMessageNotFound object`, described above
    - `BetaCacheMissUnavailable object`, described above

### Beta Diagnostics Param

- `BetaDiagnosticsParam object`

  Request-level diagnostics. Currently carries the previous response
  id for prompt-cache divergence reporting.

  - `previous_message_id: optional string or null`

    The `id` (`msg_...`) from this client's previous /v1/messages response. The server compares that request's prompt fingerprint against this one and returns `diagnostics.cache_miss_reason` when the prompt-cache prefix could not be reused. Pass `null` on the first turn to opt in without a prior message to compare.

    maxLength: 256

### Beta Direct Caller

- `BetaDirectCaller object`

  Tool invocation directly from the model.

  - `type: "direct"`

### Beta Document Block

- `BetaDocumentBlock object`
  - `type: "document"`

    default: document

  - `citations: BetaCitationConfig or null`

    Citation configuration for the document

    - `enabled: boolean`

      default: false

  - `source: BetaBase64PDFSource or BetaPlainTextSource`
    - `BetaBase64PDFSource object`
      - `type: "base64"`
      - `data: string`

        format: byte

      - `media_type: "application/pdf"`
    - `BetaPlainTextSource object`
      - `type: "text"`
      - `data: string`
      - `media_type: "text/plain"`
  - `title: string or null`

    The title of the document

### Beta Encrypted Code Execution Result Block

- `BetaEncryptedCodeExecutionResultBlock object`, described above

### Beta Encrypted Code Execution Result Block Param

- `BetaEncryptedCodeExecutionResultBlockParam object`, described above

### Beta End Turn Stop Details

- `BetaEndTurnStopDetails object`

  The model reached a natural stopping point.

  - `type: "end_turn"`

    default: end_turn

### Beta Fallback Block

- `BetaFallbackBlock object`

  Marks the point in `content` where one model's output gives way to the next.

  One block appears per hop where a preceding model actually ran this turn and
  declined. A turn where no preceding model ran and declined has no such
  boundary and carries no block — the signal for whether a fallback model
  served the response is the presence of a `fallback_message` entry in
  `usage.iterations`, not this block.

  The block is treated like a server-tool content block for streaming: it
  arrives via the standard `content_block_start` / `content_block_stop`
  pair and carries no deltas.

  - `type: "fallback"`

    default: fallback

  - `from: BetaFallbackInfo`

    The model whose output ends at this point — the model that declined at this hop. When the declining hop is the requested model, its `model` echoes the top-level `model` string the caller sent (alias or canonical); when the declining hop is a fallback model, its `model` is that model's canonical id.

    - `model: Model`

      The model that will complete your prompt.

      See [models](../../api-guides/models/overview.md) for additional details and options.

      - `"claude-opus-5-6"`

        Powerful intelligence for coding, knowledge work, and long-running agents

      - `"claude-sonnet-5-6"`

        Efficient model for coding and agents

      - `"claude-fable-5-2"`

        Built for the most ambitious work in coding, enterprise workflows, and the sciences

      - `"claude-mythos-5-2"`

        Built for the most demanding cybersecurity and life sciences research, available through verification programs

      - `"claude-haiku-5-5"`

        Fastest model for high-volume, real-time tasks

      - `"claude-sonnet-5-5"`

        Efficient model for coding and agents

      - `"claude-fable-5-1"`

        Frontier intelligence for ambitious tasks across coding, scientific discovery, and enterprise workflows

      - `"claude-opus-5-5"`

        Powerful intelligence for coding, knowledge work, and long-running agents

      - `"claude-mythos-5-1"`

        Our most capable model for cybersecurity and biology research, available through trusted access programs

      - `"claude-sonnet-5"`

        Efficient model for coding and agents

      - `"claude-fable-5"`

        Next generation of intelligence for the hardest knowledge work and coding problems

      - `"claude-mythos-5"`

        Most capable model for cybersecurity and biology research

      - `"claude-opus-5"`

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-8"`

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-7"`

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-6"`

        Powerful intelligence for long-running agents and coding

      - `"claude-sonnet-4-6"`

        Best combination of speed and intelligence

      - `"claude-haiku-4-5"`
      - `"claude-haiku-4-5-20251001"`
      - `"claude-opus-4-5"`

        **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-5-20251101"`

        **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

        Powerful intelligence for long-running agents and coding

      - `string`
  - `to: BetaFallbackInfo`

    The fallback model producing the content that follows this block. Its `model` is always the canonical id.

  - `trigger: BetaFallbackRefusalTrigger`

    What caused the `from` model to hand over at this hop.

    - `type: "refusal"`

      default: refusal

    - `category: "cyber" or "bio" or "frontier_llm" or 3 more or null`

      The policy category that triggered the `from` model's refusal at this hop. `null` when the refusal doesn't map to a named category. Same vocabulary as `stop_details.category`.

      - `"cyber"`

        The request could enable cyber harm, such as malware or exploit development. Benign cybersecurity work can also trigger this category.

      - `"bio"`

        The request could enable biological harm, such as dangerous lab methods. Beneficial life sciences work can also trigger this category.

      - `"frontier_llm"`

        The request may involve work that could speed up frontier AI development. Adjacent AI research work can also trigger this category.

      - `"reasoning_extraction"`

        The request asks the model to reproduce its internal reasoning in the response text. To get reasoning in a structured form instead, use [adaptive thinking](../../api-guides/build-with-claude/thinking/adaptive.md).

      - `"general_harms"`

        The request could be related to an area that was determined as harmful. Benign work might sometimes trigger this category.

      - `"cryptanalysis"`

        The request could help with research aimed at breaking widely used cryptography deployed in real-world systems, including legacy or deprecated schemes, or at solving the math problems that this cryptography relies on. Benign math and cybersecurity work can also trigger this category.

### Beta Fallback Block Param

- `BetaFallbackBlockParam object`

  A `fallback` block echoed back from a prior response.

  Accepted in `messages[].content` and not rendered into the prompt; not
  validated against the request's `fallbacks` chain or top-level `model`.

  When you send the assistant turn back, keep this block in its
  original position. The block marks the boundary between content produced
  before and after a fallback hop, and the server relies on that boundary
  to validate the turn: when thinking runs flank the boundary, omitting
  the block merges them into one span the server cannot validate (the
  request is rejected), and moving it into the middle of a single run is
  likewise rejected; between non-thinking blocks the block's placement has
  no effect on thinking validation.

  Some blocks from before the turn's final `fallback` block must be left
  out when you send the turn back, and no `tool_result` is sent for a
  `tool_use` block you left out.

  See the [refusals and fallback guide](../../api-guides/build-with-claude/refusals-and-fallback.md#continuing-the-conversation) to learn which blocks to keep.

  - `type: "fallback"`
  - `from: BetaFallbackInfoParam`

    Identifies one hop of a fallback transition.

    - `model: Model`

      The model that will complete your prompt.

      See [models](../../api-guides/models/overview.md) for additional details and options.

      - `"claude-opus-5-6"`

        Powerful intelligence for coding, knowledge work, and long-running agents

      - `"claude-sonnet-5-6"`

        Efficient model for coding and agents

      - `"claude-fable-5-2"`

        Built for the most ambitious work in coding, enterprise workflows, and the sciences

      - `"claude-mythos-5-2"`

        Built for the most demanding cybersecurity and life sciences research, available through verification programs

      - `"claude-haiku-5-5"`

        Fastest model for high-volume, real-time tasks

      - `"claude-sonnet-5-5"`

        Efficient model for coding and agents

      - `"claude-fable-5-1"`

        Frontier intelligence for ambitious tasks across coding, scientific discovery, and enterprise workflows

      - `"claude-opus-5-5"`

        Powerful intelligence for coding, knowledge work, and long-running agents

      - `"claude-mythos-5-1"`

        Our most capable model for cybersecurity and biology research, available through trusted access programs

      - `"claude-sonnet-5"`

        Efficient model for coding and agents

      - `"claude-fable-5"`

        Next generation of intelligence for the hardest knowledge work and coding problems

      - `"claude-mythos-5"`

        Most capable model for cybersecurity and biology research

      - `"claude-opus-5"`

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-8"`

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-7"`

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-6"`

        Powerful intelligence for long-running agents and coding

      - `"claude-sonnet-4-6"`

        Best combination of speed and intelligence

      - `"claude-haiku-4-5"`
      - `"claude-haiku-4-5-20251001"`
      - `"claude-opus-4-5"`

        **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-5-20251101"`

        **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

        Powerful intelligence for long-running agents and coding

      - `string`
  - `to: BetaFallbackInfoParam`

    Identifies one hop of a fallback transition.

  - `trigger: optional unknown`

    The response block's `trigger`, echoed verbatim. Accepted and ignored by the server; any object or `null` is allowed.

### Beta Fallback Credit Not Applied

- `BetaFallbackCreditNotApplied object`

  No reprice was applied; `reason` says why.

  - `type: "not_applied"`

    default: not_applied

  - `reason: "body_mismatch" or "continuation_excluded" or "continuation_only" or 9 more`

    Why the reprice was not applied.

    A closed enum; additions to the redemption-check vocabulary arrive as
    deliberate schema updates.

    - `"body_mismatch"`
    - `"continuation_excluded"`
    - `"continuation_only"`
    - `"expired"`
    - `"invalid_target_model"`
    - `"not_enabled"`
    - `"reprice_unavailable"`
    - `"temporarily_unavailable"`
    - `"variant_fields_present"`
    - `"wrong_organization"`
    - `"wrong_platform"`
    - `"wrong_workspace"`
  - `remove_to_redeem: optional array of string or null`

    Request fields to remove before retrying, so the retry can redeem this
    token.

    Present exactly when `reason` is `variant_fields_present` — never null,
    never an empty array; absent otherwise. Fields are named only from your own request, and only after
    the sealed variant hash matched. A served best-effort retry has already
    been billed at normal price; nothing redeems retroactively, but a corrected
    re-send inside the token's five-minute window can still redeem.

### Beta Fallback Credit Redeemed

- `BetaFallbackCreditRedeemed object`

  The reprice was applied: the retry is billed as if the conversation
  had been on the retry model all along.

  - `type: "redeemed"`

    default: redeemed

### Beta Fallback Credit Token Param

- `BetaFallbackCreditTokenParam object`

  Object form of `fallback_credit_token`: the token plus a redemption
  mode.

  Requires `anthropic-beta: fallback-credit-2026-07-01`; without that
  header the field accepts the bare string only. The bare string and the
  mode-less object are equivalent (both select `strict`), so wrapping
  an existing token changes nothing by itself.

  - `token: string`

    The opaque `fallback_credit_token` from a prior refusal's `stop_details` — the same string the bare-string form carries.

    minLength: 1, maxLength: 2048

  - `mode: optional "strict" or "best_effort"`

    How a failing token affects the retry. `strict` (the default, and the bare-string behavior): a failing redemption is a 400 and the retry is not served. `best_effort`: the retry is served either way — a token-layer failure no longer rejects the request; the retry proceeds at normal price and the outcome is reported on the response's `usage.fallback_credit`. Two failures stay hard in both modes: a malformed token, and combining `fallback_credit_token` with `fallbacks`.

    - `"strict"`
    - `"best_effort"`

### Beta Fallback Credit Usage

- `BetaFallbackCreditUsage object`

  Outcome of the `fallback_credit_token` presented on this request.

  - `status: BetaFallbackCreditRedeemed or BetaFallbackCreditNotApplied`

    Whether the fallback-credit reprice was applied to this response's billing.

    A union discriminated on `type`. `redeemed`: the retry is billed as if
    the conversation had been on the retry model all along — including when the
    resulting shift is zero because there was nothing to move. `not_applied`:
    no reprice was applied; the arm's `reason` says why.

    - `BetaFallbackCreditRedeemed object`

      The reprice was applied: the retry is billed as if the conversation
      had been on the retry model all along.

      - `type: "redeemed"`

        default: redeemed

    - `BetaFallbackCreditNotApplied object`, described above

### Beta Fallback Info

- `BetaFallbackInfo object`

  Identifies one hop of a fallback transition.

  - `model: Model`

    The model that will complete your prompt.

    See [models](../../api-guides/models/overview.md) for additional details and options.

    - `"claude-opus-5-6"`

      Powerful intelligence for coding, knowledge work, and long-running agents

    - `"claude-sonnet-5-6"`

      Efficient model for coding and agents

    - `"claude-fable-5-2"`

      Built for the most ambitious work in coding, enterprise workflows, and the sciences

    - `"claude-mythos-5-2"`

      Built for the most demanding cybersecurity and life sciences research, available through verification programs

    - `"claude-haiku-5-5"`

      Fastest model for high-volume, real-time tasks

    - `"claude-sonnet-5-5"`

      Efficient model for coding and agents

    - `"claude-fable-5-1"`

      Frontier intelligence for ambitious tasks across coding, scientific discovery, and enterprise workflows

    - `"claude-opus-5-5"`

      Powerful intelligence for coding, knowledge work, and long-running agents

    - `"claude-mythos-5-1"`

      Our most capable model for cybersecurity and biology research, available through trusted access programs

    - `"claude-sonnet-5"`

      Efficient model for coding and agents

    - `"claude-fable-5"`

      Next generation of intelligence for the hardest knowledge work and coding problems

    - `"claude-mythos-5"`

      Most capable model for cybersecurity and biology research

    - `"claude-opus-5"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-8"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-7"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-6"`

      Powerful intelligence for long-running agents and coding

    - `"claude-sonnet-4-6"`

      Best combination of speed and intelligence

    - `"claude-haiku-4-5"`
    - `"claude-haiku-4-5-20251001"`
    - `"claude-opus-4-5"`

      **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-5-20251101"`

      **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

      Powerful intelligence for long-running agents and coding

    - `string`

### Beta Fallback Info Param

- `BetaFallbackInfoParam object`

  Identifies one hop of a fallback transition.

  - `model: Model`

    The model that will complete your prompt.

    See [models](../../api-guides/models/overview.md) for additional details and options.

    - `"claude-opus-5-6"`

      Powerful intelligence for coding, knowledge work, and long-running agents

    - `"claude-sonnet-5-6"`

      Efficient model for coding and agents

    - `"claude-fable-5-2"`

      Built for the most ambitious work in coding, enterprise workflows, and the sciences

    - `"claude-mythos-5-2"`

      Built for the most demanding cybersecurity and life sciences research, available through verification programs

    - `"claude-haiku-5-5"`

      Fastest model for high-volume, real-time tasks

    - `"claude-sonnet-5-5"`

      Efficient model for coding and agents

    - `"claude-fable-5-1"`

      Frontier intelligence for ambitious tasks across coding, scientific discovery, and enterprise workflows

    - `"claude-opus-5-5"`

      Powerful intelligence for coding, knowledge work, and long-running agents

    - `"claude-mythos-5-1"`

      Our most capable model for cybersecurity and biology research, available through trusted access programs

    - `"claude-sonnet-5"`

      Efficient model for coding and agents

    - `"claude-fable-5"`

      Next generation of intelligence for the hardest knowledge work and coding problems

    - `"claude-mythos-5"`

      Most capable model for cybersecurity and biology research

    - `"claude-opus-5"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-8"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-7"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-6"`

      Powerful intelligence for long-running agents and coding

    - `"claude-sonnet-4-6"`

      Best combination of speed and intelligence

    - `"claude-haiku-4-5"`
    - `"claude-haiku-4-5-20251001"`
    - `"claude-opus-4-5"`

      **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-5-20251101"`

      **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

      Powerful intelligence for long-running agents and coding

    - `string`

### Beta Fallback Message Iteration Usage

- `BetaFallbackMessageIterationUsage object`

  Token usage for the fallback-model attempt of a server-side fallback request.

  The terminal entry of a fallback-served turn: when a fallback hop's
  output is the returned message, the entry for the iteration that
  completed it carries this type in place of `message`. A declined hop
  and the serving hop's earlier tool-loop iterations produce `message`
  entries. Whether a fallback model served the response is signalled by
  the presence of this entry in `usage.iterations`.

  - `type: "fallback_message"`

    Usage for the fallback-model attempt that served the response

    default: fallback_message

  - `cache_creation: BetaCacheCreation or null`

    Breakdown of cached tokens by TTL

    - `ephemeral_1h_input_tokens: number`

      The number of input tokens used to create the 1 hour cache entry.

      default: 0, minimum: 0

    - `ephemeral_5m_input_tokens: number`

      The number of input tokens used to create the 5 minute cache entry.

      default: 0, minimum: 0

  - `cache_creation_input_tokens: number`

    The number of input tokens used to create the cache entry.

    default: 0, minimum: 0

  - `cache_read_input_tokens: number`

    The number of input tokens read from the cache.

    default: 0, minimum: 0

  - `input_tokens: number`

    The number of input tokens which were used.

    minimum: 0

  - `model: Model`

    The model that will complete your prompt.

    See [models](../../api-guides/models/overview.md) for additional details and options.

    - `"claude-opus-5-6"`

      Powerful intelligence for coding, knowledge work, and long-running agents

    - `"claude-sonnet-5-6"`

      Efficient model for coding and agents

    - `"claude-fable-5-2"`

      Built for the most ambitious work in coding, enterprise workflows, and the sciences

    - `"claude-mythos-5-2"`

      Built for the most demanding cybersecurity and life sciences research, available through verification programs

    - `"claude-haiku-5-5"`

      Fastest model for high-volume, real-time tasks

    - `"claude-sonnet-5-5"`

      Efficient model for coding and agents

    - `"claude-fable-5-1"`

      Frontier intelligence for ambitious tasks across coding, scientific discovery, and enterprise workflows

    - `"claude-opus-5-5"`

      Powerful intelligence for coding, knowledge work, and long-running agents

    - `"claude-mythos-5-1"`

      Our most capable model for cybersecurity and biology research, available through trusted access programs

    - `"claude-sonnet-5"`

      Efficient model for coding and agents

    - `"claude-fable-5"`

      Next generation of intelligence for the hardest knowledge work and coding problems

    - `"claude-mythos-5"`

      Most capable model for cybersecurity and biology research

    - `"claude-opus-5"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-8"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-7"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-6"`

      Powerful intelligence for long-running agents and coding

    - `"claude-sonnet-4-6"`

      Best combination of speed and intelligence

    - `"claude-haiku-4-5"`
    - `"claude-haiku-4-5-20251001"`
    - `"claude-opus-4-5"`

      **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-5-20251101"`

      **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

      Powerful intelligence for long-running agents and coding

    - `string`
  - `output_tokens: number`

    The number of output tokens which were used.

    minimum: 0

### Beta Fallback Param

- `BetaFallbackParam object`

  One entry in the `fallbacks` chain on a `/v1/messages` request.

  `model` is required. The override fields (`max_tokens`, `thinking`,
  `output_config`, and `speed`) set the corresponding parameter for this
  attempt only and are validated as if the request were made to `model`.
  Any other key is rejected at parse time.

  - `model: Model`

    The model that will complete your prompt.

    See [models](../../api-guides/models/overview.md) for additional details and options.

    - `"claude-opus-5-6"`

      Powerful intelligence for coding, knowledge work, and long-running agents

    - `"claude-sonnet-5-6"`

      Efficient model for coding and agents

    - `"claude-fable-5-2"`

      Built for the most ambitious work in coding, enterprise workflows, and the sciences

    - `"claude-mythos-5-2"`

      Built for the most demanding cybersecurity and life sciences research, available through verification programs

    - `"claude-haiku-5-5"`

      Fastest model for high-volume, real-time tasks

    - `"claude-sonnet-5-5"`

      Efficient model for coding and agents

    - `"claude-fable-5-1"`

      Frontier intelligence for ambitious tasks across coding, scientific discovery, and enterprise workflows

    - `"claude-opus-5-5"`

      Powerful intelligence for coding, knowledge work, and long-running agents

    - `"claude-mythos-5-1"`

      Our most capable model for cybersecurity and biology research, available through trusted access programs

    - `"claude-sonnet-5"`

      Efficient model for coding and agents

    - `"claude-fable-5"`

      Next generation of intelligence for the hardest knowledge work and coding problems

    - `"claude-mythos-5"`

      Most capable model for cybersecurity and biology research

    - `"claude-opus-5"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-8"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-7"`

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-6"`

      Powerful intelligence for long-running agents and coding

    - `"claude-sonnet-4-6"`

      Best combination of speed and intelligence

    - `"claude-haiku-4-5"`
    - `"claude-haiku-4-5-20251001"`
    - `"claude-opus-4-5"`

      **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

      Powerful intelligence for long-running agents and coding

    - `"claude-opus-4-5-20251101"`

      **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

      Powerful intelligence for long-running agents and coding

    - `string`
  - `max_tokens: optional number or null`

    The `max_tokens` for the fallback attempt that uses this `fallbacks` entry's `model`, in place of the request's `max_tokens`. If you leave it out or set it to `null`, the attempt uses the request's `max_tokens`.

    See the [refusals and fallback guide](../../api-guides/build-with-claude/refusals-and-fallback.md#naming-your-own-fallback-models) to learn more about fallback entries.

  - `output_config: optional BetaOutputConfig or null`

    Output parameters for the fallback attempt that uses this `fallbacks` entry's `model`, combined with the request's `output_config` one field at a time.

    - `format`: If you leave it out, the attempt uses the request's `format`. If you set it to `null`, the attempt runs without a format.
    - `effort`: If you leave it out, the attempt uses the request's `effort` when `model` supports that level with the attempt's `thinking`. If the request doesn't set `effort`, if `model` doesn't support the level, or if you set `effort` to `null`, the attempt runs at the default effort of `model`.
    - `task_budget`: If you leave it out, the attempt uses the request's `task_budget` when `model` accepts a task budget of that size. If the request doesn't set `task_budget`, if `model` doesn't accept it, or if you set `task_budget` to `null`, the attempt runs without a task budget.

    Set `output_config` to `null` to run the attempt without a format or a task budget, at the default effort of `model`.

    These rules apply with the `server-side-fallback-2026-07-01` beta header.

    - `effort: optional "low" or "medium" or "high" or 2 more or null`

      How much effort the model should put into its response. Higher effort levels may result in more thorough analysis but take longer.

      Valid values are `low`, `medium`, `high`, `xhigh`, or `max`.

      - `"low"`
      - `"medium"`
      - `"high"`
      - `"xhigh"`
      - `"max"`
    - `format: optional BetaJSONOutputFormat or null`

      A schema to specify Claude's output format in responses. See [structured outputs](../../api-guides/build-with-claude/structured-outputs.md)

      - `type: "json_schema"`
      - `schema: map[unknown]`

        The JSON schema of the format

    - `task_budget: optional BetaTokenTaskBudget or null`

      Configuration for token budget tracking across contexts.

      - `type: "tokens"`

        The budget type. Currently only 'tokens' is supported.

      - `total: number`

        Total token budget across all contexts in the session.

        minimum: 1024

      - `remaining: optional number or null`

        Remaining tokens in the budget. Use this to track usage across contexts when implementing compaction client-side. Defaults to total if not provided.

        minimum: 0

  - `speed: optional "standard" or "fast" or null`

    The inference speed mode for the fallback attempt that uses this `fallbacks` entry's `model`. If you leave it out, the attempt runs at `fast` speed only when the request sets `speed` to `fast` and your organization can use fast mode on `model`.

    Otherwise, or when you set this field to `null`, the attempt runs at `standard` speed.

    These rules apply with the `server-side-fallback-2026-07-01` beta header.

    - `"standard"`
    - `"fast"`
  - `thinking: optional BetaThinkingConfigEnabled or BetaThinkingConfigDisabled or BetaThinkingConfigBetweenTools or BetaThinkingConfigAdaptive or null`

    The thinking configuration for the fallback attempt that uses this `fallbacks` entry's `model`. If you leave it out, the attempt uses the request's `thinking` when `model` supports that thinking `type`.

    If you leave it out and the request's thinking `type` is `between_tools` but `model` doesn't support `between_tools`, the attempt uses `disabled` if `model` supports it. Otherwise, if `model` doesn't support the request's thinking `type`, if the request doesn't set `thinking`, or if you set this field to `null`, the attempt uses the thinking `type` that `model` uses when a request leaves out `thinking`. The request's `thinking.display` still applies where `model` allows it.

    These rules apply with the `server-side-fallback-2026-07-01` beta header.

    - `BetaThinkingConfigEnabled object`
      - `type: "enabled"`
      - `budget_tokens: number`

        Determines how many tokens Claude can use for its internal reasoning process. Larger budgets can enable more thorough analysis for complex problems, improving response quality.

        Must be ≥1024 and less than `max_tokens`.

        See [extended thinking](../../api-guides/build-with-claude/extended-thinking.md) for details.

        minimum: 1024

      - `block_binding: optional BetaThinkingBlockBinding or null`

        Controls for block binding: what happens when a thinking block this request sends back fails the conversation check. `null`, absent or an empty object means every default.

        - `prefix_mismatch_behavior: optional BetaThinkingPrefixMismatchBehavior or null`

          "error" (default) | "drop_block". What happens when a thinking block in `messages` fails the conversation check (it was created in a different conversation, or the messages before it have changed since). "error" fails the request with a 400 error. "drop_block" removes the failing blocks and the request proceeds; each removal is reported in `input_transformations`.

          - `"error"`
          - `"drop_block"`
      - `display: optional "summarized" or "omitted" or "updates" or "titles" or null`

        Controls how thinking content appears in the response. When set to `summarized`, thinking is returned normally. When set to `omitted`, thinking content is redacted but a signature is returned for multi-turn continuity. The default depends on the model; see [Controlling thinking display](../../api-guides/build-with-claude/thinking.md#controlling-thinking-display).

        - `"summarized"`
        - `"omitted"`
        - `"updates"`
        - `"titles"`
    - `BetaThinkingConfigDisabled object`
      - `type: "disabled"`
    - `BetaThinkingConfigBetweenTools object`
      - `type: "between_tools"`
    - `BetaThinkingConfigAdaptive object`
      - `type: "adaptive"`
      - `block_binding: optional BetaThinkingBlockBinding or null`

        Controls for block binding: what happens when a thinking block this request sends back fails the conversation check. `null`, absent or an empty object means every default.

      - `display: optional "summarized" or "omitted" or "updates" or "titles" or null`

        Controls how thinking content appears in the response. When set to `summarized`, thinking is returned normally. When set to `omitted`, thinking content is redacted but a signature is returned for multi-turn continuity. The default depends on the model; see [Controlling thinking display](../../api-guides/build-with-claude/thinking.md#controlling-thinking-display).

        - `"summarized"`
        - `"omitted"`
        - `"updates"`
        - `"titles"`

### Beta Fallback Refusal Trigger

- `BetaFallbackRefusalTrigger object`

  The `from` model declined for policy reasons.

  - `type: "refusal"`

    default: refusal

  - `category: "cyber" or "bio" or "frontier_llm" or 3 more or null`

    The policy category that triggered the `from` model's refusal at this hop. `null` when the refusal doesn't map to a named category. Same vocabulary as `stop_details.category`.

    - `"cyber"`

      The request could enable cyber harm, such as malware or exploit development. Benign cybersecurity work can also trigger this category.

    - `"bio"`

      The request could enable biological harm, such as dangerous lab methods. Beneficial life sciences work can also trigger this category.

    - `"frontier_llm"`

      The request may involve work that could speed up frontier AI development. Adjacent AI research work can also trigger this category.

    - `"reasoning_extraction"`

      The request asks the model to reproduce its internal reasoning in the response text. To get reasoning in a structured form instead, use [adaptive thinking](../../api-guides/build-with-claude/thinking/adaptive.md).

    - `"general_harms"`

      The request could be related to an area that was determined as harmful. Benign work might sometimes trigger this category.

    - `"cryptanalysis"`

      The request could help with research aimed at breaking widely used cryptography deployed in real-world systems, including legacy or deprecated schemes, or at solving the math problems that this cryptography relies on. Benign math and cybersecurity work can also trigger this category.

### Beta Fallbacks Param

- `BetaFallbacksParam = array of BetaFallbackParam or "default"`

  Opt-in server-side retry on one or more substitute models when the requested model declines for policy reasons. Tried in order: if the first entry also declines, the second is tried, and so on. Some models don't support fallbacks; on those models, a list of fallback models returns a 400 error. See [Server-side fallback](../../api-guides/build-with-claude/refusals-and-fallback.md#server-side-fallback). The string "default" requests the requested model's server-defined default fallback configuration. On a model that doesn't support fallbacks, the request runs on the requested model alone, so a declined request stays declined.

  - `array of BetaFallbackParam`
    - `model: Model`

      The model that will complete your prompt.

      See [models](../../api-guides/models/overview.md) for additional details and options.

      - `"claude-opus-5-6"`

        Powerful intelligence for coding, knowledge work, and long-running agents

      - `"claude-sonnet-5-6"`

        Efficient model for coding and agents

      - `"claude-fable-5-2"`

        Built for the most ambitious work in coding, enterprise workflows, and the sciences

      - `"claude-mythos-5-2"`

        Built for the most demanding cybersecurity and life sciences research, available through verification programs

      - `"claude-haiku-5-5"`

        Fastest model for high-volume, real-time tasks

      - `"claude-sonnet-5-5"`

        Efficient model for coding and agents

      - `"claude-fable-5-1"`

        Frontier intelligence for ambitious tasks across coding, scientific discovery, and enterprise workflows

      - `"claude-opus-5-5"`

        Powerful intelligence for coding, knowledge work, and long-running agents

      - `"claude-mythos-5-1"`

        Our most capable model for cybersecurity and biology research, available through trusted access programs

      - `"claude-sonnet-5"`

        Efficient model for coding and agents

      - `"claude-fable-5"`

        Next generation of intelligence for the hardest knowledge work and coding problems

      - `"claude-mythos-5"`

        Most capable model for cybersecurity and biology research

      - `"claude-opus-5"`

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-8"`

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-7"`

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-6"`

        Powerful intelligence for long-running agents and coding

      - `"claude-sonnet-4-6"`

        Best combination of speed and intelligence

      - `"claude-haiku-4-5"`
      - `"claude-haiku-4-5-20251001"`
      - `"claude-opus-4-5"`

        **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-5-20251101"`

        **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

        Powerful intelligence for long-running agents and coding

      - `string`
    - `max_tokens: optional number or null`

      The `max_tokens` for the fallback attempt that uses this `fallbacks` entry's `model`, in place of the request's `max_tokens`. If you leave it out or set it to `null`, the attempt uses the request's `max_tokens`.

      See the [refusals and fallback guide](../../api-guides/build-with-claude/refusals-and-fallback.md#naming-your-own-fallback-models) to learn more about fallback entries.

    - `output_config: optional BetaOutputConfig or null`

      Output parameters for the fallback attempt that uses this `fallbacks` entry's `model`, combined with the request's `output_config` one field at a time.

      - `format`: If you leave it out, the attempt uses the request's `format`. If you set it to `null`, the attempt runs without a format.
      - `effort`: If you leave it out, the attempt uses the request's `effort` when `model` supports that level with the attempt's `thinking`. If the request doesn't set `effort`, if `model` doesn't support the level, or if you set `effort` to `null`, the attempt runs at the default effort of `model`.
      - `task_budget`: If you leave it out, the attempt uses the request's `task_budget` when `model` accepts a task budget of that size. If the request doesn't set `task_budget`, if `model` doesn't accept it, or if you set `task_budget` to `null`, the attempt runs without a task budget.

      Set `output_config` to `null` to run the attempt without a format or a task budget, at the default effort of `model`.

      These rules apply with the `server-side-fallback-2026-07-01` beta header.

      - `effort: optional "low" or "medium" or "high" or 2 more or null`

        How much effort the model should put into its response. Higher effort levels may result in more thorough analysis but take longer.

        Valid values are `low`, `medium`, `high`, `xhigh`, or `max`.

        - `"low"`
        - `"medium"`
        - `"high"`
        - `"xhigh"`
        - `"max"`
      - `format: optional BetaJSONOutputFormat or null`

        A schema to specify Claude's output format in responses. See [structured outputs](../../api-guides/build-with-claude/structured-outputs.md)

        - `type: "json_schema"`
        - `schema: map[unknown]`

          The JSON schema of the format

      - `task_budget: optional BetaTokenTaskBudget or null`

        Configuration for token budget tracking across contexts.

        - `type: "tokens"`

          The budget type. Currently only 'tokens' is supported.

        - `total: number`

          Total token budget across all contexts in the session.

          minimum: 1024

        - `remaining: optional number or null`

          Remaining tokens in the budget. Use this to track usage across contexts when implementing compaction client-side. Defaults to total if not provided.

          minimum: 0

    - `speed: optional "standard" or "fast" or null`

      The inference speed mode for the fallback attempt that uses this `fallbacks` entry's `model`. If you leave it out, the attempt runs at `fast` speed only when the request sets `speed` to `fast` and your organization can use fast mode on `model`.

      Otherwise, or when you set this field to `null`, the attempt runs at `standard` speed.

      These rules apply with the `server-side-fallback-2026-07-01` beta header.

      - `"standard"`
      - `"fast"`
    - `thinking: optional BetaThinkingConfigEnabled or BetaThinkingConfigDisabled or BetaThinkingConfigBetweenTools or BetaThinkingConfigAdaptive or null`

      The thinking configuration for the fallback attempt that uses this `fallbacks` entry's `model`. If you leave it out, the attempt uses the request's `thinking` when `model` supports that thinking `type`.

      If you leave it out and the request's thinking `type` is `between_tools` but `model` doesn't support `between_tools`, the attempt uses `disabled` if `model` supports it. Otherwise, if `model` doesn't support the request's thinking `type`, if the request doesn't set `thinking`, or if you set this field to `null`, the attempt uses the thinking `type` that `model` uses when a request leaves out `thinking`. The request's `thinking.display` still applies where `model` allows it.

      These rules apply with the `server-side-fallback-2026-07-01` beta header.

      - `BetaThinkingConfigEnabled object`, described above
      - `BetaThinkingConfigDisabled object`
        - `type: "disabled"`
      - `BetaThinkingConfigBetweenTools object`
        - `type: "between_tools"`
      - `BetaThinkingConfigAdaptive object`, described above
  - `"default"`

### Beta File Document Source

- `BetaFileDocumentSource object`
  - `type: "file"`
  - `file_id: string`

### Beta File Image Source

- `BetaFileImageSource object`
  - `type: "file"`
  - `file_id: string`

### Beta Image Block Param

- `BetaImageBlockParam object`
  - `type: "image"`
  - `source: BetaBase64ImageSource or BetaURLImageSource or BetaFileImageSource`
    - `BetaBase64ImageSource object`, described above
    - `BetaURLImageSource object`
      - `type: "url"`
      - `url: string`
    - `BetaFileImageSource object`
      - `type: "file"`
      - `file_id: string`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `transformations: optional BetaImageTransformationsParam or null`

    Configures the transformations the server applies to this image before the model observes it. Each key names a condition the server transforms images for; its value selects the transformation applied. Omitted keys keep their default behavior, and an empty object is equivalent to omitting the field.

    - `oversized_image: optional "downsize" or "error"`

      What the server does when this image exceeds the model's maximum image size. `"downsize"` (the default) scales the image down to fit, which changes the dimensions the model observes without telling you. `"error"` instead rejects the request with a 400 error naming the image's dimensions and the largest dimensions that fit, so you can scale the image deliberately — your image is never silently scaled down.

      - `"downsize"`
      - `"error"`

### Beta Image Transformations Param

- `BetaImageTransformationsParam object`

  Configures the transformations the server applies to this image before the model observes it. Each key names a condition the server transforms images for; its value selects the transformation applied. Omitted keys keep their default behavior, and an empty object is equivalent to omitting the field.

  - `oversized_image: optional "downsize" or "error"`

    What the server does when this image exceeds the model's maximum image size. `"downsize"` (the default) scales the image down to fit, which changes the dimensions the model observes without telling you. `"error"` instead rejects the request with a 400 error naming the image's dimensions and the largest dimensions that fit, so you can scale the image deliberately — your image is never silently scaled down.

    - `"downsize"`
    - `"error"`

### Beta Incomplete Content Block

- `BetaIncompleteContentBlock = BetaIncompleteTextBlock or BetaIncompleteThinkingBlock or BetaIncompleteToolUseBlock or 2 more`
  - `BetaIncompleteTextBlock object`
    - `type: "incomplete_text"`

      default: incomplete_text

    - `citations: array of BetaTextCitation or null`
      - `BetaCitationCharLocation object`, described above
      - `BetaCitationPageLocation object`, described above
      - `BetaCitationContentBlockLocation object`, described above
      - `BetaCitationsWebSearchResultLocation object`, described above
      - `BetaCitationSearchResultLocation object`, described above
    - `text: string`
  - `BetaIncompleteThinkingBlock object`
    - `type: "incomplete_thinking"`

      default: incomplete_thinking

    - `thinking: string`
  - `BetaIncompleteToolUseBlock object`
    - `type: "incomplete_tool_use"`

      default: incomplete_tool_use

    - `name: string`
    - `partial_json: string`

      The input so far. It can be empty, and it can be invalid JSON.

    - `tool_use_id: string`
    - `toolset_name: string or null`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

      - `BetaDirectCaller object`

        Tool invocation directly from the model.

        - `type: "direct"`
      - `BetaServerToolCaller object`

        Tool invocation generated by a server-side tool.

        - `type: "code_execution_20250825"`
        - `tool_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

      - `BetaServerToolCaller20260120 object`
        - `type: "code_execution_20260120"`
        - `tool_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `BetaIncompleteServerToolUseBlock object`
    - `type: "incomplete_server_tool_use"`

      default: incomplete_server_tool_use

    - `name: string`
    - `partial_json: string`

      The input so far. It can be empty, and it can be invalid JSON.

    - `tool_use_id: string`
    - `caller: optional BetaToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaIncompleteMCPToolUseBlock object`
    - `type: "incomplete_mcp_tool_use"`

      default: incomplete_mcp_tool_use

    - `name: string`
    - `partial_json: string`

      The input so far. It can be empty, and it can be invalid JSON.

    - `server_name: string`
    - `tool_use_id: string`

### Beta Incomplete MCP Tool Use Block

- `BetaIncompleteMCPToolUseBlock object`, described above

### Beta Incomplete Server Tool Use Block

- `BetaIncompleteServerToolUseBlock object`
  - `type: "incomplete_server_tool_use"`

    default: incomplete_server_tool_use

  - `name: string`
  - `partial_json: string`

    The input so far. It can be empty, and it can be invalid JSON.

  - `tool_use_id: string`
  - `caller: optional BetaToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Incomplete Text Block

- `BetaIncompleteTextBlock object`, described above

### Beta Incomplete Thinking Block

- `BetaIncompleteThinkingBlock object`
  - `type: "incomplete_thinking"`

    default: incomplete_thinking

  - `thinking: string`

### Beta Incomplete Tool Use Block

- `BetaIncompleteToolUseBlock object`, described above

### Beta Input JSON Delta

- `BetaInputJSONDelta object`
  - `type: "input_json_delta"`

    default: input_json_delta

  - `partial_json: string`

### Beta Input Tokens Clear At Least

- `BetaInputTokensClearAtLeast object`
  - `type: "input_tokens"`
  - `value: number`

    minimum: 0

### Beta Input Tokens Trigger

- `BetaInputTokensTrigger object`
  - `type: "input_tokens"`
  - `value: number`

    minimum: 1

### Beta Input Transformation

- `BetaInputTransformation = BetaThinkingDroppedInputTransformation or BetaThinkingMismatchAllowedInputTransformation`

  One entry of `input_transformations`: either a change the API made to the
  request's input before showing it to the model, or a block that failed a
  binding check and was still shown to the model unchanged. The `type` field
  says which.

  - `BetaThinkingDroppedInputTransformation object`
    - `type: "thinking_dropped"`

      Always `thinking_dropped` for this entry type.

      default: thinking_dropped

    - `path: string`

      Where the removed block was in your request, as `messages.{i}.content.{j}`:
      `i` indexes the `messages` array you sent and `j` that message's `content`
      array — the same form error messages use.

    - `reason: "model_binding_mismatch" or "prefix_binding_mismatch" or "organization_binding_mismatch" or "end_user_binding_mismatch"`

      Which binding check removed the block: `model_binding_mismatch` — it was
      created by a model whose reasoning the requested model may not read;
      `prefix_binding_mismatch` — the conversation before it differs from the
      conversation it was created in (the rest of that turn's consecutive thinking
      blocks are removed with it, each with this reason);
      `organization_binding_mismatch` — it was created under a different
      organization (an Anthropic organization, AWS account or Google Cloud project)
      and this organization is not one of its additional organizations;
      `end_user_binding_mismatch` — it was created for a different end user, or
      was removed by the consumer-organization binding. A block that would fail
      several checks reports one reason, in this order of precedence:
      `organization_binding_mismatch`, `end_user_binding_mismatch`,
      `model_binding_mismatch`, `prefix_binding_mismatch`.

      - `"model_binding_mismatch"`
      - `"prefix_binding_mismatch"`
      - `"organization_binding_mismatch"`
      - `"end_user_binding_mismatch"`
  - `BetaThinkingMismatchAllowedInputTransformation object`
    - `type: "thinking_mismatch_allowed"`

      Always `thinking_mismatch_allowed` for this entry type.

      default: thinking_mismatch_allowed

    - `path: string`

      Where the block is in your request, as `messages.{i}.content.{j}`:
      `i` indexes the `messages` array you sent and `j` that message's `content`
      array — the same form error messages use.

    - `reason: "model_binding_mismatch" or "prefix_binding_mismatch" or "organization_binding_mismatch" or "end_user_binding_mismatch"`

      Which binding check the block failed; the block was shown to the model all
      the same. Always `prefix_binding_mismatch` today — the conversation before
      the block differs from the conversation it was created in, or the block
      carries no record of one on a model that requires it. Were the check
      enforced for this request, the block would have been removed or the request
      rejected (`thinking.block_binding.prefix_mismatch_behavior`). A removal also
      takes the rest of that turn's consecutive thinking blocks, whereas here each
      block is checked on its own, so `thinking_mismatch_allowed` entries are a
      lower bound on what enforcement would remove.

      - `"model_binding_mismatch"`
      - `"prefix_binding_mismatch"`
      - `"organization_binding_mismatch"`
      - `"end_user_binding_mismatch"`

### Beta Iterations Usage

- `BetaIterationsUsage = array of BetaMessageIterationUsage or BetaCompactionIterationUsage or BetaAdvisorMessageIterationUsage or BetaFallbackMessageIterationUsage`

  Per-iteration token usage breakdown.

  Each entry represents one sampling iteration, with its own input/output token counts and cache statistics, discriminated by `type`. For `message` entries (model sampling iterations, such as the turns of a server-side tool use loop), this allows you to:

  - Calculate the context window size from the last `message` entry
  - Understand token accumulation across server-side tool use loops

  A `compaction` entry reports the token usage of the compaction operation itself — the server-side request that summarizes the context being closed — NOT the size of the context that was compacted away, and its token counts can be much smaller than that closed context (for example, a compaction that closes a ~200k-token context can report only a few thousand tokens). Do not derive the context window size from a `compaction` entry, even when it is the last entry. A `compaction` entry's tokens are not included in the top-level `usage` fields. When an input-token trigger is in effect (the default — 150,000 tokens unless configured otherwise), each `compaction` entry closes a context that had reached at least that threshold, though the context can exceed it by the final iteration's output and tool results.

  - `BetaMessageIterationUsage object`

    Token usage for a sampling iteration.

    - `type: "message"`

      Usage for a sampling iteration

      default: message

    - `cache_creation: BetaCacheCreation or null`

      Breakdown of cached tokens by TTL

      - `ephemeral_1h_input_tokens: number`

        The number of input tokens used to create the 1 hour cache entry.

        default: 0, minimum: 0

      - `ephemeral_5m_input_tokens: number`

        The number of input tokens used to create the 5 minute cache entry.

        default: 0, minimum: 0

    - `cache_creation_input_tokens: number`

      The number of input tokens used to create the cache entry.

      default: 0, minimum: 0

    - `cache_read_input_tokens: number`

      The number of input tokens read from the cache.

      default: 0, minimum: 0

    - `input_tokens: number`

      The number of input tokens which were used.

      minimum: 0

    - `model: Model or null`

      The model that will complete your prompt.

      See [models](../../api-guides/models/overview.md) for additional details and options.

      - `"claude-opus-5-6"`

        Powerful intelligence for coding, knowledge work, and long-running agents

      - `"claude-sonnet-5-6"`

        Efficient model for coding and agents

      - `"claude-fable-5-2"`

        Built for the most ambitious work in coding, enterprise workflows, and the sciences

      - `"claude-mythos-5-2"`

        Built for the most demanding cybersecurity and life sciences research, available through verification programs

      - `"claude-haiku-5-5"`

        Fastest model for high-volume, real-time tasks

      - `"claude-sonnet-5-5"`

        Efficient model for coding and agents

      - `"claude-fable-5-1"`

        Frontier intelligence for ambitious tasks across coding, scientific discovery, and enterprise workflows

      - `"claude-opus-5-5"`

        Powerful intelligence for coding, knowledge work, and long-running agents

      - `"claude-mythos-5-1"`

        Our most capable model for cybersecurity and biology research, available through trusted access programs

      - `"claude-sonnet-5"`

        Efficient model for coding and agents

      - `"claude-fable-5"`

        Next generation of intelligence for the hardest knowledge work and coding problems

      - `"claude-mythos-5"`

        Most capable model for cybersecurity and biology research

      - `"claude-opus-5"`

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-8"`

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-7"`

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-6"`

        Powerful intelligence for long-running agents and coding

      - `"claude-sonnet-4-6"`

        Best combination of speed and intelligence

      - `"claude-haiku-4-5"`
      - `"claude-haiku-4-5-20251001"`
      - `"claude-opus-4-5"`

        **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

        Powerful intelligence for long-running agents and coding

      - `"claude-opus-4-5-20251101"`

        **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

        Powerful intelligence for long-running agents and coding

      - `string`
    - `output_tokens: number`

      The number of output tokens which were used.

      minimum: 0

  - `BetaCompactionIterationUsage object`

    Token usage for a compaction iteration.

    - `type: "compaction"`

      Usage for a compaction iteration

      default: compaction

    - `cache_creation: BetaCacheCreation or null`

      Breakdown of cached tokens by TTL

    - `cache_creation_input_tokens: number`

      The number of input tokens used to create the cache entry.

      default: 0, minimum: 0

    - `cache_read_input_tokens: number`

      The number of input tokens read from the cache.

      default: 0, minimum: 0

    - `input_tokens: number`

      The number of input tokens which were used.

      minimum: 0

    - `output_tokens: number`

      The number of output tokens which were used.

      minimum: 0

  - `BetaAdvisorMessageIterationUsage object`

    Token usage for an advisor sub-inference iteration.

    - `type: "advisor_message"`

      Usage for an advisor sub-inference iteration

      default: advisor_message

    - `cache_creation: BetaCacheCreation or null`

      Breakdown of cached tokens by TTL

    - `cache_creation_input_tokens: number`

      The number of input tokens used to create the cache entry.

      default: 0, minimum: 0

    - `cache_read_input_tokens: number`

      The number of input tokens read from the cache.

      default: 0, minimum: 0

    - `input_tokens: number`

      The number of input tokens which were used.

      minimum: 0

    - `model: Model`

      The model that will complete your prompt.

      See [models](../../api-guides/models/overview.md) for additional details and options.

    - `output_tokens: number`

      The number of output tokens which were used.

      minimum: 0

  - `BetaFallbackMessageIterationUsage object`

    Token usage for the fallback-model attempt of a server-side fallback request.

    The terminal entry of a fallback-served turn: when a fallback hop's
    output is the returned message, the entry for the iteration that
    completed it carries this type in place of `message`. A declined hop
    and the serving hop's earlier tool-loop iterations produce `message`
    entries. Whether a fallback model served the response is signalled by
    the presence of this entry in `usage.iterations`.

    - `type: "fallback_message"`

      Usage for the fallback-model attempt that served the response

      default: fallback_message

    - `cache_creation: BetaCacheCreation or null`

      Breakdown of cached tokens by TTL

    - `cache_creation_input_tokens: number`

      The number of input tokens used to create the cache entry.

      default: 0, minimum: 0

    - `cache_read_input_tokens: number`

      The number of input tokens read from the cache.

      default: 0, minimum: 0

    - `input_tokens: number`

      The number of input tokens which were used.

      minimum: 0

    - `model: Model`

      The model that will complete your prompt.

      See [models](../../api-guides/models/overview.md) for additional details and options.

    - `output_tokens: number`

      The number of output tokens which were used.

      minimum: 0

### Beta JSON Output Format

- `BetaJSONOutputFormat object`
  - `type: "json_schema"`
  - `schema: map[unknown]`

    The JSON schema of the format

### Beta Max Tokens Stop Details

- `BetaMaxTokensStopDetails object`

  The response reached `max_tokens`.

  - `type: "max_tokens"`

    default: max_tokens

  - `resumption: BetaStopDetailsResumption`

    Whether this stop has a token.

    - `BetaResumptionAvailable object`

      This stop has a token.

      - `type: "available"`

        default: available

      - `token: string`

        Opaque token that continues the turn. Send the request again with the response's content at the end of `messages` in an `assistant` message, and `resumption` set to `{"type": "enabled", "token": "..."}`, using this value as the token.

        Store the token and send it back unchanged, within 24 hours. It can be far larger than the rest of the response, and its size and encoding can change.

    - `BetaResumptionUnavailable object`

      This stop has no token.

      - `type: "unavailable"`

        default: unavailable

### Beta MCP Tool

- `BetaMCPTool object`

  A tool as an MCP server lists it: its name on that server, its
  description, and its input schema.

  - `input_schema: map[unknown]`
  - `name: string`
  - `description: optional string`

### Beta MCP Tool Config

- `BetaMCPToolConfig object`

  Configuration for a specific tool in an MCP toolset.

  - `defer_loading: optional boolean`
  - `enabled: optional boolean`

### Beta MCP Tool Default Config

- `BetaMCPToolDefaultConfig object`

  Default configuration for tools in an MCP toolset.

  - `defer_loading: optional boolean`
  - `enabled: optional boolean`

### Beta MCP Tool Listing Block

- `BetaMCPToolListingBlock object`, described above

### Beta MCP Tool Listing Block Param

- `BetaMCPToolListingBlockParam object`, described above

### Beta MCP Tool Param

- `BetaMCPToolParam object`

  A tool as an MCP server lists it: its name on that server, its
  description, and its input schema.

  - `input_schema: map[unknown]`

    The tool's input schema as the MCP server lists it, verbatim.

  - `name: string`

    The tool's name as the MCP server lists it (not prefixed with the server name).

    minLength: 1

  - `description: optional string or null`

    The tool's description as the MCP server lists it.

### Beta MCP Tool Result Block

- `BetaMCPToolResultBlock object`
  - `type: "mcp_tool_result"`

    default: mcp_tool_result

  - `content: string or array of BetaMCPToolResultContent`
    - `string`
    - `BetaMCPToolResultBlockContent = array of BetaMCPToolResultContent`
      - `BetaTextBlock object`, described above
      - `BetaMCPToolResultImageBlock object`, described above
  - `is_error: boolean`

    default: false

  - `tool_use_id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

### Beta MCP Tool Result Content

- `BetaMCPToolResultContent = BetaTextBlock or BetaMCPToolResultImageBlock`
  - `BetaTextBlock object`, described above
  - `BetaMCPToolResultImageBlock object`, described above

### Beta MCP Tool Result Content Param

- `BetaMCPToolResultContentParam = BetaTextBlockParam or BetaMCPToolResultImageBlockParam`
  - `BetaTextBlockParam object`, described above
  - `BetaMCPToolResultImageBlockParam object`

    An image from an MCP tool's result, sent back from an earlier response.

    - `type: "image"`
    - `source: BetaBase64ImageSource`

      The image's media type and base64 data.

      - `BetaBase64ImageSource object`, described above
    - `transformations: optional BetaImageTransformationsParam or null`

      Configures the transformations the server applies to this image before the model observes it.

      - `oversized_image: optional "downsize" or "error"`

        What the server does when this image exceeds the model's maximum image size. `"downsize"` (the default) scales the image down to fit, which changes the dimensions the model observes without telling you. `"error"` instead rejects the request with a 400 error naming the image's dimensions and the largest dimensions that fit, so you can scale the image deliberately — your image is never silently scaled down.

        - `"downsize"`
        - `"error"`

### Beta MCP Tool Result Image Block

- `BetaMCPToolResultImageBlock object`, described above

### Beta MCP Tool Result Image Block Param

- `BetaMCPToolResultImageBlockParam object`, described above

### Beta MCP Tool Use Block

- `BetaMCPToolUseBlock object`, described above

### Beta MCP Tool Use Block Param

- `BetaMCPToolUseBlockParam object`
  - `type: "mcp_tool_use"`
  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: map[unknown]`
  - `name: string`
  - `server_name: string`

    The name of the MCP server

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`

### Beta MCP Toolset

- `BetaMCPToolset object`

  Configuration for a group of tools from an MCP server.

  Allows configuring enabled status and defer_loading for all tools
  from an MCP server, with optional per-tool overrides.

  - `type: "mcp_toolset"`
  - `mcp_server_name: string`

    Name of the MCP server to configure tools for

    minLength: 1, maxLength: 255

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `configs: optional map[BetaMCPToolConfig] or null`

    Configuration overrides for specific tools, keyed by tool name

    - `defer_loading: optional boolean`
    - `enabled: optional boolean`
  - `default_config: optional BetaMCPToolDefaultConfig`

    Default configuration applied to all tools from this server

    - `defer_loading: optional boolean`
    - `enabled: optional boolean`
  - `tools: optional array of BetaMCPToolParam or null`

    The server's tool listing, pinned: when present, the server is not asked for its tools before sampling and exactly these entries, with `default_config` and `configs` applied, are the toolset's tools. Copy it from the `mcp_tool_listing` block of an earlier response.

    - `input_schema: map[unknown]`

      The tool's input schema as the MCP server lists it, verbatim.

    - `name: string`

      The tool's name as the MCP server lists it (not prefixed with the server name).

      minLength: 1

    - `description: optional string or null`

      The tool's description as the MCP server lists it.

### Beta Memory Tool 20250818

- `BetaMemoryTool20250818 object`
  - `type: "memory_20250818"`
  - `name: "memory"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `input_examples: optional array of map[unknown]`
  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Beta Memory Tool 20250818 Command

- `BetaMemoryTool20250818Command = BetaMemoryTool20250818ViewCommand or BetaMemoryTool20250818CreateCommand or BetaMemoryTool20250818StrReplaceCommand or 3 more`
  - `BetaMemoryTool20250818ViewCommand object`
    - `command: "view"`

      Command type identifier

      default: view

    - `path: string`

      Path to directory or file to view

    - `view_range: optional array of number`

      Optional line range for viewing specific lines

      minItems: 2, maxItems: 2

  - `BetaMemoryTool20250818CreateCommand object`
    - `command: "create"`

      Command type identifier

      default: create

    - `file_text: string`

      Content to write to the file

    - `path: string`

      Path where the file should be created

  - `BetaMemoryTool20250818StrReplaceCommand object`
    - `command: "str_replace"`

      Command type identifier

      default: str_replace

    - `new_str: string`

      Text to replace with

    - `old_str: string`

      Text to search for and replace

    - `path: string`

      Path to the file where text should be replaced

  - `BetaMemoryTool20250818InsertCommand object`
    - `command: "insert"`

      Command type identifier

      default: insert

    - `insert_line: number`

      Line number where text should be inserted

      minimum: 1

    - `insert_text: string`

      Text to insert at the specified line

    - `path: string`

      Path to the file where text should be inserted

  - `BetaMemoryTool20250818DeleteCommand object`
    - `command: "delete"`

      Command type identifier

      default: delete

    - `path: string`

      Path to the file or directory to delete

  - `BetaMemoryTool20250818RenameCommand object`
    - `command: "rename"`

      Command type identifier

      default: rename

    - `new_path: string`

      New path for the file or directory

    - `old_path: string`

      Current path of the file or directory

### Beta Memory Tool 20250818 Create Command

- `BetaMemoryTool20250818CreateCommand object`, described above

### Beta Memory Tool 20250818 Delete Command

- `BetaMemoryTool20250818DeleteCommand object`, described above

### Beta Memory Tool 20250818 Insert Command

- `BetaMemoryTool20250818InsertCommand object`, described above

### Beta Memory Tool 20250818 Rename Command

- `BetaMemoryTool20250818RenameCommand object`, described above

### Beta Memory Tool 20250818 Str Replace Command

- `BetaMemoryTool20250818StrReplaceCommand object`, described above

### Beta Memory Tool 20250818 View Command

- `BetaMemoryTool20250818ViewCommand object`, described above

### Beta Message

- `BetaMessage object`
  - `type: "message"`

    Object type.

    For Messages, this is always `"message"`.

    default: message

  - `id: string`

    Unique object identifier.

    The format and length of IDs may change over time.

  - `container: BetaContainer or null`

    Information about the container used in this request.

    This will be non-null if a container tool (e.g. code execution) was used.

    - `id: string`

      Identifier for the container used in this request

    - `expires_at: string`

      The time at which the container will expire.

      format: date-time

    - `skills: array of BetaContainerSkill or null`

      Skills loaded in the container

      - `type: "anthropic" or "custom"`

        Type of skill - either 'anthropic' (built-in) or 'custom' (user-defined)

        - `"anthropic"`
        - `"custom"`
      - `skill_id: string`

        Skill ID

        minLength: 1, maxLength: 64

      - `version: string`

        The resolved version: a skill version ID for custom skills.

        minLength: 1, maxLength: 64

  - `content: array of BetaContentBlock`

    Content generated by the model.

    This is an array of content blocks, each of which has a `type` that determines its shape.

    Example:

    ```json
    [{"type": "text", "text": "Hi, I'm Claude."}]
    ```

    If the request input `messages` ended with an `assistant` turn, then the response `content` will continue directly from that last turn. You can use this to constrain the model's output.

    For example, if the input `messages` were:

    ```json
    [
      {"role": "user", "content": "What's the Greek name for Sun? (A) Sol (B) Helios (C) Sun"},
      {"role": "assistant", "content": "The best answer is ("}
    ]
    ```

    Then the response `content` might be:

    ```json
    [{"type": "text", "text": "B)"}]
    ```

    - `BetaTextBlock object`, described above
    - `BetaThinkingBlock object`, described above
    - `BetaRedactedThinkingBlock object`, described above
    - `BetaToolUseBlock object`, described above
    - `BetaServerToolUseBlock object`, described above
    - `BetaWebSearchToolResultBlock object`, described above
    - `BetaWebFetchToolResultBlock object`, described above
    - `BetaAdvisorToolResultBlock object`, described above
    - `BetaCodeExecutionToolResultBlock object`, described above
    - `BetaBashCodeExecutionToolResultBlock object`, described above
    - `BetaTextEditorCodeExecutionToolResultBlock object`, described above
    - `BetaToolSearchToolResultBlock object`, described above
    - `BetaMCPToolUseBlock object`, described above
    - `BetaMCPToolResultBlock object`, described above
    - `BetaContainerUploadBlock object`

      Response model for a file uploaded to the container.

      - `type: "container_upload"`

        default: container_upload

      - `file_id: string`
    - `BetaCompactionBlock object`, described above
    - `BetaFallbackBlock object`, described above
    - `BetaMCPToolListingBlock object`, described above
  - `context_management: BetaContextManagementResponse or null`

    Context management response.

    Information about context management strategies applied during the request.

    - `applied_edits: array of BetaClearToolUses20250919EditResponse or BetaClearThinking20251015EditResponse`

      List of context management edits that were applied.

      - `BetaClearToolUses20250919EditResponse object`, described above
      - `BetaClearThinking20251015EditResponse object`, described above
  - `diagnostics: BetaDiagnostics or null`

    Request-level diagnostics. `null` when the request did not supply `diagnostics`, or when it did and no prompt-cache divergence was detected.

    - `cache_miss_reason: BetaCacheMissReason or null`

      Explains why the prompt cache could not fully reuse the prefix from the request identified by `diagnostics.previous_message_id`. `null` means diagnosis is still pending — the response was serialized before the background comparison completed.

      - `BetaCacheMissModelChanged object`, described above
      - `BetaCacheMissSystemChanged object`, described above
      - `BetaCacheMissToolsChanged object`, described above
      - `BetaCacheMissMessagesChanged object`, described above
      - `BetaCacheMissPreviousMessageNotFound object`, described above
      - `BetaCacheMissUnavailable object`, described above
  - `model: Model`

    The model that will complete your prompt.

    See [models](../../api-guides/models/overview.md) for additional details and options.

  - `role: "assistant"`

    Conversational role of the generated message.

    This will always be `"assistant"`.

    default: assistant

  - `stop_details: BetaStopDetails or null`

    Structured information about why model output stopped.

    This is `null` when the `stop_reason` has no additional detail to report.

    - `BetaRefusalStopDetails object`

      Structured information about a refusal.

      - `type: "refusal"`

        default: refusal

      - `category: "cyber" or "bio" or "frontier_llm" or 3 more or null`

        The policy category that triggered the refusal.

        `null` when the refusal doesn't map to a named category.

        - `"cyber"`

          The request could enable cyber harm, such as malware or exploit development. Benign cybersecurity work can also trigger this category.

        - `"bio"`

          The request could enable biological harm, such as dangerous lab methods. Beneficial life sciences work can also trigger this category.

        - `"frontier_llm"`

          The request may involve work that could speed up frontier AI development. Adjacent AI research work can also trigger this category.

        - `"reasoning_extraction"`

          The request asks the model to reproduce its internal reasoning in the response text. To get reasoning in a structured form instead, use [adaptive thinking](../../api-guides/build-with-claude/thinking/adaptive.md).

        - `"general_harms"`

          The request could be related to an area that was determined as harmful. Benign work might sometimes trigger this category.

        - `"cryptanalysis"`

          The request could help with research aimed at breaking widely used cryptography deployed in real-world systems, including legacy or deprecated schemes, or at solving the math problems that this cryptography relies on. Benign math and cybersecurity work can also trigger this category.

      - `explanation: string or null`

        Human-readable explanation of the refusal.

        This text is not guaranteed to be stable. `null` when no explanation is available for the category.

      - `fallback_credit_token: string or null`

        Opaque code that refunds the cache-miss cost when retrying this refused
        request on the fallback model. Pass it as `fallback_credit_token` on the
        retry request. Expires 5 minutes after the refusal.

        The retry is sent either with the same request body (`system`, `messages`,
        `tools`, and other render-shaping fields), or with the same body plus one
        appended `assistant` message whose content is the partial text (with any
        trailing whitespace stripped from the final text block) and paired
        server-tool blocks from this refusal — which also authorizes that
        appended turn as an assistant-prefill continuation on models that otherwise
        disallow prefill. A token minted mid-server-tool-loop whose partial content
        was continuable may only be redeemed the second way — if a same-body retry
        is rejected with a 400 saying the token must be redeemed by continuing the
        partial response, retry the second way instead. Either way: same workspace,
        same platform; a mismatch is a 400. Resending a token for an already-warm
        prefix is permitted but yields no additional credit.

        `null` when the refused model isn't eligible for a fallback credit.

      - `fallback_has_prefill_claim: boolean or null`

        Whether the accompanying `fallback_credit_token` may be redeemed with the
        appended-assistant retry form. Only set when `fallback_credit_token` is
        present.

        `true`: retry by resending the same request body plus one appended
        `assistant` message whose content is this response's `content` with any
        trailing whitespace stripped from the final text block and unpaired
        `tool_use` blocks omitted (the same appended-turn shape described on
        `fallback_credit_token`), with the token attached. `false`: retry by
        resending the original request body unchanged, with the token attached —
        the appended-assistant form is not available for this refusal (no
        continuable partial content, or the request uses `output_format` or a
        `tool_choice` that forces tool use). One exception: when the request used
        `output_format` or a forced `tool_choice` and the refusal arrived after
        server tools (including MCP connector tools) had already executed, the
        token may not be redeemable by either retry form; if the exact-body retry
        is then rejected with a 400 saying the token must be redeemed by
        continuing the partial response, discard the token and retry without it.

        Advisory: if an appended-assistant retry is rejected with a 400 despite
        `true`, fall back to resending the original request body with the token.

      - `recommended_model: string or null`

        The server's suggested retry target for this refusal. Populated when a fallback attempt could not be made (the fallback model's rate limit was exhausted, or it was overloaded); names the fallback model the caller can retry directly. Null otherwise.

      - `resumption: BetaRefusalStopDetailsResumption or null`

        Whether another model can take over the turn with a token. `null` when the request does not enable `resumption`. When it is set, `fallback_credit_token` and `fallback_has_prefill_claim` are `null`.

        - `BetaResumptionAvailableOnOtherModel object`

          This refusal has a token for another model.

          - `type: "available_on_other_model"`

            default: available_on_other_model

          - `token: string`

            Opaque token that lets another model take over the turn. Send the request again with `model` set to a permitted fallback target of the model that refused, without `fallbacks`, and with `resumption` set to `{"type": "enabled", "token": "..."}`, using this value as the token. To continue the turn, end `messages` in all of the complete blocks of the turn. To start again, send none of them. The token expires 5 minutes after the refusal.

        - `BetaResumptionUnavailable object`

          This stop has no token.

          - `type: "unavailable"`

            default: unavailable

    - `BetaPauseStopDetails object`

      The server paused the turn. The caller continues it by sending the request again with the response's content at the end of `messages` in an `assistant` message. That request also sends the token, or disables `resumption`.

      - `type: "pause_turn"`

        default: pause_turn

      - `resumption: BetaStopDetailsResumption`

        Whether this stop has a token.

        - `BetaResumptionAvailable object`, described above
        - `BetaResumptionUnavailable object`

          This stop has no token.

    - `BetaMaxTokensStopDetails object`

      The response reached `max_tokens`.

      - `type: "max_tokens"`

        default: max_tokens

      - `resumption: BetaStopDetailsResumption`

        Whether this stop has a token.

    - `BetaServerTimeoutStopDetails object`

      The response reached the server timeout.

      - `type: "server_timeout"`

        default: server_timeout

      - `resumption: BetaStopDetailsResumption`

        Whether this stop has a token.

    - `BetaEndTurnStopDetails object`

      The model reached a natural stopping point.

      - `type: "end_turn"`

        default: end_turn

    - `BetaToolUseStopDetails object`

      The model called one or more tools.

      - `type: "tool_use"`

        default: tool_use

    - `BetaStopSequenceStopDetails object`

      The model wrote a stop sequence.

      - `type: "stop_sequence"`

        default: stop_sequence

    - `BetaCompactionStopDetails object`

      The server compacted the conversation.

      - `type: "compaction"`

        default: compaction

    - `BetaModelContextWindowExceededStopDetails object`

      The turn filled the model's context window.

      - `type: "model_context_window_exceeded"`

        default: model_context_window_exceeded

    - `BetaSchemaEnforcementFailedStopDetails object`

      The model's output didn't match your schema.

      - `type: "schema_enforcement_failed"`

        default: schema_enforcement_failed

  - `stop_reason: BetaStopReason or null`

    The reason the response stopped.

    Possible values:

    * `"end_turn"`: The model reached a natural stopping point.
    * `"max_tokens"`: The response reached your `max_tokens` limit or the model's maximum.
    * `"stop_sequence"`: The model generated one of your `stop_sequences`.
    * `"tool_use"`: The model called one or more tools.
    * `"pause_turn"`: The API paused a long-running turn. To continue, send the response back as-is in another request.
    * `"refusal"`: Streaming classifiers intervened to handle a possible policy violation.
    * `"model_context_window_exceeded"`: The model reached its context window limit.
    * `"schema_enforcement_failed"`: The model's output didn't match the schema of your output format or strict tool. Discard the response, and don't run its tool calls.

    This value is null only in the `message_start` event of a streaming response.

    - `"end_turn"`
    - `"max_tokens"`
    - `"stop_sequence"`
    - `"tool_use"`
    - `"pause_turn"`
    - `"server_timeout"`
    - `"compaction"`
    - `"refusal"`
    - `"model_context_window_exceeded"`
    - `"schema_enforcement_failed"`
  - `stop_sequence: string or null`

    Which custom stop sequence was generated, if any.

    This value will be a non-null string if one of your custom stop sequences was generated.

  - `usage: BetaUsage`

    Billing and rate-limit usage.

    Anthropic's API bills and rate-limits by token counts, as tokens represent the underlying cost to our systems.

    Under the hood, the API transforms requests into a format suitable for the model. The model's output then goes through a parsing stage before becoming an API response. As a result, the token counts in `usage` will not match one-to-one with the exact visible content of an API request or response.

    For example, `output_tokens` will be non-zero, even for an empty string response from Claude.

    Total input tokens in a request is the summation of `input_tokens`, `cache_creation_input_tokens`, and `cache_read_input_tokens`.

    - `cache_creation: BetaCacheCreation or null`

      Breakdown of cached tokens by TTL

      - `ephemeral_1h_input_tokens: number`

        The number of input tokens used to create the 1 hour cache entry.

        default: 0, minimum: 0

      - `ephemeral_5m_input_tokens: number`

        The number of input tokens used to create the 5 minute cache entry.

        default: 0, minimum: 0

    - `cache_creation_input_tokens: number or null`

      The number of input tokens used to create the cache entry.

      minimum: 0

    - `cache_read_input_tokens: number or null`

      The number of input tokens read from the cache.

      minimum: 0

    - `fallback_credit: BetaFallbackCreditUsage or null`

      Outcome of the `fallback_credit_token` presented on this request.

      Present on every response to a non-batch request that carried a
      `fallback_credit_token`, in either redemption mode; absent otherwise (batch
      items accept and ignore the token and carry no outcome object).

      - `status: BetaFallbackCreditRedeemed or BetaFallbackCreditNotApplied`

        Whether the fallback-credit reprice was applied to this response's billing.

        A union discriminated on `type`. `redeemed`: the retry is billed as if
        the conversation had been on the retry model all along — including when the
        resulting shift is zero because there was nothing to move. `not_applied`:
        no reprice was applied; the arm's `reason` says why.

        - `BetaFallbackCreditRedeemed object`

          The reprice was applied: the retry is billed as if the conversation
          had been on the retry model all along.

          - `type: "redeemed"`

            default: redeemed

        - `BetaFallbackCreditNotApplied object`, described above
    - `inference_geo: string or null`

      The geographic region where inference was performed for this request.

    - `input_tokens: number`

      The number of input tokens which were used.

      minimum: 0

    - `iterations: BetaIterationsUsage or null`

      Per-iteration token usage breakdown.

      Each entry represents one sampling iteration, with its own input/output token counts and cache statistics, discriminated by `type`. For `message` entries (model sampling iterations, such as the turns of a server-side tool use loop), this allows you to:

      - Calculate the context window size from the last `message` entry
      - Understand token accumulation across server-side tool use loops

      A `compaction` entry reports the token usage of the compaction operation itself — the server-side request that summarizes the context being closed — NOT the size of the context that was compacted away, and its token counts can be much smaller than that closed context (for example, a compaction that closes a ~200k-token context can report only a few thousand tokens). Do not derive the context window size from a `compaction` entry, even when it is the last entry. A `compaction` entry's tokens are not included in the top-level `usage` fields. When an input-token trigger is in effect (the default — 150,000 tokens unless configured otherwise), each `compaction` entry closes a context that had reached at least that threshold, though the context can exceed it by the final iteration's output and tool results.

      - `BetaMessageIterationUsage object`

        Token usage for a sampling iteration.

        - `type: "message"`

          Usage for a sampling iteration

          default: message

        - `cache_creation: BetaCacheCreation or null`

          Breakdown of cached tokens by TTL

        - `cache_creation_input_tokens: number`

          The number of input tokens used to create the cache entry.

          default: 0, minimum: 0

        - `cache_read_input_tokens: number`

          The number of input tokens read from the cache.

          default: 0, minimum: 0

        - `input_tokens: number`

          The number of input tokens which were used.

          minimum: 0

        - `model: Model or null`

          The model that will complete your prompt.

          See [models](../../api-guides/models/overview.md) for additional details and options.

        - `output_tokens: number`

          The number of output tokens which were used.

          minimum: 0

      - `BetaCompactionIterationUsage object`, described above
      - `BetaAdvisorMessageIterationUsage object`, described above
      - `BetaFallbackMessageIterationUsage object`, described above
    - `output_tokens: number`

      The number of output tokens which were used.

      minimum: 0

    - `output_tokens_details: BetaOutputTokensDetails or null`

      Breakdown of output tokens by category.

      `output_tokens` remains the inclusive, authoritative total used for billing.
      This object provides a read-only decomposition for observability — for example,
      how many of the billed output tokens were spent on internal reasoning that may
      have been summarized before being returned to you.

      - `thinking_tokens: number`

        Number of output tokens the model generated as internal reasoning, including
        the thinking-block delimiter tokens.

        Reflects the raw reasoning the model produced, not the (possibly shorter)
        summarized thinking text returned in the response body. It may differ from the model's exact
        generation count by a small number of tokens. Always ≤ `output_tokens`;
        `output_tokens - thinking_tokens` approximates the non-reasoning output.

        default: 0, minimum: 0

    - `server_tool_use: BetaServerToolUsage or null`

      The number of server tool requests.

      - `web_fetch_requests: number`

        The number of web fetch tool requests.

        default: 0, minimum: 0

      - `web_search_requests: number`

        The number of web search tool requests.

        default: 0, minimum: 0

    - `service_tier: "standard" or "priority" or "batch" or null`

      If the request used the priority, standard, or batch tier.

      - `"standard"`
      - `"priority"`
      - `"batch"`
    - `speed: "standard" or "fast" or null`

      The inference speed mode used for this request.

      - `"standard"`
      - `"fast"`
  - `incomplete_content: optional array of BetaIncompleteContentBlock`

    The block that was left out of `content` because the response stopped before the block finished. `[]` when no block was left out or the block is not shown, and in `message_start`: a streaming client builds the list from the block that closes with `incomplete: true`. Do not send an item back in a request.

    - `BetaIncompleteTextBlock object`
      - `type: "incomplete_text"`

        default: incomplete_text

      - `citations: array of BetaTextCitation or null`
        - `BetaCitationCharLocation object`
        - `BetaCitationPageLocation object`
        - `BetaCitationContentBlockLocation object`
        - `BetaCitationsWebSearchResultLocation object`
        - `BetaCitationSearchResultLocation object`
      - `text: string`
    - `BetaIncompleteThinkingBlock object`
      - `type: "incomplete_thinking"`

        default: incomplete_thinking

      - `thinking: string`
    - `BetaIncompleteToolUseBlock object`
      - `type: "incomplete_tool_use"`

        default: incomplete_tool_use

      - `name: string`
      - `partial_json: string`

        The input so far. It can be empty, and it can be invalid JSON.

      - `tool_use_id: string`
      - `toolset_name: string or null`
      - `caller: optional BetaToolUseCaller`

        Which party invoked the tool call: the model directly, or a server tool on its behalf.

        - `BetaDirectCaller object`

          Tool invocation directly from the model.

        - `BetaServerToolCaller object`

          Tool invocation generated by a server-side tool.

        - `BetaServerToolCaller20260120 object`
    - `BetaIncompleteServerToolUseBlock object`, described above
    - `BetaIncompleteMCPToolUseBlock object`, described above
  - `input_transformations: optional array of BetaInputTransformation or null`

    Changes the API made to the request's input before showing it to the model,
    and blocks that failed a binding check but were left unchanged: one entry per
    block, in request order. Two entry types today. `thinking_dropped` — a
    `thinking`, `redacted_thinking` or `connector_text` block from the request's
    `messages` that was removed from the prompt instead of being shown to the
    model because it failed a binding check. `thinking_mismatch_allowed` — a
    `thinking` or `redacted_thinking` block that failed the conversation check
    (the conversation before it differs from the one it was created in, or it
    carries no record of one on a model that requires it) and was shown to the
    model all the same, because that check is not enforced for this request.
    More entry types may be added over time; ignore types you do not recognize.

    Requires `anthropic-beta: thinking-binding-controls-2026-08-01`. Present on
    every such response from a model that supports extended thinking, as `[]`
    when there is no entry to report; without the beta, blocks are removed or
    left in place all the same but nothing is reported. Removed blocks contribute
    nothing to `usage.input_tokens`; blocks left in place count as sent. When
    streaming, the array is final in `message_start`; the final `message_delta`
    event carries it only when a server-side model fallback happened mid-stream,
    in which case it holds the serving model's entries and replaces the one in
    `message_start`.

    - `BetaThinkingDroppedInputTransformation object`, described above
    - `BetaThinkingMismatchAllowedInputTransformation object`, described above

### Beta Message Content Param

- `BetaMessageContentParam = string or array of BetaContentBlockParam`
  - `string`
  - `array of BetaContentBlockParam`
    - `BetaTextBlockParam object`, described above
    - `BetaImageBlockParam object`, described above
    - `BetaRequestDocumentBlock object`, described above
    - `BetaSearchResultBlockParam object`, described above
    - `BetaThinkingBlockParam object`, described above
    - `BetaRedactedThinkingBlockParam object`
      - `type: "redacted_thinking"`
      - `data: string`

        The `data` value of this redacted thinking block, exactly as returned by the API in a previous response. Opaque and encrypted; pass it back unchanged.

    - `BetaToolUseBlockParam object`, described above
    - `BetaToolResultBlockParam object`, described above
    - `BetaServerToolUseBlockParam object`, described above
    - `BetaWebSearchToolResultBlockParam object`, described above
    - `BetaWebFetchToolResultBlockParam object`, described above
    - `BetaAdvisorToolResultBlockParam object`, described above
    - `BetaCodeExecutionToolResultBlockParam object`, described above
    - `BetaBashCodeExecutionToolResultBlockParam object`, described above
    - `BetaTextEditorCodeExecutionToolResultBlockParam object`, described above
    - `BetaToolSearchToolResultBlockParam object`, described above
    - `BetaMCPToolUseBlockParam object`, described above
    - `BetaRequestMCPToolResultBlockParam object`, described above
    - `BetaContainerUploadBlockParam object`, described above
    - `BetaCompactionBlockParam object`, described above
    - `BetaRequestToolAdditionBlock object`, described above
    - `BetaRequestToolRemovalBlock object`

      Mid-conversation directive to withdraw a tool.

      `tool` references a tool (or MCP toolset) by name: one declared in the
      request's `tools` or defined earlier in `messages`. It is no longer
      offered to the model from this point in the conversation onward.

    - `BetaMCPToolListingBlockParam object`, described above
    - `BetaFallbackBlockParam object`, described above

### Beta Message Delta Usage

- `BetaMessageDeltaUsage object`
  - `cache_creation_input_tokens: number or null`

    The cumulative number of input tokens used to create the cache entry.

    minimum: 0

  - `cache_read_input_tokens: number or null`

    The cumulative number of input tokens read from the cache.

    minimum: 0

  - `fallback_credit: BetaFallbackCreditUsage or null`

    Outcome of the `fallback_credit_token` presented on this request.

    Present on every response to a non-batch request that carried a
    `fallback_credit_token`, in either redemption mode; absent otherwise (batch
    items accept and ignore the token and carry no outcome object).

    - `status: BetaFallbackCreditRedeemed or BetaFallbackCreditNotApplied`

      Whether the fallback-credit reprice was applied to this response's billing.

      A union discriminated on `type`. `redeemed`: the retry is billed as if
      the conversation had been on the retry model all along — including when the
      resulting shift is zero because there was nothing to move. `not_applied`:
      no reprice was applied; the arm's `reason` says why.

      - `BetaFallbackCreditRedeemed object`

        The reprice was applied: the retry is billed as if the conversation
        had been on the retry model all along.

        - `type: "redeemed"`

          default: redeemed

      - `BetaFallbackCreditNotApplied object`, described above
  - `input_tokens: number or null`

    The cumulative number of input tokens which were used.

    minimum: 0

  - `iterations: BetaIterationsUsage or null`

    Per-iteration token usage breakdown.

    Each entry represents one sampling iteration, with its own input/output token counts and cache statistics, discriminated by `type`. For `message` entries (model sampling iterations, such as the turns of a server-side tool use loop), this allows you to:

    - Calculate the context window size from the last `message` entry
    - Understand token accumulation across server-side tool use loops

    A `compaction` entry reports the token usage of the compaction operation itself — the server-side request that summarizes the context being closed — NOT the size of the context that was compacted away, and its token counts can be much smaller than that closed context (for example, a compaction that closes a ~200k-token context can report only a few thousand tokens). Do not derive the context window size from a `compaction` entry, even when it is the last entry. A `compaction` entry's tokens are not included in the top-level `usage` fields. When an input-token trigger is in effect (the default — 150,000 tokens unless configured otherwise), each `compaction` entry closes a context that had reached at least that threshold, though the context can exceed it by the final iteration's output and tool results.

    - `BetaMessageIterationUsage object`, described above
    - `BetaCompactionIterationUsage object`, described above
    - `BetaAdvisorMessageIterationUsage object`, described above
    - `BetaFallbackMessageIterationUsage object`, described above
  - `output_tokens: number`

    The cumulative number of output tokens which were used.

  - `output_tokens_details: BetaOutputTokensDetails or null`

    Breakdown of output tokens by category.

    `output_tokens` remains the inclusive, authoritative total used for billing.
    This object provides a read-only decomposition for observability — for example,
    how many of the billed output tokens were spent on internal reasoning that may
    have been summarized before being returned to you.

    - `thinking_tokens: number`

      Number of output tokens the model generated as internal reasoning, including
      the thinking-block delimiter tokens.

      Reflects the raw reasoning the model produced, not the (possibly shorter)
      summarized thinking text returned in the response body. It may differ from the model's exact
      generation count by a small number of tokens. Always ≤ `output_tokens`;
      `output_tokens - thinking_tokens` approximates the non-reasoning output.

      default: 0, minimum: 0

  - `server_tool_use: BetaServerToolUsage or null`

    The number of server tool requests.

    - `web_fetch_requests: number`

      The number of web fetch tool requests.

      default: 0, minimum: 0

    - `web_search_requests: number`

      The number of web search tool requests.

      default: 0, minimum: 0

### Beta Message Iteration Usage

- `BetaMessageIterationUsage object`, described above

### Beta Message Param

- `BetaMessageParam = BetaUserMessageParam or BetaAssistantMessageParam or BetaSystemMessageParam`
  - `BetaUserMessageParam object`
    - `content: BetaMessageContentParam`
      - `string`
      - `array of BetaContentBlockParam`
        - `BetaTextBlockParam object`, described above
        - `BetaImageBlockParam object`, described above
        - `BetaRequestDocumentBlock object`, described above
        - `BetaSearchResultBlockParam object`, described above
        - `BetaThinkingBlockParam object`, described above
        - `BetaRedactedThinkingBlockParam object`
          - `type: "redacted_thinking"`
          - `data: string`

            The `data` value of this redacted thinking block, exactly as returned by the API in a previous response. Opaque and encrypted; pass it back unchanged.

        - `BetaToolUseBlockParam object`, described above
        - `BetaToolResultBlockParam object`, described above
        - `BetaServerToolUseBlockParam object`, described above
        - `BetaWebSearchToolResultBlockParam object`, described above
        - `BetaWebFetchToolResultBlockParam object`, described above
        - `BetaAdvisorToolResultBlockParam object`, described above
        - `BetaCodeExecutionToolResultBlockParam object`, described above
        - `BetaBashCodeExecutionToolResultBlockParam object`, described above
        - `BetaTextEditorCodeExecutionToolResultBlockParam object`, described above
        - `BetaToolSearchToolResultBlockParam object`, described above
        - `BetaMCPToolUseBlockParam object`, described above
        - `BetaRequestMCPToolResultBlockParam object`, described above
        - `BetaContainerUploadBlockParam object`, described above
        - `BetaCompactionBlockParam object`, described above
        - `BetaRequestToolAdditionBlock object`, described above
        - `BetaRequestToolRemovalBlock object`

          Mid-conversation directive to withdraw a tool.

          `tool` references a tool (or MCP toolset) by name: one declared in the
          request's `tools` or defined earlier in `messages`. It is no longer
          offered to the model from this point in the conversation onward.

        - `BetaMCPToolListingBlockParam object`, described above
        - `BetaFallbackBlockParam object`, described above
    - `role: "user"`
  - `BetaAssistantMessageParam object`
    - `content: BetaMessageContentParam`
    - `role: "assistant"`
  - `BetaSystemMessageParam object`
    - `role: "system"`
    - `clear_at: optional "next_user_message" or "never" or null`

      How long this system message's text stays in front of the model. `"never"` (the default) renders it on every request that includes it. `"next_user_message"` renders it only for the user turn it follows: once a later `role: "user"` message exists in `messages` the message stays in the array (send it unchanged) but is no longer shown to the model. Only permitted on `role: "system"` messages.

      - `"next_user_message"`
      - `"never"`
    - `content: optional string or array of BetaTextBlockParam or BetaRequestToolAdditionBlock or BetaRequestToolRemovalBlock`
      - `string`
      - `Blocks = array of BetaTextBlockParam or BetaRequestToolAdditionBlock or BetaRequestToolRemovalBlock`
        - `BetaTextBlockParam object`
        - `BetaRequestToolAdditionBlock object`, described above
        - `BetaRequestToolRemovalBlock object`

          Mid-conversation directive to withdraw a tool.

          `tool` references a tool (or MCP toolset) by name: one declared in the
          request's `tools` or defined earlier in `messages`. It is no longer
          offered to the model from this point in the conversation onward.

    - `output_config: optional BetaSystemMessageOutputConfig or null`

      Per-message output configuration on a role:"system" input message.

      Fields here apply per-turn; `format` remains top-level only. An
      empty `{}` is accepted on a message that carries content; a message
      with neither content nor output_config fields is rejected.

      - `effort: optional "low" or "medium" or "high" or 2 more or null`

        How much effort the model should put into its response. Higher effort levels may result in more thorough analysis but take longer.

        Valid values are `low`, `medium`, `high`, `xhigh`, or `max`.

        - `"low"`
        - `"medium"`
        - `"high"`
        - `"xhigh"`
        - `"max"`

### Beta Message Thread Param

- `BetaMessageThreadParam = BetaThreadCreateParams or BetaThreadContinueParams`

  Server-held conversation state (a Thread). `{"type": "create"}` asks the server to hold this conversation's state under the response's `id`; `{"type": "continue", "previous_message_id": ...}` resumes from a previous response so only the new turn's messages are sent. The response shape is unchanged.

  - `BetaThreadCreateParams object`

    Start holding conversation state under this response's `id`.

    - `type: "create"`
  - `BetaThreadContinueParams object`

    Resume from the response named by `previous_message_id`.

    - `type: "continue"`
    - `previous_message_id: string`

      The `id` of the previous response in this Thread.

### Beta Message Tokens Count

- `BetaMessageTokensCount object`
  - `context_management: BetaCountTokensContextManagementResponse or null`

    Information about context management applied to the message.

    - `original_input_tokens: number`

      The original token count before context management was applied

  - `input_tokens: number`

    The total number of tokens across the provided list of messages, system prompt, and tools.

### Beta Metadata

- `BetaMetadata object`
  - `user_id: optional string or null`

    An external identifier for the user who is associated with the request.

    This should be a uuid, hash value, or other opaque identifier. Anthropic may use this id to help detect abuse. Do not include any identifying information such as name, email address, or phone number.

    maxLength: 512

### Beta Model Context Window Exceeded Stop Details

- `BetaModelContextWindowExceededStopDetails object`

  The turn filled the model's context window.

  - `type: "model_context_window_exceeded"`

    default: model_context_window_exceeded

### Beta Output Config

- `BetaOutputConfig object`
  - `effort: optional "low" or "medium" or "high" or 2 more or null`

    How much effort the model should put into its response. Higher effort levels may result in more thorough analysis but take longer.

    Valid values are `low`, `medium`, `high`, `xhigh`, or `max`.

    - `"low"`
    - `"medium"`
    - `"high"`
    - `"xhigh"`
    - `"max"`
  - `format: optional BetaJSONOutputFormat or null`

    A schema to specify Claude's output format in responses. See [structured outputs](../../api-guides/build-with-claude/structured-outputs.md)

    - `type: "json_schema"`
    - `schema: map[unknown]`

      The JSON schema of the format

  - `task_budget: optional BetaTokenTaskBudget or null`

    Configuration for token budget tracking across contexts.

    - `type: "tokens"`

      The budget type. Currently only 'tokens' is supported.

    - `total: number`

      Total token budget across all contexts in the session.

      minimum: 1024

    - `remaining: optional number or null`

      Remaining tokens in the budget. Use this to track usage across contexts when implementing compaction client-side. Defaults to total if not provided.

      minimum: 0

### Beta Output Tokens Details

- `BetaOutputTokensDetails object`
  - `thinking_tokens: number`

    Number of output tokens the model generated as internal reasoning, including
    the thinking-block delimiter tokens.

    Reflects the raw reasoning the model produced, not the (possibly shorter)
    summarized thinking text returned in the response body. It may differ from the model's exact
    generation count by a small number of tokens. Always ≤ `output_tokens`;
    `output_tokens - thinking_tokens` approximates the non-reasoning output.

    default: 0, minimum: 0

### Beta Pause Stop Details

- `BetaPauseStopDetails object`

  The server paused the turn. The caller continues it by sending the request again with the response's content at the end of `messages` in an `assistant` message. That request also sends the token, or disables `resumption`.

  - `type: "pause_turn"`

    default: pause_turn

  - `resumption: BetaStopDetailsResumption`

    Whether this stop has a token.

    - `BetaResumptionAvailable object`, described above
    - `BetaResumptionUnavailable object`

      This stop has no token.

      - `type: "unavailable"`

        default: unavailable

### Beta Plain Text Source

- `BetaPlainTextSource object`
  - `type: "text"`
  - `data: string`
  - `media_type: "text/plain"`

### Beta Raw Content Block Delta

- `BetaRawContentBlockDelta = BetaTextDelta or BetaInputJSONDelta or BetaCitationsDelta or 3 more`
  - `BetaTextDelta object`
    - `type: "text_delta"`

      default: text_delta

    - `text: string`
  - `BetaInputJSONDelta object`
    - `type: "input_json_delta"`

      default: input_json_delta

    - `partial_json: string`
  - `BetaCitationsDelta object`, described above
  - `BetaThinkingDelta object`
    - `type: "thinking_delta"`

      default: thinking_delta

    - `estimated_tokens: number or null`

      Estimated number of thinking tokens generated since the previous count in this response. Sum the values across the response's `thinking_delta` events for a progress indicator. Present whenever the `thinking-token-count-2026-05-13` beta is set; `null` unless thinking text is being withheld (for example, when `thinking.display` is `"omitted"`) and a count is due. Each count is a non-negative multiple of a fixed quantum and the cadence is rate-limited, so this is a deliberately lossy display hint, not a billable count; `usage.output_tokens` remains authoritative.

    - `thinking: string`

      The incremental `thinking` text for this content block. Concatenate the `thinking` values of successive `thinking_delta` events to assemble the block's full `thinking` value.

  - `BetaSignatureDelta object`
    - `type: "signature_delta"`

      default: signature_delta

    - `signature: string`

      The `signature` for this thinking block: an opaque value used to verify that the block was generated by Claude when it is passed back to the API. Delivered in a `signature_delta` event just before the block's `content_block_stop` event.

  - `BetaCompactionContentBlockDelta object`, described above

### Beta Raw Content Block Delta Event

- `BetaRawContentBlockDeltaEvent object`
  - `type: "content_block_delta"`

    default: content_block_delta

  - `delta: BetaRawContentBlockDelta`
    - `BetaTextDelta object`
      - `type: "text_delta"`

        default: text_delta

      - `text: string`
    - `BetaInputJSONDelta object`
      - `type: "input_json_delta"`

        default: input_json_delta

      - `partial_json: string`
    - `BetaCitationsDelta object`, described above
    - `BetaThinkingDelta object`, described above
    - `BetaSignatureDelta object`
      - `type: "signature_delta"`

        default: signature_delta

      - `signature: string`

        The `signature` for this thinking block: an opaque value used to verify that the block was generated by Claude when it is passed back to the API. Delivered in a `signature_delta` event just before the block's `content_block_stop` event.

    - `BetaCompactionContentBlockDelta object`, described above
  - `index: number`
  - `replayed: optional boolean`

    `true` when the response that returned the token already showed this output.

### Beta Raw Content Block Start Event

- `BetaRawContentBlockStartEvent object`
  - `type: "content_block_start"`

    default: content_block_start

  - `content_block: BetaTextBlock or BetaThinkingBlock or BetaRedactedThinkingBlock or 15 more`
    - `BetaTextBlock object`, described above
    - `BetaThinkingBlock object`, described above
    - `BetaRedactedThinkingBlock object`, described above
    - `BetaToolUseBlock object`, described above
    - `BetaServerToolUseBlock object`, described above
    - `BetaWebSearchToolResultBlock object`, described above
    - `BetaWebFetchToolResultBlock object`, described above
    - `BetaAdvisorToolResultBlock object`, described above
    - `BetaCodeExecutionToolResultBlock object`, described above
    - `BetaBashCodeExecutionToolResultBlock object`, described above
    - `BetaTextEditorCodeExecutionToolResultBlock object`, described above
    - `BetaToolSearchToolResultBlock object`, described above
    - `BetaMCPToolUseBlock object`, described above
    - `BetaMCPToolResultBlock object`, described above
    - `BetaContainerUploadBlock object`

      Response model for a file uploaded to the container.

      - `type: "container_upload"`

        default: container_upload

      - `file_id: string`
    - `BetaCompactionBlock object`, described above
    - `BetaFallbackBlock object`, described above
    - `BetaMCPToolListingBlock object`, described above
  - `index: number`

### Beta Raw Content Block Stop Event

- `BetaRawContentBlockStopEvent object`
  - `type: "content_block_stop"`

    default: content_block_stop

  - `index: number`
  - `incomplete: optional boolean`

    `true` when the block is left out of `content`, because the response stopped or a fallback model took over before the block was complete. A `fallback` block that follows has the same `index`. Do not run an incomplete `tool_use` block, or parse the input of an incomplete `tool_use`, `server_tool_use` or `mcp_tool_use` block. `false` when the block is in `content`.

### Beta Raw Message Delta Event

- `BetaRawMessageDeltaEvent object`
  - `type: "message_delta"`

    default: message_delta

  - `context_management: BetaContextManagementResponse or null`

    Information about context management strategies applied during the request

    - `applied_edits: array of BetaClearToolUses20250919EditResponse or BetaClearThinking20251015EditResponse`

      List of context management edits that were applied.

      - `BetaClearToolUses20250919EditResponse object`, described above
      - `BetaClearThinking20251015EditResponse object`, described above
  - `delta: object`
    - `container: BetaContainer or null`

      Information about the container used in this request.

      This will be non-null if a container tool (e.g. code execution) was used.

      - `id: string`

        Identifier for the container used in this request

      - `expires_at: string`

        The time at which the container will expire.

        format: date-time

      - `skills: array of BetaContainerSkill or null`

        Skills loaded in the container

        - `type: "anthropic" or "custom"`

          Type of skill - either 'anthropic' (built-in) or 'custom' (user-defined)

          - `"anthropic"`
          - `"custom"`
        - `skill_id: string`

          Skill ID

          minLength: 1, maxLength: 64

        - `version: string`

          The resolved version: a skill version ID for custom skills.

          minLength: 1, maxLength: 64

    - `stop_details: BetaStopDetails or null`

      Structured information about why model output stopped.

      This is `null` when the `stop_reason` has no additional detail to report.

      - `BetaRefusalStopDetails object`, described above
      - `BetaPauseStopDetails object`, described above
      - `BetaMaxTokensStopDetails object`, described above
      - `BetaServerTimeoutStopDetails object`, described above
      - `BetaEndTurnStopDetails object`

        The model reached a natural stopping point.

        - `type: "end_turn"`

          default: end_turn

      - `BetaToolUseStopDetails object`

        The model called one or more tools.

        - `type: "tool_use"`

          default: tool_use

      - `BetaStopSequenceStopDetails object`

        The model wrote a stop sequence.

        - `type: "stop_sequence"`

          default: stop_sequence

      - `BetaCompactionStopDetails object`

        The server compacted the conversation.

        - `type: "compaction"`

          default: compaction

      - `BetaModelContextWindowExceededStopDetails object`

        The turn filled the model's context window.

        - `type: "model_context_window_exceeded"`

          default: model_context_window_exceeded

      - `BetaSchemaEnforcementFailedStopDetails object`

        The model's output didn't match your schema.

        - `type: "schema_enforcement_failed"`

          default: schema_enforcement_failed

    - `stop_reason: BetaStopReason or null`
      - `"end_turn"`
      - `"max_tokens"`
      - `"stop_sequence"`
      - `"tool_use"`
      - `"pause_turn"`
      - `"server_timeout"`
      - `"compaction"`
      - `"refusal"`
      - `"model_context_window_exceeded"`
      - `"schema_enforcement_failed"`
    - `stop_sequence: string or null`
  - `usage: BetaMessageDeltaUsage`

    Billing and rate-limit usage.

    Anthropic's API bills and rate-limits by token counts, as tokens represent the underlying cost to our systems.

    Under the hood, the API transforms requests into a format suitable for the model. The model's output then goes through a parsing stage before becoming an API response. As a result, the token counts in `usage` will not match one-to-one with the exact visible content of an API request or response.

    For example, `output_tokens` will be non-zero, even for an empty string response from Claude.

    Total input tokens in a request is the summation of `input_tokens`, `cache_creation_input_tokens`, and `cache_read_input_tokens`.

    - `cache_creation_input_tokens: number or null`

      The cumulative number of input tokens used to create the cache entry.

      minimum: 0

    - `cache_read_input_tokens: number or null`

      The cumulative number of input tokens read from the cache.

      minimum: 0

    - `fallback_credit: BetaFallbackCreditUsage or null`

      Outcome of the `fallback_credit_token` presented on this request.

      Present on every response to a non-batch request that carried a
      `fallback_credit_token`, in either redemption mode; absent otherwise (batch
      items accept and ignore the token and carry no outcome object).

      - `status: BetaFallbackCreditRedeemed or BetaFallbackCreditNotApplied`

        Whether the fallback-credit reprice was applied to this response's billing.

        A union discriminated on `type`. `redeemed`: the retry is billed as if
        the conversation had been on the retry model all along — including when the
        resulting shift is zero because there was nothing to move. `not_applied`:
        no reprice was applied; the arm's `reason` says why.

        - `BetaFallbackCreditRedeemed object`

          The reprice was applied: the retry is billed as if the conversation
          had been on the retry model all along.

          - `type: "redeemed"`

            default: redeemed

        - `BetaFallbackCreditNotApplied object`, described above
    - `input_tokens: number or null`

      The cumulative number of input tokens which were used.

      minimum: 0

    - `iterations: BetaIterationsUsage or null`

      Per-iteration token usage breakdown.

      Each entry represents one sampling iteration, with its own input/output token counts and cache statistics, discriminated by `type`. For `message` entries (model sampling iterations, such as the turns of a server-side tool use loop), this allows you to:

      - Calculate the context window size from the last `message` entry
      - Understand token accumulation across server-side tool use loops

      A `compaction` entry reports the token usage of the compaction operation itself — the server-side request that summarizes the context being closed — NOT the size of the context that was compacted away, and its token counts can be much smaller than that closed context (for example, a compaction that closes a ~200k-token context can report only a few thousand tokens). Do not derive the context window size from a `compaction` entry, even when it is the last entry. A `compaction` entry's tokens are not included in the top-level `usage` fields. When an input-token trigger is in effect (the default — 150,000 tokens unless configured otherwise), each `compaction` entry closes a context that had reached at least that threshold, though the context can exceed it by the final iteration's output and tool results.

      - `BetaMessageIterationUsage object`, described above
      - `BetaCompactionIterationUsage object`, described above
      - `BetaAdvisorMessageIterationUsage object`, described above
      - `BetaFallbackMessageIterationUsage object`, described above
    - `output_tokens: number`

      The cumulative number of output tokens which were used.

    - `output_tokens_details: BetaOutputTokensDetails or null`

      Breakdown of output tokens by category.

      `output_tokens` remains the inclusive, authoritative total used for billing.
      This object provides a read-only decomposition for observability — for example,
      how many of the billed output tokens were spent on internal reasoning that may
      have been summarized before being returned to you.

      - `thinking_tokens: number`

        Number of output tokens the model generated as internal reasoning, including
        the thinking-block delimiter tokens.

        Reflects the raw reasoning the model produced, not the (possibly shorter)
        summarized thinking text returned in the response body. It may differ from the model's exact
        generation count by a small number of tokens. Always ≤ `output_tokens`;
        `output_tokens - thinking_tokens` approximates the non-reasoning output.

        default: 0, minimum: 0

    - `server_tool_use: BetaServerToolUsage or null`

      The number of server tool requests.

      - `web_fetch_requests: number`

        The number of web fetch tool requests.

        default: 0, minimum: 0

      - `web_search_requests: number`

        The number of web search tool requests.

        default: 0, minimum: 0

  - `input_transformations: optional array of BetaInputTransformation or null`

    Changes the API made to the request's input before showing it to the model,
    and blocks that failed a binding check but were left unchanged: one entry per
    block, in request order. Two entry types today. `thinking_dropped` — a
    `thinking`, `redacted_thinking` or `connector_text` block from the request's
    `messages` that was removed from the prompt instead of being shown to the
    model because it failed a binding check. `thinking_mismatch_allowed` — a
    `thinking` or `redacted_thinking` block that failed the conversation check
    (the conversation before it differs from the one it was created in, or it
    carries no record of one on a model that requires it) and was shown to the
    model all the same, because that check is not enforced for this request.
    More entry types may be added over time; ignore types you do not recognize.

    Requires `anthropic-beta: thinking-binding-controls-2026-08-01`. Present on
    every such response from a model that supports extended thinking, as `[]`
    when there is no entry to report; without the beta, blocks are removed or
    left in place all the same but nothing is reported. Removed blocks contribute
    nothing to `usage.input_tokens`; blocks left in place count as sent. When
    streaming, the array is final in `message_start`; the final `message_delta`
    event carries it only when a server-side model fallback happened mid-stream,
    in which case it holds the serving model's entries and replaces the one in
    `message_start`.

    - `BetaThinkingDroppedInputTransformation object`, described above
    - `BetaThinkingMismatchAllowedInputTransformation object`, described above

### Beta Raw Message Start Event

- `BetaRawMessageStartEvent object`
  - `type: "message_start"`

    default: message_start

  - `message: BetaMessage`
    - `type: "message"`

      Object type.

      For Messages, this is always `"message"`.

      default: message

    - `id: string`

      Unique object identifier.

      The format and length of IDs may change over time.

    - `container: BetaContainer or null`

      Information about the container used in this request.

      This will be non-null if a container tool (e.g. code execution) was used.

      - `id: string`

        Identifier for the container used in this request

      - `expires_at: string`

        The time at which the container will expire.

        format: date-time

      - `skills: array of BetaContainerSkill or null`

        Skills loaded in the container

        - `type: "anthropic" or "custom"`

          Type of skill - either 'anthropic' (built-in) or 'custom' (user-defined)

          - `"anthropic"`
          - `"custom"`
        - `skill_id: string`

          Skill ID

          minLength: 1, maxLength: 64

        - `version: string`

          The resolved version: a skill version ID for custom skills.

          minLength: 1, maxLength: 64

    - `content: array of BetaContentBlock`

      Content generated by the model.

      This is an array of content blocks, each of which has a `type` that determines its shape.

      Example:

      ```json
      [{"type": "text", "text": "Hi, I'm Claude."}]
      ```

      If the request input `messages` ended with an `assistant` turn, then the response `content` will continue directly from that last turn. You can use this to constrain the model's output.

      For example, if the input `messages` were:

      ```json
      [
        {"role": "user", "content": "What's the Greek name for Sun? (A) Sol (B) Helios (C) Sun"},
        {"role": "assistant", "content": "The best answer is ("}
      ]
      ```

      Then the response `content` might be:

      ```json
      [{"type": "text", "text": "B)"}]
      ```

      - `BetaTextBlock object`, described above
      - `BetaThinkingBlock object`, described above
      - `BetaRedactedThinkingBlock object`, described above
      - `BetaToolUseBlock object`, described above
      - `BetaServerToolUseBlock object`, described above
      - `BetaWebSearchToolResultBlock object`, described above
      - `BetaWebFetchToolResultBlock object`, described above
      - `BetaAdvisorToolResultBlock object`, described above
      - `BetaCodeExecutionToolResultBlock object`, described above
      - `BetaBashCodeExecutionToolResultBlock object`, described above
      - `BetaTextEditorCodeExecutionToolResultBlock object`, described above
      - `BetaToolSearchToolResultBlock object`, described above
      - `BetaMCPToolUseBlock object`, described above
      - `BetaMCPToolResultBlock object`, described above
      - `BetaContainerUploadBlock object`

        Response model for a file uploaded to the container.

        - `type: "container_upload"`

          default: container_upload

        - `file_id: string`
      - `BetaCompactionBlock object`, described above
      - `BetaFallbackBlock object`, described above
      - `BetaMCPToolListingBlock object`, described above
    - `context_management: BetaContextManagementResponse or null`

      Context management response.

      Information about context management strategies applied during the request.

      - `applied_edits: array of BetaClearToolUses20250919EditResponse or BetaClearThinking20251015EditResponse`

        List of context management edits that were applied.

        - `BetaClearToolUses20250919EditResponse object`, described above
        - `BetaClearThinking20251015EditResponse object`, described above
    - `diagnostics: BetaDiagnostics or null`

      Request-level diagnostics. `null` when the request did not supply `diagnostics`, or when it did and no prompt-cache divergence was detected.

      - `cache_miss_reason: BetaCacheMissReason or null`

        Explains why the prompt cache could not fully reuse the prefix from the request identified by `diagnostics.previous_message_id`. `null` means diagnosis is still pending — the response was serialized before the background comparison completed.

        - `BetaCacheMissModelChanged object`, described above
        - `BetaCacheMissSystemChanged object`, described above
        - `BetaCacheMissToolsChanged object`, described above
        - `BetaCacheMissMessagesChanged object`, described above
        - `BetaCacheMissPreviousMessageNotFound object`, described above
        - `BetaCacheMissUnavailable object`, described above
    - `model: Model`

      The model that will complete your prompt.

      See [models](../../api-guides/models/overview.md) for additional details and options.

    - `role: "assistant"`

      Conversational role of the generated message.

      This will always be `"assistant"`.

      default: assistant

    - `stop_details: BetaStopDetails or null`

      Structured information about why model output stopped.

      This is `null` when the `stop_reason` has no additional detail to report.

      - `BetaRefusalStopDetails object`, described above
      - `BetaPauseStopDetails object`, described above
      - `BetaMaxTokensStopDetails object`, described above
      - `BetaServerTimeoutStopDetails object`, described above
      - `BetaEndTurnStopDetails object`

        The model reached a natural stopping point.

        - `type: "end_turn"`

          default: end_turn

      - `BetaToolUseStopDetails object`

        The model called one or more tools.

        - `type: "tool_use"`

          default: tool_use

      - `BetaStopSequenceStopDetails object`

        The model wrote a stop sequence.

        - `type: "stop_sequence"`

          default: stop_sequence

      - `BetaCompactionStopDetails object`

        The server compacted the conversation.

        - `type: "compaction"`

          default: compaction

      - `BetaModelContextWindowExceededStopDetails object`

        The turn filled the model's context window.

        - `type: "model_context_window_exceeded"`

          default: model_context_window_exceeded

      - `BetaSchemaEnforcementFailedStopDetails object`

        The model's output didn't match your schema.

        - `type: "schema_enforcement_failed"`

          default: schema_enforcement_failed

    - `stop_reason: BetaStopReason or null`

      The reason the response stopped.

      Possible values:

      * `"end_turn"`: The model reached a natural stopping point.
      * `"max_tokens"`: The response reached your `max_tokens` limit or the model's maximum.
      * `"stop_sequence"`: The model generated one of your `stop_sequences`.
      * `"tool_use"`: The model called one or more tools.
      * `"pause_turn"`: The API paused a long-running turn. To continue, send the response back as-is in another request.
      * `"refusal"`: Streaming classifiers intervened to handle a possible policy violation.
      * `"model_context_window_exceeded"`: The model reached its context window limit.
      * `"schema_enforcement_failed"`: The model's output didn't match the schema of your output format or strict tool. Discard the response, and don't run its tool calls.

      This value is null only in the `message_start` event of a streaming response.

      - `"end_turn"`
      - `"max_tokens"`
      - `"stop_sequence"`
      - `"tool_use"`
      - `"pause_turn"`
      - `"server_timeout"`
      - `"compaction"`
      - `"refusal"`
      - `"model_context_window_exceeded"`
      - `"schema_enforcement_failed"`
    - `stop_sequence: string or null`

      Which custom stop sequence was generated, if any.

      This value will be a non-null string if one of your custom stop sequences was generated.

    - `usage: BetaUsage`

      Billing and rate-limit usage.

      Anthropic's API bills and rate-limits by token counts, as tokens represent the underlying cost to our systems.

      Under the hood, the API transforms requests into a format suitable for the model. The model's output then goes through a parsing stage before becoming an API response. As a result, the token counts in `usage` will not match one-to-one with the exact visible content of an API request or response.

      For example, `output_tokens` will be non-zero, even for an empty string response from Claude.

      Total input tokens in a request is the summation of `input_tokens`, `cache_creation_input_tokens`, and `cache_read_input_tokens`.

      - `cache_creation: BetaCacheCreation or null`

        Breakdown of cached tokens by TTL

        - `ephemeral_1h_input_tokens: number`

          The number of input tokens used to create the 1 hour cache entry.

          default: 0, minimum: 0

        - `ephemeral_5m_input_tokens: number`

          The number of input tokens used to create the 5 minute cache entry.

          default: 0, minimum: 0

      - `cache_creation_input_tokens: number or null`

        The number of input tokens used to create the cache entry.

        minimum: 0

      - `cache_read_input_tokens: number or null`

        The number of input tokens read from the cache.

        minimum: 0

      - `fallback_credit: BetaFallbackCreditUsage or null`

        Outcome of the `fallback_credit_token` presented on this request.

        Present on every response to a non-batch request that carried a
        `fallback_credit_token`, in either redemption mode; absent otherwise (batch
        items accept and ignore the token and carry no outcome object).

        - `status: BetaFallbackCreditRedeemed or BetaFallbackCreditNotApplied`

          Whether the fallback-credit reprice was applied to this response's billing.

          A union discriminated on `type`. `redeemed`: the retry is billed as if
          the conversation had been on the retry model all along — including when the
          resulting shift is zero because there was nothing to move. `not_applied`:
          no reprice was applied; the arm's `reason` says why.

          - `BetaFallbackCreditRedeemed object`

            The reprice was applied: the retry is billed as if the conversation
            had been on the retry model all along.

            - `type: "redeemed"`

              default: redeemed

          - `BetaFallbackCreditNotApplied object`, described above
      - `inference_geo: string or null`

        The geographic region where inference was performed for this request.

      - `input_tokens: number`

        The number of input tokens which were used.

        minimum: 0

      - `iterations: BetaIterationsUsage or null`

        Per-iteration token usage breakdown.

        Each entry represents one sampling iteration, with its own input/output token counts and cache statistics, discriminated by `type`. For `message` entries (model sampling iterations, such as the turns of a server-side tool use loop), this allows you to:

        - Calculate the context window size from the last `message` entry
        - Understand token accumulation across server-side tool use loops

        A `compaction` entry reports the token usage of the compaction operation itself — the server-side request that summarizes the context being closed — NOT the size of the context that was compacted away, and its token counts can be much smaller than that closed context (for example, a compaction that closes a ~200k-token context can report only a few thousand tokens). Do not derive the context window size from a `compaction` entry, even when it is the last entry. A `compaction` entry's tokens are not included in the top-level `usage` fields. When an input-token trigger is in effect (the default — 150,000 tokens unless configured otherwise), each `compaction` entry closes a context that had reached at least that threshold, though the context can exceed it by the final iteration's output and tool results.

        - `BetaMessageIterationUsage object`, described above
        - `BetaCompactionIterationUsage object`, described above
        - `BetaAdvisorMessageIterationUsage object`, described above
        - `BetaFallbackMessageIterationUsage object`, described above
      - `output_tokens: number`

        The number of output tokens which were used.

        minimum: 0

      - `output_tokens_details: BetaOutputTokensDetails or null`

        Breakdown of output tokens by category.

        `output_tokens` remains the inclusive, authoritative total used for billing.
        This object provides a read-only decomposition for observability — for example,
        how many of the billed output tokens were spent on internal reasoning that may
        have been summarized before being returned to you.

        - `thinking_tokens: number`

          Number of output tokens the model generated as internal reasoning, including
          the thinking-block delimiter tokens.

          Reflects the raw reasoning the model produced, not the (possibly shorter)
          summarized thinking text returned in the response body. It may differ from the model's exact
          generation count by a small number of tokens. Always ≤ `output_tokens`;
          `output_tokens - thinking_tokens` approximates the non-reasoning output.

          default: 0, minimum: 0

      - `server_tool_use: BetaServerToolUsage or null`

        The number of server tool requests.

        - `web_fetch_requests: number`

          The number of web fetch tool requests.

          default: 0, minimum: 0

        - `web_search_requests: number`

          The number of web search tool requests.

          default: 0, minimum: 0

      - `service_tier: "standard" or "priority" or "batch" or null`

        If the request used the priority, standard, or batch tier.

        - `"standard"`
        - `"priority"`
        - `"batch"`
      - `speed: "standard" or "fast" or null`

        The inference speed mode used for this request.

        - `"standard"`
        - `"fast"`
    - `incomplete_content: optional array of BetaIncompleteContentBlock`

      The block that was left out of `content` because the response stopped before the block finished. `[]` when no block was left out or the block is not shown, and in `message_start`: a streaming client builds the list from the block that closes with `incomplete: true`. Do not send an item back in a request.

      - `BetaIncompleteTextBlock object`, described above
      - `BetaIncompleteThinkingBlock object`
        - `type: "incomplete_thinking"`

          default: incomplete_thinking

        - `thinking: string`
      - `BetaIncompleteToolUseBlock object`, described above
      - `BetaIncompleteServerToolUseBlock object`, described above
      - `BetaIncompleteMCPToolUseBlock object`, described above
    - `input_transformations: optional array of BetaInputTransformation or null`

      Changes the API made to the request's input before showing it to the model,
      and blocks that failed a binding check but were left unchanged: one entry per
      block, in request order. Two entry types today. `thinking_dropped` — a
      `thinking`, `redacted_thinking` or `connector_text` block from the request's
      `messages` that was removed from the prompt instead of being shown to the
      model because it failed a binding check. `thinking_mismatch_allowed` — a
      `thinking` or `redacted_thinking` block that failed the conversation check
      (the conversation before it differs from the one it was created in, or it
      carries no record of one on a model that requires it) and was shown to the
      model all the same, because that check is not enforced for this request.
      More entry types may be added over time; ignore types you do not recognize.

      Requires `anthropic-beta: thinking-binding-controls-2026-08-01`. Present on
      every such response from a model that supports extended thinking, as `[]`
      when there is no entry to report; without the beta, blocks are removed or
      left in place all the same but nothing is reported. Removed blocks contribute
      nothing to `usage.input_tokens`; blocks left in place count as sent. When
      streaming, the array is final in `message_start`; the final `message_delta`
      event carries it only when a server-side model fallback happened mid-stream,
      in which case it holds the serving model's entries and replaces the one in
      `message_start`.

      - `BetaThinkingDroppedInputTransformation object`, described above
      - `BetaThinkingMismatchAllowedInputTransformation object`, described above

### Beta Raw Message Stop Event

- `BetaRawMessageStopEvent object`
  - `type: "message_stop"`

    default: message_stop

### Beta Raw Message Stream Event

- `BetaRawMessageStreamEvent = BetaRawMessageStartEvent or BetaRawMessageDeltaEvent or BetaRawMessageStopEvent or 3 more`
  - `BetaRawMessageStartEvent object`, described above
  - `BetaRawMessageDeltaEvent object`
    - `type: "message_delta"`

      default: message_delta

    - `context_management: BetaContextManagementResponse or null`

      Information about context management strategies applied during the request

    - `delta: object`
      - `container: BetaContainer or null`

        Information about the container used in this request.

        This will be non-null if a container tool (e.g. code execution) was used.

      - `stop_details: BetaStopDetails or null`

        Structured information about why model output stopped.

        This is `null` when the `stop_reason` has no additional detail to report.

      - `stop_reason: BetaStopReason or null`
      - `stop_sequence: string or null`
    - `usage: BetaMessageDeltaUsage`

      Billing and rate-limit usage.

      Anthropic's API bills and rate-limits by token counts, as tokens represent the underlying cost to our systems.

      Under the hood, the API transforms requests into a format suitable for the model. The model's output then goes through a parsing stage before becoming an API response. As a result, the token counts in `usage` will not match one-to-one with the exact visible content of an API request or response.

      For example, `output_tokens` will be non-zero, even for an empty string response from Claude.

      Total input tokens in a request is the summation of `input_tokens`, `cache_creation_input_tokens`, and `cache_read_input_tokens`.

      - `cache_creation_input_tokens: number or null`

        The cumulative number of input tokens used to create the cache entry.

        minimum: 0

      - `cache_read_input_tokens: number or null`

        The cumulative number of input tokens read from the cache.

        minimum: 0

      - `fallback_credit: BetaFallbackCreditUsage or null`

        Outcome of the `fallback_credit_token` presented on this request.

        Present on every response to a non-batch request that carried a
        `fallback_credit_token`, in either redemption mode; absent otherwise (batch
        items accept and ignore the token and carry no outcome object).

      - `input_tokens: number or null`

        The cumulative number of input tokens which were used.

        minimum: 0

      - `iterations: BetaIterationsUsage or null`

        Per-iteration token usage breakdown.

        Each entry represents one sampling iteration, with its own input/output token counts and cache statistics, discriminated by `type`. For `message` entries (model sampling iterations, such as the turns of a server-side tool use loop), this allows you to:

        - Calculate the context window size from the last `message` entry
        - Understand token accumulation across server-side tool use loops

        A `compaction` entry reports the token usage of the compaction operation itself — the server-side request that summarizes the context being closed — NOT the size of the context that was compacted away, and its token counts can be much smaller than that closed context (for example, a compaction that closes a ~200k-token context can report only a few thousand tokens). Do not derive the context window size from a `compaction` entry, even when it is the last entry. A `compaction` entry's tokens are not included in the top-level `usage` fields. When an input-token trigger is in effect (the default — 150,000 tokens unless configured otherwise), each `compaction` entry closes a context that had reached at least that threshold, though the context can exceed it by the final iteration's output and tool results.

      - `output_tokens: number`

        The cumulative number of output tokens which were used.

      - `output_tokens_details: BetaOutputTokensDetails or null`

        Breakdown of output tokens by category.

        `output_tokens` remains the inclusive, authoritative total used for billing.
        This object provides a read-only decomposition for observability — for example,
        how many of the billed output tokens were spent on internal reasoning that may
        have been summarized before being returned to you.

      - `server_tool_use: BetaServerToolUsage or null`

        The number of server tool requests.

    - `input_transformations: optional array of BetaInputTransformation or null`

      Changes the API made to the request's input before showing it to the model,
      and blocks that failed a binding check but were left unchanged: one entry per
      block, in request order. Two entry types today. `thinking_dropped` — a
      `thinking`, `redacted_thinking` or `connector_text` block from the request's
      `messages` that was removed from the prompt instead of being shown to the
      model because it failed a binding check. `thinking_mismatch_allowed` — a
      `thinking` or `redacted_thinking` block that failed the conversation check
      (the conversation before it differs from the one it was created in, or it
      carries no record of one on a model that requires it) and was shown to the
      model all the same, because that check is not enforced for this request.
      More entry types may be added over time; ignore types you do not recognize.

      Requires `anthropic-beta: thinking-binding-controls-2026-08-01`. Present on
      every such response from a model that supports extended thinking, as `[]`
      when there is no entry to report; without the beta, blocks are removed or
      left in place all the same but nothing is reported. Removed blocks contribute
      nothing to `usage.input_tokens`; blocks left in place count as sent. When
      streaming, the array is final in `message_start`; the final `message_delta`
      event carries it only when a server-side model fallback happened mid-stream,
      in which case it holds the serving model's entries and replaces the one in
      `message_start`.

      - `BetaThinkingDroppedInputTransformation object`
      - `BetaThinkingMismatchAllowedInputTransformation object`
  - `BetaRawMessageStopEvent object`
    - `type: "message_stop"`

      default: message_stop

  - `BetaRawContentBlockStartEvent object`
    - `type: "content_block_start"`

      default: content_block_start

    - `content_block: BetaTextBlock or BetaThinkingBlock or BetaRedactedThinkingBlock or 15 more`
      - `BetaTextBlock object`
      - `BetaThinkingBlock object`
      - `BetaRedactedThinkingBlock object`
      - `BetaToolUseBlock object`
      - `BetaServerToolUseBlock object`
      - `BetaWebSearchToolResultBlock object`
      - `BetaWebFetchToolResultBlock object`
      - `BetaAdvisorToolResultBlock object`
      - `BetaCodeExecutionToolResultBlock object`
      - `BetaBashCodeExecutionToolResultBlock object`
      - `BetaTextEditorCodeExecutionToolResultBlock object`
      - `BetaToolSearchToolResultBlock object`
      - `BetaMCPToolUseBlock object`
      - `BetaMCPToolResultBlock object`
      - `BetaContainerUploadBlock object`

        Response model for a file uploaded to the container.

      - `BetaCompactionBlock object`

        A summary that stands in for the messages it summarizes.

        A block that carries a `signature` (the compact-2026-09-04 beta) never has
        null content. A block without a `signature` has null content when no
        summary was produced. A block with null content can be sent back as
        returned, and the server ignores it.

      - `BetaFallbackBlock object`

        Marks the point in `content` where one model's output gives way to the next.

        One block appears per hop where a preceding model actually ran this turn and
        declined. A turn where no preceding model ran and declined has no such
        boundary and carries no block — the signal for whether a fallback model
        served the response is the presence of a `fallback_message` entry in
        `usage.iterations`, not this block.

        The block is treated like a server-tool content block for streaming: it
        arrives via the standard `content_block_start` / `content_block_stop`
        pair and carries no deltas.

      - `BetaMCPToolListingBlock object`

        The tool listing the server fetched from an MCP server while producing
        this response. Send the assistant message back unchanged, this block
        included, so later requests use this listing instead of asking the MCP
        server again.

    - `index: number`
  - `BetaRawContentBlockDeltaEvent object`
    - `type: "content_block_delta"`

      default: content_block_delta

    - `delta: BetaRawContentBlockDelta`
      - `BetaTextDelta object`
        - `type: "text_delta"`

          default: text_delta

        - `text: string`
      - `BetaInputJSONDelta object`
        - `type: "input_json_delta"`

          default: input_json_delta

        - `partial_json: string`
      - `BetaCitationsDelta object`
        - `type: "citations_delta"`

          default: citations_delta

        - `citation: BetaCitationCharLocation or BetaCitationPageLocation or BetaCitationContentBlockLocation or 2 more`
          - `BetaCitationCharLocation object`
          - `BetaCitationPageLocation object`
          - `BetaCitationContentBlockLocation object`
          - `BetaCitationsWebSearchResultLocation object`
          - `BetaCitationSearchResultLocation object`
      - `BetaThinkingDelta object`, described above
      - `BetaSignatureDelta object`
        - `type: "signature_delta"`

          default: signature_delta

        - `signature: string`

          The `signature` for this thinking block: an opaque value used to verify that the block was generated by Claude when it is passed back to the API. Delivered in a `signature_delta` event just before the block's `content_block_stop` event.

      - `BetaCompactionContentBlockDelta object`, described above
    - `index: number`
    - `replayed: optional boolean`

      `true` when the response that returned the token already showed this output.

  - `BetaRawContentBlockStopEvent object`, described above

### Beta Redacted Thinking Block

- `BetaRedactedThinkingBlock object`, described above

### Beta Redacted Thinking Block Param

- `BetaRedactedThinkingBlockParam object`
  - `type: "redacted_thinking"`
  - `data: string`

    The `data` value of this redacted thinking block, exactly as returned by the API in a previous response. Opaque and encrypted; pass it back unchanged.

### Beta Refusal Stop Details

- `BetaRefusalStopDetails object`, described above

### Beta Refusal Stop Details Resumption

- `BetaRefusalStopDetailsResumption = BetaResumptionAvailableOnOtherModel or BetaResumptionUnavailable`
  - `BetaResumptionAvailableOnOtherModel object`, described above
  - `BetaResumptionUnavailable object`

    This stop has no token.

    - `type: "unavailable"`

      default: unavailable

### Beta Request Document Block

- `BetaRequestDocumentBlock object`
  - `type: "document"`
  - `source: BetaBase64PDFSource or BetaPlainTextSource or BetaContentBlockSource or 2 more`
    - `BetaBase64PDFSource object`
      - `type: "base64"`
      - `data: string`

        format: byte

      - `media_type: "application/pdf"`
    - `BetaPlainTextSource object`
      - `type: "text"`
      - `data: string`
      - `media_type: "text/plain"`
    - `BetaContentBlockSource object`, described above
    - `BetaURLPDFSource object`
      - `type: "url"`
      - `url: string`
    - `BetaFileDocumentSource object`
      - `type: "file"`
      - `file_id: string`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

  - `citations: optional BetaCitationsConfigParam or null`
    - `enabled: optional boolean`
  - `context: optional string or null`

    minLength: 1

  - `title: optional string or null`

    minLength: 1, maxLength: 500

### Beta Request MCP Server Tool Configuration

- `BetaRequestMCPServerToolConfiguration object`
  - `allowed_tools: optional array of string or null`
  - `enabled: optional boolean or null`

### Beta Request MCP Server URL Definition

- `BetaRequestMCPServerURLDefinition object`
  - `type: "url"`
  - `name: string`
  - `url: string`
  - `authorization_token: optional string or null`
  - `tool_configuration: optional BetaRequestMCPServerToolConfiguration or null`
    - `allowed_tools: optional array of string or null`
    - `enabled: optional boolean or null`

### Beta Request MCP Tool Result Block Param

- `BetaRequestMCPToolResultBlockParam object`
  - `type: "mcp_tool_result"`
  - `tool_use_id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `content: optional string or array of BetaMCPToolResultContentParam`
    - `string`
    - `BetaMCPToolResultBlockParamContent = array of BetaMCPToolResultContentParam`
      - `BetaTextBlockParam object`
        - `type: "text"`
        - `text: string`

          minLength: 1

        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `citations: optional array of BetaTextCitationParam or null`
          - `BetaCitationCharLocationParam object`, described above
          - `BetaCitationPageLocationParam object`, described above
          - `BetaCitationContentBlockLocationParam object`, described above
          - `BetaCitationWebSearchResultLocationParam object`, described above
          - `BetaCitationSearchResultLocationParam object`, described above
      - `BetaMCPToolResultImageBlockParam object`, described above
  - `is_error: optional boolean`

### Beta Request Tool Addition Block

- `BetaRequestToolAdditionBlock object`

  Mid-conversation directive to make a tool available.

  `tool` is a reference to a tool (or MCP toolset) declared in the
  request's `tools`. Under the `inline-tools-2026-09-15` beta it may
  instead be a reference to a tool defined earlier in `messages`, or a
  `tool_definition` object that carries an inline tool definition in
  `definition` (the same object a `tools` entry holds). An `mcp_toolset`
  definition also requires `mcp-client-2026-09-15` or a later MCP beta. The tool is
  offered to the model from this point in the conversation onward.

  - `type: "tool_addition"`
  - `tool: BetaToolChangeToolReference or BetaToolChangeMCPToolReference or BetaToolChangeMCPToolsetReference or BetaToolChangeToolDefinitionParam`
    - `BetaToolChangeToolReference object`, described above
    - `BetaToolChangeMCPToolReference object`, described above
    - `BetaToolChangeMCPToolsetReference object`

      Reference to every tool in the named MCP server's toolset.

      - `type: "mcp_toolset_reference"`
      - `server_name: string`
    - `BetaToolChangeToolDefinitionParam object`

      A tool defined by value: `definition` is a `tools` entry (any kind
      `tools` accepts, an MCP toolset included). An `mcp_toolset` given here
      also requires `mcp-client-2026-09-15` or a later MCP beta.

      - `type: "tool_definition"`
      - `definition: BetaToolUnion`
        - `BetaTool object`
          - `type: optional "custom" or null`
          - `input_schema: object`

            [JSON schema](https://json-schema.org/draft/2020-12) for this tool's input.

            This defines the shape of the `input` that your tool accepts and that the model will produce.

            - `type: "object"`
            - `properties: optional map[unknown] or null`
            - `required: optional array of string or null`
          - `name: string`

            Name of the tool.

            This is how the tool will be called by the model and in `tool_use` blocks.

            minLength: 1, maxLength: 128, pattern: `^[a-zA-Z0-9_-]{1,128}$`

          - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
            - `"direct"`
            - `"code_execution_20250825"`
            - `"code_execution_20260120"`
            - `"code_execution_20260521"`
          - `cache_control: optional BetaCacheControlEphemeral or null`

            Create a cache control breakpoint at this content block.

            - `type: "ephemeral"`
            - `ttl: optional "5m" or "1h"`

              The time-to-live for the cache control breakpoint.

              This may be one the following values:

              - `5m`: 5 minutes
              - `1h`: 1 hour

              Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

              - `"5m"`
              - `"1h"`
          - `defer_loading: optional boolean`

            If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

          - `description: optional string`

            Description of what this tool does.

            Tool descriptions should be as detailed as possible. The more information that the model has about what the tool is and how to use it, the better it will perform. You can use natural language descriptions to reinforce important aspects of the tool input JSON schema.

          - `eager_input_streaming: optional boolean or null`

            Enable eager input streaming for this tool. When true, tool input parameters will be streamed incrementally as they are generated, and types will be inferred on-the-fly rather than buffering the full JSON output. When false, streaming is disabled for this tool even if the fine-grained-tool-streaming beta is active. When null (default), uses the default behavior based on beta headers.

          - `input_examples: optional array of map[unknown]`
          - `strict: optional boolean`

            When true, guarantees schema validation on tool names and inputs

        - `BetaToolBash20241022 object`, described above
        - `BetaToolBash20250124 object`, described above
        - `BetaCodeExecutionTool20250522 object`, described above
        - `BetaCodeExecutionTool20250825 object`, described above
        - `BetaCodeExecutionTool20260120 object`, described above
        - `BetaCodeExecutionTool20260521 object`, described above
        - `BetaBrowserToolset20260801 object`, described above
        - `BetaToolComputerUse20241022 object`, described above
        - `BetaMemoryTool20250818 object`, described above
        - `BetaToolComputerUse20250124 object`, described above
        - `BetaToolTextEditor20241022 object`, described above
        - `BetaToolComputerUse20251124 object`, described above
        - `BetaComputerToolset20260801 object`, described above
        - `BetaToolTextEditor20250124 object`, described above
        - `BetaToolTextEditor20250429 object`, described above
        - `BetaToolTextEditor20250728 object`, described above
        - `BetaWebSearchTool20250305 object`, described above
        - `BetaWebFetchTool20250910 object`, described above
        - `BetaWebSearchTool20260209 object`, described above
        - `BetaWebFetchTool20260209 object`, described above
        - `BetaWebFetchTool20260309 object`, described above
        - `BetaWebSearchTool20260318 object`, described above
        - `BetaWebFetchTool20260318 object`, described above
        - `BetaAdvisorTool20260301 object`, described above
        - `BetaToolSearchToolBM25_20251119 object`, described above
        - `BetaToolSearchToolRegex20251119 object`, described above
        - `BetaMCPToolset object`, described above
        - `BetaWaitTool20261101 object`, described above
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

### Beta Request Tool Removal Block

- `BetaRequestToolRemovalBlock object`

  Mid-conversation directive to withdraw a tool.

  `tool` references a tool (or MCP toolset) by name: one declared in the
  request's `tools` or defined earlier in `messages`. It is no longer
  offered to the model from this point in the conversation onward.

  - `type: "tool_removal"`
  - `tool: BetaToolChangeToolReference or BetaToolChangeMCPToolReference or BetaToolChangeMCPToolsetReference`
    - `BetaToolChangeToolReference object`, described above
    - `BetaToolChangeMCPToolReference object`, described above
    - `BetaToolChangeMCPToolsetReference object`

      Reference to every tool in the named MCP server's toolset.

      - `type: "mcp_toolset_reference"`
      - `server_name: string`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`

### Beta Response Tool

- `BetaResponseTool object`, described above

### Beta Response Tool Addition Block

- `BetaResponseToolAdditionBlock object`, described above

### Beta Response Tool Change MCP Tool Reference

- `BetaResponseToolChangeMCPToolReference object`, described above

### Beta Response Tool Change MCP Toolset Reference

- `BetaResponseToolChangeMCPToolsetReference object`, described above

### Beta Response Tool Change Tool Reference

- `BetaResponseToolChangeToolReference object`, described above

### Beta Response Tool Input Schema

- `BetaResponseToolInputSchema object`

  [JSON schema](https://json-schema.org/draft/2020-12) for this tool's input.

  This defines the shape of the `input` that your tool accepts and that the model will produce.

  - `type: "object"`
  - `properties: optional map[unknown] or null`
  - `required: optional array of string or null`

### Beta Response Tool Removal Block

- `BetaResponseToolRemovalBlock object`

  An entry of a `compaction` block's `tool_changes`: a tool of the
  request's `tools` (or an MCP tool or toolset) that the compacted range
  withdrew. Send it back unchanged.

  - `type: "tool_removal"`

    default: tool_removal

  - `tool: BetaResponseToolChangeToolReference or BetaResponseToolChangeMCPToolReference or BetaResponseToolChangeMCPToolsetReference`

    A reference to the withdrawn `tools` entry, MCP tool or MCP toolset.

    - `BetaResponseToolChangeToolReference object`, described above
    - `BetaResponseToolChangeMCPToolReference object`, described above
    - `BetaResponseToolChangeMCPToolsetReference object`, described above

### Beta Response Tool Union

- `BetaResponseToolUnion = BetaResponseTool or BetaToolBash20241022 or BetaToolBash20250124 or 26 more`
  - `BetaResponseTool object`, described above
  - `BetaToolBash20241022 object`, described above
  - `BetaToolBash20250124 object`, described above
  - `BetaCodeExecutionTool20250522 object`, described above
  - `BetaCodeExecutionTool20250825 object`, described above
  - `BetaCodeExecutionTool20260120 object`, described above
  - `BetaCodeExecutionTool20260521 object`, described above
  - `BetaBrowserToolset20260801 object`, described above
  - `BetaToolComputerUse20241022 object`, described above
  - `BetaMemoryTool20250818 object`, described above
  - `BetaToolComputerUse20250124 object`, described above
  - `BetaToolTextEditor20241022 object`, described above
  - `BetaToolComputerUse20251124 object`, described above
  - `BetaComputerToolset20260801 object`, described above
  - `BetaToolTextEditor20250124 object`, described above
  - `BetaToolTextEditor20250429 object`, described above
  - `BetaToolTextEditor20250728 object`, described above
  - `BetaWebSearchTool20250305 object`, described above
  - `BetaWebFetchTool20250910 object`, described above
  - `BetaWebSearchTool20260209 object`, described above
  - `BetaWebFetchTool20260209 object`, described above
  - `BetaWebFetchTool20260309 object`, described above
  - `BetaWebSearchTool20260318 object`, described above
  - `BetaWebFetchTool20260318 object`, described above
  - `BetaAdvisorTool20260301 object`, described above
  - `BetaToolSearchToolBM25_20251119 object`, described above
  - `BetaToolSearchToolRegex20251119 object`, described above
  - `BetaMCPToolset object`, described above
  - `BetaWaitTool20261101 object`, described above

### Beta Resumption Available

- `BetaResumptionAvailable object`, described above

### Beta Resumption Available On Other Model

- `BetaResumptionAvailableOnOtherModel object`, described above

### Beta Resumption Disabled

- `BetaResumptionDisabled object`

  End the response at a limit.

  - `type: "disabled"`

### Beta Resumption Enabled

- `BetaResumptionEnabled object`

  Pause the turn at a limit.

  - `type: "enabled"`
  - `token: optional string or null`

    The token in `stop_details.resumption` of the response that this request continues.

### Beta Resumption Param

- `BetaResumptionParam = BetaResumptionEnabled or BetaResumptionDisabled`
  - `BetaResumptionEnabled object`

    Pause the turn at a limit.

    - `type: "enabled"`
    - `token: optional string or null`

      The token in `stop_details.resumption` of the response that this request continues.

  - `BetaResumptionDisabled object`

    End the response at a limit.

    - `type: "disabled"`

### Beta Resumption Request Changed Error Details

- `BetaResumptionRequestChangedErrorDetails object`
  - `error_code: "resumption_request_changed"`

### Beta Resumption Token Check Unavailable Error Details

- `BetaResumptionTokenCheckUnavailableErrorDetails object`
  - `error_code: "resumption_token_check_unavailable"`

### Beta Resumption Token Invalid Error Details

- `BetaResumptionTokenInvalidErrorDetails object`
  - `error_code: "resumption_token_invalid"`

### Beta Resumption Token Required Error Details

- `BetaResumptionTokenRequiredErrorDetails object`
  - `error_code: "resumption_token_required"`

### Beta Resumption Token Unusable Error Details

- `BetaResumptionTokenUnusableErrorDetails object`
  - `error_code: "resumption_token_unusable"`

### Beta Resumption Unavailable

- `BetaResumptionUnavailable object`

  This stop has no token.

  - `type: "unavailable"`

    default: unavailable

### Beta Schema Enforcement Failed Stop Details

- `BetaSchemaEnforcementFailedStopDetails object`

  The model's output didn't match your schema.

  - `type: "schema_enforcement_failed"`

    default: schema_enforcement_failed

### Beta Search Result Block Param

- `BetaSearchResultBlockParam object`
  - `type: "search_result"`
  - `content: array of BetaTextBlockParam`
    - `type: "text"`
    - `text: string`

      minLength: 1

    - `cache_control: optional BetaCacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

      - `type: "ephemeral"`
      - `ttl: optional "5m" or "1h"`

        The time-to-live for the cache control breakpoint.

        This may be one the following values:

        - `5m`: 5 minutes
        - `1h`: 1 hour

        Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

        - `"5m"`
        - `"1h"`
    - `citations: optional array of BetaTextCitationParam or null`
      - `BetaCitationCharLocationParam object`, described above
      - `BetaCitationPageLocationParam object`, described above
      - `BetaCitationContentBlockLocationParam object`, described above
      - `BetaCitationWebSearchResultLocationParam object`, described above
      - `BetaCitationSearchResultLocationParam object`, described above
  - `source: string`
  - `title: string`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

  - `citations: optional BetaCitationsConfigParam`
    - `enabled: optional boolean`

### Beta Server Timeout Stop Details

- `BetaServerTimeoutStopDetails object`

  The response reached the server timeout.

  - `type: "server_timeout"`

    default: server_timeout

  - `resumption: BetaStopDetailsResumption`

    Whether this stop has a token.

    - `BetaResumptionAvailable object`, described above
    - `BetaResumptionUnavailable object`

      This stop has no token.

      - `type: "unavailable"`

        default: unavailable

### Beta Server Tool Caller

- `BetaServerToolCaller object`

  Tool invocation generated by a server-side tool.

  - `type: "code_execution_20250825"`
  - `tool_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Server Tool Caller 20260120

- `BetaServerToolCaller20260120 object`
  - `type: "code_execution_20260120"`
  - `tool_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Server Tool Usage

- `BetaServerToolUsage object`
  - `web_fetch_requests: number`

    The number of web fetch tool requests.

    default: 0, minimum: 0

  - `web_search_requests: number`

    The number of web search tool requests.

    default: 0, minimum: 0

### Beta Server Tool Use Block

- `BetaServerToolUseBlock object`
  - `type: "server_tool_use"`

    default: server_tool_use

  - `id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: map[unknown]`
  - `name: "advisor" or "web_search" or "web_fetch" or 5 more`
    - `"advisor"`
    - `"web_search"`
    - `"web_fetch"`
    - `"code_execution"`
    - `"bash_code_execution"`
    - `"text_editor_code_execution"`
    - `"tool_search_tool_regex"`
    - `"tool_search_tool_bm25"`
  - `caller: optional BetaDirectCaller or BetaServerToolCaller or BetaServerToolCaller20260120`
    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Server Tool Use Block Param

- `BetaServerToolUseBlockParam object`
  - `type: "server_tool_use"`
  - `id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: map[unknown]`
  - `name: "advisor" or "web_search" or "web_fetch" or 5 more`
    - `"advisor"`
    - `"web_search"`
    - `"web_fetch"`
    - `"code_execution"`
    - `"bash_code_execution"`
    - `"text_editor_code_execution"`
    - `"tool_search_tool_regex"`
    - `"tool_search_tool_bm25"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `caller: optional BetaDirectCaller or BetaServerToolCaller or BetaServerToolCaller20260120`
    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Signature Delta

- `BetaSignatureDelta object`
  - `type: "signature_delta"`

    default: signature_delta

  - `signature: string`

    The `signature` for this thinking block: an opaque value used to verify that the block was generated by Claude when it is passed back to the API. Delivered in a `signature_delta` event just before the block's `content_block_stop` event.

### Beta Skill Params

- `BetaSkillParams object`

  Specification for a skill to be loaded in a container.

  - `type: "anthropic" or "custom"`

    Type of skill - either 'anthropic' (built-in) or 'custom' (user-defined)

    - `"anthropic"`
    - `"custom"`
  - `skill_id: string`

    Skill ID

    minLength: 1, maxLength: 64

  - `version: optional string`

    Skill version or 'latest' for most recent version

    minLength: 1, maxLength: 64

### Beta Stop Details

- `BetaStopDetails = BetaRefusalStopDetails or BetaPauseStopDetails or BetaMaxTokensStopDetails or 7 more`
  - `BetaRefusalStopDetails object`, described above
  - `BetaPauseStopDetails object`, described above
  - `BetaMaxTokensStopDetails object`, described above
  - `BetaServerTimeoutStopDetails object`, described above
  - `BetaEndTurnStopDetails object`

    The model reached a natural stopping point.

    - `type: "end_turn"`

      default: end_turn

  - `BetaToolUseStopDetails object`

    The model called one or more tools.

    - `type: "tool_use"`

      default: tool_use

  - `BetaStopSequenceStopDetails object`

    The model wrote a stop sequence.

    - `type: "stop_sequence"`

      default: stop_sequence

  - `BetaCompactionStopDetails object`

    The server compacted the conversation.

    - `type: "compaction"`

      default: compaction

  - `BetaModelContextWindowExceededStopDetails object`

    The turn filled the model's context window.

    - `type: "model_context_window_exceeded"`

      default: model_context_window_exceeded

  - `BetaSchemaEnforcementFailedStopDetails object`

    The model's output didn't match your schema.

    - `type: "schema_enforcement_failed"`

      default: schema_enforcement_failed

### Beta Stop Details Resumption

- `BetaStopDetailsResumption = BetaResumptionAvailable or BetaResumptionUnavailable`
  - `BetaResumptionAvailable object`, described above
  - `BetaResumptionUnavailable object`

    This stop has no token.

    - `type: "unavailable"`

      default: unavailable

### Beta Stop Reason

- `BetaStopReason = "end_turn" or "max_tokens" or "stop_sequence" or 7 more`
  - `"end_turn"`
  - `"max_tokens"`
  - `"stop_sequence"`
  - `"tool_use"`
  - `"pause_turn"`
  - `"server_timeout"`
  - `"compaction"`
  - `"refusal"`
  - `"model_context_window_exceeded"`
  - `"schema_enforcement_failed"`

### Beta Stop Sequence Stop Details

- `BetaStopSequenceStopDetails object`

  The model wrote a stop sequence.

  - `type: "stop_sequence"`

    default: stop_sequence

### Beta Summarize Compaction

- `BetaSummarizeCompaction object`

  Compact the whole conversation and return a signed `compaction` block,
  alone, that a later request sends back first in `messages`, in place of
  the messages it summarizes. There is no trigger and no pause flag: sending
  the parameter compacts, and nothing is sampled after the block.

  The summarization prompt is the server's own unless `instructions` are
  given, which then replace it for this request; a value that is empty or
  only whitespace counts as absent.

  - `type: "summarize"`
  - `instructions: optional string or null`

    Replaces the server's default summarization prompt for this request. An empty or whitespace-only value counts as absent.

    maxLength: 16384

### Beta System Message Output Config

- `BetaSystemMessageOutputConfig object`

  Per-message output configuration on a role:"system" input message.

  Fields here apply per-turn; `format` remains top-level only. An
  empty `{}` is accepted on a message that carries content; a message
  with neither content nor output_config fields is rejected.

  - `effort: optional "low" or "medium" or "high" or 2 more or null`

    How much effort the model should put into its response. Higher effort levels may result in more thorough analysis but take longer.

    Valid values are `low`, `medium`, `high`, `xhigh`, or `max`.

    - `"low"`
    - `"medium"`
    - `"high"`
    - `"xhigh"`
    - `"max"`

### Beta System Message Param

- `BetaSystemMessageParam object`
  - `role: "system"`
  - `clear_at: optional "next_user_message" or "never" or null`

    How long this system message's text stays in front of the model. `"never"` (the default) renders it on every request that includes it. `"next_user_message"` renders it only for the user turn it follows: once a later `role: "user"` message exists in `messages` the message stays in the array (send it unchanged) but is no longer shown to the model. Only permitted on `role: "system"` messages.

    - `"next_user_message"`
    - `"never"`
  - `content: optional string or array of BetaTextBlockParam or BetaRequestToolAdditionBlock or BetaRequestToolRemovalBlock`
    - `string`
    - `Blocks = array of BetaTextBlockParam or BetaRequestToolAdditionBlock or BetaRequestToolRemovalBlock`
      - `BetaTextBlockParam object`, described above
      - `BetaRequestToolAdditionBlock object`, described above
      - `BetaRequestToolRemovalBlock object`, described above
  - `output_config: optional BetaSystemMessageOutputConfig or null`

    Per-message output configuration on a role:"system" input message.

    Fields here apply per-turn; `format` remains top-level only. An
    empty `{}` is accepted on a message that carries content; a message
    with neither content nor output_config fields is rejected.

    - `effort: optional "low" or "medium" or "high" or 2 more or null`

      How much effort the model should put into its response. Higher effort levels may result in more thorough analysis but take longer.

      Valid values are `low`, `medium`, `high`, `xhigh`, or `max`.

      - `"low"`
      - `"medium"`
      - `"high"`
      - `"xhigh"`
      - `"max"`

### Beta Text Block

- `BetaTextBlock object`, described above

### Beta Text Block Param

- `BetaTextBlockParam object`, described above

### Beta Text Citation

- `BetaTextCitation = BetaCitationCharLocation or BetaCitationPageLocation or BetaCitationContentBlockLocation or 2 more`
  - `BetaCitationCharLocation object`, described above
  - `BetaCitationPageLocation object`, described above
  - `BetaCitationContentBlockLocation object`, described above
  - `BetaCitationsWebSearchResultLocation object`, described above
  - `BetaCitationSearchResultLocation object`, described above

### Beta Text Citation Param

- `BetaTextCitationParam = BetaCitationCharLocationParam or BetaCitationPageLocationParam or BetaCitationContentBlockLocationParam or 2 more`
  - `BetaCitationCharLocationParam object`, described above
  - `BetaCitationPageLocationParam object`, described above
  - `BetaCitationContentBlockLocationParam object`, described above
  - `BetaCitationWebSearchResultLocationParam object`, described above
  - `BetaCitationSearchResultLocationParam object`, described above

### Beta Text Delta

- `BetaTextDelta object`
  - `type: "text_delta"`

    default: text_delta

  - `text: string`

### Beta Text Editor Code Execution Create Result Block

- `BetaTextEditorCodeExecutionCreateResultBlock object`
  - `type: "text_editor_code_execution_create_result"`

    default: text_editor_code_execution_create_result

  - `is_file_update: boolean`

### Beta Text Editor Code Execution Create Result Block Param

- `BetaTextEditorCodeExecutionCreateResultBlockParam object`
  - `type: "text_editor_code_execution_create_result"`
  - `is_file_update: boolean`

### Beta Text Editor Code Execution Str Replace Result Block

- `BetaTextEditorCodeExecutionStrReplaceResultBlock object`, described above

### Beta Text Editor Code Execution Str Replace Result Block Param

- `BetaTextEditorCodeExecutionStrReplaceResultBlockParam object`, described above

### Beta Text Editor Code Execution Tool Result Block

- `BetaTextEditorCodeExecutionToolResultBlock object`, described above

### Beta Text Editor Code Execution Tool Result Block Param

- `BetaTextEditorCodeExecutionToolResultBlockParam object`
  - `type: "text_editor_code_execution_tool_result"`
  - `content: BetaTextEditorCodeExecutionToolResultErrorParam or BetaTextEditorCodeExecutionViewResultBlockParam or BetaTextEditorCodeExecutionCreateResultBlockParam or BetaTextEditorCodeExecutionStrReplaceResultBlockParam`
    - `BetaTextEditorCodeExecutionToolResultErrorParam object`, described above
    - `BetaTextEditorCodeExecutionViewResultBlockParam object`, described above
    - `BetaTextEditorCodeExecutionCreateResultBlockParam object`
      - `type: "text_editor_code_execution_create_result"`
      - `is_file_update: boolean`
    - `BetaTextEditorCodeExecutionStrReplaceResultBlockParam object`, described above
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`

### Beta Text Editor Code Execution Tool Result Error Object

- `BetaTextEditorCodeExecutionToolResultErrorObject object`, described above

### Beta Text Editor Code Execution Tool Result Error Param

- `BetaTextEditorCodeExecutionToolResultErrorParam object`, described above

### Beta Text Editor Code Execution View Result Block

- `BetaTextEditorCodeExecutionViewResultBlock object`, described above

### Beta Text Editor Code Execution View Result Block Param

- `BetaTextEditorCodeExecutionViewResultBlockParam object`, described above

### Beta Thinking Block

- `BetaThinkingBlock object`, described above

### Beta Thinking Block Binding

- `BetaThinkingBlockBinding object`

  Controls for block binding: what happens when a thinking block this
  request sends back fails the conversation check. Every field is optional;
  an empty object means every default.

  - `prefix_mismatch_behavior: optional BetaThinkingPrefixMismatchBehavior or null`

    "error" (default) | "drop_block". What happens when a thinking block in `messages` fails the conversation check (it was created in a different conversation, or the messages before it have changed since). "error" fails the request with a 400 error. "drop_block" removes the failing blocks and the request proceeds; each removal is reported in `input_transformations`.

    - `"error"`
    - `"drop_block"`

### Beta Thinking Block Param

- `BetaThinkingBlockParam object`, described above

### Beta Thinking Config Adaptive

- `BetaThinkingConfigAdaptive object`
  - `type: "adaptive"`
  - `block_binding: optional BetaThinkingBlockBinding or null`

    Controls for block binding: what happens when a thinking block this request sends back fails the conversation check. `null`, absent or an empty object means every default.

    - `prefix_mismatch_behavior: optional BetaThinkingPrefixMismatchBehavior or null`

      "error" (default) | "drop_block". What happens when a thinking block in `messages` fails the conversation check (it was created in a different conversation, or the messages before it have changed since). "error" fails the request with a 400 error. "drop_block" removes the failing blocks and the request proceeds; each removal is reported in `input_transformations`.

      - `"error"`
      - `"drop_block"`
  - `display: optional "summarized" or "omitted" or "updates" or "titles" or null`

    Controls how thinking content appears in the response. When set to `summarized`, thinking is returned normally. When set to `omitted`, thinking content is redacted but a signature is returned for multi-turn continuity. The default depends on the model; see [Controlling thinking display](../../api-guides/build-with-claude/thinking.md#controlling-thinking-display).

    - `"summarized"`
    - `"omitted"`
    - `"updates"`
    - `"titles"`

### Beta Thinking Config Between Tools

- `BetaThinkingConfigBetweenTools object`
  - `type: "between_tools"`

### Beta Thinking Config Disabled

- `BetaThinkingConfigDisabled object`
  - `type: "disabled"`

### Beta Thinking Config Enabled

- `BetaThinkingConfigEnabled object`, described above

### Beta Thinking Config Param

- `BetaThinkingConfigParam = BetaThinkingConfigEnabled or BetaThinkingConfigDisabled or BetaThinkingConfigBetweenTools or BetaThinkingConfigAdaptive`

  Configuration for Claude's thinking.

  With `{"type": "adaptive"}`, Claude decides when and how much to think. With `{"type": "enabled"}` (manual extended thinking), you set a `budget_tokens` of at least 1,024. Thinking tokens count toward your `max_tokens` limit.

  Which `type` values are accepted, and what happens when you omit `thinking`, depend on the model. See [thinking](../../api-guides/build-with-claude/thinking.md#configuring-thinking) for each model's behavior.

  - `BetaThinkingConfigEnabled object`, described above
  - `BetaThinkingConfigDisabled object`
    - `type: "disabled"`
  - `BetaThinkingConfigBetweenTools object`
    - `type: "between_tools"`
  - `BetaThinkingConfigAdaptive object`, described above

### Beta Thinking Delta

- `BetaThinkingDelta object`, described above

### Beta Thinking Dropped Input Transformation

- `BetaThinkingDroppedInputTransformation object`, described above

### Beta Thinking Mismatch Allowed Input Transformation

- `BetaThinkingMismatchAllowedInputTransformation object`, described above

### Beta Thinking Prefix Mismatch Behavior

- `BetaThinkingPrefixMismatchBehavior = "error" or "drop_block"`

  What happens when a thinking block in `messages` fails the conversation
  check: it was created in a different conversation, or the messages before
  it have changed since. `"error"` (the default) fails the request with a
  400 error. `"drop_block"` removes the failing blocks and the request
  proceeds; the model no longer sees the dropped reasoning.

  - `"error"`
  - `"drop_block"`

### Beta Thinking Turns

- `BetaThinkingTurns object`
  - `type: "thinking_turns"`
  - `value: number`

    minimum: 1

### Beta Thread Continue Params

- `BetaThreadContinueParams object`

  Resume from the response named by `previous_message_id`.

  - `type: "continue"`
  - `previous_message_id: string`

    The `id` of the previous response in this Thread.

### Beta Thread Create Params

- `BetaThreadCreateParams object`

  Start holding conversation state under this response's `id`.

  - `type: "create"`

### Beta Token Task Budget

- `BetaTokenTaskBudget object`

  User-configurable total token budget across contexts.

  - `type: "tokens"`

    The budget type. Currently only 'tokens' is supported.

  - `total: number`

    Total token budget across all contexts in the session.

    minimum: 1024

  - `remaining: optional number or null`

    Remaining tokens in the budget. Use this to track usage across contexts when implementing compaction client-side. Defaults to total if not provided.

    minimum: 0

### Beta Tool

- `BetaTool object`, described above

### Beta Tool Bash 20241022

- `BetaToolBash20241022 object`, described above

### Beta Tool Bash 20250124

- `BetaToolBash20250124 object`
  - `type: "bash_20250124"`
  - `name: "bash"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `input_examples: optional array of map[unknown]`
  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Beta Tool Change MCP Tool Reference

- `BetaToolChangeMCPToolReference object`, described above

### Beta Tool Change MCP Toolset Reference

- `BetaToolChangeMCPToolsetReference object`

  Reference to every tool in the named MCP server's toolset.

  - `type: "mcp_toolset_reference"`
  - `server_name: string`

### Beta Tool Change Tool Definition

- `BetaToolChangeToolDefinition object`, described above

### Beta Tool Change Tool Definition Param

- `BetaToolChangeToolDefinitionParam object`, described above

### Beta Tool Change Tool Reference

- `BetaToolChangeToolReference object`, described above

### Beta Tool Choice

- `BetaToolChoice = BetaToolChoiceAuto or BetaToolChoiceAny or BetaToolChoiceTool or BetaToolChoiceNone`

  How the model should use the provided tools. The model can use a specific tool, any available tool, decide by itself, or not use tools at all.

  - `BetaToolChoiceAuto object`

    The model will automatically decide whether to use tools.

    - `type: "auto"`
    - `disable_parallel_tool_use: optional boolean`

      Whether to disable parallel tool use.

      Defaults to `false`. If set to `true`, the model will output at most one tool use.

  - `BetaToolChoiceAny object`

    The model will use any available tools.

    - `type: "any"`
    - `disable_parallel_tool_use: optional boolean`

      Whether to disable parallel tool use.

      Defaults to `false`. If set to `true`, the model will output exactly one tool use.

  - `BetaToolChoiceTool object`

    The model will use the specified tool with `tool_choice.name`.

    - `type: "tool"`
    - `name: string`

      The name of the tool to use.

    - `disable_parallel_tool_use: optional boolean`

      Whether to disable parallel tool use.

      Defaults to `false`. If set to `true`, the model will output exactly one tool use.

  - `BetaToolChoiceNone object`

    The model will not be allowed to use tools.

    - `type: "none"`

### Beta Tool Choice Any

- `BetaToolChoiceAny object`, described above

### Beta Tool Choice Auto

- `BetaToolChoiceAuto object`, described above

### Beta Tool Choice None

- `BetaToolChoiceNone object`

  The model will not be allowed to use tools.

  - `type: "none"`

### Beta Tool Choice Tool

- `BetaToolChoiceTool object`, described above

### Beta Tool Computer Use 20241022

- `BetaToolComputerUse20241022 object`
  - `type: "computer_20241022"`
  - `display_height_px: number`

    The height of the display in pixels.

    minimum: 1

  - `display_width_px: number`

    The width of the display in pixels.

    minimum: 1

  - `name: "computer"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `display_number: optional number or null`

    The X11 display number (e.g. 0, 1) for the display.

    minimum: 0

  - `input_examples: optional array of map[unknown]`
  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Beta Tool Computer Use 20250124

- `BetaToolComputerUse20250124 object`
  - `type: "computer_20250124"`
  - `display_height_px: number`

    The height of the display in pixels.

    minimum: 1

  - `display_width_px: number`

    The width of the display in pixels.

    minimum: 1

  - `name: "computer"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `display_number: optional number or null`

    The X11 display number (e.g. 0, 1) for the display.

    minimum: 0

  - `input_examples: optional array of map[unknown]`
  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Beta Tool Computer Use 20251124

- `BetaToolComputerUse20251124 object`
  - `type: "computer_20251124"`
  - `display_height_px: number`

    The height of the display in pixels.

    minimum: 1

  - `display_width_px: number`

    The width of the display in pixels.

    minimum: 1

  - `name: "computer"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `display_number: optional number or null`

    The X11 display number (e.g. 0, 1) for the display.

    minimum: 0

  - `enable_zoom: optional boolean`

    Whether to enable an action to take a zoomed-in screenshot of the screen.

  - `input_examples: optional array of map[unknown]`
  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Beta Tool Reference Block

- `BetaToolReferenceBlock object`
  - `type: "tool_reference"`

    default: tool_reference

  - `tool_name: string`

    minLength: 1, maxLength: 256, pattern: `^[a-zA-Z0-9_-]{1,256}$`

### Beta Tool Reference Block Param

- `BetaToolReferenceBlockParam object`

  Tool reference block that can be included in tool_result content.

  - `type: "tool_reference"`
  - `tool_name: string`

    minLength: 1, maxLength: 256, pattern: `^[a-zA-Z0-9_-]{1,256}$`

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`

### Beta Tool Result Block Param

- `BetaToolResultBlockParam object`
  - `type: "tool_result"`
  - `tool_use_id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `content: optional string or array of BetaTextBlockParam or BetaImageBlockParam or BetaSearchResultBlockParam or 3 more`
    - `string`
    - `array of BetaTextBlockParam or BetaImageBlockParam or BetaSearchResultBlockParam or 3 more`
      - `BetaTextBlockParam object`, described above
      - `BetaImageBlockParam object`, described above
      - `BetaSearchResultBlockParam object`
        - `type: "search_result"`
        - `content: array of BetaTextBlockParam`
          - `type: "text"`
          - `text: string`

            minLength: 1

          - `cache_control: optional BetaCacheControlEphemeral or null`

            Create a cache control breakpoint at this content block.

          - `citations: optional array of BetaTextCitationParam or null`
        - `source: string`
        - `title: string`
        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `citations: optional BetaCitationsConfigParam`
          - `enabled: optional boolean`
      - `BetaRequestDocumentBlock object`
        - `type: "document"`
        - `source: BetaBase64PDFSource or BetaPlainTextSource or BetaContentBlockSource or 2 more`
          - `BetaBase64PDFSource object`
            - `type: "base64"`
            - `data: string`

              format: byte

            - `media_type: "application/pdf"`
          - `BetaPlainTextSource object`
            - `type: "text"`
            - `data: string`
            - `media_type: "text/plain"`
          - `BetaContentBlockSource object`, described above
          - `BetaURLPDFSource object`
            - `type: "url"`
            - `url: string`
          - `BetaFileDocumentSource object`
            - `type: "file"`
            - `file_id: string`
        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `citations: optional BetaCitationsConfigParam or null`
        - `context: optional string or null`

          minLength: 1

        - `title: optional string or null`

          minLength: 1, maxLength: 500

      - `BetaToolReferenceBlockParam object`, described above
      - `BetaBrowserStateBlockParam object`, described above
  - `is_error: optional boolean`
  - `status: optional "running" or "completed" or "failed"`

    The state of the tool call after this result. `running` keeps the call open, so that later `user` messages can send more results for it. `running` works only for a call to a custom tool that the request defines, and only when the model made that call directly, not from code execution. The request must then declare the `wait_20261101` tool. `completed` and `failed` end the call, and `failed` means the same as `is_error: true`. `status` and `is_error` cannot be sent together. Without `status`, the call ends as `failed` if `is_error` is true, and as `completed` otherwise.

    - `"running"`
    - `"completed"`
    - `"failed"`
  - `toolset_name: optional string or null`

    For a toolset member tool_result, the toolset family of the paired tool_use.

    minLength: 1, maxLength: 64, pattern: `^[a-zA-Z0-9_-]+$`

### Beta Tool Search Tool BM25 20251119

- `BetaToolSearchToolBM25_20251119 object`
  - `type: "tool_search_tool_bm25_20251119" or "tool_search_tool_bm25"`
    - `"tool_search_tool_bm25_20251119"`
    - `"tool_search_tool_bm25"`
  - `name: "tool_search_tool_bm25"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Beta Tool Search Tool Regex 20251119

- `BetaToolSearchToolRegex20251119 object`
  - `type: "tool_search_tool_regex_20251119" or "tool_search_tool_regex"`
    - `"tool_search_tool_regex_20251119"`
    - `"tool_search_tool_regex"`
  - `name: "tool_search_tool_regex"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Beta Tool Search Tool Result Block

- `BetaToolSearchToolResultBlock object`, described above

### Beta Tool Search Tool Result Block Param

- `BetaToolSearchToolResultBlockParam object`
  - `type: "tool_search_tool_result"`
  - `content: BetaToolSearchToolResultErrorParam or BetaToolSearchToolSearchResultBlockParam`
    - `BetaToolSearchToolResultErrorParam object`, described above
    - `BetaToolSearchToolSearchResultBlockParam object`
      - `type: "tool_search_tool_search_result"`
      - `tool_references: array of BetaToolReferenceBlockParam`
        - `type: "tool_reference"`
        - `tool_name: string`

          minLength: 1, maxLength: 256, pattern: `^[a-zA-Z0-9_-]{1,256}$`

        - `cache_control: optional BetaCacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

          - `type: "ephemeral"`
          - `ttl: optional "5m" or "1h"`

            The time-to-live for the cache control breakpoint.

            This may be one the following values:

            - `5m`: 5 minutes
            - `1h`: 1 hour

            Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

            - `"5m"`
            - `"1h"`
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

### Beta Tool Search Tool Result Error Object

- `BetaToolSearchToolResultErrorObject object`, described above

### Beta Tool Search Tool Result Error Param

- `BetaToolSearchToolResultErrorParam object`, described above

### Beta Tool Search Tool Search Result Block

- `BetaToolSearchToolSearchResultBlock object`, described above

### Beta Tool Search Tool Search Result Block Param

- `BetaToolSearchToolSearchResultBlockParam object`, described above

### Beta Tool Text Editor 20241022

- `BetaToolTextEditor20241022 object`
  - `type: "text_editor_20241022"`
  - `name: "str_replace_editor"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `input_examples: optional array of map[unknown]`
  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Beta Tool Text Editor 20250124

- `BetaToolTextEditor20250124 object`
  - `type: "text_editor_20250124"`
  - `name: "str_replace_editor"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `input_examples: optional array of map[unknown]`
  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Beta Tool Text Editor 20250429

- `BetaToolTextEditor20250429 object`
  - `type: "text_editor_20250429"`
  - `name: "str_replace_based_edit_tool"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `input_examples: optional array of map[unknown]`
  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Beta Tool Text Editor 20250728

- `BetaToolTextEditor20250728 object`
  - `type: "text_editor_20250728"`
  - `name: "str_replace_based_edit_tool"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `input_examples: optional array of map[unknown]`
  - `max_characters: optional number or null`

    Maximum number of characters to display when viewing a file. If not specified, defaults to displaying the full file.

    minimum: 1

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Beta Tool Union

- `BetaToolUnion = BetaTool or BetaToolBash20241022 or BetaToolBash20250124 or 26 more`
  - `BetaTool object`, described above
  - `BetaToolBash20241022 object`, described above
  - `BetaToolBash20250124 object`, described above
  - `BetaCodeExecutionTool20250522 object`, described above
  - `BetaCodeExecutionTool20250825 object`, described above
  - `BetaCodeExecutionTool20260120 object`, described above
  - `BetaCodeExecutionTool20260521 object`, described above
  - `BetaBrowserToolset20260801 object`, described above
  - `BetaToolComputerUse20241022 object`, described above
  - `BetaMemoryTool20250818 object`, described above
  - `BetaToolComputerUse20250124 object`, described above
  - `BetaToolTextEditor20241022 object`, described above
  - `BetaToolComputerUse20251124 object`, described above
  - `BetaComputerToolset20260801 object`, described above
  - `BetaToolTextEditor20250124 object`, described above
  - `BetaToolTextEditor20250429 object`, described above
  - `BetaToolTextEditor20250728 object`, described above
  - `BetaWebSearchTool20250305 object`, described above
  - `BetaWebFetchTool20250910 object`, described above
  - `BetaWebSearchTool20260209 object`, described above
  - `BetaWebFetchTool20260209 object`, described above
  - `BetaWebFetchTool20260309 object`, described above
  - `BetaWebSearchTool20260318 object`, described above
  - `BetaWebFetchTool20260318 object`, described above
  - `BetaAdvisorTool20260301 object`, described above
  - `BetaToolSearchToolBM25_20251119 object`, described above
  - `BetaToolSearchToolRegex20251119 object`, described above
  - `BetaMCPToolset object`, described above
  - `BetaWaitTool20261101 object`, described above

### Beta Tool Use Block

- `BetaToolUseBlock object`, described above

### Beta Tool Use Block Param

- `BetaToolUseBlockParam object`
  - `type: "tool_use"`
  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: map[unknown]`
  - `name: string`

    minLength: 1, maxLength: 200

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `caller: optional BetaDirectCaller or BetaServerToolCaller or BetaServerToolCaller20260120`
    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `toolset_name: optional string or null`

    For a toolset member tool_use, the toolset family this member belongs to.

    minLength: 1, maxLength: 64, pattern: `^[a-zA-Z0-9_-]+$`

### Beta Tool Use Caller

- `BetaToolUseCaller = BetaDirectCaller or BetaServerToolCaller or BetaServerToolCaller20260120`

  Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `BetaDirectCaller object`

    Tool invocation directly from the model.

    - `type: "direct"`
  - `BetaServerToolCaller object`

    Tool invocation generated by a server-side tool.

    - `type: "code_execution_20250825"`
    - `tool_id: string`

      pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `BetaServerToolCaller20260120 object`
    - `type: "code_execution_20260120"`
    - `tool_id: string`

      pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Tool Use Stop Details

- `BetaToolUseStopDetails object`

  The model called one or more tools.

  - `type: "tool_use"`

    default: tool_use

### Beta Tool Uses Keep

- `BetaToolUsesKeep object`
  - `type: "tool_uses"`
  - `value: number`

    minimum: 0

### Beta Tool Uses Trigger

- `BetaToolUsesTrigger object`
  - `type: "tool_uses"`
  - `value: number`

    minimum: 1

### Beta Toolset Tool Use Block

- `BetaToolsetToolUseBlock = BetaBrowserToolUseBlock or BetaComputerToolUseBlock or BetaToolUseBlock`
  - `BetaBrowserToolUseBlock = BetaBrowserNavigateToolUseBlock or BetaBrowserListTabsToolUseBlock or BetaBrowserNewTabToolUseBlock or 28 more`, described above
  - `BetaComputerToolUseBlock = BetaComputerKeyToolUseBlock or BetaComputerHoldKeyToolUseBlock or BetaComputerTypeToolUseBlock or 14 more`
    - `BetaComputerKeyToolUseBlock object`
      - `type: "tool_use"`

        default: tool_use

      - `id: string`

        pattern: `^[a-zA-Z0-9_-]+$`

      - `input: BetaComputerKeyInput`

        Press a key or key-combination on the keyboard. Use "+" to combine modifiers with
        a key (e.g. "ctrl+s", "alt+Tab", "ctrl+shift+Escape"). Key names are
        case-insensitive; common names like "Return", "Tab", "Escape", "Up", "Down",
        "Left", "Right", "Home", "End", "Page_Up", "Page_Down", "Delete", "BackSpace" are
        supported.

        - `text: string`

          The key or key-combination to press.

        - `repeat: optional number or null`

          Number of times to repeat the key press. Default is 1.

          minimum: 1, maximum: 100

      - `name: "key"`
      - `toolset_name: "computer"`
      - `caller: optional BetaToolUseCaller`

        Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `BetaComputerHoldKeyToolUseBlock object`, described above
    - `BetaComputerTypeToolUseBlock object`, described above
    - `BetaComputerCursorPositionToolUseBlock object`, described above
    - `BetaComputerMouseMoveToolUseBlock object`, described above
    - `BetaComputerLeftMouseDownToolUseBlock object`, described above
    - `BetaComputerLeftMouseUpToolUseBlock object`, described above
    - `BetaComputerLeftClickToolUseBlock object`, described above
    - `BetaComputerLeftClickDragToolUseBlock object`, described above
    - `BetaComputerRightClickToolUseBlock object`, described above
    - `BetaComputerMiddleClickToolUseBlock object`, described above
    - `BetaComputerDoubleClickToolUseBlock object`, described above
    - `BetaComputerTripleClickToolUseBlock object`, described above
    - `BetaComputerScrollToolUseBlock object`, described above
    - `BetaComputerWaitToolUseBlock object`, described above
    - `BetaComputerScreenshotToolUseBlock object`, described above
    - `BetaComputerZoomToolUseBlock object`, described above
  - `BetaToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `input: map[unknown]`
    - `name: string`

      minLength: 1

    - `caller: optional BetaDirectCaller or BetaServerToolCaller or BetaServerToolCaller20260120`
      - `BetaDirectCaller object`

        Tool invocation directly from the model.

      - `BetaServerToolCaller object`

        Tool invocation generated by a server-side tool.

      - `BetaServerToolCaller20260120 object`
    - `toolset_name: optional string or null`

      For a toolset member tool_use, the toolset family.

      minLength: 1, maxLength: 64, pattern: `^[a-zA-Z0-9_-]+$`

### Beta URL Image Source

- `BetaURLImageSource object`
  - `type: "url"`
  - `url: string`

### Beta URL PDF Source

- `BetaURLPDFSource object`
  - `type: "url"`
  - `url: string`

### Beta Usage

- `BetaUsage object`
  - `cache_creation: BetaCacheCreation or null`

    Breakdown of cached tokens by TTL

    - `ephemeral_1h_input_tokens: number`

      The number of input tokens used to create the 1 hour cache entry.

      default: 0, minimum: 0

    - `ephemeral_5m_input_tokens: number`

      The number of input tokens used to create the 5 minute cache entry.

      default: 0, minimum: 0

  - `cache_creation_input_tokens: number or null`

    The number of input tokens used to create the cache entry.

    minimum: 0

  - `cache_read_input_tokens: number or null`

    The number of input tokens read from the cache.

    minimum: 0

  - `fallback_credit: BetaFallbackCreditUsage or null`

    Outcome of the `fallback_credit_token` presented on this request.

    Present on every response to a non-batch request that carried a
    `fallback_credit_token`, in either redemption mode; absent otherwise (batch
    items accept and ignore the token and carry no outcome object).

    - `status: BetaFallbackCreditRedeemed or BetaFallbackCreditNotApplied`

      Whether the fallback-credit reprice was applied to this response's billing.

      A union discriminated on `type`. `redeemed`: the retry is billed as if
      the conversation had been on the retry model all along — including when the
      resulting shift is zero because there was nothing to move. `not_applied`:
      no reprice was applied; the arm's `reason` says why.

      - `BetaFallbackCreditRedeemed object`

        The reprice was applied: the retry is billed as if the conversation
        had been on the retry model all along.

        - `type: "redeemed"`

          default: redeemed

      - `BetaFallbackCreditNotApplied object`, described above
  - `inference_geo: string or null`

    The geographic region where inference was performed for this request.

  - `input_tokens: number`

    The number of input tokens which were used.

    minimum: 0

  - `iterations: BetaIterationsUsage or null`

    Per-iteration token usage breakdown.

    Each entry represents one sampling iteration, with its own input/output token counts and cache statistics, discriminated by `type`. For `message` entries (model sampling iterations, such as the turns of a server-side tool use loop), this allows you to:

    - Calculate the context window size from the last `message` entry
    - Understand token accumulation across server-side tool use loops

    A `compaction` entry reports the token usage of the compaction operation itself — the server-side request that summarizes the context being closed — NOT the size of the context that was compacted away, and its token counts can be much smaller than that closed context (for example, a compaction that closes a ~200k-token context can report only a few thousand tokens). Do not derive the context window size from a `compaction` entry, even when it is the last entry. A `compaction` entry's tokens are not included in the top-level `usage` fields. When an input-token trigger is in effect (the default — 150,000 tokens unless configured otherwise), each `compaction` entry closes a context that had reached at least that threshold, though the context can exceed it by the final iteration's output and tool results.

    - `BetaMessageIterationUsage object`

      Token usage for a sampling iteration.

      - `type: "message"`

        Usage for a sampling iteration

        default: message

      - `cache_creation: BetaCacheCreation or null`

        Breakdown of cached tokens by TTL

      - `cache_creation_input_tokens: number`

        The number of input tokens used to create the cache entry.

        default: 0, minimum: 0

      - `cache_read_input_tokens: number`

        The number of input tokens read from the cache.

        default: 0, minimum: 0

      - `input_tokens: number`

        The number of input tokens which were used.

        minimum: 0

      - `model: Model or null`

        The model that will complete your prompt.

        See [models](../../api-guides/models/overview.md) for additional details and options.

        - `"claude-opus-5-6"`

          Powerful intelligence for coding, knowledge work, and long-running agents

        - `"claude-sonnet-5-6"`

          Efficient model for coding and agents

        - `"claude-fable-5-2"`

          Built for the most ambitious work in coding, enterprise workflows, and the sciences

        - `"claude-mythos-5-2"`

          Built for the most demanding cybersecurity and life sciences research, available through verification programs

        - `"claude-haiku-5-5"`

          Fastest model for high-volume, real-time tasks

        - `"claude-sonnet-5-5"`

          Efficient model for coding and agents

        - `"claude-fable-5-1"`

          Frontier intelligence for ambitious tasks across coding, scientific discovery, and enterprise workflows

        - `"claude-opus-5-5"`

          Powerful intelligence for coding, knowledge work, and long-running agents

        - `"claude-mythos-5-1"`

          Our most capable model for cybersecurity and biology research, available through trusted access programs

        - `"claude-sonnet-5"`

          Efficient model for coding and agents

        - `"claude-fable-5"`

          Next generation of intelligence for the hardest knowledge work and coding problems

        - `"claude-mythos-5"`

          Most capable model for cybersecurity and biology research

        - `"claude-opus-5"`

          Powerful intelligence for long-running agents and coding

        - `"claude-opus-4-8"`

          Powerful intelligence for long-running agents and coding

        - `"claude-opus-4-7"`

          Powerful intelligence for long-running agents and coding

        - `"claude-opus-4-6"`

          Powerful intelligence for long-running agents and coding

        - `"claude-sonnet-4-6"`

          Best combination of speed and intelligence

        - `"claude-haiku-4-5"`
        - `"claude-haiku-4-5-20251001"`
        - `"claude-opus-4-5"`

          **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

          Powerful intelligence for long-running agents and coding

        - `"claude-opus-4-5-20251101"`

          **Deprecated**: Will reach end-of-life on January 22, 2027. Please migrate to claude-opus-5-5. Visit https://docs.anthropic.com/en/docs/resources/model-deprecations for more information.

          Powerful intelligence for long-running agents and coding

        - `string`
      - `output_tokens: number`

        The number of output tokens which were used.

        minimum: 0

    - `BetaCompactionIterationUsage object`, described above
    - `BetaAdvisorMessageIterationUsage object`, described above
    - `BetaFallbackMessageIterationUsage object`, described above
  - `output_tokens: number`

    The number of output tokens which were used.

    minimum: 0

  - `output_tokens_details: BetaOutputTokensDetails or null`

    Breakdown of output tokens by category.

    `output_tokens` remains the inclusive, authoritative total used for billing.
    This object provides a read-only decomposition for observability — for example,
    how many of the billed output tokens were spent on internal reasoning that may
    have been summarized before being returned to you.

    - `thinking_tokens: number`

      Number of output tokens the model generated as internal reasoning, including
      the thinking-block delimiter tokens.

      Reflects the raw reasoning the model produced, not the (possibly shorter)
      summarized thinking text returned in the response body. It may differ from the model's exact
      generation count by a small number of tokens. Always ≤ `output_tokens`;
      `output_tokens - thinking_tokens` approximates the non-reasoning output.

      default: 0, minimum: 0

  - `server_tool_use: BetaServerToolUsage or null`

    The number of server tool requests.

    - `web_fetch_requests: number`

      The number of web fetch tool requests.

      default: 0, minimum: 0

    - `web_search_requests: number`

      The number of web search tool requests.

      default: 0, minimum: 0

  - `service_tier: "standard" or "priority" or "batch" or null`

    If the request used the priority, standard, or batch tier.

    - `"standard"`
    - `"priority"`
    - `"batch"`
  - `speed: "standard" or "fast" or null`

    The inference speed mode used for this request.

    - `"standard"`
    - `"fast"`

### Beta User Location

- `BetaUserLocation object`
  - `type: "approximate"`
  - `city: optional string or null`

    The city of the user.

    minLength: 1, maxLength: 255

  - `country: optional string or null`

    The two letter [ISO country code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) of the user.

    minLength: 2, maxLength: 2

  - `region: optional string or null`

    The region of the user.

    minLength: 1, maxLength: 255

  - `timezone: optional string or null`

    The [IANA timezone](https://nodatime.org/TimeZones) of the user.

    minLength: 1, maxLength: 255

### Beta User Message Param

- `BetaUserMessageParam object`, described above

### Beta Wait Tool 20261101

- `BetaWaitTool20261101 object`

  The tool that the model calls when it has nothing to do until a running
  tool call has a result.

  Declare it from the first request of a conversation, so that `tools` does not
  change midway. A request must declare it once `messages` holds a `tool_result`
  whose `status` is `running`, or a later result for the same call.

  The API does not wait. After a `wait` call, send your next request when a
  result is ready, or when any `timeout_seconds` in the `wait` call's input or
  your `max_wait_seconds` has passed. In that request, answer the `wait` call
  with a `tool_result` of its own, and send each ready result as a `tool_result`
  with the `tool_use_id` of the call that it belongs to.

  - `type: "wait_20261101"`
  - `name: "wait"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `max_wait_seconds: optional number`

    The longest that one wait may last, in seconds. The model is told this limit. The API does not enforce it, so your code must end the wait.

    minimum: 1, maximum: 86400

### Beta Web Fetch Block

- `BetaWebFetchBlock object`, described above

### Beta Web Fetch Block Param

- `BetaWebFetchBlockParam object`
  - `type: "web_fetch_result"`
  - `content: BetaRequestDocumentBlock`
    - `type: "document"`
    - `source: BetaBase64PDFSource or BetaPlainTextSource or BetaContentBlockSource or 2 more`
      - `BetaBase64PDFSource object`
        - `type: "base64"`
        - `data: string`

          format: byte

        - `media_type: "application/pdf"`
      - `BetaPlainTextSource object`
        - `type: "text"`
        - `data: string`
        - `media_type: "text/plain"`
      - `BetaContentBlockSource object`, described above
      - `BetaURLPDFSource object`
        - `type: "url"`
        - `url: string`
      - `BetaFileDocumentSource object`
        - `type: "file"`
        - `file_id: string`
    - `cache_control: optional BetaCacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `citations: optional BetaCitationsConfigParam or null`
      - `enabled: optional boolean`
    - `context: optional string or null`

      minLength: 1

    - `title: optional string or null`

      minLength: 1, maxLength: 500

  - `url: string`

    Fetched content URL

  - `retrieved_at: optional string or null`

    ISO 8601 timestamp when the content was retrieved

### Beta Web Fetch Tool 20250910

- `BetaWebFetchTool20250910 object`
  - `type: "web_fetch_20250910"`
  - `name: "web_fetch"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `allowed_domains: optional array of string or null`

    List of domains to allow fetching from

  - `blocked_domains: optional array of string or null`

    List of domains to block fetching from

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `citations: optional BetaCitationsConfigParam or null`

    Citations configuration for fetched documents. Citations are disabled by default.

    - `enabled: optional boolean`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `max_content_tokens: optional number or null`

    Maximum number of tokens used by including web page text content in the context. The limit is approximate and does not apply to binary content such as PDFs.

    minimum: 1

  - `max_uses: optional number or null`

    Maximum number of times the tool can be used in the API request.

    minimum: 1

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

  - `url_sources: optional BetaWebFetchURLSources or null`

    Which sources contribute to the set of URLs the tool may fetch. Omitted means every source.

    - `client_tool_results: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone or BetaWebFetchURLSourceOnly or BetaWebFetchURLSourceExcept`

      Which client tools' results contribute fetchable URLs: "all", "none", or an only or except list of client tool names from tools[].

      - `BetaWebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

        - `type: "all"`
      - `BetaWebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

        - `type: "none"`
      - `BetaWebFetchURLSourceOnly object`, described above
      - `BetaWebFetchURLSourceExcept object`, described above
    - `server_tool_results: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone or BetaWebFetchURLSourceOnly or BetaWebFetchURLSourceExcept`

      Which server tools' results contribute fetchable URLs: "all", "none", or an only or except list of server tool names from tools[]; only web_search and web_fetch results ever contribute.

      - `BetaWebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

      - `BetaWebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

      - `BetaWebFetchURLSourceOnly object`

        The tool filter variant under which only the named tools' results
        contribute.

      - `BetaWebFetchURLSourceExcept object`

        The tool filter variant under which every result but the named
        tools' contributes.

    - `user_input: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone`

      Whether URLs in user messages are fetchable: "all" or "none".

      - `BetaWebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

      - `BetaWebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

### Beta Web Fetch Tool 20260209

- `BetaWebFetchTool20260209 object`
  - `type: "web_fetch_20260209"`
  - `name: "web_fetch"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `allowed_domains: optional array of string or null`

    List of domains to allow fetching from

  - `blocked_domains: optional array of string or null`

    List of domains to block fetching from

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `citations: optional BetaCitationsConfigParam or null`

    Citations configuration for fetched documents. Citations are disabled by default.

    - `enabled: optional boolean`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `max_content_tokens: optional number or null`

    Maximum number of tokens used by including web page text content in the context. The limit is approximate and does not apply to binary content such as PDFs.

    minimum: 1

  - `max_uses: optional number or null`

    Maximum number of times the tool can be used in the API request.

    minimum: 1

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

  - `url_sources: optional BetaWebFetchURLSources or null`

    Which sources contribute to the set of URLs the tool may fetch. Omitted means every source.

    - `client_tool_results: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone or BetaWebFetchURLSourceOnly or BetaWebFetchURLSourceExcept`

      Which client tools' results contribute fetchable URLs: "all", "none", or an only or except list of client tool names from tools[].

      - `BetaWebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

        - `type: "all"`
      - `BetaWebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

        - `type: "none"`
      - `BetaWebFetchURLSourceOnly object`, described above
      - `BetaWebFetchURLSourceExcept object`, described above
    - `server_tool_results: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone or BetaWebFetchURLSourceOnly or BetaWebFetchURLSourceExcept`

      Which server tools' results contribute fetchable URLs: "all", "none", or an only or except list of server tool names from tools[]; only web_search and web_fetch results ever contribute.

      - `BetaWebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

      - `BetaWebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

      - `BetaWebFetchURLSourceOnly object`

        The tool filter variant under which only the named tools' results
        contribute.

      - `BetaWebFetchURLSourceExcept object`

        The tool filter variant under which every result but the named
        tools' contributes.

    - `user_input: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone`

      Whether URLs in user messages are fetchable: "all" or "none".

      - `BetaWebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

      - `BetaWebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

### Beta Web Fetch Tool 20260309

- `BetaWebFetchTool20260309 object`

  Web fetch tool with use_cache parameter for bypassing cached content.

  - `type: "web_fetch_20260309"`
  - `name: "web_fetch"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `allowed_domains: optional array of string or null`

    List of domains to allow fetching from

  - `blocked_domains: optional array of string or null`

    List of domains to block fetching from

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `citations: optional BetaCitationsConfigParam or null`

    Citations configuration for fetched documents. Citations are disabled by default.

    - `enabled: optional boolean`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `max_content_tokens: optional number or null`

    Maximum number of tokens used by including web page text content in the context. The limit is approximate and does not apply to binary content such as PDFs.

    minimum: 1

  - `max_uses: optional number or null`

    Maximum number of times the tool can be used in the API request.

    minimum: 1

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

  - `url_sources: optional BetaWebFetchURLSources or null`

    Which sources contribute to the set of URLs the tool may fetch. Omitted means every source.

    - `client_tool_results: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone or BetaWebFetchURLSourceOnly or BetaWebFetchURLSourceExcept`

      Which client tools' results contribute fetchable URLs: "all", "none", or an only or except list of client tool names from tools[].

      - `BetaWebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

        - `type: "all"`
      - `BetaWebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

        - `type: "none"`
      - `BetaWebFetchURLSourceOnly object`, described above
      - `BetaWebFetchURLSourceExcept object`, described above
    - `server_tool_results: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone or BetaWebFetchURLSourceOnly or BetaWebFetchURLSourceExcept`

      Which server tools' results contribute fetchable URLs: "all", "none", or an only or except list of server tool names from tools[]; only web_search and web_fetch results ever contribute.

      - `BetaWebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

      - `BetaWebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

      - `BetaWebFetchURLSourceOnly object`

        The tool filter variant under which only the named tools' results
        contribute.

      - `BetaWebFetchURLSourceExcept object`

        The tool filter variant under which every result but the named
        tools' contributes.

    - `user_input: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone`

      Whether URLs in user messages are fetchable: "all" or "none".

      - `BetaWebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

      - `BetaWebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

  - `use_cache: optional boolean`

    Whether to use cached content. Set to false to bypass the cache and fetch fresh content. Only set to false when the user explicitly requests fresh content or when fetching rapidly-changing sources.

### Beta Web Fetch Tool 20260318

- `BetaWebFetchTool20260318 object`
  - `type: "web_fetch_20260318"`
  - `name: "web_fetch"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `allowed_domains: optional array of string or null`

    List of domains to allow fetching from

  - `blocked_domains: optional array of string or null`

    List of domains to block fetching from

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `citations: optional BetaCitationsConfigParam or null`

    Citations configuration for fetched documents. Citations are disabled by default.

    - `enabled: optional boolean`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `max_content_tokens: optional number or null`

    Maximum number of tokens used by including web page text content in the context. The limit is approximate and does not apply to binary content such as PDFs.

    minimum: 1

  - `max_uses: optional number or null`

    Maximum number of times the tool can be used in the API request.

    minimum: 1

  - `response_inclusion: optional "full" or "excluded"`

    How this tool's result blocks appear in the API response when the result was consumed by a completed code_execution call in the same turn. 'full' returns the complete content (default). 'excluded' drops the nested server_tool_use and result block pair entirely. Results from direct calls, or from code_execution calls that paused before completing, are always returned in full so they can be sent back on the next turn.

    - `"full"`
    - `"excluded"`
  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

  - `url_sources: optional BetaWebFetchURLSources or null`

    Which sources contribute to the set of URLs the tool may fetch. Omitted means every source.

    - `client_tool_results: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone or BetaWebFetchURLSourceOnly or BetaWebFetchURLSourceExcept`

      Which client tools' results contribute fetchable URLs: "all", "none", or an only or except list of client tool names from tools[].

      - `BetaWebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

        - `type: "all"`
      - `BetaWebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

        - `type: "none"`
      - `BetaWebFetchURLSourceOnly object`, described above
      - `BetaWebFetchURLSourceExcept object`, described above
    - `server_tool_results: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone or BetaWebFetchURLSourceOnly or BetaWebFetchURLSourceExcept`

      Which server tools' results contribute fetchable URLs: "all", "none", or an only or except list of server tool names from tools[]; only web_search and web_fetch results ever contribute.

      - `BetaWebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

      - `BetaWebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

      - `BetaWebFetchURLSourceOnly object`

        The tool filter variant under which only the named tools' results
        contribute.

      - `BetaWebFetchURLSourceExcept object`

        The tool filter variant under which every result but the named
        tools' contributes.

    - `user_input: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone`

      Whether URLs in user messages are fetchable: "all" or "none".

      - `BetaWebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

      - `BetaWebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

  - `use_cache: optional boolean`

    Whether to use cached content. Set to false to bypass the cache and fetch fresh content. Only set to false when the user explicitly requests fresh content or when fetching rapidly-changing sources.

### Beta Web Fetch Tool Result Block

- `BetaWebFetchToolResultBlock object`
  - `type: "web_fetch_tool_result"`

    default: web_fetch_tool_result

  - `content: BetaWebFetchToolResultErrorBlock or BetaWebFetchBlock`
    - `BetaWebFetchToolResultErrorBlock object`, described above
    - `BetaWebFetchBlock object`, described above
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `caller: optional BetaDirectCaller or BetaServerToolCaller or BetaServerToolCaller20260120`
    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Web Fetch Tool Result Block Param

- `BetaWebFetchToolResultBlockParam object`
  - `type: "web_fetch_tool_result"`
  - `content: BetaWebFetchToolResultErrorBlockParam or BetaWebFetchBlockParam`
    - `BetaWebFetchToolResultErrorBlockParam object`, described above
    - `BetaWebFetchBlockParam object`, described above
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

  - `caller: optional BetaDirectCaller or BetaServerToolCaller or BetaServerToolCaller20260120`
    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Web Fetch Tool Result Error Block

- `BetaWebFetchToolResultErrorBlock object`, described above

### Beta Web Fetch Tool Result Error Block Param

- `BetaWebFetchToolResultErrorBlockParam object`, described above

### Beta Web Fetch Tool Result Error Code

- `BetaWebFetchToolResultErrorCode = "invalid_tool_input" or "url_too_long" or "url_not_allowed" or 7 more`
  - `"invalid_tool_input"`
  - `"url_too_long"`
  - `"url_not_allowed"`
  - `"url_not_in_prior_context"`
  - `"url_not_accessible"`
  - `"unsupported_content_type"`
  - `"too_many_requests"`
  - `"max_uses_exceeded"`
  - `"unavailable"`
  - `"content_too_large"`

### Beta Web Fetch URL Source All

- `BetaWebFetchURLSourceAll object`

  The `url_sources` variant under which a source contributes in
  full: every result of the tool filter's source, or all user input.

  - `type: "all"`

### Beta Web Fetch URL Source Except

- `BetaWebFetchURLSourceExcept object`, described above

### Beta Web Fetch URL Source None

- `BetaWebFetchURLSourceNone object`

  The `url_sources` variant under which a source contributes nothing:
  no result of the tool filter's source, or no user input.

  - `type: "none"`

### Beta Web Fetch URL Source Only

- `BetaWebFetchURLSourceOnly object`, described above

### Beta Web Fetch URL Source Tool Reference

- `BetaWebFetchURLSourceToolReference object`

  One entry of a tool filter's `tools`: it must name a tool declared
  in this request's `tools[]`.

  - `type: "tool_reference"`
  - `name: string`

### Beta Web Fetch URL Sources

- `BetaWebFetchURLSources object`

  Which sources contribute to the set of URLs web fetch may fetch.

  Each key is a tagged variant: `user_input` is `all` or `none`; the
  two tool filters are `all`, `none`, `only` (only the named tools'
  results) or `except` (every result but the named tools'). A named tool
  must be declared in this request's `tools[]`.

  - `client_tool_results: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone or BetaWebFetchURLSourceOnly or BetaWebFetchURLSourceExcept`

    Which client tools' results contribute fetchable URLs: "all", "none", or an only or except list of client tool names from tools[].

    - `BetaWebFetchURLSourceAll object`

      The `url_sources` variant under which a source contributes in
      full: every result of the tool filter's source, or all user input.

      - `type: "all"`
    - `BetaWebFetchURLSourceNone object`

      The `url_sources` variant under which a source contributes nothing:
      no result of the tool filter's source, or no user input.

      - `type: "none"`
    - `BetaWebFetchURLSourceOnly object`, described above
    - `BetaWebFetchURLSourceExcept object`, described above
  - `server_tool_results: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone or BetaWebFetchURLSourceOnly or BetaWebFetchURLSourceExcept`

    Which server tools' results contribute fetchable URLs: "all", "none", or an only or except list of server tool names from tools[]; only web_search and web_fetch results ever contribute.

    - `BetaWebFetchURLSourceAll object`

      The `url_sources` variant under which a source contributes in
      full: every result of the tool filter's source, or all user input.

    - `BetaWebFetchURLSourceNone object`

      The `url_sources` variant under which a source contributes nothing:
      no result of the tool filter's source, or no user input.

    - `BetaWebFetchURLSourceOnly object`

      The tool filter variant under which only the named tools' results
      contribute.

    - `BetaWebFetchURLSourceExcept object`

      The tool filter variant under which every result but the named
      tools' contributes.

  - `user_input: optional BetaWebFetchURLSourceAll or BetaWebFetchURLSourceNone`

    Whether URLs in user messages are fetchable: "all" or "none".

    - `BetaWebFetchURLSourceAll object`

      The `url_sources` variant under which a source contributes in
      full: every result of the tool filter's source, or all user input.

    - `BetaWebFetchURLSourceNone object`

      The `url_sources` variant under which a source contributes nothing:
      no result of the tool filter's source, or no user input.

### Beta Web Search Result Block

- `BetaWebSearchResultBlock object`
  - `type: "web_search_result"`

    default: web_search_result

  - `encrypted_content: string`
  - `page_age: string or null`
  - `title: string`
  - `url: string`

### Beta Web Search Result Block Param

- `BetaWebSearchResultBlockParam object`
  - `type: "web_search_result"`
  - `encrypted_content: string`
  - `title: string`
  - `url: string`
  - `page_age: optional string or null`

### Beta Web Search Tool 20250305

- `BetaWebSearchTool20250305 object`
  - `type: "web_search_20250305"`
  - `name: "web_search"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `allowed_domains: optional array of string or null`

    If provided, only these domains will be included in results. Cannot be used alongside `blocked_domains`.

  - `blocked_domains: optional array of string or null`

    If provided, these domains will never appear in results. Cannot be used alongside `allowed_domains`.

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `max_uses: optional number or null`

    Maximum number of times the tool can be used in the API request.

    minimum: 1

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

  - `user_location: optional BetaUserLocation or null`

    Parameters for the user's location. Used to provide more relevant search results.

    - `type: "approximate"`
    - `city: optional string or null`

      The city of the user.

      minLength: 1, maxLength: 255

    - `country: optional string or null`

      The two letter [ISO country code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) of the user.

      minLength: 2, maxLength: 2

    - `region: optional string or null`

      The region of the user.

      minLength: 1, maxLength: 255

    - `timezone: optional string or null`

      The [IANA timezone](https://nodatime.org/TimeZones) of the user.

      minLength: 1, maxLength: 255

### Beta Web Search Tool 20260209

- `BetaWebSearchTool20260209 object`
  - `type: "web_search_20260209"`
  - `name: "web_search"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `allowed_domains: optional array of string or null`

    If provided, only these domains will be included in results. Cannot be used alongside `blocked_domains`.

  - `blocked_domains: optional array of string or null`

    If provided, these domains will never appear in results. Cannot be used alongside `allowed_domains`.

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `max_uses: optional number or null`

    Maximum number of times the tool can be used in the API request.

    minimum: 1

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

  - `user_location: optional BetaUserLocation or null`

    Parameters for the user's location. Used to provide more relevant search results.

    - `type: "approximate"`
    - `city: optional string or null`

      The city of the user.

      minLength: 1, maxLength: 255

    - `country: optional string or null`

      The two letter [ISO country code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) of the user.

      minLength: 2, maxLength: 2

    - `region: optional string or null`

      The region of the user.

      minLength: 1, maxLength: 255

    - `timezone: optional string or null`

      The [IANA timezone](https://nodatime.org/TimeZones) of the user.

      minLength: 1, maxLength: 255

### Beta Web Search Tool 20260318

- `BetaWebSearchTool20260318 object`
  - `type: "web_search_20260318"`
  - `name: "web_search"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `allowed_domains: optional array of string or null`

    If provided, only these domains will be included in results. Cannot be used alongside `blocked_domains`.

  - `blocked_domains: optional array of string or null`

    If provided, these domains will never appear in results. Cannot be used alongside `allowed_domains`.

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `max_uses: optional number or null`

    Maximum number of times the tool can be used in the API request.

    minimum: 1

  - `response_inclusion: optional "full" or "excluded"`

    How this tool's result blocks appear in the API response when the result was consumed by a completed code_execution call in the same turn. 'full' returns the complete content (default). 'excluded' drops the nested server_tool_use and result block pair entirely. Results from direct calls, or from code_execution calls that paused before completing, are always returned in full so they can be sent back on the next turn.

    - `"full"`
    - `"excluded"`
  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

  - `user_location: optional BetaUserLocation or null`

    Parameters for the user's location. Used to provide more relevant search results.

    - `type: "approximate"`
    - `city: optional string or null`

      The city of the user.

      minLength: 1, maxLength: 255

    - `country: optional string or null`

      The two letter [ISO country code](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) of the user.

      minLength: 2, maxLength: 2

    - `region: optional string or null`

      The region of the user.

      minLength: 1, maxLength: 255

    - `timezone: optional string or null`

      The [IANA timezone](https://nodatime.org/TimeZones) of the user.

      minLength: 1, maxLength: 255

### Beta Web Search Tool Request Error Object

- `BetaWebSearchToolRequestErrorObject object`, described above

### Beta Web Search Tool Result Block

- `BetaWebSearchToolResultBlock object`
  - `type: "web_search_tool_result"`

    default: web_search_tool_result

  - `content: BetaWebSearchToolResultBlockContent`
    - `BetaWebSearchToolResultErrorObject object`, described above
    - `array of BetaWebSearchResultBlock`
      - `type: "web_search_result"`

        default: web_search_result

      - `encrypted_content: string`
      - `page_age: string or null`
      - `title: string`
      - `url: string`
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `caller: optional BetaDirectCaller or BetaServerToolCaller or BetaServerToolCaller20260120`
    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Web Search Tool Result Block Content

- `BetaWebSearchToolResultBlockContent = BetaWebSearchToolResultErrorObject or array of BetaWebSearchResultBlock`
  - `BetaWebSearchToolResultErrorObject object`, described above
  - `array of BetaWebSearchResultBlock`
    - `type: "web_search_result"`

      default: web_search_result

    - `encrypted_content: string`
    - `page_age: string or null`
    - `title: string`
    - `url: string`

### Beta Web Search Tool Result Block Param

- `BetaWebSearchToolResultBlockParam object`
  - `type: "web_search_tool_result"`
  - `content: BetaWebSearchToolResultBlockParamContent`
    - `ResultBlock = array of BetaWebSearchResultBlockParam`, described above
    - `BetaWebSearchToolRequestErrorObject object`, described above
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `cache_control: optional BetaCacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `caller: optional BetaDirectCaller or BetaServerToolCaller or BetaServerToolCaller20260120`
    - `BetaDirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `BetaServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `BetaServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Beta Web Search Tool Result Block Param Content

- `BetaWebSearchToolResultBlockParamContent = array of BetaWebSearchResultBlockParam or BetaWebSearchToolRequestErrorObject`
  - `ResultBlock = array of BetaWebSearchResultBlockParam`, described above
  - `BetaWebSearchToolRequestErrorObject object`, described above

### Beta Web Search Tool Result Error Code

- `BetaWebSearchToolResultErrorCode = "invalid_tool_input" or "unavailable" or "max_uses_exceeded" or 3 more`
  - `"invalid_tool_input"`
  - `"unavailable"`
  - `"max_uses_exceeded"`
  - `"too_many_requests"`
  - `"query_too_long"`
  - `"request_too_large"`

### Beta Web Search Tool Result Error Object

- `BetaWebSearchToolResultErrorObject object`, described above

## Errors

### resumption_request_changed

HTTP status 400

- `error_code: "resumption_request_changed"`

  The request differs from the paused request in a field that it must keep, or the blocks you appended are not the complete blocks returned before the pause. The message names the first field that differs. Send the same value, or the complete blocks.

  - `details: BetaResumptionRequestChangedErrorDetails`
    - `error_code: "resumption_request_changed"`

### resumption_token_invalid

HTTP status 400

- `error_code: "resumption_token_invalid"`

  `resumption.token` is malformed or was not issued by Anthropic. Send the token from the paused response, unchanged.

  - `details: BetaResumptionTokenInvalidErrorDetails`
    - `error_code: "resumption_token_invalid"`

### resumption_token_required

HTTP status 400

- `error_code: "resumption_token_required"`

  With `resumption` enabled, only a token can continue this response. Send the token from the paused response. If it has no token, start a new turn or disable `resumption`.

  - `details: BetaResumptionTokenRequiredErrorDetails`
    - `error_code: "resumption_token_required"`

### resumption_token_unusable

HTTP status 400

- `error_code: "resumption_token_unusable"`

  The request could not continue from `resumption.token`. To start a new turn, remove the token and the blocks you appended, or on a Thread, create a new Thread.

  - `details: BetaResumptionTokenUnusableErrorDetails`
    - `error_code: "resumption_token_unusable"`

### resumption_token_check_unavailable

HTTP status 529

- `error_code: "resumption_token_check_unavailable"`

  The server cannot check `resumption.token`, for a temporary reason. The token stays usable. Send the same request again.

  - `details: BetaResumptionTokenCheckUnavailableErrorDetails`
    - `error_code: "resumption_token_check_unavailable"`

## Messages › Batches

### Create a Message Batch

**POST** `/v1/messages/batches`

Send a batch of Message creation requests.

The Message Batches API can be used to process multiple Messages API requests at once. Once a Message Batch is created, it begins processing immediately. Batches can take up to 24 hours to complete.

Learn more about the Message Batches API in our [user guide](../../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](messages/batches/create.md)

### Retrieve a Message Batch

**GET** `/v1/messages/batches/{message_batch_id}`

This endpoint is idempotent and can be used to poll for Message Batch completion. To access the results of a Message Batch, make a request to the `results_url` field in the response.

Learn more about the Message Batches API in our [user guide](../../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](messages/batches/retrieve.md)

### List Message Batches

**GET** `/v1/messages/batches`

List all Message Batches within a Workspace. Most recently created batches are returned first.

Learn more about the Message Batches API in our [user guide](../../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](messages/batches/list.md)

### Cancel a Message Batch

**POST** `/v1/messages/batches/{message_batch_id}/cancel`

Batches may be canceled any time before processing ends. Once cancellation is initiated, the batch enters a `canceling` state, at which time the system may complete any in-progress, non-interruptible requests before finalizing cancellation.

The number of canceled requests is specified in `request_counts`. To determine which requests were canceled, check the individual results within the batch. Note that cancellation may not result in any canceled requests if they were non-interruptible.

Learn more about the Message Batches API in our [user guide](../../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](messages/batches/cancel.md)

### Delete a Message Batch

**DELETE** `/v1/messages/batches/{message_batch_id}`

Delete a Message Batch.

Message Batches can only be deleted once they've finished processing. If you'd like to delete an in-progress batch, you must first cancel it.

Learn more about the Message Batches API in our [user guide](../../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](messages/batches/delete.md)

### Retrieve Message Batch results

**GET** `/v1/messages/batches/{message_batch_id}/results`

Streams the results of a Message Batch as a `.jsonl` file.

Each line in the file is a JSON object containing the result of a single request in the Message Batch. Results are not guaranteed to be in the same order as requests. Use the `custom_id` field to match results to requests.

Learn more about the Message Batches API in our [user guide](../../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](messages/batches/results.md)
