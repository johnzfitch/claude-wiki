---
title: "Messages"
source_url: https://platform.claude.com/docs/en/api/messages
description: "Batches, Count tokens in a Message, Create a Message"
updated: 2026-12-16
---

# Messages

## Create a Message

**POST** `/v1/messages`

Send a structured list of input messages with text and/or image content, and the model will generate the next message in the conversation.

The Messages API can be used for either single queries or stateless multi-turn conversations.

Learn more about the Messages API in our [user guide](../api-guides/get-started.md)

[Parameters, response and examples](messages/create.md)

## Count tokens in a Message

**POST** `/v1/messages/count_tokens`

Count the number of tokens in a Message.

The Token Count API can be used to count the number of tokens in a Message, including tools, images, and documents, without creating it.

Learn more about token counting in our [user guide](../api-guides/build-with-claude/token-counting.md)

[Parameters, response and examples](messages/count-tokens.md)

## Domain types

### Assistant Message Param

- `AssistantMessageParam object`
  - `content: MessageContentParam`
    - `string`
    - `array of ContentBlockParam`
      - `TextBlockParam object`
        - `type: "text"`
        - `text: string`

          minLength: 1

        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

          - `type: "ephemeral"`
          - `ttl: optional "5m" or "1h"`

            The time-to-live for the cache control breakpoint.

            This may be one the following values:

            - `5m`: 5 minutes
            - `1h`: 1 hour

            Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

            - `"5m"`
            - `"1h"`
        - `citations: optional array of TextCitationParam or null`
          - `CitationCharLocationParam object`
            - `type: "char_location"`
            - `cited_text: string`
            - `document_index: number`

              minimum: 0

            - `document_title: string or null`

              minLength: 1, maxLength: 500

            - `end_char_index: number`
            - `start_char_index: number`

              minimum: 0

          - `CitationPageLocationParam object`
            - `type: "page_location"`
            - `cited_text: string`
            - `document_index: number`

              minimum: 0

            - `document_title: string or null`

              minLength: 1, maxLength: 500

            - `end_page_number: number`
            - `start_page_number: number`

              minimum: 1

          - `CitationContentBlockLocationParam object`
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

          - `CitationWebSearchResultLocationParam object`
            - `type: "web_search_result_location"`
            - `cited_text: string`
            - `encrypted_index: string`
            - `title: string or null`

              minLength: 1, maxLength: 512

            - `url: string`

              minLength: 1

          - `CitationSearchResultLocationParam object`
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
      - `ImageBlockParam object`
        - `type: "image"`
        - `source: Base64ImageSource or URLImageSource or FileImageSource`
          - `Base64ImageSource object`
            - `type: "base64"`
            - `data: string`

              format: byte

            - `media_type: "image/jpeg" or "image/png" or "image/gif" or "image/webp"`
              - `"image/jpeg"`
              - `"image/png"`
              - `"image/gif"`
              - `"image/webp"`
          - `URLImageSource object`
            - `type: "url"`
            - `url: string`
          - `FileImageSource object`
            - `type: "file"`
            - `file_id: string`
        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `transformations: optional ImageTransformationsParam or null`

          Configures the transformations the server applies to this image before the model observes it. Each key names a condition the server transforms images for; its value selects the transformation applied. Omitted keys keep their default behavior, and an empty object is equivalent to omitting the field.

          - `oversized_image: optional "downsize" or "error"`

            What the server does when this image exceeds the model's maximum image size. `"downsize"` (the default) scales the image down to fit, which changes the dimensions the model observes without telling you. `"error"` instead rejects the request with a 400 error naming the image's dimensions and the largest dimensions that fit, so you can scale the image deliberately — your image is never silently scaled down.

            - `"downsize"`
            - `"error"`
      - `DocumentBlockParam object`
        - `type: "document"`
        - `source: Base64PDFSource or PlainTextSource or ContentBlockSource or 2 more`
          - `Base64PDFSource object`
            - `type: "base64"`
            - `data: string`

              format: byte

            - `media_type: "application/pdf"`
          - `PlainTextSource object`
            - `type: "text"`
            - `data: string`
            - `media_type: "text/plain"`
          - `ContentBlockSource object`
            - `type: "content"`
            - `content: string or array of ContentBlockSourceContent`
              - `string`
              - `ContentBlockSourceContent = array of ContentBlockSourceContent`
                - `TextBlockParam object`
                - `ImageBlockParam object`
          - `URLPDFSource object`
            - `type: "url"`
            - `url: string`
          - `FileDocumentSource object`
            - `type: "file"`
            - `file_id: string`
        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `citations: optional CitationsConfigParam or null`
          - `enabled: optional boolean`
        - `context: optional string or null`

          minLength: 1

        - `title: optional string or null`

          minLength: 1, maxLength: 500

      - `SearchResultBlockParam object`
        - `type: "search_result"`
        - `content: array of TextBlockParam`
          - `type: "text"`
          - `text: string`

            minLength: 1

          - `cache_control: optional CacheControlEphemeral or null`

            Create a cache control breakpoint at this content block.

          - `citations: optional array of TextCitationParam or null`
        - `source: string`
        - `title: string`
        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `citations: optional CitationsConfigParam`
      - `ThinkingBlockParam object`
        - `type: "thinking"`
        - `signature: string`

          The `signature` value of this thinking block, exactly as returned by the API in a previous response. Used to verify that the block was generated by Claude.

          Thinking blocks must be passed back unmodified and in their original order; a modified block results in a 400 `invalid_request_error`.

        - `thinking: string`

          The `thinking` text of this block as returned by the API.

      - `RedactedThinkingBlockParam object`
        - `type: "redacted_thinking"`
        - `data: string`

          The `data` value of this redacted thinking block, exactly as returned by the API in a previous response. Opaque and encrypted; pass it back unchanged.

      - `ToolUseBlockParam object`
        - `type: "tool_use"`
        - `id: string`

          pattern: `^[a-zA-Z0-9_-]+$`

        - `input: map[unknown]`
        - `name: string`

          minLength: 1, maxLength: 200

        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `caller: optional DirectCaller or ServerToolCaller or ServerToolCaller20260120`
          - `DirectCaller object`

            Tool invocation directly from the model.

            - `type: "direct"`
          - `ServerToolCaller object`

            Tool invocation generated by a server-side tool.

            - `type: "code_execution_20250825"`
            - `tool_id: string`

              pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

          - `ServerToolCaller20260120 object`
            - `type: "code_execution_20260120"`
            - `tool_id: string`

              pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

        - `toolset_name: optional string or null`

          For a toolset member tool_use, the toolset family this member belongs to.

          minLength: 1, maxLength: 64, pattern: `^[a-zA-Z0-9_-]+$`

      - `ToolResultBlockParam object`
        - `type: "tool_result"`
        - `tool_use_id: string`

          pattern: `^[a-zA-Z0-9_-]+$`

        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `content: optional string or array of TextBlockParam or ImageBlockParam or SearchResultBlockParam or 3 more`
          - `string`
          - `array of TextBlockParam or ImageBlockParam or SearchResultBlockParam or 3 more`
            - `TextBlockParam object`
            - `ImageBlockParam object`
            - `SearchResultBlockParam object`
            - `DocumentBlockParam object`
            - `ToolReferenceBlockParam object`

              Tool reference block that can be included in tool_result content.

              - `type: "tool_reference"`
              - `tool_name: string`

                minLength: 1, maxLength: 256, pattern: `^[a-zA-Z0-9_-]{1,256}$`

              - `cache_control: optional CacheControlEphemeral or null`

                Create a cache control breakpoint at this content block.

            - `BrowserStateBlockParam object`

              The caller's browser state after a browser toolset member call —
              the full inventory of open tabs, which tab is active, and any side
              effects (tabs opened, download state changes) the call produced.

              At most one per `tool_result`, only on a non-error result answering a
              browser toolset member `tool_use`. The server renders the
              model-visible text from it; the model never sees the raw fields.

              - `type: "browser_state"`
              - `tabs: array of BrowserStateTabEntry`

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

              - `cache_control: optional CacheControlEphemeral or null`

                Create a cache control breakpoint at this content block.

              - `state_changes: optional array of BrowserStateChange or null`

                Tabs opened and download state changes during this call. "Nothing to report" is expressed by omitting the field, never by an empty list.

                minItems: 1, maxItems: 200

                - `BrowserStateChangeTabOpened object`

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

                - `BrowserStateChangeDownloadStarted object`

                  A file download that started during this call.

                  - `type: "download_started"`
                  - `download_id: string`

                    The caller-assigned identifier for this download, stable across the state changes reporting it.

                    minLength: 1, maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

                  - `url: string`

                    The final post-redirect URL the download was served from.

                    maxLength: 4096, pattern: `^[^\x00-\x1f\x7f-\x9f\u2028\u2029]*$`

                - `BrowserStateChangeDownloadCompleted object`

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

                - `BrowserStateChangeDownloadFailed object`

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

      - `ServerToolUseBlockParam object`
        - `type: "server_tool_use"`
        - `id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

        - `input: map[unknown]`
        - `name: "web_search" or "web_fetch" or "code_execution" or 4 more`
          - `"web_search"`
          - `"web_fetch"`
          - `"code_execution"`
          - `"bash_code_execution"`
          - `"text_editor_code_execution"`
          - `"tool_search_tool_regex"`
          - `"tool_search_tool_bm25"`
        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `caller: optional DirectCaller or ServerToolCaller or ServerToolCaller20260120`
          - `DirectCaller object`

            Tool invocation directly from the model.

          - `ServerToolCaller object`

            Tool invocation generated by a server-side tool.

          - `ServerToolCaller20260120 object`
      - `WebSearchToolResultBlockParam object`
        - `type: "web_search_tool_result"`
        - `content: WebSearchToolResultBlockParamContent`
          - `WebSearchToolResultBlockItem = array of WebSearchResultBlockParam`
            - `type: "web_search_result"`
            - `encrypted_content: string`
            - `title: string`
            - `url: string`
            - `page_age: optional string or null`
          - `WebSearchToolRequestErrorObject object`
            - `type: "web_search_tool_result_error"`
            - `error_code: WebSearchToolResultErrorCode`
              - `"invalid_tool_input"`
              - `"unavailable"`
              - `"max_uses_exceeded"`
              - `"too_many_requests"`
              - `"query_too_long"`
              - `"request_too_large"`
        - `tool_use_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `caller: optional DirectCaller or ServerToolCaller or ServerToolCaller20260120`
          - `DirectCaller object`

            Tool invocation directly from the model.

          - `ServerToolCaller object`

            Tool invocation generated by a server-side tool.

          - `ServerToolCaller20260120 object`
      - `WebFetchToolResultBlockParam object`
        - `type: "web_fetch_tool_result"`
        - `content: WebFetchToolResultErrorBlockParam or WebFetchBlockParam`
          - `WebFetchToolResultErrorBlockParam object`
            - `type: "web_fetch_tool_result_error"`
            - `error_code: WebFetchToolResultErrorCode`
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
          - `WebFetchBlockParam object`
            - `type: "web_fetch_result"`
            - `content: DocumentBlockParam`
            - `url: string`

              Fetched content URL

            - `retrieved_at: optional string or null`

              ISO 8601 timestamp when the content was retrieved

        - `tool_use_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `caller: optional DirectCaller or ServerToolCaller or ServerToolCaller20260120`
          - `DirectCaller object`

            Tool invocation directly from the model.

          - `ServerToolCaller object`

            Tool invocation generated by a server-side tool.

          - `ServerToolCaller20260120 object`
      - `CodeExecutionToolResultBlockParam object`
        - `type: "code_execution_tool_result"`
        - `content: CodeExecutionToolResultBlockParamContent`
          - `CodeExecutionToolResultErrorParam object`
            - `type: "code_execution_tool_result_error"`
            - `error_code: CodeExecutionToolResultErrorCode`
              - `"invalid_tool_input"`
              - `"unavailable"`
              - `"too_many_requests"`
              - `"execution_time_exceeded"`
          - `CodeExecutionResultBlockParam object`
            - `type: "code_execution_result"`
            - `content: array of CodeExecutionOutputBlockParam`
              - `type: "code_execution_output"`
              - `file_id: string`
            - `return_code: number`
            - `stderr: string`
            - `stdout: string`
          - `EncryptedCodeExecutionResultBlockParam object`

            The output and exit code of Python code that Claude ran with the code execution tool, with standard output in encrypted form, sent back in a later request.

            - `type: "encrypted_code_execution_result"`
            - `content: array of CodeExecutionOutputBlockParam`
              - `type: "code_execution_output"`
              - `file_id: string`
            - `encrypted_stdout: string`
            - `return_code: number`
            - `stderr: string`
        - `tool_use_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

      - `BashCodeExecutionToolResultBlockParam object`
        - `type: "bash_code_execution_tool_result"`
        - `content: BashCodeExecutionToolResultErrorParam or BashCodeExecutionResultBlockParam`
          - `BashCodeExecutionToolResultErrorParam object`
            - `type: "bash_code_execution_tool_result_error"`
            - `error_code: BashCodeExecutionToolResultErrorCode`
              - `"invalid_tool_input"`
              - `"unavailable"`
              - `"too_many_requests"`
              - `"execution_time_exceeded"`
              - `"output_file_too_large"`
          - `BashCodeExecutionResultBlockParam object`
            - `type: "bash_code_execution_result"`
            - `content: array of BashCodeExecutionOutputBlockParam`
              - `type: "bash_code_execution_output"`
              - `file_id: string`
            - `return_code: number`
            - `stderr: string`
            - `stdout: string`
        - `tool_use_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

      - `TextEditorCodeExecutionToolResultBlockParam object`
        - `type: "text_editor_code_execution_tool_result"`
        - `content: TextEditorCodeExecutionToolResultErrorParam or TextEditorCodeExecutionViewResultBlockParam or TextEditorCodeExecutionCreateResultBlockParam or TextEditorCodeExecutionStrReplaceResultBlockParam`
          - `TextEditorCodeExecutionToolResultErrorParam object`
            - `type: "text_editor_code_execution_tool_result_error"`
            - `error_code: TextEditorCodeExecutionToolResultErrorCode`
              - `"invalid_tool_input"`
              - `"unavailable"`
              - `"too_many_requests"`
              - `"execution_time_exceeded"`
              - `"file_not_found"`
            - `error_message: optional string or null`
          - `TextEditorCodeExecutionViewResultBlockParam object`
            - `type: "text_editor_code_execution_view_result"`
            - `content: string`
            - `file_type: "text" or "image" or "pdf"`
              - `"text"`
              - `"image"`
              - `"pdf"`
            - `num_lines: optional number or null`
            - `start_line: optional number or null`
            - `total_lines: optional number or null`
          - `TextEditorCodeExecutionCreateResultBlockParam object`
            - `type: "text_editor_code_execution_create_result"`
            - `is_file_update: boolean`
          - `TextEditorCodeExecutionStrReplaceResultBlockParam object`
            - `type: "text_editor_code_execution_str_replace_result"`
            - `lines: optional array of string or null`
            - `new_lines: optional number or null`
            - `new_start: optional number or null`
            - `old_lines: optional number or null`
            - `old_start: optional number or null`
        - `tool_use_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

      - `ToolSearchToolResultBlockParam object`
        - `type: "tool_search_tool_result"`
        - `content: ToolSearchToolResultErrorParam or ToolSearchToolSearchResultBlockParam`
          - `ToolSearchToolResultErrorParam object`
            - `type: "tool_search_tool_result_error"`
            - `error_code: ToolSearchToolResultErrorCode`
              - `"invalid_tool_input"`
              - `"unavailable"`
              - `"too_many_requests"`
              - `"execution_time_exceeded"`
            - `error_message: optional string or null`
          - `ToolSearchToolSearchResultBlockParam object`
            - `type: "tool_search_tool_search_result"`
            - `tool_references: array of ToolReferenceBlockParam`
              - `type: "tool_reference"`
              - `tool_name: string`

                minLength: 1, maxLength: 256, pattern: `^[a-zA-Z0-9_-]{1,256}$`

              - `cache_control: optional CacheControlEphemeral or null`

                Create a cache control breakpoint at this content block.

        - `tool_use_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

      - `ContainerUploadBlockParam object`

        A content block that represents a file to be uploaded to the container
        Files uploaded via this block will be available in the container's input directory.

        - `type: "container_upload"`
        - `file_id: string`
        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

  - `role: "assistant"`

### Available Tools Limit Exceeded Error Details

- `AvailableToolsLimitExceededErrorDetails object`
  - `error_code: "available_tools_limit_exceeded"`

### Base64 Image Source

- `Base64ImageSource object`, described above

### Base64 PDF Source

- `Base64PDFSource object`
  - `type: "base64"`
  - `data: string`

    format: byte

  - `media_type: "application/pdf"`

### Bash Code Execution Output Block

- `BashCodeExecutionOutputBlock object`
  - `type: "bash_code_execution_output"`

    default: bash_code_execution_output

  - `file_id: string`

### Bash Code Execution Output Block Param

- `BashCodeExecutionOutputBlockParam object`
  - `type: "bash_code_execution_output"`
  - `file_id: string`

### Bash Code Execution Result Block

- `BashCodeExecutionResultBlock object`
  - `type: "bash_code_execution_result"`

    default: bash_code_execution_result

  - `content: array of BashCodeExecutionOutputBlock`
    - `type: "bash_code_execution_output"`

      default: bash_code_execution_output

    - `file_id: string`
  - `return_code: number`
  - `stderr: string`
  - `stdout: string`

### Bash Code Execution Result Block Param

- `BashCodeExecutionResultBlockParam object`, described above

### Bash Code Execution Tool Result Block

- `BashCodeExecutionToolResultBlock object`
  - `type: "bash_code_execution_tool_result"`

    default: bash_code_execution_tool_result

  - `content: BashCodeExecutionToolResultErrorObject or BashCodeExecutionResultBlock`
    - `BashCodeExecutionToolResultErrorObject object`
      - `type: "bash_code_execution_tool_result_error"`

        default: bash_code_execution_tool_result_error

      - `error_code: BashCodeExecutionToolResultErrorCode`
        - `"invalid_tool_input"`
        - `"unavailable"`
        - `"too_many_requests"`
        - `"execution_time_exceeded"`
        - `"output_file_too_large"`
    - `BashCodeExecutionResultBlock object`, described above
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Bash Code Execution Tool Result Block Param

- `BashCodeExecutionToolResultBlockParam object`
  - `type: "bash_code_execution_tool_result"`
  - `content: BashCodeExecutionToolResultErrorParam or BashCodeExecutionResultBlockParam`
    - `BashCodeExecutionToolResultErrorParam object`, described above
    - `BashCodeExecutionResultBlockParam object`, described above
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`

### Bash Code Execution Tool Result Error Code

- `BashCodeExecutionToolResultErrorCode = "invalid_tool_input" or "unavailable" or "too_many_requests" or 2 more`
  - `"invalid_tool_input"`
  - `"unavailable"`
  - `"too_many_requests"`
  - `"execution_time_exceeded"`
  - `"output_file_too_large"`

### Bash Code Execution Tool Result Error Object

- `BashCodeExecutionToolResultErrorObject object`, described above

### Bash Code Execution Tool Result Error Param

- `BashCodeExecutionToolResultErrorParam object`, described above

### Browser Click Target

- `BrowserClickTarget = BrowserCoordinateTarget or BrowserRefTarget`

  Where to act: either a viewport coordinate or an element reference.

  - `BrowserCoordinateTarget object`

    A point in the browser viewport, in viewport pixels (the same frame as a
    full-viewport screenshot).

    - `type: "coordinate"`
    - `x: number`

      Pixels from the left edge of the viewport.

      minimum: 0

    - `y: number`

      Pixels from the top edge of the viewport.

      minimum: 0

  - `BrowserRefTarget object`

    An element on the page, identified by a reference from a prior `read_page` or
    `find` result. References are scoped to the tab that produced them and become
    stale after navigation or a major re-render.

    - `type: "ref"`
    - `ref: string`

      An element reference (e.g. "ref_7") returned by a prior `read_page` or `find` result.

### Browser Close Tab Config

- `BrowserCloseTabConfig object`

  `close_tab`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Close Tab Input

- `BrowserCloseTabInput object`

  Close the tab with the given tab_id.

  - `tab_id: string`

    The tab to close.

### Browser Close Tab Tool Use Block

- `BrowserCloseTabToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserCloseTabInput`

    Close the tab with the given tab_id.

    - `tab_id: string`

      The tab to close.

  - `name: "close_tab"`
  - `toolset_name: "browser"`

### Browser Coordinate Target

- `BrowserCoordinateTarget object`, described above

### Browser Double Click Config

- `BrowserDoubleClickConfig object`

  `double_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Double Click Input

- `BrowserDoubleClickInput object`

  Double left-click at a viewport coordinate or on an element by reference.

  - `target: BrowserClickTarget`

    Where to act: either a viewport coordinate or an element reference.

    - `BrowserCoordinateTarget object`, described above
    - `BrowserRefTarget object`, described above
  - `modifiers: optional string or null`

    Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Double Click Tool Use Block

- `BrowserDoubleClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserDoubleClickInput`

    Double left-click at a viewport coordinate or on an element by reference.

    - `target: BrowserClickTarget`

      Where to act: either a viewport coordinate or an element reference.

      - `BrowserCoordinateTarget object`, described above
      - `BrowserRefTarget object`, described above
    - `modifiers: optional string or null`

      Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "double_click"`
  - `toolset_name: "browser"`

### Browser File Upload Config

- `BrowserFileUploadConfig object`

  `file_upload`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser File Upload Input

- `BrowserFileUploadInput object`

  Set the value of a file-input element to one or more files. The target must be an
  element reference; at least one of paths or document_ids is required.

  - `target: BrowserRefTarget`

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

### Browser File Upload Tool Use Block

- `BrowserFileUploadToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserFileUploadInput`

    Set the value of a file-input element to one or more files. The target must be an
    element reference; at least one of paths or document_ids is required.

    - `target: BrowserRefTarget`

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

### Browser Find Config

- `BrowserFindConfig object`

  `find`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Find Input

