---
title: "Claude Code for Enterprise"
source_url: https://claude.com/product/claude-code/enterprise
description: "Claude Code gives enterprise engineering teams an autonomous coding agent to deploy with SSO, manage centrally, and measure clearly."
updated: 2026-12-18
---

# Claude Code for Enterprise

Steer what you ship

Hand your team the coding agent enterprises count on with access to real systems.

## Trusted by leading engineering teams

> “We intentionally let the model open PRs, review code, and query our logging systems and analytical databases, all to help people move faster. That’s where Anthropic’s built-in safeguards are really critical.”
>
> — Bradley Axen, Head of AI Capabilities, Block

- Stripe: **~36%** of pull requests start as a prompt, with the work done in an isolated dev box

> “Citi chose to leverage Claude as part of its AI powered Developer Platform because of its advanced planning and agentic coding capabilities, focus on safety and reliability, and compatibility with our workloads.”
>
> — David Griffiths, Group Head of Artificial Intelligence, Citi

- Rakuten: **79%** reduced time to market for new features (from 24 days to 5 days) ([story](../../customers/rakuten.md))

> “Enterprise AI requires pairing frontier intelligence with inline runtime security and agent governance. Our collaboration with Anthropic helps to turn the promise of secure autonomous AI into an enterprise reality.”
>
> — Jaimin Patel, VP of Product, Prisma AIRS, Palo Alto Networks ([story](../../customers/palo-alto-networks.md))

> “Our engineers are now able to execute fleet-wide migrations at a pace that simply wasn't possible before. It's a promising sign of how AI can reduce the complexity of maintaining large code bases and a clear signal of how AI is reshaping development velocity.”
>
> — Max Charas, Senior Staff Engineer, Spotify ([story](../../customers/spotify.md))

- Zapier: **89%** employee adoption, 800+ AI agents deployed, 10x app usage growth ([story](../../customers/zapier.md))

> “Claude Code is moving our team up a level: we decide what needs to happen, and smooth the process so it can build and verify end-to-end. A big part of my job now is to keep as many instances of Claude Code busy as possible.”
>
> — Simon Last, Co-founder, Notion ([story](../../customers/notion.md))

- Wiz: **1.5x** increase in merged PRs among top 100 contributors, with 90%+ of engineers using Claude Code daily ([story](../../customers/wiz.md))

## The Claude Code difference

Designed for your most ambitious work, with safety, privacy, and security built in.

### Agentic, within limits you set

Claude Code helps you build features in natural language. It writes code, creates tests, and opens PRs so your team spends time on decisions instead of implementation. Your admins set its baseline permissions, and managed rules take precedence over the ones developers add.

### Full context, clear boundaries

Claude reads your entire codebase, helping to make [legacy migrations](../solutions/code-modernization.md) and cross-file debugging easier to manage. With the sandbox on, the operating system limits which files and sites Claude's commands can reach.

### Reviews before risky actions

In auto mode, a separate model checks higher-risk actions before they run. In an Anthropic study of 1,053 paid testers in a test environment, people caught 13.6% of injected dangerous commands, and auto mode blocked 89% of the same commands. Auto mode reduces risk but doesn't eliminate it.

[Read the results](../../blog/2026/auto-mode-default-in-claude-code.md)

### Frontier models with safeguards built in

Current Claude models are trained to decline destructive actions, tested before release, and documented in published system cards. On the Anthropic API, new models can reach your team automatically.

## Built for enterprise engineering

Deploy and manage Claude Code across your organization.

### Contribution metrics (Beta)

See usage patterns and productivity gains from your team in a single dashboard, including PRs and committed code written with Claude Code's help.

### Server managed settings

Set tool permissions, file access, and MCP servers for your whole org from one admin panel, no MDM required. Managed rules take precedence over those developers add.

### Monitoring and auditing

Export session, token, and cost metrics with OpenTelemetry. On Enterprise, the Compliance API lets you pull activity and audit logs into your SIEM.

### Access and permissions

Control access with SSO. Enterprise adds role-based permissions, SCIM provisioning, tenant restrictions for personal accounts, and IP allowlisting.

### Spend and model control

On Enterprise, set spend limits for your org, groups, or individuals, choose which models people can use, and cap effort levels by role.

### Security Center (Beta)

Compare your security settings to our recommended configuration, where there is one, in Organization settings (Enterprise plans only).

## Protection at every layer, from model to platform

Enterprise governance is built in with SOC 2 Type II, ISO 27001, and ISO 42001 certified. Claude Code for Enterprise is encrypted in transit and at rest.

### Controls you set

Permissions, sandboxing (macOS, Linux and WSL2), and deny rules can be enforced through managed settings.

