---
title: "Web client - Model Context Protocol"
source_url: "https://modelcontextprotocol.io/docs/draft/tools/inspector/web"
category: "06-MCP-Tools/General"
fetched_at: "2026-11-19T06:23:09Z"
last_modified: "Thu, 19 Nov 2026 06:22:15 GMT"
tags: ["cli", "mcp", "prompting"]
---

## On this page

Back to top

- [The session token](#the-session-token)
- [Dev mode](#dev-mode)
- [The tab bar](#the-tab-bar)
  - [The monitoring sidebar](#the-monitoring-sidebar)
- [Active sessions](#active-sessions)
- [Servers](#servers)
  - [Server Settings](#server-settings)
- [Tools](#tools)
  - [Load testing](#load-testing)
- [Resources](#resources)
- [Prompts](#prompts)
- [Apps](#apps)
- [Protocol, Network, and Console](#protocol-network-and-console)
- [Deep links](#deep-links)
- [Host binding and origins](#host-binding-and-origins)

Inspector

# Web client

Copy pageCopy page

A tab-by-tab walkthrough of the graphical MCP Inspector

Copy pageCopy page

The web client is the Inspector’s richest surface: a single-page app backed by a small Node server that owns the actual MCP connections. It is the default mode, so `npx @modelcontextprotocol/inspector` with no mode flag lands here.

```python
npx @modelcontextprotocol/inspector                       # empty, add servers in the UI
npx @modelcontextprotocol/inspector node build/index.js   # with an ad-hoc stdio server
npx @modelcontextprotocol/inspector --catalog ./mcp.json  # with a catalog file
```

## [](#the-session-token)The session token

The Node server behind the web client guards every `/api/*` route with a per-launch token, because it can spawn processes on your machine. The launcher prints a URL containing that token: **open that URL**, and don’t type `localhost:6274` from memory. The browser recovers the token from three places, in priority order:

1.  `window.__INSPECTOR_API_TOKEN__`, injected into `index.html` on every page load. This is what makes a bare-URL reload or a bookmark keep working.
2.  A `?MCP_INSPECTOR_API_TOKEN=...` query string, the form used in that printed URL.
3.  `sessionStorage`, as a backstop.

Set the `MCP_INSPECTOR_API_TOKEN` environment variable to pin a known token (useful for scripted launches), or set `DANGEROUSLY_OMIT_AUTH=true` to disable the check entirely, but only on a machine where nothing else can reach the port. Both are described under [Web backend environment variables](draft-tools-inspector-configuration.md#web-backend-environment-variables). What the token does and does not protect is described under [Security](2026-07-28-tools-inspector-security.md#the-web-backend-and-its-api-token).

## [](#dev-mode)Dev mode

`--dev` is a **web-only** flag. It runs the Vite dev server instead of serving the pre-built bundle, which matters if you’re working on the Inspector itself:

```python
mcp-inspector --web --dev
```

Production `--web` serves a built bundle. In the published package that bundle always ships; in a fresh source checkout it doesn’t, so the runner builds it on demand the first time you launch.

## [](#the-tab-bar)The tab bar

| Tab | Shown when | What it does |
|----|----|----|
| **Servers** | Always | The server list: add, edit, import, connect, and open per-server settings. |
| **Apps** | The server exposes MCP App tools | Renders a tool’s UI in a sandboxed frame. |
| **Tools** | `tools` capability | Browse schemas, fill arguments, call, inspect results. |
| **Prompts** | `prompts` capability | List prompts, supply arguments, preview generated messages. |
| **Resources** | `resources` capability | Browse, read, and subscribe to resources. |
| **Skills** | The server declares the Skills extension (SEP-2640), in either era | Browse and fetch the server’s skills. |
| **Tasks** | `capabilities.tasks` (legacy era) or the tasks extension (modern era) | Track long-running tool calls. |
| **Logs** | `logging` capability | Server `notifications/message` output, plus the era-appropriate level control. |
| **Protocol** | Always | The JSON-RPC transcript: requests, responses, notifications. |
| **Network** | HTTP / SSE servers | The raw HTTP view: status, headers, bodies. |
| **Console** | stdio servers | The server process’s `stderr`. |

**Network** and **Console** never appear together. Legacy and modern eras are described in [Protocol eras](2026-07-28-tools-inspector-protocol-eras.md).

### [](#the-monitoring-sidebar)The monitoring sidebar

**Tasks**, **Logs**, **Protocol**, **Network**, and **Console** form a *monitor group*. Pin the group and they leave the tab bar and move into a resizable right-hand column, so you can watch traffic while working in Tools or Resources. Drag the column’s edge to resize it, from 320 to 720 pixels wide. The column width and the selected monitor tab persist across reloads.

## [](#active-sessions)Active sessions

The web backend holds each connection open as a session, and a session can outlive the tab that opened it. When a tab closes or reloads, the backend keeps the session for 60 seconds, so that a reload or an OAuth redirect can pick it back up, and then closes it, ending a stdio server process with it. **Active Sessions** lists every session the backend holds, from every tab, so you can find one that outlived its tab, or one whose server crashed, and end it without restarting the Inspector. Open it with the **Active sessions** button in the header, between the disconnect button and **Client settings**.

Each row shows the server and its session ID, the transport, the status, when the session was created, when a tab was last attached to it (`now`, or `never`), and how many events are queued for a tab to collect.

| Status | Meaning |
|----|----|
| **This tab** | The session this tab is using. It also shows **Attached**. |
| **Attached** | A tab is connected to the session now. |
| **Detached** | No tab is attached. Events queue until a tab reattaches or the backend closes it. |
| **Closed** | The session’s transport has died, such as a stdio server process that exited or crashed. |

**Terminate** closes the session’s connection, which ends its stdio server process, and drops it from the list. A tab still attached to it is told that the connection was terminated. The refresh button re-reads the list.

The list and the terminate action are backend routes, `GET /api/mcp/sessions` and `DELETE /api/mcp/sessions/<id>`, and like every other `/api` route they require the [session token](#the-session-token).

## [](#servers)Servers

The Servers screen is the entry point. A server row carries its transport, its connection state, and a control that opens its per-server settings. Where that list comes from, and whether it’s editable, depends on how you launched:

| Launch | Server list | Editable? |
|----|----|----|
| `mcp-inspector --web` | The default catalog `~/.mcp-inspector/mcp.json`, seeded on first launch | Yes |
| `--catalog <path>` | That file, seeded with the sample servers if missing | Yes |
| `--config <path>` | That file, read-only (never written or seeded) | No |
| `--server-url <url>` or a positional command | One ad-hoc server, held in memory | No |

On a first launch the web client seeds the catalog with three sample servers: a filesystem server scoped to `/tmp`, the canonical “everything” reference server, and the MCP org’s hosted example server (Streamable HTTP, with OAuth via dynamic client registration). See [Configuration and flags](draft-tools-inspector-configuration.md) for the full rules, including why the CLI and TUI seed an empty catalog instead.

### [](#server-settings)Server Settings

- **Protocol Era**: `legacy` / `auto` / `modern`. See [Protocol eras](2026-07-28-tools-inspector-protocol-eras.md).
- **Log Level per Request**: the level a modern-era connection stamps on each outgoing request by default, or `off` to opt out (see [Logging](2026-07-28-tools-inspector-protocol-eras.md#logging)).
- **Advertised Extensions**: which extensions the Inspector declares in `capabilities.extensions`. A debugging knob: a server may legitimately change what it registers based on what you advertise. Uncheck the Tasks extension and reconnect against the `test-servers/configs/advertised-extensions-http.json` fixture (setup in [Reproducing each era locally](2026-07-28-tools-inspector-protocol-eras.md#reproducing-each-era-locally)) to watch a tool disappear.
- **Roots**: the roots advertised via the `roots` client capability. `@modelcontextprotocol/server-filesystem`, for instance, calls `roots/list` to learn its allowed directories.
- **Headers**, **timeouts**, and **OAuth** fields. Headers are saved in the catalog as written; OAuth client secrets and stdio `env:` values go to the [secret store](draft-tools-inspector-configuration.md#where-secrets-are-stored).
- **OAuth Settings**: client ID and secret, a read-only **Redirect URI** to copy into a pre-registered client (it follows the origin you opened the Inspector at), **Scopes** (space-separated), **Request refresh token**, **Revoke tokens on clear**, additional authorization parameters, authorization and token URL overrides, and **Insufficient-scope response**, which decides whether a `403 insufficient_scope` triggers [step-up](draft-tools-inspector-authorization.md#mid-session-re-authorization) or surfaces the error.
- **Fetch Lists One Page at a Time**: when off, list results are auto-aggregated across pages on connect; when on, each list loads page 1 only with a **Load next page** control and an *N pages loaded* status. Reproduce with `test-servers/configs/pagination-http.json`, which paginates 12 tools, resources, and prompts into three pages each.

A footer at the bottom of **Server Settings**, **Client Settings** and the **Add / Edit / Clone server** dialogs names the secret store in use, so you see it where you type a secret. It turns into a warning when secrets are memory-only (lost on restart), in an unencrypted file, in a file with loose permissions, or in a file that can’t be read.

## [](#tools)Tools

Select a tool to see its description, its input schema rendered as a form, and its annotations. Fill the form and call it; the result renders below with structured content, embedded resources, and images handled natively. On modern-era servers this screen also shows mirrored `Mcp-Param-*` headers, excluded tools, and distinct `-32602` error panels, all covered in [Protocol eras](2026-07-28-tools-inspector-protocol-eras.md#tools-mirrored-headers-and-excluded-tools).

### [](#load-testing)Load testing

A tool’s **Load test** button, beside **Execute Tool**, opens a panel that calls the tool, or a pasted scenario, repeatedly and concurrently over this tab’s connection, then shows a latency and error-rate summary. See [Load testing](draft-tools-inspector-load-testing.md#in-the-web-client).

## [](#resources)Resources

Lists resources and resource templates with their MIME types and descriptions, reads content on selection, and offers **Subscribe** on servers that support subscriptions. The subscription mechanics differ by era; see [Resource subscriptions](2026-07-28-tools-inspector-protocol-eras.md#resource-subscriptions).

## [](#prompts)Prompts

Lists prompt templates with their arguments, and renders the generated messages for the arguments you supply, which is the fastest way to confirm a prompt produces what you intended.

## [](#apps)Apps

[MCP Apps](../Extensions/extensions-apps-overview.md) are tools that carry UI. The Apps tab renders one in a sandboxed iframe served from a **separate port**, exercises the `ui/*` bridge, and shows the view’s `ui/message` submissions and its `notifications/message` logs in panels below the frame.

- The sandbox listens on its own port, `6275` by default (set it with `MCP_SANDBOX_PORT`). An app whose UI resource declares `_meta.ui.domain` has its document served from a third listener, the app origin, on `6278` by default (`MCP_APP_ORIGIN_PORT`). Expose or forward both along with the web port.
- The sandbox is gated by a `frame-ancestors` CSP, and a bracketed IPv6 literal is not a valid CSP host-source, so browse the Inspector at `localhost`, `127.0.0.1`, a hostname, or a LAN IPv4, **not** at a bare `http://[::1]:...`.
- By default the sandbox URL is plain `http` on the bind address, so an `https://` Inspector page blocks the frame as mixed content. That applies whether the page is `https` through a proxy or through `INSPECTOR_TLS_KEY_PATH` and `INSPECTOR_TLS_CERT_PATH`, which cover the UI listener only. Behind a TLS reverse proxy, set `MCP_SANDBOX_FULL_ADDRESS` (and `MCP_APP_ORIGIN_FULL_ADDRESS`) to the public `https://` address the browser reaches each listener at. Neither may share an origin with the Inspector UI; a value that does is ignored with a warning.

See [Recipes](2026-07-28-tools-inspector-recipes.md#reviewing-an-mcp-app) for the CLI-first automated review flow.

## [](#protocol-network-and-console)Protocol, Network, and Console

The three tabs show the same traffic at different levels of detail:

- **Protocol**: the JSON-RPC transcript. Requests paired with responses, notifications inline, [MRTR](2026-07-28-tools-inspector-protocol-eras.md#multi-round-tool-results-mrtr) rounds grouped as one conversation, and spec errors rendered by class.
- **Network**: the HTTP layer, for SSE and Streamable HTTP servers. Status codes, request and response headers, and bodies. On modern connections the standardized `Mcp-*` headers are highlighted and sentinel values decoded.
- **Console**: the connected stdio server process’s `stderr`, which is where most stdio servers put their own diagnostics.

Secrets in Network headers and bodies are masked, with a control to reveal them; Protocol and Console show traffic as sent. Entries can be cleared or exported.

## [](#deep-links)Deep links

A driver (a script, a CI harness, or the CLI’s [`--print-handoff`](draft-tools-inspector-authorization.md#handing-off-from-the-web-client-to-the-cli)) can reach a *connected* Inspector with a single navigation:

```python
http://127.0.0.1:6274/?serverUrl=<url>&transport=http|sse&autoConnect=<token>
```

| Parameter | Meaning |
|----|----|
| `serverUrl` | The MCP server URL. Restricted to `http:` / `https:`; a crafted `javascript:` or `file:` value is rejected. |
| `transport` | `http` (default) or `sse`. |
| `autoConnect` | **Required CSRF gate.** Must equal the per-launch session token, which only whatever started the server knows. |

Three further parameters land you on a *rendered app*: `openApp=<toolName>` names the tool, `appArgs=<base64url(JSON)>` supplies its arguments (merged over the tool’s schema defaults), and `autoOpen=<token>` fires the tool call automatically. Because `autoOpen` fires a call, it carries the same mandatory token gate as `autoConnect`.

## [](#host-binding-and-origins)Host binding and origins

By default the Inspector binds `127.0.0.1` and accepts requests only from the loopback origins for its port. Treat both defaults as security boundaries, since the backend spawns processes on your machine. A `Host` header allow-list runs ahead of every route, including `GET /`. A request is answered `403` unless its `Host` is `localhost` or a `*.localhost` name, an IPv4 or bracketed IPv6 literal, the bind host, the hostname of an `ALLOWED_ORIGINS` entry, or an entry of `MCP_INSPECTOR_ALLOWED_HOSTS`. The port is not compared. A same-origin `GET /` carries no `Origin` header, so the origin allow-list never sees it, and the `Host` check is what stops a DNS-rebinding page from loading the page and reading the token out of it. Binding all interfaces (`HOST=0.0.0.0`) is **refused** unless you set `DANGEROUSLY_BIND_ALL_INTERFACES=true`. Binding a *specific* non-loopback address is allowed with no opt-in, since that’s a single deliberate exposure rather than every interface at once. See the [Hosting on a network](2026-07-28-tools-inspector-recipes.md#hosting-on-a-network) recipe for the full matrix, and [Configuration](draft-tools-inspector-configuration.md#web-backend-environment-variables) for the variables.
