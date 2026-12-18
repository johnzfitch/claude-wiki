---
title: "Custom tools in self-hosted sandboxes - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/self-hosted-sandboxes-custom-tools"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:52Z"
tags: ["api", "mcp"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Environments](managed-agents-environments.md)
4.  [Self-hosted sandboxes](managed-agents-self-hosted-sandboxes.md)

# Custom tools in self-hosted sandboxes

Serve custom tools from a self-hosted sandbox worker, and wrap an MCP server inside your network as custom tools without running a tunnel.

Feature  
- [Prebuilt self-hosted workers](managed-agents-self-hosted-sandboxes-workers.md)

Feature of  
- [Self-hosted sandboxes](managed-agents-self-hosted-sandboxes.md)

Status  
Beta

Models  
- All models

APIs  
- Managed Agents

Platforms  
- Claude API
- Claude Platform on AWS

Header  
- 
  Copy`managed-agents-2026-04-01`

ZDR  
- Not eligible

HIPAA  
- Not eligible

[Availability details](managed-agents-self-hosted-sandboxes-workers.md#feature-availability)[Details](managed-agents-self-hosted-sandboxes-workers.md#feature-availability)

[Custom tools](managed-agents-tools.md#custom-tools) are tools your own code runs: the agent emits an `agent.custom_tool_use` event and waits for a matching `user.custom_tool_result`. Your worker can be that code. Because it runs inside your sandbox, the tool reaches the internal services, credentials, and network egress you configured for the sandbox, and nothing more.

The environment key authorizes posting custom tool results, so your Claude API key stays off the worker host.

To serve custom tools from a prebuilt worker, you need the SDK worker. The `ant` CLI worker has no way to register a custom tool implementation. In the sandbox-per-session pattern, [run the SDK worker inside the sandbox](managed-agents-self-hosted-sandboxes-per-session.md#run-the-sdk-worker-inside-the-sandbox).

## Serve a custom tool

1.  1

    ### Declare the tool on the agent

    Add a `custom` entry to the agent’s `tools` whose `name` matches the tool your worker registers. See [Custom tools](managed-agents-tools.md#custom-tools) for the full declaration shape.

    ``` shiki
    {
      "type": "custom",
      "name": "get_order_status",
      "description": "Look up an order in the internal fulfillment system by order ID.",
      "input_schema": {
        "type": "object",
        "properties": {
          "order_id": { "type": "string", "description": "The order ID" }
        },
        "required": ["order_id"]
      }
    }
    ```

    

2.  2

    ### Register the implementation with the worker

    This step uses [`EnvironmentWorker`](managed-agents-self-hosted-sandboxes-reference.md#environment-worker), which only the Python, TypeScript, and Go SDKs have. Pass the tool alongside the built-in toolset through the worker’s `tools` factory. The samples use `/workspace` as the working directory, which must exist before the worker starts. [Run an always-on worker](managed-agents-self-hosted-sandboxes-workers.md#run-an-always-on-worker) says how to create the directory and what to use on macOS.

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

    ``` shiki
    import asyncio
    import os
    from anthropic import AsyncAnthropic, beta_async_tool
    from anthropic.lib.environments import EnvironmentWorker
    from anthropic.lib.tools.agent_toolset import beta_agent_toolset_20260401


    @beta_async_tool
    async def get_order_status(order_id: str) -> str:
        """Look up an order in the internal fulfillment system by order ID."""
        # Runs on the worker host: call anything the sandbox can reach.
        return f"Order {order_id}: shipped"


    async def main() -> None:
        environment_key = os.environ["ANTHROPIC_ENVIRONMENT_KEY"]
        environment_id = os.environ["ANTHROPIC_ENVIRONMENT_ID"]
        async with AsyncAnthropic(auth_token=environment_key) as client:
            await EnvironmentWorker(
                client,
                environment_id=environment_id,
                environment_key=environment_key,
                workdir="/workspace",
                tools=lambda env: [*beta_agent_toolset_20260401(env), get_order_status],
            ).run()


    asyncio.run(main())
    ```

The worker answers only the tools registered with it. If you declare a tool on the agent but no worker or client serves it, the session pauses with a `requires_action` stop reason. It stays paused until something posts the result. See [Answer tool calls that pause the session](managed-agents-events-and-streaming.md#answer-tool-calls-that-pause-the-session) for the event flow.

On Claude Models on Google Cloud (Anthropic managed), you [write your own worker](managed-agents-self-hosted-sandboxes.md#worker-authentication-on-cloud-platforms), which uses Google Cloud credentials instead of the environment key. Have it send each custom tool’s result as a `user.custom_tool_result` event, as [Return a custom tool result](managed-agents-events-and-streaming.md#return-a-custom-tool-result) describes.

In the SDK versions that [Act on the outcome of each call](managed-agents-permission-policies.md#act-on-the-outcome-of-each-call) lists, the SDK worker acts on each custom tool call’s permission outcome. If you write your own worker, have it do the same.

## Wrap an MCP server as custom tools

The [MCP connector](managed-agents-mcp-connector.md) connects to MCP servers from Anthropic’s side. A server must therefore expose an HTTP endpoint that Anthropic can reach, directly or through an [MCP tunnel](../Agents-Tools/agents-and-tools-mcp-tunnels-overview.md).

To use a server that only your network can reach, make the worker the MCP client instead and declare the server’s tools as custom tools. The MCP server needs no inbound connectivity from outside your network. Anthropic receives the tool definitions you declare on the agent, each call’s input, and the result your worker posts back.

At runtime the model calls a wrapped tool like any other custom tool:

1.  The agent emits an `agent.custom_tool_use` event.
2.  Inside your sandbox, the worker forwards the call, if it’s allowed, over its open MCP session to the server on your network.
3.  The worker posts the server’s response as the `user.custom_tool_result`.

### Install an MCP SDK

The SDK’s [Client-side MCP helpers](../Agents-Tools/agents-and-tools-mcp-connector.md#client-side-mcp-helpers) convert the server’s tools into the runnable tools the worker accepts. Install an MCP SDK alongside the Anthropic SDK: `pip install "anthropic[mcp]" "mcp>=1.24"`.

The examples connect without authentication. To send credentials, configure the `http_client` you hand to the MCP transport.

### Declare and serve the tools

1.  1

    ### Declare the server’s tools on the agent

    List the MCP server’s tools and declare each one as a `custom` tool. The MCP `name`, `description`, and `inputSchema` map one to one onto the custom tool’s fields. If the server paginates its tool list, declare every page; the worker must list the same pages.

    Custom tools default to `always_allow`, not the MCP toolset’s default of `always_ask`. The following example sets no `permission_policy`, so add one to each tool.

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

    ``` shiki
    import asyncio
    from typing import Any, cast
    from anthropic import AsyncAnthropic
    from anthropic.types.beta import BetaManagedAgentsCustomToolParams
    from mcp import ClientSession, types

    # Requires mcp >= 1.24, which renamed streamablehttp_client to streamable_http_client.
    from mcp.client.streamable_http import streamable_http_client

    MCP_SERVER_URL = "http://mcp.internal.example.com:8000/mcp"


    def to_custom_tool(tool: types.Tool) -> BetaManagedAgentsCustomToolParams:
        # The MCP fields map one to one onto a custom tool declaration. The cast
        # hands the schema dictionary to the SDK's typed parameter unchanged.
        return {
            "type": "custom",
            "name": tool.name,
            "description": tool.description or tool.name,
            "input_schema": cast(Any, tool.inputSchema),
        }


    async def main() -> None:
        # Run this wherever you create agents, not on the worker host: it
        # authenticates with your Claude API key (ANTHROPIC_API_KEY).
        async with (
            streamable_http_client(MCP_SERVER_URL) as (read, write, _),
            ClientSession(read, write) as mcp_session,
            AsyncAnthropic() as client,
        ):
            await mcp_session.initialize()
            listed = await mcp_session.list_tools()
            agent = await client.beta.agents.create(
                name="Internal tools agent",
                model="claude-opus-5-5",
                tools=[
                    {
                        "type": "agent_toolset_20260401",
                        "configs": [
                            {"name": "web_search", "enabled": False},
                            {"name": "web_fetch", "enabled": False},
                        ],
                    },
                    *[to_custom_tool(tool) for tool in listed.tools],
                ],
            )
            print(agent.id)


    asyncio.run(main())
    ```

2.  2

    ### Serve the tools from the worker

    This step uses `EnvironmentWorker`, which only the Python, TypeScript, and Go SDKs have. Connect to the same MCP server at startup. Convert its tools with `async_mcp_tool()`, and register them alongside `beta_agent_toolset_20260401()`. Keep one MCP session open for the life of the worker.

    The samples use `/workspace` as the working directory, which must exist before the worker starts. [Run an always-on worker](managed-agents-self-hosted-sandboxes-workers.md#run-an-always-on-worker) says how to create the directory and what to use on macOS.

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

    ``` shiki
    import asyncio
    import os
    from datetime import timedelta
    from anthropic import AsyncAnthropic
    from anthropic.lib.environments import EnvironmentWorker
    from anthropic.lib.tools.agent_toolset import beta_agent_toolset_20260401
    from anthropic.lib.tools.mcp import async_mcp_tool
    from mcp import ClientSession

    # Requires mcp >= 1.24, which renamed streamablehttp_client to streamable_http_client.
    from mcp.client.streamable_http import streamable_http_client

    MCP_SERVER_URL = "http://mcp.internal.example.com:8000/mcp"


    async def main() -> None:
        environment_key = os.environ["ANTHROPIC_ENVIRONMENT_KEY"]
        environment_id = os.environ["ANTHROPIC_ENVIRONMENT_ID"]
        # Connect to the MCP server once at startup and keep the session open for
        # the life of the worker. The timeout turns a hung tool call into an error
        # result instead of a stalled call.
        async with (
            streamable_http_client(MCP_SERVER_URL) as (read, write, _),
            ClientSession(
                read, write, read_timeout_seconds=timedelta(seconds=60)
            ) as mcp_session,
            AsyncAnthropic(auth_token=environment_key) as client,
        ):
            await mcp_session.initialize()
            listed = await mcp_session.list_tools()
            mcp_tools = [async_mcp_tool(tool, mcp_session) for tool in listed.tools]
            await EnvironmentWorker(
                client,
                environment_id=environment_id,
                environment_key=environment_key,
                workdir="/workspace",
                tools=lambda env: [*beta_agent_toolset_20260401(env), *mcp_tools],
            ).run()


    asyncio.run(main())
    ```

## Limits and behavior

### Tools are declared, not discovered at runtime

The worker lists the MCP server’s tools once at startup and cannot add tools to a running session. When the server’s tools change:

1.  Declare them again, on the agent or on an idle session through [Updating the agent configuration](managed-agents-session-operations.md#updating-the-agent-configuration).
2.  Restart the worker.

### Declarations must fit the Managed Agents API

The MCP helpers keep the server’s names and descriptions, and most schemas pass through unchanged. Rename, trim, or inline where a declaration breaks one of these rules:

| Field | Rule |
|----|----|
| `name` | Unique within the agent. Letters, digits, underscores, and hyphens, 1–128 characters. Cannot match a built-in agent tool such as `bash` or `read`, or use the reserved `mcp__` or `ant__` prefix. |
| `description` | Required and non-empty. |
| `input_schema` | Accepts the JSON Schema keywords MCP servers commonly emit, such as `additionalProperties` and `title`. Rejects reference keywords such as `$ref` anywhere, and top-level `oneOf`, `anyOf`, and `allOf`. Property names use letters, digits, underscores, dots, and hyphens, 1–64 characters. |
| The agent’s `tools` array | At most 256 entries. Each wrapped tool is one entry, and the built-in toolset is one more. |

Two cases need extra work:

- **Two servers expose the same tool name:** Define the wrapper yourself under a prefixed name and have it call the server’s original tool name.
- **A generator such as Pydantic factors schemas into `$defs`:** Inline those schemas before you declare the tool.

### Tool failures surface as error tool results

When the MCP server reports a tool error, the worker posts an error tool result the model can react to. MCP content with no tool result equivalent, such as audio blocks and resource links, also surfaces as an error.

Set a timeout on the MCP client for a faster and clearer failure. See [A wrapped MCP tool call hangs](managed-agents-self-hosted-sandboxes-operations.md#a-wrapped-mcp-tool-call-hangs) for what occurs without one.

### Wrap only servers you operate or trust

A wrapped tool’s name, description, and results enter the model’s context like any other tool’s. They are untrusted input that can influence what the agent does with its other tools, including `bash` on the worker host. Declare only the tools you intend the agent to use.

[PreviousMemory stores in self-hosted sandboxes](managed-agents-self-hosted-sandboxes-memory.md)[NextMonitor and troubleshoot](managed-agents-self-hosted-sandboxes-operations.md)