- [Managed settings](../../claude-code/permissions.md)
- [Compliance API](../../help/team-security/access-the-compliance-api.md)
- [Trust center](https://trust.anthropic.com/)

### Models trained for safety

Current Claude models are trained to decline destructive actions and are tested before release.

- [Claude Opus 5.6](../../papers/system-cards/opus-5-6-sonnet-5-6.md)
- [Petri, our open-source audit tool](../../research/2025/petri-open-source-auditing.md)
- [How auto mode reviews higher-risk actions](../../blog/2026/auto-mode-default-in-claude-code.md)

### Open communication

We post service incidents on our [status page](https://status.claude.com/), and share the methods behind our safeguards for transparency.

- [Improving our alignment and security efforts](../../news/2026/improving-alignment-security-efforts.md)
- [The open-source sandbox on GitHub](https://github.com/anthropic-experimental/sandbox-runtime)
- [Outside evaluators at Anthropic](../../news/2026/accenture-embedded-evaluation.md)

## Hand off tasks, not oversight

### Claude Tag: Hand off work from Slack

Tag @Claude in a thread with a bug report or a feature request. Claude reads the whole thread, works through the task in stages, and posts the pull request back in the thread. Everything stays in the channel history, where your team can see it.

[A Slack thread where a teammate tags Claude and it replies with the change it made](https://assets.claude.ai/brand/artifacts/claude-code-for-enterprise/claude-tag.html)

### Scheduled tasks: Set recurring work to run on its own (Beta)

Save a prompt, your repositories, and your plugins once. Claude Code runs them in the cloud on a schedule, from an API call, or when a GitHub event fires. Each run is a full session you can open, follow, and steer.

[A scheduled task in Claude Code that updated dependencies and opened a pull request on its own](https://assets.claude.ai/brand/artifacts/claude-code-for-enterprise/scheduled-tasks.html?v=3)

### Code Review on your pull requests

Code Review can check pull requests automatically, in the repositories you choose. The optional security guidance plugin reviews the code Claude writes as it goes, and Claude Security (beta) finds and suggests fixes for issues in the code you already have.

[Claude's review comment on a pull request, flagging a bug on the line that causes it](https://assets.claude.ai/brand/artifacts/claude-code-for-enterprise/code-review-pull-request.html)

## Do more with Claude Code for Enterprise

| Plan | For | Price | Billing |
| --- | --- | --- | --- |
| Team | Claude Code is included with Team plan. Includes self-serve seat management and additional usage at standard API rates. | From $20 | Per seat / month, billed annually |
| Enterprise | Enterprise includes everything in the Team plan, plus advanced security, data, and user management. |  |  |

### Team

- Claude Code with Code Review, scheduled tasks (beta), and contribution metrics (beta)
- Claude Cowork, Artifacts, and more
- Claude Tag, Microsoft 365, and enterprise search
- SSO, central billing, and admin controls
- Mixed seat types and up to $500 a month in pooled API credits

### Enterprise

All Team plan features, plus:

- Claude Security for managed vulnerability scanning (beta)
- Group spend limits and role-based permissions
- SCIM, audit logs, and the Compliance API
- Custom data retention controls
- Network-level access control and IP allowlisting

[Usage limits](../../help/usage-limits/usage-limit-best-practices.md) apply. Prices shown don’t include applicable tax. Price and plans are subject to change at Anthropic's discretion.

## Trusted by engineering teams at leading global organizations

Salesforce, PayPal, Uber, Palo Alto Networks, Travelers, Stripe, Accenture, Epic, Spotify, Shopify, Databricks, PWC, Figma, Block, Zendesk, Twilio, Wiz, Rakuten, Ramp, Brex, Asana, Intercom, Plaid, Pagerduty, StubHub

**Already using Amazon Bedrock, Google Vertex AI, or Microsoft Foundry?**

[Read API docs](../../claude-code/third-party-integrations.md)

## FAQ

### Is Claude Code for enterprise secure?

Your admins set permissions, sandboxing, and deny rules through managed settings, and managed rules take precedence over the ones developers add. Claude is trained to resist hidden instructions and decline destructive actions. We post service incidents on our status page and share the methods behind our safeguards. Local sessions run on your machine and call the model API directly. Cloud sessions run in isolated virtual machines.

### How does Claude Code integrate with our existing security infrastructure?

Claude Code deploys through Amazon Bedrock, Gemini Enterprise Agent Platform, or Microsoft Foundry, integrating with your existing IAM configurations, plus CloudTrail logging on AWS. You can export usage and activity to your observability stack with OpenTelemetry, and on Claude Enterprise the Compliance API lets security teams pull Claude Code session records from the CLI and desktop app for audits and eDiscovery.

### Can we enforce organization-wide coding standards?

Yes. Deploy CLAUDE.md files to system directories for company-wide standards, or create repository-specific files for project architecture and contribution guidelines. Claude Code references these automatically.

### What Claude Code features are included in an enterprise plan?

Everything in Team, plus advanced security, data, and user management, including: SCIM, role-based permissions, custom data retention, and IP allowlisting.

### What’s included in enterprise support?

Support options vary by agreement. Contact sales for details.

### What are the deployment options?

Deploy through Anthropic Cloud (SaaS), Amazon Bedrock, Gemini Enterprise Agent Platform, and Microsoft Foundry. VPC isolation and private endpoints may be available through your cloud provider.

- Cred: **2x** faster execution speed for delivering features and fixes

- Rakuten: **99.9%** accuracy on complex code modifications

## Get the technical rundown

- [Claude Code security](../../claude-code/security.md) (Developer docs)
- [Zero Trust for AI agents](../../blog/2026/zero-trust-for-ai-agents.md) (Guide)
- [Claude Enterprise administrator guide](../../academy/tutorials/claude-enterprise-administrator-guide.md) (Guide)
- [The AI-native SDLC playbook](../../blog/2026/the-ai-native-sdlc-playbook.md) (Playbook)
- [Common workflows](../../claude-code/common-workflows.md) (Developer docs)
- [How Anthropic teams use Claude Code](../../papers/guides/how-teams-use-claude-code.md) (Case study)
