---
title: "Troubleshoot Claude API calls from limited sandboxes - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls/troubleshooting"
category: "04-API-Reference/Other"
fetched_at: "2026-12-19T06:26:38Z"
tags: ["api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Environments](managed-agents-environments.md)
4.  [Claude API restrictions](managed-agents-limited-sandbox-api-calls.md)

# Troubleshoot Claude API calls from limited sandboxes

Match an error from a Claude API call in a limited cloud sandbox to its cause and fix.

These fixes apply to calls that code in a `limited` cloud sandbox makes to the Claude API. [How the Claude API restrictions work](managed-agents-limited-sandbox-api-calls.md#how-the-claude-api-restrictions-work) says what counts as another organization.

## A call with a valid key returns a 400 or 403 error

If the message is in [Error messages](#error-messages), follow [Move Claude API calls out of limited sandboxes](managed-agents-limited-sandbox-api-calls-migration.md). These errors come from the Claude API, so adding hostnames to `allowed_hosts` does not fix them.



Do not switch to `unrestricted` networking to fix these errors, even if the message ends by suggesting a sandbox with full or unrestricted network access. Move the calls out of the sandbox instead. With `unrestricted` networking, anything in the sandbox can leave it, as [Risks of unrestricted networking](managed-agents-environments.md#risks-of-unrestricted-networking) explains.

## A file upload or download returns a 404 error

Check which organization owns the key, as in step 2 of [Find and move the calls](managed-agents-limited-sandbox-api-calls-migration.md#find-and-move-the-calls). If another organization owns it, move the call out of the sandbox. The message does not name the cause, so this error can look like a missing file.

## A Messages API request can’t redeem a fallback credit

Move the call out of the sandbox. After the 400 fallback credit error, you can also retry without the credit. For the retry steps, see [When a retry is rejected](../Guides/build-with-claude-fallback-credit.md#when-a-retry-is-rejected) on the Fallback credit page. Claude Code and the Claude Agent SDK retry without the credit for you.

In [best-effort mode](../Endpoints/http-beta-messages.md#beta_fallback_credit_token_param.mode)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return., the API does not return this 400 error, and a retry without an appended assistant message runs at the normal price.

## A 403 error names a blocked host

Check which hosts the environment allows, as [Networking in Cloud environment setup](managed-agents-environments.md#networking) describes. This error is different from the ones in [Error messages](#error-messages).

## Error messages

The [Claude API calls that fail from limited sandboxes](managed-agents-limited-sandbox-api-calls-rejected-calls.md) return these messages:

| Status | Message | Call |
|----|----|----|
| 400 | Includes `cannot be redeemed from a sandbox with restricted network access; retry without it` | Messages API requests that redeem a fallback credit |
| 400 | Starts with `Requests sent from a sandbox with restricted network access are not allowed to validate a credential.` | Requests that validate an `mcp_oauth` vault credential |
| 400 | Starts with `Requests sent from a sandbox with restricted network access are not allowed to use this endpoint.` | Other calls listed with 400 |
| 403 | Starts with `The organization that sent this request is not allowed from this sandbox.` | Vault or vault credential requests that fail because another organization owns the key |
| 403 | Starts with `Requests sent from a sandbox with restricted network access are not allowed to set` | Vault credential requests that fail because of what they set in `auth` |
| 403 | Starts with `Requests sent from a sandbox with restricted network access are not allowed to use this endpoint.` | Requests that create or update a vault or vault credential |
| 403 | Starts with `This credential's organization is not allowed from this sandbox or network.` | Memory store, memory, or memory version requests that fail because another organization owns the key |
| 403 | Starts with `Requests sent from a sandbox with restricted network access are not allowed to create, change or delete memory stores or memories.` | Other memory store, memory, or memory version requests that make a change |
| 403 | `Access restricted by network policy. Contact IT Administrator.` | Other calls listed with 403 |
| 404 | Does not name the cause | File upload and download requests |

## More on Claude API restrictions



[Claude API restrictions in limited sandboxes](managed-agents-limited-sandbox-api-calls.md)

Check whether the restrictions affect your sandbox code



[Move Claude API calls out of limited sandboxes](managed-agents-limited-sandbox-api-calls-migration.md)

Find the calls in your sandbox code and move them



[Claude API calls that fail from limited sandboxes](managed-agents-limited-sandbox-api-calls-rejected-calls.md)

Look up calls that fail, their errors, and when the errors apply

[PreviousMove API calls](managed-agents-limited-sandbox-api-calls-migration.md)[NextCalls that fail](managed-agents-limited-sandbox-api-calls-rejected-calls.md)
