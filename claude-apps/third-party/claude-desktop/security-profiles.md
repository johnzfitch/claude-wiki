---
title: "Recommended security profiles"
source_url: https://claude.com/docs/third-party/claude-desktop/security-profiles
description: "Start your Claude Desktop on 3P configuration from a Standard, Restricted, or Locked down example, and see which connections remain when locked down."
updated: 2027-01-02
---

# Recommended security profiles

A security profile is a set of [configuration keys](configuration.md) that an administrator can start from for Claude Desktop on third-party (3P). These profiles are examples, not built-in presets. Adjust them for your environment, and add the inference-provider keys for your cloud to the profile you choose.

On a Claude apps gateway, and before Claude Desktop 19.28495.0, write `allowedEgressHosts` under its [earlier name](configuration.md#earlier-names-of-six-keys), `coworkEgressAllowedHosts`.

## Standard profile

Recommended for most enterprise deployments. Telemetry and auto-updates stay on so Anthropic can diagnose issues and ship fixes; users can extend Claude Desktop with their own connectors.

| Key | Value |
| --- | --- |
| [`deploymentOrganizationUuid`](configuration.md#deploymentorganizationuuid) | `<your-org-uuid>` |
| [`autoUpdaterEnforcementHours`](configuration.md#autoupdaterenforcementhours) | `24` |
| [`isDesktopExtensionSignatureRequired`](configuration.md#isdesktopextensionsignaturerequired) | `true` |
| [`otlpEndpoint`](configuration.md#otlpendpoint) | `<your-collector>` |

## Restricted profile

For regulated environments that need to control what users can connect Claude Desktop to, while keeping Anthropic supportability.

| Key | Value |
| --- | --- |
| [`deploymentOrganizationUuid`](configuration.md#deploymentorganizationuuid) | `<your-org-uuid>` |
| [`deploymentMode`](configuration.md#deploymentmode) | `3p` |
| [`disableDeploymentModeChooser`](configuration.md#disabledeploymentmodechooser) | `true` |
| [`disableNonessentialTelemetry`](configuration.md#disablenonessentialtelemetry) | `true` |
| [`disableNonessentialServices`](configuration.md#disablenonessentialservices) | `true` |
| [`isLocalDevMcpEnabled`](configuration.md#islocaldevmcpenabled) | `false` |
| [`isDesktopExtensionEnabled`](configuration.md#isdesktopextensionenabled) | `false` |
| [`allowedWorkspaceFolders`](configuration.md#allowedworkspacefolders) | `[{"path":"~/Documents/Claude"}]` |
| [`allowedEgressHosts`](configuration.md#allowedegresshosts) | `["*.example.corp"]` |
| [`otlpEndpoint`](configuration.md#otlpendpoint) | `<your-collector>` |

## Locked down profile

For air-gapped or maximally restricted environments. **The app's own traffic goes only to your inference endpoint and OTLP collector**, plus `downloads.claude.ai` for the VM bundle and Claude CLI binary at session start unless you deploy the [offline installer](offline-installation.md), plus GitHub and a repository's `origin` for Code sessions.

* **Code sessions**: the app reads pull request status from GitHub with the user's own `gh` sign-in, and fetches from `origin`.
* **Virtual machine**: Claude's virtual machine still [checks for its own updates](firewall.md#updates-inside-the-virtual-machine) directly.
* **Shell commands**: Code sessions on Windows, and on Linux without Claude Code's sandbox dependencies, [run shell commands unsandboxed](code-sandbox.md#where-the-sandbox-runs), so those commands can reach any host your network allows. To prevent that, [turn off Code](code.md#turn-off-code) on those devices.
* **Logs and updates**: with this profile, Anthropic receives no telemetry or logs from the app and does not deliver updates, so your team owns log collection and update distribution.
* **Conversation content**: on Microsoft Foundry, the Claude models behind your inference endpoint run in an Anthropic-operated service, so conversation content still reaches Anthropic-operated infrastructure under this profile, as described under [Data handling by provider](overview.md#data-handling-by-provider). The same is true on the Claude API, Claude Platform on AWS, and Claude Models on Google Cloud (Anthropic managed).

| Key | Value |
| --- | --- |
| [`deploymentMode`](configuration.md#deploymentmode) | `3p` |
| [`disableDeploymentModeChooser`](configuration.md#disabledeploymentmodechooser) | `true` |
| [`disableEssentialTelemetry`](configuration.md#disableessentialtelemetry) | `true` |
| [`disableNonessentialTelemetry`](configuration.md#disablenonessentialtelemetry) | `true` |
| [`disableNonessentialServices`](configuration.md#disablenonessentialservices) | `true` |
| [`disableAutoUpdates`](configuration.md#disableautoupdates) | `true` |
| [`modelCatalogEnabled`](configuration.md#modelcatalogenabled) | `false` |
| [`isLocalDevMcpEnabled`](configuration.md#islocaldevmcpenabled) | `false` |
| [`isDesktopExtensionEnabled`](configuration.md#isdesktopextensionenabled) | `false` |
| [`skillCreationEnabled`](configuration.md#skillcreationenabled) | `false` |
| [`userPluginMarketplacesEnabled`](configuration.md#userpluginmarketplacesenabled) | `false` |
| [`userPluginUploadsEnabled`](configuration.md#userpluginuploadsenabled) | `false` |
| [`scheduledTasksEnabled`](configuration.md#scheduledtasksenabled) | `false` |
| [`disabledBuiltinTools`](configuration.md#disabledbuiltintools) | `["WebSearch","WebFetch"]` |
| [`allowedEgressHosts`](configuration.md#allowedegresshosts) | `[]` |
| [`allowedWorkspaceFolders`](configuration.md#allowedworkspacefolders) | `[{"path":"~/Documents/Claude"}]` |
| [`otlpEndpoint`](configuration.md#otlpendpoint) | `<your-collector>` |
