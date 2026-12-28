---
title: "Claude Platform"
source_url: https://claude.com/platform/api
description: "Everything your team needs to build AI agents and run them in production: frontier models, a managed harness, context management, and infrastructure."
---

# Claude Platform

## Build frontier agents on the Claude Platform

Frontier models, harnesses, context management, and infrastructure designed to work together.

## Trusted by

Lovable, GitLab, Notion, Rakuten, Thomson Reuters, Brex, Cognition, Zoom, Intercom, Cursor, Asana, Slack, L'Oreal, Snowflake

## Claude models for every job

Save 50% with batch processing. [Learn more](../../api-guides/build-with-claude/batch-processing.md)

| Model | Best for | Input | Output | Prompt caching, write | Prompt caching, read |
| --- | --- | --- | --- | --- | --- |
| Fable 5.2 | Next generation intelligence for long-running agents<br>Multi-day autonomous projects<br>Expert-level work for frontier research | $8 / MTok | $40 / MTok | $10 / MTok | $0.20 / MTok |
| Opus 5.6 | Daily driver for complex coding and enterprise work<br>Long-horizon coding and large migrations<br>Multi-step agents across enterprise tools and data | $4 / MTok | $20 / MTok | $5 / MTok | $0.20 / MTok |
| Sonnet 5.6 | High-performance model for everyday coding and knowledge work<br>Everyday coding and developer loops<br>Customer-facing agents and multi-tool workflows at scale | $2 / MTok | $10 / MTok | $2.50 / MTok | $0.10 / MTok |
| Haiku 5.5 | Fastest, most cost-effective model<br>Real-time, latency-sensitive product experiences<br>Sub-agents inside larger multi-model systems | Prompts ≤ 100K tokens: $0.10 / MTok<br>Prompts > 100K tokens: $0.50 / MTok | Prompts ≤ 100K tokens: $0.50 / MTok<br>Prompts > 100K tokens: $2.50 / MTok | Prompts ≤ 100K tokens: $0.125 / MTok<br>Prompts > 100K tokens: $0.625 / MTok | Prompts ≤ 100K tokens: $0.01 / MTok<br>Prompts > 100K tokens: $0.05 / MTok |

**For workloads that need to run in the US, US-only inference is available at 1.1x pricing for input and output tokens. [Learn more](../../api-guides/manage-claude/data-residency.md).**

