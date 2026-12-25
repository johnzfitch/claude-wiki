---
title: "Enterprise deployment overview"
source_url: https://code.claude.com/docs/en/third-party-integrations
description: "Learn how Claude Code can integrate with various third-party services and infrastructure to meet enterprise deployment requirements."
updated: 2026-12-21
---

# Enterprise deployment overview

Organizations can deploy Claude Code through Anthropic directly or through a cloud provider. This page helps you choose the right configuration.

**Deploying Claude Code across your organization?** Talk to sales about enterprise plans, SSO, and centralized billing.

View plans
Contact sales

## Compare deployment options

For most organizations, Claude for Teams or Claude for Enterprise provides the best experience. Team members get access to both Claude Code and Claude on the web with a single subscription, centralized billing, and no infrastructure setup required.

**Claude for Teams** is self-service and includes collaboration features, admin tools, SSO, billing management, and [server-managed settings](server-managed-settings.md) for organization-wide Claude Code configuration. Best for smaller teams that need to get started quickly.

**Claude for Enterprise** adds domain capture, role-based permissions, and compliance API access. Best for larger organizations with security and compliance requirements.

Learn more about [Team plans](../help/plans-team/what-is-the-team-plan.md) and [Enterprise plans](../help/plans-team/what-is-the-enterprise-plan.md).

The deployment options compared below cover where model inference runs. To run Claude Code [cloud sessions](claude-code-on-the-web.md) on compute your organization operates, see [self-hosted environments](self-hosted-environments.md).

If your organization has specific infrastructure requirements, compare the options below:

