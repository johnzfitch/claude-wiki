---
title: "Enterprise network configuration - Claude Code Docs"
source_url: "https://code.claude.com/docs/en/network-config"
category: "13-Enterprise-Admin"
fetched_at: "2026-12-18T06:26:44Z"
last_modified: "Fri, 18 Dec 2026 06:19:54 GMT"
tags: ["agents", "authentication", "claude-code", "desktop", "enterprise"]
---

## On this page

Back to top

- [Proxy configuration](#proxy-configuration)
  - [Environment variables](#environment-variables)
  - [Basic authentication](#basic-authentication)
  - [Set a proxy or NO_PROXY for Claude Desktop local sessions](#set-a-proxy-or-no_proxy-for-claude-desktop-local-sessions)
- [CA certificate store](#ca-certificate-store)
- [Custom CA certificates](#custom-ca-certificates)
- [mTLS authentication](#mtls-authentication)
- [Network variables in cloud and Claude Desktop sessions](#network-variables-in-cloud-and-claude-desktop-sessions)
- [Verify your configuration](#verify-your-configuration)
- [Apply network settings to background agents](#apply-network-settings-to-background-agents)
  - [Set network variables in settings, not the shell](#set-network-variables-in-settings-not-the-shell)
  - [Configure a corporate launcher as a setting](#configure-a-corporate-launcher-as-a-setting)
- [Streaming idle watchdogs](#streaming-idle-watchdogs)
- [Network access requirements](#network-access-requirements)
  - [Cloud provider and LLM gateway routing](#cloud-provider-and-llm-gateway-routing)
  - [Organization IP allowlists and proxy egress](#organization-ip-allowlists-and-proxy-egress)
  - [GitHub allow lists and firewalls](#github-allow-lists-and-firewalls)
  - [Allow access to GitHub Enterprise Server](#allow-access-to-github-enterprise-server)
  - [Desktop and claude.ai](#desktop-and-claude-ai)
  - [Third-party hosts for artifact fonts and libraries](#third-party-hosts-for-artifact-fonts-and-libraries)
- [Additional resources](#additional-resources)

Deployment

# Enterprise network configuration

Copy pageCopy page

Configure Claude Code for enterprise environments with proxy servers, custom Certificate Authorities (CA), and mutual Transport Layer Security (mTLS) authentication.

Copy pageCopy page

Claude Code supports various enterprise network and security configurations through environment variables. Set these environment variables before you launch Claude Code. Variables exported in your shell are read once at startup, so a running session doesn’t pick up later changes to your shell environment.

You can also set these variables in [`settings.json`](../02-Claude-Code-CLI/settings.md), with [limits in cloud and Desktop sessions](#network-variables-in-cloud-and-claude-desktop-sessions).

When you [sign in to a remote MCP server](../06-MCP-Tools/General/mcp.md#authenticate-with-remote-mcp-servers), Claude Code applies your [proxy](#proxy-configuration), [CA](#custom-ca-certificates), and [client certificate](#mtls-authentication) variables to the sign-in requests it sends. For [`claude mcp login`](../06-MCP-Tools/General/mcp.md#authenticate-from-the-command-line), set the variables in your shell, `~/.claude/settings.json`, or a [managed settings file](managed-settings.md#deploy-a-managed-settings-file), not in project or local settings.

## [](#proxy-configuration)Proxy configuration

### [](#environment-variables)Environment variables

Claude Code respects standard proxy environment variables.

```python
# HTTPS proxy (recommended)
export HTTPS_PROXY=https://proxy.example.com:8080

# HTTP proxy (if HTTPS not available)
export HTTP_PROXY=http://proxy.example.com:8080

# Bypass proxy for specific requests - space-separated format
export NO_PROXY="localhost 192.168.1.1 example.com .example.com"
# Bypass proxy for specific requests - comma-separated format
export NO_PROXY="localhost,192.168.1.1,example.com,.example.com"
# Bypass proxy for all requests
export NO_PROXY="*"
```

Lowercase variants also work, and Claude Code uses the first one that’s set in the order `https_proxy`, `HTTPS_PROXY`, `http_proxy`, `HTTP_PROXY`. Claude Code never sends its WebSocket connections to `localhost`, `::1`, or `127.0.0.0/8` through the proxy, so you don’t need a loopback entry in `NO_PROXY` for them.

Claude Code does not support SOCKS proxies.

### [](#basic-authentication)Basic authentication

If your proxy requires basic authentication, include credentials in the proxy URL:

```python
export HTTPS_PROXY=http://username:password@proxy.example.com:8080
```

Avoid hardcoding passwords in scripts. Use environment variables or secure credential storage instead.

For proxies requiring advanced authentication (NTLM, Kerberos, etc.), consider using an [LLM gateway](llm-gateway.md) service that supports your authentication method.

### [](#set-a-proxy-or-no_proxy-for-claude-desktop-local-sessions)Set a proxy or `NO_PROXY` for Claude Desktop local sessions

To set proxy variables for your organization’s [local Code tab sessions](../16-Mobile-Desktop/desktop.md#environment-configuration), add them to the `env` block of Claude Code’s managed settings [deployed through MDM or as a file](managed-settings.md#where-each-mechanism-stores-the-policy). Developers need Claude Desktop v1.44121.0 or later.

If a computer has no Claude Code managed settings yet, also set the [`parentSettingsBehavior`](../02-Claude-Code-CLI/settings-reference.md#parentsettingsbehavior) key to `"merge"`, so [the policy that Desktop passes to sessions](managed-settings.md#let-an-embedding-host-add-policy) still applies.On Windows, if you create a managed settings file, developers also lose WSL sessions until you [allow them](admin-setup.md#wsl-sessions-in-claude-code-desktop).

By default, Desktop reads its own proxy settings, such as the operating system’s or a proxy auto-config (PAC) file. Desktop passes one address to local sessions: the HTTP or HTTPS proxy, if any, for the host that they send model requests to. Claude Code’s requests to hosts outside the `NO_PROXY` list go through that proxy. To change that default, deploy one of these sets of variables:

- **To bypass that proxy for some hosts**: `NO_PROXY` alone
- **To change the proxy address**: `HTTPS_PROXY`, `HTTP_PROXY`, and `NO_PROXY`

In the `NO_PROXY` variable, list every host that must bypass the proxy, such as the ones that your PAC file sends direct. If you deploy a proxy address, keep `localhost`, `127.0.0.1`, `::1`, and `.local` so that local requests, such as to an MCP server at `http://localhost`, bypass the proxy. This example changes the proxy address and lets requests to `git.example.com` bypass it:

```python
{
  "env": {
    "HTTPS_PROXY": "http://proxy.example.com:8080",
    "HTTP_PROXY": "http://proxy.example.com:8080",
    "NO_PROXY": "localhost,127.0.0.1,::1,.local,git.example.com"
  }
}
```

To apply a change, have developers quit and reopen Claude Desktop, then start a new local session. To confirm that Desktop read your variables, search the `main.log` file in [a zip file of Desktop’s logs](../16-Mobile-Desktop/desktop-ssh-troubleshooting.md#get-claude-desktops-logs) for `env from Claude Code managed settings`. That log line lists your variables’ names after the word `set`. If you don’t find the line, check [Desktop’s version](../16-Mobile-Desktop/desktop.md#check-your-version) and that [your policy reached the computer](managed-settings.md#check-that-a-policy-is-in-force).

## [](#ca-certificate-store)CA certificate store

By default, Claude Code trusts both its bundled Mozilla CA certificates and your operating system’s certificate store. Reading the OS store requires a runtime with `tls.getCACertificates`: the native installer always has it, and npm installs need Node 22.15 or later. On older Node versions, only the bundled set and `NODE_EXTRA_CA_CERTS` apply. Enterprise TLS-inspection proxies work without additional configuration when their root certificate is installed in the OS trust store and the runtime can read it. If such a proxy mishandles gzip-compressed request bodies, set [`CLAUDE_CODE_GZIP_REQUEST_BODIES=0`](../02-Claude-Code-CLI/env-vars.md) to turn off compression for Claude API, telemetry, and artifact publish requests. `CLAUDE_CODE_CERT_STORE` accepts a comma-separated list of sources. Recognized values are `bundled` for the Mozilla CA set shipped with Claude Code and `system` for the operating system trust store. The default is `bundled,system`. To trust only the bundled Mozilla CA set:

```python
export CLAUDE_CODE_CERT_STORE=bundled
```

To trust the OS certificate store instead of the bundled set:

```python
export CLAUDE_CODE_CERT_STORE=system
```

Claude Code uses the bundled set if the OS store has no usable certificates at all.

For terminal sessions, you can also set `CLAUDE_CODE_CERT_STORE` in the `env` block of `~/.claude/settings.json`.

## [](#custom-ca-certificates)Custom CA certificates

If your environment uses a custom CA, configure Claude Code to trust it directly:

```python
export NODE_EXTRA_CA_CERTS=/path/to/ca-cert.pem
```

If you see either of these warnings, Claude Code couldn’t load the `NODE_EXTRA_CA_CERTS` file as a whole, and connections that need a certificate it skipped can fail:

- `Claude Code used only the certificates that it could read in full from the NODE_EXTRA_CA_CERTS file`
- `Claude Code ignored all of the NODE_EXTRA_CA_CERTS file: it holds no certificate that Claude Code can read`

The full text of each warning says how to fix the file. A skipped certificate that’s also in the [CA certificate store](#ca-certificate-store) still works.

## [](#mtls-authentication)mTLS authentication

For enterprise environments requiring client certificate authentication:

```python
# Client certificate for authentication
export CLAUDE_CODE_CLIENT_CERT=/path/to/client-cert.pem

# Client private key
export CLAUDE_CODE_CLIENT_KEY=/path/to/client-key.pem

# Optional: Passphrase for encrypted private key
export CLAUDE_CODE_CLIENT_KEY_PASSPHRASE="your-passphrase"
```

Claude Code reads the certificate and key files at startup and re-reads them each time it applies settings, such as when your organization changes the `env` block in [managed settings](server-managed-settings.md) mid-session. To rotate the certificate and key, replace the files at the same paths. Claude Code picks up the replacement in a running session without a restart. When an API request fails with a connection-level error, such as a connection reset or a TLS handshake error, it re-reads both files and retries the request with the new pair. Before v2.1.232, Claude Code didn’t re-read on connection errors, so it kept the pair it had already loaded until it next applied settings or you restarted. Claude Code re-reads the files in response to failed requests, not by watching them for changes:

- **Timing**: Claude Code does nothing at the moment you replace the files. It presents the new pair on the retry after a qualifying failure, or on the next request after it applies settings, whichever comes first.
- **Gateway rejections**: if your gateway refuses the old certificate by resetting the connection or rejecting the TLS handshake, Claude Code re-reads the certificate and key files. If requests keep failing with an HTTP error after you replace the files, restart Claude Code to load the new certificate and key.
- **Half-written rotations**: when Claude Code re-reads while your rotation is mid-write, such as reading a certificate and key that don’t match each other, it keeps the previous pair and re-reads on the next failure.
- **OTLP telemetry exporters**: Claude Code keeps the certificate the [exporters](monitoring-usage.md#mtls-authentication) loaded at first use, so restart Claude Code for a rotated certificate to reach your telemetry collector.
- **Turn the reload off**: set [`CLAUDE_CODE_DISABLE_MTLS_RELOAD_ON_STALE_CONNECTION=1`](../02-Claude-Code-CLI/env-vars.md#variables) to turn off the connection-error re-read. Claude Code then picks up rotated files only when it next applies settings or at the next startup.

To confirm Claude Code picked up a rotation, [start the session with debug logging](#verify-your-configuration) and look for `Stale connection — reloaded rotated mTLS client material` in the log. Claude Code doesn’t log this line when it picks up the rotation while applying settings instead, so a missing line alone doesn’t mean the rotation failed. Replace the files before the current pair expires so Claude Code doesn’t load an already-expired pair at the next startup.

## [](#network-variables-in-cloud-and-claude-desktop-sessions)Network variables in cloud and Claude Desktop sessions

Wherever you start an Anthropic-hosted [cloud session](../02-Claude-Code-CLI/claude-code-on-the-web.md), Claude Code ignores the [proxy variables](#environment-variables) and the following variables when they come from a settings file `env` block:

- `CLAUDE_CODE_CLIENT_CERT`
- `CLAUDE_CODE_CLIENT_KEY`
- `CLAUDE_CODE_CLIENT_KEY_PASSPHRASE`
- `NODE_EXTRA_CA_CERTS`
- `NODE_TLS_REJECT_UNAUTHORIZED`
- `CLAUDE_CODE_OAUTH_SCOPES`

In [Claude Desktop](../16-Mobile-Desktop/desktop.md), set the [proxy variables](#environment-variables) and the listed `CLAUDE_CODE_CLIENT_*` and `NODE_*` TLS variables in the settings for your session type:

- **Local, SSH, or WSL Code tab session signed in through claude.ai**: any settings file
- **Code tab on a [third-party provider](../02-Claude-Code-CLI/third-party-integrations.md)**: [managed settings](managed-settings.md) or `~/.claude/settings.json`, with Claude Code v2.1.217 or later
- **Cowork on your machine**: [managed settings](managed-settings.md#where-and-when-a-policy-applies), with Claude Code v2.1.217 or later

When the environment that Desktop starts a session with already sets a proxy or TLS variable, Claude Code [can ignore the variable’s value in any settings file](../02-Claude-Code-CLI/settings-reference.md#how-env-values-interact-with-your-shell). To use your own proxy or certificate value in a local session, [add it to a saved local environment](../16-Mobile-Desktop/desktop.md#set-environment-variables-for-local-sessions).

If your organization [deploys a proxy variable](#set-a-proxy-or-no_proxy-for-claude-desktop-local-sessions) that you also add to a saved local environment, local sessions use your organization’s value.

When the app manages the provider connection, such as for a third-party provider or Cowork on your machine, Claude Code ignores the proxy and TLS variables in repository settings.

Before you deploy managed settings, check [how to keep the restrictions Claude Desktop passes to its sessions](managed-settings.md#let-an-embedding-host-add-policy).

## [](#verify-your-configuration)Verify your configuration

You usually find out about a wrong proxy address or a bad certificate path from a [connection or certificate error](../02-Claude-Code-CLI/errors.md#network-and-connection-errors) on a later request. When Claude Code can’t parse a proxy URL from your shell or `~/.claude/settings.json`, it stops launch with an error naming the variable to fix. With Claude Code v2.1.327 or later, some starts go ahead on an `HTTPS_PROXY` value that lacks `http://`, where neither standard input nor standard output is a terminal. That is so when Claude Desktop, an SDK, or cron starts Claude Code. Write the proxy value as a complete URL, such as `http://proxy.example.com:8080`, even if a plain `host:port` works in some of your sessions. To confirm your configuration loaded before you send a request, start Claude Code with debug logging:

```python
claude --debug
```

Debug output goes to `~/.claude/debug/<session-id>.txt` rather than the terminal, or to a path you set with `--debug-file <path>`. In the log, look for the lines that confirm each file loaded:

```python
CA certs: Appended extra certificates from NODE_EXTRA_CA_CERTS (/etc/ssl/certs/corp-ca.pem)
mTLS: Loaded client certificate from CLAUDE_CODE_CLIENT_CERT
mTLS: Loaded client key from CLAUDE_CODE_CLIENT_KEY
```

If Claude Code can’t read one of these files, the log shows a `Failed to read` or `Failed to load` line with the reason instead. You can also run `/status` in an interactive session and check these rows:

- **Proxy**: shows the active proxy URL, and marks a value it can’t parse as invalid and ignored.
- **mTLS client cert** and **mTLS client key**: appear only when the files loaded, so a missing row means the load failed and the debug log has the reason.
- **Additional CA cert(s)**: shows the `NODE_EXTRA_CA_CERTS` path without checking that the file loaded, so confirm this one in the debug log.

## [](#apply-network-settings-to-background-agents)Apply network settings to background agents

[Background agents](../09-Agents-Patterns/agent-view.md) don’t run inside the terminal that dispatched them. A per-user supervisor process starts on demand, outlives your shell, and hosts every `claude agents`, `--bg`, and `/background` session. See [How background sessions are hosted](../09-Agents-Patterns/agent-view.md#how-background-sessions-are-hosted). This changes how the configuration on this page reaches those sessions.

### [](#set-network-variables-in-settings-not-the-shell)Set network variables in settings, not the shell

The supervisor is one process shared by every terminal. It inherits the environment of whichever shell starts it first. If you export a proxy, CA path, or mTLS variable only in your shell, it reaches background agents when that shell happened to cold-start the supervisor, and silently doesn’t when a different shell did. Put the same variables in the `env` block of `~/.claude/settings.json` or [managed settings](../02-Claude-Code-CLI/settings.md) instead. Every variable on this page can be set there, and settings are the only configuration that reaches every background session on every machine.

### [](#configure-a-corporate-launcher-as-a-setting)Configure a corporate launcher as a setting

Some organizations require every Claude Code process to start through a corporate launcher that applies sandboxing, network controls, or credential injection. The supervisor and its workers start Claude Code from a fixed path rather than by looking up `claude` on `PATH`, so every background agent bypasses a wrapper you place earlier on `PATH`. Set the [`processWrapper`](../02-Claude-Code-CLI/settings-reference.md#processwrapper) setting to prefix the supervisor, its workers, and the other background processes listed under [What the launcher covers](corporate-launcher.md#what-the-launcher-covers) with your launcher. The equivalent [`CLAUDE_CODE_PROCESS_WRAPPER`](../02-Claude-Code-CLI/env-vars.md) environment variable takes precedence when both are set, and it is subject to the same rule: deliver it through managed settings or `~/.claude/settings.json`, not a shell export. [Run Claude Code behind a corporate launcher](corporate-launcher.md) covers the contract the launcher must satisfy, what it does and doesn’t reach, and how to roll it out.

An already-running supervisor keeps the launch configuration it started with. After deploying the launcher setting, run [`claude daemon stop --any`](../09-Agents-Patterns/agent-view.md#the-supervisor-process) so the next `claude agents` or `--bg` starts a supervisor that honors it.

## [](#streaming-idle-watchdogs)Streaming idle watchdogs

Claude Code runs four independent timers that abort a streaming model response when it goes quiet, so a dead connection fails and retries instead of hanging. A request that gets no response headers at all ends in one of two ways:

- **Where the first-byte deadline runs**: the first attempt ends no later than that deadline. To change it, set `CLAUDE_STREAM_FIRST_BYTE_TIMEOUT_MS`. For the retry’s wait, see [No response from API](../02-Claude-Code-CLI/errors.md#no-response-from-api).
- **On the other connections**: by default, the request ends after 5 to 6 minutes, when the body idle timeout fires. To end the request sooner, lower `API_TIMEOUT_MS`. In a [Claude apps gateway](claude-apps-gateway.md) session, you can instead end the first attempt sooner by [turning on the first-byte deadline](claude-apps-gateway-deploy.md#retry-an-unanswered-request-sooner-with-the-first-byte-deadline).

| Timer | Aborts when | Runs on | Default timeout |
|:---|:---|:---|:---|
| First-byte deadline | No response headers arrive after Claude Code sends the request | Direct Anthropic API and [Claude Platform on AWS](../02-Claude-Code-CLI/claude-platform-on-aws.md), including through an HTTPS proxy, but not when `ANTHROPIC_BASE_URL` or `ANTHROPIC_AWS_BASE_URL` routes them through a [gateway](gateways.md). Opt-in for a [Claude apps gateway session](claude-apps-gateway-deploy.md#retry-an-unanswered-request-sooner-with-the-first-byte-deadline), and on Amazon Bedrock with `CLAUDE_ENABLE_BYTE_WATCHDOG_BEDROCK=1`; doesn’t run on Google Cloud’s Agent Platform or Microsoft Foundry | 180 seconds on the direct Anthropic API and 300 seconds on Claude Platform on AWS or Amazon Bedrock, plus one second per 32KB of request body |
| Event-level watchdog | No response events parse. Where the byte-level watchdog runs on a connection other than Amazon Bedrock, arriving bytes, including keep-alive pings, also reset this watchdog, for a limited time without a parsed event. That time is about five minutes when bytes arrive at least every 10 seconds. On a Claude apps gateway’s 15-second pings it is about 7.5 minutes, so a pings-only stream ends after about 12.5 minutes at the default timeout. | Every provider | 300 seconds |
| Byte-level watchdog | No bytes arrive on the wire, including SSE keep-alive pings | Direct Anthropic API, [Claude Platform on AWS](../02-Claude-Code-CLI/claude-platform-on-aws.md), and [gateway](gateways.md) connections, including a custom `ANTHROPIC_BASE_URL`. Opt-in on Amazon Bedrock `vnd.amazon.eventstream` responses with `CLAUDE_ENABLE_BYTE_WATCHDOG_BEDROCK=1`; doesn’t run on Google Cloud’s Agent Platform or Microsoft Foundry | 180 seconds on the direct Anthropic API. 300 seconds on Claude Platform on AWS, on Amazon Bedrock, in a [Claude apps gateway](claude-apps-gateway.md) session, and through a custom `ANTHROPIC_BASE_URL` |
| Body idle timeout | No bytes arrive, counting the wait for response headers | Providers other than the direct Anthropic API, Claude Platform on AWS, and Amazon Bedrock with `CLAUDE_ENABLE_BYTE_WATCHDOG_BEDROCK=1` set, unless [`API_FORCE_IDLE_TIMEOUT`](../02-Claude-Code-CLI/env-vars.md) changes that | 5 minutes |

If you set `CLAUDE_ENABLE_BYTE_WATCHDOG_BEDROCK=1`, the byte-level watchdog replaces the body idle timeout on Bedrock rather than running alongside it. `CLAUDE_STREAM_IDLE_TIMEOUT_MS` then also governs how long a Bedrock stream may stay silent before Claude Code treats the connection as dead, within the limits listed below. Arriving bytes still don’t reset the event-level watchdog on Bedrock. With debug logging on, each Bedrock stream then logs a debug message that starts with `wire-heartbeat: _chunkTimes absent`. Configure the timers with these variables, each detailed in the [environment variables reference](../02-Claude-Code-CLI/env-vars.md):

- `CLAUDE_ENABLE_STREAM_WATCHDOG` and `CLAUDE_ENABLE_BYTE_WATCHDOG` force the corresponding watchdog on with `1` or off with `0`, within the connections the table lists; neither variable extends a watchdog to a connection type it doesn’t cover. `CLAUDE_ENABLE_BYTE_WATCHDOG` set to `0` also turns off the first-byte deadline.
- `CLAUDE_STREAM_IDLE_TIMEOUT_MS` sets both watchdogs’ timeout. Claude Code raises values below 5 minutes to 5 minutes, and caps the value at 30 minutes for the byte-level watchdog. Set more than 5 minutes to also lengthen the body idle timeout, up to 30 minutes, on v2.1.328 or later.
- `CLAUDE_BYTE_STREAM_IDLE_TIMEOUT_MS` sets the byte-level watchdog’s timeout without changing the event-level watchdog’s, clamped to between 10 seconds and 30 minutes, and takes precedence over `CLAUDE_STREAM_IDLE_TIMEOUT_MS` for that watchdog.
- `CLAUDE_STREAM_FIRST_BYTE_TIMEOUT_MS` sets the first-byte deadline. In a Claude apps gateway session, set this variable to [turn the deadline on](claude-apps-gateway-deploy.md#retry-an-unanswered-request-sooner-with-the-first-byte-deadline). If you leave the variable unset on another connection where the deadline runs, Claude Code uses the byte-level watchdog’s timeout, so `CLAUDE_STREAM_IDLE_TIMEOUT_MS` and `CLAUDE_BYTE_STREAM_IDLE_TIMEOUT_MS` change the deadline too. For the limits on the value, see [No response from API](../02-Claude-Code-CLI/errors.md#no-response-from-api).
- `API_TIMEOUT_MS` limits the wait for response headers, not how long a response streams after them. Where the first-byte deadline doesn’t run, set `API_TIMEOUT_MS` to a positive value under `300000` to retry an unanswered request in less than 5 minutes. Keep `API_TIMEOUT_MS` above the longest wait for headers, and the longest [non-streaming request](../02-Claude-Code-CLI/errors.md#streaming-response-ended-before-any-complete-data-was-received), that you expect: a request that needs longer times out again on each retry.
- `API_FORCE_IDLE_TIMEOUT` set to `0` turns the body idle timeout off, and set to `1` turns it on for every provider. The watchdogs run independently of it, so to let a stream pause longer than their thresholds, also raise or disable them.

When a watchdog aborts a stalled stream, Claude Code treats the abort as a mid-stream failure, and what you see depends on how far the response had got. Claude Code retries the request or ends the turn with an error, keeps the completed output and shows an [incomplete-response notice](../02-Claude-Code-CLI/errors.md#the-response-above-may-be-incomplete), or ends the turn normally. [Automatic retries](../02-Claude-Code-CLI/errors.md#automatic-retries) says where each outcome applies. In a [non-interactive session](../02-Claude-Code-CLI/headless.md), and for a subagent’s response in any session, Claude Code may first prompt Claude to continue the cut-off response; [that notice’s entry](../02-Claude-Code-CLI/errors.md#the-response-above-may-be-incomplete) says when it does and when you still see the notice. When the first-byte deadline fires, no response has started, so there is no partial output to keep. For how Claude Code re-sends the request and when the turn ends instead, see [No response from API](../02-Claude-Code-CLI/errors.md#no-response-from-api).

## [](#network-access-requirements)Network access requirements

Claude Code requires access to the following URLs. Allowlist these in your proxy configuration and firewall rules, especially in containerized or restricted network environments. The first-run setup connectivity check points here when it can’t reach `api.anthropic.com` or `platform.claude.com`; see [Unable to connect to Anthropic services](../02-Claude-Code-CLI/errors.md#unable-to-connect-to-anthropic-services) for the check’s messages and recovery steps.

| URL | Required for |
|----|----|
| `api.anthropic.com` | Claude API requests, including the WebFetch [domain safety check](data-usage.md#webfetch-domain-safety-check), feature flag fetches, and telemetry event logging. If your proxy allows or inspects model requests by URL path, match the `/v1/messages` prefix, because Claude Code can also send them to paths under `/v1/messages/` |
| `claude.ai` | claude.ai account authentication |
| `claude.com` | claude.ai account sign-in opens a `claude.com` page in the browser, which redirects to `claude.ai`; pre-approved WebFetch documentation lookups also reach this host from the CLI |
| `platform.claude.com` | Anthropic Console account authentication. OAuth token exchange, refresh, and revocation also go to this host for claude.ai accounts, so both Console and claude.ai sign-ins require it |
| `sso.claude.com` | Part of the browser sign-in flow for organizations that use single sign-on (SSO). If a proxy blocks this host, those sign-ins can fail |
| `hcaptcha.com`, `*.hcaptcha.com` | The hCaptcha check that runs in the browser you sign in with, for claude.ai and Anthropic Console accounts. If a proxy blocks these hosts, the sign-in can fail with a “couldn’t verify your browser” message |
| `challenges.cloudflare.com` | Cloudflare browser checks that claude.ai can show in your browser before a page loads, including during claude.ai account sign-in. If a proxy blocks this host, the check doesn’t finish and shows “Incompatible browser extension or network configuration” |
| `mcp-proxy.anthropic.com` | [MCP connectors from claude.ai](../06-MCP-Tools/General/mcp.md#use-mcp-servers-from-claude-ai), including connectors an organization administrator configures. Connector traffic routes through this proxy; connectors are enabled by default for claude.ai-authenticated users. To stop Claude Code from fetching them, set [`ENABLE_CLAUDEAI_MCP_SERVERS=false`](../02-Claude-Code-CLI/env-vars.md) or the [`disableClaudeAiConnectors`](../02-Claude-Code-CLI/settings-reference.md#disableclaudeaiconnectors) setting |
| `downloads.claude.ai` | Plugin executable downloads; native installer, native auto-updater, and update version checks |
| `storage.googleapis.com` | Plugin install counts and metadata shown in `/plugin` |
| `storage.googleapis.com` | Native installer and native auto-updater on versions prior to 2.1.116 |
| `registry.npmjs.org` | Plugin installs (fetching npm-source plugin packages and installing plugins’ Node.js package dependencies), `npx`-launched MCP servers, and the package registry for npm and bun installs of Claude Code itself |
| `bridge.claudeusercontent.com` | [Claude in Chrome](../03-IDE-Integrations/chrome.md) extension WebSocket bridge |
| `*.frame.claudeusercontent.com` | [Artifact](../02-Claude-Code-CLI/artifacts.md) content reads. The CLI fetches an artifact’s files from this host when Claude opens one. You need it only when the Artifact tool is [available](../02-Claude-Code-CLI/artifacts.md#availability) for your account. To turn the tool off and drop this requirement, set [`"enableArtifact": false`](../02-Claude-Code-CLI/settings-reference.md#enableartifact) or [`CLAUDE_CODE_DISABLE_ARTIFACT=1`](../02-Claude-Code-CLI/env-vars.md) |
| `github.com` | Cloning GitHub-hosted [plugin marketplaces](../08-Plugins-Skills/plugins.md) and plugins, including the official Anthropic marketplace, over HTTPS or SSH. To clone GitHub `owner/repo` sources over HTTPS only, set [`CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1`](../02-Claude-Code-CLI/env-vars.md) |
| `api.github.com` | [PR review status](../02-Claude-Code-CLI/interactive-mode.md#pr-review-status) and auto mode’s [repository visibility](../02-Claude-Code-CLI/auto-mode-config.md#define-trusted-infrastructure) check for `github.com` repositories. Optional: if you block this host, Claude Code runs without these checks |
| `raw.githubusercontent.com` | Changelog feed for [`/release-notes`](../02-Claude-Code-CLI/commands.md). In interactive sessions, Claude Code also fetches it in the background at startup when its cached changelog doesn’t yet cover the running version, such as the first start after an update; non-interactive and cloud sessions never fetch it |
| `*-review.googlesource.com` | Gerrit change lookup on `googlesource.com` checkouts. When a Claude Desktop Code tab session starts or resumes on a [trusted](../02-Claude-Code-CLI/permissions.md#project-allow-rules-and-workspace-trust) checkout whose `origin` is a `googlesource.com` host, Claude Code asks that host’s `-review` server anonymously for the open change matching HEAD’s `Change-Id`, once per start or resume. Other session types skip the lookup, and no other Gerrit host is contacted. Optional: disable with [`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`](../02-Claude-Code-CLI/env-vars.md) |
| `http-intake.logs.us5.datadoghq.com` | Operational telemetry events, sent only when the CLI uses the Anthropic API or an [LLM gateway](llm-gateway.md) at `ANTHROPIC_BASE_URL`. Not sent when you configure the CLI for Amazon Bedrock, Google Cloud’s Agent Platform, or Microsoft Foundry. Optional: disable with [`DISABLE_TELEMETRY`](data-usage.md#telemetry-services) or `DO_NOT_TRACK` |
| `browser-intake-us5-datadoghq.com` | Operational error reports, sent when the CLI uses the Anthropic API directly and a server-side rollout gate enables them. Optional: disable with `DISABLE_ERROR_REPORTING` or `DISABLE_TELEMETRY`; see [Telemetry services](data-usage.md#telemetry-services) |
| `formulae.brew.sh` | Update version checks on Homebrew installs. Other install methods don’t contact this host |
| `code.claude.com` | Claude Code documentation lookups by the built-in claude-code-guide agent and pre-approved WebFetch requests. Blocking this host only affects documentation lookups |

If you install Claude Code through npm or manage your own binary distribution, end users don’t need the native installer and auto-updater uses of `downloads.claude.ai`, but npm and bun installs need their package registry, `registry.npmjs.org`, unless your organization mirrors it. The other uses in the table apply regardless of install method. The two Datadog intake hosts carry only optional operational telemetry, and setting [`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`](../02-Claude-Code-CLI/env-vars.md) disables both. Sessions on third-party providers never send to these hosts, even when a platform sets [`CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`](../02-Claude-Code-CLI/env-vars.md) and telemetry metrics default on. See [Telemetry services](data-usage.md#telemetry-services) for everything Claude Code sends and how to disable it before finalizing your allowlist.

### [](#cloud-provider-and-llm-gateway-routing)Cloud provider and LLM gateway routing

When using [Amazon Bedrock](../02-Claude-Code-CLI/amazon-bedrock.md), [Google Cloud’s Agent Platform](../02-Claude-Code-CLI/google-vertex-ai.md), [Microsoft Foundry](../02-Claude-Code-CLI/microsoft-foundry.md), or a signed-in [Claude apps gateway](claude-apps-gateway.md) session, model traffic and authentication go to your provider or gateway instead of `api.anthropic.com`, `claude.ai`, or `platform.claude.com`. The WebFetch tool still calls `api.anthropic.com` for its [domain safety check](data-usage.md#webfetch-domain-safety-check) unless you set `skipWebFetchPreflight: true` in [settings](../02-Claude-Code-CLI/settings.md). If you set your provider or gateway in the Enterprise Admin Console, developers who sign in to your organization also need [these Anthropic hosts](https://claude.com/docs/third-party/claude-desktop/admin-console-claude-code#before-you-start). If your developers use [fast mode](../02-Claude-Code-CLI/fast-mode.md) behind an [LLM gateway](llm-gateway.md) set with [`ANTHROPIC_BASE_URL`](llm-gateway-connect.md#set-the-base-url-and-credential), keep `api.anthropic.com` reachable through your proxy. When Claude Code sends the fast mode availability check, it goes to that host through any configured HTTP proxy, never to the gateway. For when the check isn’t sent, and the variable that restores fast mode in each case, see [Use fast mode behind proxies and LLM gateways](../02-Claude-Code-CLI/fast-mode.md#use-fast-mode-behind-proxies-and-llm-gateways).

### [](#organization-ip-allowlists-and-proxy-egress)Organization IP allowlists and proxy egress

If your organization has [IP allowlisting](restrict-access-to-claude-with-ip-allowlisting.md) enabled for Claude, route `bridge.claudeusercontent.com` through the same proxy egress as `claude.ai` and `api.anthropic.com`, for example by placing it in the same Zscaler app segment or Netskope steering policy. If you can’t route it that way, add the egress address your proxy uses for that host to your organization’s IP allowlist, but only when that address is dedicated to your organization: a shared proxy egress range also admits the proxy vendor’s other customers. Anthropic checks connections to `bridge.claudeusercontent.com` against your organization’s IP allowlist using the address they arrive from. If your proxy sends traffic for that host out through an address that isn’t on that allowlist, Claude Code can’t connect to the [Claude in Chrome](../03-IDE-Integrations/chrome.md) extension even though the rest of Claude Code works.

### [](#github-allow-lists-and-firewalls)GitHub allow lists and firewalls

[Cloud sessions](../02-Claude-Code-CLI/claude-code-on-the-web.md) in Anthropic-hosted environments and [Code Review](../02-Claude-Code-CLI/code-review.md) connect to your repositories from Anthropic-managed infrastructure; sessions in a [self-hosted environment](self-hosted-environments.md) connect from inside your network, unless the runner opts into the [Anthropic git proxy](self-hosted-environments-deploy.md#use-the-anthropic-git-proxy), which fetches from Anthropic’s side. If your GitHub Enterprise Cloud organization restricts access by IP address, enable [IP allow list inheritance for installed GitHub Apps](https://docs.github.com/en/enterprise-cloud@latest/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/managing-allowed-ip-addresses-for-your-organization#allowing-access-by-github-apps) and also [add an allow list entry](https://docs.github.com/en/enterprise-cloud@latest/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/managing-allowed-ip-addresses-for-your-organization#adding-an-allowed-ip-address) for Anthropic’s [outbound IP addresses](../04-API-Reference/Endpoints/ip-addresses.md#outbound-ip-addresses). Inheritance covers only the requests the Claude GitHub App makes as an installation, not the requests it makes on your users’ behalf. For other firewalls, see the [Anthropic API IP addresses](../04-API-Reference/Endpoints/ip-addresses.md).

#### [](#allow-access-to-github-enterprise-server)Allow access to GitHub Enterprise Server

For self-hosted [GitHub Enterprise Server](../02-Claude-Code-CLI/github-enterprise-server.md) instances behind a firewall, allowlist Anthropic’s [outbound IP addresses](../04-API-Reference/Endpoints/ip-addresses.md#outbound-ip-addresses) so Anthropic infrastructure can reach your GHES host to clone repositories and post review comments. If you run sessions in a [self-hosted environment](self-hosted-environments-deploy.md#configure-git), keep those addresses allowlisted, because Code Review and [hosted pre-session flows](../02-Claude-Code-CLI/github-enterprise-server.md#network-requirements) such as the repository picker connect from Anthropic’s side.

### [](#desktop-and-claude-ai)Desktop and claude.ai

The preceding table covers the standalone CLI. The Claude Desktop app and claude.ai in a browser load their application code and user content from additional Anthropic CDN hosts, including `assets-proxy.anthropic.com` and the other `*.claudeusercontent.com` origins that serve [artifacts](../02-Claude-Code-CLI/artifacts.md) in those apps. Allowing `claude.ai` while blocking those hosts produces a blank page rather than an error. See [network access requirements](../16-Mobile-Desktop/desktop.md#network-access-requirements) on the Desktop page. Claude Desktop and claude.ai also render some tool results inside a conversation as interactive widgets, such as the [MCP Apps](https://claude.com/docs/connectors/building/mcp-apps/getting-started) some connectors provide. Those widgets load from generated subdomains of `claudemcpcontent.com`, so allow `*.claudemcpcontent.com` with the wildcard intact. If you block it, the rest of the app keeps working, but those widgets don’t load.

#### [](#third-party-hosts-for-artifact-fonts-and-libraries)Third-party hosts for artifact fonts and libraries

An [artifact](../02-Claude-Code-CLI/artifacts.md) that loads a typeface from [Google Fonts](../02-Claude-Code-CLI/artifacts.md#improve-the-visual-design) also requests `fonts.googleapis.com` and `fonts.gstatic.com`. Both hosts are optional. If you block them, artifacts render in fallback typefaces. Block with a fast rejection rather than a silent drop so the font request fails immediately instead of delaying the page’s first render. Artifacts can also load JavaScript libraries, such as React or a charting package, from the following hosts and from no other external host:

- `cdnjs.cloudflare.com`
- `cdn.jsdelivr.net`
- `cdn.tailwindcss.com`
- `code.jquery.com`
- `unpkg.com`
- `cdn.plot.ly`

If you block those hosts, the parts of an artifact that depend on a library don’t work, and unlike a blocked font, a blocked library has no fallback. Block with a fast rejection here too, so a blocked library request fails at once.

## [](#additional-resources)Additional resources

- [Settings files and precedence](../02-Claude-Code-CLI/settings.md)
- [Environment variables reference](../02-Claude-Code-CLI/env-vars.md)
- [Troubleshooting guide](../02-Claude-Code-CLI/troubleshooting.md)


Microsoft Foundry


Corporate launcher