Get up to 2.5x faster speeds with fast mode for Opus 5.5 and Fable 5.2 at 2x standard pricing. [Learn more](../../api-guides/about-claude/pricing.md#fast-mode-pricing).

Prompt caching pricing reflects 5-minute TTL. Learn about [extended prompt caching](../../api-guides/build-with-claude/prompt-caching.md#1-hour-cache-duration).

## APIs designed for Claude

Access Claude’s frontier models through the Messages API to build with full control and customization.

- **Code execution:** Run Python code, create visualizations, and analyze data in API calls.
- **Structured outputs:** Ensure Claude’s responses conform to your JSON schema.
- **Tool use:** Allow Claude to interact with hundreds of external tools and APIs so it can perform a wider range of tasks.
- **Computer use:** Let Claude see and operate a browser or desktop to automate work in applications that have no API.
- **Citations:** Ground responses in source documents.
- **Files:** Upload and reference documents across conversations.
- **Context window:** Run more comprehensive and data-intensive use cases with up to 1 million tokens of context.
- **Compaction:** Automatically summarize older context when approaching token limits.
- **Context editing:** Automatically clear tool calls and results.
- **Web search and fetch:** Bring current data from the web into Claude.

- Atlassian: **5 million** AI agents running in customer business workflows each month
- Vibecode: **10x** faster to build production agents

## Power your most ambitious workloads with Claude Managed Agents (Beta)

Build and deploy long-running agents at scale.

[Video](https://youtu.be/I1BvAHOsjBU)

### Built-in capabilities for every agent

#### Multiagent orchestration

Claude delegates to other agents, each with its own independent context window.

#### Outcomes

Agents iterate against pre-defined exit criteria, grading their own work against a rubric.

#### Memory tool

Claude reads and writes to memory stores, so every session gets progressively better.

#### Scheduled deployments

Run agents on a schedule, so recurring work happens without having to trigger a run.

#### Self-hosted sandboxes

Keep sensitive files, packages, and services in your own infrastructure, or use a managed provider.

#### Dreaming

Between sessions, Claude reflects on past runs and codifies what it learned as memory.

#### MCP tunnels

Reach MCP servers in your private network without exposing them to the public internet.

#### Vaults

Keep secrets out of your agent code. Register a credential once and reuse it across sessions.

### Security by design

Credentials stay out of the sandbox, encryption is built in, and state persists automatically.

### Observable end to end

Session tracing records what every agent did and why, with built-in analytics to improve agent performance.

### Built for Claude

The underlying harness is optimized for Claude. As the model improves, your agents improve with it.

## Connect to your systems and knowledge

Extend and customize what Claude can do.

### Model Context Protocol (MCP)

Connect Claude to your tools and data through the open standard for AI integrations.

[Explore MCP](../../api-guides/agents-and-tools/remote-mcp-servers.md)

### Skills

Teach Claude your expertise, procedures, and best practices through pre-built or customizable skills.

[Learn more](../../api-guides/agents-and-tools/agent-skills/overview.md)

### Memory stores

Agents remember across sessions, keeping memory files on your infrastructure.

[Learn more](../../api-guides/managed-agents/memory.md)

## Claude Marketplace

Use your existing Anthropic commitment to pay for Claude-powered solutions from our partners.

## Built for enterprise workloads

Controls and safeguards for your data.

### Enterprise Frontier Safeguards

Gives eligible customers the privacy of zero data retention (ZDR) along with state-of-the-art safeguards for detecting misuse.

[Learn more](../../news/2026/enterprise-frontier-safeguards.md)

### Residency

On your cloud provider, choose where your data is stored and where requests are processed, with regions in Asia-Pacific, Canada, Europe, and the United States.

### Your data stays yours

By default, Anthropic does not use customer data from commercial deployments to train Claude.

[Visit the trust center](https://trust.anthropic.com/)

ISO, HIPAA, AICPA, GDPR

**Available on all major cloud providers**

Build directly on the Claude Platform, with enterprise security and support built in. Or use Claude in the cloud you already use, including Amazon Web Services, Google Cloud, or Microsoft Foundry.

## Control cost and performance

[Read documentation](../../api-guides/about-claude/models/optimizing-for-cost-and-intelligence.md)

### Batch processing

Process large volumes of requests asynchronously at reduced cost.

### Prompt caching

Give Claude background knowledge and examples to reduce costs by up to approximately 97% and latency by approximately 60% for long prompts.

### Effort

Choose how hard Claude works on a task.

### Advisor strategy (beta)

Faster, affordable models call more intelligent models to evaluate plans or work to improve performance.

## Observe and manage your agents with the Claude Console

Your command center, with analytics and controls built in.

> **Build your request:** Classify all customer support tickets into the most relevant category.  
> Here is the list of categories to choose from:  
> {{CATEGORY_LIST}}  
> Here is the content of the support ticket:  
> {{TICKET_CONTENT}}

> You are an AI assistant specialized in classifying customer support tickets. Your task is to analyze the content of a given ticket and assign it to the most appropriate category from a predefined list. You will also provide reasoning for your classification decision.
>
> First, let’s review the available categories:
>
> \<category_list>  
> {{CATEGORY_LIST}}  
> \</category_list>
>
> Now, here is the content of the support ticket you need to classify:
>
> \<ticket_content>  
> {{TICKET_CONTENT}}  
> \</ticket_content>
>
> Please follow these steps to complete the task:  
> – Carefully read and analyze the ticket content.  
> – Consider how the content relates to each of the available categories.  
> – Choose the most appropriate category for the ticket.  
> – Provide a detailed explanation of your reasoning process.
>
> Use the following structure for your response:  
> \<classification_analysis>
>
> In this section, break down your thought process:  
> – Quote the most relevant parts of the ticket content.  
> – List each category and note how it relates to the ticket content.  
> – For each category, provide arguments for and against classifying the ticket into that category.  
> – Rank the top 3 most likely categories.  
> \</classification_analysis>
>
> \<classification>  
> \<category>Your chosen category goes here\</category>  
> \<reasoning>A concise summary of your reasoning for choosing this category\</reasoning>  
> \</classification>
>
> Remember to be thorough in your analysis and clear in your explanation. Your goal is to provide an accurate classification with well-supported reasoning.

### Build

Prototype prompts, upload skills and files, configure your agents.

### Deploy

Run agents on hosted environments with vaults and memory.

### Monitor

Track usage, cost, caching, and rate limits by model and by API key.

### Manage

Control API keys, members, token limits, and security per workspace.

### See why businesses build on the Claude Platform

> “You can just throw Claude Fable 5.2 at new, ambiguous systems it has never seen before, and it will figure out how to actually work within them. It’s almost like an incident commander that can send out faster models to get quick signals and coordinate, which removes that burden from me as an operator.”
>
> — Matt Lee, Senior Staff Engineer, Datadog

> “I replayed nine past production investigations with Claude Opus 5.6, debugging and root-cause analysis across our purchase-flow systems. Each run was blind. At Medium effort it beat Opus 5.5 on all nine cases, with about a third of the false or unsupported claims. Every false claim in an investigation costs an engineer time on the wrong lead. It never contradicted a core finding.”
>
> — Igor Slutskii, Director of Engineering, Klarna

> “Claude Fable 5.2 says it doesn’t know things instead of hallucinating. At one point it told me its last estimate was wrong and that it wouldn’t give a number until it had measured the change. Very impressive!”
>
> — Adhyyan Sekhsaria, Member of Technical Staff, Cognition

> “One of our tasks is to build a complete WebAssembly runtime from scratch. Every other model we’ve tried has capped out at around a 200x speedup. Claude Opus 5.6 did a full assembler JIT and got it up to 2,000x. It also kept its momentum for 24 hours from a single prompt on high-end creative work.”
>
> — Sean Ward, Co-Founder and CEO, iGent AI

> “In early testing in Unity, Claude Opus 5.6 built beautiful interactive 3D worlds with more cohesion than we’ve seen from Opus 5.5. With it, I created an immersive real-time demo of our Montreal office and its surroundings. The buildings’ interiors match their exteriors nearly down to the last brick. It cross-referenced multiple data sources and iterated until the result matched the goal, designing optimized code systems robust enough to carry that complexity.”
>
> — Maxime Plantady, Principal AI Engineer, Unity

> “In an I-9 compliance review, Claude Fable 5.2 gave the client clearer direction than Fable 5.1. It identified the employees needing immediate attention and explained how to correct each issue and who should act. It’s an exciting improvement in the model’s ability to give practical legal guidance.”
>
> — Niko Grupen, Head of AI Research, Harvey

> “We ran a bunch of our PCB design examples through Claude Opus 5.6, and I think it would become our default model across the board pretty easily. The capability ceiling has definitely moved up, especially on layout and routing tasks. For anything higher complexity, this is a huge win.”
>
> — Lenny Khazan, CTO, Diode

> “The model is in my head. It understands the intent behind every prompt I’ve given it. I haven’t had to say ‘No, I meant…’ a single time. Projects we’ve been pushing along with other models for weeks got finished and approved by our teammates in a few days with Claude Fable 5.2, and the humans reviewing its code had less to say.”
>
> — Joe Haddad, Member of Technical Staff, Vercel

> “An example of a long, multi-step task we’d give Claude Opus 5.6 is a credit committee review. In one of our eval tasks, from a one-line prompt, Opus 5.6 read a loan’s full amendment chain, including an amendment filed only as an exhibit. It caught where the company’s filings disagreed with the credit agreement, details Opus 5.5 missed.”
>
> — Joseph Renner, Applied Research, Hebbia

> “Claude Fable 5.2 is incredible at playing every major role within a research system: defining questions, interpreting, coordinating, and of course finding and implementing the key ideas. Definitely one of the strongest on taste and judgment that we’ve seen. In an internal research automation benchmark, it achieved a full 10% lower error than the next best model.”
>
> — Lucas Baker, Head of LLM R&D, Jump Trading

> “We gave Claude Opus 5.6 a clinical trial budgeting task where the reimbursement policy left room for interpretation. It led with the expected estimate, then showed how a different reading of the policy would change the total. On drafting reports from data it scored 90.6% in our evaluations, compared with 86.9% for Opus 5.5.”
>
> — Yashodha Bhavnani, VP of AI Products, Box

> “In one test combining country debt summaries, repayment history and regional benchmarks, Claude Fable 5.2 generated SQL that returned the expected results. The SQL generated by two other models also ran successfully, but incorrectly summed country-level summary amounts, producing values five to eight times the expected amounts. Getting these business calculations right is why we see value in using Fable 5.2 for enterprise SQL generation.”
>
> — Liyu Gong, Senior Manager of Machine Learning, Oracle

> “When I have Droids working through bugs in the backlog in parallel, I’d default to Claude Sonnet 5.6 at medium effort so I’m not burning extra reasoning where it doesn’t pay off. On a mix of code fixes and regression tests, medium got about as much done as high, wrapped up faster, and used ~45% fewer output tokens per run.”
>
> — Zimu Li, Member of Technical Staff, Factory

> “In a recent evaluation, we asked Claude Fable 5.2 to investigate how one organization tested a new integration in its core technology systems. It traced the answer to the right sources and didn’t overstate what the evidence showed. It also flagged that the question’s framing could be misleading. In investment research, that restraint makes clear what remains unknown and where the market may be mispricing risk or opportunity.”
>
> — Ashish Malik, AI Researcher, Balyasny Asset Management

> “On one task, Claude Fable 5.2 had to pull a company’s financials out of its 10-K into a forecasting model, and the template didn’t say whether a metric should be the reported figure or calculated. It inferred the author’s intent from the cell formatting, caught that the regional numbers didn’t sum to the reported total, and got every cell right. Better judgment calls like that are the main reason it scored 91% on our eval vs 86% for the next best model.”
>
> — Jeffrey Liu, Member of Technical Staff, Fundamental Labs

> “Claude Sonnet 5.6 delivers Opus-level research at Sonnet speed. On FrontierFinance, our benchmark of real investor questions, it matches Opus 5.5 and edges it out on cross-company comparisons and multi-period financial data, in about half the time. For the everyday questions analysts ask dozens of times a day, that’s exactly the trade-off we want.”
>
> — Thejas Venkatesh, Member of Technical Staff, Samaya

> “Claude Sonnet 5.6 was more persistent than Sonnet 5.5 about checking context before acting. In one test, a user asked Town’s assistant to email their doctor about an inhaler refill. Sonnet 5.6 didn’t stop at an old thread with the doctor. It found another email saying the doctor had left the practice and wrote to the new provider.”
>
> — Daniel Sternberg, Head of AI, Town

> “The decision to choose Claude was entirely data-driven. We tested multiple model providers side by side, and Claude consistently delivered the best results for case resolution rates and customer satisfaction scores.”
>
> — Timothy Addison, Engineering Org Chief of Staff, StubHub ([story](../../customers/stubhub.md))

> “The partnership with Anthropic has been exceptional—their guidance and support have helped our engineering teams maximize the models.”
>
> — Joel Hron, CTO, Thomson Reuters ([story](../../customers/thomson-reuters.md))

## Technical resources

- [Reducing cost and improving performance with Claude Platform](../../blog/2026/reducing-cost-on-claude-platform.md) (Blog)
- [Demystifying evals for AI agents](../../engineering/demystifying-evals-for-ai-agents.md) (Blog)
- [Claude Cookbook: Practical guides and examples for using Claude effectively](../../cookbook/overview.md) (Cookbook)
- [Claude Managed Agents overview](../../api-guides/managed-agents/overview.md) (Docs)
- [CLI, SDKs, and libraries](../../api-guides/cli-sdks-libraries/overview.md) (Docs)
- [Building agents that reach production systems with MCP](../../blog/2026/building-production-agents-with-mcp.md) (Blog)
- [Scaling Managed Agents: Decoupling the brain from the hands](../../engineering/managed-agents.md) (Blog)
- [Effective harnesses for long-running agents](../../engineering/effective-harnesses-long-running-agents.md) (Blog)
