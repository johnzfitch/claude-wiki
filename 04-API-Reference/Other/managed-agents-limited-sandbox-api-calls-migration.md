---
title: "Move Claude API calls out of limited sandboxes - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls/migration"
category: "04-API-Reference/Other"
fetched_at: "2026-12-19T06:26:57Z"
tags: ["api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Environments](managed-agents-environments.md)
4.  [Claude API restrictions](managed-agents-limited-sandbox-api-calls.md)

# Move Claude API calls out of limited sandboxes

Find the keys and Claude API calls in your limited cloud sandboxes, move the calls out, and remove other organizations’ keys.

## Who needs to migrate

Follow these steps if code in your `limited` cloud sandbox calls the Claude API, which rejects some of those calls. Before December 14, 2026, it accepts many of the [Claude API calls that fail from limited sandboxes](managed-agents-limited-sandbox-api-calls-rejected-calls.md), so move them before that date.

Include Claude API access tokens and other Claude credentials when you follow the steps. [Credentials other than API keys](managed-agents-limited-sandbox-api-calls-rejected-calls.md#credentials-other-than-api-keys) can also fail on the listed calls.

## Find and move the calls

1.  1

    ### Find the keys and the code that uses them

    Search the files, repositories, agent prompts, and deployments that your sessions use:

    | Credential | Search for |
    |----|----|
    | API keys and Claude Code routine tokens | `ANTHROPIC_API_KEY`, `sk-ant-`, `claude_code/routines` |
    | Claude API access tokens | `ANTHROPIC_AUTH_TOKEN`, `ANTHROPIC_PROFILE`, `fdrl_` |
    | Self-hosted worker credentials | `ANTHROPIC_ENVIRONMENT_KEY`, `ANTHROPIC_WORK_SECRET` |

    For where the SDK reads access tokens, see [Credential precedence](manage-claude-wif-reference.md#credential-precedence).

    Also, check your [vault credentials](managed-agents-vaults.md) for API keys from any Claude organization. Then, find the code that calls the Claude API from the sandbox with each key.

2.  2

    ### Check which organization owns each key

    
    Do not test a token that your code sends to a `/v1/claude_code/routines/` URL. It is a Claude Code routine token, and a valid request starts a run.

    Find the ID of the organization that owns each key:

    - **A routine token:** It belongs to the claude.ai organization that owns the routine. Switch to that organization and find the **Organization ID** in [claude.ai \> Settings \> Account](https://claude.ai/settings/account), or ask the routine’s owner.
    - **Any other key:** Call the Claude API from outside the sandbox and read the `anthropic-organization-id` [response header](../Endpoints/overview.md#response-headers).

    In the Claude Console, find the **Organization ID** of the session’s organization, which is the one that runs the session, in [Organization settings](spending-rate-limits.md). If the two values differ, another organization owns the key.

3.  3

    ### List the calls to move

    Include these calls from the sandbox, even if they still work:

    - Each call that uses another organization’s key
    - Each call in [Calls that fail with a key from any organization](managed-agents-limited-sandbox-api-calls-rejected-calls.md#calls-that-fail-with-a-key-from-any-organization)

4.  4

    ### Move the calls out of the sandbox

    
    Do not replace another organization’s key with an API key or access token from the session’s organization. The agent’s tool settings, approvals, and budget do not apply to calls that sandbox code makes with such a credential.

    How you replace a call depends on what it does:

    - **Calls whose result the agent needs during the session:** Make them from a narrow [custom tool](managed-agents-tools.md#custom-tools) that your application runs and whose input it checks. For more on such tools, see the security guide’s [Keep untrusted input away from powerful tools](managed-agents-secure-deployment.md#keep-untrusted-input-away-from-powerful-tools) section.
    - **Calls that pass work between agents:** You can use [multiagent orchestration](managed-agents-multiagent-orchestration.md#how-it-works) instead if the agents can run in the session’s organization and safely share one sandbox, its files, and its vault credentials. Otherwise, use another option in this list.
    - **Calls from a self-hosted worker:** Run the [self-hosted worker](managed-agents-self-hosted-sandboxes-workers.md) on your own infrastructure.
    - **All other calls, including calls that save vault credentials:** Make them from your own machine, CI, or servers. From the sandbox, do not archive or delete a vault or a vault credential to replace it. If that call succeeds, the old vault credential can’t be used again, even if the call that saves its replacement fails.

5.  5

    ### Remove other organizations’ keys

    From the places you checked in step 1, remove each API key that another organization owns.

6.  6

    ### Check the result

    Repeat the search from step 1. Confirm that no sandbox code makes a call from your list and that no other organization’s API key remains.

## Remove the session organization’s keys

The steps leave keys from the session’s organization in place. As a separate job, move their remaining calls out and remove these keys too, even if they are in a vault. For the reasons, see the security guide’s [Keep credentials in vaults](managed-agents-secure-deployment.md#keep-credentials-in-vaults) section.

## More on Claude API restrictions



[Claude API restrictions in limited sandboxes](managed-agents-limited-sandbox-api-calls.md)

Check whether the restrictions affect your sandbox code



[Troubleshoot Claude API calls from limited sandboxes](managed-agents-limited-sandbox-api-calls-troubleshooting.md)

Match an error to its cause and fix



[Claude API calls that fail from limited sandboxes](managed-agents-limited-sandbox-api-calls-rejected-calls.md)

Look up calls that fail, their errors, and when the errors apply

[PreviousClaude API restrictions](managed-agents-limited-sandbox-api-calls.md)[NextTroubleshoot Claude API calls from limited sandboxes](managed-agents-limited-sandbox-api-calls-troubleshooting.md)
