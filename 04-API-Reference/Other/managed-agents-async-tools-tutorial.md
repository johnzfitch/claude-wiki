---
title: "Build a client for async tools - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/async-tools-tutorial"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:03Z"
tags: ["agents", "api", "cli"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Async tools](managed-agents-async-tools.md)

# Build a client for async tools

Write a complete program that runs a slow custom tool in the background and messages the agent while the tool runs.

Suppose you ask your release agent to deploy, and then remember that the release note is due. You want the draft now, not after the deploy ends.

In this tutorial, you’ll build a client that gets both from one session with [async tools](managed-agents-async-tools.md). You’ll learn how to run a custom tool in the background, send a message while it runs, and tell when the turn is over. It takes about 10 minutes.

## Before you begin

You need the following:

- The [latest version of the SDK](cli-sdks-libraries-overview.md#latest-versions)
- A credential that the SDK can find, such as your [CLI sign-in](manage-claude-authentication.md#sign-in-with-the-cli)
- An [agent environment](managed-agents-environments.md)

## Create the agent

Create an agent with one [custom tool](managed-agents-tools.md#custom-tools), `deploy`. Async tools need no change to a tool’s definition:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguageCLI

CLI



```python
ant apply agent.md
```

agent.md





```python
---
name: Release Agent
model: claude-opus-5-5
tools:
  - type: custom
    name: deploy
    description: Deploy a Git branch to staging
    input_schema:
      type: object
      properties:
        branch:
          type: string
          description: Branch name
      required:
        - branch
---
```

The agent’s ID is in `claude-lock.json`.

Keep the agent’s ID, which starts with `agent_`.

## Create the session

Create a session for that agent, as [Turn on async tools](managed-agents-async-tools-run.md#turn-on-async-tools) shows. Keep the session’s ID, which starts with `sesn_`. If the request returns a 400 error, see the [errors for creating a session](managed-agents-async-tools-errors.md#while-you-create-a-session).

## Set up the program

This section and the next two each add one part of a single program. Put the parts for your language in order in one new file. The program prints nothing until you add the last part.

The first part creates the client and defines a stand-in for your deployment code, which sleeps for 2 seconds. Replace `sesn_...` with your session’s ID:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
import threading
import time

from anthropic import Anthropic

client = Anthropic()

session_id = "sesn_..."


def run_deploy(tool_input: dict[str, object]) -> str:
    time.sleep(2)
    if "branch" not in tool_input:
        raise ValueError("branch is required")
    return "Deployed to staging."
```

## Run the tool and send its result

Next, add the code that sends a message and the code that runs the tool. If the deploy fails, the program sends an error result, because a call stays open until it has a result:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
def send_message(text: str) -> None:
    client.beta.sessions.events.send(
        session_id,
        events=[{"type": "user.message", "content": [{"type": "text", "text": text}]}],
    )


def deploy(call_id: str, tool_input: dict[str, object]) -> None:
    try:
        text, is_error = run_deploy(tool_input), False  # Your own code
    except Exception as error:
        text, is_error = f"Deploy failed: {error}", True
    client.beta.sessions.events.send(
        session_id,
        events=[
            {
                "type": "user.custom_tool_result",
                "custom_tool_use_id": call_id,
                "content": [{"type": "text", "text": text}],
                "is_error": is_error,
            },
        ],
    )
```

## Read the event stream

The last part opens the event stream and asks for a deploy. When the call’s event arrives, the program starts `deploy` in the background and asks for the release note. It keeps reading at `requires_action`, because the turn isn’t over while a call [waits on you](managed-agents-async-tools.md#terms).

The program doesn’t check each call’s [permission outcome](managed-agents-permission-policies.md#act-on-the-outcome-of-each-call), so use it only with tools on `always_allow`. That’s the default for a custom tool that you create through the API.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
# Open the stream first, then send the user message
with client.beta.sessions.events.stream(session_id) as stream:
    send_message("Deploy main to staging.")
    for event in stream:
        match event.type:
            case "agent.custom_tool_use" if event.name == "deploy":
                # Run the tool in the background
                threading.Thread(target=deploy, args=(event.id, event.input)).start()
                send_message("While that runs, draft the release note.")
            case "agent.message":
                for block in event.content:
                    if block.type == "text":
                        print(block.text)
            case "session.status_idle":
                # At requires_action, a call waits on you, so keep reading
                if event.stop_reason.type != "requires_action":
                    print(f"Session idle: {event.stop_reason.type}")
                    break
            case "session.status_terminated":
                break
```

## Run the program

Run the program. It prints the agent’s messages, which usually hold the draft and the outcome of the deploy. Their wording and order differ from run to run. The last line shows that the turn is over:

Output



```
Session idle: end_turn
```

The stand-in can finish before the agent writes the draft. To give the draft time to arrive first, make the stand-in sleep for 60 seconds, and run the program again with a new session.

If the last line names another stop reason, see [how a thread goes idle after a stop](managed-agents-async-tools-rules.md#how-a-thread-goes-idle-after-a-stop).

## What you built

You built a client that starts a tool when its call’s event arrives, messages the agent in the meantime, and sends the result when it’s ready.

The program assumes one `deploy` call, no budget, and no other call that waits on you. To use it in your own application, replace the stand-in with your own code and [handle failures](managed-agents-async-tools-run.md#handle-failures), such as a stream that ends early.

## Next steps



[Use async tools safely](managed-agents-async-tools-safety.md)

Keep a risky step from running before its approval.



[Manage a session with async tools](managed-agents-async-tools-manage.md)

Send a message, end work early, or reconnect.

[PreviousRun a session](managed-agents-async-tools-run.md)[NextUse async tools safely](managed-agents-async-tools-safety.md)
