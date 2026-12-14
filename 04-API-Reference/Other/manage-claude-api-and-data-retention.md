---
title: "API and data retention - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/manage-claude/api-and-data-retention"
category: "04-API-Reference/Other"
fetched_at: "2026-12-14T06:30:59Z"
tags: ["api"]
---

# API and data retention

Copy page



Learn about how Anthropic’s APIs and associated features retain data, including information about zero data retention (ZDR) and HIPAA-ready API access.

Copy page



This page covers the Claude API (`api.anthropic.com`), Claude Platform on AWS, [Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md), and [Claude in Microsoft Foundry](../Guides/build-with-claude-claude-in-microsoft-foundry.md), where Anthropic is the data processor. On Claude Models on Google Cloud (Google managed) and Amazon Bedrock, the cloud provider is the data processor; refer to those platforms’ data retention and compliance documentation for their equivalent controls.

Anthropic now offers three data handling arrangements for the Claude API: [legacy zero data retention (Legacy ZDR)](#zero-data-retention-zdr-scope), [HIPAA readiness](#hipaa-readiness), and [Enterprise Frontier Safeguards (EFS ZDR)](manage-claude-enterprise-frontier-safeguards-overview.md). The [feature eligibility table](#feature-eligibility) lists which API features each arrangement covers. For Anthropic’s standard retention policies outside these arrangements, see the [commercial data retention policy](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data) and the [consumer data retention policy](https://privacy.claude.com/en/articles/10023548-how-long-do-you-store-my-data).



EFS ZDR is in beta. While EFS ZDR rolls out, if you see references to “ZDR” in our Documentation outside the Enterprise Frontier Safeguards guide, these references refer to Legacy ZDR.

## How Anthropic approaches data retention

Different APIs and features have different storage needs. Where a feature does not require storage of customer prompts or responses, it might be eligible for ZDR. Where a feature necessarily requires storage, Anthropic designs for the smallest possible retention footprint under the following commitments:

- Retained data is never used for model training without your express permission.
- Only what is technically necessary for the feature to work is retained. Conversation content (your prompts and Claude’s outputs) is not retained by default; the exception is [Covered Models](#model-specific-data-retention-requirements), which require 30-day retention.
- Retained data is purged on the shortest practical time to live (TTL), and Anthropic aims to give customers control over how long data is retained. What is held, and the retention duration where a specific TTL applies, is documented on each feature’s page.

Several retention models sit outside the Legacy ZDR and HIPAA arrangements described on this page. Data accessible through the [Compliance API](manage-claude-compliance-api.md) follows its own retention model. The [Activity Feed](manage-claude-compliance-activity-feed.md) retains data for 6 years. Chat, file, and project content from claude.ai follows your organization’s retention policy unless a user deletes it sooner. The policy is set on the [Data and privacy](https://claude.ai/admin-settings/data-privacy-controls) page under **Organization settings** in claude.ai. [Local session transcripts](manage-claude-compliance-sessions.md#retrieve-local-sessions) come from sessions on users’ machines, in apps such as Cowork and Claude Code. These transcripts are stored for 6 years by default. If your organization sets a finite custom conversation retention period (the same claude.ai setting), they’re stored for that period instead. [Remote session transcripts](manage-claude-compliance-sessions.md#retrieve-remote-sessions) (Cowork in the cloud and Claude Tag) have no default retention period. See [Retention and deletion](manage-claude-compliance-sessions.md#retention-and-deletion). The Compliance API does not capture local sessions for which ZDR is in effect. For organizations with HIPAA readiness enabled, it captures Cowork and Claude Code local sessions only and stores their transcripts for 30 days.

## Legacy zero data retention (Legacy ZDR)

Under a Legacy ZDR arrangement, Anthropic does not store customer prompts or responses at rest after the API response is returned. To request ZDR for your organization, contact the [Anthropic sales team](https://claude.com/contact-sales). ZDR is enabled per organization; each new organization requires ZDR to be enabled separately by your account team, and enablement does not automatically extend to other organizations under the same account.

Organizations with a ZDR arrangement cannot call the Claude API directly from a browser: the API rejects their cross-origin (CORS) requests. To call the API from a web application, send the requests from your own back end. See [Browser-based applications](manage-claude-authentication.md#browser-based-applications).

### What Legacy ZDR covers

- **Claude Messages and Token Counting APIs:** Legacy ZDR applies to these endpoints for eligible features listed in the [feature eligibility table](#feature-eligibility). Features that use `/v1/messages` but are marked “No” in the table (such as code execution) are not covered.
- **Claude Code with API keys:** Legacy ZDR applies when Claude Code is used with API keys from a Commercial organization (an organization under Anthropic’s Commercial Terms of Service, as distinct from a consumer Claude account). If metrics logging is enabled in Claude Code, productivity data such as usage statistics is exempted from Legacy ZDR and may be retained. Claude Code on Claude Enterprise is not covered by this arrangement and has a separate ZDR offering; see [What Legacy ZDR does not cover](#what-zdr-does-not-cover).
- **Claude Platform on AWS:** [Claude Platform on AWS](../Guides/build-with-claude-claude-platform-on-aws.md) follows the same data retention policy as the first-party Claude API. ZDR is available on request; contact your Anthropic account representative to enable it.
- **Claude Models on Google Cloud (Anthropic managed):** [Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md) follows the same data retention policy as the first-party Claude API. ZDR is available on request; contact your Anthropic account representative to enable it.

### What Legacy ZDR does not cover

- **Claude Console:** Any usage in the Claude Console, including playground.
- **Claude Managed Agents:** Claude Managed Agents is a stateful resource; session transcripts persist until you delete them. The exception is self-hosted Claude Managed Agents, where you store the transcripts yourself, as [How long data is kept](managed-agents-self-hosted-data-and-access.md#how-long-data-is-kept) describes.
- **Claude consumer products:** Claude Free, Pro, Max, and Ultra plans, including when customers on those plans use Claude’s web, desktop, or mobile apps or Claude Code.
- **Claude Teams and Claude Enterprise product interfaces:** These interfaces are not ZDR-eligible. The one exception is Claude Code on Claude Enterprise, which has its own ZDR offering, separate from the Legacy ZDR arrangement described on this page. That offering is available only to qualified accounts on Claude Enterprise and requires separate enablement by Anthropic. See the [Claude Code ZDR documentation](../../02-Claude-Code-CLI/zero-data-retention.md), which applies to Claude Enterprise organizations only.
- **Claude for Excel:** Not currently ZDR-eligible.
- **Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, and Claude Mythos 5:** These models require 30-day data retention and are not available under Legacy ZDR unless expressly authorized by Anthropic. See [Model-specific data retention requirements](#model-specific-data-retention-requirements).
- **Third-party integrations:** Data processed by third-party websites, tools, or other integrations is not covered, though some may have similar offerings. Review each service’s data handling practices.
- **Flagged content and legal holds:** See [Retention regardless of arrangement](#retention-regardless-of-arrangement).



For the most up-to-date information on which products and features are ZDR-eligible, refer to your contract terms or contact your Anthropic account representative.

## HIPAA readiness

The Claude API supports HIPAA-ready integrations for organizations that handle protected health information (PHI). With a signed BAA and a HIPAA-enabled organization, you can use supported API features to process PHI while supporting your organization’s HIPAA compliance. Eligible organizations can review and execute the BAA and enable HIPAA readiness directly from the Claude Console. HIPAA readiness applies a broader set of privacy and security safeguards than ZDR (encryption, access controls, and audit logging that protect PHI throughout its lifecycle) rather than requiring immediate deletion. If your organization handles PHI, HIPAA readiness is the arrangement to use; you do not also need ZDR. See the [feature eligibility table](#feature-eligibility) for which features each arrangement covers.



This page covers HIPAA readiness for the Claude API. For the full HIPAA Implementation Guide covering Claude Enterprise and configuration requirements, see the [Anthropic Trust Center](https://trust.anthropic.com/resources).

### What HIPAA readiness covers

- **Claude API:** HIPAA readiness applies to the Claude API (`api.anthropic.com`) for eligible features listed in the [feature eligibility table](#feature-eligibility).
- **Claude Platform on AWS:** HIPAA readiness applies to the [eligible features](#feature-eligibility) that Claude Platform on AWS supports. For requirements and setup, see [HIPAA readiness on Claude Platform on AWS](../Guides/build-with-claude-claude-platform-on-aws.md#hipaa-readiness).
- **Claude Models on Google Cloud (Anthropic managed):** HIPAA readiness applies to the [eligible features](#feature-eligibility) that Claude Models on Google Cloud (Anthropic managed) supports. For requirements and setup, see [HIPAA readiness on Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#hipaa-readiness).
- **Claude in Microsoft Foundry:** [Claude in Microsoft Foundry](../Guides/build-with-claude-claude-in-microsoft-foundry.md) (Hosted on Anthropic or Hosted on Azure) is an eligible service for customers with a BAA with Anthropic plus the HIPAA configuration enabled on the Azure subscription. Request the HIPAA configuration through your Anthropic account team. For requirements and covered features, see the [HIPAA Implementation Guide](https://trust.anthropic.com/resources).

### What HIPAA readiness does not cover

- **Claude consumer products:** Claude Free, Pro, Max, and Ultra plans.

- **Claude Console:** Usage through the Claude Console interface (enabling HIPAA readiness from Console settings is supported; processing PHI through the Console is not covered).

- **Partner-operated platforms:** Claude Models on Google Cloud (Google managed) and Amazon Bedrock. Refer to those platforms’ compliance documentation.

- **Third-party integrations:** Data processed by external tools or services connected to your application.

- **Claude Code:** Claude Code is not covered under HIPAA readiness.

- **[Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md) (EFS):**

  EFS is not a [HIPAA-eligible service](manage-claude-api-and-data-retention.md#hipaa-readiness) and is not covered under your Business Associate Agreement (BAA). Do not send protected health information (PHI) to a workspace that uses EFS.

- **Beta features:** Features in beta are generally not covered under the BAA unless explicitly listed as eligible in the [feature eligibility table](#feature-eligibility).

- **Flagged content and legal holds:** See [Retention regardless of arrangement](#retention-regardless-of-arrangement).

### PHI handling guidelines

Protected health information (PHI) includes any individually identifiable health information. In the context of the Claude API, PHI typically appears in message content (prompts and Claude’s responses), attached files (images, PDFs), and file names or metadata associated with message content. The following fields are not expected to contain PHI under the BAA: workspace names, user information (name, email, phone number), billing data, and support tickets.

When using [structured outputs](../Guides/build-with-claude-structured-outputs.md) or tools with `strict: true`, the API compiles JSON schemas into grammars that are cached separately from message content. These cached schemas do not receive the same PHI protections as prompts and responses. **Do not include PHI in JSON schema definitions.** This restriction applies to schema property names, `enum` values, `const` values, and `pattern` regular expressions. Patient-specific information should appear only in message content, where it is protected under HIPAA safeguards.

### HIPAA error handling

Your signed BAA is the official source of truth for which features are covered. The API also enforces these restrictions automatically. When a HIPAA-enabled organization sends a request that includes a non-eligible feature, the API returns a `400` error to prevent accidental use of features not covered by your BAA:

```python
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "The requested features are not available for HIPAA-regulated organizations without Zero Data Retention: code_execution."
  }
}
```



The error message lists the non-eligible features detected in the request; remove them and retry. The phrase “without Zero Data Retention” is the API’s own wording and does not change the resolution. Client-side tools whose Details column in the [feature eligibility table](#feature-eligibility) says they are not blocked are accepted but remain outside HIPAA readiness.

### Getting started with HIPAA readiness

There are two ways to set up HIPAA-ready API access. Eligible organizations can enable it directly in the Claude Console with Anthropic’s standard BAA; organizations that require a negotiated BAA should work with their account team.

#### Enable in the Console (standard BAA)

The self-serve HIPAA configuration isn’t available to an organization with a ZDR arrangement. For how the BAA applies to an organization with ZDR, see the [HIPAA Implementation Guide](https://trust.anthropic.com/resources).

For more requirements on cloud platforms, see [HIPAA readiness on Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#hipaa-readiness) or [HIPAA readiness on Claude Platform on AWS](../Guides/build-with-claude-claude-platform-on-aws.md#hipaa-readiness).

1.  1

    ### Open your organization’s HIPAA settings

    In the Claude Console, go to the [Data privacy](platform-claude-com-playground.md) page (`platform.claude.com/data-controls/privacy`). Organization admins with the HIPAA management permission see a **HIPAA compliance** card there. If the address opens a different page, the card is on that page. If that page has a dropdown menu at the top and you don’t see the card, select **Organization** from it. If your organization is eligible but you can’t open the page or find the option, ask an organization admin to complete these steps.

2.  2

    ### Review and execute the BAA

    
    After you enable HIPAA readiness for your organization, the configuration is permanent. An administrator can’t disable it.

    Download the Business Associate Agreement and the HIPAA Implementation Guide, then accept the agreement as an authorized legal representative of your organization. Each step becomes available after you download the prior document, and your enablement is bound to the exact BAA version you downloaded.

3.  3

    ### Wait for HIPAA readiness to apply

    HIPAA readiness controls can take up to an hour to apply after you accept the agreement. The API automatically enforces feature restrictions, returning an error for requests that use non-eligible features. See [HIPAA error handling](#hipaa-error-handling) for the error and the client-side tool exception.

#### Get help enabling in the Console

If you’re an organization admin, whom to contact depends on the **HIPAA compliance** card:

- If the **Enable** button is disabled, contact [Anthropic support](https://support.claude.com) or your account team.
- If you can’t see the card, contact the [Anthropic sales team](https://claude.com/contact-sales). Anthropic executes the BAA and enables HIPAA readiness for your organization.

#### Contact sales (custom BAA)

If your organization requires a negotiated or custom BAA, contact the [Anthropic sales team](https://claude.com/contact-sales). Anthropic executes the BAA and enables HIPAA readiness for your organization.

#### Build with eligible features

Whichever path you use, confirm which features are supported in the [feature eligibility table](#feature-eligibility) and review the [PHI handling guidelines](#phi-handling-guidelines) for features that restrict where PHI can appear. For detailed configuration and compliance requirements, refer to the [HIPAA Implementation Guide](https://trust.anthropic.com/resources).



HIPAA readiness is enforced at the organization level. If you need both HIPAA-ready and general-purpose API access, use separate organizations for each.

## Model-specific data retention requirements

Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, and Claude Mythos 5 are designated Covered Models. See the [Covered Models support article](https://support.claude.com/en/articles/15425695). They require 30-day data retention. Legacy ZDR is therefore not available for any of them unless expressly authorized by Anthropic. With [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md), eligible organizations can use these models under Enterprise Frontier Safeguards ZDR. On the Claude API, requests to Claude Fable 5 from an organization whose data retention configuration does not meet this requirement return a `400 invalid_request_error`:

```python
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "In order to access this model, your organization or workspace must have data retention enabled."
  }
}
```



The 30-day data retention requirement applies wherever Covered Models are offered. On the Claude API (including Claude Platform on AWS), Anthropic handles retained data. On Amazon Bedrock and Google Cloud’s Agent Platform, retained data stays within your cloud provider’s environment; review each platform’s documentation for enablement steps.

### Enable 30-day retention for a workspace

Organizations with a Legacy ZDR arrangement can make these models available in a specific workspace by enabling 30-day retention for that workspace only. Other workspaces in the organization keep Legacy ZDR. The Default Workspace always follows the organization’s setting, so use another workspace.

1.  1

    ### Open the workspace’s data retention settings

    In the Claude Console, go to the [Data retention](platform-claude-com-playground.md) page (`platform.claude.com/data-controls/retention`) and select the workspace from the dropdown menu at the top of the page.

2.  2

    ### Turn on 30-day data retention

    Select **Standard data retention** (30-day retention) and click **Save**. A confirmation dialog box then asks you to review and accept the terms that apply to data retention for the workspace. Data retention turns on for the workspace only after you accept them.

3.  3

    ### Verify

    Requests to Covered Models from this workspace now succeed. Workspaces without an override continue to follow the organization default.

## Feature eligibility

The following tables list which Claude API features are eligible for Legacy ZDR, [Enterprise Frontier Safeguards ZDR (EFS ZDR)](manage-claude-enterprise-frontier-safeguards-overview.md), and HIPAA readiness arrangements. They split the features as the [Features overview](../Guides/build-with-claude-overview.md) does. For EFS ZDR, the tables cover `api.anthropic.com` only. Under EFS ZDR, “not stored” means not stored by Anthropic: [Sealed Safety Data](manage-claude-enterprise-frontier-safeguards-customer-owned-storage.md#what-is-stored) goes to your own storage. EFS ZDR applies once your setup takes effect. See [How long changes take](manage-claude-enterprise-frontier-safeguards-faq.md#how-long-changes-take).

Each eligibility column uses three values:

- **Yes:** The feature is fully eligible under the arrangement. For Legacy ZDR, “Yes” also assumes you are using a model that does not require 30-day data retention; [Covered Models](#model-specific-data-retention-requirements) are not available under Legacy ZDR regardless of feature eligibility, unless expressly authorized by Anthropic or used in a workspace on [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md).
- **Yes (qualified):** Your prompts and Claude’s outputs are not stored, but a bounded technical artifact (named in the Details column) is retained briefly for the feature to function. See [How Anthropic approaches data retention](#how-anthropic-approaches-data-retention) for the commitments that govern these features.
- **No:** The feature is not eligible. These rules apply unless the Details column says otherwise:
  - Under HIPAA readiness, the API blocks requests that include the feature and returns a `400` error.
  - Under Legacy ZDR and EFS ZDR, don’t rely on the API to block the feature. Any data that the feature handles falls outside your arrangement and follows the feature’s documented retention policy.

ZDR eligibility is not the same as coverage under your BAA. For example, the web fetch tool is marked “Yes” for ZDR and “No” for HIPAA, and the [HIPAA Implementation Guide](https://trust.anthropic.com/resources) marks it as not covered. A ZDR arrangement doesn’t block such a feature, so a request that succeeds isn’t proof of coverage. Before you send PHI through a feature, check the guide, not only these tables, for what your BAA covers.

### Platform features

This section lists features that relate to both the [Messages API](../Guides/build-with-claude-working-with-messages.md) and [Claude Managed Agents](managed-agents-overview.md). Some are available in only one of them. This table gives each feature’s eligibility in the Messages API. In Claude Managed Agents, no feature is eligible for Legacy ZDR or HIPAA readiness, except for self-hosted Managed Agents under Legacy ZDR. See the Claude Managed Agents row under [Managed Agents features](#managed-agents-features).

[TABLE]

### Messages API features

[TABLE]

### Managed Agents features

[TABLE]

### Other features

| Feature | Endpoint | ZDR eligible (Legacy and EFS) | HIPAA eligible | Details |
|----|----|----|----|----|
| [1M token context window](../Guides/build-with-claude-context-windows.md) | `/v1/messages` | Yes | Yes |  |
| [OpenTelemetry export](manage-claude-opentelemetry.md) | `/v1/organizations/telemetry_destinations` | Yes | No | Beta. Spans have the same ZDR eligibility as the feature that produces them. HIPAA organizations can export metadata. SDK spans go directly from your environment to your exporter. After delivery, the data is held by the service that you chose, outside Anthropic, under that service’s retention and access controls. |
| [User profiles](manage-claude-user-profiles.md) | `/v1/user_profiles` | No | No | Profiles are metadata about your end customers and don’t contain prompts or outputs. The profile data you send is retained according to standard policy until you delete the profile. HIPAA-enabled organizations can use user profiles, but the user profiles API is not a HIPAA-eligible service and PHI must not be included in the profile data you send. See [What a profile contains and how Anthropic uses it](manage-claude-user-profiles.md#what-a-profile-contains-and-how-anthropic-uses-it). |

## Retention regardless of arrangement

Even with ZDR or HIPAA arrangements in place, Anthropic may retain data where required by law or where it has been flagged by Anthropic’s automated trust and safety systems. As a result, if a chat or session is flagged, Anthropic may retain inputs and outputs for up to 2 years.

## Frequently asked questions

### How do I know if my organization has Legacy ZDR arrangements?

Check your contract terms or contact your Anthropic account representative to confirm whether your organization has Legacy ZDR arrangements in place.

### Can I use ZDR-eligible (qualified) features under my Legacy ZDR arrangement?

Yes. These features retain a minimal, documented set of technical data, not your prompts or Claude’s outputs. See the [feature eligibility table](#feature-eligibility) legend for what “Yes (qualified)” means and [How Anthropic approaches data retention](#how-anthropic-approaches-data-retention) for the commitments that govern these features.

### What happens if I use a feature marked "No" under Legacy ZDR?

Nothing blocks the request unless the [feature eligibility table](#feature-eligibility) says otherwise. Features marked “No” for Legacy ZDR are fundamentally stateful: the Batch API stores your jobs, the Files API stores your files, and code execution runs in persistent containers. Data for these features is retained according to the feature’s documented policy. Using them is a choice to step outside your Legacy ZDR arrangement for that specific data.

### Can I request deletion of data from features that are not ZDR-eligible?

Contact your Anthropic account representative to discuss deletion options for non-ZDR features.

### How does HIPAA readiness differ from ZDR?

ZDR prevents customer data from being stored at rest after the API response is returned. HIPAA readiness involves a broader set of privacy and security safeguards that protect PHI throughout its lifecycle, including encryption, access controls, and audit logging. Under HIPAA readiness, data can be retained with these safeguards in place rather than requiring immediate deletion. The two arrangements cover different feature sets; see the [feature eligibility table](#feature-eligibility).

### Do I still need ZDR if I have HIPAA readiness?

No. HIPAA-ready API access is designed as an alternative to ZDR for organizations handling PHI. With HIPAA readiness enabled, you get access to supported API features while maintaining the privacy and security protections that HIPAA requires.

### What happens if I use a non-eligible feature under HIPAA?

The API returns a `400` error with an `invalid_request_error` type, except for the client-side tools whose Details column in the [feature eligibility table](#feature-eligibility) says they are not blocked (those are accepted but remain outside HIPAA readiness). The error message identifies which features are not available. Remove those features from your request and retry. See [HIPAA error handling](#hipaa-error-handling).

### Can I use the same organization for HIPAA and non-HIPAA workloads?

No. HIPAA readiness is enforced at the organization level and automatically blocks non-eligible features (client-side tools noted in the table’s Details column are the exception: they are not blocked, but they are still outside HIPAA readiness). Use a separate organization for workloads that do not require HIPAA readiness.

### How do I request HIPAA-ready API access?

Eligible organizations can enable HIPAA readiness directly in the Claude Console: an organization admin reviews and executes Anthropic’s standard BAA on the [Data privacy](platform-claude-com-playground.md) page (`platform.claude.com/data-controls/privacy`). If you can’t open that page or find the option, ask an organization admin to enable HIPAA readiness for you. For the steps, see [Getting started with HIPAA readiness](#getting-started-with-hipaa-readiness). If your organization requires a negotiated BAA, contact the [Anthropic sales team](https://claude.com/contact-sales). If an organization admin can’t enable HIPAA readiness in the Console, see [Get help enabling in the Console](#get-help-enabling-in-the-console).

### Does this apply to Amazon Bedrock or Google Cloud?

It depends on who the data processor is:

- **[Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md):** Anthropic is the data processor, and the data retention policy is the same as for the first-party Claude API. ZDR is available on request. HIPAA readiness is also available. For its requirements, see [HIPAA readiness on Claude Models on Google Cloud (Anthropic managed)](../Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#hipaa-readiness).
- **Claude Models on Google Cloud (Google managed) and Amazon Bedrock:** The cloud provider is the data processor. Refer to those platforms’ data retention and compliance policies for their equivalent controls.

### Is Claude Platform on AWS eligible for ZDR or HIPAA readiness?

Claude Platform on AWS follows the same data retention policy as the first-party Claude API. ZDR is available on request; contact your Anthropic account representative to enable it. HIPAA readiness is also available. For its requirements, see [HIPAA readiness on Claude Platform on AWS](../Guides/build-with-claude-claude-platform-on-aws.md#hipaa-readiness).

### Is Claude Code eligible for ZDR?

Claude Code is eligible for ZDR under two separate offerings:

- **API keys:** Claude Code used with pay-as-you-go API keys from a Commercial organization is covered when that organization has a Legacy ZDR arrangement for the Claude API, which this page describes.
- **Claude Enterprise:** Claude Code used through Claude Enterprise is covered by a separate offering, ZDR for Claude Code on Claude Enterprise, when Anthropic has enabled it for the organization.

ZDR is enabled on a per-organization basis. Each new organization requires ZDR to be enabled separately by your account team. ZDR does not automatically apply to new organizations created under the same account.

Additionally, if you have metrics logging enabled in Claude Code, productivity data (such as usage statistics) is exempted from ZDR and may be retained.

For full details on ZDR for Claude Code on Claude Enterprise, including disabled features and how to request enablement, see the [Claude Code ZDR documentation](../../02-Claude-Code-CLI/zero-data-retention.md). That documentation applies to Claude Enterprise organizations only and does not describe the Legacy ZDR arrangement for the Claude API.

### Does Claude for Excel support ZDR?

No, Claude for Excel is not currently ZDR-eligible.

### How do I request ZDR?

To request a ZDR arrangement, contact the [Anthropic sales team](https://claude.com/contact-sales).

## Related resources

- [Privacy Policy](https://www.anthropic.com/legal/privacy)
- [Enterprise Frontier Safeguards](manage-claude-enterprise-frontier-safeguards-overview.md)
- [Structured outputs](../Guides/build-with-claude-structured-outputs.md)
- [Prompt caching](../Guides/build-with-claude-prompt-caching.md)
- [Batch processing](../Guides/build-with-claude-batch-processing.md)
- [Files API reference](../Endpoints/files-upload.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return.
- [Trust Center](https://trust.anthropic.com/resources)
