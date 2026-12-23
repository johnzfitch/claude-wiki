---
title: "Start building with Claude - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/home"
category: "04-API-Reference/Other"
fetched_at: "2026-12-22T06:27:10Z"
tags: ["api", "sdk"]
---

# Start building with Claude

Claude Platform gives you programmatic access to the same Claude models used in claude.ai and Claude Code.

[Quickstart](../../01-Getting-Started/get-started.md)[Get API key](platform-claude-com-playground.md)

/claude-api build an agent that triages our support queue nightly. Start a new project for it.

Start fresh

claude.ai/codeWeb



Automate workAutomate

Build chat toolsChat

Extract dataExtract

Generate contentGenerate

## Explore Claude models

If you’re unsure which model to use, start with [Claude Opus 5.6](../../20-Models/models-opus-5-6-overview.md) for most workloads. Use [Claude Fable 5.2](../../20-Models/models-fable-5-2-overview.md) for demanding reasoning and long-horizon agentic work, or when your evals on Claude Opus 5.6 at higher effort still fall short. All current models support text and image input, text output, multilingual capabilities, and tool use. If your organization uses zero data retention, check the [data retention requirements](manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements) before you choose Claude Opus 5.6 or Claude Fable 5.2.

### [Fable 5.2](../../20-Models/models-fable-5-2-overview.md)

Most capable

`claude-fable-5-2`

For demanding reasoning and long-horizon agentic work

- Input / MTok \$8
- Output / MTok \$40

### [Opus 5.6](../../20-Models/models-opus-5-6-overview.md)

Complex projects

`claude-opus-5-6`

For long-running agentic coding and knowledge work

- Input / MTok \$4
- Output / MTok \$20

### [Sonnet 5.6](../../20-Models/models-sonnet-5-6-overview.md)

Everyday tasks

`claude-sonnet-5-6`

The best combination of speed and intelligence

- Input / MTok \$2
- Output / MTok \$10

### [Haiku 5.5](../../20-Models/models-haiku-5-5-overview.md)

Fastest

`claude-haiku-5-5`

For high-volume, latency-sensitive tasks

- Input / MTok From \$0.10
- Output / MTok From \$0.50

[Compare models](../../20-Models/about-claude-models-overview.md)

## Choose how you build

Run your own agent loop on the [Messages API](../Guides/build-with-claude-working-with-messages.md), or let [Claude Managed Agents](managed-agents-overview.md) run the loop, tools, and sandbox for you.

### Messages API

- What it is Direct access to Claude models
- Best for Single-turn responses and low-level control
- Agent loop You write the tool loop
- State You manage the conversation history
- Sandbox Bring your own

[Messages API quickstart](../../01-Getting-Started/get-started.md)

### Claude Managed Agents

- What it is A prebuilt agent harness that runs on managed infrastructure
- Best for Complex, long-running agents
- Agent loop Anthropic runs the tool loop and multiagent orchestration
- State Sessions keep history and files for you
- Sandbox Linux container [hosted by Anthropic](managed-agents-environments.md), or a [self-hosted sandbox](managed-agents-self-hosted-sandboxes.md)

[Managed Agents quickstart](managed-agents-quickstart.md)

## Install an SDK

Anthropic offers [client SDKs](cli-sdks-libraries-overview.md) in many popular languages, with built-in streaming, retries, and error handling.

