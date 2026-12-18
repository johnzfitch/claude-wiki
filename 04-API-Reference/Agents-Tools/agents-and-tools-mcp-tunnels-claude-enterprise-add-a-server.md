---
title: "Add an MCP server to a tunnel in Claude Enterprise - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/add-a-server"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-18T06:27:29Z"
tags: ["api", "enterprise", "mcp"]
---

2.  [Claude Enterprise](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md)

# Add an MCP server to a tunnel in Claude Enterprise

Add a route for another MCP server to a running tunnel, and add the server as a custom connector.

To serve another MCP server, you add a route to your [tunnel stack](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#how-it-works), and an Owner (Owner or Primary Owner) adds a connector in claude.ai. If the server has a route but no connector, only [add the connector](#add-the-connector).

If you already have a research preview tunnel in claude.ai, first read [Upgrading from research preview](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md#upgrading-from-research-preview). The page for such a tunnel shows a **Beta** badge or **Beta token**, or has no **Connect tokens** section.

## Add the route

The tunnel stack needs at least one [route to a server](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#how-it-works). Each route follows these rules:

- **Name:** Use lowercase letters, digits, and hyphens.
- **Internal URL:** Use the form `scheme://host:port` with no path. An `https://` URL also needs `include_system_cas` or a mounted `ca_file` from the [proxy settings](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#proxy-settings).
- **Server:** Route only to MCP servers that [require OAuth](agents-and-tools-mcp-tunnels-claude-enterprise-security.md#require-authentication) and, if sign-in needs it, to their authorization server. That server needs a route for [OAuth sign-in through a tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-oauth.md) if it’s inside your network or its source-IP allowlist blocks Anthropic.

With [more than 100 routes](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#tunnel-limits), the tunnel client can’t connect, and none of its routes work.

To add the route, follow these steps on each cluster or host that runs the tunnel stack. With Argo CD, turn off automated sync for these steps.

1.  1

    ### Check the proxy’s server certificate

    A wildcard certificate, such as the one from the setup component, covers the route’s new hostname. With any other kind, [renew your server certificate](agents-and-tools-mcp-tunnels-claude-enterprise-manage-your-certificates.md#renew-your-server-certificate) with one that also covers it.

2.  2

    ### Map the name to the server

    The route is one line, as in `docs: http://docs-mcp.example.corp:8080`.

    
    A route exposes each path on its internal host and port to Claude and to any process that can reach the proxy.

    Add the route for your deployment:

    - **Helm, Argo CD, or `kubectl apply`:** Add it under `gateway.config.routes` in your chart values.
    - **Docker Compose:** Add it under `routes` in `config/mcp-proxy.yaml`, and add its name under `servers` in `config/tunnel-client.yaml`, as in `- name: docs`.

3.  3

    ### Check the proxy settings

    All routes share the [proxy settings](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#proxy-settings), so keep what your other servers need. Reuse any existing `upstream` key, and read a dot as a nested key. Make each change that applies under `gateway.config` in your chart values, or in `config/mcp-proxy.yaml` on Docker Compose:

    | If the route uses | Change |
    |----|----|
    | `https://` with a public certificate authority (CA) or one that you added to the proxy’s image | Set `upstream.tls.include_system_cas` to `true`. |
    | `https://` with any other private CA | Set `upstream.tls.ca_file` to a bundle that holds this CA, mounted in the proxy’s container as the proxy settings show. Keep any CA that’s already in the bundle. |
    | An address outside the allowed ranges, by default the RFC 1918 private ranges | Add the narrowest range that covers it to `upstream.allowed_ips`. The list replaces the default, so include the ranges that your other servers use. |

    With the Helm chart’s [egress policy](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#egress-policy) on, the top-level value `networkPolicy.egress.mcpServers` also needs the server. The first entry ends the default rule that allows all pods in the release’s namespace, so if the list is empty, add your other servers too.

4.  4

    ### Apply the change

    [Apply the change](agents-and-tools-mcp-tunnels-claude-enterprise-apply-a-change.md#apply-a-change) to the running tunnel stack.

## Add the connector

Each MCP server needs one custom connector. Its URL joins the route name, the tunnel domain from the tunnel’s page, and the server’s path, as in `https://docs.abc123.tunnel.anthropic.com/mcp`.

If the OAuth authorization server is inside your network or its source-IP allowlist blocks Anthropic, first find its case:

- **No route on the tunnel:** [Set up OAuth sign-in](agents-and-tools-mcp-tunnels-claude-enterprise-oauth.md) in place of the following steps.
- **A route and no [split metadata](agents-and-tools-mcp-tunnels-claude-enterprise-oauth.md#publish-split-metadata):** [Set the Tunnel OAuth configuration](agents-and-tools-mcp-tunnels-claude-enterprise-oauth.md#set-the-tunnel-oauth-configuration) in place of the following steps.
- **A route and split metadata:** Check that `authorization_servers` in this MCP server’s `/.well-known/oauth-protected-resource` lists that route’s hostname, or sign-in can fail. If it does, continue. If it doesn’t, edit that document as step 4 of [Publish split metadata](agents-and-tools-mcp-tunnels-claude-enterprise-oauth.md#publish-split-metadata) shows.

Give an Owner the connector URL, the [authentication settings](https://claude.com/docs/connectors/custom/add-unlisted#choose-authentication-settings) to choose, and any OAuth client ID. To add the connector, the Owner then follows these steps:

1.  1

    ### Start a custom connector

    In claude.ai, go to **Organization settings \> Connectors** and click **Add** or **Add connector**. Select the custom connector option. If the dialog asks for a type, select **Web**.

2.  2

    ### Enter the URL, name, and authentication settings

    Enter the connector URL, check or enter the name, and then choose the authentication settings.

3.  3

    ### Add the connector

    Leave **Tunnel OAuth configuration** off and click **Add**.

To confirm that the route works, [test the tunnel with a tool call](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#test-the-tunnel-with-a-tool-call).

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

[PreviousCertificate requirements](agents-and-tools-mcp-tunnels-claude-enterprise-certificate-requirements.md)[NextOAuth sign-in](agents-and-tools-mcp-tunnels-claude-enterprise-oauth.md)
