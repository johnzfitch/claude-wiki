---
title: "Migration - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/migration"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:28:52Z"
tags: ["agents", "api", "sdk"]
---

2.  [Managed Agents](managed-agents-overview.md)

# Migration

Move an existing agent built on the Messages API or the Claude Agent SDK to Claude Managed Agents.

Feature  
- [Managed Agents](managed-agents-overview.md)

Status  
Beta

Models  
- All models

Platforms  
- Claude API
- Amazon Bedrock
- Claude Platform on AWS
- Google CloudAnthropic managed

Header  
- 
  Copy`managed-agents-2026-04-01`

ZDR  
- Not eligible

HIPAA  
- Not eligible

[Availability details](managed-agents-overview.md#feature-availability)[Details](managed-agents-overview.md#feature-availability)

Claude Managed Agents replaces your hand-written agent loop with managed infrastructure. This page covers what changes when you migrate from a custom loop built on the [Messages API](../Guides/build-with-claude-working-with-messages.md) or from the [Claude Agent SDK](../../05-Agent-SDK/agent-sdk-overview.md). It also covers [moving an agent to a new model](#migrating-between-model-versions).

On Amazon Bedrock, parts of this page don’t apply as written, so read [Claude Managed Agents for Amazon Bedrock](managed-agents-amazon-bedrock.md#what-differs-from-the-other-guides) first.

## From a Messages API agent loop

If you built an agent by calling `client.messages.create()` in a loop, running tool calls yourself, and appending results to the conversation history, Claude Managed Agents replaces most of that loop code.

### What you stop managing

| Before | After |
|----|----|
| You maintain the conversation history array and pass it back on every turn. | The session stores history server-side. You send events and receive events. |
| You iterate `tool_use` content blocks, run each tool, and loop back with `tool_result` messages. | Built-in tools run inside the sandbox automatically. You only handle custom tools through `agent.custom_tool_use` events. |
| You provision your own sandbox for running agent-generated code. | The session sandbox handles code execution, file operations, and bash. |
| You decide when the loop is done. | The session emits `session.status_idle` when the agent has nothing more to do. |

### Code comparison

**Before** (Messages API loop, simplified):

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
messages = [{"role": "user", "content": task}]
while True:
    response = client.messages.create(
        model="claude-opus-5-6",
        max_tokens=1024,
        messages=messages,
        tools=tools,
    )
    messages.append({"role": "assistant", "content": response.content})
    if response.stop_reason == "end_turn":
        break
    for block in response.content:
        if block.type == "tool_use":
            result = execute_tool(block.name, block.input)
            messages.append(
                {
                    "role": "user",
                    "content": [
                        {
                            "type": "tool_result",
                            "tool_use_id": block.id,
                            "content": result,
                        }
                    ],
                }
            )
```

**After** (Claude Managed Agents):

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
agent = client.beta.agents.create(
    name="Task Runner",
    model="claude-opus-5-6",
    tools=[{"type": "agent_toolset_20260401"}],
)

session = client.beta.sessions.create(
    agent={"type": "agent", "id": agent.id, "version": agent.version},
    environment_id=environment.id,
)

with client.beta.sessions.events.stream(session.id) as stream:
    client.beta.sessions.events.send(
        session.id,
        events=[{"type": "user.message", "content": [{"type": "text", "text": task}]}],
    )
    for event in stream:
        if event.type == "session.status_idle":
            break
```

### What you control

- **System prompt and model:** Same fields, on the agent definition.
- **Custom tools:** Declared with JSON Schema. Your client runs them when `agent.custom_tool_use` events arrive, not inside a request loop. See [Session event stream](managed-agents-events-and-streaming.md).
- **Web search and web fetch settings:** Same `allowed_domains`, `blocked_domains`, `max_content_tokens`, and `user_location` fields, set once on the `web_search` and `web_fetch` entries of the agent toolset’s `configs` array instead of on every request. The `max_uses`, `citations`, and `cache_control` fields are not available. See [Differences from the Messages API tools](managed-agents-tools-web-restrictions.md#differences-from-the-messages-api-tools).
- **Context:** You can inject context through the system prompt, [file resources](managed-agents-files.md), or [skills](managed-agents-skills.md).

## From the Claude Agent SDK

If you built with the [Claude Agent SDK](../../05-Agent-SDK/agent-sdk-overview.md), you’re already working with agents, tools, and sessions as concepts. The difference is where they run: the SDK runs in a process you operate, whereas Managed Agents runs in Anthropic’s infrastructure. Most of the migration is mapping SDK configuration objects to their API-side equivalents.

### What changes

| Agent SDK | Managed Agents |
|----|----|
| `ClaudeAgentOptions(...)` constructed for each run | `client.beta.agents.create(...)` once. The server persists and versions the agent. See [Define your agent](managed-agents-agent-setup.md). |
| `async with ClaudeSDKClient(...)` or `query(...)` | `client.beta.sessions.create(...)` then send and receive [events](managed-agents-events-and-streaming.md). |
| Functions defined with `@tool`, dispatched automatically by the SDK | Declare as `{"type": "custom", ...}` on the agent; your client handles `agent.custom_tool_use` events and replies with `user.custom_tool_result`. See [Tools](managed-agents-tools.md). |
| Built-in tools run in your process against your filesystem | `{"type": "agent_toolset_20260401"}` runs the same tools inside the session sandbox against `/workspace`. |
| `cwd`, `add_dirs` point at local paths | Upload or mount [files](managed-agents-files.md) as session resources. |
| `system_prompt` and the `CLAUDE.md` hierarchy | A single `system` string on the agent. Each update that changes the agent produces a new server-side version; pin sessions to a specific version to promote or roll back without a deploy. See [Define your agent](managed-agents-agent-setup.md). |
| `mcp_servers` configured and authenticated in one place | Declare servers on the agent; provide credentials through a [vault](managed-agents-vaults.md) on the session. |
| `permission_mode`, `can_use_tool` | Per-tool [`permission_policy`](managed-agents-permission-policies.md) (`always_allow`, `always_ask`, or `auto`). Send `user.tool_confirmation` events for calls that pause for your approval. |

### Code comparison

**Before** (Agent SDK):

Python

TypeScript

Python



```python
from claude_agent_sdk import (
    ClaudeAgentOptions,
    ClaudeSDKClient,
    create_sdk_mcp_server,
    tool,
)


@tool("get_weather", "Get the current weather for a city.", {"city": str})
async def get_weather(args: dict) -> dict:
    return {"content": [{"type": "text", "text": f"{args['city']}: 18°C, clear"}]}


options = ClaudeAgentOptions(
    model="claude-opus-5-6",
    system_prompt="You are a concise weather assistant.",
    mcp_servers={
        "weather": create_sdk_mcp_server("weather", "1.0", tools=[get_weather])
    },
)

async with ClaudeSDKClient(options=options) as agent:
    await agent.query("What's the weather in Tokyo?")
    async for msg in agent.receive_response():
        print(msg)
```

**After** (Managed Agents):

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
from anthropic import Anthropic

client = Anthropic()

agent = client.beta.agents.create(
    name="weather-agent",
    model="claude-opus-5-6",
    system="You are a concise weather assistant.",
    tools=[
        {
            "type": "custom",
            "name": "get_weather",
            "description": "Get the current weather for a city.",
            "input_schema": {
                "type": "object",
                "properties": {"city": {"type": "string"}},
                "required": ["city"],
            },
        }
    ],
)
environment = client.beta.environments.create(
    name="weather-env",
    config={
        "type": "cloud",
        "networking": {"type": "limited", "allow_package_managers": True},
    },
)

session = client.beta.sessions.create(
    agent={"type": "agent", "id": agent.id, "version": agent.version},
    environment_id=environment.id,
)


def get_weather(city: str) -> str:
    return f"{city}: 18°C, clear"


with client.beta.sessions.events.stream(session.id) as stream:
    client.beta.sessions.events.send(
        session.id,
        events=[
            {
                "type": "user.message",
                "content": [{"type": "text", "text": "What's the weather in Tokyo?"}],
            }
        ],
    )
    for event in stream:
        match event.type:
            case "agent.message":
                print(
                    "".join(
                        block.text for block in event.content if block.type == "text"
                    )
                )
            case "agent.custom_tool_use":
                result = get_weather(**event.input)
                client.beta.sessions.events.send(
                    session.id,
                    events=[
                        {
                            "type": "user.custom_tool_result",
                            "custom_tool_use_id": event.id,
                            "content": [{"type": "text", "text": result}],
                        }
                    ],
                )
            case "session.status_idle":
                if event.stop_reason and event.stop_reason.type == "end_turn":
                    break
```

You create the agent and environment once and reuse them across sessions. The tool function still runs in your process. The difference is that you read the `agent.custom_tool_use` event and send the result explicitly instead of the Agent SDK dispatching it for you.

### Features that move to your client

The tradeoff for Anthropic running the agent loop is that a few things the SDK handled automatically become your client’s responsibility.

| SDK feature | Managed Agents approach |
|----|----|
| Plan mode | Run a planning-only session first, then a second session to run the plan. |
| Output styles, slash commands | Apply in your client before sending `user.message` or after receiving `agent.message`. |
| `PreToolUse` / `PostToolUse` hooks | Your client already sees every `agent.custom_tool_use` event before responding; put the logic there. For built-in tools, use `permission_policy: always_ask` to review every call. [`auto`](managed-agents-permission-policies.md#let-the-server-evaluate-each-call-with-auto) lets the server evaluate each call instead, but if the server evaluates a call as safe, it runs without reaching your client. |
| `max_turns` | Count turns client-side. |

## Migration checklist

1.  [Create an environment](managed-agents-environments.md) with the networking and runtimes your agent needs.
2.  Port your system prompt and tool selection to an [agent definition](managed-agents-agent-setup.md).
3.  Replace your loop: [create a session](managed-agents-sessions.md) with `client.beta.sessions.create()` and [stream its events](managed-agents-events-and-streaming.md) with `client.beta.sessions.events.stream()`.
4.  For any local files the agent reads, upload them through the [Files API](managed-agents-files.md) and mount them as `resources`.
5.  For any custom tool handlers, run them in your event loop as responses to `agent.custom_tool_use` events.
6.  Run a test session before you point production traffic at the migrated flow.

## Migrating between model versions

When a new Claude model is released, update `model` on your [agent definition](managed-agents-agent-setup.md). The change takes effect on the next session you create, except in the [cases that keep the old model](#what-keeps-the-old-model).

### Prepare for the new model

Complete these steps before you update the agent:

1.  **Check your access.** Make sure that your workspace can use the new model, has high enough rate limits for it, and meets any [data retention requirement](manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements). Without the required retention, the update can succeed, but sessions report a `session.error` event when they call the model.
2.  **Review your prompts.** Use the [new model’s prompting guide](../../10-Prompting-Guides/build-with-claude-prompt-engineering-claude-prompting-best-practices.md#model-specific-guidance) to draft changes to your agent’s system prompt, its skills, and the messages that you send.
3.  **Handle refusals.** On a `session.status_idle` event, treat the turn as refused if `stop_details` or `stop_reason` has the type `refusal`. A refusal that gives no details can look like an ordinary end of turn.
4.  **Check your progress updates.** On [some models](../Guides/build-with-claude-thinking-progress-updates.md), such as Claude Opus 5.5, longer text that the agent writes between tool calls might not reach your client. You get an `agent.thinking` event, which has no text, instead of an `agent.message` event. If you show these updates to users, prompt the agent to keep each one to a short sentence.
5.  **Test on a copy of the agent.** Give the copy the new model, your draft prompts, and the settings and advisor that you choose in the next two sections. Run your typical tasks on both agents, and compare the results, cost, and latency.

Claude Managed Agents manages `max_tokens`, `thinking`, and the conversation history, so you don’t change those for a new model. For background on how the new model behaves differently, see its [migration guide](../../20-Models/about-claude-models-migration-guide.md).

### Keep the model’s other settings

Besides the model’s ID, the `model` field can hold settings, such as an inference geo pin. An update to a new model replaces the whole `model` value, so it resets each setting that it leaves out:

| Setting | What it does | If you leave it out |
|----|----|----|
| `effort` | Sets the model’s effort level. | A default level for the new model applies if that model takes an effort level. That level might differ from the model’s Messages API default. |
| `speed` | `"fast"` runs the model in [fast mode](../Guides/build-with-claude-fast-mode.md), at premium prices. | It’s `"standard"`. |
| `inference_geo` | Pins [where inference runs](managed-agents-agent-setup.md#pin-the-inference-geo). | The agent loses its pin. If it [lists other agents](managed-agents-multiagent-orchestration.md#list-the-subagents) that have the same pin, the API returns a 400 error instead, so send the pin in the update. |

[Retrieve the agent](../Endpoints/beta-agents-retrieve.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. to see its current settings, and send the ones that you want to keep. Choose the effort level again, starting from the [new model’s recommended level](../Guides/build-with-claude-effort.md#recommended-effort-levels). If the new model doesn’t support a setting, the API returns a 400 error and leaves the agent as it is.

### If your agent has an advisor

An [agent’s advisor](managed-agents-multiagent-orchestration.md#give-the-session-an-advisor) is a second model that the agent consults. The two models must form a [valid pair](../Agents-Tools/agents-and-tools-tool-use-advisor-tool.md#model-compatibility) after the update, or the API returns a 400 error.

If the current advisor doesn’t pair with the new model, change the advisor’s model in the same update. What you send depends on the type of the retrieved agent’s `multiagent` block:

- **`multiagent_20261001` type:** Send only the block’s `type` and its `advisor` setting. The agent keeps the block’s other settings.
- **[`coordinator` type](managed-agents-multiagent-orchestration.md#move-from-the-coordinator-type):** Send the whole block as retrieved, with the advisor’s new model. Each setting that you leave out takes its default.

With some advisor models, the agent reads the full advice but your client sees only a placeholder (see [Result variants](../Agents-Tools/agents-and-tools-tool-use-advisor-tool.md#result-variants)). The new model might pair only with such an advisor. If your code reads the advice, check [how consultations work](managed-agents-multiagent-orchestration.md#how-consultations-work) before you change either model.

### Send the update

Send `model` as an object that holds the new model’s ID and each setting that you chose. Include any prompt or advisor changes in the same update.

If you manage the agent with [`ant apply`](cli-sdks-libraries-cli-apply.md#edit-and-reapply), put the object in the agent’s file. If you update the agent any other way, your next `ant apply` refuses to run. With the [Terraform provider](cli-sdks-libraries-sdks-terraform.md), put the object in the agent’s resource, or your next `terraform apply` changes the model back.

The following samples update the agent that you retrieved, with an effort level and an inference geo pin. Change or remove those settings to match your choices. To keep fast mode on a model that supports it, also set `speed` to `"fast"`.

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

Terraform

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
name: Task Runner
model:
  id: claude-opus-5-6
  effort: medium
  inference_geo: us
tools:
  - type: agent_toolset_20260401
---

You are a task automation agent. Complete the task you are given end to end.
```

Make this change in the file that you created the agent from. Applying a new file creates a second agent.

### What keeps the old model

Version pins, scheduled deployments, and agents that list this agent keep the old agent version. Move each one to the new version, as [When a model is retired](#when-a-model-is-retired) describes. Repeat this for each agent that you update along the way, because it gets a new version too.

If your code [overrides the model](managed-agents-sessions.md#override-agent-configuration-for-a-session) when it creates a session, set the new model and its settings there too.

### When a model is retired

Claude Managed Agents doesn’t move your agents to a newer model. Make the following changes before the retirement date on [Model deprecations](../../20-Models/about-claude-model-deprecations.md).

| What uses the model | After the model is retired | What to do |
|----|----|----|
| An agent, as its model or its [advisor model](managed-agents-multiagent-orchestration.md#give-the-session-an-advisor) | Creating a session with that agent version returns a 400 error. | Update the agent, and [resend the model settings](managed-agents-agent-setup.md#update-semantics) that you want to keep. If you pin a version when you create sessions, pin the new one. |
| An agent that another agent lists | Creating a session with the agent that lists it returns a 400 error. | Update the listed agent. Then, update the agent that lists it so that [its list references the new version](managed-agents-multiagent-orchestration.md#list-the-subagents). |
| An existing session, as its agent’s model | Each new turn fails with a `session.error` event of type `model_request_failed_error`. | Create a new session with the updated agent. An existing session [can’t change its model](managed-agents-session-operations.md#updating-the-agent-configuration). |
| A scheduled deployment | The next scheduled run fails, and the deployment stops starting sessions. | [Move the deployment](managed-agents-scheduled-deployments.md#failure-behavior) to the new agent version. |

A request that sets a retired model on an agent or in a [session override](managed-agents-sessions.md#override-agent-configuration-for-a-session) also returns a 400 error. An override with a supported model replaces the agent’s retired model for that session.

[PreviousBuild in Console](managed-agents-onboarding.md)[NextReference](managed-agents-reference.md)
