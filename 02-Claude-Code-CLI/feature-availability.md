---
title: "Feature availability - Claude Code Docs"
source_url: "https://code.claude.com/docs/en/feature-availability"
category: "02-Claude-Code-CLI"
fetched_at: "2026-12-22T06:26:35Z"
last_modified: "Tue, 22 Dec 2026 06:21:31 GMT"
tags: ["claude-code"]
---

## On this page

Back to top

- [Availability by model provider](#availability-by-model-provider)
  - [Features available on every provider](#features-available-on-every-provider)
  - [Features that require a Claude subscription](#features-that-require-a-claude-subscription)
  - [CLI capabilities that vary by provider](#cli-capabilities-that-vary-by-provider)
  - [Admin and analytics](#admin-and-analytics)
  - [Summary by provider](#summary-by-provider)
- [Availability by subscription plan](#availability-by-subscription-plan)
  - [Ultra plan](#ultra-plan)
- [Model availability](#model-availability)
- [Related resources](#related-resources)

Deployment

# Feature availability

Copy pageCopy page

Compare which Claude Code features work on each Anthropic subscription plan, the Anthropic Console, and cloud providers such as Amazon Bedrock and Google Cloud.

Copy pageCopy page

The Claude Code CLI works on every provider. For setup instructions per provider, see the [Enterprise deployment overview](third-party-integrations.md). To skip straight to what is missing on your provider, see the [summary by provider](#summary-by-provider) tabs. In the tables below, ✓ means available, ✗ means not available, and “See note” links to a footnote for partial support. A qualifier after ✓ narrows availability to that subset, and “Admin-enabled” means the feature is off until an organization admin turns it on.

## [](#availability-by-model-provider)Availability by model provider

How you authenticate determines which features Claude Code can reach. For a single list of what is missing on your provider, see the [summary by provider](#summary-by-provider) tabs. To find your column in the tables:

- **Claude subscription**: you sign in with a claude.ai account on the Pro, Max, Ultra, Team, or Enterprise plan
- **Anthropic Console**: you authenticate with an Anthropic API key or by [signing in to a Console account without one](authentication.md#sign-in-without-an-api-key)
- **Amazon Bedrock**: you use Claude models from the Amazon Bedrock model catalog and set `CLAUDE_CODE_USE_BEDROCK`. The [Mantle endpoint](amazon-bedrock.md#use-the-mantle-endpoint) (`CLAUDE_CODE_USE_MANTLE`) is covered by this column
- **Claude Platform on AWS**: you bought Claude through AWS Marketplace but call the Anthropic API, and set `CLAUDE_CODE_USE_ANTHROPIC_AWS`
- **Google Cloud (Anthropic managed)**: you use [Claude Models on Google Cloud (Anthropic managed)](claude-models-on-google-cloud-anthropic-managed.md) and set `CLAUDE_CODE_USE_ANTHROPIC_GOOGLE_CLOUD`. You reach the Anthropic-operated Claude API through your Google Cloud project. To tell the two Google Cloud offerings apart, see [Which offering are you using?](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-overview.md#which-offering-are-you-using)
- **Google Cloud (Google managed)**: Google-operated as part of Google Cloud’s Agent Platform, formerly Vertex AI; you set `CLAUDE_CODE_USE_VERTEX` and use Claude Models on Google Cloud (Google managed)
- **Microsoft Foundry**: Anthropic-operated; you set `CLAUDE_CODE_USE_FOUNDRY`

### [](#features-available-on-every-provider)Features available on every provider

These work on every provider:

- [CLI](../01-Getting-Started/quickstart.md) and [Agent SDK](../05-Agent-SDK/agent-sdk-overview.md)
- [VS Code](../03-IDE-Integrations/vs-code.md) and [JetBrains](../03-IDE-Integrations/jetbrains.md) extensions
- [Subagents](../09-Agents-Patterns/sub-agents.md), [hooks](../07-Hooks/hooks-guide.md), [commands](commands.md), and [skills](../08-Plugins-Skills/skills.md)
- [CLAUDE.md memory](memory.md), [plugins](../08-Plugins-Skills/plugins.md), and [MCP servers](../06-MCP-Tools/General/mcp.md)
- [Checkpoints](checkpointing.md), [sandboxing](sandboxing.md), and [Workflows](workflows.md)
- [OpenTelemetry metrics](../13-Enterprise-Admin/monitoring-usage.md) and the [managed settings file](../13-Enterprise-Admin/managed-settings.md#delivery-mechanisms)

These have provider-specific differences:

- **MCP servers**: [connectors from claude.ai](../06-MCP-Tools/General/mcp.md#use-mcp-servers-from-claude-ai) load only when your claude.ai subscription is the active authentication method. [Tool search](../06-MCP-Tools/General/mcp.md#configure-tool-search) isn’t supported on Microsoft Foundry [deployments hosted on Azure](../04-API-Reference/Guides/build-with-claude-claude-in-microsoft-foundry.md#hosting-options). On Google Cloud (Google managed), tool search isn’t supported on models earlier than Claude Opus 4.5, Claude Sonnet 4.5, and Claude Haiku 4.5
- **Subagents**: when the parent conversation runs Fable, the built-in [Explore subagent](../09-Agents-Patterns/sub-agents.md#built-in-subagents) runs on Opus with a Claude subscription, an Anthropic Console account, or an [LLM gateway](../13-Enterprise-Admin/llm-gateway.md) reached through `ANTHROPIC_BASE_URL`. On other providers, including Claude Platform on AWS, it runs on Fable
- **[Commands](commands.md#all-commands)**:
  - `/design-sync` and `/import` with its `claude import` subcommand form are unavailable on cloud providers and through a [Claude apps gateway](../13-Enterprise-Admin/claude-apps-gateway.md#availability-and-limitations)
  - `/voice` requires a claude.ai account
  - `/list-agents` and its alias `/peers` are available only in sessions where [cross-session messaging is enabled](cross-session-messaging.md#availability)

### [](#features-that-require-a-claude-subscription)Features that require a Claude subscription

These require signing in with a claude.ai account and are not reachable with an Anthropic Console API key or from a third-party provider:

- [Cloud sessions](claude-code-on-the-web.md) and Claude Code on mobile
- [Claude Code Desktop](../16-Mobile-Desktop/desktop.md)
- [Cloud scheduled tasks](code-claude-com-web-scheduled-tasks.md) (`/schedule`)
- [Ultrareview](ultrareview.md)
- [Code Review](code-review.md): Team and Enterprise plans
- [PR Steward](pr-steward.md): Team and Enterprise plans
- [Claude Approvals](approvals.md): Team and Enterprise plans
- [Remote Control](remote-control.md)
- [MCP events](../06-MCP-Tools/General/mcp.md#mcp-events)
- [Chrome extension](../03-IDE-Integrations/chrome.md)
- [Computer use](computer-use.md)
- [Artifacts](artifacts.md): Pro, Max, Ultra, Team, and Enterprise plans
- [Voice dictation](voice-dictation.md)
- The [`/access` command](commands.md#all-commands)
- The [`/eval-builder` command](eval-builder.md)

Desktop is the partial exception: [gateway routing can be configured in the app or by an administrator](../13-Enterprise-Admin/llm-gateway-connect.md#desktop-app). [Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/overview) also runs the Code tab on [its supported cloud providers](https://claude.com/docs/third-party/claude-desktop/configuration#inferenceprovider) or a self-hosted LLM gateway. It also runs the Code tab on the [Claude API](https://claude.com/docs/third-party/claude-desktop/claude-api) with an Anthropic Console API key. For per-plan availability of these features, see [Availability by subscription plan](#availability-by-subscription-plan).

### [](#cli-capabilities-that-vary-by-provider)CLI capabilities that vary by provider

These features work in the local CLI but depend on a server-side capability that not every provider exposes.

| Feature | Claude subscription | Anthropic Console | Amazon Bedrock | Claude Platform on AWS | Google Cloud (Anthropic managed) | Google Cloud (Google managed) | Microsoft Foundry |
|----|----|----|----|----|----|----|----|
| [Web search](tools-reference.md#websearch-tool-behavior) | ✓ | ✓ | ✗ | ✓ | ✓ | See note ^([1](#fn1)) | ✓ |
| [Fast mode](fast-mode.md) | ✓ ([Owner-enabled](fast-mode.md#enable-fast-mode-for-your-organization) on Team and Enterprise) | ✓ (Opus 5 needs provisioning) | ✗ | ✗ | ✓ ([With conditions](fast-mode.md#use-fast-mode-on-claude-models-on-google-cloud-anthropic-managed)) | ✓ ([With conditions](fast-mode.md#use-fast-mode-on-agent-platform)) | ✗ |
| [Auto mode](auto-mode-config.md) | ✓ | ✓ | ✓ ^([2](#fn2)) | ✓ | ✓ | ✓ ^([2](#fn2)) | ✓ ^([2](#fn2)) |
| [Advisor](advisor.md) (deprecated): turns off starting in January 2027 | ✓ | ✓ | ✗ | ✓ (Claude Code v2.1.300 or later) | ✓ (Claude Code v2.1.300 or later) | ✗ | ✗ |
| [Code Mode](code-mode.md) | ✓ (experimental, [requirements apply](code-mode.md#requirements)) | ✓ (experimental, [requirements apply](code-mode.md#requirements)) | ✓ (experimental, [requirements apply](code-mode.md#requirements)) | ✓ (experimental, [requirements apply](code-mode.md#requirements)) | ✓ (experimental, [requirements apply](code-mode.md#requirements)) | ✓ (experimental, [requirements apply](code-mode.md#requirements)) | ✓ (experimental, [requirements apply](code-mode.md#requirements)) |
| [Cross-session messaging](cross-session-messaging.md) | ✓ ^([5](#fn5)) | ✓ (same machine) ^([5](#fn5)) | ✓ (same machine) ^([5](#fn5)) | ✓ (same machine) ^([5](#fn5)) | ✓ (same machine) ^([5](#fn5)) | ✓ (same machine) ^([5](#fn5)) | ✓ (same machine) ^([5](#fn5)) |
| [Channels](channels.md) | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| [GitHub Actions](github-actions.md) | ✓ | ✓ | ✓ | ✗ | ✗ | ✓ | ✓ |
| [GitLab CI/CD](gitlab-ci-cd.md) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

### [](#admin-and-analytics)Admin and analytics

Organization-level controls and usage visibility.

| Feature | Claude subscription | Anthropic Console | Amazon Bedrock | Claude Platform on AWS | Google Cloud (Anthropic managed) | Google Cloud (Google managed) | Microsoft Foundry |
|----|----|----|----|----|----|----|----|
| [Analytics dashboard and API](../13-Enterprise-Admin/analytics.md) | ✓ (dashboard: Team and Enterprise; API: Enterprise) | ✓ ^([4](#fn4)) | ✗ | ✗ | ✗ | ✗ | ✗ |
| [Server-managed settings](../13-Enterprise-Admin/server-managed-settings.md) | ✓ (Team and Enterprise) | See [Platform availability](../13-Enterprise-Admin/server-managed-settings.md#platform-availability) | ✗ | ✗ | ✗ | ✗ | ✗ |
| [Zero Data Retention](zero-data-retention.md) | ✓ (qualified Enterprise accounts) | ✓ (qualified accounts) | See note ^([3](#fn3)) | ✓ (qualified accounts) | ✓ (on request) | See note ^([3](#fn3)) | See note ^([3](#fn3)) |

¹ On Google Cloud (Google managed), web search is available for Opus 4, Sonnet 4, Haiku 4.5, and later models.  
² On Amazon Bedrock, Google Cloud (Google managed), and Microsoft Foundry, auto mode with Opus 4.6 or Sonnet 4.6 requires Claude Code v2.1.328 or later. With Haiku 5.5, it requires v2.1.293 or later. See [Auto mode on Bedrock, Agent Platform, or Foundry](permission-modes.md#enable-auto-mode-on-bedrock-agent-platform-or-foundry) for the supported models.  
³ Subject to your agreement with the cloud provider.  
⁴ Dashboard and API only. [Contribution metrics](../13-Enterprise-Admin/analytics.md#enable-contribution-metrics) requires a claude.ai Team or Enterprise organization.  
⁵ Requires Claude Code v2.1.224 or later on macOS and Linux, including Linux inside WSL 2. On native Windows, requires Claude Code v2.1.234 or later. With API key authentication, messaging is same-machine only. On Amazon Bedrock, Claude Platform on AWS, Google Cloud (Anthropic managed), Google Cloud (Google managed), and Microsoft Foundry, messaging is same-machine only and requires Claude Code v2.1.248 or later. Claude can find your [cloud sessions](claude-code-on-the-web.md) and your sessions on other machines only from a session that is connected to [Remote Control](remote-control.md). To connect, you need a claude.ai sign-in and the other [Remote Control requirements](remote-control.md#requirements). See [Message sessions on other machines](cross-session-messaging.md#message-sessions-on-other-machines).

If you authenticate through an [LLM gateway](../13-Enterprise-Admin/llm-gateway.md), feature availability matches the underlying provider the gateway forwards to, except for the features Claude Code itself turns off. Whenever `ANTHROPIC_BASE_URL` points at a host other than `api.anthropic.com`, Claude Code turns off features such as [Remote Control](remote-control.md#requirements), whatever the gateway forwards. Some features, such as the [Advisor](advisor.md#requirements), work only if the gateway forwards requests intact.For how the requests Claude Code sends differ between an Amazon Bedrock- or Agent Platform-format gateway, an `ANTHROPIC_BASE_URL` gateway, and a Claude apps gateway sign-in, see [client behavior by connection method](../13-Enterprise-Admin/llm-gateway-protocol.md#how-the-connection-method-changes-client-behavior).

### [](#summary-by-provider)Summary by provider

Each tab lists what is unavailable or partially supported on that provider, with alternatives where one exists. See also the [provider-specific differences](#features-available-on-every-provider). On Amazon Bedrock, Google Cloud (Google managed), Microsoft Foundry, and Claude Platform on AWS, error reporting and telemetry to Anthropic are off by default. See [default behaviors by API provider](../13-Enterprise-Admin/data-usage.md#default-behaviors-by-api-provider) for what traffic still reaches Anthropic and how to opt out.

- Amazon Bedrock

- Claude Platform on AWS

- Google Cloud (Anthropic managed)

- Google Cloud (Google managed)

- Microsoft Foundry

- Anthropic Console

**Not available:** all [features that require a Claude subscription](#features-that-require-a-claude-subscription), plus [web search](tools-reference.md#websearch-tool-behavior), [fast mode](fast-mode.md), [Advisor](advisor.md), [Channels](channels.md), the [analytics dashboard](../13-Enterprise-Admin/analytics.md), [server-managed settings](../13-Enterprise-Admin/server-managed-settings.md), and the [`/design-sync` and `/import` commands](commands.md#all-commands).**Partial support:**

- [Desktop](../16-Mobile-Desktop/desktop.md): only via [Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/overview)
- [Auto mode](permission-modes.md#enable-auto-mode-on-bedrock-agent-platform-or-foundry): Opus 4.6 and Sonnet 4.6 require Claude Code v2.1.328 or later, and Haiku 5.5 requires v2.1.293 or later
- [Cross-session messaging](cross-session-messaging.md): between your sessions on this machine only ^([5](#fn5))
- [Zero Data Retention](zero-data-retention.md): subject to your AWS agreement

**Alternatives:** for scheduling, use [`/loop`](scheduled-tasks.md) instead of `/schedule`. For cloud sessions, use [GitHub Actions](github-actions.md) or [GitLab CI/CD](gitlab-ci-cd.md). For web lookups, use the [WebFetch tool](tools-reference.md#webfetch-tool-behavior) with a specific URL.

**Not available:** all [features that require a Claude subscription](#features-that-require-a-claude-subscription), plus [fast mode](fast-mode.md), [Channels](channels.md), [GitHub Actions](github-actions.md), the [analytics dashboard](../13-Enterprise-Admin/analytics.md), [server-managed settings](../13-Enterprise-Admin/server-managed-settings.md), and the [`/design-sync` and `/import` commands](commands.md#all-commands).**Available here, not on Amazon Bedrock:** [web search](tools-reference.md#websearch-tool-behavior), plus the [Advisor](advisor.md) in Claude Code v2.1.300 or later.**Partial support:**

- [Desktop](../16-Mobile-Desktop/desktop.md): via [Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/configuration#inferenceprovider). Requires Claude Desktop v19.9903.0 or later
- [Cross-session messaging](cross-session-messaging.md): between your sessions on this machine only ^([5](#fn5))

**Alternatives:** for scheduling, use [`/loop`](scheduled-tasks.md) instead of `/schedule`. For cloud sessions, use [GitLab CI/CD](gitlab-ci-cd.md).

**Not available:** all [features that require a Claude subscription](#features-that-require-a-claude-subscription), plus [Channels](channels.md), [GitHub Actions](github-actions.md), the [analytics dashboard](../13-Enterprise-Admin/analytics.md), [server-managed settings](../13-Enterprise-Admin/server-managed-settings.md), and the [`/design-sync` and `/import` commands](commands.md#all-commands).**Available here, not on Google Cloud (Google managed):** the [Advisor](advisor.md) in Claude Code v2.1.300 or later.**Partial support:**

- [Desktop](../16-Mobile-Desktop/desktop.md): via [Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/configuration#inferenceprovider). Requires Claude Desktop v19.9903.0 or later
- [Fast mode](fast-mode.md#use-fast-mode-on-claude-models-on-google-cloud-anthropic-managed): Opus 5.5 and later, and Fable 5.2
- [Cross-session messaging](cross-session-messaging.md): between your sessions on this machine only ^([5](#fn5))
- [Zero Data Retention](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#data-retention): available on request. Contact your Anthropic account representative

**Alternatives:** for scheduling, use [`/loop`](scheduled-tasks.md) instead of `/schedule`.

If you set `CLAUDE_CODE_USE_VERTEX` to use Claude Code with Google Cloud’s Agent Platform, you’re on this provider.**Not available:** all [features that require a Claude subscription](#features-that-require-a-claude-subscription), plus [Advisor](advisor.md), [Channels](channels.md), the [analytics dashboard](../13-Enterprise-Admin/analytics.md), [server-managed settings](../13-Enterprise-Admin/server-managed-settings.md), and the [`/design-sync` and `/import` commands](commands.md#all-commands).**Partial support:**

- [Desktop](../16-Mobile-Desktop/desktop.md): via [Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/overview)
- [Web search](tools-reference.md#websearch-tool-behavior): Opus 4, Sonnet 4, Haiku 4.5, and later models
- [Fast mode](fast-mode.md#use-fast-mode-on-agent-platform): Opus 5.6 and Fable 5.2 in the global region and the US and EU multi-regions, or standard speed if Agent Platform refuses fast mode
- [Auto mode](permission-modes.md#enable-auto-mode-on-bedrock-agent-platform-or-foundry): Opus 4.6 and Sonnet 4.6 require Claude Code v2.1.328 or later, and Haiku 5.5 requires v2.1.293 or later
- [Cross-session messaging](cross-session-messaging.md): between your sessions on this machine only ^([5](#fn5))
- [Zero Data Retention](zero-data-retention.md): subject to your Google Cloud agreement

**Alternatives:** for scheduling, use [`/loop`](scheduled-tasks.md) instead of `/schedule`. For cloud sessions, use [GitHub Actions](github-actions.md) or [GitLab CI/CD](gitlab-ci-cd.md).

**Not available:** all [features that require a Claude subscription](#features-that-require-a-claude-subscription), plus [fast mode](fast-mode.md), [Advisor](advisor.md), [Channels](channels.md), the [analytics dashboard](../13-Enterprise-Admin/analytics.md), [server-managed settings](../13-Enterprise-Admin/server-managed-settings.md), and the [`/design-sync` and `/import` commands](commands.md#all-commands).**Partial support:**

- [Desktop](../16-Mobile-Desktop/desktop.md): only via [Claude Desktop on 3P](https://claude.com/docs/third-party/claude-desktop/overview)
- [Auto mode](permission-modes.md#enable-auto-mode-on-bedrock-agent-platform-or-foundry): Opus 4.6 and Sonnet 4.6 require Claude Code v2.1.328 or later, and Haiku 5.5 requires v2.1.293 or later
- [Cross-session messaging](cross-session-messaging.md): between your sessions on this machine only ^([5](#fn5))
- [Zero Data Retention](zero-data-retention.md): subject to your Azure agreement

**Alternatives:** for scheduling, use [`/loop`](scheduled-tasks.md) instead of `/schedule`. For cloud sessions, use [GitHub Actions](github-actions.md) or [GitLab CI/CD](gitlab-ci-cd.md).

**Not available:** all [features that require a Claude subscription](#features-that-require-a-claude-subscription).Everything in [CLI capabilities that vary by provider](#cli-capabilities-that-vary-by-provider) is available, except that [fast mode](fast-mode.md) with Claude Opus 5 requires [provisioned access](fast-mode.md#enable-fast-mode-for-your-organization). [Server-managed settings](../13-Enterprise-Admin/server-managed-settings.md) that you configure in a claude.ai Team or Enterprise organization don’t reach a session that authenticates with a Console API key. See [Platform availability](../13-Enterprise-Admin/server-managed-settings.md#platform-availability) for how to cover those sessions.**Partial support:**

- [Desktop](../16-Mobile-Desktop/desktop.md): via [Claude Desktop on 3P with the Claude API](https://claude.com/docs/third-party/claude-desktop/claude-api)

## [](#availability-by-subscription-plan)Availability by subscription plan

If you authenticate through a cloud provider or an Anthropic Console API key, this section does not apply to you. When you sign in with a claude.ai account, your plan determines which of the features below are available. In Enterprise organizations with the [HIPAA configuration](hipaa-setup.md) applied, some features in this table are turned off.

| Feature | Pro | Max | Ultra | Team | Enterprise |
|:---|:---|:---|:---|:---|:---|
| [Cloud sessions](claude-code-on-the-web.md) | ✓ | ✓ | ✓ | ✓ | ✓ ^([6](#fn6)) |
| [Cloud scheduled tasks](code-claude-com-web-scheduled-tasks.md) | ✓ | ✓ | ✓ | ✓ | ✓ |
| [`/big-bets`](claude-code-on-the-web.md#big-bets) | ✗ | ✓ | ✓ | [Premium seats](../17-Billing-Plans/what-is-the-team-plan.md) | Owner-enabled ^([6](#fn6)) |
| [Remote Control](remote-control.md) | ✓ | ✓ | ✓ | Owner-enabled | Owner-enabled |
| Voice calls in [Desktop, claude.ai/code](../16-Mobile-Desktop/desktop.md#talk-to-claude-in-a-voice-call), and [mobile cloud sessions](../16-Mobile-Desktop/mobile.md#start-and-monitor-cloud-sessions) | ✓ | ✓ | ✓ | ✓ | ✗ |
| [Channels](channels.md) | ✓ | ✓ | ✓ | Admin-enabled | Admin-enabled |
| [Skills from MCP servers](../06-MCP-Tools/General/mcp.md#requirements-for-skills-from-mcp-servers) | ✓ | ✓ | ✓ | Admin-enabled | Admin-enabled |
| [MCP events](../06-MCP-Tools/General/mcp.md#mcp-events) | ✓ | ✓ | ✓ | ✗ | ✗ |
| Computer use ([CLI](computer-use.md)) | ✓ | ✓ | ✓ | Owner-enabled | Owner-enabled |
| [Code Review](code-review.md) | ✗ | ✗ | ✗ | ✓ | ✓ |
| [PR Steward](pr-steward.md) | ✗ | ✗ | ✗ | ✓ | ✓ |
| [Claude Approvals](approvals.md) | ✗ | ✗ | ✗ | ✓ | ✓ |
| [Artifacts](artifacts.md) | ✓ | ✓ | ✓ | ✓ | ✓ |
| [Analytics dashboard and contribution metrics](../13-Enterprise-Admin/analytics.md) | ✗ | ✗ | ✗ | ✓ | ✓ |
| [Enterprise Analytics API](../13-Enterprise-Admin/analytics.md#access-data-programmatically) | ✗ | ✗ | ✗ | ✗ | ✓ |
| [Server-managed settings](../13-Enterprise-Admin/server-managed-settings.md) | ✗ | ✗ | ✗ | ✓ | ✓ |
| [SSO](../17-Billing-Plans/what-is-the-team-plan.md) | ✗ | ✗ | ✗ | ✓ | ✓ |
| SCIM | ✗ | ✗ | ✗ | ✗ | ✓ |
| [Compliance API](../04-API-Reference/Admin/compliance.md) | ✗ | ✗ | ✗ | ✗ | ✓ |
| [Zero Data Retention](zero-data-retention.md) | ✗ | ✗ | ✗ | ✗ | ✓ ^([7](#fn7)) |

⁶ On Enterprise, requires [a seat that includes Claude Code](https://support.claude.com/en/articles/11845131-use-claude-code-with-your-team-or-enterprise-plan). See [Use Claude Code in the cloud](claude-code-on-the-web.md).  
⁷ Not included in the standard Enterprise plan. Requires separate enablement by Anthropic for qualified accounts. See [Zero Data Retention](zero-data-retention.md). For pricing and the full plan comparison, see [Team plans](../17-Billing-Plans/what-is-the-team-plan.md) and [Enterprise plans](../17-Billing-Plans/what-is-the-enterprise-plan.md).

### [](#ultra-plan)Ultra plan

Ultra is the new name for the Max 20x plan, and Max is the new name for Max 5x. To check which plan you’re on, see your subscription on claude.ai. In Claude Code, Max and Ultra have the same features, listed in the Max and Ultra columns of the [availability table](#availability-by-subscription-plan). For usage limits and pricing, see the [Claude pricing page](../17-Billing-Plans/pricing.md).

## [](#model-availability)Model availability

For which Claude models and context-window sizes are available per provider and region, see [Model configuration](model-config.md) and the [Models overview](../20-Models/about-claude-models-overview.md). Vision, PDF input, and extended thinking are model capabilities rather than Claude Code features and work on every provider that offers the model. [Prompt caching](prompt-caching.md) works the same way on most providers; on Amazon Bedrock, support varies by model.

## [](#related-resources)Related resources

- [Enterprise deployment overview](third-party-integrations.md): compare authentication, billing, and regions across providers
- Provider setup guides: [Amazon Bedrock](amazon-bedrock.md), [Claude Platform on AWS](claude-platform-on-aws.md), [Claude Models on Google Cloud (Anthropic managed)](claude-models-on-google-cloud-anthropic-managed.md), [Google Cloud’s Agent Platform](google-vertex-ai.md), [Microsoft Foundry](microsoft-foundry.md)
- [Platforms and integrations](platforms.md): where Claude Code runs, including the CLI, Desktop, IDE extensions, web, mobile, and CI/CD


Overview


Amazon Bedrock
