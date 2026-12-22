---
title: "Configuration reference - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/self-hosted/configuration-reference"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:28:21Z"
tags: ["agents", "api", "authorization", "git", "mcp", "skills"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Self-hosted Managed Agents](managed-agents-self-hosted.md)

# Configuration reference

See where the settings of a self-hosted Claude Managed Agents server go, and look up each setting’s key, environment variable, default, and purpose.



To request access to self-hosted Claude Managed Agents, contact your Anthropic account team. If you belong to a Claude Console organization that already has access, [sign in to the Claude Console](platform-claude-com-playground.md) and switch to that organization. Then reload this page.

This page shows where the settings of a self-hosted Claude Managed Agents server go, and lists them. To set up a feature, see [Single sign-on](managed-agents-self-hosted-configure.md), [Agent identity and credentials](managed-agents-self-hosted-agent-identity.md), and [Inference provider](managed-agents-self-hosted-inference-provider.md).

## Where settings go

The server reads its settings from one YAML file, and its credentials from its environment.

- **Docker Compose:** The file is `compose.config.yaml`, beside `docker-compose.yml` in the extracted archive.
- **Kubernetes:** The file is the `server.config` value of the server Helm chart. Edit it in your values file. See [Deploy on Kubernetes](managed-agents-self-hosted-kubernetes.md).

If the server rejects a setting that the self-hosted pages show, [upgrade the server](managed-agents-self-hosted-upgrade.md). `cma-server.example.yaml`, at the top of the archive, annotates the common keys.

Credentials never go in the file. The server reads them from environment variables, or from the identity that your cloud attaches to the host.

### Apply a change to the settings file

After you edit the file, restart your servers and check that they started:

Docker ComposeDocker Compose

KubernetesKubernetes

Docker Compose

1.  From the directory that holds the file, run `docker compose restart cma-server`.
2.  Check that `docker compose ps cma-server` shows `healthy`. The restart succeeds even if the server can’t start.

Kubernetes

1.  Use the installed release’s archive, not a newer one. Unless your values set `image.tag` or `image.reference`, the chart deploys its own release’s image. A newer archive can therefore upgrade your servers and your database without the backup that [Upgrade self-hosted Claude Managed Agents](managed-agents-self-hosted-upgrade.md) calls for. Helm can also drop any values file or `--set` value that you leave out. From the archive’s top directory, run `helm upgrade cma-server kubernetes/server/chart --namespace cma-server --wait` with every values file and `--set` value that your servers use now.
2.  Restart the servers with `kubectl -n cma-server rollout restart deployment -l anthropic.com/role=server`.
3.  Check the result with `kubectl -n cma-server rollout status deployment -l anthropic.com/role=server --timeout=5m`, and fix a failure right away. If the new servers can’t start, the old ones keep the old settings only until they restart.

### Pass a credential to the Compose stack

Unless a page says to, don’t set a variable for a setting that belongs in the settings file. If the file depends on that setting, `docker compose up` can fail and leave the server down.

In the Compose stack, the server container receives only the variables in the `environment:` list of the `cma-server` service in `docker-compose.yml`. To pass another one:

1.  Add its name to that list, and set its value in `.env`.
2.  If the credential is a file, put the file beside `docker-compose.yml`, and add a line such as `- ./gcp-key.json:/etc/cma-server/gcp-key.json:ro` to the `x-server-mounts` list in `docker-compose.yml`. The path after the first colon is the file’s path inside the container. Use that path as the variable’s value in `.env`, or as the value of the setting that names the file.
3.  Run `docker compose up -d`. A restart doesn’t reread `.env`.

An upgrade replaces `docker-compose.yml`, so repeat these edits in the new release’s file before you start its stack.

## How to read the tables

