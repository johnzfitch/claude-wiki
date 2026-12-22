---
title: "Using the CLI - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/cli-sdks-libraries/cli/using"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:27:45Z"
tags: ["api", "cli"]
---

2.  [CLI](cli-sdks-libraries-cli-quickstart.md)

# Using the CLI

Command structure, output formats, GJSON transforms, request bodies, and debugging for the ant CLI.

This page covers the `ant` CLI’s input and output mechanics that apply across every endpoint. To install and authenticate, see the [CLI quickstart](cli-sdks-libraries-cli-quickstart.md). To chain commands and version-control resources, see [CLI scripting and automation](cli-sdks-libraries-cli-scripting.md).

## Command structure

Commands follow a `resource action` pattern. Nested resources use colons:

```
ant <resource>[:<subresource>] <action> [flags]
```



Run `ant --help` for the full resource list, or append `--help` to any subcommand for its flags.

Resources in beta (including agents, sessions, deployments, and environments) live under the `beta:` prefix. Commands in this namespace automatically send the appropriate `anthropic-beta` header for that resource, so you don’t need to pass it yourself. Use `--beta <header>` only to override the default (for example, to opt into a different schema version).

```python
ant models list
ant messages create --model claude-opus-5-6 --max-tokens 1024 ...
ant beta:agents retrieve --agent-id agent_01...
ant beta:sessions:events list --session-id session_01...
```



### Global flags

