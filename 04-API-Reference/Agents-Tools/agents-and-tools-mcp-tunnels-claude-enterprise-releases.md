---
title: "MCP tunnel releases in Claude Enterprise - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/releases"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-18T06:27:00Z"
tags: ["api", "enterprise", "mcp"]
---

2.  [Claude Enterprise](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md)

# MCP tunnel releases in Claude Enterprise

The supported releases with the versions and digests of the Helm chart, the tunnel client image, and the proxy image.

Each release of the [tunnel stack](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#how-it-works) is listed under its chart version, which `helm list -n mcp-tunnel` shows for an install made with `helm`. On Docker Compose, find your release by the image digests in the deployment directory’s `.env` file.

Before you deploy, [verify the release](agents-and-tools-mcp-tunnels-claude-enterprise-setup.md#verify-the-release). That step is the same on Helm and Docker Compose. To move an install to a later release, follow [Upgrade to a new release](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md#upgrade-to-a-new-release).

If you already have a research preview tunnel in claude.ai, first read [Upgrading from research preview](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md#upgrading-from-research-preview). The page for such a tunnel shows a **Beta** badge or **Beta token**, or has no **Connect tokens** section.

## Supported releases

Anthropic supports Helm chart 3.0.0 and later. It also supports the images of those releases. Anthropic gives notice before it raises this minimum.

## 3.0.0

Released December 15, 2026. This is the first published release of Helm chart 3 and of the [reference Docker Compose file](agents-and-tools-mcp-tunnels-claude-enterprise-setup-docker-compose.md#write-docker-compose-yaml).

| Component | Name | Version | Digest |
|----|----|----|----|
| Helm chart | `tunnel` | `3.0.0` | `sha256:0a37c8cdadc366611c92db24d0c13bb616484d036acf7454b1d275fe9d92aa17` |
| Proxy image, which also runs the setup component | `tunnel-gateway` | `v1.0.0` | `sha256:c146ff0fe686494319ef97252d598165e0ae04f75ab0be15b1639bb4db176593` |
| Tunnel client image | `tunnel-client` | `v0.4.9` | `sha256:c2c8d7e0b49f5cd892d76e9912d87a7c543d929425637d7d2fa7a57d1444f94b` |

The images are for `linux/amd64` and `linux/arm64`. A certificate authority (CA) that the setup component creates uses ECDSA P-384.

## More on MCP tunnels



[How MCP tunnels work](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md)

Get access and follow a request’s path.

[Set up with Helm](agents-and-tools-mcp-tunnels-claude-enterprise-setup.md)

Deploy on Kubernetes and test a tool call.

[Set up with Docker Compose](agents-and-tools-mcp-tunnels-claude-enterprise-setup-docker-compose.md)

Deploy on a Linux host and test a tool call.



[Expiry and renewal](agents-and-tools-mcp-tunnels-claude-enterprise-maintain.md)

Track when tokens and certificates expire.



[Migration](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md)

Upgrade a release or leave research preview.



[Troubleshooting](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md)

Match a symptom or an error to its fix.

## More reference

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



[Wrong domain or ID](agents-and-tools-mcp-tunnels-claude-enterprise-correct-a-domain-or-id.md)

Correct the value that setup stored.

[PreviousWrong domain or ID](agents-and-tools-mcp-tunnels-claude-enterprise-correct-a-domain-or-id.md)[NextFiles API](../Guides/build-with-claude-files.md)
