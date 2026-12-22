---
title: "Claude Code with Claude Models on Google Cloud (Anthropic managed) - Claude Code Docs"
source_url: "https://code.claude.com/docs/en/claude-models-on-google-cloud-anthropic-managed"
category: "02-Claude-Code-CLI"
fetched_at: "2026-12-22T06:26:32Z"
last_modified: "Tue, 22 Dec 2026 06:21:31 GMT"
tags: ["claude-code"]
---

## On this page

Back to top

- [Prerequisites](#prerequisites)
- [Set up Claude Code](#set-up-claude-code)
  - [Set up Claude Code for a team](#set-up-claude-code-for-a-team)
- [Pin model versions](#pin-model-versions)
- [Environment variables](#environment-variables)
- [Claude Code features that aren’t available](#claude-code-features-that-aren%E2%80%99t-available)
- [Auto mode checks](#auto-mode-checks)
- [Troubleshooting](#troubleshooting)
  - [No workspace ID found](#no-workspace-id-found)
  - [No project was given](#no-project-was-given)
  - [Could not load Google Cloud credentials](#could-not-load-google-cloud-credentials)
  - [Google Cloud credentials expired or invalid](#google-cloud-credentials-expired-or-invalid)
  - [Google Cloud authentication failed](#google-cloud-authentication-failed)
- [Related resources](#related-resources)

Deployment

# Claude Code with Claude Models on Google Cloud (Anthropic managed)

Copy pageCopy page

Configure Claude Code to use the Claude API that Anthropic runs through your Google Cloud project, with Google Cloud credentials, IAM, and Marketplace billing.

Copy pageCopy page

Claude Models on Google Cloud (Anthropic managed) is the Claude API, run by Anthropic and reached through your Google Cloud project. To use it from Claude Code, sign in to Google Cloud and set three environment variables. To use it in the **Code** tab of the Claude Desktop app, follow the [Claude Desktop setup guide](https://claude.com/docs/third-party/claude-desktop/google-cloud-anthropic-managed).

Google Cloud also offers Claude through Google Cloud’s Agent Platform, formerly Vertex AI, which Google manages. If you use Agent Platform, follow [Claude Code on Google Cloud’s Agent Platform](google-vertex-ai.md) instead. To find out which one you use, see [Which offering are you using?](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-overview.md#which-offering-are-you-using)

## [](#prerequisites)Prerequisites

Before you start, make sure you have the following:

- [Claude Code](../01-Getting-Started/setup.md#install-claude-code) v2.1.307 or later
- A Google Cloud project where the [account setup](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#set-up-your-account) is complete
- The `roles/claude.user` [IAM role](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#iam-roles) on that project, for each Google account or service account that runs Claude Code
- Your project ID and your [workspace ID](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#find-your-workspace-id), which starts with `wrkspc_`
- The [gcloud CLI](https://cloud.google.com/sdk/docs/install), if you sign in with a Google account rather than with a service account key file

## [](#set-up-claude-code)Set up Claude Code

To connect Claude Code to your Google Cloud project, follow these steps:

1

Create Application Default Credentials

- Google account

- Service account key file

Run this command in your shell, and sign in with the Google account that has the `roles/claude.user` role:

```python
gcloud auth application-default login
```

If `GOOGLE_APPLICATION_CREDENTIALS` is set, unset it. While that variable is set, Claude Code uses the file it names and ignores the credentials that the command saves.

In the shell or CI job that runs Claude Code, set `GOOGLE_APPLICATION_CREDENTIALS` to the path of a [service account key file](https://docs.cloud.google.com/iam/docs/keys-create-delete). For other credential sources, see [how to authenticate](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#authentication).

2

Add the variables to your settings

Add three variables to the `env` block of your [user settings file](settings.md), `~/.claude/settings.json`. If the file doesn’t exist, create it with this content:

```python
{
  "env": {
    "CLAUDE_CODE_USE_ANTHROPIC_GOOGLE_CLOUD": "1",
    "ANTHROPIC_GOOGLE_CLOUD_PROJECT": "my-project-id",
    "ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID": "wrkspc_01ABCDEFGHIJKLMN"
  }
}
```

Use your own project ID and [workspace ID](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#find-your-workspace-id) in place of `my-project-id` and the `wrkspc_` value.To configure a single shell or a CI job instead, set the same three variables in that environment.

3

Check the provider

Run `claude` in your shell, then run `/status` at the Claude Code prompt. In a CI job, run [`claude auth status --text`](cli-reference.md) instead. Confirm that the `API provider` line contains `on Google Cloud`.

4

Send a test prompt

If the `API provider` line contains `on Google Cloud`, send a prompt, or run `claude -p "hello"` in a CI job. A reply confirms that your credentials and IAM role work.

If you don’t see `on Google Cloud`, or Claude Code shows an error, [troubleshoot the provider setup](#troubleshooting).

### [](#set-up-claude-code-for-a-team)Set up Claude Code for a team

Put the `env` block from step 2 of [Set up Claude Code](#set-up-claude-code) in a [managed settings](../13-Enterprise-Admin/managed-settings.md) file on each developer’s machine. Grant each developer the `roles/claude.user` role on the project, and have each one run `gcloud auth application-default login` on their own machine.

## [](#pin-model-versions)Pin model versions

If you deploy to a team, [pin the model IDs](model-config.md#pin-models-for-third-party-deployments), so a Claude Code update doesn’t move everyone to a newer model at once. Add these variables to the `env` block that holds the three variables from [Set up Claude Code](#set-up-claude-code):

```python
{
  "env": {
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "claude-opus-5-5",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-sonnet-5-5",
    "ANTHROPIC_DEFAULT_FABLE_MODEL": "claude-fable-5-1",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "claude-haiku-4-5-20251001"
  }
}
```

Use the Claude API model IDs that you want from [Models overview](../20-Models/about-claude-models-overview.md) in place of the example values.

## [](#environment-variables)Environment variables

This table lists the environment variables for this provider:

| Variable | Required | Description |
|----|----|----|
| `CLAUDE_CODE_USE_ANTHROPIC_GOOGLE_CLOUD` | Yes | Set to `1` to send model requests to Claude Models on Google Cloud (Anthropic managed) |
| `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID` | Yes, unless you set `ANTHROPIC_GOOGLE_CLOUD_BASE_URL` | Your workspace ID |
| `ANTHROPIC_GOOGLE_CLOUD_PROJECT` | Recommended | Your Google Cloud project ID. Without it, Claude Code uses `GOOGLE_CLOUD_PROJECT` |
| `ANTHROPIC_GOOGLE_CLOUD_LOCATION` | No | The [location](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#project-location-and-workspace-resolution) in the request URL. Defaults to `global` |
| `ANTHROPIC_GOOGLE_CLOUD_BASE_URL` | No | Replaces the base URL that Claude Code builds from the project, location, and workspace ID, for example with the address of an [LLM gateway](../13-Enterprise-Admin/llm-gateway.md). Claude Code appends the API path, such as `/v1/messages` |
| `CLAUDE_CODE_SKIP_ANTHROPIC_GOOGLE_CLOUD_AUTH` | No | Set to `1` when a gateway attaches the Google credentials itself, so that Claude Code sends no Google access token |

## [](#claude-code-features-that-aren’t-available)Claude Code features that aren’t available

With Claude Models on Google Cloud (Anthropic managed), the features you can’t use include:

- [Fast mode](fast-mode.md#use-fast-mode-on-claude-models-on-google-cloud-anthropic-managed) in the Code tab of [Claude Desktop](../16-Mobile-Desktop/desktop.md)
- [Remote Control](remote-control.md) and [cloud sessions](claude-code-on-the-web.md)
- [MCP connectors from claude.ai](../06-MCP-Tools/General/mcp.md#use-mcp-servers-from-claude-ai)
- [Channels](channels.md)
- The [`/design-sync` and `/import` commands](commands.md#all-commands)
- [Server-managed settings](../13-Enterprise-Admin/server-managed-settings.md). To enforce settings for your team, use [managed settings](../13-Enterprise-Admin/managed-settings.md) on each machine instead

To see other features that are unavailable or partially supported, select the **Google Cloud (Anthropic managed)** tab in the [feature availability summary](feature-availability.md#summary-by-provider).

## [](#auto-mode-checks)Auto mode checks

In [auto mode](permission-modes.md#eliminate-prompts-with-auto-mode), Claude Code asks Claude Models on Google Cloud (Anthropic managed) by default to check Claude’s actions before they run. For what happens in a session without the checks, see [Server-side classifier review](permission-modes.md#server-side-classifier-review). To confirm the checks are running for the main conversation, use the test that matches how you connect:

- **Directly**: on Claude Code v2.1.319 or later, send a prompt in auto mode and wait for the reply. Then run `/status` and look for `Enabled` in the **Auto mode server** row.
- **Through a gateway or proxy**: follow [Debug auto mode checks](../13-Enterprise-Admin/llm-gateway-protocol.md#debug-auto-mode-checks).

## [](#troubleshooting)Troubleshooting

If Claude Code asks you to log in, or the `API provider` line in `/status` doesn’t contain `on Google Cloud`:

- Make sure `CLAUDE_CODE_USE_ANTHROPIC_GOOGLE_CLOUD` is `1`
- Make sure `claude --version` prints 2.1.307 or later
- Remove `CLAUDE_CODE_USE_BEDROCK`, `CLAUDE_CODE_USE_FOUNDRY`, and `CLAUDE_CODE_USE_ANTHROPIC_AWS` from your shell and your [settings files](settings.md#find-or-create-your-settings-files)

`CLAUDE_CODE_USE_VERTEX` can stay set. After you change a variable, restart Claude Code. If `/status` doesn’t show the change, see [A value you set is ignored](settings.md#a-value-you-set-is-ignored).

### [](#no-workspace-id-found)`No workspace ID found`

Set `ANTHROPIC_GOOGLE_CLOUD_WORKSPACE_ID` to your [workspace ID](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#find-your-workspace-id), then restart Claude Code. Ignore the `workspaceId` constructor option that the message mentions. It’s for developers who call Anthropic’s SDK from their own code.

### [](#no-project-was-given)`No project was given`

Set `ANTHROPIC_GOOGLE_CLOUD_PROJECT` to your Google Cloud project ID, then restart Claude Code.

### [](#could-not-load-google-cloud-credentials)`Could not load Google Cloud credentials`

Repeat step 1 of [Set up Claude Code](#set-up-claude-code), with a new key if you use a service account key file.

### [](#google-cloud-credentials-expired-or-invalid)`Google Cloud credentials expired or invalid`

If the message tells you to refresh your Google Cloud credentials, repeat step 1 of [Set up Claude Code](#set-up-claude-code). With a service account key file, use a new key.

### [](#google-cloud-authentication-failed)`Google Cloud authentication failed`

Follow the steps for [`Google Cloud credentials expired or invalid`](#google-cloud-credentials-expired-or-invalid). If that doesn’t clear the error:

- **Project**: in `/status`, make sure the `GCP project` line names your project. If it names another project, or there’s no such line, follow [`No project was given`](#no-project-was-given)
- **Workspace**: in `/status`, make sure the `Workspace ID` line shows your workspace ID. If it shows another, follow [`No workspace ID found`](#no-workspace-id-found)
- **IAM role**: make sure the Google account or service account that runs Claude Code has `roles/claude.user` or `roles/claude.admin` on the project in the `GCP project` line. To grant the role, use [the service’s grant command](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#before-making-api-calls), or ask a project admin to grant it
- **Service**: make sure the `claude.googleapis.com` service is enabled on the project in the `GCP project` line. To enable it, follow [the service’s account setup steps](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md#set-up-your-account), or ask a project admin to enable it

## [](#related-resources)Related resources

- [Claude Models on Google Cloud (Anthropic managed)](../04-API-Reference/Guides/build-with-claude-claude-models-on-google-cloud-anthropic-managed.md): account setup, IAM roles, billing, data retention, and feature support
- [Enterprise deployment overview](third-party-integrations.md): the other ways to deploy Claude Code, and proxy and gateway setup
- [Model configuration](model-config.md): model aliases, pinning a model version, and restricting which models users can select


Claude Platform on AWS


Google Cloud's Agent Platform
