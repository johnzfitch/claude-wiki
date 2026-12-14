---
title: "Events - Claude API Reference"
source_url: "https://platform.claude.com/docs/en/api/beta/sessions/events"
category: "04-API-Reference/Endpoints"
fetched_at: "2026-12-14T06:30:57Z"
tags: ["api"]
---

Claude PlatformAmazon BedrockClaude Platform

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

1.  [API reference](http.md)
2.  [Beta](platform-claude-com-http-beta.md)
3.  [Sessions](https://platform.claude.com/docs/en/api/http/beta/sessions)

# Events

Copy page



API version 2026-10-21

Claude PlatformAmazon BedrockClaude Platform

cURLCLITypeScriptPythonJavaGoRubyC#PHPcURL

##### [List Events](https://platform.claude.com/docs/en/api/http/beta/sessions/events/list)

GET/v1/sessions/{session_id}/events

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Send Events](https://platform.claude.com/docs/en/api/http/beta/sessions/events/send)

POST/v1/sessions/{session_id}/events

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### [Stream Events](https://platform.claude.com/docs/en/api/http/beta/sessions/events/stream)

GET/v1/sessions/{session_id}/events/stream

Requires `anthropic-beta: ``managed-agents-2026-04-01`. Learn [how to send beta headers](beta-headers.md).

##### Models



BetaManagedAgentsAgentAutoEvaluatedPermission = [BetaManagedAgentsAgentAutoEvaluatedPermissionAllow](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_agent_auto_evaluated_permission_allow) or [BetaManagedAgentsAgentAutoEvaluatedPermissionAsk](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_agent_auto_evaluated_permission_ask) or [BetaManagedAgentsAgentAutoEvaluatedPermissionDeny](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_agent_auto_evaluated_permission_deny)



The server's per-invocation judgement under the auto permission policy. Its type always equals the event's top-level evaluated_permission. Open union: clients must tolerate unknown variants.

One of the following:



BetaManagedAgentsAgentAutoEvaluatedPermissionAllow object{ type: "allow" }



The server judged the invocation safe to execute without client approval.

type: "allow"





BetaManagedAgentsAgentAutoEvaluatedPermissionAsk object{ type: "ask", reason_code }



The server reached no judgement; the invocation is held for client approval.

type: "ask"





reason_code: string



The judgement's grounds in registry-bound terms, for client branching and audit rather than end-user display. Open registry; currently "indeterminate" (no judgement was reached). Clients must tolerate values outside this set.

maxLength64



BetaManagedAgentsAgentAutoEvaluatedPermissionDeny object{ type: "deny", reason_code }



The server judged the invocation high-risk, or reached no judgement and did not hold it for client approval (for example, because the organization is out of credits or has reached a spend limit): it is not executed, and an error tool result is appended in its place.

type: "deny"





reason_code: string



The judgement's grounds in registry-bound terms. Open registry; currently "high_risk" (judged high-risk; the call does not run) and "indeterminate" (no judgement was reached; the call does not run). Clients must tolerate values outside this set.

maxLength64



BetaManagedAgentsAgentCustomToolUseEvent object{ type: "agent.custom_tool_use", id, input, 5 more }



Event emitted when the agent calls a custom tool. When `evaluated_permission` is present, act on it as soon as this event arrives, without waiting for `session.status_idle`: on `allow`, run the tool and send `user.custom_tool_result`; on `ask`, send `user.tool_confirmation`; on `deny`, do not run the tool. The session stays `running` while it has other work to do, so an idle event for this call can come much later, or never. When `evaluated_permission` is absent, no decision is shown and the server may have refused the call: run it only once a `session.status_idle` lists its id in `stop_reason.event_ids`, even if that takes a long time or never happens. In either case, the server can close a call before the client answers it, for example at an interrupt: a result for this event's id that the client did not send then appears on the thread that made the call. The call is then over: do not start the tool, stop it if it is running, and send nothing more for this id.



BetaManagedAgentsAgentEvaluatedPermission = "allow" or "ask" or "deny"



One of the following:

"allow"



"ask"



"deny"





BetaManagedAgentsAgentMCPToolResultEvent object{ type: "agent.mcp_tool_result", id, mcp_tool_use_id, 3 more }



Event representing the result of an MCP tool execution.



BetaManagedAgentsAgentMCPToolUseEvent object{ type: "agent.mcp_tool_use", id, input, 6 more }



Event emitted when the agent invokes a tool provided by an MCP server.



BetaManagedAgentsAgentMessageEvent object{ type: "agent.message", id, content, processed_at }



An agent response event in the session conversation.



BetaManagedAgentsAgentThinkingEvent object{ type: "agent.thinking", id, processed_at }



Indicates the agent is making forward progress via extended thinking. A progress signal, not a content carrier.

type: "agent.thinking"



id: string



Unique identifier for this event.



processed_at: string



Timestamp when this thinking was produced.

formatdate-time



BetaManagedAgentsAgentThreadContextCompactedEvent object{ type: "agent.thread_context_compacted", id, processed_at }



Indicates that context compaction (summarization) occurred during the session.

type: "agent.thread_context_compacted"



id: string



Unique identifier for this event.



processed_at: string



Timestamp when compaction was processed.

formatdate-time



BetaManagedAgentsAgentThreadMessageReceivedEvent object{ type: "agent.thread_message_received", id, content, 3 more }



Delivery event written to the target thread's input stream when an agent-to-agent message arrives.



BetaManagedAgentsAgentThreadMessageSentEvent object{ type: "agent.thread_message_sent", id, content, 3 more }



Observability event emitted to the sender's output stream when an agent-to-agent message is sent.



BetaManagedAgentsAgentToolEvaluation = [BetaManagedAgentsAgentToolEvaluationAlwaysAllow](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_agent_tool_evaluation_always_allow) or [BetaManagedAgentsAgentToolEvaluationAlwaysAsk](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_agent_tool_evaluation_always_ask) or [BetaManagedAgentsAgentToolEvaluationAuto](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_agent_tool_evaluation_auto)



Names the resolved permission_policy that produced evaluated_permission, and under auto carries the judgement. Open union: clients must tolerate unknown variants.

One of the following:



BetaManagedAgentsAgentToolEvaluationAlwaysAllow object{ type: "always_allow" }



The resolved permission_policy was always_allow; accompanies evaluated_permission "allow".

type: "always_allow"





BetaManagedAgentsAgentToolEvaluationAlwaysAsk object{ type: "always_ask" }



The resolved permission_policy was always_ask; accompanies evaluated_permission "ask".

type: "always_ask"





BetaManagedAgentsAgentToolEvaluationAuto object{ type: "auto", evaluated_permission }



The resolved permission_policy was auto: the server judged this invocation individually.

type: "auto"





evaluated_permission: [BetaManagedAgentsAgentAutoEvaluatedPermission](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_agent_auto_evaluated_permission)



The server's judgement for this invocation.

One of the following:



BetaManagedAgentsAgentToolResultEvent object{ type: "agent.tool_result", id, processed_at, 3 more }



Event representing the result of an agent tool execution.



BetaManagedAgentsAgentToolUseEvent object{ type: "agent.tool_use", id, input, 5 more }



Event emitted when the agent invokes a built-in agent tool.



BetaManagedAgentsBase64DocumentSource object{ type: "base64", data, media_type }



Base64-encoded document data.

type: "base64"





data: string



Base64-encoded document data.

minLength1



media_type: string



MIME type of the document (e.g., "application/pdf").

minLength1



BetaManagedAgentsBase64ImageSource object{ type: "base64", data, media_type }



Base64-encoded image data.

type: "base64"





data: string



Base64-encoded image data.

minLength1



media_type: string



MIME type of the image (e.g., "image/png", "image/jpeg", "image/gif", "image/webp").

minLength1



BetaManagedAgentsBillingErrorObject object{ type: "billing_error", message, retry_status }



The caller's organization or workspace cannot make model requests — out of credits or spend limit reached. Retrying with the same credentials will not succeed; the caller must resolve the billing state.



BetaManagedAgentsCompactionLimitReachedErrorObject object{ type: "compaction_limit_reached_error", message, retry_status }



The turn stopped because the context was compacted the maximum number of times in a row without the model producing a message or a tool call, not because a request failed. The thread goes idle with `stop_reason: retries_exhausted` (a child thread then terminates); the next `user.message` starts a new turn. If the session has `async_tools` enabled, the thread can stay `running` first. It can also go idle with `requires_action`, without terminating, if a tool call still waits on the client.



BetaManagedAgentsCredentialHostUnreachableErrorObject object{ type: "credential_host_unreachable_error", credential_id, message, 2 more }



An `environment_variable` credential's `auth.networking.allowed_hosts` includes a host the environment's network policy does not permit.



BetaManagedAgentsDocumentBlock object{ type: "document", source, context, title }



Document content, either specified directly as base64 data, as text, or as a reference via a URL.



BetaManagedAgentsEventParams = [BetaManagedAgentsUserMessageEventParams](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_user_message_event_params) or [BetaManagedAgentsUserInterruptEventParams](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_user_interrupt_event_params) or [BetaManagedAgentsUserToolConfirmationEventParams](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_user_tool_confirmation_event_params) or 4 more



Union type for event parameters that can be sent to a session.

One of the following:



BetaManagedAgentsFileDocumentSource object{ type: "file", file_id }



Document referenced by file ID.

type: "file"





file_id: string



ID of a previously uploaded file.

minLength1



BetaManagedAgentsFileImageSource object{ type: "file", file_id }



Image referenced by file ID.

type: "file"





file_id: string



ID of a previously uploaded file.

minLength1



BetaManagedAgentsFileNotFoundErrorObject object{ type: "file_not_found_error", content_index, event_id, 2 more }



The agent went on without an image or document, because its File no longer exists or the session cannot access it.



BetaManagedAgentsFileRubric object{ type: "file", file_id }



Rubric referenced by a file uploaded via the Files API.

type: "file"



file_id: string



ID of the rubric file.



BetaManagedAgentsFileRubricParams object{ type: "file", file_id }



Rubric referenced by a file uploaded via the Files API.

type: "file"



file_id: string



ID of the rubric file.



BetaManagedAgentsImageBlock object{ type: "image", source }



Image content specified directly as base64 data or as a reference via a URL.



BetaManagedAgentsImageDimensionsTooLargeErrorObject object{ type: "image_dimensions_too_large_error", content_index, event_id, 2 more }



The agent went on without an image, because its width or height is over the limit. The limit is lower on a model request with many images.



BetaManagedAgentsMaxWorkflowRunsWorkflowRunErrorObject object{ type: "max_workflow_runs_error", message }



No run was created, because the session was at its limit of open workflow runs, which are runs that have not ended. Only `workflow_run.error` carries this type.

type: "max_workflow_runs_error"



message: string



Short explanation written by the server. It never contains content from the run or its agents.



BetaManagedAgentsMCPAuthenticationFailedErrorObject object{ type: "mcp_authentication_failed_error", mcp_server_name, message, retry_status }



Authentication to an MCP server failed.



BetaManagedAgentsMCPConnectionFailedErrorObject object{ type: "mcp_connection_failed_error", mcp_server_name, message, retry_status }



Failed to connect to an MCP server.



BetaManagedAgentsMediaDownloadFailedErrorObject object{ type: "media_download_failed_error", content_index, event_id, 2 more }



The agent went on without an image or document, because its URL could not be downloaded.



BetaManagedAgentsMediaProcessingFailedErrorObject object{ type: "media_processing_failed_error", content_index, event_id, 2 more }



The agent went on without an image or document, because its content could not be read.



BetaManagedAgentsMediaRejectedErrorObject object{ type: "media_rejected_error", content_index, event_id, 2 more }



The agent went on without an image or document, because a model request was rejected for a cause that has no type of its own. The image or document may be fine.



BetaManagedAgentsModelOverloadedErrorObject object{ type: "model_overloaded_error", message, retry_status }



The model is currently overloaded. Emitted after automatic retries are exhausted.



BetaManagedAgentsModelRateLimitedErrorObject object{ type: "model_rate_limited_error", message, retry_status }



The model request was rate-limited.



BetaManagedAgentsModelRequestFailedErrorObject object{ type: "model_request_failed_error", message, retry_status }



A model request failed for a reason other than overload or rate-limiting.



BetaManagedAgentsPlainTextDocumentSource object{ type: "text", data, media_type }



Plain text document content.

type: "text"





data: string



The plain text content.

minLength1

media_type: "text/plain"



MIME type of the text content. Must be "text/plain".



BetaManagedAgentsProgramWorkflowRunErrorObject object{ type: "program_error", message }



The plan, a program that the agent wrote, failed, or the server refused it.

type: "program_error"



message: string



Short explanation written by the server. It never contains content from the run or its agents.



BetaManagedAgentsRedactedBlock object{ type: "redacted" }



Placeholder for content withheld by Anthropic model policy.

type: "redacted"





BetaManagedAgentsRepositoryAuthenticationErrorObject object{ type: "repository_authentication_error", message, repository_url, retry_status }



The repository host rejected the credentials, or required credentials and received none.



BetaManagedAgentsRepositoryCheckoutErrorObject object{ type: "repository_checkout_error", message, repository_url, retry_status }



The requested branch or commit does not exist in the repository.



BetaManagedAgentsRepositoryCloneErrorObject object{ type: "repository_clone_error", message, repository_url, retry_status }



The repository could not be cloned.



BetaManagedAgentsRepositoryForbiddenErrorObject object{ type: "repository_forbidden_error", message, repository_url, retry_status }



The repository host refused access to the repository.



BetaManagedAgentsRepositoryNotFoundErrorObject object{ type: "repository_not_found_error", message, repository_url, retry_status }



The repository host reported the repository as not found.



BetaManagedAgentsRetryStatusExhausted object{ type: "exhausted" }



This turn is dead and the session returns to idle. Client may send a new prompt. User messages that the agent has not yet read stay queued for a later turn. If the session has `async_tools` enabled, it can stay `running` with no time limit. The client can send a new prompt before it goes idle, which can end open tool calls. It can also go idle with `requires_action` if a tool call still waits on the client.

type: "exhausted"





BetaManagedAgentsRetryStatusRetrying object{ type: "retrying" }



The server is retrying automatically. Client should wait; the same error type may fire again as retrying, then once as exhausted when the retry budget runs out.

type: "retrying"





BetaManagedAgentsRetryStatusTerminal object{ type: "terminal" }



The session encountered a terminal error and will transition to `terminated` state.

type: "terminal"





BetaManagedAgentsSearchResultBlock object{ type: "search_result", citations, content, 2 more }



A block containing a web search result.

type: "search_result"





citations: [BetaManagedAgentsSearchResultCitations](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_search_result_citations) { enabled }



Citation settings for this search result.

enabled: boolean



Whether citations are enabled for this search result.



content: array of [BetaManagedAgentsSearchResultContent](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_search_result_content) { type: "text", text }



Array of text content blocks from the search result.

type: "text"





text: string



The text content.

minLength1



source: string



The URL source of the search result.

minLength1



title: string



The title of the search result.

minLength1



BetaManagedAgentsSearchResultCitations object{ enabled }



Citation settings for a search result.

enabled: boolean



Whether citations are enabled for this search result.



BetaManagedAgentsSearchResultContent object{ type: "text", text }



Text content within a search result.

type: "text"





text: string



The text content.

minLength1



BetaManagedAgentsSendSessionEvents object{ data }



Events that were successfully sent to the session.



BetaManagedAgentsSessionBudgetReached object{ type: "budget_reached" }



The agent stopped because the session's tracked list cost reached its budget, or because its usage includes a model with no list price (which the budget cannot measure). Raise the budget to continue — or, if raising is rejected because a model has no list price, remove the budget.

type: "budget_reached"





BetaManagedAgentsSessionDeletedEvent object{ type: "session.deleted", id, processed_at }



Emitted when a session has been deleted. Terminates any active event stream — no further events will be emitted for this session.

type: "session.deleted"



id: string



Unique identifier for this event.



processed_at: string



Timestamp when the session was deleted.

formatdate-time



BetaManagedAgentsSessionEndTurn object{ type: "end_turn" }



The agent completed its turn naturally and is ready for the next user message.

type: "end_turn"





BetaManagedAgentsSessionErrorEvent object{ type: "session.error", id, error, processed_at }



An error event indicating a problem occurred during session execution.



BetaManagedAgentsSessionEvent = [BetaManagedAgentsUserMessageEvent](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_user_message_event) or [BetaManagedAgentsUserInterruptEvent](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_user_interrupt_event) or [BetaManagedAgentsUserToolConfirmationEvent](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_user_tool_confirmation_event) or 39 more



Union type for all event types in a session.

One of the following:



BetaManagedAgentsSessionEventType = "user.message" or "user.interrupt" or "user.tool_confirmation" or 38 more



The `type` of a session event.

One of the following:



BetaManagedAgentsSessionRefusal object{ type: "refusal" }



The turn ended because the model's response was refused, for example by a safety classifier.

type: "refusal"





BetaManagedAgentsSessionRefusalStopDetails object{ type: "refusal", category, explanation }



Structured information about a refusal.

type: "refusal"





category: "cyber" or "bio" or "frontier_llm" or 3 more or null



The policy category that triggered the refusal, or `null` when there is no named category. New values can be added over time.

One of the following:

"cyber"



"bio"



"frontier_llm"



"reasoning_extraction"



"general_harms"



"cryptanalysis"



explanation: string or null



Human-readable explanation of the refusal, or `null` when none is available. The wording can change, so do not parse it.



BetaManagedAgentsSessionRequiresAction object{ type: "requires_action", event_ids }



The agent is idle waiting on one or more blocking user-input events (tool confirmation, custom tool result, etc.). Resolving all of them transitions the session back to running. If the session has `async_tools` enabled, it can also go back to running after some of them are resolved, after an accepted `user.message`, or with no input from the client.

type: "requires_action"



event_ids: array of string



The ids of events the agent is blocked on. Resolving fewer than all re-emits `session.status_idle` with the remainder. If the session has `async_tools` enabled, it can go to `running` first, and the next idle event can list other ids. Several idle events can list the same id, so execute each call only once.



BetaManagedAgentsSessionRetriesExhausted object{ type: "retries_exhausted" }



The turn ended because repeated errors exhausted the retry budget or an error escalated to `retry_status: 'exhausted'`.

type: "retries_exhausted"





BetaManagedAgentsSessionStatusIdleEvent object{ type: "session.status_idle", id, processed_at, 2 more }



Indicates the agent has paused and is awaiting user input.



BetaManagedAgentsSessionStatusRescheduledEvent object{ type: "session.status_rescheduled", id, processed_at }



Indicates the session is recovering from an error state and is rescheduled for execution.

type: "session.status_rescheduled"



id: string



Unique identifier for this event.



processed_at: string



Timestamp of status change.

formatdate-time



BetaManagedAgentsSessionStatusRunningEvent object{ type: "session.status_running", id, processed_at }



Indicates the session is actively running and the agent is working.

type: "session.status_running"



id: string



Unique identifier for this event.



processed_at: string



Timestamp of status change.

formatdate-time



BetaManagedAgentsSessionStatusTerminatedEvent object{ type: "session.status_terminated", id, processed_at }



Indicates the session has terminated, either due to an error or completion.

type: "session.status_terminated"



id: string



Unique identifier for this event.



processed_at: string



Timestamp of status change.

formatdate-time



BetaManagedAgentsSessionThreadCreatedEvent object{ type: "session.thread_created", id, agent_name, 3 more }



Emitted when a child thread is created. Written to the parent thread's output stream so clients observing the session see child creation.

type: "session.thread_created"



id: string



Unique identifier for this event.

agent_name: string



Name of the callable agent the thread runs.



processed_at: string



Timestamp when the thread was created.

formatdate-time

session_thread_id: string



Public `sthr_` ID of the newly created thread.

workflow_run_id: string or null



Identifier of the workflow run that created the thread, or `null` for any other thread.



BetaManagedAgentsSessionThreadStatusIdleEvent object{ type: "session.thread_status_idle", id, agent_name, 4 more }



A session thread has yielded and is awaiting input. Emitted on the thread's own stream and cross-posted to the primary stream for child threads.



BetaManagedAgentsSessionThreadStatusRescheduledEvent object{ type: "session.thread_status_rescheduled", id, agent_name, 2 more }



A session thread hit a transient error and is retrying automatically. Emitted on the thread's own stream and cross-posted to the primary stream for child threads.

type: "session.thread_status_rescheduled"



id: string



Unique identifier for this event.

agent_name: string



Name of the agent the thread runs.



processed_at: string



Timestamp of the status transition.

formatdate-time

session_thread_id: string



Public sthr\_ ID of the thread that is retrying.



BetaManagedAgentsSessionThreadStatusRunningEvent object{ type: "session.thread_status_running", id, agent_name, 2 more }



A session thread has begun executing. Emitted on the thread's own stream and cross-posted to the primary stream for child threads.

type: "session.thread_status_running"



id: string



Unique identifier for this event.

agent_name: string



Name of the agent the thread runs.



processed_at: string



Timestamp of the status transition.

formatdate-time

session_thread_id: string



Public sthr\_ ID of the thread that started running.



BetaManagedAgentsSessionThreadStatusTerminatedEvent object{ type: "session.thread_status_terminated", id, agent_name, 2 more }



A session thread has terminated and will accept no further input. Emitted on the thread's own stream and cross-posted to the primary stream for child threads.

type: "session.thread_status_terminated"



id: string



Unique identifier for this event.

agent_name: string



Name of the agent the thread runs.



processed_at: string



Timestamp of the status transition.

formatdate-time

session_thread_id: string



Public sthr\_ ID of the thread that terminated.



BetaManagedAgentsSessionUsageSnapshot object{ active_seconds, cache_creation, cache_read_input_tokens, 4 more }



Point-in-time snapshot of a session's cumulative usage.



BetaManagedAgentsSpanModelRequestEndEvent object{ type: "span.model_request_end", id, is_error, 3 more }



Emitted when a model request completes.



BetaManagedAgentsSpanModelRequestStartEvent object{ type: "span.model_request_start", id, processed_at }



Emitted when a model request is initiated by the agent.

type: "span.model_request_start"



id: string



Unique identifier for this event.



processed_at: string



Timestamp when the model request started.

formatdate-time



BetaManagedAgentsSpanModelUsage object{ cache_creation_input_tokens, cache_read_input_tokens, input_tokens, 2 more }



Token usage for a single model request.



cache_creation_input_tokens: number



Tokens used to create prompt cache in this request.

formatint32



cache_read_input_tokens: number



Tokens read from prompt cache in this request.

formatint32



input_tokens: number



Input tokens consumed by this request.

formatint32



output_tokens: number



Output tokens generated by this request.

formatint32



speed: optional "standard" or "fast" or null



Inference speed tier this request actually ran at. Mirrors `usage.speed` on /v1/messages. Only present when the fast-mode beta is active.

One of the following:

"standard"



"fast"





BetaManagedAgentsSpanOutcomeEvaluationEndEvent object{ type: "span.outcome_evaluation_end", id, explanation, 6 more }



Emitted when an outcome evaluation cycle completes. Carries the verdict and aggregate token usage. A verdict of `needs_revision` means another evaluation cycle follows; `satisfied`, `max_iterations_reached`, `failed`, or `interrupted` are terminal — no further evaluation cycles follow.



BetaManagedAgentsSpanOutcomeEvaluationOngoingEvent object{ type: "span.outcome_evaluation_ongoing", id, iteration, 2 more }



Periodic heartbeat emitted while an outcome evaluation cycle is in progress. Distinguishes 'evaluation is actively running' from 'evaluation is stuck' between the corresponding `span.outcome_evaluation_start` and `span.outcome_evaluation_end` events.

type: "span.outcome_evaluation_ongoing"



id: string



Unique identifier for this event.



iteration: number



0-indexed revision cycle, matching the corresponding `span.outcome_evaluation_start`.

formatint32

outcome_id: string



The `outc_` ID of the outcome being evaluated.



processed_at: string



Timestamp when this heartbeat was emitted.

formatdate-time



BetaManagedAgentsSpanOutcomeEvaluationStartEvent object{ type: "span.outcome_evaluation_start", id, iteration, 2 more }



Emitted when an outcome evaluation cycle begins.

type: "span.outcome_evaluation_start"



id: string



Unique identifier for this event.



iteration: number



0-indexed revision cycle. 0 is the first evaluation; 1 is the re-evaluation after the first revision; etc.

formatint32

outcome_id: string



The `outc_` ID of the outcome being evaluated.



processed_at: string



Timestamp when outcome evaluation started.

formatdate-time



BetaManagedAgentsStreamSessionEvents = [BetaManagedAgentsUserMessageEvent](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_user_message_event) or [BetaManagedAgentsUserInterruptEvent](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_user_interrupt_event) or [BetaManagedAgentsUserToolConfirmationEvent](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_user_tool_confirmation_event) or 41 more



Server-sent event in the session stream.

One of the following:



BetaManagedAgentsSystemMessageEventParams object{ type: "system.message", content }



Privileged context for the accompanying turn and all subsequent turns, appended to the session's system context as a `role: "system"` turn rather than replacing the top-level system prompt. At most one per request: it must be the final event and immediately follow the `user.message`, `user.tool_result`, or `user.custom_tool_result` it accompanies. Only supported on models that accept mid-conversation system messages.

type: "system.message"





content: array of [BetaManagedAgentsSystemContentBlock](https://platform.claude.com/docs/en/api/http/beta/sessions#beta_managed_agents_system_content_block) { type: "text", text }



System content blocks to append. Text-only.

type: "text"





text: string



The text content.

minLength1



BetaManagedAgentsTextBlock object{ type: "text", text }



Regular text content.

type: "text"





text: string



The text content.

minLength1



BetaManagedAgentsTextRubric object{ type: "text", content }



Rubric content provided inline as text.

type: "text"



content: string



Rubric content. Plain text or markdown — the grader treats it as freeform text.



BetaManagedAgentsTextRubricParams object{ type: "text", content }



Rubric content provided inline as text.

type: "text"





content: string



Rubric content. Plain text or markdown — the grader treats it as freeform text. Maximum 262144 characters.

maxLength262144



BetaManagedAgentsThreadLimitWorkflowRunErrorObject object{ type: "thread_limit_error", message }



The run exceeded the limit on the number of threads that a run can create.

type: "thread_limit_error"



message: string



Short explanation written by the server. It never contains content from the run or its agents.



BetaManagedAgentsTimeoutWorkflowRunErrorObject object{ type: "timeout_error", message }



The run reached its time limit.

type: "timeout_error"



message: string



Short explanation written by the server. It never contains content from the run or its agents.



BetaManagedAgentsToolUseLimitReachedErrorObject object{ type: "tool_use_limit_reached_error", message, retry_status }



The turn stopped at one of two limits on tool use, not because a request failed. One limit is on tool-use rounds (one model response that calls tools, plus running those tools, is one round). The other is on model responses in a row that each request a single tool call and are cut off by the model's output or context limit before the call is complete. None of those calls runs. `message` states the limit that applied. The thread goes idle with `stop_reason: retries_exhausted` (a child thread then terminates); the next `user.message` starts a new turn. If the session has `async_tools` enabled, the thread can stay `running` first. It can also go idle with `requires_action`, without terminating, if a tool call still waits on the client.



BetaManagedAgentsUnknownErrorObject object{ type: "unknown_error", message, retry_status }



An unknown or unexpected error occurred during session execution. A fallback variant; clients that don't recognize a new error code can match on `retry_status` and `message` alone.



BetaManagedAgentsUnknownWorkflowRunErrorObject object{ type: "unknown_error", message }



A failure that has no type of its own.

type: "unknown_error"



message: string



Short explanation written by the server. It never contains content from the run or its agents.



BetaManagedAgentsURLDocumentSource object{ type: "url", url }



Document referenced by URL.

type: "url"





url: string



URL of the document to fetch.

minLength1



BetaManagedAgentsURLImageSource object{ type: "url", url }



Image referenced by URL.

type: "url"





url: string



URL of the image to fetch.

minLength1



BetaManagedAgentsUserCustomToolResultEvent object{ type: "user.custom_tool_result", id, custom_tool_use_id, 4 more }



Event sent by the client providing the result of a custom tool execution.



BetaManagedAgentsUserCustomToolResultEventParams object{ type: "user.custom_tool_result", custom_tool_use_id, content, is_error }



Parameters for providing the result of a custom tool execution.



BetaManagedAgentsUserDefineOutcomeEvent object{ type: "user.define_outcome", id, description, 4 more }



Echo of a `user.define_outcome` input event. Carries the server-generated `outcome_id` that subsequent `span.outcome_evaluation_*` events reference.



BetaManagedAgentsUserDefineOutcomeEventParams object{ type: "user.define_outcome", description, rubric, max_iterations }



Parameters for defining an outcome the agent should work toward. The agent begins work on receipt.



BetaManagedAgentsUserInterruptEvent object{ type: "user.interrupt", id, processed_at, session_thread_id }



An interrupt event that pauses agent execution and returns control to the user.

type: "user.interrupt"



id: string



Unique identifier for this event.



processed_at: optional string or null



Timestamp when the interrupt was processed.

formatdate-time

session_thread_id: optional string or null



If absent, interrupts every non-archived thread in a multiagent session (or the primary alone in a single-agent session). If present, interrupts only the named thread.



BetaManagedAgentsUserInterruptEventParams object{ type: "user.interrupt", session_thread_id }



Parameters for sending an interrupt to pause the agent.

type: "user.interrupt"



session_thread_id: optional string or null



If absent, interrupts every non-archived thread in a multiagent session (or the primary alone in a single-agent session). If present, interrupts only the named thread.



BetaManagedAgentsUserMessageEvent object{ type: "user.message", id, content, processed_at }



A user message event in the session conversation.



BetaManagedAgentsUserMessageEventParams object{ type: "user.message", content }



Parameters for sending a user message to the session.



BetaManagedAgentsUserToolConfirmationEvent object{ type: "user.tool_confirmation", id, result, 4 more }



A tool confirmation event that approves or denies a pending tool execution.



BetaManagedAgentsUserToolConfirmationEventParams object{ type: "user.tool_confirmation", result, tool_use_id, deny_message }



Parameters for confirming or denying a tool execution request.

type: "user.tool_confirmation"





result: "allow" or "deny"



The confirmation result: 'allow' or 'deny'.

One of the following:

"allow"



"deny"





tool_use_id: string



The id of the `agent.tool_use`, `agent.mcp_tool_use` or `agent.custom_tool_use` event this confirmation answers. That event has `evaluated_permission` `ask`. Answer as soon as it arrives. A `session.status_idle` [event's](beta-sessions-events-list.md#beta_managed_agents_session_requires_action.event_ids) `stop_reason.event_ids` field can also list the id, but that event can come much later, or never.

minLength1

maxLength128



deny_message: optional string or null



Optional message providing context for a 'deny' decision. Only allowed when result is 'deny'.

maxLength10000



BetaManagedAgentsUserToolResultEventParams object{ type: "user.tool_result", tool_use_id, content, is_error }



Parameters for providing the result of an agent-toolset tool execution. Only valid on `self_hosted` environments, where sandbox-routed tools are executed by the client rather than the server.



BetaManagedAgentsWorkflowRunCreatedEvent object{ type: "workflow_run.created", id, description, 4 more }



A workflow run was created. A workflow run is background work that the session's agent starts. Emitted once per run, before the run's other `workflow_run.*` events.



BetaManagedAgentsWorkflowRunErrorEvent object{ type: "workflow_run.error", id, error, 2 more }



A workflow run met an error, or an error kept a run from being created. A run that ends with a `result.type` of `error` emits this event before its `workflow_run.status_ended`, with the same `error`.

type: "workflow_run.error"



id: string



Unique identifier for this event.



error: [BetaManagedAgentsWorkflowRunErrorObject](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_workflow_run_error_object)



Why the run did not finish, or was not created.

One of the following:



processed_at: string



Timestamp when this event was processed.

formatdate-time

workflow_run_id: string or null



Identifier of the run that met the error, or `null` when the error kept a run from being created.



BetaManagedAgentsWorkflowRunErrorObject = [BetaManagedAgentsTimeoutWorkflowRunErrorObject](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_timeout_workflow_run_error_object) or [BetaManagedAgentsProgramWorkflowRunErrorObject](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_program_workflow_run_error_object) or [BetaManagedAgentsUnknownWorkflowRunErrorObject](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_unknown_workflow_run_error_object) or 2 more



Why a workflow run did not finish, or was not created. More types may be added. On `workflow_run.status_ended`, for a `type` you do not recognize, rely on the event's `result.type`.

One of the following:



BetaManagedAgentsWorkflowRunPhase object{ id, description, name }



A phase that a workflow run's plan declares.

id: string



Unique identifier for the phase.

description: string or null



Description that the agent gave the phase, passed on as written, or `null` if it gave none.

name: string



Name that the agent gave the phase, passed on as written.



BetaManagedAgentsWorkflowRunPhaseEndedEvent object{ type: "workflow_run.phase_ended", id, phase_started_id, 3 more }



A workflow run's plan left a phase, or the run's end closed it. Emitted once for every `workflow_run.phase_started` event, before the run's `workflow_run.status_ended` event. The event does not say whether the plan finished the phase's work, or why it left.

type: "workflow_run.phase_ended"



id: string



Unique identifier for this event.

phase_started_id: string



Identifier of the `workflow_run.phase_started` event that opened the phase.



processed_at: string



Timestamp when this event was processed.

formatdate-time

workflow_run_id: string



Identifier of the run. The same value is on all of the run's `workflow_run.*` events.

workflow_run_phase_id: string



Identifier of the phase, as in `phases` on the run's `workflow_run.created` event.



BetaManagedAgentsWorkflowRunPhaseStartedEvent object{ type: "workflow_run.phase_started", id, processed_at, 2 more }



A workflow run's plan entered a phase.

type: "workflow_run.phase_started"



id: string



Unique identifier for this event.



processed_at: string



Timestamp when this event was processed.

formatdate-time

workflow_run_id: string



Identifier of the run. The same value is on all of the run's `workflow_run.*` events.

workflow_run_phase_id: string



Identifier of the phase, as in `phases` on the run's `workflow_run.created` event.



BetaManagedAgentsWorkflowRunResult = [BetaManagedAgentsWorkflowRunResultCompleted](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_workflow_run_result_completed) or [BetaManagedAgentsWorkflowRunResultErrorObject](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_workflow_run_result_error_object) or [BetaManagedAgentsWorkflowRunResultStopped](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_workflow_run_result_stopped)



How a workflow run ended.

One of the following:



BetaManagedAgentsWorkflowRunResultCompleted object{ type: "completed" }



The run's plan, a program that the agent wrote, finished. This does not say whether the work succeeded.

type: "completed"





BetaManagedAgentsWorkflowRunResultErrorObject object{ type: "error", error }



The run failed or reached its time limit.

type: "error"





error: [BetaManagedAgentsWorkflowRunErrorObject](https://platform.claude.com/docs/en/api/http/beta/sessions/events#beta_managed_agents_workflow_run_error_object)



Why the run did not finish.

One of the following:



BetaManagedAgentsWorkflowRunResultStopped object{ type: "stopped" }



The agent stopped the run.

type: "stopped"





BetaManagedAgentsWorkflowRunStatusEndedEvent object{ type: "workflow_run.status_ended", id, processed_at, 2 more }



A workflow run ended. Emitted once per run, as the last of the run's `workflow_run.*` events.



BetaManagedAgentsWorkflowRunStatusIdleEvent object{ type: "workflow_run.status_idle", id, processed_at, workflow_run_id }



A workflow run is idle. Emitted each time the run goes idle, whatever the cause. If the run ends while idle, no `workflow_run.status_running` comes between this event and its `workflow_run.status_ended`.

type: "workflow_run.status_idle"



id: string



Unique identifier for this event.



processed_at: string



Timestamp when this event was processed.

formatdate-time

workflow_run_id: string



Identifier of the run. The same value is on all of the run's `workflow_run.*` events.



BetaManagedAgentsWorkflowRunStatusRunningEvent object{ type: "workflow_run.status_running", id, processed_at, workflow_run_id }



A workflow run is running. Emitted when the run starts to execute, and each time it resumes after being idle. A run that starts idle emits `workflow_run.status_idle` first.

type: "workflow_run.status_running"



id: string



Unique identifier for this event.



processed_at: string



Timestamp when this event was processed.

formatdate-time

workflow_run_id: string



Identifier of the run. The same value is on all of the run's `workflow_run.*` events.
