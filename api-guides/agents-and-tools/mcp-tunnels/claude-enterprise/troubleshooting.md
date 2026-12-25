---
title: "MCP tunnel troubleshooting in Claude Enterprise"
source_url: https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/troubleshooting
description: "Fix MCP tunnel problems: token and setup errors, a tunnel client that won't connect, stalled rollouts, routing and certificate failures, and OAuth errors."
updated: 2026-12-18
---

# MCP tunnel troubleshooting in Claude Enterprise

Find your symptom, or look up a message in [Errors in claude.ai](#errors-in-claudeai), [Setup errors](#setup-errors), [Tunnel client errors](#tunnel-client-errors), or [Proxy errors](#proxy-errors). An Owner (Owner or Primary Owner) opens the tunnel’s page from [**Organization settings > Tunnels**](https://claude.ai/admin-settings/tunnels) in claude.ai.

For a research preview tunnel in claude.ai (its page shows a **Beta** badge or **Beta token**, or has no **Connect tokens** section), these instructions apply only on release 3.0.0 or later. On an earlier release, follow [Upgrading from research preview](migration.md#upgrading-from-research-preview) or contact your Anthropic account team.

Unless a step says otherwise, these rules apply:

* **Helm:** Commands use `values.yaml` and the name `mcp-tunnel`.
* **Docker Compose:** Commands run in the install’s deployment directory.
* **An install with [another install name](configuration.md#install-names):** Use that name in place of `mcp-tunnel` in each of its steps and commands, including on linked pages.
* **Argo CD or `kubectl apply` (including Kustomize):** Follow the Helm instructions wherever your tool has none of its own.

## Adding the connector fails, or no tools appear

To find where the connector’s request stops, check each point on its path in order:

**1. The tunnel stack is connected**

Check the tunnel client’s connection, the first point in [Find where a request failed](check-a-tunnel.md#find-where-a-request-failed). **Ready** on the tunnel’s page doesn’t show it.

**2. The tunnel is in the connector’s organization**

Check that this organization lists it under **Tunnels**.

**3. The tunnel has a certificate**

While the tunnel’s page shows **Needs certificate**, Claude sends the tunnel no requests.

**4. The connector URL’s subdomain matches a route in each install**

On Docker Compose, it must also be under `servers` in `config/tunnel-client.yaml`. If it doesn’t match, correct the URL or [add the route](add-a-server.md#add-the-route). A request for an unknown name doesn’t reach the proxy.

**5. The connector URL has the right path**

Check that the connector URL includes your MCP server’s path, such as `/mcp`.

## The tunnel client never connects

Run the tunnel client’s `doctor` command, and fix the check that fails.

**Helm**

Replace `<pod>` with a pod that isn’t Ready. If its status isn’t `Running`, follow [A rollout doesn’t finish](#a-rollout-doesnt-finish).

```bash
kubectl -n mcp-tunnel exec <pod> -c tunnel-client -- \
  /tunnel-client doctor --config /etc/tunnel-client/config/tunnel-client-config.yaml
```

**Docker Compose**

If the container isn’t running, look up the error from `docker compose logs tunnel-client` in [Tunnel client errors](#tunnel-client-errors).

```bash
docker compose exec tunnel-client /tunnel-client doctor --config /etc/tunnel-client/config.yaml
```

Match the result:

| Result | Fix |
| --- | --- |
| DNS or TCP fails | Compare your firewall rules with the stack’s [outbound connections](network-requirements.md#outbound-connections). |
| TLS fails | If a forward proxy intercepts TLS, use the fix for [`certificate signed by unknown authority`](#tunnel-client-errors). Otherwise, check the firewall. |
| `local proxy` fails | Look up the error from the proxy’s logs in [Proxy errors](#proxy-errors). On Docker Compose, also check that `proxy.url` in `config/tunnel-client.yaml` is `http://mcp-proxy:8080`. |
| The output or the tunnel client’s log holds an error message | Look it up in [Tunnel client errors](#tunnel-client-errors). |
| Each check passes | Check whether [the tunnel is at capacity](#the-tunnel-is-at-capacity) or the log shows [`exceeds limit 100`](#tunnel-client-errors), because `doctor` passes in both cases. |

## Helm install fails with a hook error

Don’t delete the `mcp-tunnel` Secret or its namespace, because the Secret can hold a certificate authority (CA) that is already on the tunnel.

**1. Correct the error**

Look up the error from `kubectl -n mcp-tunnel logs job/mcp-tunnel-setup` in [Setup errors](#setup-errors), and correct it. If the Job’s pod never started, correct what `kubectl -n mcp-tunnel describe pod <pod>` names.

**2. Try again**

[Run setup again](repairs.md#run-setup-again), which says when to use `helm uninstall`.

## A rollout doesn’t finish

On Helm, correct a stalled rollout immediately, because the old pods serve only until they restart. Match the status of a new pod:

| Status | Fix |
| --- | --- |
| `Init:Error` or `Init:CrashLoopBackOff` | Run `kubectl -n mcp-tunnel logs <pod> -c check`. For a certificate error, check the causes of [`tls handshake failed`](#proxy-logs-tls-handshake-failed). For any other error, correct the value that it names, and [apply the change](apply-a-change.md#deploy-the-change). |
| `CreateContainerConfigError` | Check that `tunnel.connectTokenSecret` names a Secret with a `connect-token` key. |
| `Init:0/1` | If the server certificate’s Secret or one of its keys is missing, [run setup again](repairs.md#run-setup-again) or [create `tunnel-tls` again](setup.md#set-up-the-certificates). |
| `Pending` | Check that the cluster has room for the pod that a rollout adds. |
| `CrashLoopBackOff` | Run `kubectl -n mcp-tunnel logs <pod> -c tunnel-client --previous` and the same command with `-c mcp-proxy`. Correct the value that the error names, and [apply the change](apply-a-change.md#deploy-the-change). |
| `Running` and not Ready | Check both [The tunnel client never connects](#the-tunnel-client-never-connects) and [The tunnel is at capacity](#the-tunnel-is-at-capacity). |
| Any other status | Correct what `kubectl -n mcp-tunnel describe pod <pod>` names. Then, [apply the change](apply-a-change.md#deploy-the-change). |

## An Argo CD sync fails at setup

Unless you already have, use the fix from [Setup errors](#setup-errors) to correct the error that `kubectl -n mcp-tunnel logs job/mcp-tunnel-setup` shows. If the fix runs setup again, follow it, and it sends you back here. Then, clear the failed sync:

**1. Delete what the sync left behind**

Delete the setup Job (with its log) and the other objects that the sync left behind.

```bash
kubectl delete job,sa,role,rolebinding,netpol -n mcp-tunnel \
  --field-selector metadata.name=mcp-tunnel-setup
```

With Argo CD, if an object stays, remove its `argocd.argoproj.io/hook-finalizer` finalizer, for example with `kubectl edit`.

**2. Start a new sync**

Sync again. If the new sync fails immediately with the first sync’s message, sync once more.

## Verification fails

Don’t install or run a chart or image that fails when you [verify the release](setup.md#verify-the-release). Match the error that cosign prints:

| Error | Fix |
| --- | --- |
| `tuf refresh failed` | Allow the connection to `tuf-repo-cdn.sigstore.dev`, or verify from another machine. |
| `no signatures found` | Check that cosign is version 3 or later, the address is the public one on `us-docker.pkg.dev`, and the digest matches [MCP tunnel releases](releases.md). Then, verify again. |
| Another error or, after those checks, `no signatures found` | Contact your Anthropic account team. |

## The tunnel is at capacity

A tunnel client refused at the limit waits and repeats `relay authenticated`.

**1. Look for the capacity line**

[Read the tunnel client’s log](check-a-tunnel.md#find-where-a-request-failed) without `--since`, and look for `relay reports this tunnel at capacity`. That line appears only in about the first minute of the wait. On Helm, an older line from a pod that shows `2/2` under `READY` needs no action.

**2. Make room if you find the line**

If you find it, stop a tunnel client that you don’t need, and stay below the limit in [Tunnel maximums](limits.md#tunnel-maximums). On Helm, you can lower `gateway.replicaCount` and [apply the change](apply-a-change.md#deploy-the-change).

If you have to run at the limit on Helm, change the [rollout strategy](configuration.md#rollout-strategy-at-the-tunnel-client-limit).

## The server certificate expired or didn’t renew

If all of `data/` was lost on Docker Compose (Docker can report `bind source path does not exist`), first [create the data directory again](repairs.md#create-a-lost-docker-compose-data-directory-again).

If the setup component issues the certificate, follow these steps in a cluster or on the [first host](several-installs.md#how-several-installs-work) to renew it. Two kinds of install skip them:

* **You issue the certificate:** [Renew your server certificate](manage-your-certificates.md#renew-your-server-certificate).
* **An added Docker Compose host copies it from the first host:** Don’t renew on the added host. If the first host’s certificate also needs renewal, renew it there. Then, [copy the new certificate](several-installs.md#copy-a-new-certificate-to-added-hosts).

**1. Finish setup**

If the last setup run failed, [run setup again](repairs.md#run-setup-again).

**2. Run the renewal**

**Helm**

```bash
kubectl -n mcp-tunnel create job renew-now --from=cronjob/mcp-tunnel-cert-renew
kubectl -n mcp-tunnel wait --for=condition=complete job/renew-now --timeout=120s
kubectl -n mcp-tunnel logs job/renew-now
kubectl -n mcp-tunnel delete job renew-now
```

**Docker Compose**

```bash
docker compose run --rm -T setup renew-cert --output=dir:/data --renew-before=720h
```

On success, the log shows `certificate renewal completed successfully`. With more than 30 days left, it shows `not yet due for renewal; skipping`.

**3. Run setup if the renewal asks for it**

If the log shows `setup did not finish the change to a new CA` or `run init first`, the fix depends on who created the CA:

* **The setup component:** [Run setup with a new token](repairs.md#run-setup-with-a-new-token).
* **You:** [Run setup again](repairs.md#run-setup-again), which needs no token.

Then, run the renewal again. It skips if setup issued a new certificate.

**4. Put the new certificate in use**

* **Helm:** Delete each pod that is still in `Init`, so it restarts.
* **Docker Compose:** [Copy the new certificate](several-installs.md#copy-a-new-certificate-to-added-hosts) to any added hosts.

**5. Correct the daily renewal**

Correct what stopped the daily renewal or this run:

* **Helm:** Read the logs of the CronJob’s failed Jobs, and check the `cert-renew` rule in [Egress policy](configuration.md#egress-policy).
* **Docker Compose:** Check the [renewal schedule](setup-docker-compose.md#schedule-certificate-renewal).

## Sign-in redirects to a tunnel address that doesn’t load

Give members’ browsers a sign-in URL that they can reach. [Choose how Claude finds the endpoints](oauth.md#choose-how-claude-finds-the-endpoints), and use that method. With a Tunnel OAuth configuration, set **Authorization endpoint** to the sign-in URL.

## Sign-in succeeds in the browser but the connector never connects

Send the token exchange through the tunnel, because the usual cause is a token endpoint that Claude can’t reach. Members have to connect again after these steps:

**1. Add the route**

[Route the authorization server through the tunnel](oauth.md#route-the-authorization-server-through-the-tunnel).

**2. Point the endpoints at the tunnel**

With an Owner, [set the Tunnel OAuth configuration](oauth.md#set-the-tunnel-oauth-configuration) with the route’s tunnel hostname in **Token endpoint** and in any **Registration endpoint**.

**3. Confirm the token exchange**

During a sign-in, confirm in the proxy’s log that the token request arrives and the authorization server answers it.

## A change to OAuth metadata doesn’t apply

Wait until Claude reads the metadata again at a sign-in, because you can’t clear its saved copy. The copy doesn’t affect the issuer and endpoints in a Tunnel OAuth configuration. With that method or split metadata, Claude saves the metadata of the MCP server and the authorization server together:

* **Both reads succeed:** At sign-in, Claude reads both again if the saved copy is more than 5 minutes old.
* **Either read fails:** Claude can keep using the saved copy for up to 24 hours, so a correction to either document, such as to `resource`, has to wait.

## Errors in claude.ai

An Owner sees these messages and states.

| What you see | Fix |
| --- | --- |
| **Creating tunnel tokens is turned off for this organization** | Ask your Anthropic account team how to allow new API keys, because connect tokens and setup tokens follow that setting. Existing tokens keep working until they expire, so ask before a connect token expires. |
| The **Token endpoint** field rejects the URL | Use a URL under `tunnel.anthropic.com` or on the origin of **Authorization endpoint**, because the field accepts no other. |
| The **Tunnels** page is missing from **Organization settings**, or its link opens another settings page | Check that you’re an Owner in an organization on the Enterprise plan and that no compliance configuration [rules out tunnels](overview.md#availability). If both hold, ask your Anthropic account team for [access to MCP tunnels](overview.md#get-access-to-mcp-tunnels). |
| A tunnel’s page has no **Connect tokens** section | Follow [Upgrading from research preview](migration.md#upgrading-from-research-preview), because the tunnel is from the research preview. |
| The **Tunnels** page allows only archiving and revoking | This is expected when your organization has lost the use of tunnels. |

### Limit of 10 tunnels reached

Removing a tunnel archives it, which is permanent. With the person who runs its tunnel stack, [remove a tunnel](remove-a-tunnel.md) that you don’t use, or ask your Anthropic account team about the limit. The message **This organization already has the maximum number of tunnels it may create** has the same fix.

### Limit of 2 certificates reached

When a CA is revoked, requests fail immediately on any install that still uses it, until an Owner adds it again or you replace it. With the person who runs the tunnel stack, [revoke an unused certificate](repairs.md#revoke-an-unused-certificate).

## Setup errors

When the setup component fails, it logs `init failed` with the cause. If a status such as 401 follows `registering certificate`, use the row for that status. After you correct the cause, [run setup again](repairs.md#run-setup-again), unless the entry gives another step.

* **Helm:** Read the log with `kubectl -n mcp-tunnel logs job/mcp-tunnel-setup`.
* **Docker Compose:** The log uses the Helm chart’s names. `tunnel.id` and `tunnel.domain` are `TUNNEL_ID` and `TUNNEL_DOMAIN` in `.env`, and each key of the `mcp-tunnel` Secret is a file in `data/`.

| Status or message | Fix |
| --- | --- |
| 400 with `maximum of 2 non-archived certificates` | [Make room for the new CA](#setup-fails-with-a-maximum-of-2-certificates). |
| 400 for an archived tunnel | Archiving is permanent, so set up a new tunnel. |
| 400 for a disabled or revoked customer-managed encryption key | Have the key turned on again. |
| 400 for your organization’s configuration, or 403 with `Tunnel management API is not enabled` | Contact your Anthropic account team. |
| 401 | Check whether a forward proxy removes the `anthropic-beta` header. If it does, make it pass the header. Otherwise, [run setup with a new token](repairs.md#run-setup-with-a-new-token). The setup token is no longer valid or is another credential, such as a connect token or a Developer API key. |
| 403 with `Permission denied` | [Run setup with a new token](repairs.md#run-setup-with-a-new-token). You stored another API key, or your plan or compliance configuration rules out tunnels. |
| 403 with another message | Check each restriction that your organization uses, because a new token doesn’t help. For the IP allowlist and Tenant Restrictions, use the fixes for [`HTTP 403 Forbidden`](#tunnel-client-errors). |
| 404 with `Tunnel not found` | Compare your tunnel ID with the tunnel’s page. If the IDs differ, correct yours. If they match, [run setup with a new token](repairs.md#run-setup-with-a-new-token). The setup token belongs to another tunnel. |
| 404 with another message | Use images that passed [Verify the release](setup.md#verify-the-release), and check that any forward proxy passes the `anthropic-beta` header. |
| 503 | Run setup again later with the same token. |
| `certificate signed by unknown authority` | Follow the forward proxy page from [Choose what the forward proxy inspects](forward-proxy.md#choose-what-the-forward-proxy-inspects). At **Continue the deployment**, use the case for a failed setup. |
| `it has no credential` | [Run setup with a new token](repairs.md#run-setup-with-a-new-token). |
| `Each tunnel has its own domain` | Compare your tunnel ID and domain with the tunnel’s page, and correct the wrong one. If both match, setup stored a wrong value, so [correct the wrong tunnel domain or ID](correct-a-domain-or-id.md#wrong-mcp-tunnel-domain-or-id-in-claude-enterprise). |
| `this release runs chart 2.x, and this is chart 3.x` | For chart 3 (`tunnel` in the chart address), follow [Upgrading from research preview](migration.md#upgrading-from-research-preview) with a new `values.yaml`. To stay on chart 2, use the address with `mcp-tunnel`, whatever your install’s name, and leave `tunnel.connectTokenSecret` out of your values. |

### Helm stops with `chart reference digest mismatch`

Don’t take the registry’s digest from the error, because it can belong to a replaced chart. Compare the chart version and the digest in your command with your records or with [MCP tunnel releases](releases.md). If both are correct, contact your Anthropic account team. For an urgent change meanwhile, remove `:<chart-version>` from the chart address and keep the digest that you verified.

### Setup fails with `the CA that you supply is not usable`

Meet the requirement that the rest of the message names. If that takes a new CA and no install uses the CA that setup refused, have an Owner revoke the refused CA. Do that before you add the new one, because a tunnel holds two CAs at most.

For a new CA, match your case:

* **Your CA can’t issue a server certificate for its full 90 days:** If it’s the CA in use, revoke nothing here. [Replace your own CA](replace-the-ca.md#replace-your-own-ca).
* **Any other case:** [Add the CA to the tunnel](manage-your-certificates.md#add-a-ca-to-the-tunnel) before you supply it.

On a first install, repeat **Your own CA** in the [Helm certificate setup](setup.md#set-up-the-certificates) or [Docker Compose certificate setup](setup-docker-compose.md#set-up-the-certificates) with the new CA.

### Setup fails with a maximum of 2 certificates

When a CA is revoked, requests fail immediately on any install that still uses it, until an Owner adds it again or you replace it. When the log shows `maximum of 2 non-archived certificates`, make room for the new CA:

**1. Make room**

With an Owner, [revoke an unused certificate](repairs.md#revoke-an-unused-certificate).

**2. Continue the setup**

If you removed the install whose setup failed, [add the cluster](several-installs.md#add-a-cluster) or [add the host](several-installs.md#add-a-host) again. Otherwise, [run setup again](repairs.md#run-setup-again).

**3. Confirm the fix**

[Test the tunnel with a tool call](check-a-tunnel.md#test-the-tunnel-with-a-tool-call).

## Tunnel client errors

These errors appear in the [tunnel client’s log](check-a-tunnel.md#find-where-a-request-failed), which calls Anthropic’s tunnel endpoints `relay`.

| Message | Fix |
| --- | --- |
| `certificate signed by unknown authority` | Follow the forward proxy page from [Choose what the forward proxy inspects](forward-proxy.md#choose-what-the-forward-proxy-inspects). At **Continue the deployment**, use the case for a running stack. |
| `HTTP 403 Forbidden` | Check each restriction that your organization uses, because a new token doesn’t help. Ask an Owner to add a missing egress address to the [IP allowlist](network-requirements.md#ip-allowlist). On a forward proxy, allow WebSocket upgrades, and include the tunnel’s organization in any [Tenant Restrictions](../../../../help/team-security/enforce-network-level-access-control.md) list. |
| `HTTP 503 Service Unavailable` or `authentication service unavailable` | Wait for the tunnel client to retry. A new token doesn’t help. |
| `exceeds limit 100` | Remove routes, move some to another tunnel, or ask your Anthropic account team about the [route limit](limits.md#tunnel-maximums). |
| `is below minimum supported version` | For a research preview tunnel on a release before 3.0.0, follow [Upgrading from research preview](migration.md#upgrading-from-research-preview). Otherwise, [upgrade to the latest release](migration.md#upgrade-to-a-new-release). |
| `relay disconnected, reconnecting` | This line is expected, because Anthropic can close a connection at any time, such as during its own deployments. The tunnel client reconnects by itself, and new requests use another open connection. If the `attempt` value keeps rising, all connections stay down for more than 1 minute, or a pod stops being Ready, follow [The tunnel client never connects](#the-tunnel-client-never-connects). |

### The tunnel client logs `HTTP 401 Unauthorized`

Check the token’s status on the tunnel’s page, then [replace the connect token](replace-a-connect-token.md). If you stored a setup token or another kind of key, it stays valid. Revoking it cuts off anything else that uses it, so check for other uses, then revoke it.

### The tunnel client logs `invalid credential`

Correct the cause that applies:

* **The connect token belongs to another tunnel:** [Replace the connect token](replace-a-connect-token.md). The old token is on the other tunnel’s page; revoke it only if no install there uses it.
* **Your tunnel ID differs from the tunnel’s page:** [Correct the wrong tunnel domain or ID](correct-a-domain-or-id.md#wrong-mcp-tunnel-domain-or-id-in-claude-enterprise).
* **The tunnel is archived:** Archiving is permanent, so create a new tunnel with the [Helm setup](setup.md) or [Docker Compose setup](setup-docker-compose.md).
* **It’s a research preview tunnel for chart 2 or earlier, marked “This is a beta tunnel”:** Follow [Upgrading from research preview](migration.md#upgrading-from-research-preview).
* **Your plan or compliance configuration rules out tunnels:** Contact your Anthropic account team.

## Proxy errors

These errors appear in the [proxy’s log](check-a-tunnel.md#find-where-a-request-failed). On Helm, a new pod logs startup errors in its `check` container. After you edit a setting, [apply the change](apply-a-change.md#deploy-the-change).

| Message | Fix |
| --- | --- |
| `no route for host` | On Docker Compose, add a route to `config/mcp-proxy.yaml` for each name under `servers` in `config/tunnel-client.yaml`. |
| `refused inner TLS handshake` | Compare `tunnel_domain` in the log line with the tunnel’s page. If they differ, [correct the wrong tunnel domain or ID](correct-a-domain-or-id.md#wrong-mcp-tunnel-domain-or-id-in-claude-enterprise). |
| `connection from a non-loopback address` | On Helm, check that `networkPolicy.ingress.enabled` is `true` and that your cluster’s network plugin enforces NetworkPolicy. Something other than the pod’s tunnel client connected to the proxy. On Docker Compose, the warning appears for each request. It’s expected when `peer_addr` is the address of the `tunnel-client` container. |

### Proxy logs `upstream connection failed` or `DNS lookup failed`

From the proxy’s pod or container, check the route’s host and port, DNS, and any firewall or network policy.

With the Helm chart’s [egress policy](configuration.md#egress-policy) on, the top-level value `networkPolicy.egress.mcpServers` also needs the server. The first entry ends the default rule that allows all pods in the release’s namespace, so if the list is empty, add your other servers too.

### Proxy logs `IP validation failed`

Check what the MCP server’s hostname resolves to, on the proxy’s host or, on Helm, from a pod in the cluster.

```bash
dig +short docs-mcp.example.corp
```

Keep IP validation on. Only if the address is legitimate, [allow another address range](configuration.md#allow-another-address-range).

### Proxy logs `request completed` with status 421 or a redirect

Correct the server’s settings or the connector URL, because the proxy returns the server’s response unchanged:

* **The server returns 421:** Add the host and port of the route’s internal URL, such as `docs-mcp.example.corp:8080`, to the server’s allowed hosts. The server refuses the `Host` header, which holds them.
* **The server returns 301, 302, 307, or 308:** Put the final path in the connector URL, including any trailing slash.

If the server builds its public URL from `Host` or forwarding headers, set the tunnel hostname in the server’s configuration. The proxy removes `Cookie`, `Forwarded`, `X-Forwarded-*`, `X-Real-IP`, and similar request headers, and it adds no forwarding headers.

### Proxy logs `tls handshake failed`

A single line during a reconnect is expected. When the line repeats for each request, Anthropic rejects the proxy’s certificate, so check each of these causes:

| Cause | Fix |
| --- | --- |
| The CA isn’t active on the tunnel | [Print the CA fingerprint](check-a-tunnel.md#print-the-ca-fingerprint), and compare it with **Certificates** on the tunnel’s page. If your own CA was never added, ask an Owner to [add the CA to the tunnel](manage-your-certificates.md#add-a-ca-to-the-tunnel). If the CA was revoked or has expired, [replace the tunnel’s CA](replace-the-ca.md). |
| The route name has an underscore | The connector URL changes with the name. Rename the route with hyphens, because a wildcard certificate doesn’t cover an underscore. Then, [apply the change](apply-a-change.md#deploy-the-change), and [add the connector](add-a-server.md#add-the-connector) with the new URL. |
| The server certificate expired | Follow [The server certificate expired or didn’t renew](#the-server-certificate-expired-or-didnt-renew). |
| Your own certificate misses a requirement | [Check the server certificate](manage-your-certificates.md#check-a-server-certificate), and [renew your server certificate](manage-your-certificates.md#renew-your-server-certificate) with one that passes. |

## Debugging tips

If a fix doesn’t work, first review your log lines, because logs can hold sensitive data. Then, send your Anthropic account team the tunnel ID and domain, the time of the failure, the [`doctor` output](#the-tunnel-client-never-connects), and the log lines.

## More on MCP tunnels

- [How MCP tunnels work](overview.md): Get access and follow a request’s path.
- [Set up with Helm](setup.md): Deploy on Kubernetes and test a tool call.
- [Set up with Docker Compose](setup-docker-compose.md): Deploy on a Linux host and test a tool call.
- [Migration](migration.md): Upgrade a release or leave research preview.

## Reference

- [Configuration](configuration.md): Proxy settings and chart values.
- [Network requirements](network-requirements.md): Hostnames, ports, and forward proxy settings.
- [Limits and credentials](limits.md): Credential lifetimes and maximums.
- [Security model](security.md): What a tunnel protects and what remains.
- [Setup repairs](repairs.md): Run setup again or revoke an unused CA.
- [Releases](releases.md): Versions and digests.
- [Wrong domain or ID](correct-a-domain-or-id.md): Correct the value that setup stored.
- [Certificate requirements](certificate-requirements.md): Rules for your CA and server certificate.
