---
title: "Claude API restrictions in limited sandboxes - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls"
category: "04-API-Reference/Other"
fetched_at: "2026-12-19T06:26:48Z"
tags: ["api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Environments](managed-agents-environments.md)

# Claude API restrictions in limited sandboxes

Check whether the Claude API rejects calls from your limited cloud sandboxes, how the errors look, and what to do about them.

Suppose your agent runs a script in a cloud sandbox with `limited` networking, and the script calls the Messages API with a key from your company’s second Claude organization. The call fails with a 403 error, even though the key is valid and `api.anthropic.com` is an allowed host.

The Claude API rejects some calls that come from cloud sandboxes with [`limited` networking](managed-agents-environments.md#networking). To keep them working, move them out of the sandbox. Before December 14, 2026, the API accepts many of these calls, including the one in the example, so move them before that date.

## When the Claude API restrictions affect you

The Claude API restrictions apply if `allowed_hosts` lets code in your sandbox reach `api.anthropic.com` and that code calls the Claude API. They matter, for example, when you:

- Use a key or token from another Claude organization in sandbox code
- Create or update agents, sessions, environments, or deployments from sandbox code
- Save vault credentials or change memory stores with API calls from sandbox code
- Redeem a fallback credit from sandbox code
- Run a self-hosted worker inside the sandbox

## How the Claude API restrictions work

Whether a call fails depends on what it does and which Claude organization owns its API key:

- **The session’s organization:** The organization that runs the session, including all of its workspaces.
- **Another organization:** Any other Claude organization, including a second one that your company owns.

Some calls fail with a key from any organization. Other calls fail when another organization owns the key:

| Example call from the sandbox | Key from the session’s organization | Key from another organization |
|----|----|----|
| Delete a memory store | Fails | Fails |
| Read a session | Not affected | Fails |

For the list of calls, their errors, and when the errors apply, see [Claude API calls that fail from limited sandboxes](managed-agents-limited-sandbox-api-calls-rejected-calls.md).

## What you’ll see

A listed call returns a 400, 403, or 404 error. The Messages API call in the opening example returns a 403 error with this message:

```
Access restricted by network policy. Contact IT Administrator.
```



To match another message to its call and fix, use [Troubleshoot Claude API calls from limited sandboxes](managed-agents-limited-sandbox-api-calls-troubleshooting.md).

## What to do



Do not replace another organization’s key with an API key or access token from the session’s organization. For the reason, see step 4 of [Find and move the calls](managed-agents-limited-sandbox-api-calls-migration.md#find-and-move-the-calls).

Find the calls that the restrictions affect and move them out of the sandbox. [Move Claude API calls out of limited sandboxes](managed-agents-limited-sandbox-api-calls-migration.md) has the steps and the replacement for each kind of call.

## Considerations

- **A call that works might still need to move:** Some errors reach sandboxes in stages, as [When the errors apply](managed-agents-limited-sandbox-api-calls-rejected-calls.md#when-the-errors-apply) describes.
- **Other credentials can fail too:** Claude API access tokens and other Claude credentials can also fail on the listed calls. For each kind, see [Credentials other than API keys](managed-agents-limited-sandbox-api-calls-rejected-calls.md#credentials-other-than-api-keys).
- **Mounted memory stores keep working:** The memory store restrictions apply only to Claude API calls. For what the agent can still do, see [Calls that these errors do not affect](managed-agents-limited-sandbox-api-calls-rejected-calls.md#calls-that-these-errors-do-not-affect).

## More on Claude API restrictions



[Move Claude API calls out of limited sandboxes](managed-agents-limited-sandbox-api-calls-migration.md)

Find the calls in your sandbox code and move them



[Troubleshoot Claude API calls from limited sandboxes](managed-agents-limited-sandbox-api-calls-troubleshooting.md)

Match an error to its cause and fix



[Claude API calls that fail from limited sandboxes](managed-agents-limited-sandbox-api-calls-rejected-calls.md)

Look up calls that fail, their errors, and when the errors apply

[PreviousCloud sandbox reference](managed-agents-cloud-sandboxes-reference.md)[NextMove API calls](managed-agents-limited-sandbox-api-calls-migration.md)
