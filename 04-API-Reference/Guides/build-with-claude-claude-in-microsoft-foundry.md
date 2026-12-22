---
title: "Claude in Microsoft Foundry - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-22T06:27:56Z"
tags: ["api", "authentication", "billing", "sdk"]
---

# Claude in Microsoft Foundry

Access Claude models through Microsoft Foundry with Azure-native endpoints and authentication.

This guide shows you how to set up Claude in Microsoft Foundry and make API calls to it. You can use one of Anthropic’s client SDKs or direct HTTP requests. When you access Claude in Microsoft Foundry, you pay for Claude usage through the Azure Marketplace. [API model IDs and deployments](#api-model-ids-and-deployments) lists the available models. Features such as the [1M-token context window](build-with-claude-context-windows.md) are also available. You manage costs through your Azure subscription.

Claude is available in Global Standard and US Data Zone Standard deployment types in Foundry resources, billed in Claude Consumption Units through the Azure Marketplace. Visit [Claude in Microsoft Foundry pricing](../../17-Billing-Plans/about-claude-pricing.md#claude-in-microsoft-foundry-pricing) for details.

## Hosting options

Claude models in Microsoft Foundry are available in two hosting options. You choose the hosting option when you configure the deployment.

|  | Hosted on Azure | Hosted on Anthropic |
|:---|:---|:---|
| Where inference runs | Anthropic-operated service running on Azure infrastructure | Anthropic-operated service running on Anthropic infrastructure |
| Model availability | [Some Opus, Sonnet, and Haiku models](#api-model-ids-and-deployments) | [All Claude models available on Microsoft Foundry](#api-model-ids-and-deployments) |
| Deployment types | Global Standard, US Data Zone Standard | Global Standard |
| Recommended for | Most workloads | Workloads that need [models hosted only on Anthropic](#api-model-ids-and-deployments) or [features available only when hosted on Anthropic](#additional-features-not-supported-when-hosted-on-azure) |

For deployments hosted on Azure, Anthropic processes prompts and completions on Azure infrastructure and stores retained content there. Retained content includes content flagged by Anthropic’s safety systems for Anthropic to review. Operational data that contains no prompts or completions is stored on Anthropic’s systems outside Azure. Examples include safety classifier scores, identifiers, and usage and billing data.



Anthropic acts as an independent processor for Microsoft. Customers using Claude through Microsoft Foundry are subject to Anthropic’s [data use terms](https://www.anthropic.com/legal). Anthropic provides its safety and data commitments.

If you have data retention or HIPAA requirements, see [Data handling on Claude in Microsoft Foundry](../Other/manage-claude-microsoft-foundry-data-handling.md) before you send data.

## Prerequisites

Before you start, ensure you have:

- An active Azure subscription
- Access to the [Foundry portal](https://ai.azure.com/)
- An Azure role-based access control (RBAC) role, such as **Foundry User** or **Cognitive Services User**, for the Foundry resource that you create in [Provisioning](#provisioning)
- Optional: the [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) to get [Microsoft Entra ID](#microsoft-entra-authentication) tokens with `az account get-access-token`

## Install an SDK

Anthropic’s [client SDKs](../Other/cli-sdks-libraries-overview.md) support Foundry through a platform-specific package or client class. The examples on this page also show requests with cURL and the `ant` CLI. To set up the CLI, see [CLI quickstart](../Other/cli-sdks-libraries-cli-quickstart.md).

PythonPython

TypeScriptTypeScript

C#C#

GoGo

JavaJava

PHPPHP

RubyRuby

RustRust

Python

```python
pip install -U "anthropic"

# For Entra ID authentication, also install the Azure Identity library
pip install azure-identity
```



## Provisioning

Foundry uses a two-level hierarchy: **resources** contain your security and billing configuration, whereas **deployments** are the model instances you call through the API. You’ll first create a Foundry resource, then create one or more Claude deployments within it.

### Provisioning Foundry resources

To provision your resource:

1.  Navigate to the [Foundry portal](https://ai.azure.com/).
2.  Create or select a Foundry resource in an [Azure region where your model is available](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-claude). You can follow Microsoft’s [instructions for creating a Foundry resource](https://learn.microsoft.com/en-us/azure/ai-services/multi-service-resource?pivots=azportal) or [create a Foundry project](https://learn.microsoft.com/en-us/azure/foundry/how-to/create-projects), which creates a resource for you.
3.  Note your resource name, which is `{resource}` in API endpoints such as `https://{resource}.services.ai.azure.com/anthropic/v1/*`.

To restrict network access, you can [add your resource to a private network](https://learn.microsoft.com/en-us/azure/foundry/how-to/configure-private-link) (Azure Virtual Network).

### Creating Foundry deployments

After creating your resource, deploy a Claude model to make it available for API calls.

Before you deploy Claude Opus 5.6, check its [data retention requirement](#models-that-require-data-retention). That model is [hosted on Anthropic](#hosting-options) only. If you need Azure hosting or a US Data Zone deployment, choose a [model hosted on Azure](#api-model-ids-and-deployments).

To deploy a model in the new Foundry portal (the **New Foundry** toggle is on), follow these steps:

1.  Sign in to the Foundry portal. From the portal homepage, select **Discover** in the upper-right navigation, then **Models** in the left pane to open the model catalog.
2.  Search for and select a Claude model (for example, `claude-opus-5-6`). Each model appears once in the catalog regardless of how many hosting options it supports.
3.  On the model card, select **Deploy**, then **Custom settings** to open the deployment settings pane. If you select **Default settings** instead, the deployment is automatically configured as Hosted on Azure for models available in both hosting options.
4.  On your first Claude deployment, review the Azure Marketplace terms, select an industry, and select **Agree and Proceed** to accept the terms and subscribe to the Azure Marketplace offer.
5.  Configure the deployment:
    - **Deployment name:** Defaults to the model ID, but you can customize it (for example, `my-claude-deployment`). The deployment name cannot be changed after creation.
    - **Model version:** This setting determines the [hosting option](#hosting-options). Expand **Model version settings**, open the **Model version** dropdown menu, and select the version labeled with the hosting option that you want.
    - **Region scope:** Select **Global**, or **Data Zone** if the deployment is hosted on Azure. **Data Zone** creates a US Data Zone Standard deployment, which keeps inference within the United States. For pricing, see [Inference geography](../../17-Billing-Plans/about-claude-pricing.md#foundry-inference-geography).
6.  Select **Deploy** and wait for provisioning to complete.
7.  Once deployed, select **Build** in the upper-right navigation, then **Models** in the left pane, and open your deployment. The **Details** tab shows the **Target URI** (your endpoint URL) and **Key** (your API key).

If the **New Foundry** toggle is off, you are in the classic portal layout. There, open **Model catalog** in the left pane to find and deploy a model, and open **Models + endpoints** (under **My assets**) to view your deployments and their endpoint details.



The deployment name you choose becomes the value you pass in the `model` parameter of your API requests. You can create multiple deployments of the same model with different names to manage separate configurations or rate limits.

## Authentication

Claude in Microsoft Foundry supports two authentication methods: API keys and Entra ID tokens. Both methods use endpoints in the format `https://{resource}.services.ai.azure.com/anthropic/v1/*`. For [Claude Mythos models](#api-model-ids-and-deployments), use [Entra ID tokens](#microsoft-entra-authentication).

### API key authentication

After provisioning your Foundry Claude resource, you can obtain an API key from the Foundry portal:

1.  In the Foundry portal, select **Build** in the upper-right navigation, then **Models** in the left pane.
2.  Open your Claude deployment and select the **Details** tab.
3.  Copy the **Key** value (and note the **Target URI** for your endpoint).
4.  Use either the `api-key` or `x-api-key` header in your requests, or provide it to the SDK.

The SDK’s Foundry client requires an API key and either a resource name or base URL, and automatically reads them from the following environment variables if they are defined:

- `ANTHROPIC_FOUNDRY_API_KEY` - Your API key
- `ANTHROPIC_FOUNDRY_RESOURCE` - Your resource name (for example, `example-resource`)
- `ANTHROPIC_FOUNDRY_BASE_URL` - Alternative to resource name in every SDK except C#: the full base URL (for example, `https://example-resource.services.ai.azure.com/anthropic/`)



The `resource` and `base_url` parameters are mutually exclusive. Provide either the resource name (which the SDK uses to construct the URL as `https://{resource}.services.ai.azure.com/anthropic/`) or the full base URL directly.

The following example authenticates with an API key. Replace any `{resource}` or `example-resource` with your resource name. If you chose a custom deployment name, use it in place of the model ID.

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
import os
from anthropic import AnthropicFoundry

client = AnthropicFoundry(
    api_key=os.environ.get("ANTHROPIC_FOUNDRY_API_KEY"),
    resource="example-resource",  # your resource name
)

message = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello!"}],
)
print(message.content)
```



Keep your API keys secure. Never commit them to version control or share them publicly. Anyone with access to your API key can make requests to Claude through your Foundry resource.

### Microsoft Entra authentication

Entra ID authentication lets you manage access with Azure RBAC, integrate with your organization’s identity management, and avoid handling API keys manually. To use Entra ID tokens:

1.  Enable [Microsoft Entra ID authentication](https://learn.microsoft.com/en-us/azure/ai-foundry/model-inference/how-to/configure-entra-id) for your Foundry resource.
2.  Obtain an access token from Entra ID.
3.  Use the token in the `Authorization: Bearer {TOKEN}` header.

The following example authenticates with an Entra ID token. Replace any `{resource}` or `example-resource` with your resource name. If you chose a custom deployment name, use it in place of the model ID.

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
from anthropic import AnthropicFoundry
from azure.identity import DefaultAzureCredential, get_bearer_token_provider

# Get Microsoft Entra ID token using token provider pattern
token_provider = get_bearer_token_provider(
    DefaultAzureCredential(), "https://ai.azure.com/.default"
)

# Create client with Entra ID authentication
client = AnthropicFoundry(
    resource="example-resource",  # your resource name
    azure_ad_token_provider=token_provider,  # Use token provider for Entra ID auth
)

# Make request
message = client.messages.create(
    model="claude-opus-5-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello!"}],
)
print(message.content)
```

## Correlation request IDs

Foundry includes request identifiers in HTTP response headers for debugging and tracing. When contacting support, provide both the `request-id` and `apim-request-id` (Azure API Management) values to help teams quickly locate and investigate your request across both Anthropic and Azure systems.

## Feature support

Claude in Microsoft Foundry supports most Claude features. [Features overview](build-with-claude-overview.md) lists Claude’s features, and the **Availability** section of a feature’s page shows whether Foundry supports it and with which hosting option.

### Context window

On Microsoft Foundry, all [available models](#api-model-ids-and-deployments) have a [1M-token context window](build-with-claude-context-windows.md) except the models in the following list. These models have a 200k-token context window:

- Claude Opus 4.5 (deprecated)
- Claude Haiku 4.5

### Claude features not supported for Claude in Microsoft Foundry

- Admin API
- Advisor tool
- Claude Managed Agents
- Compliance API
- Models API
- Message Batches API
- Server-side fallback (the [`fallbacks` parameter](build-with-claude-refusals-and-fallback-server-side-fallback.md); use the [client-side fallback](build-with-claude-refusals-and-fallback-client-side-fallback.md) pattern instead)
- [Signing in with Claude](../Other/manage-claude-oauth-apps-sign-in-with-claude.md) (create your app in an organization on the first-party Claude API instead)
- User profile endpoints (`/v1/user_profiles`; [create profiles on the Claude API](../Other/manage-claude-user-profiles.md#before-you-begin) instead)

### Additional features not supported when hosted on Azure

The following features are available for deployments hosted on Anthropic but are not supported for deployments hosted on Azure:

- [Code execution](../Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md)
- [Web search](../Agents-Tools/agents-and-tools-tool-use-web-search-tool.md) and [web fetch](../Agents-Tools/agents-and-tools-tool-use-web-fetch-tool.md) tool versions later than `web_search_20250305` and `web_fetch_20250910`. Deployments hosted on Azure support only these basic versions, so dynamic filtering, response inclusion, and cache bypass are not available.
- [Agent Skills](../Agents-Tools/agents-and-tools-agent-skills-overview.md)
- [Programmatic tool calling](../Agents-Tools/agents-and-tools-tool-use-programmatic-tool-calling.md)
- [Files API](build-with-claude-files.md)

Requests that use these features against a deployment hosted on Azure return a `400 Bad Request` error by design. Claude Code detects deployments hosted on Azure and automatically adapts its feature set.

Deployments hosted on Azure also replace [images from MCP tools](../Agents-Tools/agents-and-tools-mcp-connector.md#mcp-tool-images) with text, without an error.

## Legacy zero data retention and HIPAA readiness

You can request two data handling arrangements:

- **[Legacy zero data retention (Legacy ZDR)](../Other/manage-claude-microsoft-foundry-data-handling.md#legacy-zero-data-retention):** Available to eligible customers, on request and subject to Anthropic’s approval.
- **[HIPAA readiness](../Other/manage-claude-microsoft-foundry-data-handling.md#hipaa-readiness):** Use this arrangement if your organization handles protected health information (PHI). Claude in Microsoft Foundry is an eligible service if you meet the requirements.

For the requirements and whom to ask, see [Data handling on Claude in Microsoft Foundry](../Other/manage-claude-microsoft-foundry-data-handling.md).

### Models that require data retention

[Covered Models](../Other/manage-claude-api-and-data-retention.md#model-specific-data-retention-requirements), including Claude Opus 5.6, require 30-day data retention unless you qualify to use them with zero data retention. If you need zero data retention, ask your account team whether you qualify.

To use these models from an Azure subscription that has Legacy ZDR, see [Legacy zero data retention on Foundry](../Other/manage-claude-microsoft-foundry-data-handling.md#legacy-zero-data-retention).

## API responses

API responses from Claude in Microsoft Foundry follow the standard [Claude API response format](../Endpoints/messages-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return., including the `usage` object.

For details on response headers specific to Foundry, see [Correlation request IDs](#correlation-request-ids).

## API model IDs and deployments

Lifecycle terms (Deprecated, Retired) are defined in [Model deprecations](../../20-Models/about-claude-model-deprecations.md). Microsoft Foundry follows the Claude API lifecycle schedule.

The following Claude models are available through Foundry:

| Model | Default deployment name | Hosted on Azure | Hosted on Anthropic |
|----|----|:--:|:--:|
| Claude Fable 5.2 | `claude-fable-5-2` |  | ✓ |
| Claude Mythos 5.2 ([limited availability(opens in new tab)](https://support.claude.com/articles/14604842)) | `claude-mythos-5-2` |  | ✓ |
| Claude Fable 5.1 | `claude-fable-5-1` |  | ✓ |
| Claude Mythos 5.1 ([limited availability(opens in new tab)](https://support.claude.com/articles/14604842)) | `claude-mythos-5-1` |  | ✓ |
| Claude Fable 5 | `claude-fable-5` |  | ✓ |
| Claude Mythos 5 ([limited availability(opens in new tab)](https://support.claude.com/articles/14604842)) | `claude-mythos-5` |  | ✓ |
| Claude Opus 5.6 | `claude-opus-5-6` |  | ✓ |
| Claude Opus 5.5 | `claude-opus-5-5` | ✓ | ✓ |
| Claude Opus 5 | `claude-opus-5` | ✓ | ✓ |
| Claude Opus 4.8 | `claude-opus-4-8` | ✓ | ✓ |
| Claude Opus 4.7 | `claude-opus-4-7` |  | ✓ |
| Claude Opus 4.6 | `claude-opus-4-6` |  | ✓ |
| Claude Opus 4.5 ([deprecated](../../20-Models/about-claude-model-deprecations.md)) | `claude-opus-4-5` |  | ✓ |
| Claude Sonnet 5.6 | `claude-sonnet-5-6` | ✓ | ✓ |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | ✓ | ✓ |
| Claude Sonnet 5 | `claude-sonnet-5` | ✓ | ✓ |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` |  | ✓ |
| Claude Haiku 5.5 | `claude-haiku-5-5` | ✓ | ✓ |
| Claude Haiku 4.5 | `claude-haiku-4-5` | ✓ | ✓ |

By default, deployment names match the model IDs shown in the preceding table. However, you can create custom deployments with different names in the Foundry portal to manage different configurations, versions, or rate limits. Use the deployment name (not necessarily the model ID) in your API requests.



[Claude Mythos Preview](../../22-Safety-Policy/glasswing.md) is a research preview available to invited customers on Microsoft Foundry.

/claude-api migrate this project to the latest Claude Opus model

claude.ai/codeWeb



## Billing

Claude in Microsoft Foundry bills through the [Azure Marketplace](https://azuremarketplace.microsoft.com/). Usage is denominated in Claude Consumption Units (CCUs), metered hourly, and invoiced monthly in arrears on your Azure bill. CCUs are not prepaid credits. There is no CCU balance or commitment.

For the CCU price, conversion mechanics, and per-model token rates, see [Claude in Microsoft Foundry pricing](../../17-Billing-Plans/about-claude-pricing.md#claude-in-microsoft-foundry-pricing).

## Migrating between hosting options

To move an existing deployment from one hosting option to the other:

1.  Create a new deployment of the model’s other hosting version (Hosted on Azure or Hosted on Anthropic). This can be in the same Foundry resource, or a new one.
2.  Update your application to pass the new deployment name in the `model` parameter.
3.  Delete the old deployment once traffic has moved.

If the new deployment is in the same Foundry resource, your endpoint URL and authentication are unchanged. If you created a new resource, update your application’s endpoint and credentials to point to it.

## Monitoring and logging

Azure provides monitoring and logging for your Claude usage through standard Azure patterns:

- **Azure Monitor:** Track API usage, latency, and error rates
- **Azure Log Analytics:** Query and analyze request/response logs
- **Cost Management:** Monitor and forecast costs associated with Claude usage

Anthropic recommends logging your activity on at least a 30-day rolling basis to understand usage patterns and investigate any potential issues.



Azure’s logging services are configured within your Azure subscription. Enabling logging does not provide Microsoft or Anthropic access to your content beyond what’s necessary for billing and service operation.

## Troubleshooting

### Authentication errors

**Error:** `401 Unauthorized` or `Invalid API key`

- **Solution:** Verify your API key is correct. You can find it in the Foundry portal on your deployment’s **Details** tab (under **Build** \> **Models**).
- **Solution:** If using Microsoft Entra ID, ensure your access token is valid and hasn’t expired. Tokens typically expire after 1 hour.

**Error:** `403 Forbidden`

**Cause:** Your Azure account might lack the necessary permissions.

- **Solution:** Ensure you have the appropriate Azure RBAC role assigned (for example, **Foundry User** or **Cognitive Services User**).

### Rate limiting

**Error:** `429 Too Many Requests`

- **Solution:** You’ve exceeded your rate limit. Implement exponential backoff and retry logic in your application.
- **Solution:** Consider requesting rate limit increases through the Azure portal or Azure support.

#### Rate limit headers

Foundry does not include Anthropic’s standard rate limit headers (`anthropic-ratelimit-tokens-limit`, `anthropic-ratelimit-tokens-remaining`, `anthropic-ratelimit-tokens-reset`, `anthropic-ratelimit-input-tokens-limit`, `anthropic-ratelimit-input-tokens-remaining`, `anthropic-ratelimit-input-tokens-reset`, `anthropic-ratelimit-output-tokens-limit`, `anthropic-ratelimit-output-tokens-remaining`, and `anthropic-ratelimit-output-tokens-reset`) in responses. Manage rate limiting through Azure’s monitoring tools instead.

### Model and deployment errors

**Error:** `Model not found` or `Deployment not found`

- **Solution:** Check that you’ve [deployed the model](#creating-foundry-deployments) and that `model` is your deployment name. The default name is the model ID (for example, `claude-opus-5-6`).
- **Solution:** Check that the model or deployment is available in your Azure region.

**Error:** `Invalid model parameter`

- **Solution:** Set `model` to your deployment name. In the Foundry portal, check that the deployment exists and is configured correctly.

## Next steps



[Features overview](build-with-claude-overview.md)

Explore Claude’s advanced features and capabilities.



[Pricing](../../17-Billing-Plans/about-claude-pricing.md#claude-in-microsoft-foundry-pricing)

Learn about Anthropic’s pricing structure for models and features.



[Model deprecations](../../20-Models/about-claude-model-deprecations.md)

As safer and more capable models launch, Anthropic regularly retires older ones. See all API deprecations, along with recommended replacements.

## Additional resources



[Foundry model catalog](https://ai.azure.com/catalog/publishers/anthropic)

Browse Anthropic models in the Foundry catalog.

[Microsoft Foundry pricing](https://azure.microsoft.com/en-us/pricing/details/ai-foundry/#pricing)

View Microsoft’s pricing details for Microsoft Foundry.



[Model pricing](../../17-Billing-Plans/about-claude-pricing.md#model-pricing)

View Anthropic’s per-model pricing details.



[Azure portal](https://portal.azure.com/)

Manage your Azure resources.

[PreviousClaude Platform on AWS](build-with-claude-claude-platform-on-aws.md)[NextClaude Models on Google Cloud](build-with-claude-claude-models-on-google-cloud-overview.md)
