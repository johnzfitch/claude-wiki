---
title: "Claude Models on Google Cloud (Anthropic managed) - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed"
category: "04-API-Reference/Guides"
fetched_at: "2026-12-18T06:26:52Z"
tags: ["api", "authentication", "billing"]
---

2.  [Google Cloud](build-with-claude-claude-models-on-google-cloud-overview.md)

# Claude Models on Google Cloud (Anthropic managed)

Claude Models on Google Cloud (Anthropic managed) is the Claude API, run by Anthropic and reached through your Google Cloud project.

Google Cloud handles access and billing for Claude Models on Google Cloud (Anthropic managed). To compare the two Google Cloud offerings, or to check which one you use, see [Claude Models on Google Cloud](build-with-claude-claude-models-on-google-cloud-overview.md).

## Set up your account

To set up your account for Claude Models on Google Cloud (Anthropic managed), you need the following:

- Permission to purchase in Google Cloud Marketplace on your billing account
- Permission to enable services on the project
- An [IAM role that lets you open the Claude Console](#using-the-claude-console), which you need for step 4

These steps create a new Anthropic organization for your Google Cloud project. It’s separate from any Anthropic organization your company already has. That includes a Claude Enterprise organization. To move from an existing organization, see [Moving from an existing Anthropic organization](#moving-from-an-existing-anthropic-organization).

If you have an existing discount, contact your Anthropic or Google Cloud account representative before you start these steps. Discounts can’t be applied to past usage.

1.  1

    ### Subscribe in Marketplace

    1.  Open [Google Cloud Marketplace](https://console.cloud.google.com/marketplace) and find the **Claude Models on Google Cloud (Anthropic managed)** listing.
    2.  Click **Subscribe** and complete the purchase flow.
    3.  Return to the listing and click **Manage on Console**. This opens the Claude page in the Google Cloud console.

    To return later, open the [Claude page in the Google Cloud console](https://console.cloud.google.com/agent-platform/claude-platform). Select your project. Then, select **Anthropic managed**.

2.  2

    ### Enable the services

    Enable two services on every project that calls Claude Models on Google Cloud (Anthropic managed):

    - `claude.googleapis.com` serves the API for Claude Models on Google Cloud (Anthropic managed). This service also defines the IAM permissions. Calls fail without it.
    - `anthropic-managed-claude.cloudpartnerservices.goog` is the Marketplace service that attributes the project’s usage to your subscription.

    CLI

    

    ``` shiki
    gcloud services enable claude.googleapis.com \
      anthropic-managed-claude.cloudpartnerservices.goog \
      --project=my-project-id
    ```

    Replace `my-project-id` with your project ID.

    You can also enable both from the Claude page or from **APIs & Services**. Enabling is a one-time step for each project. To check that both services are enabled, run `gcloud services list --enabled --project=my-project-id` and look for both names.

3.  3

    ### Set up your Anthropic organization

    1.  On the Claude page, click **Activate**.
    2.  In the Anthropic setup flow, enter a contact email address.
    3.  Open the setup link sent to that address.
    4.  Fill in the organization’s name, entity type, country, and intended use.
    5.  Accept Anthropic’s Commercial Terms of Service and Usage Policy.

    Anthropic uses the contact address for setup and service notices. If you [enable HIPAA readiness](#hipaa-readiness), Anthropic also records this address with your acceptance of the Business Associate Agreement (BAA). For how people open the Claude Console after setup, see [Using the Claude Console](#using-the-claude-console).

4.  4

    ### Open the Claude Console

    When your Anthropic organization is active, the button on the Claude page changes to **Open Claude Console**. Click it. Google Cloud checks your IAM access. Then it redirects your browser to `platform.claude.com`. You’re signed in to the new organization.

    If Google asks you to allow the Claude Console, see [Allow the Claude Console in Google Workspace](#allow-the-claude-console-in-google-workspace).

    While you’re in the Claude Console, [find your workspace ID](#find-your-workspace-id) and copy it. Everyone who calls Claude Models on Google Cloud (Anthropic managed) needs it. Pass it on to your developers.

To add another project, repeat these steps in that project, starting from step 2.

### Troubleshooting account setup

If you run into one of the following problems while you set up Claude Models on Google Cloud (Anthropic managed), apply its fix:

- **`gcloud services enable` can’t find `anthropic-managed-claude.cloudpartnerservices.goog`:** Run the command as the account that completed the Marketplace purchase, or contact your Anthropic account representative.
- **A permission error on your first API call:** Check that `claude.googleapis.com` is enabled on the project you’re calling. Check that the caller has `roles/claude.user` or `roles/claude.admin` on that project. For what each role allows, see [IAM roles](#iam-roles). A new grant or a newly enabled service can take a moment to apply.
- **“Signed in as a different account” after following the setup link:** Click **Log out and continue**. Then use the email address you entered in step 3.
- **The button says “Finish Setup” instead of “Open Claude Console”:** Your Anthropic organization exists, but its setup isn’t complete. An administrator has to finish the organization details form.
- **“Access blocked” on a Google page:** Ask your Google Workspace or Cloud Identity administrator to follow the steps in [Allow the Claude Console in Google Workspace](#allow-the-claude-console-in-google-workspace).
- **The Usage page shows no data after your first API call:** Usage data can take a few minutes to appear in the Claude Console.

## Manage access

### IAM roles

Claude Models on Google Cloud (Anthropic managed) has three predefined IAM roles. Grant roles on the project.

[TABLE]

For example, the following command lets a service account call Claude Models on Google Cloud (Anthropic managed):

CLI



```python
gcloud projects add-iam-policy-binding my-project-id \
  --member="serviceAccount:my-app@my-project-id.iam.gserviceaccount.com" \
  --role="roles/claude.user"
```

For permissions, predefined roles, and audit log types, see [IAM permissions for Claude Models on Google Cloud (Anthropic managed)](../Endpoints/claude-models-on-google-cloud-anthropic-managed-iam-permissions.md).

Enabling `claude.googleapis.com` creates a service agent for the project. Don’t remove its role grants. Removing them stops Claude Models on Google Cloud (Anthropic managed) from working in the project.

### Using the Claude Console

With Claude Models on Google Cloud (Anthropic managed), you can’t use an email address to sign in to your Anthropic organization. Instead, click **Open Claude Console** on the [Claude page](#set-up-your-account) in the Google Cloud console. Google Cloud IAM controls who can open the Claude Console. Of the three predefined [IAM roles](#iam-roles), only `roles/claude.admin` on the project lets you open the Claude Console.

#### Allow the Claude Console in Google Workspace

When you open the Claude Console, Google might show a consent screen that asks you to allow it. Select the Google account you use in the Google Cloud console. If Google shows a checkbox labeled **See, create, edit, and delete your Anthropic-managed Claude Platform resources**, select it, then click **Continue**. If you don’t select it, the Claude Console can’t connect and asks you to try again.

The consent screen applies only to the Claude Console, not to API and SDK calls from your own code. If you sign in with Workforce Identity Federation, you don’t get this consent screen.

Google treats the Claude Console as a third-party app. Your Google Workspace or Cloud Identity administrator controls the **Unconfigured third-party apps** setting at **Security \> Access and data control \> API controls \> Settings** in the Google Admin console. If that setting is anything other than **Allow users to access any third-party apps**, Google can block people instead of showing the consent screen. Blocked people can’t use the Claude Console until the administrator allows it. An administrator who restricts Google services might also need to allow it.

To allow the Claude Console, an administrator with the **Service Settings** privilege follows these steps in the Google Admin console:

1.  Go to **Security \> Access and data control \> API controls**.

2.  Click **Manage App Access**.

3.  Under **Configured apps**, click **Configure new app**.

4.  Enter the following client ID, then click **Search**:

    ```
    713353885684-ipfv4m15r2hpjl35kb76napu1lghk3mc.apps.googleusercontent.com
    ```

    

5.  Click the app in the search results.

6.  For **Scope**, choose one of the following, then click **Continue**:

    - To cover the people with `roles/claude.admin`, click **Select org units**, click **Include organizations**, select the checkbox for each organizational unit they’re in, then click **Select**.
    - To cover everyone, leave the top organizational unit selected.

7.  For **Access to Google data**, choose one of the following, then click **Continue**:

    - **Specific Google data:** The app can request only the scopes you specify. Specify all of these scopes:
      - `openid`
      - `email` (also written `https://www.googleapis.com/auth/userinfo.email`)
      - `https://www.googleapis.com/auth/claude.api`
    - **Limited:** The app can access only unrestricted Google services. Choose this if your organization doesn’t restrict any Google services.
    - **Trusted:** The app can access all Google services, both restricted and unrestricted. Choose this only if you can’t use either of the preceding options. The Claude Console requests only the scopes listed earlier, but **Trusted** doesn’t limit it to them.

8.  Review the settings, then click **Finish**.

If the app is already listed under **Configured apps**, replace steps 3–5: point to it and click **Change access**. If someone requested access to it, replace steps 2–5: click **Apps pending review**, point to the app, and click **Configure access**. Then, make the same choices as in steps 6 and 7.

Changes can take up to 24 hours to take effect. For more about these settings, see [Control which apps access Google Workspace data](https://knowledge.workspace.google.com/admin/apps/control-which-apps-access-google-workspace-data) in Google’s documentation.

Google shows a blocked person an “Access blocked” page with an error code such as `access_not_configured` or `admin_policy_enforced`. The page can show a message from the administrator or offer a way to request access. To remove the block, the administrator follows the steps in this section.

### Workspaces

In Claude Models on Google Cloud (Anthropic managed), setup creates your Anthropic organization with one workspace, the Default Workspace. To create more workspaces, [open the Claude Console](#using-the-claude-console) and go to **Settings \> Workspaces**. On the same page, you can rename or archive any workspace except the Default Workspace. Each workspace has its own [workspace ID](#find-your-workspace-id). Files, skills, batches, Claude Managed Agents sessions, and other workspace resources belong to the workspace whose ID you [set for the request](#project-location-and-workspace-resolution).

You grant [IAM roles](#iam-roles) on the project, so a role applies to every workspace in that project. When teams need separate access, give each team its own Google Cloud project. Each project has its own Anthropic organization, so repeat the [setup steps](#set-up-your-account) in each project, starting from step 2.

## Before making API calls

To call Claude Models on Google Cloud (Anthropic managed), you need the following:

1.  A Google Cloud project with an active subscription and an Anthropic organization whose setup is complete. See [Set up your account](#set-up-your-account).
2.  The [gcloud CLI](https://cloud.google.com/sdk/docs/install) installed, for local development.
3.  The `roles/claude.user` role, granted on the project to the identity that makes the calls.
4.  Application Default Credentials for that identity. See [Authentication](#authentication).
5.  Your project ID and your [workspace ID](#find-your-workspace-id).

To grant the role to your own account for local development, run the following command. You need permission to change the project’s IAM policy.

CLI



```python
gcloud projects add-iam-policy-binding my-project-id \
  --member="user:you@example.com" \
  --role="roles/claude.user"
```

Replace `my-project-id` with your project ID. Replace `you@example.com` with your Google account’s email address. To see the project gcloud is using, run `gcloud config get-value project`. For service accounts and the other roles, see [IAM roles](#iam-roles).

### Find your workspace ID

To find your workspace ID for Claude Models on Google Cloud (Anthropic managed), [open the Claude Console](#using-the-claude-console) and go to **Settings \> Workspaces**. The ID starts with `wrkspc_`. If you can’t open the Claude Console, ask someone who can open it to send you the ID.

Set the project and workspace as environment variables so that the SDK client and the [`ant` CLI](../Other/cli-sdks-libraries-cli-quickstart.md) pick them up:

CLI



```python
export ANTHROPIC_GOOGLE_CLOUD_PROJECT="my-project-id"
export ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID="wrkspc_01AbCdEf23GhIj"
```

### Install an SDK

The [SDK client](../Other/cli-sdks-libraries-overview.md) for Claude Models on Google Cloud (Anthropic managed) is `AnthropicGoogleCloud`. The client resolves your Google credentials. It also builds the base URL from your project, location, and workspace ID.



The SDK client for Claude Models on Google Cloud (Anthropic managed) is in beta.

Install the package that provides the client:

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
pip install -U "anthropic[google_cloud]"
```



To use the `ant` CLI instead, [install or update the CLI](../Other/cli-sdks-libraries-cli-quickstart.md#installation) to the latest version. A version without support for Claude Models on Google Cloud (Anthropic managed) ignores the `ANTHROPIC_GOOGLE_CLOUD_*` variables. It then does one of the following:

- Sends the request to the Claude API with any other credential you’ve set up
- Fails with an authentication error

## Making requests

Claude Models on Google Cloud (Anthropic managed) serves Claude API endpoints under a base URL that names your project, a location, and your workspace:

```
https://claude.googleapis.com/v1/projects/{project}/locations/global/workspaces/{workspace}/invoke
```



The [organization-level routes](#iam-roles) under `/v1/organizations/`, the [user profile](../Other/manage-claude-user-profiles.md) routes under `/v1/user_profiles`, and the routes under `/v1/compliance/` use a base URL without the workspace:

```
https://claude.googleapis.com/v1/projects/{project}/locations/global/claudeOrganization/invoke
```



If you don’t [set the base URL](#project-location-and-workspace-resolution), the latest version of the SDK client chooses between these two for each request.

Append the Claude API path to the base URL. For example, the [Messages API](../Endpoints/messages-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return. is at `.../invoke/v1/messages`. Three things differ from a Claude API request:

- **Base URL:** The project-scoped URLs shown earlier, in place of `https://api.anthropic.com`.
- **Authentication:** An `Authorization: Bearer` header with a Google access token. Don’t send an `x-api-key` header.
- **Workspace:** The workspace ID is part of the URL. Don’t send an `anthropic-workspace-id` header.

Everything else is the same as on the Claude API, including the following:

- The `anthropic-version` and `anthropic-beta` headers
- The request body
- Streaming
- The response

One exception is request size: Messages and Token Counting requests have a lower limit. For that limit, see the API overview’s [Request size limits](../Endpoints/overview.md#request-size-limits) section.

Code samples elsewhere in this documentation create the Claude API client and read an API key. To run one with Claude Models on Google Cloud (Anthropic managed), replace its import and client constructor with the ones in the following examples. For a cURL sample, apply the three differences listed earlier.

Before running these examples, complete the steps in [Before making API calls](#before-making-api-calls).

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
from anthropic import AnthropicGoogleCloud

client = AnthropicGoogleCloud()

message = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Hello, Claude"}],
)
print(message)
```

To call the API over raw HTTP, send an access token from Application Default Credentials. On a machine with the gcloud CLI, `gcloud auth application-default print-access-token` prints one. Access tokens are short-lived, so generate a new one when you need it instead of storing it. For other credential sources, see [Authentication](#authentication).

### API model IDs

Claude Models on Google Cloud (Anthropic managed) uses the same model IDs as the Claude API. It offers the following models:

| Model | Model ID |
|----|----|
| Claude Fable 5.2 | `claude-fable-5-2` |
| Claude Mythos 5.2 ([limited availability(opens in new tab)](https://support.claude.com/articles/14604842)) | `claude-mythos-5-2` |
| Claude Fable 5.1 | `claude-fable-5-1` |
| Claude Mythos 5.1 ([limited availability(opens in new tab)](https://support.claude.com/articles/14604842)) | `claude-mythos-5-1` |
| Claude Fable 5 | `claude-fable-5` |
| Claude Mythos 5 ([limited availability(opens in new tab)](https://support.claude.com/articles/14604842)) | `claude-mythos-5` |
| Claude Opus 5.5 | `claude-opus-5-5` |
| Claude Opus 5 | `claude-opus-5` |
| Claude Opus 4.8 | `claude-opus-4-8` |
| Claude Opus 4.7 | `claude-opus-4-7` |
| Claude Opus 4.6 | `claude-opus-4-6` |
| Claude Opus 4.5 ([deprecated](../../20-Models/about-claude-model-deprecations.md)) | `claude-opus-4-5-20251101` |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` |
| Claude Sonnet 5 | `claude-sonnet-5` |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` |
| Claude Haiku 5.5 | `claude-haiku-5-5` |
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` |

Claude Models on Google Cloud (Anthropic managed) follows the Claude API’s lifecycle schedule. For the dates, see [Model deprecations](../../20-Models/about-claude-model-deprecations.md). To compare models, see [Models overview](../../20-Models/about-claude-models-overview.md).

A request for a model that your Anthropic organization doesn’t have access to returns a [404 `not_found_error`](../Endpoints/errors.md#http-errors).

## Project, location, and workspace resolution

The client for Claude Models on Google Cloud (Anthropic managed) takes the settings in the following table. A value you pass when you create the client wins over the environment variable. To set the project and workspace ID explicitly, pass `project` and `workspace_id`.

| Setting | Environment variable | If unset |
|:---|:---|:---|
| Project ID | `ANTHROPIC_GOOGLE_CLOUD_PROJECT`, then `GOOGLE_CLOUD_PROJECT` | The project that Application Default Credentials reports, when the credential type carries one |
| Workspace ID | `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID` | The client raises an error unless you set the base URL. [Organization-level routes](#iam-roles), [user profile](../Other/manage-claude-user-profiles.md) routes, and the routes under `/v1/compliance/` don’t need a workspace ID. |
| Location | `ANTHROPIC_GOOGLE_CLOUD_LOCATION` | `global` |
| Base URL | `ANTHROPIC_GOOGLE_CLOUD_BASE_URL` | Derived from the project, location, and workspace ID |

Leave the location at `global`. The location is separate from where inference runs, so for US-only inference, set `inference_geo: "us"` on each request, as described in [Data residency](../Other/manage-claude-data-residency.md#inference-geo).

The `ant` CLI takes the same settings as flags:

- **Project ID:** `--google-cloud-project`
- **Workspace ID:** `--google-cloud-workspace-id`
- **Location:** `--google-cloud-location`
- **Base URL:** `--google-cloud-base-url`

The CLI uses Claude Models on Google Cloud (Anthropic managed) when the project, workspace ID, or location is set. Setting `GOOGLE_CLOUD_PROJECT`, the base URL, or both isn’t enough.

## Authentication

Each request to Claude Models on Google Cloud (Anthropic managed) carries a Google OAuth 2.0 access token in an `Authorization: Bearer` header. The token has the `https://www.googleapis.com/auth/cloud-platform` scope.

Google Cloud handles access. Its gateway at `claude.googleapis.com` does the following for each request:

1.  Checks your Google Cloud credentials.
2.  Checks that the caller holds the IAM permission that the request needs. If the caller doesn’t, Google Cloud returns an HTTP 403 error.
3.  Forwards the request to Anthropic. Anthropic validates the request.

To grant permissions, see [IAM roles](#iam-roles).

The SDK client gets the token from [Application Default Credentials](https://cloud.google.com/docs/authentication/application-default-credentials) (ADC). Any credential source that ADC supports works:

- **Local development:** Run `gcloud auth application-default login`.
- **On Google Cloud:** The client automatically uses the service account attached to the workload, for example on Compute Engine, GKE, or Cloud Run.
- **A service account key file:** Set `GOOGLE_APPLICATION_CREDENTIALS` to its path.
- **Workload Identity Federation and service account impersonation:** Configure them as you would for any Google Cloud API.

Check that ADC is working:

CLI



```python
gcloud auth application-default print-access-token
```

Claude Models on Google Cloud (Anthropic managed) doesn’t use API keys. In the Claude Console, you can’t create API keys for the Anthropic organization that setup creates. The SDK client for Claude Models on Google Cloud (Anthropic managed) ignores these environment variables:

- `ANTHROPIC_API_KEY`
- `ANTHROPIC_AUTH_TOKEN`
- `ANTHROPIC_BASE_URL`

### Credential precedence

The SDK client for Claude Models on Google Cloud (Anthropic managed) checks for credentials in the following order. The client uses the first one it finds:

1.  A token provider that you pass as `token_provider` when you create the client. It’s a function or token source that returns an access token. The client asks it for a token on every request. Caching and refreshing the token are up to you.
2.  A Google credentials object that you pass as `credentials` when you create the client. The Go SDK doesn’t have this option.
3.  Application Default Credentials.

Go and Java differ from the other SDKs:

- **Go:** For option 1, the client takes an `oauth2.TokenSource`. It caches the token until the token expires.
- **Java:** Use `GoogleCloudBackend.fromEnv()` to read Application Default Credentials and the environment variables in [Project, location, and workspace resolution](#project-location-and-workspace-resolution).

The client has no environment variable of its own for the credential. Use ADC’s `GOOGLE_APPLICATION_CREDENTIALS` instead.

If your requests go through a proxy that attaches the token for you, set `skip_auth`. The client then sends no `Authorization` header. You can’t combine this setting with the preceding credential options.

When the `ant` CLI uses Claude Models on Google Cloud (Anthropic managed), it always gets the token from Application Default Credentials. It takes no token provider, credentials object, or setting to skip authentication.

Before you use `ant` with Claude Models on Google Cloud (Anthropic managed), make sure none of these is set:

- An API key
- An authentication token
- A [configuration profile](../Other/manage-claude-wif-reference.md#profile-configuration-file) named by `--profile` or `ANTHROPIC_PROFILE`
- Any of Anthropic’s federation variables:
  - `ANTHROPIC_FEDERATION_RULE_ID`
  - `ANTHROPIC_ORGANIZATION_ID`
  - `ANTHROPIC_SERVICE_ACCOUNT_ID`
  - `ANTHROPIC_IDENTITY_TOKEN`
  - `ANTHROPIC_IDENTITY_TOKEN_FILE`

If one is set, the CLI can use it instead of the Google Cloud settings from [Find your workspace ID](#find-your-workspace-id). The CLI can also stop with an error. For example, it stops if only some of the federation variables are set or the profile doesn’t exist. When more than one credential is set, the CLI prints a note naming the one it uses.

Also leave `ANTHROPIC_WORKSPACE_ID` and the `--workspace-id` flag unset. The CLI still sends that value as an `anthropic-workspace-id` header. Requests to Claude Models on Google Cloud (Anthropic managed) must not carry that header. Set the workspace with `--google-cloud-workspace-id` or `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID` instead.

Like the SDK client, the CLI doesn’t send requests for Claude Models on Google Cloud (Anthropic managed) to `--base-url` or `ANTHROPIC_BASE_URL`.

## Feature support

The following sections list features that are available on Claude Models on Google Cloud (Anthropic managed):

- **[Messages API features](#messages-api-features):** Model capabilities, tools, context management, files, and skills
- **[Claude Managed Agents features](#claude-managed-agents):** Agents, sessions, sandboxes, and scheduled deployments
- **[Claude Code](#claude-code):** Setup and feature availability
- **[Administration and compliance](#administration-and-compliance):** Workspaces, user profiles, reporting and compliance APIs, encryption keys, and data handling options

For features that aren’t supported, see the [Features not supported](#features-not-supported) section. If none of these sections lists a feature that you need, ask your Anthropic account representative whether it’s available.

To check which models support a feature, see the **Availability** section of the feature’s page.

### Messages API features

The [Messages API](../Endpoints/messages-create.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return., the [Models API](../Endpoints/models-list.md)Preview with links to the API reference available — press Tab until focus enters the card, Escape to return., and the following features are available on Claude Models on Google Cloud (Anthropic managed):

- [Advisor tool](../Agents-Tools/agents-and-tools-tool-use-advisor-tool.md) Beta
- [Agent Skills](../Agents-Tools/agents-and-tools-agent-skills-overview.md)
  - [Custom Skills](build-with-claude-skills-guide.md#managing-custom-skills)
  - [Pre-built Agent Skills](../Agents-Tools/agents-and-tools-agent-skills-overview.md#pre-built-agent-skills)
- [Bash tool](../Agents-Tools/agents-and-tools-tool-use-bash-tool.md)
- [Batch processing](build-with-claude-batch-processing.md)
- [Browser and computer use SDK toolsets](../Agents-Tools/agents-and-tools-tool-use-browser-use-sdk.md) Beta
- [Browser use tool](../Agents-Tools/agents-and-tools-tool-use-browser-use-tool.md)
- [Citations](build-with-claude-citations.md)
- [Classifier refusals](build-with-claude-refusals-and-fallback.md)
  - [Client-side fallback](build-with-claude-refusals-and-fallback.md#client-side-fallback) Beta
  - [Fallback credit](build-with-claude-fallback-credit.md) Beta
  - [Server-side fallback](build-with-claude-refusals-and-fallback.md#server-side-fallback) Beta
- [Code execution tool](../Agents-Tools/agents-and-tools-tool-use-code-execution-tool.md)
- [Computer use tool](../Agents-Tools/agents-and-tools-tool-use-computer-use-tool.md)
- [Context editing](build-with-claude-context-editing.md) Beta
- [Custom tools](../Agents-Tools/agents-and-tools-tool-use-implement-tool-use.md)
  - [Async tools](../Agents-Tools/agents-and-tools-tool-use-async-tools.md)
- [Data residency](../Other/manage-claude-data-residency.md)
- [Effort](build-with-claude-effort.md)
  - [Per-message effort](build-with-claude-effort-per-message.md) Beta
- [Enterprise Frontier Safeguards](../Other/manage-claude-enterprise-frontier-safeguards-overview.md) Beta
  - [Enterprise Frontier Safeguards for customer traffic](../Other/manage-claude-enterprise-frontier-safeguards-platforms.md) Beta
  - [Safety Cases API](../Other/manage-claude-enterprise-frontier-safeguards-safety-cases-api.md) Beta
- [Fast mode](build-with-claude-fast-mode.md)
- [Files API](build-with-claude-files.md)
- [Forced tool use](../Agents-Tools/agents-and-tools-tool-use-implement-tool-use.md#forcing-tool-use)
- [MCP connector](../Agents-Tools/agents-and-tools-mcp-connector.md) Beta
  - [Client-side MCP helpers](../Agents-Tools/agents-and-tools-mcp-connector.md#client-side-mcp-helpers) Beta
- [Memory tool](../Agents-Tools/agents-and-tools-tool-use-memory-tool.md)
  - [Memory tool helpers](../Agents-Tools/agents-and-tools-tool-use-memory-tool.md#implement-the-memory-handler) Beta
- [Message streaming](build-with-claude-streaming.md)
  - [Fine-grained tool streaming](../Agents-Tools/agents-and-tools-tool-use-fine-grained-tool-streaming.md)
- [Message threads](build-with-claude-message-threads.md) Beta
- [Mid-conversation system messages](build-with-claude-mid-conversation-system-messages.md)
  - [Mid-conversation tool changes](build-with-claude-mid-conversation-system-messages.md#mid-conversation-tool-changes) Beta
  - [Turn-scoped system messages](build-with-claude-mid-conversation-system-messages.md#turn-scoped-system-messages) Beta
- [Multilingual support](build-with-claude-multilingual-support.md)
- [On-demand compaction](build-with-claude-compaction-on-demand.md) Beta
  - [Tool runner compaction helper](build-with-claude-compaction-on-demand.md#compact-in-a-loop) Beta
- [OpenTelemetry](../Other/manage-claude-opentelemetry.md)
  - [API tracing](../Other/manage-claude-opentelemetry-api.md)
  - [SDK tracing](../Other/manage-claude-opentelemetry-sdk.md)
- [Parallel tool use](../Agents-Tools/agents-and-tools-tool-use-parallel-tool-use.md)
- [PDF support](build-with-claude-pdf-support.md)
- [Programmatic tool calling](../Agents-Tools/agents-and-tools-tool-use-programmatic-tool-calling.md)
- [Prompt caching](build-with-claude-prompt-caching.md)
  - [1-hour duration](build-with-claude-prompt-caching.md#1-hour-cache-duration)
  - [5-minute duration (default)](build-with-claude-prompt-caching.md#how-prompt-caching-works)
  - [Automatic caching](build-with-claude-prompt-caching.md#automatic-caching)
  - [Cache diagnostics](build-with-claude-cache-diagnostics.md)
  - [Explicit cache breakpoints](build-with-claude-prompt-caching.md#explicit-cache-breakpoints)
- [SDK middleware](../Other/cli-sdks-libraries-middleware.md)
- [Search results](build-with-claude-search-results.md)
- [Streaming refusals](../Test-Evaluate/test-and-evaluate-strengthen-guardrails-handle-streaming-refusals.md)
- [Structured outputs](build-with-claude-structured-outputs.md)
  - [Strict tool use](../Agents-Tools/agents-and-tools-tool-use-strict-tool-use.md)
  - [Typed structured output helpers](build-with-claude-structured-outputs.md#usage)
- [Task budgets](build-with-claude-task-budgets.md) Beta
- [Text editor tool](../Agents-Tools/agents-and-tools-tool-use-text-editor-tool.md)
- [Thinking](build-with-claude-thinking.md)
  - [Adaptive thinking](build-with-claude-thinking-steering-and-cost.md)
  - [Extended thinking](build-with-claude-extended-thinking.md)
  - [Preserved thinking](build-with-claude-preserved-thinking.md)
- [Threshold compaction](build-with-claude-compaction-threshold.md) Beta
- [Token counting](build-with-claude-token-counting.md)
- [Tool runner](../Agents-Tools/agents-and-tools-tool-use-tool-runner.md) Beta
- [Tool search tool](../Agents-Tools/agents-and-tools-tool-use-tool-search-tool.md)
- [Vision (images)](build-with-claude-vision.md)
- [Web domain restrictions](../Other/managed-agents-tools-web-restrictions.md)
- [Web fetch tool](../Agents-Tools/agents-and-tools-tool-use-web-fetch-tool.md)
  - [Dynamic filtering](../Agents-Tools/agents-and-tools-tool-use-web-fetch-tool.md#dynamic-filtering)
- [Web search tool](../Agents-Tools/agents-and-tools-tool-use-web-search-tool.md)
  - [Dynamic filtering](../Agents-Tools/agents-and-tools-tool-use-web-search-tool.md#dynamic-filtering)

### Claude Managed Agents

[Claude Managed Agents](../Other/managed-agents-overview.md) is available through Claude Models on Google Cloud (Anthropic managed), including [sessions](../Other/managed-agents-sessions.md) and the following features:

- [Agent configurations](../Other/managed-agents-agent-setup.md) Beta
- [Async tools in Claude Managed Agents](../Other/managed-agents-async-tools.md) Beta
- [Cloud sandboxes](../Other/managed-agents-environments.md) Beta
- [Event deltas](../Other/managed-agents-event-deltas.md) Beta
- [GitHub access](../Other/managed-agents-github.md) Beta
- [Memory stores](../Other/managed-agents-memory.md) Beta
- [Multiagent orchestration](../Other/managed-agents-multiagent-orchestration.md) Beta
  - [Dynamic workflows](../Other/managed-agents-workflow-runs.md) Beta
  - [Session threads](../Other/managed-agents-session-threads.md) Beta
- [Outcomes](../Other/managed-agents-define-outcomes.md) Beta
- [Permission policies](../Other/managed-agents-permission-policies.md) Beta
- [Scheduled deployments](../Other/managed-agents-scheduled-deployments.md) Beta
- [Self-hosted sandboxes](../Other/managed-agents-self-hosted-sandboxes.md) Beta
- [Session budgets](../Other/managed-agents-budgets.md) Beta
- [Vaults](../Other/managed-agents-vaults.md) Beta

Some [Messages API features](#messages-api-features), such as the Files API and the MCP connector, also work with Claude Managed Agents. For details, see the **Availability** section of the feature’s page.

If you plan to use self-hosted sandboxes, read the entries on memory stores and workers in the [Features not supported](#features-not-supported) section.

#### When you revoke access

Access is checked when a session or a deployment is created, not while it runs:

- **Running sessions keep running.** If you revoke Google Cloud access from the identity that created a session, the session doesn’t stop.
- **Scheduled deployments keep running.** A deployment doesn’t re-check its creator’s access on each scheduled run. To stop it, pause, update, or archive it.

To stop a running session, follow these steps:

1.  Send the session a [`user.interrupt` event](../Other/managed-agents-events-and-streaming.md#interrupt-the-agent). Don’t send a `user.message` event after it.
2.  Wait until the session’s status is `idle`.
3.  If you no longer need the session, archive or delete it.

When you remove a user or rotate a service account, review the sessions and deployments that identity created.

### Claude Code

You can use Claude Code with your Google Cloud project. For setup steps and feature availability, see [Claude Code with Claude Models on Google Cloud (Anthropic managed)](../../02-Claude-Code-CLI/claude-models-on-google-cloud-anthropic-managed.md).

### Administration and compliance

The following are also available on Claude Models on Google Cloud (Anthropic managed):

- [Workspaces](#workspaces), in the Claude Console and through the [Admin API](../Other/manage-claude-admin-api.md#cloud-platforms)
- [User profiles for end-customer attribution](../Other/manage-claude-user-profiles.md)
- [Usage and Cost Analytics API](../Other/manage-claude-usage-cost-analytics-api.md) (beta)
- [Usage and Cost API](../Other/manage-claude-usage-cost-api.md) (legacy), usage endpoint only
- [Rate Limits API](../Other/manage-claude-rate-limits-api.md), for reading limits
- [Compliance API setting](#compliance-api) in the Claude Console
- [Activity Feed](../Other/manage-claude-compliance-activity-feed.md) through the API (see [Set up the Compliance API](../Other/manage-claude-compliance-api-access.md))
- [Safety Cases API](../Other/manage-claude-enterprise-frontier-safeguards-safety-cases-api.md#get-access) (beta)
- [Customer-managed encryption keys](../Other/manage-claude-cmek.md) (CMEK), with Google Cloud KMS keys
- [Zero data retention](#data-retention) (ZDR), on request
- [HIPAA readiness](#hipaa-readiness)

The workspace, usage, cost, and rate limit endpoints, the Activity Feed, and the Safety Cases API use the [base URL without the workspace](#making-requests). Of the three predefined [IAM roles](#iam-roles), only `roles/claude.admin` allows the usage, cost, and Safety Cases API calls.

#### Compliance API

While the [Compliance API](../Other/manage-claude-compliance-api.md) is off, it doesn’t record activity events. You can’t recover those events later. For what else the setting changes, see [Set up the Compliance API](../Other/manage-claude-compliance-api-access.md).

To change the Compliance API setting for the Anthropic organization that setup creates, follow these steps:

1.  [Open the Claude Console](#using-the-claude-console).
2.  Go to [Compliance in the Claude Console](../Other/platform-claude-com-playground.md) (`platform.claude.com/data-controls/compliance`).
3.  Use the **Compliance API** toggle.

#### Customer-managed encryption keys

To use your own Google Cloud KMS key with the Anthropic organization that setup creates, follow these steps:

1.  Contact your Anthropic account representative to turn on CMEK for the organization. For details, see [Who can use CMEK](../Other/manage-claude-cmek.md#availability).
2.  [Open the Claude Console](#using-the-claude-console).
3.  Follow [Set up CMEK with Google Cloud KMS](../Other/manage-claude-cmek-google-cloud-kms.md) to create, add, verify, and attach the key. For the steps in the Claude Console, use that page’s **Claude Platform** tab.

#### HIPAA readiness

HIPAA readiness is available on Claude Models on Google Cloud (Anthropic managed). To enable it in the Claude Console, you need the following:

- **Negotiated pricing:** Your organization needs active negotiated pricing with Anthropic. After your pricing takes effect, the **HIPAA compliance** card in the Claude Console can take a day or more to appear.
- **An organization without ZDR:** If your organization has a zero data retention (ZDR) arrangement, set up a separate organization in another Google Cloud project. The separate organization also needs active negotiated pricing with Anthropic.
- **The `roles/claude.admin` role:** [Open the Claude Console](#using-the-claude-console) with this role.

If your organization doesn’t meet these requirements or the **HIPAA compliance** card still doesn’t appear, contact your Anthropic account representative or the [Anthropic sales team](https://claude.com/contact-sales).

HIPAA readiness applies to your whole organization, and it doesn’t carry over from another Anthropic organization. Before you enable it, check the [feature eligibility table](../Other/manage-claude-api-and-data-retention.md#feature-eligibility) and [What HIPAA readiness does not cover](../Other/manage-claude-api-and-data-retention.md#what-hipaa-readiness-does-not-cover). For requirements, covered features, and what to confirm with your Anthropic account representative, see the [HIPAA Implementation Guide](https://trust.anthropic.com/resources).



After you enable HIPAA readiness for your organization, the configuration is permanent. An administrator can’t disable it.

To accept Anthropic’s Business Associate Agreement (BAA), follow the steps in [Enable in the Console (standard BAA)](../Other/manage-claude-api-and-data-retention.md#enable-in-the-console-standard-baa).

When you accept, Anthropic emails a record of your acceptance to the email address entered during [account setup](#set-up-your-account). Keep the following in mind:

- **A copy for a second address:** Before you accept, you can enter one more address in the same domain as the account setup address. If the account setup address uses a public email provider, you can’t add a second address.
- **Customer-managed encryption keys:** If any workspace has a [customer-managed encryption key](../Other/manage-claude-cmek.md), Anthropic might not email the record. After you accept, download the BAA from the card instead.

### Access to beta features

Some beta features are open only to selected organizations. To use one, the Anthropic organization that setup creates needs its own access.

### Features not supported

The following aren’t supported on Claude Models on Google Cloud (Anthropic managed):

- **API keys, including Admin API keys:** Authenticate with [Google Cloud credentials](#authentication) instead.
- **Signing in with Claude (beta):** To support [signing in with Claude](../Other/manage-claude-oauth-apps-sign-in-with-claude.md), create your app in an organization on the first-party Claude API instead.
- **MCP tunnels:** [MCP tunnels](../Agents-Tools/agents-and-tools-mcp-tunnels-overview.md) aren’t available on Claude Models on Google Cloud (Anthropic managed).
- **[Memory stores in self-hosted sandboxes](../Other/managed-agents-self-hosted-sandboxes-memory.md):** On Claude Models on Google Cloud (Anthropic managed), memory stores aren’t supported in self-hosted sandboxes. To use them, run the session in a [cloud environment](../Other/managed-agents-environments.md).
- **Pre-built self-hosted sandbox workers:** The [self-hosted workers](../Other/managed-agents-self-hosted-sandboxes-workers.md) in the `ant` CLI and in the Python, TypeScript, and Go SDKs don’t support Claude Models on Google Cloud (Anthropic managed). Instead, implement your own worker that calls the [Environments Work endpoints](../Endpoints/beta-environments-work.md) directly. For the roles and permissions your worker needs, see [IAM permissions for environments](../Endpoints/claude-models-on-google-cloud-anthropic-managed-iam-permissions.md#environments).
- **Linked billing (beta):** [Linked billing](../Other/platform-claude-com-manage-claude-oauth-apps-organization-billing-connections.md) isn’t available on Claude Models on Google Cloud (Anthropic managed).
- **Workload authorization grants (beta):** [Workload authorization grants](../Other/managed-agents-workload-authorization-grants.md) aren’t available on Claude Models on Google Cloud (Anthropic managed).

### Context window

Context window sizes on Claude Models on Google Cloud (Anthropic managed) are the same as on the Claude API. For each model’s limit, see [Context windows](build-with-claude-context-windows.md).

## Billing, rate limits, and logging

### Rate limits

Anthropic manages rate limits for Claude Models on Google Cloud (Anthropic managed). For how rate limits are measured and reported, see [Rate limits](../Endpoints/rate-limits.md).

Claude Models on Google Cloud (Anthropic managed) is also subject to [ramp limits](../Endpoints/rate-limits.md#ramp-limits), which cap how fast your Anthropic organization’s token usage on a model can grow.

To see your organization’s rate limits, [open the Claude Console](#using-the-claude-console) and go to [Rate limits in the Claude Console](../Other/platform-claude-com-playground.md) (`platform.claude.com/spending/rate-limits`). The badge on that page shows **Custom tier** for every organization on Claude Models on Google Cloud (Anthropic managed), whatever its [usage tier](../Endpoints/rate-limits.md#about-rate-limits).

To read your limits from code, use the [Rate Limits API](../Other/manage-claude-rate-limits-api.md).

To request higher limits, use the form in the Claude Console:

1.  On the **Rate limits** page, click **Request higher limits**.

2.  Fill in every field. Rough estimates are fine for the numbers:

    - In **Which models?**, choose the models that need higher limits.
    - Under **Peak tokens per minute**, enter your peak **Input** and **Output** tokens (not daily totals). In **Input**, leave out tokens read from the cache. For most models, they don’t count toward input-token limits (see [Cache-aware ITPM](../Endpoints/rate-limits.md#cache-aware-itpm)). The numbers apply to each model you chose. If a model needs different numbers, add them in the next field.
    - In **What are you building, and why do you need higher limits?**, describe your use case and the reason you need higher limits. If you need a higher [monthly spend cap](../Endpoints/rate-limits.md#spend-limits), say so here.
    - In **Expected monthly spend**, enter a whole number of US dollars.
    - In **Contact email**, enter one email address for the reply.

3.  Click **Send request**.

Anthropic Support reviews your request and replies to the contact email address. Your organization can send one request every 24 hours.

Your organization can’t use the form if it has HIPAA readiness enabled, a zero data retention (ZDR) arrangement, or [customer-managed encryption keys (CMEK) turned on](../Other/manage-claude-cmek.md#availability). The page shows **Contact sales**, or the form shows an error when you send the request. Contact your Anthropic account representative or [contact sales](https://claude.com/contact-sales) instead.

Any other organization can also contact its account representative or sales.

### Billing

Claude Models on Google Cloud (Anthropic managed) bills through Google Cloud Marketplace. Anthropic meters your usage. It reports the usage to Google Cloud in Claude Consumption Units. One Claude Consumption Unit is \$0.01 USD. The charges appear on your Google Cloud bill. Anthropic doesn’t send a separate invoice.

View usage and cost data on the **Usage** and **Cost** pages in the [Claude Console](#using-the-claude-console), or query it with the [Usage and Cost Analytics API](../Other/manage-claude-usage-cost-analytics-api.md).

If you have a Google Cloud spend commitment, usage counts toward it the way other Marketplace purchases do.

### Data retention

Anthropic is the data processor for Claude Models on Google Cloud (Anthropic managed). Some supporting services, such as Anthropic’s trust and safety systems, process data outside Google Cloud.

Claude Models on Google Cloud (Anthropic managed) follows the same data retention policy as the Claude API. See [API and data retention](../Other/manage-claude-api-and-data-retention.md). Zero data retention (ZDR) is available on request. Contact your Anthropic account representative.

A ZDR arrangement on another Anthropic organization doesn’t carry over to your organization for Claude Models on Google Cloud (Anthropic managed).

### Monitoring and logging

[Cloud Audit Logs](https://cloud.google.com/logging/docs/audit) records API activity for Claude Models on Google Cloud (Anthropic managed) in your project. The entries appear under the `claude.googleapis.com` service. They cover only requests that pass through that service. They show when someone opens the Claude Console (in the Admin Activity logs), but they can miss what happens after that. To record changes made in the Claude Console, [turn on the Compliance API](#compliance-api) and read its [Activity Feed](../Other/manage-claude-compliance-activity-feed.md).

Each API route belongs to one of two log types:

- **Data Access logs:** These cover most routes, including messages, batches, files, skills, models, and Claude Managed Agents resources such as credential vaults. These logs are off by default.
- **Admin Activity logs:** These cover the encryption key routes and some other [organization-level routes](#iam-roles) that the IAM permissions page doesn’t list. Admin Activity logs are always on.

To keep a record of requests, [turn on Data Access logs](https://docs.cloud.google.com/logging/docs/audit/configure-data-access) for `claude.googleapis.com` in your project’s audit log settings. Select all the Data Access log types, because different routes use different ones.

For audit log types by route, see [IAM permissions for Claude Models on Google Cloud (Anthropic managed)](../Endpoints/claude-models-on-google-cloud-anthropic-managed-iam-permissions.md).

#### Request IDs

Successful responses from Claude Models on Google Cloud (Anthropic managed) carry the [`request-id`](../Endpoints/errors.md#request-id) header.

## Moving from an existing Anthropic organization

You can’t convert an existing Anthropic organization into an organization for Claude Models on Google Cloud (Anthropic managed). That includes an organization you use with the Claude API directly.

Plan the move as a cutover to a new organization:

- **Create the new organization first.** Follow [Set up your account](#set-up-your-account).
- **Recreate access and configuration.** API keys, workspaces, and Claude Console settings don’t carry over. Grant [IAM roles](#iam-roles) on the project instead of creating API keys. To recreate your workspaces, see [Workspaces](#workspaces). For ZDR arrangements, see [Data retention](#data-retention).
- **Plan for stored resources.** Files, skills, batches, and Claude Managed Agents resources stay in the existing organization.
- **Update your integration.** For what changes and what stays the same, see [Making requests](#making-requests). To check the features that your code uses, see the [Feature support](#feature-support) section.
- **Cut over on your own schedule.** The two organizations are independent and can serve traffic in parallel. You can move workloads gradually. The existing organization keeps its current billing. Before you shift production traffic, check the [rate limits for Claude Models on Google Cloud (Anthropic managed)](#rate-limits).

## Migrating from Claude Models on Google Cloud (Google managed)

To move to Claude Models on Google Cloud (Anthropic managed), complete the following steps. Before you move workloads that rely on a ZDR arrangement, see [Data retention](#data-retention). For what changes when you move, see [How the two Google Cloud offerings differ](build-with-claude-claude-models-on-google-cloud-overview.md#how-the-two-google-cloud-offerings-differ).

1.  1

    ### Set up your account

    Complete every step in [Set up your account](#set-up-your-account).

2.  2

    ### Set up access

    Grant `roles/claude.user` to each identity that calls Claude Models on Google Cloud (Anthropic managed). Set your project and workspace ID as environment variables. For both, see [Before making API calls](#before-making-api-calls).

3.  3

    ### Install the SDK package

    Install the package that provides the client for Claude Models on Google Cloud (Anthropic managed). See [Install an SDK](#install-an-sdk).

4.  4

    ### Replace the import and the client

    Change the code that imports and creates your client. Use `AnthropicGoogleCloud` in place of `AnthropicVertex`. In a cURL request, change the URL, the headers, and the body. Your current code creates a client for Claude Models on Google Cloud (Google managed). For example, the following code creates that client with the global endpoint:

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
    from anthropic import AnthropicVertex

    project_id = "MY_PROJECT_ID"
    region = "global"

    client = AnthropicVertex(project_id=project_id, region=region)
    ```

    The following code creates the client for Claude Models on Google Cloud (Anthropic managed):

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
    from anthropic import AnthropicGoogleCloud

    client = AnthropicGoogleCloud()
    ```

    The new client reads your project and workspace ID from the environment variables you set in [Find your workspace ID](#find-your-workspace-id). You don’t pass them when you create the client. Your Messages API calls stay as they are, except for the model IDs and features in the next step.

5.  5

    ### Check model IDs and features

    - **Model IDs:** If you use a model earlier than Claude 4.6, replace the `@` before the snapshot date in its ID with a hyphen. For example, `claude-haiku-4-5@20251001` becomes `claude-haiku-4-5-20251001`. For the models and their IDs, see [API model IDs](#api-model-ids).
    - **Features:** Check [Feature support](#feature-support) for each feature your code uses.
    - **Location:** If you use a multi-region or regional endpoint today, check which location Claude Models on Google Cloud (Anthropic managed) uses. See [Project, location, and workspace resolution](#project-location-and-workspace-resolution).

6.  6

    ### Run a test request

    Run the request in [Making requests](#making-requests) to check that your setup works. Then run your own code. If a call fails with a permission error, see [Troubleshooting account setup](#troubleshooting-account-setup). Before you move production traffic, check the [rate limits for Claude Models on Google Cloud (Anthropic managed)](#rate-limits).

## Support

[Google Cloud Support](https://cloud.google.com/support) handles your Google Cloud account, access, and billing. [Anthropic Support](../../15-Claude-AI-Features/how-to-get-support.md) handles Claude itself, including models, API errors, and rate limits. To request higher limits, see the [rate limits for Claude Models on Google Cloud (Anthropic managed)](#rate-limits).

## Next steps



[Features overview](build-with-claude-overview.md)

Explore Claude’s features.



[IAM permissions](../Endpoints/claude-models-on-google-cloud-anthropic-managed-iam-permissions.md)

Look up permissions, roles, and audit log types.



[Model deprecations](../../20-Models/about-claude-model-deprecations.md)

As safer and more capable models launch, Anthropic regularly retires older ones. See all API deprecations, along with recommended replacements.

[Google Cloud Marketplace](https://console.cloud.google.com/marketplace)

Manage your subscription and billing.

[PreviousClaude Models on Google Cloud](build-with-claude-claude-models-on-google-cloud-overview.md)[NextGoogle-managed](build-with-claude-claude-models-on-google-cloud-google-managed.md)