Each setting has a key in the [settings file](#where-settings-go), and most settings also have an environment variable. A variable overrides the file, and the file overrides the default. The server doesn’t start if its settings file has an unknown key, and the error says where the key is.

- **Keys:** Each dot in a key is a level of nesting in the file. For example, `server.addr` is the `addr` key in the `server` section.
- **Variables:** A variable’s name is `CMA_` and then the key in capitals, with two underscores in place of each dot.
- **File only:** The setting has no variable.
- **Environment only:** The server doesn’t start if the setting is in the file.
- **`bedrock` only, and similar labels:** The setting works only with that provider, store, or secret manager. If you set it while you use a different one, the server doesn’t start.
- **Lists:** A list is a YAML list in the file, and a comma-separated string in a variable.
- **Durations:** A duration is a number with a unit, such as `30s`, `5m`, or `1h`.
- **Integers:** An integer is plain digits, with no sign, leading zero, or underscore.
- **Text:** In the file, quote text that looks like a number or boolean, such as `"0123"`. Otherwise, the server might not start, or Helm might change the value with no error.

At startup, the server logs the settings that you set and most defaults, each with where its value came from, such as `server.addr=0.0.0.0:8400 (file)`. It logs `***` in place of a secret.

## Server and logging

[TABLE]

## Database

Every setting in this table except `store.backend` applies only with `store.backend: postgres`.

[TABLE]

### Encryption key

If you lose or overwrite your only copy of the encryption key, you lose the credentials that it encrypted. Even with `store.allow_unencrypted_credentials`, you need a key in these cases:

- The database has ever had one.
- You use Docker Compose.
- You set `git.allowed_hostnames`.
- You store [OAuth credentials](managed-agents-self-hosted-mcp-servers.md#oauth) without a secret manager.

On Kubernetes, the Secret that holds your server’s keys must have a `CMA_STORE__CREDENTIALS_ENCRYPTION_KEY` entry, even an empty one.

## Inference provider

To set up a provider, see [Inference provider](managed-agents-self-hosted-inference-provider.md).

[TABLE]

### Request headers

To meter usage by agent or person, write a value in `inference.headers` as `{ from: <source> }`. The sources include the following:

| Source | Value |
|----|----|
| `request_id` | The ID of the model call |
| `session_id` | The ID of the session |
| `agent_id` | The ID of the session’s agent, even on a subagent’s calls |
| `environment_id` | The ID of the session’s environment |
| `creator_subject` | The single sign-on subject of the session’s creator (`server` for the server API key) |
| `creator_issuer` | The `issuer_url` of the creator’s identity provider (`cma` for the server API key) |

The two creator sources are for metering at your own model gateway, not for granting access. The server omits them from calls to an inference provider’s own hostname. A subject can be an email address, so have your model gateway remove both headers before it forwards a call.

### Earlier thinking

The server can send a model’s earlier thinking back with each call so that the model [keeps its reasoning](../Guides/build-with-claude-preserved-thinking-prefix-checks.md#outcomes).

[TABLE]

Where the setting is off or unavailable, [models that omit thinking text by default](../Guides/build-with-claude-thinking-reference-configuration.md#display-defaults-by-model) lose their earlier reasoning with no error.

Change the default in these cases:

- **Your model gateway [forwards the field and the beta](managed-agents-self-hosted-inference-provider.md#model-gateway):** Turn the setting on for the `gateway` provider.
- **Turns fail because your provider or model gateway refuses the field or the beta:** Turn the setting off. Some refusals don’t fail the turn, because the server resends the call without the field and the beta.

### Cloud providers

[TABLE]

### Model gateway

These settings apply only with `inference.provider: gateway`. See [Model gateway](managed-agents-self-hosted-inference-provider.md#model-gateway).

[TABLE]

### Short-lived gateway tokens

These settings apply only with `inference.credentials.supplier: oauth_exchange`. See [Short-lived tokens](managed-agents-self-hosted-inference-provider.md#short-lived-tokens). The `exchange` settings are optional as a group. Without them, the server sends the gateway what the callback returns.

[TABLE]

## Single sign-on

To set up sign-in, see [Single sign-on](managed-agents-self-hosted-configure.md).

[TABLE]

### Issuer entries

Each entry of `auth.issuers` takes these fields:

| Field | Default | Description |
|----|----|----|
| `name` | None | Required. A label for the issuer in log lines. The server also records it as part of the creator of each resource. |
| `issuer_url` | None | Required. The issuer’s URL, exactly as in the `iss` claim of its tokens. The server fetches signing keys from this host and from the `jwks_uri` host that the issuer’s discovery document names. If your network limits outbound connections, admit both hosts. |
| `audiences` | None | Required. The values that a token’s `aud` claim can carry. To accept tokens that an application already holds, list its client ID. Do this only if its tokens go nowhere else, because the server accepts them from anyone who holds one. |
| `roles` | None | A list of `group` and `role` pairs. A group matches exactly, or as a pattern in which `*` stands for any run of characters and `?` for one character. A role is `admin`, `developer`, or `user`. The highest matching role wins. Set `roles`, `default_role`, or both. |
| `default_role` | None | The role of a caller whose groups match no `roles` entry. Set it only if everyone who can get a token for this audience should have access. |
| `subject_claim` | `sub` | The claim that identifies the caller. A name that starts with `/` is a JSON Pointer into nested claims. |
| `stable_subject` | `false` | Applies only if `subject_claim` names a claim other than `sub` or `oid`. Set `true` to confirm that your provider never changes a person’s value of that claim and never gives it to someone else. The server doesn’t check this. With `false`, [agent tokens](#agent-identity) omit the `actor_sub` and `actor_iss` claims. |
| `groups_claim` | `groups` | The claim that lists the caller’s groups. A name that starts with `/` is a JSON Pointer into nested claims. |
| `jwks_file` | None | The path of a JSON Web Key Set file. The server reads signing keys from it and never contacts the issuer. |
| `login_client_id` | None | The client ID of the application that [terminal login](managed-agents-self-hosted-configure.md#let-developers-log-in-from-a-terminal) uses. Only one issuer can set it. |
| `login_scopes` | `[openid]` | The scopes that the login requests. This field needs `login_client_id`. |

## Secret manager

To set up a store, see [Secret manager](managed-agents-self-hosted-agent-identity.md#secret-manager).

[TABLE]

### HashiCorp Vault

These settings apply only with `secret_store.type: hashicorp_vault`. Set exactly one login method: `token_file`, `kubernetes`, or `approle`.

[TABLE]

## Agent identity

To set up agent tokens, see [Agent identity](managed-agents-self-hosted-agent-identity.md#agent-identity). Any setting in this table turns the feature on. The server then needs `agent_identity.issuer` and exactly one place for the signing key: `key_file`, `key_secret`, or `kms_key`.

[TABLE]

## Egress gateway

To set up the gateway, see [Environment variable credentials](managed-agents-self-hosted-agent-identity.md#environment-variable-credentials). Set the other settings in this table only with `egress.gateway_enabled: true`. Without it, the server doesn’t start if any of them is set.

[TABLE]

## MCP servers

To allow an MCP server, see [MCP servers for self-hosted Claude Managed Agents](managed-agents-self-hosted-mcp-servers.md).

[TABLE]

## Workload authorization grant settings

To set up grants, see [Workload authorization grants](managed-agents-self-hosted-workload-authorization-grants.md). They also need the [agent identity settings](#agent-identity) and entries in [`mcp.allowed_hostnames`](#mcp-servers).

The file-only setting `agent_identity.wag.authorization_servers` lists the OAuth authorization servers to ask for an agent’s access token. Without it, your server accepts no new vault credential of type `wag`, and calls under a stored one fail. Each entry takes these fields:

| Field | Default | Description |
|----|----|----|
| `issuer` | None | Required. The exact issuer URL in the authorization server’s metadata. |
| `urls` | None | Required. The URL prefixes of the MCP servers that it protects. A prefix matches whole path segments on the same scheme, host, and port. A prefix with no path covers every path. |
| `client_id` | None | The OAuth client ID, if the authorization server needs a registered client. The agent identity signing key authenticates the client, so there’s no client secret. |
| `allowed_step_up_scopes` | None | A list of the values beyond the credential’s scope that an MCP server can request with an `insufficient_scope` error. If the authorization server allows it, any MCP server under the entry can then add them to any agent’s token with no person’s approval. |

## Git repositories

To allow a Git host, see [Git repositories for self-hosted Claude Managed Agents](managed-agents-self-hosted-git-repositories.md).

[TABLE]

These limits apply to Git repositories:

- **Protocols:** The server doesn’t support SSH or Git LFS, and it refuses redirects, such as the one for a renamed repository.
- **Tokens:** The Git host must accept the token as the password of HTTP Basic authentication, under the username `x-access-token`.
- **URLs:** A repository URL has one owner and one repository name, so you can’t use a repository in a GitLab subgroup.
- **Hosts:** For a URL on a host that `git.allowed_hostnames` doesn’t list, the server returns a `400`. The error message says that the URL must be on `github.com`, even if you list other hosts.
- **Pushes:** The server always refuses a push that deletes a branch, or that changes anything other than a branch, such as a tag.

### Skills in repositories

An agent can follow skills in the `.claude/skills` directory of its session’s repositories, so anyone who can commit there can instruct the agent.

[TABLE]

## Web tools and skills

To turn on the web tools, see [Web tools for self-hosted Claude Managed Agents](managed-agents-self-hosted-web-tools.md).

[TABLE]

## Dynamic workflows

To limit, end, or turn off workflow runs, see [Dynamic workflows for self-hosted Claude Managed Agents](managed-agents-self-hosted-dynamic-workflows.md).

[TABLE]

## File store

To set up a file store, see [Files API for self-hosted Claude Managed Agents](managed-agents-self-hosted-files.md).

[TABLE]

## Limits, timeouts, and scheduling

[TABLE]

### Session size

Two limits can permanently end a very long or large session. If you change either one from its default, use at least 1 MiB.

[TABLE]

By default, `limits.max_event_read_bytes` depends on the container’s memory limit. The startup log’s `event read limit` line shows the value in effect.

Raising only the setting can make a server run out of memory. For longer sessions, raise the memory limit instead. A 6 GiB memory limit gives a read limit of 1 GiB, and 10 GiB gives 2 GiB.

Docker ComposeDocker Compose

KubernetesKubernetes

Docker Compose

By default, the `cma-server` container has no memory limit, which gives a read limit of 512 MiB. To raise the read limit:

1.  In `docker-compose.yml`, give the `cma-server` service a memory limit of 6 GiB or more.

2.  Wait for sessions to go idle and for their [sandboxes to stop](managed-agents-self-hosted-sandbox-files.md#how-long-files-last), so that you don’t interrupt sessions or lose unsaved memories.

3.  In a terminal with no `ANTHROPIC_`, `CMA_`, `SSL_CERT_`, or proxy variables set, run the following command. Use the same `COMPOSE_FILE` value or `-f` options that started the stack:

    ``` shiki
    docker compose up -d --force-recreate cma-server
    ```

    

4.  Check that `docker compose ps cma-server` shows `healthy`.

Kubernetes

Raise the chart’s `server.resources.limits.memory` from its default of 6 GiB. If you set `server.goMemLimit`, raise that too. Then, [apply the change](#apply-a-change-to-the-settings-file).

## Models and compaction

[TABLE]

### Model entries

Each entry of `models.settings` changes a model in the catalog or adds one. For a model in the catalog, a field that you leave out keeps its built-in value.

| Field | Description |
|----|----|
| `fast_supported` | Whether the model accepts `speed: "fast"`. Required for a model that you add, unless its ID is a known model’s ID followed by a hyphen and more text. |
| `inference_geo_supported` | Whether the model accepts `inference_geo`. |
| `forced_tool_choice_supported` | Whether the model accepts a request that forces it to call one tool. The server sends such a request only to run a `web_search` or `web_fetch` call. With `false`, it never forces a tool on this model. |
| `system_message_supported` | Whether sessions on the model accept `system.message` events. Set `true` only after you confirm that your inference provider accepts a message with the `system` role on this model. If the provider refuses it, every later turn of a session that received the event fails, even after you set `false`. |
| `effort_supported` | Whether the model accepts an effort level. |
| `effort_levels` | The effort levels that the model accepts, from `low`, `medium`, `high`, `xhigh`, and `max`. Required with `effort_supported: true` on a model with no built-in levels. |
| `effort_default` | The effort level of a session whose agent names none. It must be one of `effort_levels`. Required with `effort_supported: true` on a model with no built-in default. |
| `thinking` | The thinking mode that the server requests, `enabled` or `adaptive`. |
| `thinking_budget` | The thinking budget, in tokens, that the server sends with `thinking: enabled`. |
| `max_tokens` | The `max_tokens` value of each model call, which can’t exceed the model’s output limit. For a model that you add, the default is `64000`, unless its ID is a known model’s ID followed by a hyphen and more text. |

### Prices

The server uses these prices to compute a session’s cost for [session budgets](managed-agents-budgets.md). In the settings file, put each price in quotes.

[TABLE]

You can’t give a session a budget if any of its models has no price. If an ID that you added or mapped doesn’t start with a known model’s ID, give it a price:

```python
pricing:
  models:
    acme-sonnet:
      input: "3"
      output: "15"
```



## Console on your server

[TABLE]

[PreviousFiles API for self-hosted Claude Managed Agents](managed-agents-self-hosted-files.md)[NextSingle sign-on](managed-agents-self-hosted-configure.md)
