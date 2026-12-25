---
title: "MCP tunnel releases in Claude Enterprise"
source_url: https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/releases
description: "The supported releases with the versions and digests of the Helm chart, the tunnel client image, and the proxy image."
updated: 2026-12-18
---

# MCP tunnel releases in Claude Enterprise

Each release of the [tunnel stack](overview.md#how-mcp-tunnels-work) is listed under its chart version, which `helm list -n mcp-tunnel` shows for an install made with `helm`. On Docker Compose, find your release by the image digests in the deployment directory’s `.env` file.

Before you deploy, [verify the release](setup.md#verify-the-release). That step is the same on Helm and Docker Compose. To move an install to a later release, follow [Upgrade to a new release](migration.md#upgrade-to-a-new-release).

If you already have a research preview tunnel in claude.ai, first read [Upgrading from research preview](migration.md#upgrading-from-research-preview). The page for such a tunnel shows a **Beta** badge or **Beta token**, or has no **Connect tokens** section.

## Supported releases

Anthropic supports Helm chart 3.0.0 and later. It also supports the images of those releases. Anthropic gives notice before it raises this minimum.

## 3.0.0

Released December 15, 2026. This is the first published release of Helm chart 3 and of the [reference Docker Compose file](setup-docker-compose.md#write-docker-composeyaml).

| Component | Name | Version | Digest |
| --- | --- | --- | --- |
| Helm chart | `tunnel` | `3.0.0` | `sha256:0a37c8cdadc366611c92db24d0c13bb616484d036acf7454b1d275fe9d92aa17` |
| Proxy image, which also runs the setup component | `tunnel-gateway` | `v1.0.0` | `sha256:c146ff0fe686494319ef97252d598165e0ae04f75ab0be15b1639bb4db176593` |
| Tunnel client image | `tunnel-client` | `v0.4.9` | `sha256:c2c8d7e0b49f5cd892d76e9912d87a7c543d929425637d7d2fa7a57d1444f94b` |

The images are for `linux/amd64` and `linux/arm64`. A certificate authority (CA) that the setup component creates uses ECDSA P-384.

## More on MCP tunnels

- [How MCP tunnels work](overview.md): Get access and follow a request’s path.
- [Set up with Helm](setup.md): Deploy on Kubernetes and test a tool call.
- [Set up with Docker Compose](setup-docker-compose.md): Deploy on a Linux host and test a tool call.
- [Expiry and renewal](maintain.md): Track when tokens and certificates expire.
- [Migration](migration.md): Upgrade a release or leave research preview.
- [Troubleshooting](troubleshooting.md): Match a symptom or an error to its fix.

## More reference

- [Configuration](configuration.md): Proxy settings and chart values.
- [Network requirements](network-requirements.md): Hostnames, ports, and forward proxy settings.
- [Limits and credentials](limits.md): Credential lifetimes and maximums.
- [Security model](security.md): What a tunnel protects and what remains.
- [Setup repairs](repairs.md): Run setup again or revoke an unused CA.
- [Wrong domain or ID](correct-a-domain-or-id.md): Correct the value that setup stored.
