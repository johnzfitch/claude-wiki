---
title: "Web tools for self-hosted Claude Managed Agents - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/self-hosted/web-tools"
category: "04-API-Reference/Other"
fetched_at: "2026-12-23T06:25:43Z"
tags: ["agents", "api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Self-hosted Managed Agents](managed-agents-self-hosted.md)

# Web tools for self-hosted Claude Managed Agents

Turn on web search and web fetch for your agents and limit which sites they can read.



To request access to self-hosted Claude Managed Agents, contact your Anthropic account team. If you belong to a Claude Console organization that already has access, [sign in to the Claude Console](platform-claude-com-playground.md) and switch to that organization. Then reload this page.

The `web_search` and `web_fetch` tools let agents search the web and read pages through your inference provider. On a self-hosted Claude Managed Agents server, both tools are off by default.

## When to use web tools

Use web tools when you:

- Want agents to research a topic or read current documentation
- Want agents that you move from the hosted service to keep their web access

If search queries and URLs must stay under your control, give agents web access through your own [MCP server](managed-agents-self-hosted-mcp-servers.md) instead.

## Turn on web tools



Search queries and fetched URLs can carry text from a session to the search service that your inference provider uses and to the sites that an agent reads.

To make web tools available to your agents, follow these steps:

1.  Check that your [inference provider supports the web tools](managed-agents-self-hosted-inference-provider-feature-support.md#web-tools) that you need.

2.  If you use a model gateway, ask its owner to confirm that it forwards both tool definitions unchanged to a provider that runs them. If it rejects them, every turn fails for agents with the default toolset.

3.  In your [settings file](managed-agents-self-hosted-configuration-reference.md#where-settings-go), turn on the tools:

    ``` shiki
    web_tools:
      enabled: true
    ```

    

4.  [Apply the change](managed-agents-self-hosted-configuration-reference.md#apply-a-change-to-the-settings-file).

Each agent’s own [web search and web fetch restrictions](managed-agents-tools-web-restrictions.md) then determine what it can read, as on the hosted service.

## Limit what agents can read

To set limits for every agent on your server, add these [web tool settings](managed-agents-self-hosted-configuration-reference.md#web-tools-and-skills) and [apply the change](managed-agents-self-hosted-configuration-reference.md#apply-a-change-to-the-settings-file). Adding any of them also turns on web tools.

| Setting | What it does |
|----|----|
| `web_tools.allowed_domains` | Limits agents to the domains that you list and their subdomains. |
| `web_tools.blocked_domains` | Blocks the domains that you list. You can’t combine it with allowed domains. |
| `web_tools.max_content_tokens` | Limits how many tokens of each fetched page the model reads. |

Your server [refuses to save an agent](managed-agents-self-hosted-troubleshooting.md#web-tools-refused) that conflicts with these limits, such as one that lists a domain you don’t allow. If an existing agent conflicts, update it before you start sessions with it.

## Considerations

- **Domain lists don’t limit search queries:** Each query still goes to the search service.
- **Web tools run outside your sandboxes:** Your inference provider runs each search and fetch, so a sandbox’s network rules don’t apply to them.
- **Agents fetch only URLs from certain sources:** A URL must come from a user message, a custom tool result, a search result, or a fetched page. If it appears only in a system prompt, a file, or an MCP tool result, send it in a user message.
- **Each fetch adds a model request:** Your inference provider bills you for that request.

## Next steps



[Permission policies](managed-agents-permission-policies.md)

Require approval before an agent searches or fetches.

[PreviousGit access](managed-agents-self-hosted-git-repositories.md)[NextScheduled runs](managed-agents-self-hosted-scheduled-deployments.md)
