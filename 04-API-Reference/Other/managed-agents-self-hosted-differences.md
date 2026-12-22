---
title: "Differences from the hosted service - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/self-hosted/differences"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:28:55Z"
tags: ["api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Self-hosted Managed Agents](managed-agents-self-hosted.md)

# Differences from the hosted service

See which features only self-hosted Claude Managed Agents has, which hosted features it doesn’t have, which behave differently, and which need a server setting first.



To request access to self-hosted Claude Managed Agents, contact your Anthropic account team. If you belong to a Claude Console organization that already has access, [sign in to the Claude Console](platform-claude-com-playground.md) and switch to that organization. Then reload this page.

A self-hosted Claude Managed Agents server uses the routes, event stream, and error format of the [hosted service](managed-agents-overview.md), so the SDK works with both. Before you move an application to your server, check it against these main differences.

Features such as web tools and fast mode also [depend on your inference provider](managed-agents-self-hosted-inference-provider-feature-support.md).

## Features that aren’t available

| Feature | On your server | What to do instead |
|----|----|----|
| [Cloud environments](managed-agents-environments.md) | Creating one returns a `400` error. | Create a `self_hosted` environment and [deploy workers](managed-agents-self-hosted-sandboxes-workers.md) for it. |
| The [Messages API](../Guides/build-with-claude-working-with-messages.md) and other APIs outside Managed Agents | Requests return a `404` error. | Use a second SDK client that calls the Claude API or your inference provider. |
| [Webhook notifications](managed-agents-webhooks.md) | No webhooks are sent. | Follow sessions on the [event stream](managed-agents-events-and-streaming.md) and have workers poll for work. |
| [Session outcomes](managed-agents-define-outcomes.md) | Defining one returns a `400` error. | Describe the task in a `user.message` event. |
| [Prebuilt skills](managed-agents-skills.md) (`docx`, `pdf`, `pptx`, and `xlsx`) | An agent that names one is refused. | Upload the [skill’s source](https://github.com/anthropics/skills) as a [custom skill](managed-agents-skills.md#create-a-custom-skill). |
| [Workload authorization grants](managed-agents-workload-authorization-grants.md) that Anthropic signs | Your server is its own token issuer. | Have your server [sign a token for each agent](managed-agents-self-hosted-agent-identity.md#agent-identity). |
| [Dreams](managed-agents-dreams.md) | Requests return a `404` error. | Remove these calls from your client. |

## Features that need a server setting

These features are off after you install your server. Set up the ones that your application uses before you create its agents.

| Feature | Until you set it up |
|----|----|
| [MCP servers](managed-agents-self-hosted-mcp-servers.md) | You can’t save an agent that names an MCP server. |
| [Git repositories](managed-agents-self-hosted-git-repositories.md) | You can’t create a session with a `github_repository` resource. |
| [Web tools](managed-agents-self-hosted-web-tools.md) | Agents with the default toolset run without web tools, and you get no error. You can’t save an agent that names a web tool and leaves that tool on. |
| [Environment variable credentials](managed-agents-self-hosted-agent-identity.md#environment-variable-credentials) | You can’t create an `environment_variable` credential. |
| [Files API](managed-agents-self-hosted-files.md) | You can’t upload files. Even after setup, clients can’t download uploads, and [workers that you start yourself don’t get files](managed-agents-self-hosted-files.md#what-works). On Kubernetes, sandboxes get files only after you also [turn on copying](managed-agents-self-hosted-files.md#copy-on-kubernetes). |

## Features that behave differently

### Resources and workers

Your server has its own database and workers:

- **Your server starts empty:** You can’t import resources or past sessions from the hosted service. Create your agents, skills, vault credentials, and memory stores again and update the IDs in your client.
- **Resources don’t appear in the Claude Console:** View them in the [console on your server](managed-agents-self-hosted-console.md).
- **Existing workers need reconfiguring:** If you already run self-hosted sandboxes with the hosted service, you can [point the same workers at your server](managed-agents-self-hosted-call-the-api.md#move-workers-from-the-hosted-service).
- **Sessions start even without a worker:** The [session stalls](managed-agents-self-hosted-troubleshooting.md#session-stalls) with no error at the first call that needs a worker, so keep one polling each environment. MCP and web tools don’t need a worker.

### Sessions and events

Check the code that sends events and monitors sessions for these differences:

- **Each tool confirmation needs its own request:** Your server returns a `400` error if you send a `user.tool_confirmation` event with another confirmation, a message, or a tool result. This limit doesn’t apply to sessions with async tools.
- **Sessions stay `running` during retries:** The `rescheduling` status never appears, so filtering on it returns nothing. Instead, watch for `session.error` events whose `retry_status` has the type `retrying`.
- **An agent can be paused:** While an [agent is paused](managed-agents-self-hosted-pause-an-agent.md), the `status` of its open sessions is an object instead of a string. New sessions, messages, and tool confirmations return a `400` error.
- **List requests can time out under load:** Your server holds the request for up to 60 seconds and then returns a `529` error. Retry after the time in the `retry-after-ms` header. To reduce the load, request smaller pages or send fewer requests at once.
- **Forwarded session metadata can’t change:** If your server forwards metadata keys to get [short-lived gateway tokens](managed-agents-self-hosted-configuration-reference.md#short-lived-gateway-tokens), set those keys when you create the session. An update that adds, changes, or removes one returns a `400` error.

### Session budgets

[Session budgets](managed-agents-budgets.md) use your server’s prices, which default to Anthropic’s list prices as of your release. To count running time or to use a budget with your own model ID, [set your own prices](managed-agents-self-hosted-configuration-reference.md#prices).

### Messages and tool results

Images, documents, and long tool results have these limits:

- **Images and documents sent by URL might not load:** A `url` source in a user message loads if your server calls the Claude API with no model gateway. Otherwise, the model gets only the URL. Use a `base64` source or, for a document, a `text` source.
- **Workers can’t return images or documents by URL:** Your server returns a `400` error for a worker’s tool result that has a `url` source.
- **Long text in a custom tool result is cut without warning:** Return only what the agent needs.
- **Large documents and search results can end the session:** Keep them small enough to fit the model’s context window.
- **Large MCP tool results are refused:** Over the [8 MiB limit](managed-agents-self-hosted-mcp-servers.md#considerations), the model reads an error instead of the result.

### Vault credentials

On the hosted service, [archiving a vault or credential](managed-agents-vaults.md#other-operations) purges its secrets. On your server, a secret can remain in these cases:

- **You use a [secret manager](managed-agents-self-hosted-agent-identity.md#secret-manager), and deletion there fails:** The request to archive or delete still succeeds. Check your server’s log for a failed removal with the credential’s ID and delete that secret yourself.
- **Your secret manager keeps deleted secrets:** In AWS Secrets Manager and Azure Key Vault, you can recover a deleted secret until its recovery period ends.

### Agent features

Check the differences for each feature that your agents use:

- **Your workers sync memory stores:** Prepare the workers as you would for [memory stores in self-hosted sandboxes](managed-agents-self-hosted-sandboxes-memory.md).
- **Some failed MCP connections aren’t retried:** You might need a new session to [get missing MCP tools back](managed-agents-self-hosted-troubleshooting.md#mcp-tools-missing).
- **OAuth token refresh needs an allowed host:** [Allow the token endpoint’s host](managed-agents-self-hosted-mcp-servers.md#oauth), or the agent loses access when its token expires.
- **Dynamic workflows run agents’ scripts inside your server:** This beta feature is on by default, so decide whether to [keep dynamic workflows on](managed-agents-self-hosted-dynamic-workflows.md).
- **Scheduled deployments have extra limits:** Check [what a scheduled deployment can use](managed-agents-self-hosted-scheduled-deployments.md#create) and when [runs are late or skipped](managed-agents-self-hosted-scheduled-deployments.md#late-and-skipped-runs).
- **Agents call async tools directly:** On your server, an agent with [async tools](managed-agents-async-tools.md) makes each call itself instead of writing a script. With a model gateway or Amazon Bedrock in AWS GovCloud, create sessions without async tools.

## Features that only your server has

| Optional feature | What you can do |
|----|----|
| [Choice of inference provider](managed-agents-self-hosted-inference-provider.md) | Send model calls to the Claude API, a cloud provider, or your own model gateway. |
| [Single sign-on](managed-agents-self-hosted-configure.md#single-sign-on) | Accept tokens from your OpenID Connect identity provider and assign roles by group. The server API key keeps working. |
| [Secret manager](managed-agents-self-hosted-agent-identity.md#secret-manager) | Store the secrets of new vault credentials in your own secret manager instead of the database. |
| [Agent tokens](managed-agents-self-hosted-agent-identity.md#agent-identity) | Send a short-lived, signed token with an agent’s MCP calls so that the receiver can verify which agent is calling. |

## Next steps



[Call the API on a self-hosted server](managed-agents-self-hosted-call-the-api.md)

Point your client at your server and start a session.

[PreviousSandboxes on runc](managed-agents-self-hosted-kubernetes-runc.md)[NextSandbox files](managed-agents-self-hosted-sandbox-files.md)