- `BrowserFindInput object`

  Find elements matching a natural-language description (e.g. "search bar", "add to
  cart button") and return up to 20 matches with element references.

  - `query: string`

    Natural-language description of the element(s) to find.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Find Tool Use Block

- `BrowserFindToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserFindInput`

    Find elements matching a natural-language description (e.g. "search bar", "add to
    cart button") and return up to 20 matches with element references.

    - `query: string`

      Natural-language description of the element(s) to find.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "find"`
  - `toolset_name: "browser"`

### Browser Form Input Config

- `BrowserFormInputConfig object`

  `form_input`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Form Input Input

- `BrowserFormInputInput object`

  Set the value of a form element (input, textarea, select, checkbox). Use a
  boolean for checkboxes, an option value or text for selects.

  - `target: BrowserRefTarget`

    An element on the page, identified by a reference from a prior `read_page` or
    `find` result. References are scoped to the tab that produced them and become
    stale after navigation or a major re-render.

    - `type: "ref"`
    - `ref: string`

      An element reference (e.g. "ref_7") returned by a prior `read_page` or `find` result.

  - `value: BrowserFormInputValue`

    The value to set.

    - `string`
    - `number`
    - `boolean`
  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Form Input Tool Use Block

- `BrowserFormInputToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserFormInputInput`

    Set the value of a form element (input, textarea, select, checkbox). Use a
    boolean for checkboxes, an option value or text for selects.

    - `target: BrowserRefTarget`

      An element on the page, identified by a reference from a prior `read_page` or
      `find` result. References are scoped to the tab that produced them and become
      stale after navigation or a major re-render.

      - `type: "ref"`
      - `ref: string`

        An element reference (e.g. "ref_7") returned by a prior `read_page` or `find` result.

    - `value: BrowserFormInputValue`

      The value to set.

      - `string`
      - `number`
      - `boolean`
    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "form_input"`
  - `toolset_name: "browser"`

### Browser Form Input Value

- `BrowserFormInputValue = string or number or boolean`
  - `string`
  - `number`
  - `boolean`

### Browser Get Page Text Config

- `BrowserGetPageTextConfig object`

  `get_page_text`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Get Page Text Input

- `BrowserGetPageTextInput object`

  Return the page's visible text content as plain text, prioritizing article
  content. Suited to articles, documentation, and other text-heavy pages.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Get Page Text Tool Use Block

- `BrowserGetPageTextToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserGetPageTextInput`

    Return the page's visible text content as plain text, prioritizing article
    content. Suited to articles, documentation, and other text-heavy pages.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "get_page_text"`
  - `toolset_name: "browser"`

### Browser Hold Key Config

- `BrowserHoldKeyConfig object`

  `hold_key`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Hold Key Input

- `BrowserHoldKeyInput object`

  Hold a key or key chord down for a duration, then release it. Uses the same key
  names and "+" chord syntax as the key action.

  - `duration: number`

    Seconds to hold the key down (maximum 30).

    minimum: 0, maximum: 30

  - `text: string`

    The key or chord to hold.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Hold Key Tool Use Block

- `BrowserHoldKeyToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserHoldKeyInput`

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

### Browser Hover Config

- `BrowserHoverConfig object`

  `hover`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Hover Input

- `BrowserHoverInput object`

  Move the cursor to a coordinate or element without clicking.

  - `target: BrowserClickTarget`

    Where to act: either a viewport coordinate or an element reference.

    - `BrowserCoordinateTarget object`, described above
    - `BrowserRefTarget object`, described above
  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Hover Tool Use Block

- `BrowserHoverToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserHoverInput`

    Move the cursor to a coordinate or element without clicking.

    - `target: BrowserClickTarget`

      Where to act: either a viewport coordinate or an element reference.

      - `BrowserCoordinateTarget object`, described above
      - `BrowserRefTarget object`, described above
    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "hover"`
  - `toolset_name: "browser"`

### Browser JavaScript Exec Config

- `BrowserJavaScriptExecConfig object`

  `javascript_exec`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser JavaScript Exec Input

- `BrowserJavaScriptExecInput object`

  Execute JavaScript in the page context and return the value of the last
  expression. The code runs with access to the DOM, `window`, and page variables.
  Write the expression you want evaluated — do NOT use `return`.

  - `text: string`

    JavaScript to execute in the page context.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser JavaScript Exec Tool Use Block

- `BrowserJavaScriptExecToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserJavaScriptExecInput`

    Execute JavaScript in the page context and return the value of the last
    expression. The code runs with access to the DOM, `window`, and page variables.
    Write the expression you want evaluated — do NOT use `return`.

    - `text: string`

      JavaScript to execute in the page context.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "javascript_exec"`
  - `toolset_name: "browser"`

### Browser Key Config

- `BrowserKeyConfig object`

  `key`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Key Input

- `BrowserKeyInput object`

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

### Browser Key Tool Use Block

- `BrowserKeyToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserKeyInput`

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

### Browser Left Click Config

- `BrowserLeftClickConfig object`

  `left_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Left Click Drag Config

- `BrowserLeftClickDragConfig object`

  `left_click_drag`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Left Click Drag Input

- `BrowserLeftClickDragInput object`

  Press at `from`, drag to `target`, release. Both must be coordinate targets.

  - `from: BrowserCoordinateTarget`

    A point in the browser viewport, in viewport pixels (the same frame as a
    full-viewport screenshot).

    - `type: "coordinate"`
    - `x: number`

      Pixels from the left edge of the viewport.

      minimum: 0

    - `y: number`

      Pixels from the top edge of the viewport.

      minimum: 0

  - `target: BrowserCoordinateTarget`

    A point in the browser viewport, in viewport pixels (the same frame as a
    full-viewport screenshot).

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Left Click Drag Tool Use Block

- `BrowserLeftClickDragToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserLeftClickDragInput`

    Press at `from`, drag to `target`, release. Both must be coordinate targets.

    - `from: BrowserCoordinateTarget`

      A point in the browser viewport, in viewport pixels (the same frame as a
      full-viewport screenshot).

      - `type: "coordinate"`
      - `x: number`

        Pixels from the left edge of the viewport.

        minimum: 0

      - `y: number`

        Pixels from the top edge of the viewport.

        minimum: 0

    - `target: BrowserCoordinateTarget`

      A point in the browser viewport, in viewport pixels (the same frame as a
      full-viewport screenshot).

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "left_click_drag"`
  - `toolset_name: "browser"`

### Browser Left Click Input

- `BrowserLeftClickInput object`

  Left-click at a viewport coordinate or on an element by reference.

  - `target: BrowserClickTarget`

    Where to act: either a viewport coordinate or an element reference.

    - `BrowserCoordinateTarget object`, described above
    - `BrowserRefTarget object`, described above
  - `modifiers: optional string or null`

    Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Left Click Tool Use Block

- `BrowserLeftClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserLeftClickInput`

    Left-click at a viewport coordinate or on an element by reference.

    - `target: BrowserClickTarget`

      Where to act: either a viewport coordinate or an element reference.

      - `BrowserCoordinateTarget object`, described above
      - `BrowserRefTarget object`, described above
    - `modifiers: optional string or null`

      Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "left_click"`
  - `toolset_name: "browser"`

### Browser Left Mouse Down Config

- `BrowserLeftMouseDownConfig object`

  `left_mouse_down`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Left Mouse Down Input

- `BrowserLeftMouseDownInput object`

  Press and hold the left mouse button at a viewport coordinate. Pair with
  left_mouse_up to perform a custom drag.

  - `target: BrowserCoordinateTarget`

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

### Browser Left Mouse Down Tool Use Block

- `BrowserLeftMouseDownToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserLeftMouseDownInput`

    Press and hold the left mouse button at a viewport coordinate. Pair with
    left_mouse_up to perform a custom drag.

    - `target: BrowserCoordinateTarget`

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

### Browser Left Mouse Up Config

- `BrowserLeftMouseUpConfig object`

  `left_mouse_up`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Left Mouse Up Input

- `BrowserLeftMouseUpInput object`

  Release the left mouse button at a viewport coordinate.

  - `target: BrowserCoordinateTarget`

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

### Browser Left Mouse Up Tool Use Block

- `BrowserLeftMouseUpToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserLeftMouseUpInput`

    Release the left mouse button at a viewport coordinate.

    - `target: BrowserCoordinateTarget`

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

### Browser List Tabs Config

- `BrowserListTabsConfig object`

  `list_tabs`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser List Tabs Input

- `BrowserListTabsInput object`

  List all open tabs with each tab's tab_id, title, and URL.

### Browser List Tabs Tool Use Block

- `BrowserListTabsToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserListTabsInput`

    List all open tabs with each tab's tab_id, title, and URL.

  - `name: "list_tabs"`
  - `toolset_name: "browser"`

### Browser Middle Click Config

- `BrowserMiddleClickConfig object`

  `middle_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Middle Click Input

- `BrowserMiddleClickInput object`

  Middle-click at a viewport coordinate or on an element by reference.

  - `target: BrowserClickTarget`

    Where to act: either a viewport coordinate or an element reference.

    - `BrowserCoordinateTarget object`, described above
    - `BrowserRefTarget object`, described above
  - `modifiers: optional string or null`

    Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Middle Click Tool Use Block

- `BrowserMiddleClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserMiddleClickInput`

    Middle-click at a viewport coordinate or on an element by reference.

    - `target: BrowserClickTarget`

      Where to act: either a viewport coordinate or an element reference.

      - `BrowserCoordinateTarget object`, described above
      - `BrowserRefTarget object`, described above
    - `modifiers: optional string or null`

      Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "middle_click"`
  - `toolset_name: "browser"`

### Browser Mouse Move Config

- `BrowserMouseMoveConfig object`

  `mouse_move`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Mouse Move Input

- `BrowserMouseMoveInput object`

  Move the pointer to a viewport coordinate without clicking.

  - `target: BrowserCoordinateTarget`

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

### Browser Mouse Move Tool Use Block

- `BrowserMouseMoveToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserMouseMoveInput`

    Move the pointer to a viewport coordinate without clicking.

    - `target: BrowserCoordinateTarget`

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

### Browser Navigate Config

- `BrowserNavigateConfig object`

  `navigate`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Navigate Input

- `BrowserNavigateInput object`

  Navigate to a URL, or go back/forward/reload in history. The protocol may be
  omitted (defaults to https://).

  - `url: string`

    The URL to navigate to, or "back" / "forward" / "reload" for history navigation.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Navigate Tool Use Block

- `BrowserNavigateToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserNavigateInput`

    Navigate to a URL, or go back/forward/reload in history. The protocol may be
    omitted (defaults to https://).

    - `url: string`

      The URL to navigate to, or "back" / "forward" / "reload" for history navigation.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "navigate"`
  - `toolset_name: "browser"`

### Browser New Tab Config

- `BrowserNewTabConfig object`

  `new_tab`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser New Tab Input

- `BrowserNewTabInput object`

  Open a new empty tab and return its tab_id.

### Browser New Tab Tool Use Block

- `BrowserNewTabToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserNewTabInput`

    Open a new empty tab and return its tab_id.

  - `name: "new_tab"`
  - `toolset_name: "browser"`

### Browser Read Console Config

- `BrowserReadConsoleConfig object`

  `read_console`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Read Console Input

- `BrowserReadConsoleInput object`

  Return console output (log entries, errors, warnings) accumulated since the
  driver attached to the tab and since the last read, one line per entry. An empty
  result does not mean no traffic for a tab that predates attach.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Read Console Tool Use Block

- `BrowserReadConsoleToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserReadConsoleInput`

    Return console output (log entries, errors, warnings) accumulated since the
    driver attached to the tab and since the last read, one line per entry. An empty
    result does not mean no traffic for a tab that predates attach.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "read_console"`
  - `toolset_name: "browser"`

### Browser Read Network Config

- `BrowserReadNetworkConfig object`

  `read_network`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Read Network Input

- `BrowserReadNetworkInput object`

  Return the network requests (method, URL, status, MIME type, timing) recorded
  since the driver attached to the tab and since the last read, one line per entry.
  An empty result does not mean no traffic for a tab that predates attach.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Read Network Tool Use Block

- `BrowserReadNetworkToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserReadNetworkInput`

    Return the network requests (method, URL, status, MIME type, timing) recorded
    since the driver attached to the tab and since the last read, one line per entry.
    An empty result does not mean no traffic for a tab that predates attach.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "read_network"`
  - `toolset_name: "browser"`

### Browser Read Page Config

- `BrowserReadPageConfig object`

  `read_page`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Read Page Filter

- `BrowserReadPageFilter = "all" or "interactive"`
  - `"all"`
  - `"interactive"`

### Browser Read Page Input

- `BrowserReadPageInput object`

  Return a structured accessibility tree of the page (or the subtree rooted at
  `ref`), with element references like [ref_7] that can be used as targets on later
  actions. Output is capped at 50,000 characters — narrow with `ref` or a smaller
  `depth` when exceeded.

  - `depth: optional number or null`

    Maximum tree depth. Default 15.

    minimum: 1

  - `filter: optional BrowserReadPageFilter or null`

    Which elements to include. Omitted: every visible element. "interactive": interactive elements only. "all": additionally includes off-viewport elements.

    - `"all"`
    - `"interactive"`
  - `ref: optional string or null`

    Element reference to read a subtree from. Omit to read from the page root.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Read Page Tool Use Block

- `BrowserReadPageToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserReadPageInput`

    Return a structured accessibility tree of the page (or the subtree rooted at
    `ref`), with element references like [ref_7] that can be used as targets on later
    actions. Output is capped at 50,000 characters — narrow with `ref` or a smaller
    `depth` when exceeded.

    - `depth: optional number or null`

      Maximum tree depth. Default 15.

      minimum: 1

    - `filter: optional BrowserReadPageFilter or null`

      Which elements to include. Omitted: every visible element. "interactive": interactive elements only. "all": additionally includes off-viewport elements.

      - `"all"`
      - `"interactive"`
    - `ref: optional string or null`

      Element reference to read a subtree from. Omit to read from the page root.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "read_page"`
  - `toolset_name: "browser"`

### Browser Ref Target

- `BrowserRefTarget object`, described above

### Browser Right Click Config

- `BrowserRightClickConfig object`

  `right_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Right Click Input

- `BrowserRightClickInput object`

  Right-click at a viewport coordinate or on an element by reference.

  - `target: BrowserClickTarget`

    Where to act: either a viewport coordinate or an element reference.

    - `BrowserCoordinateTarget object`, described above
    - `BrowserRefTarget object`, described above
  - `modifiers: optional string or null`

    Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Right Click Tool Use Block

- `BrowserRightClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserRightClickInput`

    Right-click at a viewport coordinate or on an element by reference.

    - `target: BrowserClickTarget`

      Where to act: either a viewport coordinate or an element reference.

      - `BrowserCoordinateTarget object`, described above
      - `BrowserRefTarget object`, described above
    - `modifiers: optional string or null`

      Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "right_click"`
  - `toolset_name: "browser"`

### Browser Screenshot Config

- `BrowserScreenshotConfig object`

  `screenshot`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Screenshot Input

- `BrowserScreenshotInput object`

  Capture the current browser viewport.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Screenshot Tool Use Block

- `BrowserScreenshotToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserScreenshotInput`

    Capture the current browser viewport.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "screenshot"`
  - `toolset_name: "browser"`

### Browser Scroll Config

- `BrowserScrollConfig object`

  `scroll`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Scroll Direction

- `BrowserScrollDirection = "up" or "down" or "left" or "right"`
  - `"up"`
  - `"down"`
  - `"left"`
  - `"right"`

### Browser Scroll Input

- `BrowserScrollInput object`

  Scroll at a viewport position. `target` must be a coordinate target.

  - `scroll_direction: BrowserScrollDirection`
    - `"up"`
    - `"down"`
    - `"left"`
    - `"right"`
  - `target: BrowserCoordinateTarget`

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

### Browser Scroll To Config

- `BrowserScrollToConfig object`

  `scroll_to`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Scroll To Input

- `BrowserScrollToInput object`

  Scroll an element into view.

  - `target: BrowserRefTarget`

    An element on the page, identified by a reference from a prior `read_page` or
    `find` result. References are scoped to the tab that produced them and become
    stale after navigation or a major re-render.

    - `type: "ref"`
    - `ref: string`

      An element reference (e.g. "ref_7") returned by a prior `read_page` or `find` result.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Scroll To Tool Use Block

- `BrowserScrollToToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserScrollToInput`

    Scroll an element into view.

    - `target: BrowserRefTarget`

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

### Browser Scroll Tool Use Block

- `BrowserScrollToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserScrollInput`

    Scroll at a viewport position. `target` must be a coordinate target.

    - `scroll_direction: BrowserScrollDirection`
      - `"up"`
      - `"down"`
      - `"left"`
      - `"right"`
    - `target: BrowserCoordinateTarget`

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

### Browser State Block Param

- `BrowserStateBlockParam object`

  The caller's browser state after a browser toolset member call —
  the full inventory of open tabs, which tab is active, and any side
  effects (tabs opened, download state changes) the call produced.

  At most one per `tool_result`, only on a non-error result answering a
  browser toolset member `tool_use`. The server renders the
  model-visible text from it; the model never sees the raw fields.

  - `type: "browser_state"`
  - `tabs: array of BrowserStateTabEntry`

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

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `state_changes: optional array of BrowserStateChange or null`

    Tabs opened and download state changes during this call. "Nothing to report" is expressed by omitting the field, never by an empty list.

    minItems: 1, maxItems: 200

    - `BrowserStateChangeTabOpened object`, described above
    - `BrowserStateChangeDownloadStarted object`, described above
    - `BrowserStateChangeDownloadCompleted object`, described above
    - `BrowserStateChangeDownloadFailed object`, described above

### Browser State Change

- `BrowserStateChange = BrowserStateChangeTabOpened or BrowserStateChangeDownloadStarted or BrowserStateChangeDownloadCompleted or BrowserStateChangeDownloadFailed`
  - `BrowserStateChangeTabOpened object`, described above
  - `BrowserStateChangeDownloadStarted object`, described above
  - `BrowserStateChangeDownloadCompleted object`, described above
  - `BrowserStateChangeDownloadFailed object`, described above

### Browser State Change Download Completed

- `BrowserStateChangeDownloadCompleted object`, described above

### Browser State Change Download Failed

- `BrowserStateChangeDownloadFailed object`, described above

### Browser State Change Download Started

- `BrowserStateChangeDownloadStarted object`, described above

### Browser State Change Tab Opened

- `BrowserStateChangeTabOpened object`, described above

### Browser State Tab Entry

- `BrowserStateTabEntry object`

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

### Browser Switch Tab Config

- `BrowserSwitchTabConfig object`

  `switch_tab`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Switch Tab Input

- `BrowserSwitchTabInput object`

  Make the tab with the given tab_id the active tab — the tab that actions without
  a tab_id apply to.

  - `tab_id: string`

    The tab to switch to.

### Browser Switch Tab Tool Use Block

- `BrowserSwitchTabToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserSwitchTabInput`

    Make the tab with the given tab_id the active tab — the tab that actions without
    a tab_id apply to.

    - `tab_id: string`

      The tab to switch to.

  - `name: "switch_tab"`
  - `toolset_name: "browser"`

### Browser Tool Use Block

- `BrowserToolUseBlock = BrowserNavigateToolUseBlock or BrowserListTabsToolUseBlock or BrowserNewTabToolUseBlock or 28 more`
  - `BrowserNavigateToolUseBlock object`, described above
  - `BrowserListTabsToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserListTabsInput`

      List all open tabs with each tab's tab_id, title, and URL.

    - `name: "list_tabs"`
    - `toolset_name: "browser"`
  - `BrowserNewTabToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserNewTabInput`

      Open a new empty tab and return its tab_id.

    - `name: "new_tab"`
    - `toolset_name: "browser"`
  - `BrowserSwitchTabToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserSwitchTabInput`

      Make the tab with the given tab_id the active tab — the tab that actions without
      a tab_id apply to.

      - `tab_id: string`

        The tab to switch to.

    - `name: "switch_tab"`
    - `toolset_name: "browser"`
  - `BrowserCloseTabToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserCloseTabInput`

      Close the tab with the given tab_id.

      - `tab_id: string`

        The tab to close.

    - `name: "close_tab"`
    - `toolset_name: "browser"`
  - `BrowserReadPageToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserReadPageInput`

      Return a structured accessibility tree of the page (or the subtree rooted at
      `ref`), with element references like [ref_7] that can be used as targets on later
      actions. Output is capped at 50,000 characters — narrow with `ref` or a smaller
      `depth` when exceeded.

      - `depth: optional number or null`

        Maximum tree depth. Default 15.

        minimum: 1

      - `filter: optional BrowserReadPageFilter or null`

        Which elements to include. Omitted: every visible element. "interactive": interactive elements only. "all": additionally includes off-viewport elements.

        - `"all"`
        - `"interactive"`
      - `ref: optional string or null`

        Element reference to read a subtree from. Omit to read from the page root.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "read_page"`
    - `toolset_name: "browser"`
  - `BrowserGetPageTextToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserGetPageTextInput`

      Return the page's visible text content as plain text, prioritizing article
      content. Suited to articles, documentation, and other text-heavy pages.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "get_page_text"`
    - `toolset_name: "browser"`
  - `BrowserReadConsoleToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserReadConsoleInput`

      Return console output (log entries, errors, warnings) accumulated since the
      driver attached to the tab and since the last read, one line per entry. An empty
      result does not mean no traffic for a tab that predates attach.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "read_console"`
    - `toolset_name: "browser"`
  - `BrowserReadNetworkToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserReadNetworkInput`

      Return the network requests (method, URL, status, MIME type, timing) recorded
      since the driver attached to the tab and since the last read, one line per entry.
      An empty result does not mean no traffic for a tab that predates attach.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "read_network"`
    - `toolset_name: "browser"`
  - `BrowserFindToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserFindInput`

      Find elements matching a natural-language description (e.g. "search bar", "add to
      cart button") and return up to 20 matches with element references.

      - `query: string`

        Natural-language description of the element(s) to find.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "find"`
    - `toolset_name: "browser"`
  - `BrowserFormInputToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserFormInputInput`

      Set the value of a form element (input, textarea, select, checkbox). Use a
      boolean for checkboxes, an option value or text for selects.

      - `target: BrowserRefTarget`

        An element on the page, identified by a reference from a prior `read_page` or
        `find` result. References are scoped to the tab that produced them and become
        stale after navigation or a major re-render.

        - `type: "ref"`
        - `ref: string`

          An element reference (e.g. "ref_7") returned by a prior `read_page` or `find` result.

      - `value: BrowserFormInputValue`

        The value to set.

        - `string`
        - `number`
        - `boolean`
      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "form_input"`
    - `toolset_name: "browser"`
  - `BrowserFileUploadToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserFileUploadInput`

      Set the value of a file-input element to one or more files. The target must be an
      element reference; at least one of paths or document_ids is required.

      - `target: BrowserRefTarget`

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
  - `BrowserScrollToToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserScrollToInput`

      Scroll an element into view.

      - `target: BrowserRefTarget`

        An element on the page, identified by a reference from a prior `read_page` or
        `find` result. References are scoped to the tab that produced them and become
        stale after navigation or a major re-render.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "scroll_to"`
    - `toolset_name: "browser"`
  - `BrowserScreenshotToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserScreenshotInput`

      Capture the current browser viewport.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "screenshot"`
    - `toolset_name: "browser"`
  - `BrowserZoomToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserZoomInput`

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
  - `BrowserLeftClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserLeftClickInput`

      Left-click at a viewport coordinate or on an element by reference.

      - `target: BrowserClickTarget`

        Where to act: either a viewport coordinate or an element reference.

        - `BrowserCoordinateTarget object`, described above
        - `BrowserRefTarget object`

          An element on the page, identified by a reference from a prior `read_page` or
          `find` result. References are scoped to the tab that produced them and become
          stale after navigation or a major re-render.

      - `modifiers: optional string or null`

        Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "left_click"`
    - `toolset_name: "browser"`
  - `BrowserRightClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserRightClickInput`

      Right-click at a viewport coordinate or on an element by reference.

      - `target: BrowserClickTarget`

        Where to act: either a viewport coordinate or an element reference.

      - `modifiers: optional string or null`

        Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "right_click"`
    - `toolset_name: "browser"`
  - `BrowserMiddleClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserMiddleClickInput`

      Middle-click at a viewport coordinate or on an element by reference.

      - `target: BrowserClickTarget`

        Where to act: either a viewport coordinate or an element reference.

      - `modifiers: optional string or null`

        Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "middle_click"`
    - `toolset_name: "browser"`
  - `BrowserDoubleClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserDoubleClickInput`

      Double left-click at a viewport coordinate or on an element by reference.

      - `target: BrowserClickTarget`

        Where to act: either a viewport coordinate or an element reference.

      - `modifiers: optional string or null`

        Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "double_click"`
    - `toolset_name: "browser"`
  - `BrowserTripleClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserTripleClickInput`

      Triple left-click at a viewport coordinate or on an element by reference
      (typically selects a line or paragraph).

      - `target: BrowserClickTarget`

        Where to act: either a viewport coordinate or an element reference.

      - `modifiers: optional string or null`

        Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "triple_click"`
    - `toolset_name: "browser"`
  - `BrowserHoverToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserHoverInput`

      Move the cursor to a coordinate or element without clicking.

      - `target: BrowserClickTarget`

        Where to act: either a viewport coordinate or an element reference.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "hover"`
    - `toolset_name: "browser"`
  - `BrowserLeftClickDragToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserLeftClickDragInput`

      Press at `from`, drag to `target`, release. Both must be coordinate targets.

      - `from: BrowserCoordinateTarget`

        A point in the browser viewport, in viewport pixels (the same frame as a
        full-viewport screenshot).

      - `target: BrowserCoordinateTarget`

        A point in the browser viewport, in viewport pixels (the same frame as a
        full-viewport screenshot).

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "left_click_drag"`
    - `toolset_name: "browser"`
  - `BrowserLeftMouseDownToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserLeftMouseDownInput`

      Press and hold the left mouse button at a viewport coordinate. Pair with
      left_mouse_up to perform a custom drag.

      - `target: BrowserCoordinateTarget`

        A point in the browser viewport, in viewport pixels (the same frame as a
        full-viewport screenshot).

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "left_mouse_down"`
    - `toolset_name: "browser"`
  - `BrowserLeftMouseUpToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserLeftMouseUpInput`

      Release the left mouse button at a viewport coordinate.

      - `target: BrowserCoordinateTarget`

        A point in the browser viewport, in viewport pixels (the same frame as a
        full-viewport screenshot).

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "left_mouse_up"`
    - `toolset_name: "browser"`
  - `BrowserMouseMoveToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserMouseMoveInput`

      Move the pointer to a viewport coordinate without clicking.

      - `target: BrowserCoordinateTarget`

        A point in the browser viewport, in viewport pixels (the same frame as a
        full-viewport screenshot).

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "mouse_move"`
    - `toolset_name: "browser"`
  - `BrowserScrollToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserScrollInput`

      Scroll at a viewport position. `target` must be a coordinate target.

      - `scroll_direction: BrowserScrollDirection`
        - `"up"`
        - `"down"`
        - `"left"`
        - `"right"`
      - `target: BrowserCoordinateTarget`

        A point in the browser viewport, in viewport pixels (the same frame as a
        full-viewport screenshot).

      - `scroll_amount: optional number or null`

        Scroll-wheel notches (1–10). Default 3.

        minimum: 1, maximum: 10

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "scroll"`
    - `toolset_name: "browser"`
  - `BrowserTypeToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserTypeInput`

      Type a literal string at the current focus.

      - `text: string`

        The text to type.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "type"`
    - `toolset_name: "browser"`
  - `BrowserKeyToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserKeyInput`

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
  - `BrowserHoldKeyToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserHoldKeyInput`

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
  - `BrowserWaitToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserWaitInput`

      Pause for the given duration.

      - `duration: number`

        Seconds to wait (maximum 30).

        minimum: 0, maximum: 30

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "wait"`
    - `toolset_name: "browser"`
  - `BrowserJavaScriptExecToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: BrowserJavaScriptExecInput`

      Execute JavaScript in the page context and return the value of the last
      expression. The code runs with access to the DOM, `window`, and page variables.
      Write the expression you want evaluated — do NOT use `return`.

      - `text: string`

        JavaScript to execute in the page context.

      - `tab_id: optional string or null`

        Tab to act on. Defaults to the active tab when omitted.

    - `name: "javascript_exec"`
    - `toolset_name: "browser"`

### Browser Toolset 20260801

- `BrowserToolset20260801 object`

  The browser toolset: a single `tools[]` entry (carrying no
  `name`) that declares the browser tool family. The model is served
  the family's tool with any members disabled via `configs` removed
  from its schema.

  - `type: "browser_toolset_20260801"`
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `configs: optional BrowserToolsetConfigs or null`

    Sparse per-member overrides, keyed by member name. Absent, null, and {} are equivalent; a member's defaults apply wherever its key is absent.

    - `type: optional BrowserTypeConfig or null`

      `type`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `close_tab: optional BrowserCloseTabConfig or null`

      `close_tab`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `double_click: optional BrowserDoubleClickConfig or null`

      `double_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `file_upload: optional BrowserFileUploadConfig or null`

      `file_upload`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `find: optional BrowserFindConfig or null`

      `find`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `form_input: optional BrowserFormInputConfig or null`

      `form_input`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `get_page_text: optional BrowserGetPageTextConfig or null`

      `get_page_text`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `hold_key: optional BrowserHoldKeyConfig or null`

      `hold_key`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `hover: optional BrowserHoverConfig or null`

      `hover`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `javascript_exec: optional BrowserJavaScriptExecConfig or null`

      `javascript_exec`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `key: optional BrowserKeyConfig or null`

      `key`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `left_click: optional BrowserLeftClickConfig or null`

      `left_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `left_click_drag: optional BrowserLeftClickDragConfig or null`

      `left_click_drag`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `left_mouse_down: optional BrowserLeftMouseDownConfig or null`

      `left_mouse_down`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `left_mouse_up: optional BrowserLeftMouseUpConfig or null`

      `left_mouse_up`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `list_tabs: optional BrowserListTabsConfig or null`

      `list_tabs`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `middle_click: optional BrowserMiddleClickConfig or null`

      `middle_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `mouse_move: optional BrowserMouseMoveConfig or null`

      `mouse_move`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `navigate: optional BrowserNavigateConfig or null`

      `navigate`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `new_tab: optional BrowserNewTabConfig or null`

      `new_tab`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `read_console: optional BrowserReadConsoleConfig or null`

      `read_console`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `read_network: optional BrowserReadNetworkConfig or null`

      `read_network`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `read_page: optional BrowserReadPageConfig or null`

      `read_page`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `right_click: optional BrowserRightClickConfig or null`

      `right_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `screenshot: optional BrowserScreenshotConfig or null`

      `screenshot`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `scroll: optional BrowserScrollConfig or null`

      `scroll`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `scroll_to: optional BrowserScrollToConfig or null`

      `scroll_to`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `switch_tab: optional BrowserSwitchTabConfig or null`

      `switch_tab`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `triple_click: optional BrowserTripleClickConfig or null`

      `triple_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `wait: optional BrowserWaitConfig or null`

      `wait`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `zoom: optional BrowserZoomConfig or null`

      `zoom`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Toolset Configs

- `BrowserToolsetConfigs object`

  Per-member configuration for `browser_toolset_20260801`: one
  optional field per member tool, keyed by the member name — the same
  name the member's `tool_use` blocks carry. Every member is an
  accepted key, and a member's defaults apply wherever its key is
  absent. Unknown keys are rejected: the field set is this toolset
  version's complete member set.

  - `type: optional BrowserTypeConfig or null`

    `type`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `close_tab: optional BrowserCloseTabConfig or null`

    `close_tab`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `double_click: optional BrowserDoubleClickConfig or null`

    `double_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `file_upload: optional BrowserFileUploadConfig or null`

    `file_upload`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `find: optional BrowserFindConfig or null`

    `find`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `form_input: optional BrowserFormInputConfig or null`

    `form_input`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `get_page_text: optional BrowserGetPageTextConfig or null`

    `get_page_text`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `hold_key: optional BrowserHoldKeyConfig or null`

    `hold_key`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `hover: optional BrowserHoverConfig or null`

    `hover`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `javascript_exec: optional BrowserJavaScriptExecConfig or null`

    `javascript_exec`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `key: optional BrowserKeyConfig or null`

    `key`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `left_click: optional BrowserLeftClickConfig or null`

    `left_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `left_click_drag: optional BrowserLeftClickDragConfig or null`

    `left_click_drag`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `left_mouse_down: optional BrowserLeftMouseDownConfig or null`

    `left_mouse_down`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `left_mouse_up: optional BrowserLeftMouseUpConfig or null`

    `left_mouse_up`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `list_tabs: optional BrowserListTabsConfig or null`

    `list_tabs`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `middle_click: optional BrowserMiddleClickConfig or null`

    `middle_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `mouse_move: optional BrowserMouseMoveConfig or null`

    `mouse_move`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `navigate: optional BrowserNavigateConfig or null`

    `navigate`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `new_tab: optional BrowserNewTabConfig or null`

    `new_tab`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `read_console: optional BrowserReadConsoleConfig or null`

    `read_console`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `read_network: optional BrowserReadNetworkConfig or null`

    `read_network`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `read_page: optional BrowserReadPageConfig or null`

    `read_page`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `right_click: optional BrowserRightClickConfig or null`

    `right_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `screenshot: optional BrowserScreenshotConfig or null`

    `screenshot`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `scroll: optional BrowserScrollConfig or null`

    `scroll`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `scroll_to: optional BrowserScrollToConfig or null`

    `scroll_to`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `switch_tab: optional BrowserSwitchTabConfig or null`

    `switch_tab`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `triple_click: optional BrowserTripleClickConfig or null`

    `triple_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `wait: optional BrowserWaitConfig or null`

    `wait`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `zoom: optional BrowserZoomConfig or null`

    `zoom`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Triple Click Config

- `BrowserTripleClickConfig object`

  `triple_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Triple Click Input

- `BrowserTripleClickInput object`

  Triple left-click at a viewport coordinate or on an element by reference
  (typically selects a line or paragraph).

  - `target: BrowserClickTarget`

    Where to act: either a viewport coordinate or an element reference.

    - `BrowserCoordinateTarget object`, described above
    - `BrowserRefTarget object`, described above
  - `modifiers: optional string or null`

    Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Triple Click Tool Use Block

- `BrowserTripleClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserTripleClickInput`

    Triple left-click at a viewport coordinate or on an element by reference
    (typically selects a line or paragraph).

    - `target: BrowserClickTarget`

      Where to act: either a viewport coordinate or an element reference.

      - `BrowserCoordinateTarget object`, described above
      - `BrowserRefTarget object`, described above
    - `modifiers: optional string or null`

      Optional modifier key chord to hold for the duration of this action (e.g. "shift", "ctrl+shift", "cmd+alt").

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "triple_click"`
  - `toolset_name: "browser"`

### Browser Type Config

- `BrowserTypeConfig object`

  `type`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Type Input

- `BrowserTypeInput object`

  Type a literal string at the current focus.

  - `text: string`

    The text to type.

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Type Tool Use Block

- `BrowserTypeToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserTypeInput`

    Type a literal string at the current focus.

    - `text: string`

      The text to type.

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "type"`
  - `toolset_name: "browser"`

### Browser Wait Config

- `BrowserWaitConfig object`

  `wait`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Wait Input

- `BrowserWaitInput object`

  Pause for the given duration.

  - `duration: number`

    Seconds to wait (maximum 30).

    minimum: 0, maximum: 30

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Wait Tool Use Block

- `BrowserWaitToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserWaitInput`

    Pause for the given duration.

    - `duration: number`

      Seconds to wait (maximum 30).

      minimum: 0, maximum: 30

    - `tab_id: optional string or null`

      Tab to act on. Defaults to the active tab when omitted.

  - `name: "wait"`
  - `toolset_name: "browser"`

### Browser Zoom Config

- `BrowserZoomConfig object`

  `zoom`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Browser Zoom Input

- `BrowserZoomInput object`

  Return a cropped screenshot of the given viewport region, scaled up for closer
  inspection — useful for small icons, buttons, or text. Coordinates are in the
  same viewport-pixel space as a full screenshot.

  - `region: array of number`

    [x0, y0, x1, y1] in viewport pixels.

    minItems: 4, maxItems: 4

  - `tab_id: optional string or null`

    Tab to act on. Defaults to the active tab when omitted.

### Browser Zoom Tool Use Block

- `BrowserZoomToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: BrowserZoomInput`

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

### Cache Control Ephemeral

- `CacheControlEphemeral object`
  - `type: "ephemeral"`
  - `ttl: optional "5m" or "1h"`

    The time-to-live for the cache control breakpoint.

    This may be one the following values:

    - `5m`: 5 minutes
    - `1h`: 1 hour

    Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

    - `"5m"`
    - `"1h"`

### Cache Creation

- `CacheCreation object`
  - `ephemeral_1h_input_tokens: number`

    The number of input tokens used to create the 1 hour cache entry.

    default: 0, minimum: 0

  - `ephemeral_5m_input_tokens: number`

    The number of input tokens used to create the 5 minute cache entry.

    default: 0, minimum: 0

### Cache Miss Messages Changed

- `CacheMissMessagesChanged object`

  A `cache_miss_reason` for a request whose `messages` differ from the previous request's in an earlier entry, instead of only having entries appended. The `model`, `system`, and `tools` match.

  See the [cache diagnostics guide](../api-guides/build-with-claude/cache-diagnostics.md#cache-miss-reason-types) to learn what to change for each reason.

  - `type: "messages_changed"`

    default: messages_changed

  - `cache_missed_input_tokens: number`

    Approximate number of input tokens that would have been read from cache had the prefix matched the previous request.

### Cache Miss Model Changed

- `CacheMissModelChanged object`

  A `cache_miss_reason` for a request whose `model` or `speed` differs from the previous request's.

  See the [cache diagnostics guide](../api-guides/build-with-claude/cache-diagnostics.md#cache-miss-reason-types) to learn what to change for each reason.

  - `type: "model_changed"`

    default: model_changed

  - `cache_missed_input_tokens: number`

    Approximate number of input tokens that would have been read from cache had the prefix matched the previous request.

### Cache Miss Previous Message Not Found

- `CacheMissPreviousMessageNotFound object`

  A `cache_miss_reason` for when the API doesn't have a stored record of the request that `diagnostics.previous_message_id` references.

  This doesn't mean that this request changed.

  See the [cache diagnostics guide](../api-guides/build-with-claude/cache-diagnostics.md#cache-miss-reason-types) to learn what to change for each reason.

  - `type: "previous_message_not_found"`

    default: previous_message_not_found

### Cache Miss Reason

- `CacheMissReason = CacheMissModelChanged or CacheMissSystemChanged or CacheMissToolsChanged or 3 more`
  - `CacheMissModelChanged object`, described above
  - `CacheMissSystemChanged object`

    A `cache_miss_reason` for a request whose `system` differs from the previous request's.

    See the [cache diagnostics guide](../api-guides/build-with-claude/cache-diagnostics.md#cache-miss-reason-types) to learn what to change for each reason.

    - `type: "system_changed"`

      default: system_changed

    - `cache_missed_input_tokens: number`

      Approximate number of input tokens that would have been read from cache had the prefix matched the previous request.

  - `CacheMissToolsChanged object`

    A `cache_miss_reason` for a request whose `tools` differ from the previous request's, for example because tools were added, removed, or reordered.

    See the [cache diagnostics guide](../api-guides/build-with-claude/cache-diagnostics.md#cache-miss-reason-types) to learn what to change for each reason.

    - `type: "tools_changed"`

      default: tools_changed

    - `cache_missed_input_tokens: number`

      Approximate number of input tokens that would have been read from cache had the prefix matched the previous request.

  - `CacheMissMessagesChanged object`, described above
  - `CacheMissPreviousMessageNotFound object`, described above
  - `CacheMissUnavailable object`

    A `cache_miss_reason` for when the API can't give a diagnosis. The request itself was processed normally.

    This includes a request whose `model`, `system`, and `tools` match the previous request's but whose other prompt-affecting parameters, such as `thinking` or `tool_choice`, differ.

    See the [cache diagnostics guide](../api-guides/build-with-claude/cache-diagnostics.md#cache-miss-reason-types) to learn what to change for each reason.

    - `type: "unavailable"`

      default: unavailable

### Cache Miss System Changed

- `CacheMissSystemChanged object`, described above

### Cache Miss Tools Changed

- `CacheMissToolsChanged object`, described above

### Cache Miss Unavailable

- `CacheMissUnavailable object`, described above

### Citation Char Location

- `CitationCharLocation object`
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

### Citation Char Location Param

- `CitationCharLocationParam object`, described above

### Citation Content Block Location

- `CitationContentBlockLocation object`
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

### Citation Content Block Location Param

- `CitationContentBlockLocationParam object`, described above

### Citation Page Location

- `CitationPageLocation object`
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

### Citation Page Location Param

- `CitationPageLocationParam object`, described above

### Citation Search Result Location Param

- `CitationSearchResultLocationParam object`, described above

### Citation Web Search Result Location Param

- `CitationWebSearchResultLocationParam object`, described above

### Citations Config

- `CitationsConfig object`
  - `enabled: boolean`

    default: false

### Citations Config Param

- `CitationsConfigParam object`
  - `enabled: optional boolean`

### Citations Delta

- `CitationsDelta object`
  - `type: "citations_delta"`

    default: citations_delta

  - `citation: CitationCharLocation or CitationPageLocation or CitationContentBlockLocation or 2 more`
    - `CitationCharLocation object`, described above
    - `CitationPageLocation object`, described above
    - `CitationContentBlockLocation object`, described above
    - `CitationsWebSearchResultLocation object`
      - `type: "web_search_result_location"`

        default: web_search_result_location

      - `cited_text: string`
      - `encrypted_index: string`
      - `title: string or null`

        maxLength: 512

      - `url: string`
    - `CitationsSearchResultLocation object`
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

### Citations Search Result Location

- `CitationsSearchResultLocation object`, described above

### Citations Web Search Result Location

- `CitationsWebSearchResultLocation object`, described above

### Code Execution Output Block

- `CodeExecutionOutputBlock object`
  - `type: "code_execution_output"`

    default: code_execution_output

  - `file_id: string`

### Code Execution Output Block Param

- `CodeExecutionOutputBlockParam object`
  - `type: "code_execution_output"`
  - `file_id: string`

### Code Execution Result Block

- `CodeExecutionResultBlock object`
  - `type: "code_execution_result"`

    default: code_execution_result

  - `content: array of CodeExecutionOutputBlock`
    - `type: "code_execution_output"`

      default: code_execution_output

    - `file_id: string`
  - `return_code: number`
  - `stderr: string`
  - `stdout: string`

### Code Execution Result Block Param

- `CodeExecutionResultBlockParam object`, described above

### Code Execution Tool 20250522

- `CodeExecutionTool20250522 object`
  - `type: "code_execution_20250522"`
  - `name: "code_execution"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Code Execution Tool 20250825

- `CodeExecutionTool20250825 object`
  - `type: "code_execution_20250825"`
  - `name: "code_execution"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Code Execution Tool 20260120

- `CodeExecutionTool20260120 object`

  A `tools` entry for the code execution tool, version `code_execution_20260120`. It adds REPL state persistence to version `code_execution_20250825`.

  REPL state persistence applies with programmatic tool calling. With it, the Python interpreter state, such as variable bindings, persists across requests that reuse the container.

  See the [code execution tool guide](../api-guides/agents-and-tools/tool-use/code-execution-tool.md#tool-versions) to learn what each tool version adds.

  - `type: "code_execution_20260120"`
  - `name: "code_execution"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Code Execution Tool 20260521

- `CodeExecutionTool20260521 object`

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
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Code Execution Tool Result Block

- `CodeExecutionToolResultBlock object`
  - `type: "code_execution_tool_result"`

    default: code_execution_tool_result

  - `content: CodeExecutionToolResultBlockContent`
    - `CodeExecutionToolResultErrorObject object`
      - `type: "code_execution_tool_result_error"`

        default: code_execution_tool_result_error

      - `error_code: CodeExecutionToolResultErrorCode`
        - `"invalid_tool_input"`
        - `"unavailable"`
        - `"too_many_requests"`
        - `"execution_time_exceeded"`
    - `CodeExecutionResultBlock object`, described above
    - `EncryptedCodeExecutionResultBlock object`

      The output and exit code of Python code that Claude ran with the code execution tool, with standard output in encrypted form.

      The API returns this block in place of `code_execution_result` when the code called the web search tool.

      See the [programmatic tool calling guide](../api-guides/agents-and-tools/tool-use/programmatic-tool-calling.md) to learn more about programmatic tool calling.

      - `type: "encrypted_code_execution_result"`

        default: encrypted_code_execution_result

      - `content: array of CodeExecutionOutputBlock`
        - `type: "code_execution_output"`

          default: code_execution_output

        - `file_id: string`
      - `encrypted_stdout: string`
      - `return_code: number`
      - `stderr: string`
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Code Execution Tool Result Block Content

- `CodeExecutionToolResultBlockContent = CodeExecutionToolResultErrorObject or CodeExecutionResultBlock or EncryptedCodeExecutionResultBlock`
  - `CodeExecutionToolResultErrorObject object`, described above
  - `CodeExecutionResultBlock object`, described above
  - `EncryptedCodeExecutionResultBlock object`, described above

### Code Execution Tool Result Block Param

- `CodeExecutionToolResultBlockParam object`
  - `type: "code_execution_tool_result"`
  - `content: CodeExecutionToolResultBlockParamContent`
    - `CodeExecutionToolResultErrorParam object`, described above
    - `CodeExecutionResultBlockParam object`, described above
    - `EncryptedCodeExecutionResultBlockParam object`, described above
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`

### Code Execution Tool Result Block Param Content

- `CodeExecutionToolResultBlockParamContent = CodeExecutionToolResultErrorParam or CodeExecutionResultBlockParam or EncryptedCodeExecutionResultBlockParam`
  - `CodeExecutionToolResultErrorParam object`, described above
  - `CodeExecutionResultBlockParam object`, described above
  - `EncryptedCodeExecutionResultBlockParam object`, described above

### Code Execution Tool Result Error Code

- `CodeExecutionToolResultErrorCode = "invalid_tool_input" or "unavailable" or "too_many_requests" or "execution_time_exceeded"`
  - `"invalid_tool_input"`
  - `"unavailable"`
  - `"too_many_requests"`
  - `"execution_time_exceeded"`

### Code Execution Tool Result Error Object

- `CodeExecutionToolResultErrorObject object`, described above

### Code Execution Tool Result Error Param

- `CodeExecutionToolResultErrorParam object`, described above

### Compaction Block Ambiguous Error Details

- `CompactionBlockAmbiguousErrorDetails object`
  - `error_code: "compaction_block_ambiguous"`

### Compaction Block Misplaced Error Details

- `CompactionBlockMisplacedErrorDetails object`
  - `error_code: "compaction_block_misplaced"`

### Compaction Content Mismatch Error Details

- `CompactionContentMismatchErrorDetails object`
  - `error_code: "compaction_content_mismatch"`

### Compaction Incomplete Turn Error Details

- `CompactionIncompleteTurnErrorDetails object`
  - `error_code: "compaction_incomplete_turn"`

### Compaction Nothing To Summarize Error Details

- `CompactionNothingToSummarizeErrorDetails object`
  - `error_code: "compaction_nothing_to_summarize"`

### Compaction Signature Invalid Error Details

- `CompactionSignatureInvalidErrorDetails object`
  - `error_code: "compaction_signature_invalid"`

### Compaction Too Many Tool References Error Details

- `CompactionTooManyToolReferencesErrorDetails object`
  - `error_code: "compaction_too_many_tool_references"`

### Compaction Tool Changes Mismatch Error Details

- `CompactionToolChangesMismatchErrorDetails object`
  - `error_code: "compaction_tool_changes_mismatch"`

### Compaction Unavailable Error Details

- `CompactionUnavailableErrorDetails object`
  - `error_code: "compaction_unavailable"`

### Computer Cursor Position Config

- `ComputerCursorPositionConfig object`

  `cursor_position`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Cursor Position Input

- `ComputerCursorPositionInput object`

  Get the current (x, y) pixel coordinate of the cursor.

### Computer Cursor Position Tool Use Block

- `ComputerCursorPositionToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: ComputerCursorPositionInput`

    Get the current (x, y) pixel coordinate of the cursor.

  - `name: "cursor_position"`
  - `toolset_name: "computer"`

### Computer Double Click Config

- `ComputerDoubleClickConfig object`

  `double_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Double Click Input

- `ComputerDoubleClickInput object`

  Double-click the left mouse button at the specified (x, y) pixel coordinate, or
  the current cursor position if `coordinate` is omitted.

  - `coordinate: optional array of number or null`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

  - `text: optional string or null`

    Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

### Computer Double Click Tool Use Block

- `ComputerDoubleClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: ComputerDoubleClickInput`

    Double-click the left mouse button at the specified (x, y) pixel coordinate, or
    the current cursor position if `coordinate` is omitted.

    - `coordinate: optional array of number or null`

      (x, y): x pixels from the left edge, y pixels from the top edge.

      minItems: 2, maxItems: 2

    - `text: optional string or null`

      Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

  - `name: "double_click"`
  - `toolset_name: "computer"`

### Computer Hold Key Config

- `ComputerHoldKeyConfig object`

  `hold_key`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Hold Key Input

- `ComputerHoldKeyInput object`

  Hold down a key or key-combination for a specified duration. Uses the same key
  syntax as `key`.

  - `duration: number`

    Duration to hold the key, in seconds.

    maximum: 300

  - `text: string`

    The key or key-combination to hold.

### Computer Hold Key Tool Use Block

- `ComputerHoldKeyToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: ComputerHoldKeyInput`

    Hold down a key or key-combination for a specified duration. Uses the same key
    syntax as `key`.

    - `duration: number`

      Duration to hold the key, in seconds.

      maximum: 300

    - `text: string`

      The key or key-combination to hold.

  - `name: "hold_key"`
  - `toolset_name: "computer"`

### Computer Key Config

- `ComputerKeyConfig object`

  `key`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Key Input

- `ComputerKeyInput object`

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

### Computer Key Tool Use Block

- `ComputerKeyToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: ComputerKeyInput`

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

### Computer Left Click Config

- `ComputerLeftClickConfig object`

  `left_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Left Click Drag Config

- `ComputerLeftClickDragConfig object`

  `left_click_drag`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Left Click Drag Input

- `ComputerLeftClickDragInput object`

  Click and drag the cursor from `start_coordinate` to `coordinate`.

  - `coordinate: array of number`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

  - `start_coordinate: array of number`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

  - `text: optional string or null`

    Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

### Computer Left Click Drag Tool Use Block

- `ComputerLeftClickDragToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: ComputerLeftClickDragInput`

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

### Computer Left Click Input

- `ComputerLeftClickInput object`

  Click the left mouse button at the specified (x, y) pixel coordinate, or the
  current cursor position if `coordinate` is omitted.

  - `coordinate: optional array of number or null`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

  - `text: optional string or null`

    Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

### Computer Left Click Tool Use Block

- `ComputerLeftClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: ComputerLeftClickInput`

    Click the left mouse button at the specified (x, y) pixel coordinate, or the
    current cursor position if `coordinate` is omitted.

    - `coordinate: optional array of number or null`

      (x, y): x pixels from the left edge, y pixels from the top edge.

      minItems: 2, maxItems: 2

    - `text: optional string or null`

      Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

  - `name: "left_click"`
  - `toolset_name: "computer"`

### Computer Left Mouse Down Config

- `ComputerLeftMouseDownConfig object`

  `left_mouse_down`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Left Mouse Down Input

- `ComputerLeftMouseDownInput object`

  Press and hold the left mouse button at the current cursor position.

### Computer Left Mouse Down Tool Use Block

- `ComputerLeftMouseDownToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: ComputerLeftMouseDownInput`

    Press and hold the left mouse button at the current cursor position.

  - `name: "left_mouse_down"`
  - `toolset_name: "computer"`

### Computer Left Mouse Up Config

- `ComputerLeftMouseUpConfig object`

  `left_mouse_up`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Left Mouse Up Input

- `ComputerLeftMouseUpInput object`

  Release the left mouse button.

### Computer Left Mouse Up Tool Use Block

- `ComputerLeftMouseUpToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: ComputerLeftMouseUpInput`

    Release the left mouse button.

  - `name: "left_mouse_up"`
  - `toolset_name: "computer"`

### Computer Middle Click Config

- `ComputerMiddleClickConfig object`

  `middle_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Middle Click Input

- `ComputerMiddleClickInput object`

  Click the middle mouse button at the specified (x, y) pixel coordinate, or the
  current cursor position if `coordinate` is omitted.

  - `coordinate: optional array of number or null`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

  - `text: optional string or null`

    Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

### Computer Middle Click Tool Use Block

- `ComputerMiddleClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: ComputerMiddleClickInput`

    Click the middle mouse button at the specified (x, y) pixel coordinate, or the
    current cursor position if `coordinate` is omitted.

    - `coordinate: optional array of number or null`

      (x, y): x pixels from the left edge, y pixels from the top edge.

      minItems: 2, maxItems: 2

    - `text: optional string or null`

      Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

  - `name: "middle_click"`
  - `toolset_name: "computer"`

### Computer Mouse Move Config

- `ComputerMouseMoveConfig object`

  `mouse_move`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Mouse Move Input

- `ComputerMouseMoveInput object`

  Move the cursor to a specified (x, y) pixel coordinate. Use this ONLY to hover
  without clicking; otherwise use a click action directly.

  - `coordinate: array of number`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

### Computer Mouse Move Tool Use Block

- `ComputerMouseMoveToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: ComputerMouseMoveInput`

    Move the cursor to a specified (x, y) pixel coordinate. Use this ONLY to hover
    without clicking; otherwise use a click action directly.

    - `coordinate: array of number`

      (x, y): x pixels from the left edge, y pixels from the top edge.

      minItems: 2, maxItems: 2

  - `name: "mouse_move"`
  - `toolset_name: "computer"`

### Computer Right Click Config

- `ComputerRightClickConfig object`

  `right_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Right Click Input

- `ComputerRightClickInput object`

  Click the right mouse button at the specified (x, y) pixel coordinate, or the
  current cursor position if `coordinate` is omitted.

  - `coordinate: optional array of number or null`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

  - `text: optional string or null`

    Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

### Computer Right Click Tool Use Block

- `ComputerRightClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: ComputerRightClickInput`

    Click the right mouse button at the specified (x, y) pixel coordinate, or the
    current cursor position if `coordinate` is omitted.

    - `coordinate: optional array of number or null`

      (x, y): x pixels from the left edge, y pixels from the top edge.

      minItems: 2, maxItems: 2

    - `text: optional string or null`

      Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

  - `name: "right_click"`
  - `toolset_name: "computer"`

### Computer Screenshot Config

- `ComputerScreenshotConfig object`

  `screenshot`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Screenshot Input

- `ComputerScreenshotInput object`

  Take a screenshot of the screen.

### Computer Screenshot Tool Use Block

- `ComputerScreenshotToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: ComputerScreenshotInput`

    Take a screenshot of the screen.

  - `name: "screenshot"`
  - `toolset_name: "computer"`

### Computer Scroll Config

- `ComputerScrollConfig object`

  `scroll`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Scroll Direction

- `ComputerScrollDirection = "up" or "down" or "left" or "right"`
  - `"up"`
  - `"down"`
  - `"left"`
  - `"right"`

### Computer Scroll Input

- `ComputerScrollInput object`

  Scroll the screen at the specified (x, y) pixel coordinate, or the current cursor
  position if `coordinate` is omitted. Do NOT use PageUp/PageDown to scroll.

  - `scroll_amount: number`

    Number of 'clicks' of the scroll wheel.

  - `scroll_direction: ComputerScrollDirection`
    - `"up"`
    - `"down"`
    - `"left"`
    - `"right"`
  - `coordinate: optional array of number or null`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

  - `text: optional string or null`

    Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

### Computer Scroll Tool Use Block

- `ComputerScrollToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: ComputerScrollInput`

    Scroll the screen at the specified (x, y) pixel coordinate, or the current cursor
    position if `coordinate` is omitted. Do NOT use PageUp/PageDown to scroll.

    - `scroll_amount: number`

      Number of 'clicks' of the scroll wheel.

    - `scroll_direction: ComputerScrollDirection`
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

### Computer Tool Use Block

- `ComputerToolUseBlock = ComputerKeyToolUseBlock or ComputerHoldKeyToolUseBlock or ComputerTypeToolUseBlock or 14 more`
  - `ComputerKeyToolUseBlock object`, described above
  - `ComputerHoldKeyToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: ComputerHoldKeyInput`

      Hold down a key or key-combination for a specified duration. Uses the same key
      syntax as `key`.

      - `duration: number`

        Duration to hold the key, in seconds.

        maximum: 300

      - `text: string`

        The key or key-combination to hold.

    - `name: "hold_key"`
    - `toolset_name: "computer"`
  - `ComputerTypeToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: ComputerTypeInput`

      Type a string of text on the keyboard.

      - `text: string`

        The text to type.

    - `name: "type"`
    - `toolset_name: "computer"`
  - `ComputerCursorPositionToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: ComputerCursorPositionInput`

      Get the current (x, y) pixel coordinate of the cursor.

    - `name: "cursor_position"`
    - `toolset_name: "computer"`
  - `ComputerMouseMoveToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: ComputerMouseMoveInput`

      Move the cursor to a specified (x, y) pixel coordinate. Use this ONLY to hover
      without clicking; otherwise use a click action directly.

      - `coordinate: array of number`

        (x, y): x pixels from the left edge, y pixels from the top edge.

        minItems: 2, maxItems: 2

    - `name: "mouse_move"`
    - `toolset_name: "computer"`
  - `ComputerLeftMouseDownToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: ComputerLeftMouseDownInput`

      Press and hold the left mouse button at the current cursor position.

    - `name: "left_mouse_down"`
    - `toolset_name: "computer"`
  - `ComputerLeftMouseUpToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: ComputerLeftMouseUpInput`

      Release the left mouse button.

    - `name: "left_mouse_up"`
    - `toolset_name: "computer"`
  - `ComputerLeftClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: ComputerLeftClickInput`

      Click the left mouse button at the specified (x, y) pixel coordinate, or the
      current cursor position if `coordinate` is omitted.

      - `coordinate: optional array of number or null`

        (x, y): x pixels from the left edge, y pixels from the top edge.

        minItems: 2, maxItems: 2

      - `text: optional string or null`

        Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

    - `name: "left_click"`
    - `toolset_name: "computer"`
  - `ComputerLeftClickDragToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: ComputerLeftClickDragInput`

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
  - `ComputerRightClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: ComputerRightClickInput`

      Click the right mouse button at the specified (x, y) pixel coordinate, or the
      current cursor position if `coordinate` is omitted.

      - `coordinate: optional array of number or null`

        (x, y): x pixels from the left edge, y pixels from the top edge.

        minItems: 2, maxItems: 2

      - `text: optional string or null`

        Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

    - `name: "right_click"`
    - `toolset_name: "computer"`
  - `ComputerMiddleClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: ComputerMiddleClickInput`

      Click the middle mouse button at the specified (x, y) pixel coordinate, or the
      current cursor position if `coordinate` is omitted.

      - `coordinate: optional array of number or null`

        (x, y): x pixels from the left edge, y pixels from the top edge.

        minItems: 2, maxItems: 2

      - `text: optional string or null`

        Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

    - `name: "middle_click"`
    - `toolset_name: "computer"`
  - `ComputerDoubleClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: ComputerDoubleClickInput`

      Double-click the left mouse button at the specified (x, y) pixel coordinate, or
      the current cursor position if `coordinate` is omitted.

      - `coordinate: optional array of number or null`

        (x, y): x pixels from the left edge, y pixels from the top edge.

        minItems: 2, maxItems: 2

      - `text: optional string or null`

        Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

    - `name: "double_click"`
    - `toolset_name: "computer"`
  - `ComputerTripleClickToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: ComputerTripleClickInput`

      Triple-click the left mouse button at the specified (x, y) pixel coordinate, or
      the current cursor position if `coordinate` is omitted.

      - `coordinate: optional array of number or null`

        (x, y): x pixels from the left edge, y pixels from the top edge.

        minItems: 2, maxItems: 2

      - `text: optional string or null`

        Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

    - `name: "triple_click"`
    - `toolset_name: "computer"`
  - `ComputerScrollToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: ComputerScrollInput`

      Scroll the screen at the specified (x, y) pixel coordinate, or the current cursor
      position if `coordinate` is omitted. Do NOT use PageUp/PageDown to scroll.

      - `scroll_amount: number`

        Number of 'clicks' of the scroll wheel.

      - `scroll_direction: ComputerScrollDirection`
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
  - `ComputerWaitToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: ComputerWaitInput`

      Wait for a specified duration.

      - `duration: number`

        Duration to wait, in seconds.

        maximum: 300

    - `name: "wait"`
    - `toolset_name: "computer"`
  - `ComputerScreenshotToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: ComputerScreenshotInput`

      Take a screenshot of the screen.

    - `name: "screenshot"`
    - `toolset_name: "computer"`
  - `ComputerZoomToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: ToolUseCaller`

      Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `input: ComputerZoomInput`

      Take a screenshot of a rectangular region. Region coordinates are in the
      full-screenshot space (not physical display pixels). The crop is scaled up to
      fill the image budget so fine details become legible.

      - `region: array of number`

        (x0, y0, x1, y1): The region to capture.

        minItems: 4, maxItems: 4

    - `name: "zoom"`
    - `toolset_name: "computer"`

### Computer Toolset 20260801

- `ComputerToolset20260801 object`

  The computer toolset: a single `tools[]` entry (carrying no
  `name`) that declares the computer tool family. The model is
  served the family's tool with any members disabled via `configs`
  removed from its schema. Every member is enabled by default, zoom
  included. The single-tool options `display_number` and
  `enable_zoom` are not fields of a toolset entry — it carries only
  `type`, `configs`, and `cache_control`; zoom is controlled
  via `configs.zoom.enabled`.

  - `type: "computer_toolset_20260801"`
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `configs: optional ComputerToolsetConfigs or null`

    Sparse per-member overrides, keyed by member name. Absent, null, and {} are equivalent; a member's defaults apply wherever its key is absent.

    - `type: optional ComputerTypeConfig or null`

      `type`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `cursor_position: optional ComputerCursorPositionConfig or null`

      `cursor_position`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `double_click: optional ComputerDoubleClickConfig or null`

      `double_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `hold_key: optional ComputerHoldKeyConfig or null`

      `hold_key`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `key: optional ComputerKeyConfig or null`

      `key`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `left_click: optional ComputerLeftClickConfig or null`

      `left_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `left_click_drag: optional ComputerLeftClickDragConfig or null`

      `left_click_drag`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `left_mouse_down: optional ComputerLeftMouseDownConfig or null`

      `left_mouse_down`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `left_mouse_up: optional ComputerLeftMouseUpConfig or null`

      `left_mouse_up`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `middle_click: optional ComputerMiddleClickConfig or null`

      `middle_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `mouse_move: optional ComputerMouseMoveConfig or null`

      `mouse_move`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `right_click: optional ComputerRightClickConfig or null`

      `right_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `screenshot: optional ComputerScreenshotConfig or null`

      `screenshot`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `scroll: optional ComputerScrollConfig or null`

      `scroll`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `triple_click: optional ComputerTripleClickConfig or null`

      `triple_click`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `wait: optional ComputerWaitConfig or null`

      `wait`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

    - `zoom: optional ComputerZoomConfig or null`

      `zoom`'s config overrides.

      - `defer_loading: optional boolean or null`

        Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

      - `enabled: optional boolean or null`

        Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Toolset Configs

- `ComputerToolsetConfigs object`

  Per-member configuration for `computer_toolset_20260801`: one
  optional field per member tool, keyed by the member name — the same
  name the member's `tool_use` blocks carry. Every member is an
  accepted key, and a member's defaults apply wherever its key is
  absent. Unknown keys are rejected: the field set is this toolset
  version's complete member set.

  - `type: optional ComputerTypeConfig or null`

    `type`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `cursor_position: optional ComputerCursorPositionConfig or null`

    `cursor_position`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `double_click: optional ComputerDoubleClickConfig or null`

    `double_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `hold_key: optional ComputerHoldKeyConfig or null`

    `hold_key`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `key: optional ComputerKeyConfig or null`

    `key`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `left_click: optional ComputerLeftClickConfig or null`

    `left_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `left_click_drag: optional ComputerLeftClickDragConfig or null`

    `left_click_drag`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `left_mouse_down: optional ComputerLeftMouseDownConfig or null`

    `left_mouse_down`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `left_mouse_up: optional ComputerLeftMouseUpConfig or null`

    `left_mouse_up`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `middle_click: optional ComputerMiddleClickConfig or null`

    `middle_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `mouse_move: optional ComputerMouseMoveConfig or null`

    `mouse_move`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `right_click: optional ComputerRightClickConfig or null`

    `right_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `screenshot: optional ComputerScreenshotConfig or null`

    `screenshot`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `scroll: optional ComputerScrollConfig or null`

    `scroll`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `triple_click: optional ComputerTripleClickConfig or null`

    `triple_click`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `wait: optional ComputerWaitConfig or null`

    `wait`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `zoom: optional ComputerZoomConfig or null`

    `zoom`'s config overrides.

    - `defer_loading: optional boolean or null`

      Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

    - `enabled: optional boolean or null`

      Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Triple Click Config

- `ComputerTripleClickConfig object`

  `triple_click`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Triple Click Input

- `ComputerTripleClickInput object`

  Triple-click the left mouse button at the specified (x, y) pixel coordinate, or
  the current cursor position if `coordinate` is omitted.

  - `coordinate: optional array of number or null`

    (x, y): x pixels from the left edge, y pixels from the top edge.

    minItems: 2, maxItems: 2

  - `text: optional string or null`

    Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

### Computer Triple Click Tool Use Block

- `ComputerTripleClickToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: ComputerTripleClickInput`

    Triple-click the left mouse button at the specified (x, y) pixel coordinate, or
    the current cursor position if `coordinate` is omitted.

    - `coordinate: optional array of number or null`

      (x, y): x pixels from the left edge, y pixels from the top edge.

      minItems: 2, maxItems: 2

    - `text: optional string or null`

      Optional key combination to hold down during this action (e.g. "ctrl", "shift", "ctrl+shift").

  - `name: "triple_click"`
  - `toolset_name: "computer"`

### Computer Type Config

- `ComputerTypeConfig object`

  `type`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Type Input

- `ComputerTypeInput object`

  Type a string of text on the keyboard.

  - `text: string`

    The text to type.

### Computer Type Tool Use Block

- `ComputerTypeToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: ComputerTypeInput`

    Type a string of text on the keyboard.

    - `text: string`

      The text to type.

  - `name: "type"`
  - `toolset_name: "computer"`

### Computer Wait Config

- `ComputerWaitConfig object`

  `wait`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Wait Input

- `ComputerWaitInput object`

  Wait for a specified duration.

  - `duration: number`

    Duration to wait, in seconds.

    maximum: 300

### Computer Wait Tool Use Block

- `ComputerWaitToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: ComputerWaitInput`

    Wait for a specified duration.

    - `duration: number`

      Duration to wait, in seconds.

      maximum: 300

  - `name: "wait"`
  - `toolset_name: "computer"`

### Computer Zoom Config

- `ComputerZoomConfig object`

  `zoom`'s config overrides.

  - `defer_loading: optional boolean or null`

    Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

  - `enabled: optional boolean or null`

    Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

### Computer Zoom Input

- `ComputerZoomInput object`

  Take a screenshot of a rectangular region. Region coordinates are in the
  full-screenshot space (not physical display pixels). The crop is scaled up to
  fill the image budget so fine details become legible.

  - `region: array of number`

    (x0, y0, x1, y1): The region to capture.

    minItems: 4, maxItems: 4

### Computer Zoom Tool Use Block

- `ComputerZoomToolUseBlock object`
  - `type: "tool_use"`

    default: tool_use

  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `caller: ToolUseCaller`

    Which party invoked the tool call: the model directly, or a server tool on its behalf.

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: ComputerZoomInput`

    Take a screenshot of a rectangular region. Region coordinates are in the
    full-screenshot space (not physical display pixels). The crop is scaled up to
    fill the image budget so fine details become legible.

    - `region: array of number`

      (x0, y0, x1, y1): The region to capture.

      minItems: 4, maxItems: 4

  - `name: "zoom"`
  - `toolset_name: "computer"`

### Container

- `Container object`

  Information about the container used in the request (for the code execution tool)

  - `id: string`

    Identifier for the container used in this request

  - `expires_at: string`

    The time at which the container will expire.

    format: date-time

  - `skills: array of ContainerSkill or null`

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

### Container Params

- `ContainerParams object`

  Container parameters with skills to be loaded.

  - `id: optional string or null`

    Container id

  - `skills: optional array of SkillParams or null`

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

### Container Skill

- `ContainerSkill object`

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

### Container Upload Block

- `ContainerUploadBlock object`

  Response model for a file uploaded to the container.

  - `type: "container_upload"`

    default: container_upload

  - `file_id: string`

### Container Upload Block Param

- `ContainerUploadBlockParam object`

  A content block that represents a file to be uploaded to the container
  Files uploaded via this block will be available in the container's input directory.

  - `type: "container_upload"`
  - `file_id: string`
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`

### Content Block

- `ContentBlock = TextBlock or ThinkingBlock or RedactedThinkingBlock or 9 more`
  - `TextBlock object`
    - `type: "text"`

      default: text

    - `citations: array of TextCitation or null`

      Citations supporting the text block.

      The type of citation returned will depend on the type of document being cited. Citing a PDF results in `page_location`, plain text results in `char_location`, and content document results in `content_block_location`.

      - `CitationCharLocation object`, described above
      - `CitationPageLocation object`, described above
      - `CitationContentBlockLocation object`, described above
      - `CitationsWebSearchResultLocation object`, described above
      - `CitationsSearchResultLocation object`, described above
    - `text: string`
  - `ThinkingBlock object`
    - `type: "thinking"`

      default: thinking

    - `signature: string`

      A value used to verify that this thinking block was generated by Claude when it is passed back to the API.

      This is an opaque field and should not be interpreted or parsed. When passing thinking blocks back to the API (required when using tools with extended thinking), pass them back exactly as received, with this field intact.

      See [extended thinking](../api-guides/build-with-claude/extended-thinking.md) for details.

    - `thinking: string`

      The text of Claude's thinking process for this block.

  - `RedactedThinkingBlock object`
    - `type: "redacted_thinking"`

      default: redacted_thinking

    - `data: string`

      The contents of this redacted thinking block, returned when portions of the model's thinking were safety-redacted. This field is opaque and encrypted, with no readable content.

      Pass `redacted_thinking` blocks back to the API unchanged when continuing a multi-turn conversation.

      See [extended thinking](../api-guides/build-with-claude/extended-thinking.md#redacted-thinking-blocks) for details.

  - `ToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: DirectCaller or ServerToolCaller or ServerToolCaller20260120`

      default: {"type":"direct"}

      - `DirectCaller object`

        Tool invocation directly from the model.

        - `type: "direct"`
      - `ServerToolCaller object`

        Tool invocation generated by a server-side tool.

        - `type: "code_execution_20250825"`
        - `tool_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

      - `ServerToolCaller20260120 object`
        - `type: "code_execution_20260120"`
        - `tool_id: string`

          pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `input: map[unknown]`
    - `name: string`

      minLength: 1

    - `toolset_name: optional string or null`

      For a toolset member tool_use, the toolset family.

      minLength: 1, maxLength: 64, pattern: `^[a-zA-Z0-9_-]+$`

  - `ServerToolUseBlock object`
    - `type: "server_tool_use"`

      default: server_tool_use

    - `id: string`

      pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `caller: DirectCaller or ServerToolCaller or ServerToolCaller20260120`

      default: {"type":"direct"}

      - `DirectCaller object`

        Tool invocation directly from the model.

      - `ServerToolCaller object`

        Tool invocation generated by a server-side tool.

      - `ServerToolCaller20260120 object`
    - `input: map[unknown]`
    - `name: "web_search" or "web_fetch" or "code_execution" or 4 more`
      - `"web_search"`
      - `"web_fetch"`
      - `"code_execution"`
      - `"bash_code_execution"`
      - `"text_editor_code_execution"`
      - `"tool_search_tool_regex"`
      - `"tool_search_tool_bm25"`
  - `WebSearchToolResultBlock object`
    - `type: "web_search_tool_result"`

      default: web_search_tool_result

    - `caller: DirectCaller or ServerToolCaller or ServerToolCaller20260120`

      default: {"type":"direct"}

      - `DirectCaller object`

        Tool invocation directly from the model.

      - `ServerToolCaller object`

        Tool invocation generated by a server-side tool.

      - `ServerToolCaller20260120 object`
    - `content: WebSearchToolResultBlockContent`
      - `WebSearchToolResultErrorObject object`
        - `type: "web_search_tool_result_error"`

          default: web_search_tool_result_error

        - `error_code: WebSearchToolResultErrorCode`
          - `"invalid_tool_input"`
          - `"unavailable"`
          - `"max_uses_exceeded"`
          - `"too_many_requests"`
          - `"query_too_long"`
          - `"request_too_large"`
      - `array of WebSearchResultBlock`
        - `type: "web_search_result"`

          default: web_search_result

        - `encrypted_content: string`
        - `page_age: string or null`
        - `title: string`
        - `url: string`
    - `tool_use_id: string`

      pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `WebFetchToolResultBlock object`
    - `type: "web_fetch_tool_result"`

      default: web_fetch_tool_result

    - `caller: DirectCaller or ServerToolCaller or ServerToolCaller20260120`

      default: {"type":"direct"}

      - `DirectCaller object`

        Tool invocation directly from the model.

      - `ServerToolCaller object`

        Tool invocation generated by a server-side tool.

      - `ServerToolCaller20260120 object`
    - `content: WebFetchToolResultErrorBlock or WebFetchBlock`
      - `WebFetchToolResultErrorBlock object`
        - `type: "web_fetch_tool_result_error"`

          default: web_fetch_tool_result_error

        - `error_code: WebFetchToolResultErrorCode`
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
      - `WebFetchBlock object`
        - `type: "web_fetch_result"`

          default: web_fetch_result

        - `content: DocumentBlock`
          - `type: "document"`

            default: document

          - `citations: CitationsConfig or null`

            Citation configuration for the document

            - `enabled: boolean`

              default: false

          - `source: Base64PDFSource or PlainTextSource`
            - `Base64PDFSource object`
              - `type: "base64"`
              - `data: string`

                format: byte

              - `media_type: "application/pdf"`
            - `PlainTextSource object`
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

  - `CodeExecutionToolResultBlock object`, described above
  - `BashCodeExecutionToolResultBlock object`, described above
  - `TextEditorCodeExecutionToolResultBlock object`
    - `type: "text_editor_code_execution_tool_result"`

      default: text_editor_code_execution_tool_result

    - `content: TextEditorCodeExecutionToolResultErrorObject or TextEditorCodeExecutionViewResultBlock or TextEditorCodeExecutionCreateResultBlock or TextEditorCodeExecutionStrReplaceResultBlock`
      - `TextEditorCodeExecutionToolResultErrorObject object`
        - `type: "text_editor_code_execution_tool_result_error"`

          default: text_editor_code_execution_tool_result_error

        - `error_code: TextEditorCodeExecutionToolResultErrorCode`
          - `"invalid_tool_input"`
          - `"unavailable"`
          - `"too_many_requests"`
          - `"execution_time_exceeded"`
          - `"file_not_found"`
        - `error_message: string or null`
      - `TextEditorCodeExecutionViewResultBlock object`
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
      - `TextEditorCodeExecutionCreateResultBlock object`
        - `type: "text_editor_code_execution_create_result"`

          default: text_editor_code_execution_create_result

        - `is_file_update: boolean`
      - `TextEditorCodeExecutionStrReplaceResultBlock object`
        - `type: "text_editor_code_execution_str_replace_result"`

          default: text_editor_code_execution_str_replace_result

        - `lines: array of string or null`
        - `new_lines: number or null`
        - `new_start: number or null`
        - `old_lines: number or null`
        - `old_start: number or null`
    - `tool_use_id: string`

      pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `ToolSearchToolResultBlock object`
    - `type: "tool_search_tool_result"`

      default: tool_search_tool_result

    - `content: ToolSearchToolResultErrorObject or ToolSearchToolSearchResultBlock`
      - `ToolSearchToolResultErrorObject object`
        - `type: "tool_search_tool_result_error"`

          default: tool_search_tool_result_error

        - `error_code: ToolSearchToolResultErrorCode`
          - `"invalid_tool_input"`
          - `"unavailable"`
          - `"too_many_requests"`
          - `"execution_time_exceeded"`
        - `error_message: string or null`
      - `ToolSearchToolSearchResultBlock object`
        - `type: "tool_search_tool_search_result"`

          default: tool_search_tool_search_result

        - `tool_references: array of ToolReferenceBlock`
          - `type: "tool_reference"`

            default: tool_reference

          - `tool_name: string`

            minLength: 1, maxLength: 256, pattern: `^[a-zA-Z0-9_-]{1,256}$`

    - `tool_use_id: string`

      pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `ContainerUploadBlock object`

    Response model for a file uploaded to the container.

    - `type: "container_upload"`

      default: container_upload

    - `file_id: string`

### Content Block Param

- `ContentBlockParam = TextBlockParam or ImageBlockParam or DocumentBlockParam or 13 more`
  - `TextBlockParam object`, described above
  - `ImageBlockParam object`, described above
  - `DocumentBlockParam object`, described above
  - `SearchResultBlockParam object`, described above
  - `ThinkingBlockParam object`, described above
  - `RedactedThinkingBlockParam object`
    - `type: "redacted_thinking"`
    - `data: string`

      The `data` value of this redacted thinking block, exactly as returned by the API in a previous response. Opaque and encrypted; pass it back unchanged.

  - `ToolUseBlockParam object`, described above
  - `ToolResultBlockParam object`, described above
  - `ServerToolUseBlockParam object`, described above
  - `WebSearchToolResultBlockParam object`, described above
  - `WebFetchToolResultBlockParam object`, described above
  - `CodeExecutionToolResultBlockParam object`, described above
  - `BashCodeExecutionToolResultBlockParam object`, described above
  - `TextEditorCodeExecutionToolResultBlockParam object`, described above
  - `ToolSearchToolResultBlockParam object`, described above
  - `ContainerUploadBlockParam object`, described above

### Content Block Source

- `ContentBlockSource object`
  - `type: "content"`
  - `content: string or array of ContentBlockSourceContent`
    - `string`
    - `ContentBlockSourceContent = array of ContentBlockSourceContent`
      - `TextBlockParam object`, described above
      - `ImageBlockParam object`, described above

### Content Block Source Content

- `ContentBlockSourceContent = TextBlockParam or ImageBlockParam`, described above

### Diagnostics

- `Diagnostics object`

  Request-level diagnostics: why the prompt cache could not fully reuse
  the prefix of the request named by `diagnostics.previous_message_id`.

  - `cache_miss_reason: CacheMissReason or null`

    Explains why the prompt cache could not fully reuse the prefix from the request identified by `diagnostics.previous_message_id`. `null` means diagnosis is still pending — the response was serialized before the background comparison completed.

    - `CacheMissModelChanged object`, described above
    - `CacheMissSystemChanged object`, described above
    - `CacheMissToolsChanged object`, described above
    - `CacheMissMessagesChanged object`, described above
    - `CacheMissPreviousMessageNotFound object`, described above
    - `CacheMissUnavailable object`, described above

### Diagnostics Param

- `DiagnosticsParam object`

  Request-level diagnostics. Currently carries the previous response
  id for prompt-cache divergence reporting.

  - `previous_message_id: optional string or null`

    The `id` (`msg_...`) from this client's previous /v1/messages response. The server compares that request's prompt fingerprint against this one and returns `diagnostics.cache_miss_reason` when the prompt-cache prefix could not be reused. Pass `null` on the first turn to opt in without a prior message to compare.

    maxLength: 256

### Direct Caller

- `DirectCaller object`

  Tool invocation directly from the model.

  - `type: "direct"`

### Document Block

- `DocumentBlock object`
  - `type: "document"`

    default: document

  - `citations: CitationsConfig or null`

    Citation configuration for the document

    - `enabled: boolean`

      default: false

  - `source: Base64PDFSource or PlainTextSource`
    - `Base64PDFSource object`
      - `type: "base64"`
      - `data: string`

        format: byte

      - `media_type: "application/pdf"`
    - `PlainTextSource object`
      - `type: "text"`
      - `data: string`
      - `media_type: "text/plain"`
  - `title: string or null`

    The title of the document

### Document Block Param

- `DocumentBlockParam object`
  - `type: "document"`
  - `source: Base64PDFSource or PlainTextSource or ContentBlockSource or 2 more`
    - `Base64PDFSource object`
      - `type: "base64"`
      - `data: string`

        format: byte

      - `media_type: "application/pdf"`
    - `PlainTextSource object`
      - `type: "text"`
      - `data: string`
      - `media_type: "text/plain"`
    - `ContentBlockSource object`, described above
    - `URLPDFSource object`
      - `type: "url"`
      - `url: string`
    - `FileDocumentSource object`
      - `type: "file"`
      - `file_id: string`
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

  - `citations: optional CitationsConfigParam or null`
    - `enabled: optional boolean`
  - `context: optional string or null`

    minLength: 1

  - `title: optional string or null`

    minLength: 1, maxLength: 500

### Document Text Limit Exceeded Error Details

- `DocumentTextLimitExceededErrorDetails object`
  - `error_code: "document_text_limit_exceeded"`

### Encrypted Code Execution Result Block

- `EncryptedCodeExecutionResultBlock object`, described above

### Encrypted Code Execution Result Block Param

- `EncryptedCodeExecutionResultBlockParam object`, described above

### File Document Source

- `FileDocumentSource object`
  - `type: "file"`
  - `file_id: string`

### File Image Source

- `FileImageSource object`
  - `type: "file"`
  - `file_id: string`

### Image Block Param

- `ImageBlockParam object`
  - `type: "image"`
  - `source: Base64ImageSource or URLImageSource or FileImageSource`
    - `Base64ImageSource object`, described above
    - `URLImageSource object`
      - `type: "url"`
      - `url: string`
    - `FileImageSource object`
      - `type: "file"`
      - `file_id: string`
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `transformations: optional ImageTransformationsParam or null`

    Configures the transformations the server applies to this image before the model observes it. Each key names a condition the server transforms images for; its value selects the transformation applied. Omitted keys keep their default behavior, and an empty object is equivalent to omitting the field.

    - `oversized_image: optional "downsize" or "error"`

      What the server does when this image exceeds the model's maximum image size. `"downsize"` (the default) scales the image down to fit, which changes the dimensions the model observes without telling you. `"error"` instead rejects the request with a 400 error naming the image's dimensions and the largest dimensions that fit, so you can scale the image deliberately — your image is never silently scaled down.

      - `"downsize"`
      - `"error"`

### Image Dimensions Too Large Error Details

- `ImageDimensionsTooLargeErrorDetails object`
  - `error_code: "image_dimensions_too_large"`
  - `max_side_length_pixels: number`

    The limit the images exceeded: the largest width or height, in pixels, that an image on this request may have.

  - `paths: array of string`

    The position of every image over the limit, in the order you sent them, nested blocks included, such as `messages.0.content.1`, or `messages.0.content.1.content.0` for an image in a `tool_result` block.

### Image Transformations Param

- `ImageTransformationsParam object`

  Configures the transformations the server applies to this image before the model observes it. Each key names a condition the server transforms images for; its value selects the transformation applied. Omitted keys keep their default behavior, and an empty object is equivalent to omitting the field.

  - `oversized_image: optional "downsize" or "error"`

    What the server does when this image exceeds the model's maximum image size. `"downsize"` (the default) scales the image down to fit, which changes the dimensions the model observes without telling you. `"error"` instead rejects the request with a 400 error naming the image's dimensions and the largest dimensions that fit, so you can scale the image deliberately — your image is never silently scaled down.

    - `"downsize"`
    - `"error"`

### Input JSON Delta

- `InputJSONDelta object`
  - `type: "input_json_delta"`

    default: input_json_delta

  - `partial_json: string`

### JSON Output Format

- `JSONOutputFormat object`
  - `type: "json_schema"`
  - `schema: map[unknown]`

    The JSON schema of the format

### Media Download Failed Error Details

- `MediaDownloadFailedErrorDetails object`
  - `error_code: "media_download_failed"`
  - `paths: array of string`

    The position of every image or document block you sent that failed with this code, in the order you sent them, nested blocks included, such as `messages.0.content.1`, or `messages.0.content.1.content.0` for a block in a `tool_result` block.

### Media Processing Failed Error Details

- `MediaProcessingFailedErrorDetails object`
  - `error_code: "media_processing_failed"`
  - `paths: array of string`

    The position of every image or document block you sent that failed with this code, in the order you sent them, nested blocks included, such as `messages.0.content.1`, or `messages.0.content.1.content.0` for a block in a `tool_result` block.

### Memory Tool 20250818

- `MemoryTool20250818 object`
  - `type: "memory_20250818"`
  - `name: "memory"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `input_examples: optional array of map[unknown]`
  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Message

- `Message object`
  - `type: "message"`

    Object type.

    For Messages, this is always `"message"`.

    default: message

  - `id: string`

    Unique object identifier.

    The format and length of IDs may change over time.

  - `container: Container or null`

    Information about the container used in this request.

    This will be non-null if a container tool (e.g. code execution) was used.

    - `id: string`

      Identifier for the container used in this request

    - `expires_at: string`

      The time at which the container will expire.

      format: date-time

    - `skills: array of ContainerSkill or null`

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

  - `content: array of ContentBlock`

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

    - `TextBlock object`, described above
    - `ThinkingBlock object`, described above
    - `RedactedThinkingBlock object`, described above
    - `ToolUseBlock object`, described above
    - `ServerToolUseBlock object`, described above
    - `WebSearchToolResultBlock object`, described above
    - `WebFetchToolResultBlock object`, described above
    - `CodeExecutionToolResultBlock object`, described above
    - `BashCodeExecutionToolResultBlock object`, described above
    - `TextEditorCodeExecutionToolResultBlock object`, described above
    - `ToolSearchToolResultBlock object`, described above
    - `ContainerUploadBlock object`

      Response model for a file uploaded to the container.

      - `type: "container_upload"`

        default: container_upload

      - `file_id: string`
  - `diagnostics: Diagnostics or null`

    Request-level diagnostics. `null` when the request did not supply `diagnostics`, or when it did and no prompt-cache divergence was detected.

    - `cache_miss_reason: CacheMissReason or null`

      Explains why the prompt cache could not fully reuse the prefix from the request identified by `diagnostics.previous_message_id`. `null` means diagnosis is still pending — the response was serialized before the background comparison completed.

      - `CacheMissModelChanged object`, described above
      - `CacheMissSystemChanged object`, described above
      - `CacheMissToolsChanged object`, described above
      - `CacheMissMessagesChanged object`, described above
      - `CacheMissPreviousMessageNotFound object`, described above
      - `CacheMissUnavailable object`, described above
  - `model: Model`

    The model that will complete your prompt.

    See [models](../api-guides/models/overview.md) for additional details and options.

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
  - `role: "assistant"`

    Conversational role of the generated message.

    This will always be `"assistant"`.

    default: assistant

  - `stop_details: RefusalStopDetails or null`

    Structured information about why model output stopped.

    This is `null` when the `stop_reason` has no additional detail to report.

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

        The request asks the model to reproduce its internal reasoning in the response text. To get reasoning in a structured form instead, use [adaptive thinking](../api-guides/build-with-claude/thinking/adaptive.md).

      - `"general_harms"`

        The request could be related to an area that was determined as harmful. Benign work might sometimes trigger this category.

      - `"cryptanalysis"`

        The request could help with research aimed at breaking widely used cryptography deployed in real-world systems, including legacy or deprecated schemes, or at solving the math problems that this cryptography relies on. Benign math and cybersecurity work can also trigger this category.

    - `explanation: string or null`

      Human-readable explanation of the refusal.

      This text is not guaranteed to be stable. `null` when no explanation is available for the category.

  - `stop_reason: StopReason or null`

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
    - `"refusal"`
    - `"model_context_window_exceeded"`
    - `"schema_enforcement_failed"`
  - `stop_sequence: string or null`

    Which custom stop sequence was generated, if any.

    This value will be a non-null string if one of your custom stop sequences was generated.

  - `usage: Usage`

    Billing and rate-limit usage.

    Anthropic's API bills and rate-limits by token counts, as tokens represent the underlying cost to our systems.

    Under the hood, the API transforms requests into a format suitable for the model. The model's output then goes through a parsing stage before becoming an API response. As a result, the token counts in `usage` will not match one-to-one with the exact visible content of an API request or response.

    For example, `output_tokens` will be non-zero, even for an empty string response from Claude.

    Total input tokens in a request is the summation of `input_tokens`, `cache_creation_input_tokens`, and `cache_read_input_tokens`.

    - `cache_creation: CacheCreation or null`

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

    - `inference_geo: string or null`

      The geographic region where inference was performed for this request.

    - `input_tokens: number`

      The number of input tokens which were used.

      minimum: 0

    - `output_tokens: number`

      The number of output tokens which were used.

      minimum: 0

    - `output_tokens_details: OutputTokensDetails or null`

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

    - `server_tool_use: ServerToolUsage or null`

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

### Message Content Param

- `MessageContentParam = string or array of ContentBlockParam`
  - `string`
  - `array of ContentBlockParam`
    - `TextBlockParam object`, described above
    - `ImageBlockParam object`, described above
    - `DocumentBlockParam object`, described above
    - `SearchResultBlockParam object`, described above
    - `ThinkingBlockParam object`, described above
    - `RedactedThinkingBlockParam object`
      - `type: "redacted_thinking"`
      - `data: string`

        The `data` value of this redacted thinking block, exactly as returned by the API in a previous response. Opaque and encrypted; pass it back unchanged.

    - `ToolUseBlockParam object`, described above
    - `ToolResultBlockParam object`, described above
    - `ServerToolUseBlockParam object`, described above
    - `WebSearchToolResultBlockParam object`, described above
    - `WebFetchToolResultBlockParam object`, described above
    - `CodeExecutionToolResultBlockParam object`, described above
    - `BashCodeExecutionToolResultBlockParam object`, described above
    - `TextEditorCodeExecutionToolResultBlockParam object`, described above
    - `ToolSearchToolResultBlockParam object`, described above
    - `ContainerUploadBlockParam object`, described above

### Message Count Tokens Tool

- `MessageCountTokensTool = Tool or ToolBash20250124 or CodeExecutionTool20250522 or 19 more`
  - `Tool object`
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
    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

      - `type: "ephemeral"`
      - `ttl: optional "5m" or "1h"`

        The time-to-live for the cache control breakpoint.

        This may be one the following values:

        - `5m`: 5 minutes
        - `1h`: 1 hour

        Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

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

  - `ToolBash20250124 object`
    - `type: "bash_20250124"`
    - `name: "bash"`

      Name of the tool.

      This is how the tool will be called by the model and in `tool_use` blocks.

    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
      - `"direct"`
      - `"code_execution_20250825"`
      - `"code_execution_20260120"`
      - `"code_execution_20260521"`
    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `defer_loading: optional boolean`

      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

    - `input_examples: optional array of map[unknown]`
    - `strict: optional boolean`

      When true, guarantees schema validation on tool names and inputs

  - `CodeExecutionTool20250522 object`
    - `type: "code_execution_20250522"`
    - `name: "code_execution"`

      Name of the tool.

      This is how the tool will be called by the model and in `tool_use` blocks.

    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
      - `"direct"`
      - `"code_execution_20250825"`
      - `"code_execution_20260120"`
      - `"code_execution_20260521"`
    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `defer_loading: optional boolean`

      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

    - `strict: optional boolean`

      When true, guarantees schema validation on tool names and inputs

  - `CodeExecutionTool20250825 object`
    - `type: "code_execution_20250825"`
    - `name: "code_execution"`

      Name of the tool.

      This is how the tool will be called by the model and in `tool_use` blocks.

    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
      - `"direct"`
      - `"code_execution_20250825"`
      - `"code_execution_20260120"`
      - `"code_execution_20260521"`
    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `defer_loading: optional boolean`

      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

    - `strict: optional boolean`

      When true, guarantees schema validation on tool names and inputs

  - `CodeExecutionTool20260120 object`

    A `tools` entry for the code execution tool, version `code_execution_20260120`. It adds REPL state persistence to version `code_execution_20250825`.

    REPL state persistence applies with programmatic tool calling. With it, the Python interpreter state, such as variable bindings, persists across requests that reuse the container.

    See the [code execution tool guide](../api-guides/agents-and-tools/tool-use/code-execution-tool.md#tool-versions) to learn what each tool version adds.

    - `type: "code_execution_20260120"`
    - `name: "code_execution"`

      Name of the tool.

      This is how the tool will be called by the model and in `tool_use` blocks.

    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
      - `"direct"`
      - `"code_execution_20250825"`
      - `"code_execution_20260120"`
      - `"code_execution_20260521"`
    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `defer_loading: optional boolean`

      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

    - `strict: optional boolean`

      When true, guarantees schema validation on tool names and inputs

  - `CodeExecutionTool20260521 object`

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
    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `defer_loading: optional boolean`

      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

    - `strict: optional boolean`

      When true, guarantees schema validation on tool names and inputs

  - `BrowserToolset20260801 object`

    The browser toolset: a single `tools[]` entry (carrying no
    `name`) that declares the browser tool family. The model is served
    the family's tool with any members disabled via `configs` removed
    from its schema.

    - `type: "browser_toolset_20260801"`
    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `configs: optional BrowserToolsetConfigs or null`

      Sparse per-member overrides, keyed by member name. Absent, null, and {} are equivalent; a member's defaults apply wherever its key is absent.

      - `type: optional BrowserTypeConfig or null`

        `type`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `close_tab: optional BrowserCloseTabConfig or null`

        `close_tab`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `double_click: optional BrowserDoubleClickConfig or null`

        `double_click`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `file_upload: optional BrowserFileUploadConfig or null`

        `file_upload`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `find: optional BrowserFindConfig or null`

        `find`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `form_input: optional BrowserFormInputConfig or null`

        `form_input`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `get_page_text: optional BrowserGetPageTextConfig or null`

        `get_page_text`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `hold_key: optional BrowserHoldKeyConfig or null`

        `hold_key`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `hover: optional BrowserHoverConfig or null`

        `hover`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `javascript_exec: optional BrowserJavaScriptExecConfig or null`

        `javascript_exec`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `key: optional BrowserKeyConfig or null`

        `key`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `left_click: optional BrowserLeftClickConfig or null`

        `left_click`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `left_click_drag: optional BrowserLeftClickDragConfig or null`

        `left_click_drag`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `left_mouse_down: optional BrowserLeftMouseDownConfig or null`

        `left_mouse_down`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `left_mouse_up: optional BrowserLeftMouseUpConfig or null`

        `left_mouse_up`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `list_tabs: optional BrowserListTabsConfig or null`

        `list_tabs`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `middle_click: optional BrowserMiddleClickConfig or null`

        `middle_click`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `mouse_move: optional BrowserMouseMoveConfig or null`

        `mouse_move`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `navigate: optional BrowserNavigateConfig or null`

        `navigate`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `new_tab: optional BrowserNewTabConfig or null`

        `new_tab`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `read_console: optional BrowserReadConsoleConfig or null`

        `read_console`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `read_network: optional BrowserReadNetworkConfig or null`

        `read_network`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `read_page: optional BrowserReadPageConfig or null`

        `read_page`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `right_click: optional BrowserRightClickConfig or null`

        `right_click`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `screenshot: optional BrowserScreenshotConfig or null`

        `screenshot`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `scroll: optional BrowserScrollConfig or null`

        `scroll`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `scroll_to: optional BrowserScrollToConfig or null`

        `scroll_to`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `switch_tab: optional BrowserSwitchTabConfig or null`

        `switch_tab`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `triple_click: optional BrowserTripleClickConfig or null`

        `triple_click`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `wait: optional BrowserWaitConfig or null`

        `wait`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `zoom: optional BrowserZoomConfig or null`

        `zoom`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `MemoryTool20250818 object`
    - `type: "memory_20250818"`
    - `name: "memory"`

      Name of the tool.

      This is how the tool will be called by the model and in `tool_use` blocks.

    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
      - `"direct"`
      - `"code_execution_20250825"`
      - `"code_execution_20260120"`
      - `"code_execution_20260521"`
    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `defer_loading: optional boolean`

      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

    - `input_examples: optional array of map[unknown]`
    - `strict: optional boolean`

      When true, guarantees schema validation on tool names and inputs

  - `ComputerToolset20260801 object`

    The computer toolset: a single `tools[]` entry (carrying no
    `name`) that declares the computer tool family. The model is
    served the family's tool with any members disabled via `configs`
    removed from its schema. Every member is enabled by default, zoom
    included. The single-tool options `display_number` and
    `enable_zoom` are not fields of a toolset entry — it carries only
    `type`, `configs`, and `cache_control`; zoom is controlled
    via `configs.zoom.enabled`.

    - `type: "computer_toolset_20260801"`
    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `configs: optional ComputerToolsetConfigs or null`

      Sparse per-member overrides, keyed by member name. Absent, null, and {} are equivalent; a member's defaults apply wherever its key is absent.

      - `type: optional ComputerTypeConfig or null`

        `type`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `cursor_position: optional ComputerCursorPositionConfig or null`

        `cursor_position`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `double_click: optional ComputerDoubleClickConfig or null`

        `double_click`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `hold_key: optional ComputerHoldKeyConfig or null`

        `hold_key`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `key: optional ComputerKeyConfig or null`

        `key`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `left_click: optional ComputerLeftClickConfig or null`

        `left_click`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `left_click_drag: optional ComputerLeftClickDragConfig or null`

        `left_click_drag`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `left_mouse_down: optional ComputerLeftMouseDownConfig or null`

        `left_mouse_down`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `left_mouse_up: optional ComputerLeftMouseUpConfig or null`

        `left_mouse_up`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `middle_click: optional ComputerMiddleClickConfig or null`

        `middle_click`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `mouse_move: optional ComputerMouseMoveConfig or null`

        `mouse_move`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `right_click: optional ComputerRightClickConfig or null`

        `right_click`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `screenshot: optional ComputerScreenshotConfig or null`

        `screenshot`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `scroll: optional ComputerScrollConfig or null`

        `scroll`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `triple_click: optional ComputerTripleClickConfig or null`

        `triple_click`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `wait: optional ComputerWaitConfig or null`

        `wait`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

      - `zoom: optional ComputerZoomConfig or null`

        `zoom`'s config overrides.

        - `defer_loading: optional boolean or null`

          Defer loading for this member. Must resolve to the same value on every enabled member of the toolset.

        - `enabled: optional boolean or null`

          Whether this member is offered to the model. Default is per member, per the toolset's documentation. A member whose enabled resolves false is withheld from the served schema.

  - `ToolTextEditor20250124 object`
    - `type: "text_editor_20250124"`
    - `name: "str_replace_editor"`

      Name of the tool.

      This is how the tool will be called by the model and in `tool_use` blocks.

    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
      - `"direct"`
      - `"code_execution_20250825"`
      - `"code_execution_20260120"`
      - `"code_execution_20260521"`
    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `defer_loading: optional boolean`

      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

    - `input_examples: optional array of map[unknown]`
    - `strict: optional boolean`

      When true, guarantees schema validation on tool names and inputs

  - `ToolTextEditor20250429 object`
    - `type: "text_editor_20250429"`
    - `name: "str_replace_based_edit_tool"`

      Name of the tool.

      This is how the tool will be called by the model and in `tool_use` blocks.

    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
      - `"direct"`
      - `"code_execution_20250825"`
      - `"code_execution_20260120"`
      - `"code_execution_20260521"`
    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `defer_loading: optional boolean`

      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

    - `input_examples: optional array of map[unknown]`
    - `strict: optional boolean`

      When true, guarantees schema validation on tool names and inputs

  - `ToolTextEditor20250728 object`
    - `type: "text_editor_20250728"`
    - `name: "str_replace_based_edit_tool"`

      Name of the tool.

      This is how the tool will be called by the model and in `tool_use` blocks.

    - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
      - `"direct"`
      - `"code_execution_20250825"`
      - `"code_execution_20260120"`
      - `"code_execution_20260521"`
    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `defer_loading: optional boolean`

      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

    - `input_examples: optional array of map[unknown]`
    - `max_characters: optional number or null`

      Maximum number of characters to display when viewing a file. If not specified, defaults to displaying the full file.

      minimum: 1

    - `strict: optional boolean`

      When true, guarantees schema validation on tool names and inputs

  - `WebSearchTool20250305 object`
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

    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `defer_loading: optional boolean`

      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

    - `max_uses: optional number or null`

      Maximum number of times the tool can be used in the API request.

      minimum: 1

    - `strict: optional boolean`

      When true, guarantees schema validation on tool names and inputs

    - `user_location: optional UserLocation or null`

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

  - `WebFetchTool20250910 object`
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

    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `citations: optional CitationsConfigParam or null`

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

    - `url_sources: optional WebFetchURLSources or null`

      Which sources contribute to the set of URLs the tool may fetch. Omitted means every source.

      - `client_tool_results: optional WebFetchURLSourceAll or WebFetchURLSourceNone or WebFetchURLSourceOnly or WebFetchURLSourceExcept`

        Which client tools' results contribute fetchable URLs: "all", "none", or an only or except list of client tool names from tools[].

        - `WebFetchURLSourceAll object`

          The `url_sources` variant under which a source contributes in
          full: every result of the tool filter's source, or all user input.

          - `type: "all"`
        - `WebFetchURLSourceNone object`

          The `url_sources` variant under which a source contributes nothing:
          no result of the tool filter's source, or no user input.

          - `type: "none"`
        - `WebFetchURLSourceOnly object`

          The tool filter variant under which only the named tools' results
          contribute.

          - `type: "only"`
          - `tools: array of WebFetchURLSourceToolReference`
            - `type: "tool_reference"`
            - `name: string`
        - `WebFetchURLSourceExcept object`

          The tool filter variant under which every result but the named
          tools' contributes.

          - `type: "except"`
          - `tools: array of WebFetchURLSourceToolReference`
            - `type: "tool_reference"`
            - `name: string`
      - `server_tool_results: optional WebFetchURLSourceAll or WebFetchURLSourceNone or WebFetchURLSourceOnly or WebFetchURLSourceExcept`

        Which server tools' results contribute fetchable URLs: "all", "none", or an only or except list of server tool names from tools[]; only web_search and web_fetch results ever contribute.

        - `WebFetchURLSourceAll object`

          The `url_sources` variant under which a source contributes in
          full: every result of the tool filter's source, or all user input.

        - `WebFetchURLSourceNone object`

          The `url_sources` variant under which a source contributes nothing:
          no result of the tool filter's source, or no user input.

        - `WebFetchURLSourceOnly object`

          The tool filter variant under which only the named tools' results
          contribute.

        - `WebFetchURLSourceExcept object`

          The tool filter variant under which every result but the named
          tools' contributes.

      - `user_input: optional WebFetchURLSourceAll or WebFetchURLSourceNone`

        Whether URLs in user messages are fetchable: "all" or "none".

        - `WebFetchURLSourceAll object`

          The `url_sources` variant under which a source contributes in
          full: every result of the tool filter's source, or all user input.

        - `WebFetchURLSourceNone object`

          The `url_sources` variant under which a source contributes nothing:
          no result of the tool filter's source, or no user input.

  - `WebSearchTool20260209 object`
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

    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `defer_loading: optional boolean`

      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

    - `max_uses: optional number or null`

      Maximum number of times the tool can be used in the API request.

      minimum: 1

    - `strict: optional boolean`

      When true, guarantees schema validation on tool names and inputs

    - `user_location: optional UserLocation or null`

      Parameters for the user's location. Used to provide more relevant search results.

  - `WebFetchTool20260209 object`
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

    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `citations: optional CitationsConfigParam or null`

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

    - `url_sources: optional WebFetchURLSources or null`

      Which sources contribute to the set of URLs the tool may fetch. Omitted means every source.

  - `WebFetchTool20260309 object`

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

    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `citations: optional CitationsConfigParam or null`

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

    - `url_sources: optional WebFetchURLSources or null`

      Which sources contribute to the set of URLs the tool may fetch. Omitted means every source.

    - `use_cache: optional boolean`

      Whether to use cached content. Set to false to bypass the cache and fetch fresh content. Only set to false when the user explicitly requests fresh content or when fetching rapidly-changing sources.

  - `WebSearchTool20260318 object`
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

    - `cache_control: optional CacheControlEphemeral or null`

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

    - `user_location: optional UserLocation or null`

      Parameters for the user's location. Used to provide more relevant search results.

  - `WebFetchTool20260318 object`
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

    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `citations: optional CitationsConfigParam or null`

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

    - `url_sources: optional WebFetchURLSources or null`

      Which sources contribute to the set of URLs the tool may fetch. Omitted means every source.

    - `use_cache: optional boolean`

      Whether to use cached content. Set to false to bypass the cache and fetch fresh content. Only set to false when the user explicitly requests fresh content or when fetching rapidly-changing sources.

  - `ToolSearchToolBM25_20251119 object`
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
    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `defer_loading: optional boolean`

      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

    - `strict: optional boolean`

      When true, guarantees schema validation on tool names and inputs

  - `ToolSearchToolRegex20251119 object`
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
    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `defer_loading: optional boolean`

      If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

    - `strict: optional boolean`

      When true, guarantees schema validation on tool names and inputs

  - `WaitTool20261101 object`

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

    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `max_wait_seconds: optional number`

      The longest that one wait may last, in seconds. The model is told this limit. The API does not enforce it, so your code must end the wait.

      minimum: 1, maximum: 86400

### Message Create Params Container

- `MessageCreateParamsContainer = ContainerParams or string`

  Container identifier for reuse across requests.

  - `ContainerParams object`, described above
  - `string`

### Message Delta Usage

- `MessageDeltaUsage object`
  - `cache_creation_input_tokens: number or null`

    The cumulative number of input tokens used to create the cache entry.

    minimum: 0

  - `cache_read_input_tokens: number or null`

    The cumulative number of input tokens read from the cache.

    minimum: 0

  - `input_tokens: number or null`

    The cumulative number of input tokens which were used.

    minimum: 0

  - `output_tokens: number`

    The cumulative number of output tokens which were used.

  - `output_tokens_details: OutputTokensDetails or null`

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

  - `server_tool_use: ServerToolUsage or null`

    The number of server tool requests.

    - `web_fetch_requests: number`

      The number of web fetch tool requests.

      default: 0, minimum: 0

    - `web_search_requests: number`

      The number of web search tool requests.

      default: 0, minimum: 0

### Message Param

- `MessageParam = UserMessageParam or AssistantMessageParam or SystemMessageParam`
  - `UserMessageParam object`
    - `content: MessageContentParam`
      - `string`
      - `array of ContentBlockParam`
        - `TextBlockParam object`, described above
        - `ImageBlockParam object`, described above
        - `DocumentBlockParam object`, described above
        - `SearchResultBlockParam object`, described above
        - `ThinkingBlockParam object`, described above
        - `RedactedThinkingBlockParam object`
          - `type: "redacted_thinking"`
          - `data: string`

            The `data` value of this redacted thinking block, exactly as returned by the API in a previous response. Opaque and encrypted; pass it back unchanged.

        - `ToolUseBlockParam object`, described above
        - `ToolResultBlockParam object`, described above
        - `ServerToolUseBlockParam object`, described above
        - `WebSearchToolResultBlockParam object`, described above
        - `WebFetchToolResultBlockParam object`, described above
        - `CodeExecutionToolResultBlockParam object`, described above
        - `BashCodeExecutionToolResultBlockParam object`, described above
        - `TextEditorCodeExecutionToolResultBlockParam object`, described above
        - `ToolSearchToolResultBlockParam object`, described above
        - `ContainerUploadBlockParam object`, described above
    - `role: "user"`
  - `AssistantMessageParam object`
    - `content: MessageContentParam`
    - `role: "assistant"`
  - `SystemMessageParam object`
    - `content: string or array of TextBlockParam`
      - `string`
      - `Blocks = array of TextBlockParam`
        - `type: "text"`
        - `text: string`

          minLength: 1

        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `citations: optional array of TextCitationParam or null`
    - `role: "system"`

### Message Tokens Count

- `MessageTokensCount object`
  - `input_tokens: number`

    The total number of tokens across the provided list of messages, system prompt, and tools.

### Metadata

- `Metadata object`
  - `user_id: optional string or null`

    An external identifier for the user who is associated with the request.

    This should be a uuid, hash value, or other opaque identifier. Anthropic may use this id to help detect abuse. Do not include any identifying information such as name, email address, or phone number.

    maxLength: 512

### Model

- `Model = "claude-opus-5-6" or "claude-sonnet-5-6" or "claude-fable-5-2" or 18 more or string`

  The model that will complete your prompt.

  See [models](../api-guides/models/overview.md) for additional details and options.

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

### Output Config

- `OutputConfig object`
  - `effort: optional "low" or "medium" or "high" or 2 more or null`

    How much effort the model should put into its response. Higher effort levels may result in more thorough analysis but take longer.

    Valid values are `low`, `medium`, `high`, `xhigh`, or `max`.

    - `"low"`
    - `"medium"`
    - `"high"`
    - `"xhigh"`
    - `"max"`
  - `format: optional JSONOutputFormat or null`

    A schema to specify Claude's output format in responses. See [structured outputs](../api-guides/build-with-claude/structured-outputs.md)

    - `type: "json_schema"`
    - `schema: map[unknown]`

      The JSON schema of the format

### Output Tokens Details

- `OutputTokensDetails object`
  - `thinking_tokens: number`

    Number of output tokens the model generated as internal reasoning, including
    the thinking-block delimiter tokens.

    Reflects the raw reasoning the model produced, not the (possibly shorter)
    summarized thinking text returned in the response body. It may differ from the model's exact
    generation count by a small number of tokens. Always ≤ `output_tokens`;
    `output_tokens - thinking_tokens` approximates the non-reasoning output.

    default: 0, minimum: 0

### Plain Text Source

- `PlainTextSource object`
  - `type: "text"`
  - `data: string`
  - `media_type: "text/plain"`

### Raw Content Block Delta

- `RawContentBlockDelta = TextDelta or InputJSONDelta or CitationsDelta or 2 more`
  - `TextDelta object`
    - `type: "text_delta"`

      default: text_delta

    - `text: string`
  - `InputJSONDelta object`
    - `type: "input_json_delta"`

      default: input_json_delta

    - `partial_json: string`
  - `CitationsDelta object`, described above
  - `ThinkingDelta object`
    - `type: "thinking_delta"`

      default: thinking_delta

    - `thinking: string`

      The incremental `thinking` text for this content block. Concatenate the `thinking` values of successive `thinking_delta` events to assemble the block's full `thinking` value.

  - `SignatureDelta object`
    - `type: "signature_delta"`

      default: signature_delta

    - `signature: string`

      The `signature` for this thinking block: an opaque value used to verify that the block was generated by Claude when it is passed back to the API. Delivered in a `signature_delta` event just before the block's `content_block_stop` event.

### Raw Content Block Delta Event

- `RawContentBlockDeltaEvent object`
  - `type: "content_block_delta"`

    default: content_block_delta

  - `delta: RawContentBlockDelta`
    - `TextDelta object`
      - `type: "text_delta"`

        default: text_delta

      - `text: string`
    - `InputJSONDelta object`
      - `type: "input_json_delta"`

        default: input_json_delta

      - `partial_json: string`
    - `CitationsDelta object`, described above
    - `ThinkingDelta object`
      - `type: "thinking_delta"`

        default: thinking_delta

      - `thinking: string`

        The incremental `thinking` text for this content block. Concatenate the `thinking` values of successive `thinking_delta` events to assemble the block's full `thinking` value.

    - `SignatureDelta object`
      - `type: "signature_delta"`

        default: signature_delta

      - `signature: string`

        The `signature` for this thinking block: an opaque value used to verify that the block was generated by Claude when it is passed back to the API. Delivered in a `signature_delta` event just before the block's `content_block_stop` event.

  - `index: number`

### Raw Content Block Start Event

- `RawContentBlockStartEvent object`
  - `type: "content_block_start"`

    default: content_block_start

  - `content_block: TextBlock or ThinkingBlock or RedactedThinkingBlock or 9 more`
    - `TextBlock object`, described above
    - `ThinkingBlock object`, described above
    - `RedactedThinkingBlock object`, described above
    - `ToolUseBlock object`, described above
    - `ServerToolUseBlock object`, described above
    - `WebSearchToolResultBlock object`, described above
    - `WebFetchToolResultBlock object`, described above
    - `CodeExecutionToolResultBlock object`, described above
    - `BashCodeExecutionToolResultBlock object`, described above
    - `TextEditorCodeExecutionToolResultBlock object`, described above
    - `ToolSearchToolResultBlock object`, described above
    - `ContainerUploadBlock object`

      Response model for a file uploaded to the container.

      - `type: "container_upload"`

        default: container_upload

      - `file_id: string`
  - `index: number`

### Raw Content Block Stop Event

- `RawContentBlockStopEvent object`
  - `type: "content_block_stop"`

    default: content_block_stop

  - `index: number`

### Raw Message Delta Event

- `RawMessageDeltaEvent object`
  - `type: "message_delta"`

    default: message_delta

  - `delta: object`
    - `container: Container or null`

      Information about the container used in this request.

      This will be non-null if a container tool (e.g. code execution) was used.

      - `id: string`

        Identifier for the container used in this request

      - `expires_at: string`

        The time at which the container will expire.

        format: date-time

      - `skills: array of ContainerSkill or null`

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

    - `stop_details: RefusalStopDetails or null`

      Structured information about why model output stopped.

      This is `null` when the `stop_reason` has no additional detail to report.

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

          The request asks the model to reproduce its internal reasoning in the response text. To get reasoning in a structured form instead, use [adaptive thinking](../api-guides/build-with-claude/thinking/adaptive.md).

        - `"general_harms"`

          The request could be related to an area that was determined as harmful. Benign work might sometimes trigger this category.

        - `"cryptanalysis"`

          The request could help with research aimed at breaking widely used cryptography deployed in real-world systems, including legacy or deprecated schemes, or at solving the math problems that this cryptography relies on. Benign math and cybersecurity work can also trigger this category.

      - `explanation: string or null`

        Human-readable explanation of the refusal.

        This text is not guaranteed to be stable. `null` when no explanation is available for the category.

    - `stop_reason: StopReason or null`
      - `"end_turn"`
      - `"max_tokens"`
      - `"stop_sequence"`
      - `"tool_use"`
      - `"pause_turn"`
      - `"refusal"`
      - `"model_context_window_exceeded"`
      - `"schema_enforcement_failed"`
    - `stop_sequence: string or null`
  - `usage: MessageDeltaUsage`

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

    - `input_tokens: number or null`

      The cumulative number of input tokens which were used.

      minimum: 0

    - `output_tokens: number`

      The cumulative number of output tokens which were used.

    - `output_tokens_details: OutputTokensDetails or null`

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

    - `server_tool_use: ServerToolUsage or null`

      The number of server tool requests.

      - `web_fetch_requests: number`

        The number of web fetch tool requests.

        default: 0, minimum: 0

      - `web_search_requests: number`

        The number of web search tool requests.

        default: 0, minimum: 0

### Raw Message Start Event

- `RawMessageStartEvent object`
  - `type: "message_start"`

    default: message_start

  - `message: Message`
    - `type: "message"`

      Object type.

      For Messages, this is always `"message"`.

      default: message

    - `id: string`

      Unique object identifier.

      The format and length of IDs may change over time.

    - `container: Container or null`

      Information about the container used in this request.

      This will be non-null if a container tool (e.g. code execution) was used.

      - `id: string`

        Identifier for the container used in this request

      - `expires_at: string`

        The time at which the container will expire.

        format: date-time

      - `skills: array of ContainerSkill or null`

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

    - `content: array of ContentBlock`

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

      - `TextBlock object`, described above
      - `ThinkingBlock object`, described above
      - `RedactedThinkingBlock object`, described above
      - `ToolUseBlock object`, described above
      - `ServerToolUseBlock object`, described above
      - `WebSearchToolResultBlock object`, described above
      - `WebFetchToolResultBlock object`, described above
      - `CodeExecutionToolResultBlock object`, described above
      - `BashCodeExecutionToolResultBlock object`, described above
      - `TextEditorCodeExecutionToolResultBlock object`, described above
      - `ToolSearchToolResultBlock object`, described above
      - `ContainerUploadBlock object`

        Response model for a file uploaded to the container.

        - `type: "container_upload"`

          default: container_upload

        - `file_id: string`
    - `diagnostics: Diagnostics or null`

      Request-level diagnostics. `null` when the request did not supply `diagnostics`, or when it did and no prompt-cache divergence was detected.

      - `cache_miss_reason: CacheMissReason or null`

        Explains why the prompt cache could not fully reuse the prefix from the request identified by `diagnostics.previous_message_id`. `null` means diagnosis is still pending — the response was serialized before the background comparison completed.

        - `CacheMissModelChanged object`, described above
        - `CacheMissSystemChanged object`, described above
        - `CacheMissToolsChanged object`, described above
        - `CacheMissMessagesChanged object`, described above
        - `CacheMissPreviousMessageNotFound object`, described above
        - `CacheMissUnavailable object`, described above
    - `model: Model`

      The model that will complete your prompt.

      See [models](../api-guides/models/overview.md) for additional details and options.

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
    - `role: "assistant"`

      Conversational role of the generated message.

      This will always be `"assistant"`.

      default: assistant

    - `stop_details: RefusalStopDetails or null`

      Structured information about why model output stopped.

      This is `null` when the `stop_reason` has no additional detail to report.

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

          The request asks the model to reproduce its internal reasoning in the response text. To get reasoning in a structured form instead, use [adaptive thinking](../api-guides/build-with-claude/thinking/adaptive.md).

        - `"general_harms"`

          The request could be related to an area that was determined as harmful. Benign work might sometimes trigger this category.

        - `"cryptanalysis"`

          The request could help with research aimed at breaking widely used cryptography deployed in real-world systems, including legacy or deprecated schemes, or at solving the math problems that this cryptography relies on. Benign math and cybersecurity work can also trigger this category.

      - `explanation: string or null`

        Human-readable explanation of the refusal.

        This text is not guaranteed to be stable. `null` when no explanation is available for the category.

    - `stop_reason: StopReason or null`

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
      - `"refusal"`
      - `"model_context_window_exceeded"`
      - `"schema_enforcement_failed"`
    - `stop_sequence: string or null`

      Which custom stop sequence was generated, if any.

      This value will be a non-null string if one of your custom stop sequences was generated.

    - `usage: Usage`

      Billing and rate-limit usage.

      Anthropic's API bills and rate-limits by token counts, as tokens represent the underlying cost to our systems.

      Under the hood, the API transforms requests into a format suitable for the model. The model's output then goes through a parsing stage before becoming an API response. As a result, the token counts in `usage` will not match one-to-one with the exact visible content of an API request or response.

      For example, `output_tokens` will be non-zero, even for an empty string response from Claude.

      Total input tokens in a request is the summation of `input_tokens`, `cache_creation_input_tokens`, and `cache_read_input_tokens`.

      - `cache_creation: CacheCreation or null`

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

      - `inference_geo: string or null`

        The geographic region where inference was performed for this request.

      - `input_tokens: number`

        The number of input tokens which were used.

        minimum: 0

      - `output_tokens: number`

        The number of output tokens which were used.

        minimum: 0

      - `output_tokens_details: OutputTokensDetails or null`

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

      - `server_tool_use: ServerToolUsage or null`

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

### Raw Message Stop Event

- `RawMessageStopEvent object`
  - `type: "message_stop"`

    default: message_stop

### Raw Message Stream Event

- `RawMessageStreamEvent = RawMessageStartEvent or RawMessageDeltaEvent or RawMessageStopEvent or 3 more`
  - `RawMessageStartEvent object`, described above
  - `RawMessageDeltaEvent object`
    - `type: "message_delta"`

      default: message_delta

    - `delta: object`
      - `container: Container or null`

        Information about the container used in this request.

        This will be non-null if a container tool (e.g. code execution) was used.

      - `stop_details: RefusalStopDetails or null`

        Structured information about why model output stopped.

        This is `null` when the `stop_reason` has no additional detail to report.

      - `stop_reason: StopReason or null`
      - `stop_sequence: string or null`
    - `usage: MessageDeltaUsage`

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

      - `input_tokens: number or null`

        The cumulative number of input tokens which were used.

        minimum: 0

      - `output_tokens: number`

        The cumulative number of output tokens which were used.

      - `output_tokens_details: OutputTokensDetails or null`

        Breakdown of output tokens by category.

        `output_tokens` remains the inclusive, authoritative total used for billing.
        This object provides a read-only decomposition for observability — for example,
        how many of the billed output tokens were spent on internal reasoning that may
        have been summarized before being returned to you.

      - `server_tool_use: ServerToolUsage or null`

        The number of server tool requests.

  - `RawMessageStopEvent object`
    - `type: "message_stop"`

      default: message_stop

  - `RawContentBlockStartEvent object`
    - `type: "content_block_start"`

      default: content_block_start

    - `content_block: TextBlock or ThinkingBlock or RedactedThinkingBlock or 9 more`
      - `TextBlock object`
      - `ThinkingBlock object`
      - `RedactedThinkingBlock object`
      - `ToolUseBlock object`
      - `ServerToolUseBlock object`
      - `WebSearchToolResultBlock object`
      - `WebFetchToolResultBlock object`
      - `CodeExecutionToolResultBlock object`
      - `BashCodeExecutionToolResultBlock object`
      - `TextEditorCodeExecutionToolResultBlock object`
      - `ToolSearchToolResultBlock object`
      - `ContainerUploadBlock object`

        Response model for a file uploaded to the container.

    - `index: number`
  - `RawContentBlockDeltaEvent object`
    - `type: "content_block_delta"`

      default: content_block_delta

    - `delta: RawContentBlockDelta`
      - `TextDelta object`
        - `type: "text_delta"`

          default: text_delta

        - `text: string`
      - `InputJSONDelta object`
        - `type: "input_json_delta"`

          default: input_json_delta

        - `partial_json: string`
      - `CitationsDelta object`
        - `type: "citations_delta"`

          default: citations_delta

        - `citation: CitationCharLocation or CitationPageLocation or CitationContentBlockLocation or 2 more`
          - `CitationCharLocation object`
          - `CitationPageLocation object`
          - `CitationContentBlockLocation object`
          - `CitationsWebSearchResultLocation object`
          - `CitationsSearchResultLocation object`
      - `ThinkingDelta object`
        - `type: "thinking_delta"`

          default: thinking_delta

        - `thinking: string`

          The incremental `thinking` text for this content block. Concatenate the `thinking` values of successive `thinking_delta` events to assemble the block's full `thinking` value.

      - `SignatureDelta object`
        - `type: "signature_delta"`

          default: signature_delta

        - `signature: string`

          The `signature` for this thinking block: an opaque value used to verify that the block was generated by Claude when it is passed back to the API. Delivered in a `signature_delta` event just before the block's `content_block_stop` event.

    - `index: number`
  - `RawContentBlockStopEvent object`
    - `type: "content_block_stop"`

      default: content_block_stop

    - `index: number`

### Redacted Thinking Block

- `RedactedThinkingBlock object`, described above

### Redacted Thinking Block Param

- `RedactedThinkingBlockParam object`
  - `type: "redacted_thinking"`
  - `data: string`

    The `data` value of this redacted thinking block, exactly as returned by the API in a previous response. Opaque and encrypted; pass it back unchanged.

### Refusal Stop Details

- `RefusalStopDetails object`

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

      The request asks the model to reproduce its internal reasoning in the response text. To get reasoning in a structured form instead, use [adaptive thinking](../api-guides/build-with-claude/thinking/adaptive.md).

    - `"general_harms"`

      The request could be related to an area that was determined as harmful. Benign work might sometimes trigger this category.

    - `"cryptanalysis"`

      The request could help with research aimed at breaking widely used cryptography deployed in real-world systems, including legacy or deprecated schemes, or at solving the math problems that this cryptography relies on. Benign math and cybersecurity work can also trigger this category.

  - `explanation: string or null`

    Human-readable explanation of the refusal.

    This text is not guaranteed to be stable. `null` when no explanation is available for the category.

### Schema Compilation Rate Limit Exceeded Error Details

- `SchemaCompilationRateLimitExceededErrorDetails object`
  - `error_code: "schema_compilation_rate_limit_exceeded"`

### Search Result Block Param

- `SearchResultBlockParam object`
  - `type: "search_result"`
  - `content: array of TextBlockParam`
    - `type: "text"`
    - `text: string`

      minLength: 1

    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

      - `type: "ephemeral"`
      - `ttl: optional "5m" or "1h"`

        The time-to-live for the cache control breakpoint.

        This may be one the following values:

        - `5m`: 5 minutes
        - `1h`: 1 hour

        Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

        - `"5m"`
        - `"1h"`
    - `citations: optional array of TextCitationParam or null`
      - `CitationCharLocationParam object`, described above
      - `CitationPageLocationParam object`, described above
      - `CitationContentBlockLocationParam object`, described above
      - `CitationWebSearchResultLocationParam object`, described above
      - `CitationSearchResultLocationParam object`, described above
  - `source: string`
  - `title: string`
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

  - `citations: optional CitationsConfigParam`
    - `enabled: optional boolean`

### Server Tool Caller

- `ServerToolCaller object`

  Tool invocation generated by a server-side tool.

  - `type: "code_execution_20250825"`
  - `tool_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Server Tool Caller 20260120

- `ServerToolCaller20260120 object`
  - `type: "code_execution_20260120"`
  - `tool_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Server Tool Usage

- `ServerToolUsage object`
  - `web_fetch_requests: number`

    The number of web fetch tool requests.

    default: 0, minimum: 0

  - `web_search_requests: number`

    The number of web search tool requests.

    default: 0, minimum: 0

### Server Tool Use Block

- `ServerToolUseBlock object`
  - `type: "server_tool_use"`

    default: server_tool_use

  - `id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `caller: DirectCaller or ServerToolCaller or ServerToolCaller20260120`

    default: {"type":"direct"}

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: map[unknown]`
  - `name: "web_search" or "web_fetch" or "code_execution" or 4 more`
    - `"web_search"`
    - `"web_fetch"`
    - `"code_execution"`
    - `"bash_code_execution"`
    - `"text_editor_code_execution"`
    - `"tool_search_tool_regex"`
    - `"tool_search_tool_bm25"`

### Server Tool Use Block Param

- `ServerToolUseBlockParam object`
  - `type: "server_tool_use"`
  - `id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `input: map[unknown]`
  - `name: "web_search" or "web_fetch" or "code_execution" or 4 more`
    - `"web_search"`
    - `"web_fetch"`
    - `"code_execution"`
    - `"bash_code_execution"`
    - `"text_editor_code_execution"`
    - `"tool_search_tool_regex"`
    - `"tool_search_tool_bm25"`
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `caller: optional DirectCaller or ServerToolCaller or ServerToolCaller20260120`
    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Signature Delta

- `SignatureDelta object`
  - `type: "signature_delta"`

    default: signature_delta

  - `signature: string`

    The `signature` for this thinking block: an opaque value used to verify that the block was generated by Claude when it is passed back to the API. Delivered in a `signature_delta` event just before the block's `content_block_stop` event.

### Skill Params

- `SkillParams object`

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

### Stop Reason

- `StopReason = "end_turn" or "max_tokens" or "stop_sequence" or 5 more`
  - `"end_turn"`
  - `"max_tokens"`
  - `"stop_sequence"`
  - `"tool_use"`
  - `"pause_turn"`
  - `"refusal"`
  - `"model_context_window_exceeded"`
  - `"schema_enforcement_failed"`

### System Message Param

- `SystemMessageParam object`
  - `content: string or array of TextBlockParam`
    - `string`
    - `Blocks = array of TextBlockParam`
      - `type: "text"`
      - `text: string`

        minLength: 1

      - `cache_control: optional CacheControlEphemeral or null`

        Create a cache control breakpoint at this content block.

        - `type: "ephemeral"`
        - `ttl: optional "5m" or "1h"`

          The time-to-live for the cache control breakpoint.

          This may be one the following values:

          - `5m`: 5 minutes
          - `1h`: 1 hour

          Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

          - `"5m"`
          - `"1h"`
      - `citations: optional array of TextCitationParam or null`
        - `CitationCharLocationParam object`, described above
        - `CitationPageLocationParam object`, described above
        - `CitationContentBlockLocationParam object`, described above
        - `CitationWebSearchResultLocationParam object`, described above
        - `CitationSearchResultLocationParam object`, described above
  - `role: "system"`

### Text Block

- `TextBlock object`, described above

### Text Block Param

- `TextBlockParam object`, described above

### Text Citation

- `TextCitation = CitationCharLocation or CitationPageLocation or CitationContentBlockLocation or 2 more`
  - `CitationCharLocation object`, described above
  - `CitationPageLocation object`, described above
  - `CitationContentBlockLocation object`, described above
  - `CitationsWebSearchResultLocation object`, described above
  - `CitationsSearchResultLocation object`, described above

### Text Citation Param

- `TextCitationParam = CitationCharLocationParam or CitationPageLocationParam or CitationContentBlockLocationParam or 2 more`
  - `CitationCharLocationParam object`, described above
  - `CitationPageLocationParam object`, described above
  - `CitationContentBlockLocationParam object`, described above
  - `CitationWebSearchResultLocationParam object`, described above
  - `CitationSearchResultLocationParam object`, described above

### Text Delta

- `TextDelta object`
  - `type: "text_delta"`

    default: text_delta

  - `text: string`

### Text Editor Code Execution Create Result Block

- `TextEditorCodeExecutionCreateResultBlock object`
  - `type: "text_editor_code_execution_create_result"`

    default: text_editor_code_execution_create_result

  - `is_file_update: boolean`

### Text Editor Code Execution Create Result Block Param

- `TextEditorCodeExecutionCreateResultBlockParam object`
  - `type: "text_editor_code_execution_create_result"`
  - `is_file_update: boolean`

### Text Editor Code Execution Str Replace Result Block

- `TextEditorCodeExecutionStrReplaceResultBlock object`, described above

### Text Editor Code Execution Str Replace Result Block Param

- `TextEditorCodeExecutionStrReplaceResultBlockParam object`, described above

### Text Editor Code Execution Tool Result Block

- `TextEditorCodeExecutionToolResultBlock object`, described above

### Text Editor Code Execution Tool Result Block Param

- `TextEditorCodeExecutionToolResultBlockParam object`
  - `type: "text_editor_code_execution_tool_result"`
  - `content: TextEditorCodeExecutionToolResultErrorParam or TextEditorCodeExecutionViewResultBlockParam or TextEditorCodeExecutionCreateResultBlockParam or TextEditorCodeExecutionStrReplaceResultBlockParam`
    - `TextEditorCodeExecutionToolResultErrorParam object`, described above
    - `TextEditorCodeExecutionViewResultBlockParam object`, described above
    - `TextEditorCodeExecutionCreateResultBlockParam object`
      - `type: "text_editor_code_execution_create_result"`
      - `is_file_update: boolean`
    - `TextEditorCodeExecutionStrReplaceResultBlockParam object`, described above
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`

### Text Editor Code Execution Tool Result Error Code

- `TextEditorCodeExecutionToolResultErrorCode = "invalid_tool_input" or "unavailable" or "too_many_requests" or 2 more`
  - `"invalid_tool_input"`
  - `"unavailable"`
  - `"too_many_requests"`
  - `"execution_time_exceeded"`
  - `"file_not_found"`

### Text Editor Code Execution Tool Result Error Object

- `TextEditorCodeExecutionToolResultErrorObject object`, described above

### Text Editor Code Execution Tool Result Error Param

- `TextEditorCodeExecutionToolResultErrorParam object`, described above

### Text Editor Code Execution View Result Block

- `TextEditorCodeExecutionViewResultBlock object`, described above

### Text Editor Code Execution View Result Block Param

- `TextEditorCodeExecutionViewResultBlockParam object`, described above

### Thinking Block

- `ThinkingBlock object`, described above

### Thinking Block Param

- `ThinkingBlockParam object`, described above

### Thinking Config Adaptive

- `ThinkingConfigAdaptive object`
  - `type: "adaptive"`
  - `display: optional "summarized" or "omitted" or null`

    Controls how thinking content appears in the response. When set to `summarized`, thinking is returned normally. When set to `omitted`, thinking content is redacted but a signature is returned for multi-turn continuity. The default depends on the model; see [Controlling thinking display](../api-guides/build-with-claude/thinking.md#controlling-thinking-display).

    - `"summarized"`
    - `"omitted"`

### Thinking Config Between Tools

- `ThinkingConfigBetweenTools object`
  - `type: "between_tools"`

### Thinking Config Disabled

- `ThinkingConfigDisabled object`
  - `type: "disabled"`

### Thinking Config Enabled

- `ThinkingConfigEnabled object`
  - `type: "enabled"`
  - `budget_tokens: number`

    Determines how many tokens Claude can use for its internal reasoning process. Larger budgets can enable more thorough analysis for complex problems, improving response quality.

    Must be ≥1024 and less than `max_tokens`.

    See [extended thinking](../api-guides/build-with-claude/extended-thinking.md) for details.

    minimum: 1024

  - `display: optional "summarized" or "omitted" or null`

    Controls how thinking content appears in the response. When set to `summarized`, thinking is returned normally. When set to `omitted`, thinking content is redacted but a signature is returned for multi-turn continuity. The default depends on the model; see [Controlling thinking display](../api-guides/build-with-claude/thinking.md#controlling-thinking-display).

    - `"summarized"`
    - `"omitted"`

### Thinking Config Param

- `ThinkingConfigParam = ThinkingConfigEnabled or ThinkingConfigDisabled or ThinkingConfigBetweenTools or ThinkingConfigAdaptive`

  Configuration for Claude's thinking.

  With `{"type": "adaptive"}`, Claude decides when and how much to think. With `{"type": "enabled"}` (manual extended thinking), you set a `budget_tokens` of at least 1,024. Thinking tokens count toward your `max_tokens` limit.

  Which `type` values are accepted, and what happens when you omit `thinking`, depend on the model. See [thinking](../api-guides/build-with-claude/thinking.md#configuring-thinking) for each model's behavior.

  - `ThinkingConfigEnabled object`, described above
  - `ThinkingConfigDisabled object`
    - `type: "disabled"`
  - `ThinkingConfigBetweenTools object`
    - `type: "between_tools"`
  - `ThinkingConfigAdaptive object`, described above

### Thinking Delta

- `ThinkingDelta object`
  - `type: "thinking_delta"`

    default: thinking_delta

  - `thinking: string`

    The incremental `thinking` text for this content block. Concatenate the `thinking` values of successive `thinking_delta` events to assemble the block's full `thinking` value.

### Thread Already Continued Error Details

- `ThreadAlreadyContinuedErrorDetails object`
  - `error_code: "thread_already_continued"`

### Thread Continue In Flight Error Details

- `ThreadContinueInFlightErrorDetails object`
  - `error_code: "thread_continue_in_flight"`

### Thread Fingerprint Mismatch Error Details

- `ThreadFingerprintMismatchErrorDetails object`
  - `error_code: "thread_fingerprint_mismatch"`

### Thread Not Found Error Details

- `ThreadNotFoundErrorDetails object`
  - `error_code: "thread_not_found"`

### Thread Unsupported Feature Name

- `ThreadUnsupportedFeatureName = "cache_control" or "context_management" or "fallbacks" or 3 more`
  - `"cache_control"`
  - `"context_management"`
  - `"fallbacks"`
  - `"hipaa"`
  - `"inference_hooks"`
  - `"thinking"`

### Thread Unsupported Request Error Details

- `ThreadUnsupportedRequestErrorDetails object`
  - `error_code: "thread_unsupported_request"`
  - `unsupported: optional array of ThreadUnsupportedFeatureName or null`

    Each entry names a request field or an organization setting that Threads do not support. On a value you do not recognize, send the full conversation without `thread`.

    - `"cache_control"`
    - `"context_management"`
    - `"fallbacks"`
    - `"hipaa"`
    - `"inference_hooks"`
    - `"thinking"`

### Tool

- `Tool object`, described above

### Tool Bash 20250124

- `ToolBash20250124 object`
  - `type: "bash_20250124"`
  - `name: "bash"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `input_examples: optional array of map[unknown]`
  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Tool Choice

- `ToolChoice = ToolChoiceAuto or ToolChoiceAny or ToolChoiceTool or ToolChoiceNone`

  How the model should use the provided tools. The model can use a specific tool, any available tool, decide by itself, or not use tools at all.

  - `ToolChoiceAuto object`

    The model will automatically decide whether to use tools.

    - `type: "auto"`
    - `disable_parallel_tool_use: optional boolean`

      Whether to disable parallel tool use.

      Defaults to `false`. If set to `true`, the model will output at most one tool use.

  - `ToolChoiceAny object`

    The model will use any available tools.

    - `type: "any"`
    - `disable_parallel_tool_use: optional boolean`

      Whether to disable parallel tool use.

      Defaults to `false`. If set to `true`, the model will output exactly one tool use.

  - `ToolChoiceTool object`

    The model will use the specified tool with `tool_choice.name`.

    - `type: "tool"`
    - `name: string`

      The name of the tool to use.

    - `disable_parallel_tool_use: optional boolean`

      Whether to disable parallel tool use.

      Defaults to `false`. If set to `true`, the model will output exactly one tool use.

  - `ToolChoiceNone object`

    The model will not be allowed to use tools.

    - `type: "none"`

### Tool Choice Any

- `ToolChoiceAny object`, described above

### Tool Choice Auto

- `ToolChoiceAuto object`, described above

### Tool Choice None

- `ToolChoiceNone object`

  The model will not be allowed to use tools.

  - `type: "none"`

### Tool Choice Tool

- `ToolChoiceTool object`, described above

### Tool Name Conflict Error Details

- `ToolNameConflictErrorDetails object`
  - `error_code: "tool_name_conflict"`

### Tool Reference Block

- `ToolReferenceBlock object`
  - `type: "tool_reference"`

    default: tool_reference

  - `tool_name: string`

    minLength: 1, maxLength: 256, pattern: `^[a-zA-Z0-9_-]{1,256}$`

### Tool Reference Block Param

- `ToolReferenceBlockParam object`

  Tool reference block that can be included in tool_result content.

  - `type: "tool_reference"`
  - `tool_name: string`

    minLength: 1, maxLength: 256, pattern: `^[a-zA-Z0-9_-]{1,256}$`

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`

### Tool Reference Unresolved Error Details

- `ToolReferenceUnresolvedErrorDetails object`
  - `error_code: "tool_reference_unresolved"`

### Tool Result Block Param

- `ToolResultBlockParam object`
  - `type: "tool_result"`
  - `tool_use_id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `content: optional string or array of TextBlockParam or ImageBlockParam or SearchResultBlockParam or 3 more`
    - `string`
    - `array of TextBlockParam or ImageBlockParam or SearchResultBlockParam or 3 more`
      - `TextBlockParam object`
        - `type: "text"`
        - `text: string`

          minLength: 1

        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `citations: optional array of TextCitationParam or null`
          - `CitationCharLocationParam object`, described above
          - `CitationPageLocationParam object`, described above
          - `CitationContentBlockLocationParam object`, described above
          - `CitationWebSearchResultLocationParam object`, described above
          - `CitationSearchResultLocationParam object`, described above
      - `ImageBlockParam object`, described above
      - `SearchResultBlockParam object`
        - `type: "search_result"`
        - `content: array of TextBlockParam`
          - `type: "text"`
          - `text: string`

            minLength: 1

          - `cache_control: optional CacheControlEphemeral or null`

            Create a cache control breakpoint at this content block.

          - `citations: optional array of TextCitationParam or null`
        - `source: string`
        - `title: string`
        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `citations: optional CitationsConfigParam`
          - `enabled: optional boolean`
      - `DocumentBlockParam object`
        - `type: "document"`
        - `source: Base64PDFSource or PlainTextSource or ContentBlockSource or 2 more`
          - `Base64PDFSource object`
            - `type: "base64"`
            - `data: string`

              format: byte

            - `media_type: "application/pdf"`
          - `PlainTextSource object`
            - `type: "text"`
            - `data: string`
            - `media_type: "text/plain"`
          - `ContentBlockSource object`, described above
          - `URLPDFSource object`
            - `type: "url"`
            - `url: string`
          - `FileDocumentSource object`
            - `type: "file"`
            - `file_id: string`
        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

        - `citations: optional CitationsConfigParam or null`
        - `context: optional string or null`

          minLength: 1

        - `title: optional string or null`

          minLength: 1, maxLength: 500

      - `ToolReferenceBlockParam object`, described above
      - `BrowserStateBlockParam object`, described above
  - `is_error: optional boolean`
  - `status: optional "running" or "completed" or "failed"`

    The state of the tool call after this result. `running` keeps the call open, so that later `user` messages can send more results for it. `running` works only for a call to a custom tool that the request defines, and only when the model made that call directly, not from code execution. The request must then declare the `wait_20261101` tool. `completed` and `failed` end the call, and `failed` means the same as `is_error: true`. `status` and `is_error` cannot be sent together. Without `status`, the call ends as `failed` if `is_error` is true, and as `completed` otherwise.

    - `"running"`
    - `"completed"`
    - `"failed"`
  - `toolset_name: optional string or null`

    For a toolset member tool_result, the toolset family of the paired tool_use.

    minLength: 1, maxLength: 64, pattern: `^[a-zA-Z0-9_-]+$`

### Tool Search Tool BM25 20251119

- `ToolSearchToolBM25_20251119 object`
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
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Tool Search Tool Regex 20251119

- `ToolSearchToolRegex20251119 object`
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
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Tool Search Tool Result Block

- `ToolSearchToolResultBlock object`, described above

### Tool Search Tool Result Block Param

- `ToolSearchToolResultBlockParam object`
  - `type: "tool_search_tool_result"`
  - `content: ToolSearchToolResultErrorParam or ToolSearchToolSearchResultBlockParam`
    - `ToolSearchToolResultErrorParam object`, described above
    - `ToolSearchToolSearchResultBlockParam object`
      - `type: "tool_search_tool_search_result"`
      - `tool_references: array of ToolReferenceBlockParam`
        - `type: "tool_reference"`
        - `tool_name: string`

          minLength: 1, maxLength: 256, pattern: `^[a-zA-Z0-9_-]{1,256}$`

        - `cache_control: optional CacheControlEphemeral or null`

          Create a cache control breakpoint at this content block.

          - `type: "ephemeral"`
          - `ttl: optional "5m" or "1h"`

            The time-to-live for the cache control breakpoint.

            This may be one the following values:

            - `5m`: 5 minutes
            - `1h`: 1 hour

            Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

            - `"5m"`
            - `"1h"`
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

### Tool Search Tool Result Error Code

- `ToolSearchToolResultErrorCode = "invalid_tool_input" or "unavailable" or "too_many_requests" or "execution_time_exceeded"`
  - `"invalid_tool_input"`
  - `"unavailable"`
  - `"too_many_requests"`
  - `"execution_time_exceeded"`

### Tool Search Tool Result Error Object

- `ToolSearchToolResultErrorObject object`, described above

### Tool Search Tool Result Error Param

- `ToolSearchToolResultErrorParam object`, described above

### Tool Search Tool Search Result Block

- `ToolSearchToolSearchResultBlock object`, described above

### Tool Search Tool Search Result Block Param

- `ToolSearchToolSearchResultBlockParam object`, described above

### Tool Text Editor 20250124

- `ToolTextEditor20250124 object`
  - `type: "text_editor_20250124"`
  - `name: "str_replace_editor"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `input_examples: optional array of map[unknown]`
  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Tool Text Editor 20250429

- `ToolTextEditor20250429 object`
  - `type: "text_editor_20250429"`
  - `name: "str_replace_based_edit_tool"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `input_examples: optional array of map[unknown]`
  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

### Tool Text Editor 20250728

- `ToolTextEditor20250728 object`
  - `type: "text_editor_20250728"`
  - `name: "str_replace_based_edit_tool"`

    Name of the tool.

    This is how the tool will be called by the model and in `tool_use` blocks.

  - `allowed_callers: optional array of "direct" or "code_execution_20250825" or "code_execution_20260120" or "code_execution_20260521"`
    - `"direct"`
    - `"code_execution_20250825"`
    - `"code_execution_20260120"`
    - `"code_execution_20260521"`
  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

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

### Tool Union

- `ToolUnion = Tool or ToolBash20250124 or CodeExecutionTool20250522 or 19 more`
  - `Tool object`, described above
  - `ToolBash20250124 object`, described above
  - `CodeExecutionTool20250522 object`, described above
  - `CodeExecutionTool20250825 object`, described above
  - `CodeExecutionTool20260120 object`, described above
  - `CodeExecutionTool20260521 object`, described above
  - `BrowserToolset20260801 object`, described above
  - `MemoryTool20250818 object`, described above
  - `ComputerToolset20260801 object`, described above
  - `ToolTextEditor20250124 object`, described above
  - `ToolTextEditor20250429 object`, described above
  - `ToolTextEditor20250728 object`, described above
  - `WebSearchTool20250305 object`, described above
  - `WebFetchTool20250910 object`, described above
  - `WebSearchTool20260209 object`, described above
  - `WebFetchTool20260209 object`, described above
  - `WebFetchTool20260309 object`, described above
  - `WebSearchTool20260318 object`, described above
  - `WebFetchTool20260318 object`, described above
  - `ToolSearchToolBM25_20251119 object`, described above
  - `ToolSearchToolRegex20251119 object`, described above
  - `WaitTool20261101 object`, described above

### Tool Use Block

- `ToolUseBlock object`, described above

### Tool Use Block Param

- `ToolUseBlockParam object`
  - `type: "tool_use"`
  - `id: string`

    pattern: `^[a-zA-Z0-9_-]+$`

  - `input: map[unknown]`
  - `name: string`

    minLength: 1, maxLength: 200

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `caller: optional DirectCaller or ServerToolCaller or ServerToolCaller20260120`
    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `toolset_name: optional string or null`

    For a toolset member tool_use, the toolset family this member belongs to.

    minLength: 1, maxLength: 64, pattern: `^[a-zA-Z0-9_-]+$`

### Tool Use Caller

- `ToolUseCaller = DirectCaller or ServerToolCaller or ServerToolCaller20260120`

  Which party invoked the tool call: the model directly, or a server tool on its behalf.

  - `DirectCaller object`

    Tool invocation directly from the model.

    - `type: "direct"`
  - `ServerToolCaller object`

    Tool invocation generated by a server-side tool.

    - `type: "code_execution_20250825"`
    - `tool_id: string`

      pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `ServerToolCaller20260120 object`
    - `type: "code_execution_20260120"`
    - `tool_id: string`

      pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Toolset Tool Use Block

- `ToolsetToolUseBlock = BrowserToolUseBlock or ComputerToolUseBlock or ToolUseBlock`
  - `BrowserToolUseBlock = BrowserNavigateToolUseBlock or BrowserListTabsToolUseBlock or BrowserNewTabToolUseBlock or 28 more`, described above
  - `ComputerToolUseBlock = ComputerKeyToolUseBlock or ComputerHoldKeyToolUseBlock or ComputerTypeToolUseBlock or 14 more`
    - `ComputerKeyToolUseBlock object`
      - `type: "tool_use"`

        default: tool_use

      - `id: string`

        pattern: `^[a-zA-Z0-9_-]+$`

      - `caller: ToolUseCaller`

        Which party invoked the tool call: the model directly, or a server tool on its behalf.

      - `input: ComputerKeyInput`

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
    - `ComputerHoldKeyToolUseBlock object`, described above
    - `ComputerTypeToolUseBlock object`, described above
    - `ComputerCursorPositionToolUseBlock object`, described above
    - `ComputerMouseMoveToolUseBlock object`, described above
    - `ComputerLeftMouseDownToolUseBlock object`, described above
    - `ComputerLeftMouseUpToolUseBlock object`, described above
    - `ComputerLeftClickToolUseBlock object`, described above
    - `ComputerLeftClickDragToolUseBlock object`, described above
    - `ComputerRightClickToolUseBlock object`, described above
    - `ComputerMiddleClickToolUseBlock object`, described above
    - `ComputerDoubleClickToolUseBlock object`, described above
    - `ComputerTripleClickToolUseBlock object`, described above
    - `ComputerScrollToolUseBlock object`, described above
    - `ComputerWaitToolUseBlock object`, described above
    - `ComputerScreenshotToolUseBlock object`, described above
    - `ComputerZoomToolUseBlock object`, described above
  - `ToolUseBlock object`
    - `type: "tool_use"`

      default: tool_use

    - `id: string`

      pattern: `^[a-zA-Z0-9_-]+$`

    - `caller: DirectCaller or ServerToolCaller or ServerToolCaller20260120`

      default: {"type":"direct"}

      - `DirectCaller object`

        Tool invocation directly from the model.

      - `ServerToolCaller object`

        Tool invocation generated by a server-side tool.

      - `ServerToolCaller20260120 object`
    - `input: map[unknown]`
    - `name: string`

      minLength: 1

    - `toolset_name: optional string or null`

      For a toolset member tool_use, the toolset family.

      minLength: 1, maxLength: 64, pattern: `^[a-zA-Z0-9_-]+$`

### URL Image Source

- `URLImageSource object`
  - `type: "url"`
  - `url: string`

### URL PDF Source

- `URLPDFSource object`
  - `type: "url"`
  - `url: string`

### Usage

- `Usage object`
  - `cache_creation: CacheCreation or null`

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

  - `inference_geo: string or null`

    The geographic region where inference was performed for this request.

  - `input_tokens: number`

    The number of input tokens which were used.

    minimum: 0

  - `output_tokens: number`

    The number of output tokens which were used.

    minimum: 0

  - `output_tokens_details: OutputTokensDetails or null`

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

  - `server_tool_use: ServerToolUsage or null`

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

### User Location

- `UserLocation object`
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

### User Message Param

- `UserMessageParam object`, described above

### Wait Tool 20261101

- `WaitTool20261101 object`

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

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `max_wait_seconds: optional number`

    The longest that one wait may last, in seconds. The model is told this limit. The API does not enforce it, so your code must end the wait.

    minimum: 1, maximum: 86400

### Web Fetch Block

- `WebFetchBlock object`, described above

### Web Fetch Block Param

- `WebFetchBlockParam object`
  - `type: "web_fetch_result"`
  - `content: DocumentBlockParam`
    - `type: "document"`
    - `source: Base64PDFSource or PlainTextSource or ContentBlockSource or 2 more`
      - `Base64PDFSource object`
        - `type: "base64"`
        - `data: string`

          format: byte

        - `media_type: "application/pdf"`
      - `PlainTextSource object`
        - `type: "text"`
        - `data: string`
        - `media_type: "text/plain"`
      - `ContentBlockSource object`, described above
      - `URLPDFSource object`
        - `type: "url"`
        - `url: string`
      - `FileDocumentSource object`
        - `type: "file"`
        - `file_id: string`
    - `cache_control: optional CacheControlEphemeral or null`

      Create a cache control breakpoint at this content block.

    - `citations: optional CitationsConfigParam or null`
      - `enabled: optional boolean`
    - `context: optional string or null`

      minLength: 1

    - `title: optional string or null`

      minLength: 1, maxLength: 500

  - `url: string`

    Fetched content URL

  - `retrieved_at: optional string or null`

    ISO 8601 timestamp when the content was retrieved

### Web Fetch Tool 20250910

- `WebFetchTool20250910 object`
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

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `citations: optional CitationsConfigParam or null`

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

  - `url_sources: optional WebFetchURLSources or null`

    Which sources contribute to the set of URLs the tool may fetch. Omitted means every source.

    - `client_tool_results: optional WebFetchURLSourceAll or WebFetchURLSourceNone or WebFetchURLSourceOnly or WebFetchURLSourceExcept`

      Which client tools' results contribute fetchable URLs: "all", "none", or an only or except list of client tool names from tools[].

      - `WebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

        - `type: "all"`
      - `WebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

        - `type: "none"`
      - `WebFetchURLSourceOnly object`, described above
      - `WebFetchURLSourceExcept object`, described above
    - `server_tool_results: optional WebFetchURLSourceAll or WebFetchURLSourceNone or WebFetchURLSourceOnly or WebFetchURLSourceExcept`

      Which server tools' results contribute fetchable URLs: "all", "none", or an only or except list of server tool names from tools[]; only web_search and web_fetch results ever contribute.

      - `WebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

      - `WebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

      - `WebFetchURLSourceOnly object`

        The tool filter variant under which only the named tools' results
        contribute.

      - `WebFetchURLSourceExcept object`

        The tool filter variant under which every result but the named
        tools' contributes.

    - `user_input: optional WebFetchURLSourceAll or WebFetchURLSourceNone`

      Whether URLs in user messages are fetchable: "all" or "none".

      - `WebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

      - `WebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

### Web Fetch Tool 20260209

- `WebFetchTool20260209 object`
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

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `citations: optional CitationsConfigParam or null`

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

  - `url_sources: optional WebFetchURLSources or null`

    Which sources contribute to the set of URLs the tool may fetch. Omitted means every source.

    - `client_tool_results: optional WebFetchURLSourceAll or WebFetchURLSourceNone or WebFetchURLSourceOnly or WebFetchURLSourceExcept`

      Which client tools' results contribute fetchable URLs: "all", "none", or an only or except list of client tool names from tools[].

      - `WebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

        - `type: "all"`
      - `WebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

        - `type: "none"`
      - `WebFetchURLSourceOnly object`, described above
      - `WebFetchURLSourceExcept object`, described above
    - `server_tool_results: optional WebFetchURLSourceAll or WebFetchURLSourceNone or WebFetchURLSourceOnly or WebFetchURLSourceExcept`

      Which server tools' results contribute fetchable URLs: "all", "none", or an only or except list of server tool names from tools[]; only web_search and web_fetch results ever contribute.

      - `WebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

      - `WebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

      - `WebFetchURLSourceOnly object`

        The tool filter variant under which only the named tools' results
        contribute.

      - `WebFetchURLSourceExcept object`

        The tool filter variant under which every result but the named
        tools' contributes.

    - `user_input: optional WebFetchURLSourceAll or WebFetchURLSourceNone`

      Whether URLs in user messages are fetchable: "all" or "none".

      - `WebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

      - `WebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

### Web Fetch Tool 20260309

- `WebFetchTool20260309 object`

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

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `citations: optional CitationsConfigParam or null`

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

  - `url_sources: optional WebFetchURLSources or null`

    Which sources contribute to the set of URLs the tool may fetch. Omitted means every source.

    - `client_tool_results: optional WebFetchURLSourceAll or WebFetchURLSourceNone or WebFetchURLSourceOnly or WebFetchURLSourceExcept`

      Which client tools' results contribute fetchable URLs: "all", "none", or an only or except list of client tool names from tools[].

      - `WebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

        - `type: "all"`
      - `WebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

        - `type: "none"`
      - `WebFetchURLSourceOnly object`, described above
      - `WebFetchURLSourceExcept object`, described above
    - `server_tool_results: optional WebFetchURLSourceAll or WebFetchURLSourceNone or WebFetchURLSourceOnly or WebFetchURLSourceExcept`

      Which server tools' results contribute fetchable URLs: "all", "none", or an only or except list of server tool names from tools[]; only web_search and web_fetch results ever contribute.

      - `WebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

      - `WebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

      - `WebFetchURLSourceOnly object`

        The tool filter variant under which only the named tools' results
        contribute.

      - `WebFetchURLSourceExcept object`

        The tool filter variant under which every result but the named
        tools' contributes.

    - `user_input: optional WebFetchURLSourceAll or WebFetchURLSourceNone`

      Whether URLs in user messages are fetchable: "all" or "none".

      - `WebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

      - `WebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

  - `use_cache: optional boolean`

    Whether to use cached content. Set to false to bypass the cache and fetch fresh content. Only set to false when the user explicitly requests fresh content or when fetching rapidly-changing sources.

### Web Fetch Tool 20260318

- `WebFetchTool20260318 object`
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

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `citations: optional CitationsConfigParam or null`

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

  - `url_sources: optional WebFetchURLSources or null`

    Which sources contribute to the set of URLs the tool may fetch. Omitted means every source.

    - `client_tool_results: optional WebFetchURLSourceAll or WebFetchURLSourceNone or WebFetchURLSourceOnly or WebFetchURLSourceExcept`

      Which client tools' results contribute fetchable URLs: "all", "none", or an only or except list of client tool names from tools[].

      - `WebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

        - `type: "all"`
      - `WebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

        - `type: "none"`
      - `WebFetchURLSourceOnly object`, described above
      - `WebFetchURLSourceExcept object`, described above
    - `server_tool_results: optional WebFetchURLSourceAll or WebFetchURLSourceNone or WebFetchURLSourceOnly or WebFetchURLSourceExcept`

      Which server tools' results contribute fetchable URLs: "all", "none", or an only or except list of server tool names from tools[]; only web_search and web_fetch results ever contribute.

      - `WebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

      - `WebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

      - `WebFetchURLSourceOnly object`

        The tool filter variant under which only the named tools' results
        contribute.

      - `WebFetchURLSourceExcept object`

        The tool filter variant under which every result but the named
        tools' contributes.

    - `user_input: optional WebFetchURLSourceAll or WebFetchURLSourceNone`

      Whether URLs in user messages are fetchable: "all" or "none".

      - `WebFetchURLSourceAll object`

        The `url_sources` variant under which a source contributes in
        full: every result of the tool filter's source, or all user input.

      - `WebFetchURLSourceNone object`

        The `url_sources` variant under which a source contributes nothing:
        no result of the tool filter's source, or no user input.

  - `use_cache: optional boolean`

    Whether to use cached content. Set to false to bypass the cache and fetch fresh content. Only set to false when the user explicitly requests fresh content or when fetching rapidly-changing sources.

### Web Fetch Tool Result Block

- `WebFetchToolResultBlock object`
  - `type: "web_fetch_tool_result"`

    default: web_fetch_tool_result

  - `caller: DirectCaller or ServerToolCaller or ServerToolCaller20260120`

    default: {"type":"direct"}

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `content: WebFetchToolResultErrorBlock or WebFetchBlock`
    - `WebFetchToolResultErrorBlock object`, described above
    - `WebFetchBlock object`, described above
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Web Fetch Tool Result Block Param

- `WebFetchToolResultBlockParam object`
  - `type: "web_fetch_tool_result"`
  - `content: WebFetchToolResultErrorBlockParam or WebFetchBlockParam`
    - `WebFetchToolResultErrorBlockParam object`, described above
    - `WebFetchBlockParam object`, described above
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

  - `caller: optional DirectCaller or ServerToolCaller or ServerToolCaller20260120`
    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Web Fetch Tool Result Error Block

- `WebFetchToolResultErrorBlock object`, described above

### Web Fetch Tool Result Error Block Param

- `WebFetchToolResultErrorBlockParam object`, described above

### Web Fetch Tool Result Error Code

- `WebFetchToolResultErrorCode = "invalid_tool_input" or "url_too_long" or "url_not_allowed" or 7 more`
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

### Web Fetch URL Source All

- `WebFetchURLSourceAll object`

  The `url_sources` variant under which a source contributes in
  full: every result of the tool filter's source, or all user input.

  - `type: "all"`

### Web Fetch URL Source Except

- `WebFetchURLSourceExcept object`, described above

### Web Fetch URL Source None

- `WebFetchURLSourceNone object`

  The `url_sources` variant under which a source contributes nothing:
  no result of the tool filter's source, or no user input.

  - `type: "none"`

### Web Fetch URL Source Only

- `WebFetchURLSourceOnly object`, described above

### Web Fetch URL Source Tool Reference

- `WebFetchURLSourceToolReference object`

  One entry of a tool filter's `tools`: it must name a tool declared
  in this request's `tools[]`.

  - `type: "tool_reference"`
  - `name: string`

### Web Fetch URL Sources

- `WebFetchURLSources object`

  Which sources contribute to the set of URLs web fetch may fetch.

  Each key is a tagged variant: `user_input` is `all` or `none`; the
  two tool filters are `all`, `none`, `only` (only the named tools'
  results) or `except` (every result but the named tools'). A named tool
  must be declared in this request's `tools[]`.

  - `client_tool_results: optional WebFetchURLSourceAll or WebFetchURLSourceNone or WebFetchURLSourceOnly or WebFetchURLSourceExcept`

    Which client tools' results contribute fetchable URLs: "all", "none", or an only or except list of client tool names from tools[].

    - `WebFetchURLSourceAll object`

      The `url_sources` variant under which a source contributes in
      full: every result of the tool filter's source, or all user input.

      - `type: "all"`
    - `WebFetchURLSourceNone object`

      The `url_sources` variant under which a source contributes nothing:
      no result of the tool filter's source, or no user input.

      - `type: "none"`
    - `WebFetchURLSourceOnly object`, described above
    - `WebFetchURLSourceExcept object`, described above
  - `server_tool_results: optional WebFetchURLSourceAll or WebFetchURLSourceNone or WebFetchURLSourceOnly or WebFetchURLSourceExcept`

    Which server tools' results contribute fetchable URLs: "all", "none", or an only or except list of server tool names from tools[]; only web_search and web_fetch results ever contribute.

    - `WebFetchURLSourceAll object`

      The `url_sources` variant under which a source contributes in
      full: every result of the tool filter's source, or all user input.

    - `WebFetchURLSourceNone object`

      The `url_sources` variant under which a source contributes nothing:
      no result of the tool filter's source, or no user input.

    - `WebFetchURLSourceOnly object`

      The tool filter variant under which only the named tools' results
      contribute.

    - `WebFetchURLSourceExcept object`

      The tool filter variant under which every result but the named
      tools' contributes.

  - `user_input: optional WebFetchURLSourceAll or WebFetchURLSourceNone`

    Whether URLs in user messages are fetchable: "all" or "none".

    - `WebFetchURLSourceAll object`

      The `url_sources` variant under which a source contributes in
      full: every result of the tool filter's source, or all user input.

    - `WebFetchURLSourceNone object`

      The `url_sources` variant under which a source contributes nothing:
      no result of the tool filter's source, or no user input.

### Web Search Result Block

- `WebSearchResultBlock object`
  - `type: "web_search_result"`

    default: web_search_result

  - `encrypted_content: string`
  - `page_age: string or null`
  - `title: string`
  - `url: string`

### Web Search Result Block Param

- `WebSearchResultBlockParam object`
  - `type: "web_search_result"`
  - `encrypted_content: string`
  - `title: string`
  - `url: string`
  - `page_age: optional string or null`

### Web Search Tool 20250305

- `WebSearchTool20250305 object`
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

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `max_uses: optional number or null`

    Maximum number of times the tool can be used in the API request.

    minimum: 1

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

  - `user_location: optional UserLocation or null`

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

### Web Search Tool 20260209

- `WebSearchTool20260209 object`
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

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `defer_loading: optional boolean`

    If true, tool will not be included in initial system prompt. Only loaded when returned via tool_reference from tool search.

  - `max_uses: optional number or null`

    Maximum number of times the tool can be used in the API request.

    minimum: 1

  - `strict: optional boolean`

    When true, guarantees schema validation on tool names and inputs

  - `user_location: optional UserLocation or null`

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

### Web Search Tool 20260318

- `WebSearchTool20260318 object`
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

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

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

  - `user_location: optional UserLocation or null`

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

### Web Search Tool Request Error Object

- `WebSearchToolRequestErrorObject object`, described above

### Web Search Tool Result Block

- `WebSearchToolResultBlock object`
  - `type: "web_search_tool_result"`

    default: web_search_tool_result

  - `caller: DirectCaller or ServerToolCaller or ServerToolCaller20260120`

    default: {"type":"direct"}

    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `content: WebSearchToolResultBlockContent`
    - `WebSearchToolResultErrorObject object`, described above
    - `array of WebSearchResultBlock`
      - `type: "web_search_result"`

        default: web_search_result

      - `encrypted_content: string`
      - `page_age: string or null`
      - `title: string`
      - `url: string`
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Web Search Tool Result Block Content

- `WebSearchToolResultBlockContent = WebSearchToolResultErrorObject or array of WebSearchResultBlock`
  - `WebSearchToolResultErrorObject object`, described above
  - `array of WebSearchResultBlock`
    - `type: "web_search_result"`

      default: web_search_result

    - `encrypted_content: string`
    - `page_age: string or null`
    - `title: string`
    - `url: string`

### Web Search Tool Result Block Param

- `WebSearchToolResultBlockParam object`
  - `type: "web_search_tool_result"`
  - `content: WebSearchToolResultBlockParamContent`
    - `WebSearchToolResultBlockItem = array of WebSearchResultBlockParam`, described above
    - `WebSearchToolRequestErrorObject object`, described above
  - `tool_use_id: string`

    pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

  - `cache_control: optional CacheControlEphemeral or null`

    Create a cache control breakpoint at this content block.

    - `type: "ephemeral"`
    - `ttl: optional "5m" or "1h"`

      The time-to-live for the cache control breakpoint.

      This may be one the following values:

      - `5m`: 5 minutes
      - `1h`: 1 hour

      Defaults to `5m`. See [prompt caching pricing](../api-guides/build-with-claude/prompt-caching.md) for details.

      - `"5m"`
      - `"1h"`
  - `caller: optional DirectCaller or ServerToolCaller or ServerToolCaller20260120`
    - `DirectCaller object`

      Tool invocation directly from the model.

      - `type: "direct"`
    - `ServerToolCaller object`

      Tool invocation generated by a server-side tool.

      - `type: "code_execution_20250825"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

    - `ServerToolCaller20260120 object`
      - `type: "code_execution_20260120"`
      - `tool_id: string`

        pattern: `^srvtoolu_[a-zA-Z0-9_]+$`

### Web Search Tool Result Block Param Content

- `WebSearchToolResultBlockParamContent = array of WebSearchResultBlockParam or WebSearchToolRequestErrorObject`
  - `WebSearchToolResultBlockItem = array of WebSearchResultBlockParam`, described above
  - `WebSearchToolRequestErrorObject object`, described above

### Web Search Tool Result Error Code

- `WebSearchToolResultErrorCode = "invalid_tool_input" or "unavailable" or "max_uses_exceeded" or 3 more`
  - `"invalid_tool_input"`
  - `"unavailable"`
  - `"max_uses_exceeded"`
  - `"too_many_requests"`
  - `"query_too_long"`
  - `"request_too_large"`

### Web Search Tool Result Error Object

- `WebSearchToolResultErrorObject object`, described above

## Errors

### available_tools_limit_exceeded

HTTP status 400

- `error_code: "available_tools_limit_exceeded"`

  The tools available after a message exceed a limit on their number or their size.

  - `details: AvailableToolsLimitExceededErrorDetails`
    - `error_code: "available_tools_limit_exceeded"`

### compaction_block_ambiguous

HTTP status 400

- `error_code: "compaction_block_ambiguous"`

  `messages` holds more than one `compaction` block with content. Send only the block the conversation returned last.

  - `details: CompactionBlockAmbiguousErrorDetails`
    - `error_code: "compaction_block_ambiguous"`

### compaction_block_misplaced

HTTP status 400

- `error_code: "compaction_block_misplaced"`

  The `compaction` block is not the first block of the conversation, or is in a `system` message.

  - `details: CompactionBlockMisplacedErrorDetails`
    - `error_code: "compaction_block_misplaced"`

### compaction_content_mismatch

HTTP status 400

- `error_code: "compaction_content_mismatch"`

  The `compaction` block's `content` differs from the text its `signature` recorded.

  - `details: CompactionContentMismatchErrorDetails`
    - `error_code: "compaction_content_mismatch"`

### compaction_incomplete_turn

HTTP status 400

- `error_code: "compaction_incomplete_turn"`

  The compaction request ends on an `assistant` turn that is not finished.

  - `details: CompactionIncompleteTurnErrorDetails`
    - `error_code: "compaction_incomplete_turn"`

### compaction_nothing_to_summarize

HTTP status 400

- `error_code: "compaction_nothing_to_summarize"`

  `messages` holds no `user` or `assistant` content to summarize or adopt.

  - `details: CompactionNothingToSummarizeErrorDetails`
    - `error_code: "compaction_nothing_to_summarize"`

### compaction_signature_invalid

HTTP status 400

- `error_code: "compaction_signature_invalid"`

  The `compaction` block's `signature` does not verify.

  - `details: CompactionSignatureInvalidErrorDetails`
    - `error_code: "compaction_signature_invalid"`

### compaction_too_many_tool_references

HTTP status 400

- `error_code: "compaction_too_many_tool_references"`

  The conversation references more distinct tools than a `compaction` block can record.

  - `details: CompactionTooManyToolReferencesErrorDetails`
    - `error_code: "compaction_too_many_tool_references"`

### compaction_tool_changes_mismatch

HTTP status 400

- `error_code: "compaction_tool_changes_mismatch"`

  The `compaction` block's `tool_changes` differs from what was returned with the block.

  - `details: CompactionToolChangesMismatchErrorDetails`
    - `error_code: "compaction_tool_changes_mismatch"`

### document_text_limit_exceeded

HTTP status 400

- `error_code: "document_text_limit_exceeded"`

  The request's PDFs hold too much text, or its cited documents and web search results could be split into too many sentences. Send less text.

  - `details: DocumentTextLimitExceededErrorDetails`
    - `error_code: "document_text_limit_exceeded"`

### image_dimensions_too_large

HTTP status 400

- `error_code: "image_dimensions_too_large"`

  The longest side of one or more images in the request exceeds the image size limit. Scale each image in `paths` so that neither side exceeds `max_side_length_pixels`, or remove it, then retry.

  - `details: ImageDimensionsTooLargeErrorDetails`
    - `error_code: "image_dimensions_too_large"`
    - `max_side_length_pixels: number`

      The limit the images exceeded: the largest width or height, in pixels, that an image on this request may have.

    - `paths: array of string`

      The position of every image over the limit, in the order you sent them, nested blocks included, such as `messages.0.content.1`, or `messages.0.content.1.content.0` for an image in a `tool_result` block.

### media_download_failed

HTTP status 400

- `error_code: "media_download_failed"`

  One or more images or documents in the request could not be downloaded from their URLs, and trying again is not expected to help. Fix the URL of each block in `paths`, send its content another way, or remove it, then retry.

  - `details: MediaDownloadFailedErrorDetails`
    - `error_code: "media_download_failed"`
    - `paths: array of string`

      The position of every image or document block you sent that failed with this code, in the order you sent them, nested blocks included, such as `messages.0.content.1`, or `messages.0.content.1.content.0` for a block in a `tool_result` block.

### media_processing_failed

HTTP status 400

- `error_code: "media_processing_failed"`

  The content of one or more images or documents in the request is corrupt, is not the kind of file that the block takes, or cannot be rendered. Replace or remove each block in `paths`, then retry. Token counting stops at the first PDF that fails, and then lists only that block.

  - `details: MediaProcessingFailedErrorDetails`
    - `error_code: "media_processing_failed"`
    - `paths: array of string`

      The position of every image or document block you sent that failed with this code, in the order you sent them, nested blocks included, such as `messages.0.content.1`, or `messages.0.content.1.content.0` for a block in a `tool_result` block.

### thread_already_continued

HTTP status 400

- `error_code: "thread_already_continued"`

  The response that `previous_message_id` names has already been continued, and each response can be continued only once. Continue from the Thread's most recent response `id`.

  - `details: ThreadAlreadyContinuedErrorDetails`
    - `error_code: "thread_already_continued"`

### thread_continue_in_flight

HTTP status 400

- `error_code: "thread_continue_in_flight"`

  Another request is still continuing from the same `previous_message_id`. Wait for it to complete and continue from its response `id`, or replay the full conversation with `thread: {"type": "create"}`.

  - `details: ThreadContinueInFlightErrorDetails`
    - `error_code: "thread_continue_in_flight"`

### thread_fingerprint_mismatch

HTTP status 400

- `error_code: "thread_fingerprint_mismatch"`

  A field that must stay the same across a Thread's turns differs from the value stored with the Thread; the message names each such field. Send the stored values, or replay the full conversation with `thread: {"type": "create"}` to change them.

  - `details: ThreadFingerprintMismatchErrorDetails`
    - `error_code: "thread_fingerprint_mismatch"`

### thread_unsupported_request

HTTP status 400

- `error_code: "thread_unsupported_request"`

  The request combines `thread` with a request field or an organization setting that Threads do not support; `unsupported`, when present, names it. Send the full conversation without `thread`, or change that field.

  - `details: ThreadUnsupportedRequestErrorDetails`
    - `error_code: "thread_unsupported_request"`
    - `unsupported: optional array of ThreadUnsupportedFeatureName or null`

      Each entry names a request field or an organization setting that Threads do not support. On a value you do not recognize, send the full conversation without `thread`.

      - `"cache_control"`
      - `"context_management"`
      - `"fallbacks"`
      - `"hipaa"`
      - `"inference_hooks"`
      - `"thinking"`

### tool_name_conflict

HTTP status 400

- `error_code: "tool_name_conflict"`

  A tool made available in `messages` takes a name that an available tool of another kind, or of another MCP server, already holds.

  - `details: ToolNameConflictErrorDetails`
    - `error_code: "tool_name_conflict"`

### tool_reference_unresolved

HTTP status 400

- `error_code: "tool_reference_unresolved"`

  A tool change or MCP tool listing references a tool or MCP server that is not defined at that position in the conversation.

  - `details: ToolReferenceUnresolvedErrorDetails`
    - `error_code: "tool_reference_unresolved"`

### thread_not_found

HTTP status 404

- `error_code: "thread_not_found"`

  No usable Thread state was found for `previous_message_id`. Replay the full conversation with `thread: {"type": "create"}` to start a new Thread.

  - `details: ThreadNotFoundErrorDetails`
    - `error_code: "thread_not_found"`

### schema_compilation_rate_limit_exceeded

HTTP status 429

- `error_code: "schema_compilation_rate_limit_exceeded"`

  The request's JSON schemas can't be compiled now, usually because the organization reached its schema compilation limit. Retry after the time in the `retry-after` header.

  - `details: SchemaCompilationRateLimitExceededErrorDetails`
    - `error_code: "schema_compilation_rate_limit_exceeded"`

### compaction_unavailable

HTTP status 529

- `error_code: "compaction_unavailable"`

  The compaction could not be completed for a transient server reason. Retry the request.

  - `details: CompactionUnavailableErrorDetails`
    - `error_code: "compaction_unavailable"`

## Messages › Batches

### Create a Message Batch

**POST** `/v1/messages/batches`

Send a batch of Message creation requests.

The Message Batches API can be used to process multiple Messages API requests at once. Once a Message Batch is created, it begins processing immediately. Batches can take up to 24 hours to complete.

Learn more about the Message Batches API in our [user guide](../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](messages/batches/create.md)

### Retrieve a Message Batch

**GET** `/v1/messages/batches/{message_batch_id}`

This endpoint is idempotent and can be used to poll for Message Batch completion. To access the results of a Message Batch, make a request to the `results_url` field in the response.

Learn more about the Message Batches API in our [user guide](../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](messages/batches/retrieve.md)

### List Message Batches

**GET** `/v1/messages/batches`

List all Message Batches within a Workspace. Most recently created batches are returned first.

Learn more about the Message Batches API in our [user guide](../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](messages/batches/list.md)

### Cancel a Message Batch

**POST** `/v1/messages/batches/{message_batch_id}/cancel`

Batches may be canceled any time before processing ends. Once cancellation is initiated, the batch enters a `canceling` state, at which time the system may complete any in-progress, non-interruptible requests before finalizing cancellation.

The number of canceled requests is specified in `request_counts`. To determine which requests were canceled, check the individual results within the batch. Note that cancellation may not result in any canceled requests if they were non-interruptible.

Learn more about the Message Batches API in our [user guide](../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](messages/batches/cancel.md)

### Delete a Message Batch

**DELETE** `/v1/messages/batches/{message_batch_id}`

Delete a Message Batch.

Message Batches can only be deleted once they've finished processing. If you'd like to delete an in-progress batch, you must first cancel it.

Learn more about the Message Batches API in our [user guide](../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](messages/batches/delete.md)

### Retrieve Message Batch results

**GET** `/v1/messages/batches/{message_batch_id}/results`

Streams the results of a Message Batch as a `.jsonl` file.

Each line in the file is a JSON object containing the result of a single request in the Message Batch. Results are not guaranteed to be in the same order as requests. Use the `custom_id` field to match results to requests.

Learn more about the Message Batches API in our [user guide](../api-guides/build-with-claude/batch-processing.md)

[Parameters, response and examples](messages/batches/results.md)
