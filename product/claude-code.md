---
title: "Claude Code"
source_url: https://claude.com/product/claude-code
description: "Claude Code understands your codebase, edits files, runs commands, and helps you ship faster. It’s Anthropic’s agentic coding tool for your terminal and IDE."
updated: 2026-12-10
---

# Claude Code

Hand Claude a bug fix, test, or multi-day migration. You set its permissions. Steer and review from your desktop, terminal, IDE, Slack, or the web.

[Read documentation](../claude-code/overview.md)

Available for macOS, Linux, and Windows.

Other ways to use Claude Code:

- [Terminal](../claude-code/quickstart.md#step-1-install-claude-code)
- [Web](https://claude.ai/code)
- [iOS](https://apps.apple.com/us/app/claude-by-anthropic/id6473753684)
- [Android](https://play.google.com/store/apps/details?id=com.anthropic.claude)
- [GitHub](../claude-code/github-actions.md)
- [VS Code](https://marketplace.visualstudio.com/items?itemName=anthropic.claude-code)
- [JetBrains](https://plugins.jetbrains.com/plugin/27310-claude-code-beta-)
- [Slack](https://slack.com/oauth/v2/authorize?client_id=1601185624273.8899143856786&scope=app_mentions:read,assistant:write,channels:history,channels:read,chat:write,files:read,files:write,groups:history,groups:read,im:history,im:read,im:write,mpim:history,reactions:write,users:read,users:read.email,commands,search:read.public&user_scope=bookmarks:read,channels:history,channels:read,chat:write,emoji:read,files:read,groups:history,groups:read,groups:write,im:history,im:read,im:write,links:read,mpim:history,mpim:read,mpim:write,mpim:write.topic,pins:read,reactions:read,reactions:write,remote_files:read,team:read,users:read,users:read.email,search:read.public,search:read.private,search:read.im,search:read.mpim,search:read.files,search:read.users,canvases:read,canvases:write)

Salesforce, Pagerduty, PayPal, Accenture, Asana, Rakuten, Block, Databricks, Ramp, Epic, Plaid, Palo Alto Networks, Spotify, StubHub, PWC, Uber, Travelers, Brex, Intercom, Twilio, Stripe, Wiz, Shopify, NASA, Zendesk, Figma

## Get started with Claude Code

| Plan | For | Price | Billing |
| --- | --- | --- | --- |
| Team | Claude Code for every seat, with self-serve seat management and up to $500 per month in pooled API credits. | $20 | Per seat / month if billed annually. For teams of 2 to 150. |
| Enterprise | Everything in Team, plus Claude Security, usage and ROI analytics, role-based access, spend limits, and custom data controls. [Learn more](claude-code/enterprise.md) |  |  |

### Available on Team and Enterprise

[See all features and pricing](pricing.md#team--enterprise)

- Code Review
- Claude Code on web and mobile
- Claude Cowork
- Claude Design, Slides, and Docs

Deploying through the API or a cloud provider? [See your options](../claude-code/third-party-integrations.md)

[Usage limits apply](../help/usage-limits/how-do-usage-and-length-limits-work.md). Prices shown don't include applicable tax. Price and plans are subject to change at Anthropic's discretion.

## Latest feature announcements

- [Projects: Run related work as parallel threads. Now in beta on Team and Enterprise.](../blog/2026/claude-projects-beta-team-enterprise.md) (Blog, Nov 30, 2026)
- [Skills over MCP: MCP servers can now ship skills alongside their tools. Now in public beta.](../blog/2026/skills-over-mcp-tasks-and-more.md) (Blog, Nov 24, 2026)
- [Claude Ship: Review pull requests, handle fixes, and apply your team’s approval policy. Now in beta on Team and Enterprise.](../blog/2026/introducing-claude-ship.md) (Blog, Nov 23, 2026)

## What Claude Code can take on

Claude Code builds the plan, asks clarifying questions, and handles work that runs for hours or days.

```
curl -fsSL https://claude.ai/install.sh | bash
```

Or read the [documentation](../claude-code/overview.md)

### Code onboarding

Claude Code maps and explains large codebases in a few seconds. It uses agentic search to understand project structure and dependencies without you having to manually select context files.

### Turn issues into PRs

Stop bouncing between tools. Claude Code works with GitHub, GitLab, and your command line tools to read issues, write code, run tests, and open pull requests. For Team and Enterprise plans using GitHub, [Code Review](code-review.md) checks pull requests for bugs, and [Claude Ship](claude-ship.md) (beta) helps get them ready to merge.

### Run multi-hour refactors and migrations

Claude Code is designed to follow imports across the repo, run your tests, and keep going when something breaks, checking with you when it needs a decision.

## Meets you where you code

### Start in your terminal

Super powerful terminal integration. Works with all your CLI tools alongside popular IDEs.

```
curl -fsSL https://claude.ai/install.sh | bash
```

Or read the [documentation](../claude-code/overview.md)

### Integrate with your editor

A native extension for VS Code (+ Cursor, Devin Desktop), and a terminal plugin for JetBrains IDEs.

### Access anywhere

Quick access from browser, mobile app, or Claude on desktop. Great for parallel work or on-the-go coding.

## Kick off coding tasks in Slack

[Learn more](tag.md)

## What developers are saying

> “Claude Code has dramatically accelerated our team's coding efficiency. I can now write EDA code in a notebook—pulling data, training a model, and evaluating it with basic metrics—and then ask Claude to convert that into a Metaflow pipeline. This process saves 1-2 days of routine (and often boring!) work per model.”
>
> — Anton Biryukov, Staff Software Engineer, Ramp ([story](../customers/ramp.md))

> “With Claude, we're not just automating customer service—we're elevating it to truly human quality. This lets support teams think more strategically about customer experience and what makes interactions genuinely valuable.”
>
> — Fergal Reid, VP of AI, Intercom ([story](../customers/intercom.md))

> “Claude Code is moving our team up a level: we decide what needs to happen, and smooth the process so it can build and verify end-to-end. A big part of my job now is to keep as many instances of Claude Code busy as possible.”
>
> — Simon Last, Co-founder, Notion ([story](../customers/notion.md))

GitLab, Dynatrace, Kubernetes, Heroku, Stripe, Elastic, Terraform, Sentry, AWS, MongoDB, Atlassian, Datadog, GitHub, Vercel, New Relic

## Connects with your favorite command line tools

Your terminal is where real work happens. Claude Code connects with the tools that power development—deployment, databases, monitoring, version control. Rather than adding another interface to juggle, it enhances your existing stack.

## FAQ

### How do I get started with Claude?

You can access Claude Code with a Claude Pro, Max, or Ultra plan, a Team or Enterprise plan, or a Claude Console account. [Download Claude Code](../claude-code/overview.md) and sign in with your respective Claude or Console credentials.

### What kind of tasks can Claude Code handle?

Claude Code can handle routine work like bug fixes and testing, and larger jobs like refactors and new features that are long-running and asynchronous.

You set the direction as the architect and orchestrator, and Claude Code does the work. Describe what you want and it plans, writes code, runs tests, and opens pull requests. It can work on several tasks at once, and surface decisions you need to make for it to keep going.

### How does Claude Code work with my existing tools?

Claude Code runs in your terminal and works alongside your preferred IDE and development tools without requiring you to change your workflow. Claude Code can also use command line tools (like Git) and MCP servers (like GitHub) to extend its own capabilities using your tools.

### Is Claude Code secure?

Claude Code is designed to work within limits you set. Permission modes, allow and deny rules, and hooks decide what runs with or without your approval. In auto mode, safeguards check higher-risk actions before they run and block the ones they flag as risky. In independent evaluation, we and external red teams were not able to demonstrate a successful prompt injection attack against Claude Code in auto mode. Auto mode relies on classification systems and does not eliminate risk.

### What are the system requirements to run Claude Code?

Claude Code works on macOS, Linux, and Windows. [See full system requirements](../claude-code/setup.md#system-requirements).

### How much does Claude Code cost?

When used with a Claude Console account, Claude Code consumes API tokens at [standard API pricing](pricing.md#api).

### Does Claude Code work with the Claude desktop app?

Yes. Pro, Max, Ultra, Team, and Enterprise users can access Claude Code on the [Claude desktop app](download.md).

### What is fast mode on Claude Code?

Fast mode is a high-speed configuration for select Claude models, delivering lower-latency responses at a higher cost per token. You can use it in Claude Code:

- On consumption-based plans.
- Via usage credits for users on subscription plans.

See [the docs](../claude-code/fast-mode.md) for supported models and pricing.

## Get the technical rundown

- [Claude Code documentation](../claude-code/overview.md) (Developer docs)
- [Common workflows](../claude-code/common-workflows.md) (Developer docs)
- [Technical blog for people building with Claude](https://claude.dev) (claude.dev)
- [Using CLAUDE.md files](../blog/2025/using-claude-md-files.md) (Blog)
- [Introduction to agentic coding](../blog/2025/introduction-to-agentic-coding.md) (Blog)
- [Fix software bugs faster with Claude](../blog/2025/fix-software-bugs-faster-with-claude.md) (Blog)