| Feature | Claude for Teams/Enterprise | Anthropic Console | Amazon Bedrock | Claude Platform on AWS | Google Cloud's Agent Platform, formerly Vertex AI | Microsoft Foundry |
| --- | --- | --- | --- | --- | --- | --- |
| Best for | Most organizations (recommended) | Individual developers | AWS-native deployments | AWS Marketplace billing with Claude API features | GCP-native deployments | Azure-native deployments |
| Billing | **Teams:** per-seat subscription with PAYG available, see [pricing](../product/pricing.md#team--enterprise)\ **Enterprise:** [Contact Sales](https://claude.com/contact-sales) | PAYG | PAYG through AWS | PAYG through AWS Marketplace | PAYG through GCP | PAYG through Azure |
| Regions | Supported [countries](../company/legal/supported-regions.md) | Supported [countries](../company/legal/supported-regions.md) | Multiple AWS [regions](https://docs.aws.amazon.com/bedrock/latest/userguide/models-regions.html) | Multiple AWS regions | Multiple GCP [regions](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/locations) | Multiple Azure [regions](https://azure.microsoft.com/en-us/explore/global-infrastructure/products-by-region/) |
| Prompt caching | Enabled by default | Enabled by default | Enabled by default | Enabled by default | Enabled by default | Enabled by default |
| Authentication | claude.ai SSO or email | API key or a [Console sign-in without one](authentication.md#sign-in-without-an-api-key) | API key or AWS credentials | API key or AWS credentials | GCP credentials | API key or Microsoft Entra ID |
| Cost tracking | Usage dashboard | Usage dashboard | AWS Cost Explorer | AWS Cost Explorer | GCP Billing | Azure Cost Management |
| Includes Claude on web | Yes | No | No | No | No | No |
| Enterprise features | Team management, SSO, usage monitoring | None | IAM policies, CloudTrail | IAM policies, CloudTrail | IAM roles, Cloud Audit Logs | RBAC policies, Azure Monitor |

For a feature-by-feature breakdown of what's available on each option, see [Feature availability](feature-availability.md).

Select a deployment option to view setup instructions:

* [Claude for Teams or Enterprise](authentication.md#claude-for-teams-or-enterprise)
* [Anthropic Console](authentication.md#claude-console-authentication)
* [Claude apps gateway](claude-apps-gateway.md), a self-hosted gateway that adds IdP sign-in in front of your cloud provider or the Anthropic API
* [Amazon Bedrock](amazon-bedrock.md)
* [Claude Platform on AWS](claude-platform-on-aws.md)
* [Claude Models on Google Cloud (Anthropic managed)](google-cloud-anthropic-managed.md)
* [Google Cloud's Agent Platform](google-vertex-ai.md)
* [Microsoft Foundry](microsoft-foundry.md)

For Amazon Bedrock and Google Vertex AI, you can also run `claude` and select **3rd-party platform** at the login prompt to launch an interactive setup wizard.

## Configure proxies and gateways

You may need to configure a corporate proxy or LLM gateway if your organization has specific network or management requirements. These are different configurations that can be used together:

* **Corporate proxy**: Routes traffic through an HTTP/HTTPS proxy. Use this if your organization requires all outbound traffic to pass through a proxy server for security monitoring, compliance, or network policy enforcement. Configure with the `HTTPS_PROXY` or `HTTP_PROXY` environment variables. Learn more in [Enterprise network configuration](network-config.md).
* **LLM Gateway**: A service that sits between Claude Code and the cloud provider to handle authentication and routing. Use this if you need centralized usage tracking across teams, custom rate limiting or budgets, or centralized authentication management. Configure with the `ANTHROPIC_BASE_URL`, `ANTHROPIC_BEDROCK_BASE_URL`, `ANTHROPIC_AWS_BASE_URL`, `ANTHROPIC_VERTEX_BASE_URL`, or `ANTHROPIC_FOUNDRY_BASE_URL` environment variables. Learn more in [LLM gateways](llm-gateway.md).

For the per-provider environment variables that route Amazon Bedrock, Microsoft Foundry, or Google Cloud's Agent Platform through an LLM gateway, see [route to a cloud provider through a gateway](llm-gateway-connect.md#route-to-a-cloud-provider-through-a-gateway). Run `/status` in Claude Code to verify which provider, base URL, and proxy a session is using.

If your organization uses [customer-managed encryption keys](../api-guides/manage-claude/cmek.md) (CMEK) and routes Claude Code through an LLM gateway or a custom `ANTHROPIC_BASE_URL`, CMEK doesn't apply to Claude Code's operational telemetry on those sessions. To turn telemetry off for every developer, deliver `DISABLE_TELEMETRY` through managed settings as shown in [Turn telemetry off for your organization](managed-settings.md#turn-telemetry-off-for-your-organization).

## Best practices for organizations

### Invest in documentation and memory

Invest in documentation so that Claude Code understands your codebase. Organizations can deploy CLAUDE.md files at multiple levels. See [where CLAUDE.md files can live](memory.md#choose-where-to-put-claudemd-files) and [how to deploy an organization-wide CLAUDE.md](memory.md#deploy-organization-wide-claudemd).

### Simplify deployment

If you have a custom development environment, creating a "one click" way to install Claude Code is key to growing adoption across an organization.

### Start with guided usage

Encourage new users to try Claude Code for codebase Q&A, or on smaller bug fixes or feature requests. Ask Claude Code to make a plan. Check Claude's suggestions and give feedback if it's off-track. Over time, as users understand this new paradigm better, then they'll be more effective at letting Claude Code run more agentically.

### Pin model versions for cloud providers

If you deploy through [Amazon Bedrock](amazon-bedrock.md), [Google Cloud's Agent Platform](google-vertex-ai.md), [Microsoft Foundry](microsoft-foundry.md), or [Claude Platform on AWS](claude-platform-on-aws.md), pin specific model versions using `ANTHROPIC_DEFAULT_FABLE_MODEL`, `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`, and `ANTHROPIC_DEFAULT_HAIKU_MODEL`. Without pinning, model aliases resolve to Claude Code's built-in default for that provider, which can lag the newest release and may not yet be enabled in your account. Pinning lets you control when your users move to a new model. See [Model configuration](model-config.md#pin-models-for-third-party-deployments) for what each provider does when the default is unavailable.

### Configure security policies

Security teams can configure managed permissions for what Claude Code is and is not allowed to do. [Learn more](security.md).

To limit which of these deployment options a managed machine may use, set [`allowedProviders`](settings-reference.md#allowedproviders) in managed settings. For example, `["bedrock"]` allows Amazon Bedrock and nothing else; a Bedrock fleet that also enables the Mantle endpoint lists `"mantle"` too. The entry says which endpoint variables also need a managed `env` pin. Requires Claude Code v2.1.285 or later.

> [!NOTE]
> With Desktop signed in to claude.ai, a Cowork session [running directly on the user's machine](managed-settings.md#where-and-when-a-policy-applies) counts as [`"anthropic"`](settings-reference.md#allowedproviders). If you omit `"anthropic"` from `allowedProviders` in an MDM policy or managed settings file, that session is refused. If you include it, the list also allows sessions sent to Anthropic directly.

### Use MCP for integrations

MCP is a great way to give Claude Code more information, such as connecting to ticket management systems or error logs. Have one central team configure MCP servers and check a `.mcp.json` configuration into the codebase so that all users benefit. [Learn more](mcp.md).

## Next steps

Once you've chosen a deployment option and configured access for your team:

1. **Roll out to your team**: Share installation instructions and have team members [install Claude Code](setup.md) and authenticate with their credentials.
2. **Set up shared configuration**: Create a [CLAUDE.md file](memory.md) in your repositories to help Claude Code understand your codebase and coding standards.
3. **Configure permissions**: Review [security settings](security.md) to define what Claude Code can and cannot do in your environment.