[Python SDK docs](cli-sdks-libraries-sdks-python.md)[PyPI(opens in new tab)](https://pypi.org/project/anthropic/)

LanguagePython

\$

```python
pip install anthropic
```



hello.py



```python
import anthropic

client = anthropic.Anthropic()
message = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello, Claude"}],
)
print(message.content)
```

## Explore features

Connect Claude to your tools and data, and control how it responds. See the [features overview](../Guides/build-with-claude-overview.md) for the full list.

`search_tickets`

`set_priority`

`assign_owner`

### [Custom tools](../Agents-Tools/agents-and-tools-tool-use-implement-tool-use.md)

Claude asks to call them; your code runs them and returns the result.

```python
{  "vendor": "Northwind Paper",  "total": 1284.50,  "due_date": "2026-12-15"}
```

### [Structured outputs](../Guides/build-with-claude-structured-outputs.md)

Makes Claude’s response follow a JSON schema that you give.

lowmediumhighxhighmax

Thinking

The test only fails after midnight UTC, so the date is compared in two time zones…

### [Effort](../Guides/build-with-claude-effort.md)

Controls how many tokens Claude spends on a response, trading thoroughness for token efficiency.

JanFebMarApr

signups.png

Signups doubled in April.

### [Vision](../Guides/build-with-claude-vision.md)

Claude can read and analyze images that you send to it.

`crm`12 tools

`issues`8 tools

`calendar`5 tools

### [MCP connector](../Agents-Tools/agents-and-tools-mcp-connector.md)

Connect Claude to remote MCP servers so it can call their tools, without running your own MCP client.

Your order shipped and will

### [Streaming](../Guides/build-with-claude-streaming.md)

Submit

### [Computer use](../Agents-Tools/agents-and-tools-tool-use-computer-use-tool.md)

Up to 2.5×

### [Fast mode](../Guides/build-with-claude-fast-mode.md)

### [Prompt caching](../Guides/build-with-claude-prompt-caching.md)

## Use Claude on your cloud

Keep the account and billing you already have.

- 
  ### [Amazon Bedrock](../Guides/build-with-claude-claude-in-amazon-bedrock.md)

  Operated by AWS, inside the AWS security boundary.

- 
  ### [Claude Platform on AWS](../Guides/build-with-claude-claude-platform-on-aws.md)

  Operated by Anthropic and billed through AWS Marketplace.

- 
  ### [Claude Models on Google Cloud](../Guides/build-with-claude-claude-models-on-google-cloud-overview.md)

  Operated by Anthropic or Google and billed through Google Cloud.

- 
  ### [Microsoft Foundry](../Guides/build-with-claude-claude-in-microsoft-foundry.md)

  Azure-native endpoints, billed through the Azure Marketplace.

## Get started

1.  

    ### Make your first API call

    Set up your environment, install an SDK, and send your first message to Claude.

    [Go to the quickstart](../../01-Getting-Started/get-started.md)

2.  

    ### Choose how to authenticate

    Pick a credential by where your code runs. On your own machine, sign in with the CLI. In CI or on a server with an identity provider, use Workload Identity Federation. Use a Developer API key where neither works, such as with a tool that needs a key.

    [Read the authentication guide](manage-claude-authentication.md)

3.  

    ### Understand the Messages API

    Learn the core request and response structure, including multi-turn conversations, system prompts, and stop reasons.

    [Read the Messages API guide](../Guides/build-with-claude-working-with-messages.md)

4.  

    ### Choose the right model

    Compare Claude models by capability and cost to pick the best fit for your use case.

    [See the models overview](../../20-Models/about-claude-models-overview.md)

5.  

    ### Explore features and tools

    Discover what Claude can do: thinking, web search, file handling, structured outputs, and more.

    [Browse the features overview](../Guides/build-with-claude-overview.md)

## What’s new

- Dec 21
  [Claude Opus 5.6](../../20-Models/release-notes-overview.md#claude-opus-5-6)
  We’ve launched Claude Opus 5.6 (claude-opus-5-6), built for long-running agentic coding and knowledge work.

- Dec 21
  [Claude Sonnet 5.6](../../20-Models/release-notes-overview.md#claude-sonnet-5-6)
  We’ve launched Claude Sonnet 5.6 (claude-sonnet-5-6), built for well-scoped coding, agent, and enterprise workloads.

- Dec 21
  [Structured outputs on models later than Claude 5.5](../../20-Models/release-notes-overview.md#structured-outputs-later-models)
  On models later than Claude 5.5, a response with structured outputs or strict tool calls can stop with the new stop reason schema_enforcement_failed.

- Dec 21
  [Claude Academy enrollments in the Admin API](../../20-Models/release-notes-overview.md#academy-enrollments)
  Claude Enterprise organizations can now use the Admin API to read which members took which Claude Academy courses and who completed them.

- Dec 21
  [Fast mode for Claude Opus 5.6 on Claude Models on Google Cloud (Anthropic managed)](../../20-Models/release-notes-overview.md#fast-mode-claude-opus-5-6-google-cloud-anthropic-managed)
  On Claude Models on Google Cloud (Anthropic managed), we’ve launched fast mode for Claude Opus 5.6.

- [Release notes](../../20-Models/release-notes-overview.md)

## Additional resources

- 
  ### [Claude Cookbook(opens in new tab)](https://platform.claude.com/cookbook)

  Code samples and patterns

- 
  ### [Starter apps(opens in new tab)](https://github.com/anthropics/claude-quickstarts)

  Deployable projects to build on

- 
  ### [Courses(opens in new tab)](https://academy.claude.com/courses)

  Interactive courses to master Claude

- 
  ### [Claude Code(opens in new tab)](../../02-Claude-Code-CLI/code-home.md)

  An agentic coding assistant

## Next steps

- 
  ### [Quickstart](../../01-Getting-Started/get-started.md)

  Make your first API call to Claude.

- 
  ### [Features overview](../Guides/build-with-claude-overview.md)

  Explore Claude’s advanced features and capabilities.

- 
  ### [API reference](../Endpoints/overview.md)

  Look up endpoints, headers, and rate limits.

- 
  ### [Pricing](../../17-Billing-Plans/about-claude-pricing.md)

  See prices for models and features.
