---
title: "MCP tunnels in Claude Enterprise - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/overview"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-18T06:26:40Z"
tags: ["api", "enterprise", "mcp"]
---

# MCP tunnels in Claude Enterprise

Let your organization’s members use your private MCP servers from claude.ai.

In Claude Enterprise, an [MCP tunnel](agents-and-tools-mcp-tunnels-overview.md) lets you add a private [Model Context Protocol (MCP)](https://claude.com/docs/connectors/building/mcp) server as a [custom connector](https://claude.com/docs/connectors/custom/add-unlisted#add-a-connector-by-url). To use the server from the Messages API or Claude Managed Agents, set up a separate [MCP tunnel on Claude Platform](agents-and-tools-mcp-tunnels-claude-platform-overview.md).

If you already have a research preview tunnel in claude.ai, first read [Upgrading from research preview](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md#upgrading-from-research-preview). The page for such a tunnel shows a **Beta** badge or **Beta token**, or has no **Connect tokens** section.

## Get access to MCP tunnels

Anthropic turns on MCP tunnels for each organization separately. No one in your organization can turn them on in claude.ai. You need the Enterprise plan, and some compliance configurations [rule out tunnels](#availability).

The only way to get access is to ask your Anthropic account team. Include your organization ID from [**Organization settings \> Organization and access**](https://claude.ai/admin-settings/organization).

On these pages, an Owner is a member with the Owner or Primary Owner role. After your organization has access, an Owner sees **Tunnels** in **Organization settings**. Organizations in the claude.ai research preview already have that page. They still need to ask for access before they upgrade.

## How MCP tunnels work

To connect an MCP server, an Owner creates a tunnel and its tokens in claude.ai under [**Organization settings \> Tunnels**](https://claude.ai/admin-settings/tunnels). Your infrastructure team uses the tokens to run the tunnel stack in your network: a few containers from Anthropic’s published images. The Owner then adds a connector under **Organization settings \> Connectors**.

Each tunnel has a tunnel domain, such as `abc123.tunnel.anthropic.com`. The stack has a route to each MCP server. You give each route a name, which becomes a subdomain of the tunnel domain. The route points to the server’s internal HTTP or HTTPS URL. With the route name `docs` and the server’s path `/mcp`, the connector URL is `https://docs.abc123.tunnel.anthropic.com/mcp`.

An install is one deployment of the stack in a cluster or on a host. A typical install has three parts:

- **`tunnel-client`, the tunnel client:** Opens outbound connections to Anthropic with a connect token.
- **`mcp-proxy`, the proxy:** Matches each request’s hostname to a route.
- **`setup`, the setup component:** Creates the proxy’s server certificate and the certificate authority (CA) that signs it. It adds the CA to the tunnel with a setup token, so that Anthropic can verify the certificate. Scheduled runs renew the certificate.

The two tokens, the CA, and the server certificate are the [tunnel credentials](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#tunnel-credentials).

A tunnel serves only the organization that created it. TLS encrypts each request from Anthropic to the proxy. An `http://` route is unencrypted from the proxy to the MCP server.

To set up a tunnel, follow the guide for where you run the stack:

[Set up with Helm](agents-and-tools-mcp-tunnels-claude-enterprise-setup.md)

A tunnel from Kubernetes and a tested connector.

[Set up with Docker Compose](agents-and-tools-mcp-tunnels-claude-enterprise-setup-docker-compose.md)

A tunnel from your Linux host and a tested connector.

## Best practices

- **Require OAuth:** The tunnel doesn’t authenticate callers, so require [authentication on each MCP server](agents-and-tools-mcp-tunnels-claude-enterprise-security.md#require-authentication). If your authorization server is private too, [set up OAuth sign-in](agents-and-tools-mcp-tunnels-claude-enterprise-oauth.md) through the tunnel.
- **Plan for expiry:** [Track expiry dates](agents-and-tools-mcp-tunnels-claude-enterprise-maintain.md#track-expiry-dates) for tokens and certificates.
- **Replace tokens when people leave:** A token stays valid when the person who created or deployed it leaves. [Replace a connect token](agents-and-tools-mcp-tunnels-claude-enterprise-replace-a-connect-token.md) that they handled. Have an Owner revoke a setup token, and then [check the tunnel’s CAs](agents-and-tools-mcp-tunnels-claude-enterprise-security.md#monitor-changes).
- **Make long-running tools safe to repeat:** The [limits for MCP servers](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#limits-to-design-for) cover interrupted calls.

## Considerations

- **Network:** The stack needs [outbound connections](agents-and-tools-mcp-tunnels-claude-enterprise-network-requirements.md#outbound-connections) and can reach Anthropic through an HTTP [forward proxy](agents-and-tools-mcp-tunnels-claude-enterprise-forward-proxy.md).
- **Testing:** Only Claude can send requests to your tunnel domain, so test it from Claude, not a browser or `curl`.
- **Certificates:** The setup component uses the [tunnel certificate API](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#tunnel-certificate-api), which is in beta, unless you use [your own certificates](agents-and-tools-mcp-tunnels-claude-enterprise-certificates.md).

## Availability

MCP tunnels in claude.ai are available only on the Claude Enterprise plan. You can use them only after you [get access to MCP tunnels](#get-access). They aren’t available under some compliance configurations, such as the [HIPAA configuration](https://claude.com/docs/cowork/hipaa-setup).

## More on MCP tunnels

[Set up with Helm](agents-and-tools-mcp-tunnels-claude-enterprise-setup.md)

Deploy on Kubernetes and test a tool call.

[Set up with Docker Compose](agents-and-tools-mcp-tunnels-claude-enterprise-setup-docker-compose.md)

Deploy on a Linux host and test a tool call.



[Migration](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md)

Upgrade a release or leave research preview.



[Troubleshooting](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md)

Match a symptom or an error to its fix.

## Reference



[Configuration](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md)

Proxy settings and chart values.



[Network requirements](agents-and-tools-mcp-tunnels-claude-enterprise-network-requirements.md)

Hostnames, ports, and forward proxy settings.



[Limits and credentials](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md)

Credential lifetimes and maximums.



[Security model](agents-and-tools-mcp-tunnels-claude-enterprise-security.md)

What a tunnel protects and what remains.



[Setup repairs](agents-and-tools-mcp-tunnels-claude-enterprise-repairs.md)

Run setup again or revoke an unused CA.



[Releases](agents-and-tools-mcp-tunnels-claude-enterprise-releases.md)

Versions and digests.



[Wrong domain or ID](agents-and-tools-mcp-tunnels-claude-enterprise-correct-a-domain-or-id.md)

Correct the value that setup stored.



[Certificate requirements](agents-and-tools-mcp-tunnels-claude-enterprise-certificate-requirements.md)

Rules for your CA and server certificate.

[PreviousMCP tunnels reference](agents-and-tools-mcp-tunnels-reference.md)[NextMigration from earlier releases](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md)