| Flag | Description |
|----|----|
| `--profile` | Named profile to use for this command. With the [latest version of `ant`](cli-sdks-libraries-cli-quickstart.md#installation), it takes precedence over `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN`. See [Switch between workspaces](cli-sdks-libraries-cli-authentication.md#switch-between-workspaces) in CLI authentication options. |
| `--api-key-stdin` | Read the API key from standard input. The flag reads all of standard input, so pass the request body with [flags](#flags). |
| `--auth-token-stdin` | Read the bearer token from standard input. The flag reads all of standard input, so pass the request body with [flags](#flags). |
| `--format` | Output format: `auto`, `json`, `jsonl`, `yaml`, `pretty`, `raw`, `explore` |
| `--transform` | Filter or reshape the response with a GJSON path. See [Transform output with GJSON](#transform-output-with-gjson). |
| `-r`, `--raw-output` | Print string results without surrounding quotes, like `jq -r` |
| `--base-url` | Override the API base URL |
| `--workspace-id` | Workspace ID (`wrkspc_...`) to send as the `anthropic-workspace-id` header, for [API keys scoped to the organization](manage-claude-api-keys.md#select-a-workspace). Same as setting `ANTHROPIC_WORKSPACE_ID`. [Admin API](manage-claude-admin-api.md) commands take their own `--workspace-id`, which names the workspace they manage. |
| `--debug` | Print full HTTP request and response to stderr |
| `--color`, `--no-color` | Turn colored output on or off. By default, standard output is colored only when it goes to a terminal. Either flag overrides the `NO_COLOR` environment variable, but not `FORCE_COLOR`. |
| `--format-error`, `--transform-error` | Same as `--format` and `--transform` but applied to [error responses](cli-sdks-libraries-cli-scripting.md#inspect-errors) |
| `--google-cloud-*` | Settings for [Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md). Use them instead of `--workspace-id` and `--base-url`. The flags are `--google-cloud-project`, `--google-cloud-workspace-id`, `--google-cloud-location`, and `--google-cloud-base-url`. For defaults and environment variables, see that page’s [Project, location, and workspace resolution](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#project-location-and-workspace-resolution) section. |

## Output formats

`auto` and `json` print indented JSON. `pretty` draws a box around the response for people to read, and its output isn’t JSON.

Commands that create or modify resources default to `auto`. List and retrieve commands default to the [interactive explorer](#interactive-explorer) when writing to a terminal, and to indented JSON when piped. Override either default with `--format`:

```python
ant models retrieve --model-id claude-opus-5-6 --format yaml
```



Output



```python
type: model
id: claude-opus-5-6
...
```

List endpoints auto-paginate. To parse list output in a script, use `--format jsonl`. Each item is one line of JSON, so `head` and `grep` return whole items. With `--format yaml`, a list’s items or a stream’s events form one YAML list that a YAML parser can read. With `--format yaml --raw-output`, strings that `--transform` selects print as plain lines instead.

### Interactive explorer

The explorer is a fold-and-search TUI for browsing large responses. Arrow keys expand and collapse nodes, `/` searches, and `q` exits. List and retrieve commands open it by default when connected to a terminal. Pass `--format explore` to open it explicitly:

```python
ant models list --format explore
```



## Transform output with GJSON

Use `--transform` to reshape responses before printing. The expression is a [GJSON path](https://github.com/tidwall/gjson/blob/master/SYNTAX.md). For list endpoints the transform runs against each item individually, not the envelope:

```python
ant beta:agents list --transform "{id,name,model}" --format jsonl
```



Output



```python
{"id": "agent_011CYm1BLqPX...", "name": "Docs CLI Test Agent", "model": "claude-opus-5-6"}
{"id": "agent_011CYkVwfaEt...", "name": "Coffee Making Assistant", "model": "claude-opus-5-6"}
{"id": "agent_011CYixHhtUP...", "name": "Coding Assistant", "model": "claude-opus-5-6"}
```

What happens when the expression matches nothing depends on what it runs against:

- **A response body:** The command fails. It prints an error and the body to stderr, prints nothing to stdout, and exits with code 1. The CLI has already sent the request, so a command that creates or changes a resource still does so. This case covers a command that returns one resource and a list command with `--format raw`.
- **Each item of a list or a stream:** The item prints in full, and the command doesn’t fail.

### Extract a scalar

To capture a single field as an unquoted string (for example, the ID of a newly created resource), pair `--transform` with `--raw-output`. The result prints without JSON quotes and is ready to assign to a shell variable:

```python
AGENT_ID=$(ant beta:agents create \
  --name "My Agent" \
  --model '{id: claude-opus-5-6}' \
  --transform id --raw-output)
```





`--raw-output` is distinct from `--format raw`. `--raw-output` strips JSON quotes from string results, like `jq -r`. `--format raw` prints the response body’s raw JSON bytes without auto-paginating; on list endpoints it applies `--transform` to the pagination envelope rather than to each item.

## Passing request bodies

The right input mechanism depends on the shape of the data. Use **flags** for scalar fields and short structured values. Pass a **stdin** document for nested or multiline bodies. Use **`@file` references** to pull file contents into string or binary fields.

### Flags

Scalar fields map directly to flags. Structured fields accept a relaxed YAML-like syntax (unquoted keys, optional quotes around strings) or strict JSON:

```python
ant beta:sessions create \
  --agent '{type: agent, id: agent_011CYm1BLqPXpQRk5khsSXrs, version: 1}' \
  --environment-id env_01595EKxaaTTGwwY3kyXdtbs \
  --title "CLI docs test session"
```



Repeatable flags build arrays. Each `--tool` or `--event` appends one element:

```python
ant beta:agents create \
  --name "Research Agent" \
  --model '{id: claude-opus-5-6}' \
  --tool '{type: agent_toolset_20260401}' \
  --tool '{type: custom, name: search_docs, description: Search the documentation, input_schema: {type: object, properties: {query: {type: string}}}}'
```



### Stdin

To supply the full request body, pass a JSON or YAML document on stdin. The CLI sends every field of the document, including nested fields that no flag matches. It merges the document’s fields with your flags, and flags take precedence. A heredoc is convenient for multiline YAML. Quote the delimiter (as in `<<'YAML'`) to disable variable expansion inside the body.

```python
ant beta:agents create <<'YAML'
name: Research Agent
model: claude-opus-5-6
system: |
  You are a research assistant. Cite sources for every claim.
tools:
  - type: agent_toolset_20260401
YAML
```



If another command produces the document, save it to a file, then redirect the file, as in `< body.json`. Don’t pipe it. If the document arrives too late, the CLI can send the request without it and give no warning.

The CLI expands [file references](#file-references), such as `@./notes.txt`, in a stdin document: it reads the files that the document names and sends their contents in the request.



A stdin document can name any file that you can read. Use one only if you trust its source as much as your own command line.

### File references

Flags that take a file path, such as `--file` on the upload command, accept a bare path:

```python
ant files upload --file ./report.pdf
```



To inline a file’s contents into a string-valued field of a stdin document, prefix the path with `@` and wrap it in quotes:

```python
ant beta:agents create \
  --name "Researcher" --model '{id: claude-opus-5-6}' <<'YAML'
system: "@./prompts/researcher.txt"
YAML
```



Structured flag values work the same way. To send a PDF to the Messages API:

```python
ant messages create \
  --model claude-opus-5-6 \
  --max-tokens 1024 \
  --message '{role: user, content: [
    {type: document, source: {type: base64, media_type: application/pdf, data: "@./scan.pdf"}},
    {type: text, text: "Extract the text from this scanned document."}
  ]}'
```



The CLI detects the file type and encodes binary files as base64 automatically. To force a specific encoding, use `@file://` for plain text or `@data://` for base64.

In a stdin document or a structured flag value, such as the value of `--message`, escape a leading `@` to send it as text. The escape depends on the quotes in the YAML or JSON itself, not on the shell’s quotes:

- **YAML or JSON with double quotes:** `"\\@username"`
- **YAML with single quotes or no quotes:** `\@username`

## Custom headers

To add your own HTTP headers to the CLI’s API requests, set the `ANTHROPIC_CUSTOM_HEADERS` environment variable. For example, a proxy or gateway between the CLI and the API might require a header. Write each header as `Name: value`, with one header on each line. To use this variable, run the [latest version of `ant`](cli-sdks-libraries-cli-quickstart.md#installation).

```python
ANTHROPIC_CUSTOM_HEADERS="X-Team: docs
X-Environment: staging" ant models list
```



To see the headers that a command sends, run it with the [`--debug` flag](#debugging).

The CLI sends your API key in the [`Authorization` header](../Endpoints/migration-2026-10-21.md#sdk-authorization-bearer). If a proxy or gateway requires the key in `X-Api-Key`, add the line `X-Api-Key: <key>` to `ANTHROPIC_CUSTOM_HEADERS`. Then, unset `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN` so that the CLI doesn’t also send `Authorization`.

With `--profile`, requests ignore `ANTHROPIC_BASE_URL` and any `Authorization` or `X-Api-Key` line in `ANTHROPIC_CUSTOM_HEADERS` unless you pipe a key or token to the command. Name the proxy or gateway with `--base-url` or the profile’s `base_url`. For the other rules, see [Switch between workspaces](cli-sdks-libraries-cli-authentication.md#switch-between-workspaces) in CLI authentication options.

If you export `ANTHROPIC_CUSTOM_HEADERS`, other programs in the same terminal that read it send those headers too. These include Claude Code and programs that use the SDK.

On [Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md), the CLI ignores `ANTHROPIC_CUSTOM_HEADERS`, so custom headers are not available.

## Debugging

Add `--debug` to any command to print the exact HTTP request and response (headers and body) to stderr. API keys are redacted.

```python
ant --debug beta:agents list
```



Output



```python
GET /v1/agents HTTP/1.1
Host: api.anthropic.com
Anthropic-Beta: managed-agents-2026-04-01
Anthropic-Version: 2026-10-21
Authorization: Bearer <REDACTED>
...
```

## Available resources

Every API resource the CLI exposes is documented in the [API reference](../Endpoints/cli-messages-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return.. For a local list, run `ant --help`, and append `--help` to any subcommand for its flags and parameters.

## Next steps



[CLI scripting and automation](cli-sdks-libraries-cli-scripting.md)

Version control for API resources, scripting patterns, and use from Claude Code



[API reference](../Endpoints/cli-messages-create.md)

Endpoint-specific parameters, request fields, and response schemas



[CLI authentication options](cli-sdks-libraries-cli-authentication.md)

API keys, headless hosts, multiple workspaces, and named profiles

[PreviousAuthentication options](cli-sdks-libraries-cli-authentication.md)[NextScripting and automation](cli-sdks-libraries-cli-scripting.md)
