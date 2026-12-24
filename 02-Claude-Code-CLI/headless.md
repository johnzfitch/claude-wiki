---
title: "Run Claude Code programmatically - Claude Code Docs"
source_url: "https://code.claude.com/docs/en/headless"
category: "02-Claude-Code-CLI"
fetched_at: "2026-12-24T06:23:53Z"
last_modified: "Thu, 24 Dec 2026 06:09:01 GMT"
tags: ["claude-code"]
---

## On this page

Back to top

- [Basic usage](#basic-usage)
  - [Start faster with bare mode](#start-faster-with-bare-mode)
  - [Background tasks at exit](#background-tasks-at-exit)
  - [Read answers when background work starts another turn](#read-answers-when-background-work-starts-another-turn)
  - [Check whether claude -p stopped waiting for a subagent](#check-whether-claude-p-stopped-waiting-for-a-subagent)
  - [Give a long subagent command more time](#give-a-long-subagent-command-more-time)
  - [MCP work when a non-interactive run ends](#mcp-work-when-a-non-interactive-run-ends)
  - [Stop a run with SIGTERM](#stop-a-run-with-sigterm)
  - [If the working directory is deleted](#if-the-working-directory-is-deleted)
  - [If a sandboxed command can’t find your credentials](#if-a-sandboxed-command-can%E2%80%99t-find-your-credentials)
- [Examples](#examples)
  - [Pipe data through Claude](#pipe-data-through-claude)
  - [Add Claude to a build script](#add-claude-to-a-build-script)
  - [Get structured output](#get-structured-output)
  - [Stream responses](#stream-responses)
  - [Follow subagent messages](#follow-subagent-messages)
  - [Handle API retries](#handle-api-retries)
  - [Read session metadata](#read-session-metadata)
  - [Fail CI when a plugin or MCP server doesn’t load](#fail-ci-when-a-plugin-or-mcp-server-doesn%E2%80%99t-load)
  - [Track plugin installs](#track-plugin-installs)
  - [Auto-approve tools](#auto-approve-tools)
  - [Turn off permission prompts in unattended runs](#turn-off-permission-prompts-in-unattended-runs)
  - [Create a commit](#create-a-commit)
  - [Customize the system prompt](#customize-the-system-prompt)
  - [Continue conversations](#continue-conversations)
  - [Change when a session compacts](#change-when-a-session-compacts)
- [Next steps](#next-steps)

Automation

# Run Claude Code programmatically

Copy pageCopy page

Use the Agent SDK to run Claude Code programmatically from the CLI, Python, or TypeScript.

Copy pageCopy page

The [Agent SDK](../05-Agent-SDK/agent-sdk-overview.md) gives you the same tools, agent loop, and context management that power Claude Code. It’s available as a CLI for scripts and CI/CD, or as [Python](../05-Agent-SDK/agent-sdk-python.md) and [TypeScript](../05-Agent-SDK/agent-sdk-typescript.md) packages for full programmatic control. To run Claude Code in non-interactive mode, pass `-p` with your prompt and the [CLI options](cli-reference.md) you need:

```python
claude -p "Find and fix the bug in auth.py" --allowedTools "Read,Edit,Bash"
```

This page covers using the Agent SDK via the CLI (`claude -p`). For the Python and TypeScript SDK packages with structured outputs, tool approval callbacks, and native message objects, see the [full Agent SDK documentation](../05-Agent-SDK/agent-sdk-overview.md).

## [](#basic-usage)Basic usage

Add the `-p` (or `--print`) flag to any `claude` command to run it non-interactively. Not every [CLI option](cli-reference.md) combines with `-p`. Claude Code rejects `--bg`, and rejects `--cloud` with a task description, with an error naming the conflict; `--cloud` with a session ID and `-p` instead [queues a message into that cloud session](claude-code-on-the-web.md#send-follow-ups-from-the-cli) and exits. Options you’ll combine with `-p` often include:

- `--continue` for [continuing conversations](#continue-conversations)
- `--allowedTools` for [auto-approving tools](#auto-approve-tools)
- `--output-format` for [structured output](#get-structured-output)

This example asks Claude a question about your codebase and prints the response:

```python
claude -p "What does the auth module do?"
```

Claude Code exits with code 0 on success and a non-zero code when the run fails. If you pass an invalid flag, Claude Code reports the error to stderr before the run starts. Some failures inside the run, such as missing authentication, print as the result on stdout.

### [](#start-faster-with-bare-mode)Start faster with bare mode

Add `--bare` to reduce startup time by skipping auto-discovery of your hooks, skills, custom commands, [subagents](../09-Agents-Patterns/sub-agents.md), MCP servers, auto memory, and CLAUDE.md. Without it, `claude -p` discovers and loads them as an interactive session would, including anything configured in the working directory or `~/.claude`. In bare mode, Claude Code still reads settings files and their [permission rules](permissions.md#what-runs-before-you-trust-a-folder), but a hook in `~/.claude/settings.json` or an MCP server in the project’s `.mcp.json` won’t run. A directory you name with `--add-dir` is a special case: bare mode loads skills from its `.claude/skills/` folder, but still skips its `.claude/commands/` and `.claude/agents/` folders. [Skills from additional directories](../08-Plugins-Skills/skills.md#skills-from-additional-directories) covers what does and doesn’t load.

If you omit `--bare`, `claude -p` runs the hooks in a project’s `.claude/settings.json` and connects the MCP servers in its `.mcp.json`, even in a folder you’ve never trusted. You see no workspace trust dialog and no per-server approval prompt. To limit what a repository can run in a `-p` session, see [What runs before you trust a folder](permissions.md#what-runs-before-you-trust-a-folder).

This example runs a one-off summarize task in bare mode and pre-approves the Read tool so the call completes without a permission prompt. Set `ANTHROPIC_API_KEY` before running it, because bare mode doesn’t use your subscription login:

```python
claude --bare -p "Summarize README.md" --allowedTools "Read"
```

To use the Anthropic API in bare mode, set `ANTHROPIC_API_KEY` in the environment, with a key created in the [Claude Console](../04-API-Reference/Other/platform-claude-com-playground.md), or supply an `apiKeyHelper` in the `--settings` JSON. In this mode, Claude Code doesn’t use your claude.ai login, your Console login, or the [`CLAUDE_CODE_OAUTH_TOKEN`](authentication.md#generate-a-long-lived-token) variable. Amazon Bedrock, Google Cloud’s Agent Platform, and Microsoft Foundry continue to read their own provider credentials as usual. In bare mode Claude has access to the Bash, file read, and file edit tools. Pass the context you need with a flag:

| To load | Use |
|----|----|
| System prompt additions | `--append-system-prompt`, `--append-system-prompt-file` |
| Settings | `--settings <file-or-json>` |
| MCP servers | `--mcp-config <file-or-json>` |
| [Custom agents](../09-Agents-Patterns/sub-agents.md#choose-the-subagent-scope) | `--agents <file-or-json>` |
| A plugin | `--plugin-dir <path>`, `--plugin-url <url>` |

Hooks still don’t run in bare mode when you pass them with `--settings`, or in the [`hooks/hooks.json`](../08-Plugins-Skills/plugins-components.md#hooks) or [`hooks` manifest key](../08-Plugins-Skills/plugins-reference.md#hooks) of a plugin you load with a flag. [Agent SDK hook callbacks](../05-Agent-SDK/agent-sdk-hooks.md) don’t run either. Don’t use bare mode for a run that needs these hooks. Bare mode also limits what happens while the session runs:

- **MCP servers**: only servers supplied on the command line connect, for example with `--mcp-config`. In an interactive session, Claude Code also skips the automatic IDE connection unless you pass `--ide`.
- **System reminders**: Claude receives your prompts and the tool results without the [system reminders](glossary.md#system-reminder) Claude Code would add alongside them. For example, Claude isn’t told when a file it edited earlier changes on disk, and it doesn’t get the list of available skills, including skills from an `--add-dir` folder.
- **Background tasks**: Claude can’t run background commands or background subagents, and the other features that [`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`](env-vars.md) turns off are off too. A command that reaches its [timeout](tools-reference.md#timeout-and-output-limits) stops instead of [moving to the background](tools-reference.md#background-commands).

Before v2.1.286, these limits held only partly: an interactive `--bare` session connected the MCP servers that a normal session would, every `--bare` session sent system reminders, and background tasks stayed available.

`--bare` is the recommended mode for scripted and SDK calls that don’t need hooks, and will become the default for `-p` in a future release.

### [](#background-tasks-at-exit)Background tasks at exit

After Claude finishes its turn and stdin has closed, a `claude -p` run can stay open to wait for background work that Claude started. By default, Claude Code stops background work 10 minutes after Claude’s most recent turn and discards that work’s partial results. Work can continue past this 10-minute cap while a [self-paced `/loop` wakeup](scheduled-tasks.md#let-claude-choose-the-interval) is pending or a [background command](tools-reference.md#background-commands) from the main conversation is running. To change the cap, set [`CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS`](env-vars.md) in milliseconds, or to `0` for no cap. The run waits for background work such as background commands, subagents and workflows, Monitor watches, and pending `/loop` wakeups:

- **[Background commands](tools-reference.md#background-commands)**: for a command that the main conversation started, for example a dev server or a watch build, the run waits until the command exits or reaches its [time limit](tools-reference.md#time-limit-for-background-commands). Claude then takes one more turn with the outcome. While the command runs, the 10-minute cap doesn’t end the wait.
- **Background [subagents](../09-Agents-Patterns/sub-agents.md) and workflows**: the run stays open until each one finishes or the 10-minute cap ends the wait.
- **[Monitor](tools-reference.md#monitor-tool) watches**: the run waits until the watch times out or the 10-minute cap ends the wait, whichever comes first. While it waits, Claude keeps responding to what the watch reports. By default, a watch times out five minutes after Claude starts it.
- **Pending wakeups**: if you use the default `--input-format text`, Claude Code waits for each [self-paced `/loop` wakeup](scheduled-tasks.md#let-claude-choose-the-interval) that Claude schedules. Wakeups continue until the [loop ends](scheduled-tasks.md#stop-a-loop), even past the 10-minute cap. To cap other background work while a wakeup is pending, set `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` explicitly, for example to `600000` for 10 minutes.

When stderr is a terminal and the run has waited five seconds, Claude Code prints a line to stderr that starts with `Waiting for background work to finish` and names the work. With [`json` or `stream-json` output](#get-structured-output), the line prints only when stdout isn’t a terminal, so the JSON your script reads never carries it. Background work can stop before it finishes or times out, for example:

- **Closed stdout**: if your program passes the `--input-format stream-json` flag and closes both stdin and stdout, background commands and Monitor watches can stop, with `Nothing reads the output any more` on stderr. To let them finish, keep reading stdout until the run exits.
- **Budget cap**: if you set a [`--max-budget-usd`](cli-reference.md#cli-flags) cap and the run reaches it, Claude Code stops the remaining background work instead of waiting.

#### [](#read-answers-when-background-work-starts-another-turn)Read answers when background work starts another turn

When background work starts another turn, the `result` field in `json` output contains only the last turn’s text. On Claude Code v2.1.353 or later, the `earlier_results` array lists Claude’s answers from earlier turns as strings, oldest first. Claude Code includes the array only when Claude answered in an earlier turn. This command uses [jq](https://jqlang.org/) to print the earlier answers, then the last turn’s text:

```python
claude -p "Run the test suite in the background and report the result" \
  --allowedTools "Bash" \
  --output-format json \
  | jq -r '.earlier_results[]?, .result'
```

With the default `text` output, Claude Code prints each turn’s result. Before v2.1.295, it printed only the last turn’s result.

#### [](#check-whether-claude-p-stopped-waiting-for-a-subagent)Check whether `claude -p` stopped waiting for a subagent

If a `claude -p` run exits with code 0 but its answer is missing a background subagent’s work, check stderr for a line that starts with `Background tasks still running`. That line means that Claude Code reached the [10-minute cap on waiting for background work](#background-tasks-at-exit) and stopped the work that the line names. To make the run wait longer, raise the [`CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS`](env-vars.md) environment variable, for example `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=1800000 claude -p "<prompt>"` for 30 minutes.

#### [](#give-a-long-subagent-command-more-time)Give a long subagent command more time

When a subagent’s long command [moves to the background](tools-reference.md#foreground-commands-that-move-to-the-background) at its timeout, a `claude -p` run can exit with code 0 before the command finishes. To raise the default timeout above the command’s run time, set [`BASH_DEFAULT_TIMEOUT_MS`](env-vars.md), for example `BASH_DEFAULT_TIMEOUT_MS=300000 claude -p "<prompt>"` for five minutes. For a background subagent’s command over 10 minutes, also raise the [10-minute cap](#background-tasks-at-exit).

#### [](#mcp-work-when-a-non-interactive-run-ends)MCP work when a non-interactive run ends

A `claude -p` run doesn’t wait for MCP work in the background:

- **[MCP tasks](../06-MCP-Tools/General/mcp.md#mcp-tasks-that-run-on-the-server)**: on a remote server the job goes on. To follow it again, [resume that session](../06-MCP-Tools/General/mcp.md#exit-clear-or-resume-while-an-mcp-task-runs), not as a one-shot `claude -p "<prompt>"` run.
- **MCP calls that [automatic backgrounding](../06-MCP-Tools/General/mcp.md#automatic-backgrounding-of-long-tool-calls) moved**: the call’s result is lost.

### [](#stop-a-run-with-sigterm)Stop a run with SIGTERM

If you stop a `claude -p` run with SIGTERM, for example with `kill` or from a process supervisor, Claude Code exits with code 143. Claude Code leaves the turn that was in progress unfinished and records no result for it. To end the turn instead, send SIGINT, or call the Agent SDK’s `interrupt()`, before you stop the process. On SIGTERM, Claude Code terminates the process tree of any Bash command that is still running. Claude Code then runs [`SessionEnd` hooks](../07-Hooks/hooks.md#sessionend) and exits. While exiting, Claude Code starts no new tool call, sends no new model request, and runs no hook other than `SessionEnd`. If the run was in the middle of a command or waiting on a permission prompt when the signal arrived, Claude Code handles that step as follows:

- **Running a command**: Claude Code records the command as killed in the session.
- **Waiting for an answer to a permission prompt**: if you send SIGTERM to the process, Claude Code leaves the prompt unanswered. If your program closes the session through the Agent SDK, the SDK ends Claude Code’s input before sending any signal, and Claude Code cancels the prompt as soon as the input ends.

When you [resume the session](#continue-conversations), Claude Code leaves the interrupted turn as it is, and your next prompt drives the conversation. To have Claude Code continue the interrupted turn on resume instead, set [`CLAUDE_CODE_RESUME_INTERRUPTED_TURN=1`](env-vars.md).

### [](#if-the-working-directory-is-deleted)If the working directory is deleted

If the working directory of a `claude -p` or Agent SDK session is deleted mid-session, the session keeps running. When a turn starts while the directory is missing, Claude Code emits a [warning message](../05-Agent-SDK/agent-sdk-typescript.md#sdkinformationalmessage) in `stream-json` output, and shell commands fail until the directory exists again.

### [](#if-a-sandboxed-command-can’t-find-your-credentials)If a sandboxed command can’t find your credentials

With the [Bash sandbox](sandboxing.md) on, commands such as `aws` or an SSH-signed `git commit` can fail in a `claude -p` run. In Claude Code v2.1.341 or later, the sandbox [hides common credential locations by default](sandbox-reference.md#credentials-hidden-by-default). If [retrying the command outside the sandbox](sandbox-setup.md#the-unsandboxed-retry-escape-hatch) needs approval and nobody is there to give it, the retry is denied. To give the command access to your credentials, follow [A command says you aren’t logged in](sandbox-troubleshooting.md#a-command-says-you-arent-logged-in) on the machine that runs the script.

## [](#examples)Examples

These examples highlight common CLI patterns. Where a command names a file such as `auth.py` or `build-error.txt`, substitute a file from your own project. In CI or other scripted environments, add [`--bare`](#start-faster-with-bare-mode) so Claude Code starts without loading your hooks, auto memory, or `CLAUDE.md`.

### [](#pipe-data-through-claude)Pipe data through Claude

Non-interactive mode reads stdin, so you can pipe data in and redirect the response out. This example pipes a build log into Claude and writes the explanation to a file:

```python
cat build-error.txt | claude -p 'concisely explain the root cause of this build error' > output.txt
```

With `--output-format json`, the response payload includes `total_cost_usd` and a per-model cost breakdown, so scripted callers can track spend without consulting the [usage dashboard](../17-Billing-Plans/costs.md). When you continue an earlier conversation with `--continue` or `--resume`, the run reports the conversation’s whole total, [earlier runs’ spend included](../05-Agent-SDK/agent-sdk-cost-tracking.md#accumulate-costs-across-multiple-calls). Both figures are [client-side estimates](../05-Agent-SDK/agent-sdk-cost-tracking.md) and can differ from your actual bill.

Piped stdin is capped at 10MB. If you exceed the cap, Claude Code exits with a clear error and a non-zero status. To work with larger inputs, write the content to a file and reference the file path in your prompt instead of piping it.

If Claude Code can’t read stdin, for example because the process that started it disconnected its end, Claude Code prints a warning to stderr and continues with the prompt from the command line.

### [](#add-claude-to-a-build-script)Add Claude to a build script

You can wrap a non-interactive call in a script to use Claude as a project-specific linter or reviewer. This `package.json` script pipes the diff against `main` into Claude and asks it to report typos. Piping the diff means Claude doesn’t need Bash permission to read it, and the escaped double quotes keep the script portable to Windows:

```python
{
  "scripts": {
    "lint:claude": "git diff main | claude -p \"you are a typo linter. for each typo in this diff, report filename:line on one line and the issue on the next. return nothing else.\""
  }
}
```

Run it with `npm run lint:claude`.

### [](#get-structured-output)Get structured output

Use `--output-format` to control how responses are returned:

- `text` (default): plain text output
- `json`: structured JSON with result, session ID, and metadata
- `stream-json`: newline-delimited JSON for real-time streaming

This example returns a project summary as JSON with session metadata, with the text result in the `result` field:

```python
claude -p "Summarize this project" --output-format json
```

To avoid treating an error as Claude’s answer, check the `is_error` field before you use the `result` field. If an [API error](../05-Agent-SDK/agent-sdk-agent-loop.md#handle-the-result) such as a failed sign-in or a rate limit ends the run, `is_error` is `true`. The `subtype` field is still `"success"`. The `result` field can contain a short follow-up when [background work](#background-tasks-at-exit) starts another turn. In Claude Code v2.1.353 or later, look for Claude’s earlier answer in the [`earlier_results`](#read-answers-when-background-work-starts-another-turn) array. To get output conforming to a specific schema, use `--output-format json` with `--json-schema` and a [JSON Schema](https://json-schema.org/) definition. The response includes metadata about the request (session ID, usage, etc.) with the structured output in the `structured_output` field. This example extracts function names and returns them as an array of strings:

```python
claude -p "Extract the main function names from auth.py" \
  --output-format json \
  --json-schema '{"type":"object","properties":{"functions":{"type":"array","items":{"type":"string"}}},"required":["functions"]}'
```

If the value isn’t a valid JSON Schema, `claude` exits with `Error: --json-schema is not a valid JSON Schema` followed by the validator’s diagnostic. Claude Code accepts schemas that use the `format` keyword, such as `"format": "email"`, but treats `format` as an annotation and doesn’t enforce it. If a run ends without valid structured output, for example because Claude declined the request, the response has no `structured_output` field. Before your script uses `structured_output`, check that the field is present.

Use a tool like [jq](https://jqlang.org/) to parse the response and extract specific fields:

```python
# Extract the text result
claude -p "Summarize this project" --output-format json | jq -r '.result'

# Extract structured output
claude -p "Extract function names from auth.py" \
  --output-format json \
  --json-schema '{"type":"object","properties":{"functions":{"type":"array","items":{"type":"string"}}},"required":["functions"]}' \
  | jq '.structured_output'
```

### [](#stream-responses)Stream responses

Use `--output-format stream-json` with `--verbose` and `--include-partial-messages` to receive tokens as they’re generated. Each line is a JSON object representing an event:

```python
claude -p "Explain recursion" --output-format stream-json --verbose --include-partial-messages
```

Find each [`result` message](../05-Agent-SDK/agent-sdk-typescript.md#sdkresultmessage) by `type`, because a message such as a task notification can follow a result and start another turn. A successful `result` message holds any final response text, the running cost total, and session metadata. If your program reads the stream slowly, Claude Code waits up to 30 seconds for queued output to drain before exiting. The following example uses [jq](https://jqlang.org/) to filter for text deltas and display only the streaming text. The `-r` flag outputs raw strings (no quotes) and `-j` joins without newlines so tokens stream continuously:

```python
claude -p "Write a poem" --output-format stream-json --verbose --include-partial-messages | \
  jq -rj 'select(.type == "stream_event" and .event.delta.type? == "text_delta") | .event.delta.text'
```

For programmatic streaming with callbacks and message objects, see [Stream responses in real-time](../05-Agent-SDK/agent-sdk-streaming-output.md) in the Agent SDK documentation.

#### [](#follow-subagent-messages)Follow subagent messages

Messages from [subagents](../09-Agents-Patterns/sub-agents.md) and from skills that [run in a subagent](../08-Plugins-Skills/skills.md#run-skills-in-a-subagent) appear in the stream as `assistant` and `user` messages. Their `parent_tool_use_id` field says which run each one belongs to. Messages from the main conversation carry `null` in that field. The first message from a forked skill, or from a [foreground](../09-Agents-Patterns/sub-agents.md#run-subagents-in-foreground-or-background) subagent other than a [fork](../09-Agents-Patterns/sub-agents.md#fork-the-current-conversation), is a `user` message with the subagent’s prompt or the skill’s content. After that first message, Claude Code emits:

- **By default**: the run’s `tool_use` and `tool_result` blocks.
- **With [`--forward-subagent-text`](cli-reference.md#cli-flags) or [`CLAUDE_CODE_FORWARD_SUBAGENT_TEXT`](env-vars.md)**: the run’s text and thinking blocks too, so you can reconstruct each run’s transcript.

When you enable either option, Claude Code forwards messages from [subagents at every nesting depth](../09-Agents-Patterns/sub-agents.md#let-subagents-spawn-their-own-subagents), whether each one was spawned with the Agent tool or started as a forked skill. In `parent_tool_use_id`, the nested subagent’s messages carry the ID of the Agent or Skill tool call that started it, so you can rebuild the full nesting tree by following those IDs. A run that Claude starts with a tool call carries that tool call’s ID. A forked skill that you start by passing `/<skill-name>` as the prompt has no tool call, so its messages carry a `forked-command-` value instead and arrive after it finishes. The following table lists ways a run starts, with the `parent_tool_use_id` value and when messages arrive:

| How the run starts | `parent_tool_use_id` | When its messages arrive |
|:---|:---|:---|
| Claude calls the Agent tool from the main conversation | The ID of that Agent `tool_use` block | While the subagent works |
| Claude calls the Skill tool for a forked skill from the main conversation | The ID of that Skill `tool_use` block | While the forked skill works |
| You pass `/<skill-name>` as the prompt | A value that starts with `forked-command-` | Together and in order after the forked skill finishes |

For a forked skill started from the prompt, match `parent_tool_use_id` on the `forked-command-` prefix, because the name after it can differ from the one you typed. If some of these messages are missing from your stream, check your Claude Code version against these minimums:

- **A forked skill that Claude starts with the Skill tool from the main conversation**: v2.1.86 or later for its `tool_use` and `tool_result` blocks, and v2.1.265 or later for its first `user` message and its text and thinking blocks
- **Messages of subagents that a forked skill spawns, and of forked skills started inside a subagent or another forked skill**: v2.1.275 or later
- **Messages of a forked skill you start by passing `/<skill-name>` as the prompt**: v2.1.287 or later

#### [](#handle-api-retries)Handle API retries

When an API request fails with a retryable error, Claude Code emits a `system/api_retry` event before retrying. On v2.1.246 or later, when a `401` or `403` rejects an [`apiKeyHelper`](settings-reference.md#apikeyhelper) credential, Claude Code makes the first two retries quietly with no event, then emits the event as usual from the third consecutive retry onward. The quiet retries still count toward `attempt`. You can use the event to show retry progress in your own interface.

| Field | Type | Description |
|----|----|----|
| `type` | `"system"` | message type |
| `subtype` | `"api_retry"` | identifies this as a retry event |
| `attempt` | integer | current attempt number, starting at 1 |
| `max_retries` | integer | total retries permitted for this failure’s cause |
| `retry_delay_ms` | integer | milliseconds until the next attempt |
| `error_status` | integer or null | HTTP status code of the failed attempt, or `null` when the attempt got no HTTP response from the API |
| `no_response` | object, optional | present only when the failed attempt got [no response headers in time](errors.md#no-response-from-api). `waited_ms` is how long that attempt waited and `retry_wait_ms` is how long the retry will wait. Requires Claude Code v2.1.261 or later |
| `usage_limit` | object, optional | present only while the retry waits for a [usage limit](errors.md#youve-hit-your-session-limit) to reset, with [`CLAUDE_CODE_RETRY_WATCHDOG`](errors.md#tune-retry-behavior) set. `resets_at` is the reset time in Unix seconds. The optional `rate_limit_type` names the limit, such as `seven_day`. Requires Claude Code v2.1.348 or later |
| `error` | string | error category: `authentication_failed`, `oauth_org_not_allowed`, `account_on_hold`, `billing_error`, `rate_limit`, `overloaded`, `invalid_request`, `model_not_found`, `server_error`, `max_output_tokens`, `cloud_credential_error`, or `unknown` |
| `uuid` | string | unique event identifier |
| `session_id` | string | session the event belongs to |

#### [](#read-session-metadata)Read session metadata

The `system/init` event reports session metadata including the model, tools, MCP servers, and loaded plugins. It is the first event in the stream unless startup events precede it:

- `plugin_install` events, when [`CLAUDE_CODE_SYNC_PLUGIN_INSTALL`](env-vars.md) is set.
- [`hook_started`, `hook_progress`, and `hook_response` events](../05-Agent-SDK/agent-sdk-typescript.md#sdkhookstartedmessage), while a configured [`SessionStart`](../07-Hooks/hooks.md#sessionstart) or [`Setup`](../07-Hooks/hooks.md#setup) hook runs. These stream as the hook produces them.

The event also carries an optional `capabilities` array of strings naming the protocol behaviors this Claude Code version implements, such as `interrupt_receipt_v1` or `interrupt_cancel_queued_v1`. Check it to feature-detect instead of comparing version strings, and ignore values you don’t recognize. See [`SDKSystemMessage`](../05-Agent-SDK/agent-sdk-typescript.md#sdksystemmessage) for the capability list.

#### [](#fail-ci-when-a-plugin-or-mcp-server-doesn’t-load)Fail CI when a plugin or MCP server doesn’t load

Use the plugin fields in the `system/init` event to catch a plugin that didn’t load:

| Field | Type | Description |
|----|----|----|
| `plugins` | array | plugins that loaded successfully, each with `name` and `path` |
| `plugin_errors` | array | plugin load-time errors, each with `plugin`, `type`, and `message`. Includes unsatisfied dependency versions and `--plugin-dir` load failures such as a missing path or invalid archive. The key is omitted when there are no errors |

When a `--plugin-dir` directory or archive itself fails to load, its `plugin_errors` entry includes the resolved absolute path as `path`. Use it to tell which of several `--plugin-dir` values failed. The `path` field requires Claude Code v2.1.283 or later. Use the MCP server fields the same way. When you pass [`--mcp-config`](cli-reference.md#cli-flags) with `-p`, Claude Code waits for still-pending servers before running the first turn, up to the [`MCP_TIMEOUT`](env-vars.md) startup timeout, 30 seconds by default. A remote server with a [cached tool list](../05-Agent-SDK/agent-sdk-mcp.md#connection-timing) skips the wait and shows `pending` in `system/init`. In a [self-hosted environment](../13-Enterprise-Admin/self-hosted-environments-configuration.md#connection-timing), a shorter wait applies instead. The wait requires Claude Code v2.1.221 or later. Claude Code validates each `--mcp-config` entry at startup and skips entries that fail validation, for example a `url` entry with no `type`. The run continues and exits cleanly, so check these fields to catch a server that never loaded:

| Field | Type | Description |
|----|----|----|
| `mcp_servers` | array | MCP servers in the session, each with `name` and `status` |
| `mcp_server_errors` | array | `--mcp-config` entries skipped by config validation, each with `name`, `type`, and `message`. `type` is a skip category such as `unknown_type`, `url_missing_type`, `invalid_config`, or `reserved_name`; treat values you don’t recognize as a generic skip. Affected servers are absent from `mcp_servers`. The key is omitted when there are no errors, so a CI gate can fail on a non-empty array |

When you run the command yourself in a terminal, Claude Code also prints a startup warning to stderr, such as `Warning: 1 MCP server skipped due to invalid config:`, followed by the reason for each skipped entry. When you redirect stderr, or when a program such as a CI runner or an SDK host captures it, Claude Code prints no warning. It reports the skipped entries only in the `mcp_server_errors` field.

#### [](#track-plugin-installs)Track plugin installs

When [`CLAUDE_CODE_SYNC_PLUGIN_INSTALL`](env-vars.md) is set, Claude Code emits `system/plugin_install` events while marketplace plugins install before the first turn. Use these to surface install progress in your own UI.

| Field | Type | Description |
|----|----|----|
| `type` | `"system"` | message type |
| `subtype` | `"plugin_install"` | identifies this as a plugin install event |
| `status` | `"started"`, `"installed"`, `"failed"`, or `"completed"` | `started` and `completed` bracket the overall install; `installed` and `failed` report individual marketplaces |
| `name` | string, optional | marketplace name, present on `installed` and `failed` |
| `error` | string, optional | failure message, present on `failed` |
| `uuid` | string | unique event identifier |
| `session_id` | string | session the event belongs to |

### [](#auto-approve-tools)Auto-approve tools

Use `--allowedTools` to let Claude use certain tools without prompting. Listing `Read` and `Edit` lets Claude read and edit files without asking for permission, apart from reads from [network paths](permissions.md#network-paths). Listing `Bash` does the same for shell commands, except in a run that starts in [auto mode](permission-modes.md#how-auto-mode-evaluates-actions), where Claude Code drops a bare `Bash` entry as a broad allow rule and auto mode evaluates each command instead. This example runs a test suite and fixes failures with those three tools listed:

```python
claude -p "Run the test suite and fix any failures" \
  --allowedTools "Bash,Read,Edit"
```

Calls to tools you didn’t list run if they need no approval. In a [Manual mode](permission-modes.md#available-modes) `claude -p` run, a call that needs approval is denied unless something approves it, such as a [`PermissionRequest` hook](../07-Hooks/hooks.md#permissionrequest) or a [`--permission-prompt-tool`](cli-reference.md#cli-flags). With Claude Code v2.1.302 or later, `claude -p` runs start in Manual mode when [nothing sets a permission mode](permission-modes.md#which-mode-a-non-interactive-run-starts-in). To set a baseline for the whole session instead of listing individual tools, pass a [permission mode](permission-modes.md) with `--permission-mode`, such as `auto`, `dontAsk`, or `acceptEdits`:

- **`auto`**: pass `--permission-mode auto` to have a classifier review most actions instead of you
- **`dontAsk`**: Claude Code denies every call that would otherwise prompt, which is useful for locked-down CI runs, though a [mod](../08-Plugins-Skills/plugins-mods-overview.md) you installed can still approve some of those calls. To check which calls a mod can approve, see [Extend permissions with hooks](permissions.md#precedence-among-rules-hooks-and-mods). Actions that need no approval in Manual mode still run, such as file reads in your working directories and the [read-only command set](permissions.md#read-only-commands). Actions covered by your `--allowedTools` entries or `permissions.allow` rules also run. `AskUserQuestion`, connector tools [your organization set to `ask`](../06-MCP-Tools/General/mcp.md#organization-controls-on-connector-tools), MCP tools marked [`requiresUserInteraction`](../06-MCP-Tools/General/mcp.md#require-approval-for-a-specific-tool), and [reads from network paths](permissions.md#network-paths) are denied even when an allow rule matches
- **`acceptEdits`**: Claude writes files without prompting, and Claude Code auto-approves common filesystem commands such as `mkdir`, `touch`, `mv`, and `cp`. The [actions no mode auto-approves](permission-modes.md#actions-no-mode-auto-approves) still apply. Apart from the read-only command set, other shell commands and network requests still need an `--allowedTools` entry or a `permissions.allow` rule. See [what `acceptEdits` auto-approves](permission-modes.md#auto-approve-file-edits-with-acceptedits-mode) for the full list

This example applies lint fixes with `acceptEdits` as the baseline:

```python
claude -p "Apply the lint fixes" --permission-mode acceptEdits
```

### [](#turn-off-permission-prompts-in-unattended-runs)Turn off permission prompts in unattended runs

Pass `--permission-prompts none` when nobody is available to answer permission prompts, for example in a scheduled job. The flag matters most when your run has a permission host: an Agent SDK app with a [`canUseTool` callback](../05-Agent-SDK/agent-sdk-user-input.md), or an MCP tool you pass with [`--permission-prompt-tool`](cli-reference.md#cli-flags). Without the flag or the [`permissions.denyInsteadOfPrompting`](settings-reference.md#permissions-denyinsteadofprompting) setting, your run waits for that host to answer each permission request. With the flag, your run doesn’t consult the host or wait on it. Anything that would prompt is denied unless a `PermissionRequest` hook allows it, Claude is told that nobody can approve the request and not to retry it, and the run continues. Permission rules, [`PermissionRequest` hooks](../07-Hooks/hooks.md#permissionrequest), and the permission mode you set still decide every call first; Claude Code denies only the requests that nothing else resolves.

The `--permission-prompts none` flag lasts for one run. To deny calls that would wait on a permission prompt in later runs too, set [`permissions.denyInsteadOfPrompting`](settings-reference.md#permissions-denyinsteadofprompting) to `true` in your user or managed settings.

This example runs an unattended task in [auto mode](permission-modes.md#eliminate-prompts-with-auto-mode). The classifier reviews each action as usual, and Claude Code denies anything that would have fallen back to a prompt:

```python
claude -p "Update the dependency pins and run the tests" --permission-mode auto --permission-prompts none
```

With `--permission-prompts none`, Claude Code removes the tools that need an answer from a person, such as [`AskUserQuestion`](tools-reference.md#askuserquestion-tool-behavior), so Claude can’t call them. Any [MCP elicitation request](../06-MCP-Tools/General/mcp.md#respond-to-mcp-elicitation-requests) that no [`Elicitation` hook](../07-Hooks/hooks.md#elicitation) answers is cancelled. With `--output-format stream-json`, denials appear as `permission_denied` system messages, and the final result message lists them in `permission_denials`.

The `--permission-prompts` flag requires Claude Code v2.1.259 or later. Earlier versions reject it with an unknown-option error.

### [](#create-a-commit)Create a commit

This example commits your staged changes with only a `git commit` rule in the `--allowedTools` flag, because Claude can run the [read-only command](permissions.md#read-only-commands) `git diff --staged` without one:

```python
claude -p "Look at my staged changes and create an appropriate commit" \
  --allowedTools "Bash(git commit *)"
```

The `--allowedTools` flag uses [permission rule syntax](settings-reference.md#permission-rule-syntax). With the trailing ` *`, `Bash(git commit *)` matches `git commit` with or without arguments. The space before `*` is important: without it, `Bash(git commit*)` would also match `git commit-tree`.

Command support differs in `-p` mode:

- User-invoked [skills](../08-Plugins-Skills/skills.md) and custom commands work. To run one, start the prompt with `/skill-name`.
- [Skills from MCP servers](../06-MCP-Tools/General/mcp.md#requirements-for-skills-from-mcp-servers) aren’t supported.
- Built-in commands that only run in the terminal interface, such as `/login`, aren’t available.
- `/model`, `/effort`, `/fast`, `/color`, and `/rename` accept the value as an argument, for example `/model sonnet`, and `/mcp` with no argument prints a text summary of server status. These forms follow each command’s [availability notes](commands.md#all-commands).
- To change a setting, pass `key=value` to `/config`, for example `/config verbose=true`.
- `/output-style <style>` switches [output styles](output-styles.md) and `/output-style` alone lists them. Requires Claude Code v2.1.269 or later.

### [](#customize-the-system-prompt)Customize the system prompt

Use `--append-system-prompt` to add instructions while keeping Claude Code’s default behavior. This example pipes a PR diff to Claude and instructs it to review for security vulnerabilities. Save it as a shell script, for example `review.sh`:

```python
gh pr diff "$1" | claude -p \
  --append-system-prompt "You are a security engineer. Review for vulnerabilities." \
  --output-format json
```

In the script, `"$1"` stands for the first argument you pass on the command line. Run `bash review.sh 123` and the shell replaces `"$1"` with `123`, so the script fetches the diff for PR 123. Claude Code prints the review as JSON, with the text in the `result` field. See [system prompt flags](cli-reference.md#system-prompt-flags) for more options including `--system-prompt` to fully replace the default prompt. If you replace it, the run also starts without the [git status snapshot](settings-reference.md#includegitinstructions).

### [](#continue-conversations)Continue conversations

Use `--continue` to continue the most recent conversation, or `--resume` with a session ID to continue a specific conversation. On Claude Code v2.1.257 or later, when you pass `--continue`, Claude Code opens a [background session](sessions.md#where-the-session-picker-looks) that has finished, but not one that is still running. This example runs a review, then sends follow-up prompts:

```python
# First request
claude -p "Review this codebase for performance issues"

# Continue the most recent conversation
claude -p "Now focus on the database queries" --continue
claude -p "Generate a summary of all issues found" --continue
```

If you’re running multiple conversations, capture the session ID to resume a specific one:

```python
session_id=$(claude -p "Start a review" --output-format json | jq -r '.session_id')
claude -p "Continue that review" --resume "$session_id"
```

You can run the two commands from different directories: Claude Code [finds the session by its ID](sessions.md#where-the-session-picker-looks) in any project on this machine. In place of the session ID, you can pass `--resume` the absolute path to a session’s `.jsonl` [transcript file](sessions.md#where-transcripts-are-stored), and Claude Code continues the conversation stored in that file.

### [](#change-when-a-session-compacts)Change when a session compacts

If you haven’t set an auto-compact window, `claude -p` and Agent SDK sessions use `auto`, a size that Anthropic tunes per model. For the size on current models, see [Compaction near 400K on a 1M model](model-config.md#compaction-near-400k-on-a-1m-model). To opt out of `auto`, [set the auto-compact window](model-config.md#set-the-auto-compact-window) in your settings.

## [](#next-steps)Next steps

- [Agent SDK quickstart](../05-Agent-SDK/agent-sdk-quickstart.md): build your first agent with Python or TypeScript
- [CLI reference](cli-reference.md): all CLI flags and options
- [GitHub Actions](github-actions.md): use the Agent SDK in GitHub workflows
- [GitLab CI/CD](gitlab-ci-cd.md): use the Agent SDK in GitLab pipelines


Goals


Launch sessions from links
