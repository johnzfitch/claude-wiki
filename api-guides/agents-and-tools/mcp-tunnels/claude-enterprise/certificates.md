---
title: "Your own certificates for MCP tunnels in Claude Enterprise"
source_url: https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/certificates
description: "Use your own certificate authority or server certificate with an MCP tunnel."
updated: 2026-12-18
---

# Your own certificates for MCP tunnels in Claude Enterprise

With your own certificates, you create the certificate authority (CA) and, optionally, the server certificate for the [tunnel stack](overview.md#how-mcp-tunnels-work)’s proxy. An Owner (Owner or Primary Owner) adds the CA in claude.ai, so the stack needs a connect token but no setup token and no access to `api.anthropic.com`.

## When to use your own certificates

Use your own certificates when you:

* Can’t give a deployment a setup token or access to `api.anthropic.com`
* Must keep the CA key out of the deployment, which requires your own server certificate
* Deploy with `kubectl apply` or Kustomize, which also requires your own server certificate
* Want several clusters to share one CA, which a setup token doesn’t allow

Use a [setup token](limits.md#tunnel-credentials) when none of these applies.

## How your own certificates work

The options differ in what you leave to the stack’s setup component.

| Option | Who creates and adds the CA | Where the CA key is | Who issues and renews the server certificate |
| --- | --- | --- | --- |
| Setup token | The setup component | In the deployment | The setup component |
| Your own CA | You, then an Owner | In the deployment | The setup component |
| Your own server certificate | You, then an Owner | In your own certificate system | You |

For a new install, follow a setup page from its start.

- [Set up with Helm](setup.md): Use Helm, Argo CD, `kubectl apply`, or Kustomize.
- [Set up with Docker Compose](setup-docker-compose.md): Deploy on a Linux host.

## Considerations

* **Server certificate:** If you issue it, you [check and renew the certificate](manage-your-certificates.md).
* **CA expiry:** Under any option, you [replace the CA](replace-the-ca.md) in time. For the deadline, see [Track expiry dates](maintain.md#track-expiry-dates).
* **Running installs:** To [change the certificate option](manage-your-certificates.md#change-the-certificate-option), a second install replaces the first.

## Availability

Your own certificates have the same [availability as MCP tunnels](overview.md#availability).

## Reference

- [Certificate requirements](certificate-requirements.md): Rules for your CA and server certificate.
- [Limits and credentials](limits.md): Credential lifetimes and maximums.
