---
title: "Differences from the hosted service - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/self-hosted/differences"
category: "04-API-Reference/Other"
fetched_at: "2026-12-14T06:31:00Z"
tags: ["api"]
---

# Differences from the hosted service

Copy page



See which features only self-hosted Claude Managed Agents has, which hosted features it doesn’t have, which behave differently, and which need a server setting first.

Copy page





To request access to self-hosted Claude Managed Agents, contact your Anthropic account team. If you belong to a Claude Console organization that already has access, [sign in to the Claude Console](platform-claude-com-playground.md) and switch to that organization. Then reload this page.

A self-hosted Claude Managed Agents server has the same API as Anthropic’s hosted [Managed Agents](managed-agents-overview.md) service, apart from the differences on this page. The tables say what to do about each. Check them before you move an application to your server. Nothing is copied from the hosted service, session history included. Create your agents, skills, vault credentials, and memory stores again on your server.

## Features that only your server has

| Feature | What it does | How to set it up |
|----|----|----|
| A choice of inference provider | The server can send model calls to a cloud provider or your own model gateway instead of the Claude API. | [Inference provider](managed-agents-self-hosted-inference-provider.md) |
| Single sign-on | People call the server with a token from your OpenID Connect identity provider. The server gives each caller a role from the groups in the token. The server API key keeps working. | [Single sign-on](managed-agents-self-hosted-configure.md#single-sign-on) |
| Your own secret manager | The server can store the secret of each new vault credential in your secret manager instead of its own database. | [Secret manager](managed-agents-self-hosted-agent-identity.md#secret-manager) |
| Agent tokens | The server can sign a short-lived token and send it with an agent’s calls to an MCP server. The MCP server or gateway checks the token against public keys that you publish. | [Agent identity](managed-agents-self-hosted-agent-identity.md#agent-identity) |

## Features that aren’t available

| Feature | What happens | What to do instead |
|----|----|----|
| [Cloud environments](managed-agents-environments.md) | Only `self_hosted` environments exist. A request for a cloud environment returns a `400` error. | [Deploy self-hosted workers](managed-agents-self-hosted-sandboxes-workers.md) for every environment. |
| The rest of the Claude API, such as the [Messages API](../Guides/build-with-claude-working-with-messages.md) and the Models API | The server doesn’t serve it. The SDK’s calls to `/v1/messages` and `/v1/models` return a `404` error. | Send those requests to the Claude API or to your provider, from a client that doesn’t point at your server. |
| [File session resources](managed-agents-files.md) and the Files API | The server rejects `file` resources, and `/v1/files` doesn’t exist. `memory_store` resources work. | Put files in the worker’s working directory. See [Move data in and out of a session](managed-agents-self-hosted-call-the-api.md#move-data-in-and-out-of-a-session). To show the model an image or a PDF, send it as `base64` in a message. |
| [`mcp_oauth` vault credentials](managed-agents-vaults.md) | The server rejects them when you create them, because it has no OAuth flow to refresh a token. | Store the token as a `static_bearer` credential. Update the credential with a new token before the old one expires. To have your server get an agent’s OAuth access token instead, see [Workload authorization grants](https://platform.claude.com/docs/en/managed-agents/self-hosted/workload-authorization-grants). |
| [Workload authorization grants](https://platform.claude.com/docs/en/managed-agents/workload-authorization-grants) from Anthropic’s issuer | Anthropic’s issuer doesn’t sign grants for your server. Release 0.17.0 or earlier rejects the `wag` credential type. | Have your server sign a short-lived token for each agent. See [Agent identity](managed-agents-self-hosted-agent-identity.md#agent-identity). |
| [Prebuilt `docx`, `pdf`, `pptx`, and `xlsx` skills](managed-agents-skills.md) | The server rejects an agent that declares them. Only skills you upload exist. | Download their sources from the [skills repository](https://github.com/anthropics/skills) and upload them as custom skills. |
| [Scheduled deployments](managed-agents-scheduled-deployments.md) and [dreams](managed-agents-dreams.md) | The server has no routes for them. | Start sessions from your own scheduler, such as a cron job. Dreams have no replacement. |
| [Webhooks](managed-agents-webhooks.md) | The server sends no webhooks, so a worker that starts on a webhook never starts. | Follow a session through its [event stream](managed-agents-events-and-streaming.md), or list its events. Keep your workers running so that they can poll. |
| [Async tools](https://platform.claude.com/docs/en/managed-agents/async-tools) | The server rejects `async_tools` as an unknown field and omits it from session responses. Reading it throws an error in the Java, C#, and PHP SDKs. | Create sessions without the field, and don’t read it from responses. In Java and C#, leave response validation off because validation throws an error when the field is missing. |

## Features that behave differently

| Feature | What’s different | What to do |
|----|----|----|
| Claude Console | The Claude Console at platform.claude.com doesn’t show what is on your server. | Use the [console on your server](managed-agents-self-hosted-console.md). |
| Tool calls | A session’s model turns run even when no worker is polling its environment. The first tool call then waits, with no error, until a worker runs it. | If a session stops at a tool call, check that a worker is polling its environment. |
| [Memory stores](managed-agents-memory.md) | The API is complete. The worker, not the server, copies each attached store into the sandbox and writes changes back. See [Memory stores in self-hosted sandboxes](managed-agents-self-hosted-sandboxes-memory.md). | Run your workers on the [latest version of `ant`](cli-sdks-libraries-cli-quickstart.md#installation), with a writable `/mnt/memory` directory. |
| [Custom skill](managed-agents-skills.md#create-a-custom-skill) uploads | The server doesn’t unpack a zip archive. An upload of one returns a `400` error that says `SKILL.md not found in uploaded files`. | `ant apply` and the Python SDK’s `files_from_dir` helper work as they are. With anything else, upload the skill’s files as separate parts, and start each part’s file name with the skill’s folder, as in `my-skill/SKILL.md`. |
| [Multiagent orchestration](managed-agents-multiagent-orchestration.md) | An agent can delegate only to subagents that you list. Dynamic workflows, the advisor, and subagents that the agent defines itself aren’t available. The server accepts a `multiagent` block only if its `type` is `coordinator`. The examples in Multiagent orchestration set `type` to `multiagent_20261001`, which returns a `400` error. A block with an `advisor` setting returns a `400` error too. | Set `multiagent` to `{"type": "coordinator", "agents": [...]}`. List 1 to 20 agents in `agents`. Each entry takes one of the [forms of a predefined agent](managed-agents-multiagent-orchestration.md#predefined-and-inline-agents). |
| [GitHub repository](managed-agents-github.md) session resources | The server rejects `github_repository` resources until you list their Git hosts in its settings. The server doesn’t discover skills in a repository’s `.claude/skills` directory, so attach skills to the agent. | See [Git repositories need an allowlist entry](#git-repositories-need-an-allowlist-entry). |
| [MCP servers](managed-agents-mcp-connector.md) | The server connects only to the MCP hosts that you list in its settings. | See [MCP servers need an allowlist entry](#mcp-servers-need-an-allowlist-entry). |
| [MCP connection failures](managed-agents-mcp-connector.md#handle-connection-and-authentication-failures) | A new session that can’t connect or sign in to an MCP server can stay without that server’s tools. | Fix the cause. If the tools don’t return at the next message, start a new session. |
| [Archiving a vault or a credential](managed-agents-vaults.md#other-operations) | Archiving can leave the secret in the server’s database or in your secret manager. A delete succeeds even if the server can’t remove the secret from your secret manager. AWS Secrets Manager and Azure Key Vault keep a deleted secret for a recovery period. | To remove the secret, delete what you archived. If the server’s log then shows a failed removal with the credential’s ID, delete that secret from your secret manager. |
| [Web tools](managed-agents-tools-web-restrictions.md) | The `web_search` and `web_fetch` tools are off until you turn them on in the server’s settings. | See [Web tools need a server setting](#web-tools-need-a-server-setting). |
| [`environment_variable` vault credentials](managed-agents-vaults.md) | The server rejects them until you turn on the egress gateway, a proxy between your sandboxes and the internet. | See [Environment variable credentials](managed-agents-self-hosted-agent-identity.md#environment-variable-credentials). Without the gateway, give your sandbox the CLI and API credentials it needs through your own tooling. |
| Custom tool results | The server sends the model the whole text of a custom tool result. If a result is too large for the model’s context window, the server still answers with `200`, and the session then ends with a `session.error`. | Shorten long results in your client before you send them. |
| [Custom tool outcomes](managed-agents-permission-policies.md#see-how-each-call-was-evaluated) | `agent.custom_tool_use` events have `evaluated_permission` only if at least one of the agent’s custom tools sets a `permission_policy`. | Set a `permission_policy` on at least one custom tool. |
| MCP tool results | The server cuts a result that is larger than its `mcp.max_result_bytes` setting, which is 100 KiB by default. It tells the model that the result was cut, and the rest is lost. The hosted service cuts long results too, but can [save the full result to a file](managed-agents-mcp-connector.md#mcp-tool-output-handling) for a session in a cloud sandbox. | To change the limit, set `mcp.max_result_bytes` in the [settings file](managed-agents-self-hosted-configuration-reference.md#where-settings-go). |
| Images and documents sent by URL | The server accepts an `image` or `document` block with a `url` source, but the model never sees it, and there is no error. The same happens to an `image` block with a `file` source on release 0.17.0 or earlier. Later releases return a `400` error for a `file` source. | Send the data as `base64`, or as `text` for a document. |
| The `rescheduling` session status | The server retries a model call that fails for a temporary reason and reports each attempt on the event stream, as the hosted service does. The session’s status stays `running` between attempts, so a `statuses[]=rescheduling` filter matches no sessions. | Read retries from the event stream. |
| Session status | On your server, an administrator or the agent’s creator can pause an agent. During the pause, the `status` field in the response for each session that hasn’t ended is an object, not a string. New sessions, messages, and tool confirmations get a `400` error. | Handle the error and both forms of the status. See [Pause an agent on your server](https://platform.claude.com/docs/en/managed-agents/self-hosted/pause-an-agent). |
| Session metadata, with a model gateway | If the server’s `forward_metadata` setting lists session metadata keys, an update that adds, removes, or changes one of them returns a `400` error. | Set those keys when you create the session. For the setting, see [Short-lived gateway tokens](managed-agents-self-hosted-configuration-reference.md#short-lived-gateway-tokens). |

## Features that need a server setting

Each of these features is off, or refuses every host, until you change the server’s [settings file](managed-agents-self-hosted-configuration-reference.md#where-settings-go).

### MCP servers need an allowlist entry

The server connects only to MCP servers whose hosts you list under `mcp.allowed_hostnames` in its [settings file](managed-agents-self-hosted-configuration-reference.md#where-settings-go):

```python
mcp:
  allowed_hostnames:
    - mcp.example.com
```



Hosts match exactly, with no wildcards and no subdomains, and the list is empty by default. Until an MCP server’s host is on the list, your server refuses to save an agent that names it.

An MCP server inside your private network needs no [MCP tunnel](../Agents-Tools/agents-and-tools-mcp-tunnels-overview.md). Put its URL in the agent definition, as [MCP connector](managed-agents-mcp-connector.md) describes, and add its host to the allowlist. Two rules apply to the URL:

- It must use `https`, unless the MCP server is on the loopback address.
- If its host is a name that resolves only to private or reserved addresses, your server refuses to connect by default. Pick the fix that fits your case:

| Your case | Fix |
|----|----|
| The address is in `10.0.0.0/8`, `172.16.0.0/12`, or `192.168.0.0/16`, and you control the name’s DNS records | Keep the name, and also list it under `mcp.private_hostnames` in the settings file. |
| Any other case | Use the IP address in place of the name, in the URL and on the allowlist. The MCP server’s certificate must name that address. |

### Git repositories need an allowlist entry

On the hosted service, sessions that use [self-hosted sandboxes](managed-agents-self-hosted-sandboxes.md#session-resources) can’t have `github_repository` resources. On your server, sessions can. The server rejects these resources until you list their Git hosts in its [settings file](managed-agents-self-hosted-configuration-reference.md#where-settings-go). Agents can push only to the branches that you list:

```python
git:
  allowed_hostnames:
    - github.com
  allowed_push_refs:
    - refs/heads/agent/
```



Note these points:

- **URL:** The host doesn’t have to be `github.com`, but the URL must use HTTPS.
- **Token:** The token that your client sends never reaches the sandbox, because Git traffic goes through your server, which adds the token.
- **Branches:** Agents aren’t told the list of branches, so name a branch in your prompt.
- **Force pushes:** The server doesn’t refuse force pushes, so an agent can overwrite any branch that you list. To refuse force pushes, protect the branch on your Git host.

[Accessing GitHub](managed-agents-github.md) shows the request and how to rotate a token. If a clone fails, the session gets a `session.error` event that names the cause. To check a push, look for the branch on your Git host. The server’s log says `ok` even for a push that your host refused.

### Web tools need a server setting

The `web_search` and `web_fetch` tools are off by default. To turn them on, add this to the server’s [settings file](managed-agents-self-hosted-configuration-reference.md#where-settings-go):

```python
web_tools:
  enabled: true
```



With this setting alone, each agent’s own domain lists and content limit apply, as on the hosted service.

To limit the tools for every agent, set `web_tools.allowed_domains`, `web_tools.blocked_domains`, or `web_tools.max_content_tokens`. Each of these settings also turns the tools on. The server refuses to save an agent that asks for more than these settings allow. For example, it refuses an agent that allows a domain outside `web_tools.allowed_domains`, or that sets a larger content limit. If such an agent already exists, it can’t start a session until you update it.

While the tools are off, what happens to an agent depends on the `web_search` and `web_fetch` entries in its toolset:

| The toolset has | What happens |
|----|----|
| No entry for either tool | The agent runs without the tools, and no error says so. |
| An entry that only turns its tool off, such as `{"name": "web_fetch", "enabled": false}` | The same. |
| An entry that leaves its tool on, or that sets its domain lists, content limit, or location | The server refuses to save the agent, or to start a session for it. |

Which web tools exist also [depends on your inference provider](#differences-that-depend-on-your-inference-provider).

## Differences that depend on your inference provider

Some features work only under some values of the server’s `inference.provider` setting. The table shows what happens under the other values. Some of these cases return no error.

The `web_search` and `web_fetch` rows apply after you [turn the web tools on](#web-tools-need-a-server-setting). Until then, neither tool works under any provider.

[TABLE]

Under `anthropic`, the server asks for the Claude API’s [server-side fallback](../Guides/build-with-claude-refusals-and-fallback.md#server-side-fallback) by default. When a safety classifier declines a request, another Claude model, possibly a less capable one, can then answer it. Anthropic picks the model, and no event reports the change, but a read of the session shows that model’s ID. To turn fallback off, set `inference.model_fallback` to `false`. Under the other providers, such a request ends the turn with a refusal.

Your provider’s documentation says which models and regions support each feature. Custom tools, MCP tools, and the tools that your worker runs are the same under every provider.

### Models that accept fast mode

By default, the server’s model catalog lists three models as ones that accept fast mode: Claude Opus 5.5, Claude Opus 5, and Claude Opus 4.6. On Claude Opus 4.6, the Claude API accepts the request but [runs it at standard speed](../Guides/build-with-claude-fast-mode.md#checking-which-speed-was-used). These values of `inference.provider` are exceptions:

- **`foundry`:** The catalog lists Claude Opus 5.5 alone.
- **`gateway` with `format: vertex-raw-predict`:** The catalog lists no model.
- **`vertex`:** The catalog lists no model, and no setting changes that.

To change what the catalog lists, see [Model entries](managed-agents-self-hosted-configuration-reference.md#model-entries).

### Fast mode on Claude Opus 4.8

The Claude API doesn’t accept [fast mode](../Guides/build-with-claude-fast-mode.md) on Claude Opus 4.8. On release 0.16.0 or earlier, every turn of an agent or session saved with fast mode on this model ends with an error. A session [working toward an outcome](managed-agents-define-outcomes.md) ends, and you can’t resume it. To fix this, [upgrade the server](managed-agents-self-hosted-upgrade.md) to the latest version.

## If you already run self-hosted sandboxes

The worker software is the same, so your workers can connect to your server. [Run your own workers](managed-agents-self-hosted-call-the-api.md#point-a-worker-at-your-server) lists the three values for the process that polls, and what to change first. A worker that starts on a webhook doesn’t work here.
