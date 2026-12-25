---
title: "MCP tunnel certificate requirements in Claude Enterprise"
source_url: https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/certificate-requirements
description: "The requirements that your own CA and server certificate must meet."
updated: 2026-12-18
---

# MCP tunnel certificate requirements in Claude Enterprise

These requirements apply to [your own certificates](certificates.md). A successful upload doesn’t prove that your certificate authority (CA) meets them all, so also [check any server certificate](manage-your-certificates.md#check-a-server-certificate) that you issue from it.

## CA certificate requirements

Rows that name a [certificate option](certificates.md#how-your-own-certificates-work) apply only to it. For a new CA, use ECDSA P-384.

| Item | Requirement |
| --- | --- |
| File | One PEM-encoded certificate of at most 8 kB |
| Type | A private, self-signed root |
| Use | Dedicated to the tunnel |
| Validity | Within its validity period |
| Validity, **Your own CA** | More than 90 days remain (see [Replace your own CA](replace-the-ca.md#replace-your-own-ca)) |
| Signature | SHA-256 or stronger |
| Key, **Your own CA** | ECDSA only (no passphrase) |
| Key, **Your own server certificate** | RSA (2,048 bits or larger) or ECDSA |
| ECDSA curve | Named curve P-256, P-384, or P-521 |
| `BasicConstraints` | `CA:TRUE`, marked critical |
| `KeyUsage` | Includes `keyCertSign` |
| `SubjectKeyIdentifier` | Present |

Two kinds of CA don’t meet the type requirement:

* **Intermediate CA:** It uploads without an error, but each request fails when the tunnel has no other CA.
* **Publicly trusted root:** Anthropic refuses it.

## Server certificate requirements

These requirements apply only when you issue the server certificate.

| Item | Requirement |
| --- | --- |
| Files | `tls.crt` and `tls.key`, both PEM-encoded |
| Issuer | Signed directly by a CA that is active on the tunnel (added and not revoked or expired) |
| Validity | Within its validity period |
| Signature | SHA-256 or stronger |
| Key | RSA (2,048 bits or larger) or ECDSA on the named curve P-256, P-384, or P-521 |
| Key passphrase | None |
| `AuthorityKeyIdentifier` | Present and matches the CA’s `SubjectKeyIdentifier` |
| Subject Alternative Name | Either a DNS name for each [route’s hostname](overview.md#how-mcp-tunnels-work) or the wildcard `*.<your-tunnel-domain>`, which covers all routes |
| `ExtendedKeyUsage` | Includes `serverAuth`, if the extension is present |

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
- [Releases](releases.md): Versions and digests.
