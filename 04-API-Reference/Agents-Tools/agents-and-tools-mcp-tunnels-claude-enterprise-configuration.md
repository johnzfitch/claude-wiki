---
title: "MCP tunnel stack configuration in Claude Enterprise - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/configuration"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-18T06:26:46Z"
tags: ["api", "enterprise", "mcp"]
---

2.  [Claude Enterprise](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md)

# MCP tunnel stack configuration in Claude Enterprise

Proxy settings, Helm chart values, upgrade options, registries and images, install names, and Argo CD behavior for the tunnel stack.

After you edit a setting on a running install of the [tunnel stack](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#how-it-works), [apply the change](agents-and-tools-mcp-tunnels-claude-enterprise-apply-a-change.md#apply-a-change). On Argo CD or `kubectl apply`, follow the Helm instructions unless a section or tab names your tool.

If you already have a research preview tunnel in claude.ai, first read [Upgrading from research preview](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md#upgrading-from-research-preview). The page for such a tunnel shows a **Beta** badge or **Beta token**, or has no **Connect tokens** section.

## Proxy settings

These fields configure `mcp-proxy`, not a [forward proxy](agents-and-tools-mcp-tunnels-claude-enterprise-forward-proxy.md). Only `routes` is required. A dot marks a nested key. The proxy doesn’t start when its configuration holds an unrecognized key.

| Field | Default | Description |
|----|----|----|
| `routes` | None | A map from route name to `scheme://host:port` with no path |
| `upstream.allowed_ips` | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | The IPv4 addresses or ranges that the proxy can connect to (in place of the whole default list) |
| `upstream.tls.ca_file` | None | The path of a CA bundle that verifies `https://` routes |
| `upstream.tls.include_system_cas` | `false` | For `https://` routes, whether the proxy trusts public CAs and any CA that you added to the image |
| `log_level` | `info` | `debug`, `info`, `warn`, or `error` |

An `https://` route needs `include_system_cas: true` or `ca_file`, whose bundle you mount in the proxy’s container.

| Deployment | Where to set the fields | How to mount the bundle |
|----|----|----|
| Helm | Under `gateway.config` in `values.yaml` | `gateway.extraVolumes` and `gateway.extraVolumeMounts` |
| Docker Compose | In `config/mcp-proxy.yaml` | A read-only bind mount on the `mcp-proxy` service |

### Allow another address range

If the proxy logs [`IP validation failed`](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md#proxy-logs-ip-validation-failed) for an MCP server, allow the address only if it’s legitimate, such as one in a Kubernetes Service range outside RFC 1918.



IP validation is the proxy’s protection against server-side request forgery, and `0.0.0.0/0` or `disable_ip_validation` removes it.

Keep IP validation on, and allow the address in `upstream.allowed_ips`:

1.  1

    ### List the ranges

    Put the narrowest covering range in these lines. Also list each private range that your other servers use, such as `10.0.0.0/8`, because the list replaces the default ranges.

    ``` shiki
    upstream:
      allowed_ips:
        - 10.0.0.0/8
        - 100.64.12.0/22   # example: a cluster Service range outside RFC 1918
    ```

    

2.  2

    ### Add the lines to your configuration

    Merge the lines without adding a second `upstream` key:

    - **Helm:** Indented under `gateway.config` in `values.yaml`
    - **Docker Compose:** At the top level of `config/mcp-proxy.yaml`

3.  3

    ### Put the ranges in use

    [Apply the change](agents-and-tools-mcp-tunnels-claude-enterprise-apply-a-change.md#apply-a-change).

## Helm chart values

To read all values, run `helm show values` with the chart address from [Install the chart](agents-and-tools-mcp-tunnels-claude-enterprise-setup.md#install-the-chart). Don’t repeat a key in `values.yaml`, because Helm keeps only its last block and gives no warning.

| Case | Values |
|----|----|
| Tainted nodes | `tolerations` and, to keep the pods on those nodes, `nodeSelector` |
| Limited or default-deny egress | [Egress policy](#egress-policy) |
| Your own registry | [Private registry](#use-your-own-registry) |

### Egress policy

To limit the tunnel pods’ egress, set `networkPolicy.egress.enabled: true`. An empty `networkPolicy.egress.mcpServers` list allows all pods in the release’s namespace, and the first entry ends that default. List each server that you route to, including those in that namespace. The policy takes effect only if your network plugin enforces NetworkPolicy.

The sample in [Set the forward proxy’s address](agents-and-tools-mcp-tunnels-claude-enterprise-forward-proxy.md#set-the-address) shows `mcpServers` entries. Copy its other values only behind a forward proxy.

With default-deny egress in the cluster, also write your own rules for the chart’s other pods, by their `app.kubernetes.io/component` label:

| Label | Connections to allow |
|----|----|
| `setup` | DNS, the Kubernetes API server, and either `api.anthropic.com` on port 443 or your forward proxy |
| `cert-renew` | DNS and the Kubernetes API server |

## Helm upgrade options

`gateway.drainSeconds` sets how long a stopping tunnel client gives open calls to end: 60 seconds by default, 300 at most.

If you lost the chart digest, find the installed version and its digest with [MCP tunnel releases](agents-and-tools-mcp-tunnels-claude-enterprise-releases.md). Or, [upgrade to a new release](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md#upgrade-to-a-new-release).

### Rollout strategy at the tunnel client limit

If you must run at the [tunnel client limit](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#tunnel-limits) on Helm, use a strategy that stops an old pod before it starts a new one.



With this strategy and one replica, the cluster has no connection during a rollout, and it stays down if the new pod can’t connect.

Add `strategy` under the existing `gateway` key, and [apply the change](agents-and-tools-mcp-tunnels-claude-enterprise-apply-a-change.md#apply-a-change).

values.yaml



```python
gateway:
  strategy:
    type: RollingUpdate
    rollingUpdate: {maxSurge: 0, maxUnavailable: 1}
```

## Private registry

To run the tunnel stack from your own registry, follow these steps:

1.  1

    ### Verify before you copy

    [Verify the release](agents-and-tools-mcp-tunnels-claude-enterprise-setup.md#verify-the-release) at the public addresses.

2.  2

    ### Copy the release

    Copy the release by digest with a tool that keeps the digest, such as `crane copy`.

3.  3

    ### Use the copies

    Point your deployment at the copies:

    - **Docker Compose:** Set `PROXY_IMAGE` and `TUNNEL_CLIENT_IMAGE` in `.env`.
    - **Helm:** List your pull Secret under `imagePullSecrets`. Under `gateway.image` and `tunnel.client.image`, set only `repository`, so that the chart’s digests apply. For images that you [built for a forward proxy](agents-and-tools-mcp-tunnels-claude-enterprise-forward-proxy.md#add-the-ca-to-the-images), also set `digest`.

Copy the new images before each upgrade.

## Keep forward proxy images current

If you built images for a forward proxy, repeat only the five steps in [Add the forward proxy’s CA to the images](agents-and-tools-mcp-tunnels-claude-enterprise-forward-proxy.md#add-the-ca-to-the-images), including pinning the digests, at these times:

- **Before each upgrade:** Build on the new release, because an upgrade keeps the digests that you pinned.
- **Before the forward proxy’s CA changes:** Put both the old and the new certificate in `forward-proxy-ca.crt`, the only time that it holds two CAs. After you pin the digests, [apply the change](agents-and-tools-mcp-tunnels-claude-enterprise-apply-a-change.md#apply-a-change).
- **After the forward proxy’s CA changes:** Build, pin, and apply again with only the new certificate.

## Install names

If an existing install is named `mcp-tunnel`, leave it alone, because reusing its name can replace the running stack. Give the new install a name such as `mcp-tunnel-3`.

Keep `mcp-tunnel` in a Helm release name. Otherwise, the Deployment, Secret, and Job names start with `<release-name>-mcp-tunnel`, and these pages’ commands don’t find them.

For the new install only, use its name in place of `mcp-tunnel` in each step and command (in setup and later):

- **Helm:** Use it for the release and the namespace. The certificates’ Secret takes the same name. Work in a new directory, so that the existing install keeps its `values.yaml` and `rendered.yaml`.
- **Argo CD:** Use it for the Application and its namespace.
- **Docker Compose:** Use it for the deployment directory, which holds `docker-compose.yaml`, because Compose names a project after its directory.

## Setup runs on Argo CD

Each full sync runs the setup component, unless `setup.skip` is `true` or you use your own server certificate. The component stores the certificates in a Secret with the Application’s name.

Later syncs depend on [who creates the certificates](agents-and-tools-mcp-tunnels-claude-enterprise-certificates.md#choose-who-creates-the-certificates):

- **Setup token:** After its first successful run, the component makes no API call, so syncs work without the token.
- **Your own CA:** Keep the CA’s Secret out of the Application’s manifests, where a prune or cascading delete could remove it. After the first sync, set `setup.skip: true` in your chart values, and sync again. The component can’t check your CA or domain against the tunnel. As a result, a run after a change to the CA’s Secret or `tunnel.domain` can give running pods a certificate that the tunnel doesn’t trust.

With your own CA, run one full sync with `setup.skip: false` in each of these cases, then set it back to `true`:

- A new CA (at the sync in [Replace your own CA](agents-and-tools-mcp-tunnels-claude-enterprise-replace-the-ca.md#replace-your-own-ca))
- A new cluster
- The loss of the Secret that the component created
- A new tunnel ID or domain (at the sync that corrects a [wrong MCP tunnel domain or ID](agents-and-tools-mcp-tunnels-claude-enterprise-correct-a-domain-or-id.md#correct-a-wrong-tunnel-domain-or-id))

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

[PreviousCompromised tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-compromise.md)[NextNetwork requirements](agents-and-tools-mcp-tunnels-claude-enterprise-network-requirements.md)
