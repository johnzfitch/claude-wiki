---
title: "CLI scripting and automation - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/cli-sdks-libraries/cli/scripting"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:28:34Z"
tags: ["api", "claude-code", "cli"]
---

2.  [CLI](cli-sdks-libraries-cli-quickstart.md)

# CLI scripting and automation

Version-control API resources as files with ant apply, chain ant CLI commands in scripts, operate on resources from Claude Code, and authenticate curl calls with CLI credentials.

This page covers task-oriented workflows built on the `ant` CLI. For the underlying flags and output options, see [Using the CLI](cli-sdks-libraries-cli-using.md).

## Version-controlling API resources

To keep agents, environments, and other Claude Managed Agents resources as files in your repository, see [Manage resources as code with ant apply](cli-sdks-libraries-cli-apply.md).

### Run the applied agent from the shell

Once an agent and environment exist, you can drive a session from the shell:

1.  1

    ### Start a session

    Pass the agent and environment IDs to the session create command. After `ant apply`, read them from `claude-lock.json`. Each entry under `resources` takes its name from its file, such as `./agents/summarizer.md`, and has an `id`.

    ``` shiki
    ant beta:sessions create \
      --agent agent_011CYm1BLqPXpQRk5khsSXrs \
      --environment-id env_01595EKxaaTTGwwY3kyXdtbs \
      --title "Summarization task"
    ```

    

    Output

    

    ``` shiki
    {
      "id": "session_01JZCh78XvmxJjiXVy3oSi7K",
      "status": "running"
      /* ... */
    }
    ```

2.  2

    ### Send a user message

    Copy the session `id` from the previous output into `--session-id`:

    ``` shiki
    ant beta:sessions:events send \
      --session-id session_01JZCh78XvmxJjiXVy3oSi7K \
      --event '{type: user.message, content: [{type: text, text: "Summarize the benefits of type safety in one sentence."}]}'
    ```

    

3.  3

    ### Read the conversation

    Once the agent has replied, list the session’s messages. Each `--type` names an event type to list. `--transform` picks the text of each message’s first block, and `--raw-output` prints it without quotes. `--format auto` overrides the interactive explorer that list commands open by default in a terminal:

    ``` shiki
    ant beta:sessions:events list \
      --session-id session_01JZCh78XvmxJjiXVy3oSi7K \
      --type user.message \
      --type agent.message \
      --transform 'content.0.text' \
      --raw-output \
      --format auto
    ```

    

    Output

    

    ```
    Summarize the benefits of type safety in one sentence.
    Type safety catches errors at compile time rather than runtime, reducing bugs, improving code clarity, enabling better tooling support, and making codebases easier to maintain and refactor with confidence.
    ```

    
    To watch a session as it runs, use `ant beta:sessions:events stream --session-id session_01JZCh78XvmxJjiXVy3oSi7K --format jsonl`, which writes each event to stdout as it arrives.

## Scripting patterns

The CLI is designed to compose with standard shell tooling.

### Chain list output into a second command

`--transform id --raw-output` on a list endpoint emits one bare ID on each line, so standard tools such as `head` and `xargs` apply directly. Capture the first result, then pass it to a follow-up command:

```python
FIRST_AGENT=$(ant beta:agents list --transform id --raw-output | head -1)

ant beta:agents:versions list --agent-id "$FIRST_AGENT" --format jsonl
```



### Inspect errors

When the API returns an error, the CLI prints the method, URL, and response status, then the response body. All of it goes to stderr, and the command exits with code 1.

The `--transform-error` and `--format-error` flags work like `--transform` and `--format`, but on error responses. In this example, `--transform-error` cuts the response down to its `error.message` field, and `--raw-output` prints that field without quotes:

```python
# No agent has this ID, so the API returns an error
ant beta:agents retrieve --agent-id agent_011CZZVDfwpymJkThABEftc3 \
  --transform-error error.message --raw-output
```



Output



```
GET "https://api.anthropic.com/v1/agents/agent_011CZZVDfwpymJkThABEftc3": 404 Not Found
Agent not found.
```

If `--transform-error` matches nothing, the CLI prints the whole response body.

## Use the CLI from Claude Code

[Claude Code](../../02-Claude-Code-CLI/code-home.md) can run the `ant` CLI for you. With the CLI [installed and authenticated](cli-sdks-libraries-cli-quickstart.md), you can ask Claude Code to operate on your API resources directly. For example:

- “List my recent agent sessions and summarize which ones errored.”
- “Upload every PDF in `./reports` to the Files API and print the resulting IDs.”
- “Pull the events for session `session_01...` and tell me where the agent got stuck.”

Claude Code runs `ant` commands, parses the structured output, and uses the results to complete your request (no custom integration code required).

## Authenticate curl requests with CLI credentials

To call the API with `curl` or another HTTP client, use your [`ant auth login`](cli-sdks-libraries-cli-quickstart.md#authentication) credentials instead of a [Developer API key](manage-claude-api-keys.md). The OAuth access token goes in the `Authorization` header as a bearer token, and `x-api-key` is only for API keys. In CI, use [Workload Identity Federation](manage-claude-workload-identity-federation.md).

`ant auth print-credentials --access-token` prints the active profile’s access token, refreshing it first if it is expired or near expiry:

cURL



```python
curl https://api.anthropic.com/v1/messages \
  -H "Authorization: Bearer $(ant auth print-credentials --access-token)" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-opus-5-6",
    "max_tokens": 256,
    "messages": [{"role": "user", "content": "hi"}]
  }'
```

Run [`ant auth status`](cli-sdks-libraries-cli-authentication.md#check-authentication-status) to confirm which organization and workspace you are logged in to; it warns when an environment variable is overriding your login. For the full ordering of credential sources, see [Credential precedence](manage-claude-wif-reference.md#credential-precedence).

[PreviousUsing the CLI](cli-sdks-libraries-cli-using.md)[NextManage resources as code](cli-sdks-libraries-cli-apply.md)
