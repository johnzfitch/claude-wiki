---
title: "Special cases for self-hosted upgrades - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/self-hosted/upgrade/special-cases"
category: "04-API-Reference/Other"
fetched_at: "2026-12-16T06:21:46Z"
tags: ["api", "docker"]
---

# Special cases for self-hosted upgrades

Copy page



Look up the extra upgrade work for particular Kubernetes, Docker Compose, database, sign-in, and network setups of self-hosted Claude Managed Agents.

Copy page





To request access to self-hosted Claude Managed Agents, contact your Anthropic account team. If you belong to a Claude Console organization that already has access, [sign in to the Claude Console](platform-claude-com-playground.md) and switch to that organization. Then reload this page.

Some setups need extra work when you [upgrade self-hosted Claude Managed Agents](managed-agents-self-hosted-upgrade.md). Unless a section says otherwise, do that work while the old release is still running and change settings only in the new release’s files.

## Kubernetes and Docker Compose

### Customized deployments

Each of these customizations adds a step to every upgrade:

- **A separate database role for migrations:** Your servers need privileges on new tables to start. Set `migrate.grantTo` in the server values file (Kubernetes) or `store.migrate_grant_to` in `compose.config.yaml` (Docker Compose) to the role that your servers use.
- **The egress gateway on Kubernetes:** Build and push the [egress gateway’s image](managed-agents-self-hosted-agent-identity.md#turn-on-the-gateway-on-kubernetes) with the same tag as the new release’s other images.
- **Your own sandbox image on Kubernetes:** Compare your Dockerfile with `kubernetes/sandbox/Dockerfile` in the new archive. Then, rebuild and push [your own sandbox image](managed-agents-self-hosted-call-the-api.md#what-an-image-of-your-own-needs). With an outdated image, sessions can lack features or fail to start.
- **Agent identity on Docker Compose:** Copy the `agent-identity` directory, which holds the key that signs agent tokens, to the new Compose directory. Use `cp -a` and add `sudo` if root owns the directory. Then, repeat your `volumes:` edit in the new `docker-compose.yml`.

### Autoscaled servers

**Applies if:** You autoscale your servers on Kubernetes, and you stop them for an upgrade, a rollback, or a restore.

The server’s usual `helm upgrade` command leaves them at zero replicas. To start them, run it twice in a row:

1.  Run the command with `--set server.autoscaling.enabled=false --set server.replicas=2` added. If it fails, keep those options when you retry.
2.  When the servers are ready, run it without those options to turn autoscaling back on. The number of servers briefly drops to one.

If Helm reports a conflict, follow the [fix for `.spec.replicas` conflicts](managed-agents-self-hosted-troubleshooting.md#replicas-conflict).

### Upgrade without an outage

**Applies if:** You upgrade from 0.17.0 to 0.18.0 on Kubernetes.

The old servers can keep answering clients during this upgrade, but there are trade-offs:

- **The backup misses later writes:** If you restore it, you lose everything that clients wrote after the backup started.
- **Open event streams end:** Clients need to reconnect.
- **Old servers might not restart:** If the upgrade fails after the migration, the remaining old servers keep working. One that stops might not start again.

To upgrade this way, skip the “Stop running work” step and continue from [Back up the database](managed-agents-self-hosted-upgrade.md#back-up-the-database).

### Volumes of deleted sessions

**Applies if:** You upgrade from 0.16.0 or earlier on Kubernetes.

The upgrade can permanently delete the `/workspace` volumes of sessions that were deleted or lost in a restore. To keep their files, copy them while the old release is still running:

1.  Find the sessions in the log of the dispatcher, which manages an environment’s sandboxes. Run this command for each environment with its namespace in place of `cma`:

    ``` shiki
    kubectl -n cma logs deployment/cma-dispatcher --since=6m \
      | grep "could not check the claim's session" | grep "403 Forbidden"
    ```

    

    Each line names a session after `session_id`. The dispatcher writes these lines every 5 minutes, so if a session is missing, wait and run the command again.

2.  Copy the files that you need from those sessions’ volumes with your own Kubernetes tools.

### Earlier object and command names

**Applies if:** You first installed 0.15.0 or earlier, which uses the name `cma-onprem` where later releases use `cma-server`.

#### Kubernetes object names

With `earlierNames: true` in the server values file, your objects keep their earlier names through every upgrade. When a command in these docs names one of the following objects, use your name for it:

| Object | Name in these docs | Your name |
|----|----|----|
| Server’s Deployment and Service | `cma-server` | `cma-onprem` |
| Migration Job | `cma-server-migrate` | `cma-onprem-migrate` |
| Each environment’s Job | `cma-server-environment-<name>` | `cma-onprem-environment-<name>` |
| Secret for the database password | `cma-server-db` | `cma-onprem-db` |
| Secret for the inference provider’s credential | `cma-server-upstream` | `cma-onprem-upstream` |
| Secret for the server API key and encryption key | `cma-server-keys` | `cma-onprem-server` |

The setting doesn’t affect the `cma-server` namespace or the `cma-server-image` image.

#### Service names for the egress gateway

Each sandbox values file that sets `egress.mode: gateway` must name the server’s two Services, or `helm upgrade` fails. With `earlierNames: true`, add these values:

```python
egress:
  gateway:
    serverService: cma-onprem
    serverEgressService: cma-onprem-egress
```



With `earlierNames: false`, use `cma-server` and `cma-server-egress` instead.

#### Command names in a rollback

When you roll back, use the old release’s names in your commands:

- **0.15.0 or earlier:** The `cma-server` Compose service is named `cma-onprem`.
- **0.14.0 or earlier:** The `cma-server-admin` command is named `cma-onprem-admin`.

### Earlier Compose paths

**Applies if:** You upgrade from 0.15.0 or earlier on Docker Compose, and you added your own Compose files or mounts.

The new release keeps its Compose files one level down in `compose` and uses different paths inside containers. Make these changes in the new `.env`, `compose.config.yaml`, and Compose files, or the server can’t find your files:

| What to change | From | To |
|----|----|----|
| Relative paths in your own Compose files | `./bin`, for example | `../bin` |
| The server’s service in your own Compose files | `cma-onprem` | `cma-server` |
| Container paths under `/etc` | `/etc/cma-onprem/` | `/etc/cma-server/` |
| Container paths under `/run` | `/run/cma-onprem/` | `/run/cma-server/` |

In a `volumes:` line, the container path comes after the first colon. Don’t rename the host path before that colon, or Docker mounts an empty directory.

## Database

### Connection strings

Check each connection string in your [database settings](managed-agents-self-hosted-configuration-reference.md#database).

If you upgrade from 0.17.0 or earlier, the migration or the server fails in these cases:

- **The migration connects through a pooler in transaction mode:** Give it a direct connection in `migrate.database.url` in the server values file (Kubernetes) or in `store.migrate_database_url` (Docker Compose).
- **The strings reach different databases:** If you set `store.control_database_url` or `store.listen_database_url`, point it at the same database as `store.database_url`.
- **A URL contradicts itself:** Its query, after the `?`, names a different user, password, host, port, or database than the rest of the URL. Keep the query’s value and delete the other.
- **A password in a `key=value` string has no quotes:** If another key follows `password` or `sslpassword`, put the password in single quotes. Escape any quote or backslash in it with a backslash.

## Sign-in and access

### An issuer that other organizations share

**Applies if:** You upgrade from 0.17.0 or earlier, and your identity provider has one `issuer_url` for all its customers. Google and GitHub Actions are examples.

People outside your organization can get valid tokens from such a provider, so only your `roles` entries keep them out. The new release refuses to start with some unsafe entries, but it doesn’t detect them all.

In the provider’s [issuer entry](managed-agents-self-hosted-configuration-reference.md#issuer-entries), delete `default_role` and every `roles` entry whose `group` contains `*` or `?`. Then, give roles only to your own callers:

- **Google:** Set `groups_claim: sub`, because Google’s tokens have no groups. Add a `roles` entry for each caller with their `sub` value in quotes as the `group`. Don’t match on `email`, because a personal account can have a company address.
- **Other providers:** Set `groups_claim` to a claim whose values only your callers hold, such as `repository_owner_id` on GitHub Actions.

### An issuer without HTTPS

**Applies if:** You upgrade from 0.17.0 or earlier, and an `issuer_url` starts with `http://`. The quickstart’s [mock sign-in provider](managed-agents-self-hosted-quickstart.md#try-the-console-on-your-server) is exempt.

The new release doesn’t start until your [identity provider](managed-agents-self-hosted-configure.md#single-sign-on) uses HTTPS. Your server records who owns a resource by the issuer entry’s `name` and the caller’s subject, which is the ID that `subject_claim` selects.



Keep the same provider, entry `name`, and subjects. Otherwise, callers can lose access to their own resources or take over someone else’s.

To move the issuer to HTTPS, follow these steps:

1.  Check that every caller has the same subject at the HTTPS address. If not, stop and follow the [documentation in the new archive](managed-agents-self-hosted.md#where-to-start).
2.  In your other services, add the HTTPS URL to every rule that matches the issuer’s URL. If you miss a deny rule, it silently stops applying. Check these places:
    - Your own authorization service’s rules and grants
    - Rules on the `actor_iss` claim of [agent tokens](managed-agents-self-hosted-configuration-reference.md#agent-identity)
    - Rules on headers that you fill with `from: creator_issuer`
    - Rules on `principal.issuer` in callback requests for [short-lived tokens](managed-agents-self-hosted-inference-provider.md#short-lived-tokens)
3.  Change the provider’s `iss` claim and the running release’s `issuer_url` at the same time. While they differ, your server refuses all of that provider’s tokens.
4.  Set the same `issuer_url` in the new release’s settings.

### Agent token claims

**Applies if:** You upgrade from 0.17.0 or earlier, and one of your services [verifies agent tokens](managed-agents-self-hosted-agent-identity.md#agent-identity).

The `sub` claim has a different format in the new release, so a deny rule on the old format silently stops applying. Match on `agent_id` instead. If your service trusts several issuers, match on `iss` too.

If a rule must use `sub`, have it match both its current value and the new format. The new format ends with `/issuers/<tenant>/agent/<agent-id>`, where `<tenant>` is normally `default`.

The new release also adds an `nbf` claim, set to 15 seconds before `iat`. If your service limits a token’s lifetime, measure it from `iat`. Don’t require `nbf` while you might still roll back, because the old release doesn’t send it.

## Keys and secrets

### The sample server API key

**Applies if:** You upgrade from 0.17.0 or earlier, and your server API key is the sample value `<pick-a-strong-server-api-key>`.

That value is publicly known, and the new release doesn’t start with it. Replace it on the running release while no session is running. After you restart your servers, clients that still send the sample key get a `401` error.

Kubernetes

Docker Compose

Kubernetes

1.  Generate a key with `openssl rand -hex 32`.
2.  Set it as `CMA_SERVER__API_KEY` in the `cma-server-keys` Secret. Change only that value, because the Secret also holds your encryption key. If your objects have the [earlier names](#object-names), the Secret is `cma-onprem-server`.
3.  Scale the server’s Deployment to zero. When its pods are gone, scale it back up.
4.  Give the key to your clients.

Docker Compose

1.  In the old Compose directory, run `docker compose logs --no-color > incident.log`. The restart erases the logs, which you need to check for misuse.
2.  Generate a key with `openssl rand -hex 32`.
3.  Set it as `CMA_SERVER__API_KEY` in both the old and the new `.env`.
4.  In the old Compose directory, run `docker compose up -d` to restart the server.
5.  Give the key to your clients.

In case someone used the sample key, [revoke any environment key](managed-agents-self-hosted-kubernetes.md#replace-an-environment-key-for-your-own-workers) that you don’t recognize. Check your agents and vault credentials for changes too. The [documentation in the new archive](managed-agents-self-hosted.md#where-to-start) has further checks for a leaked key.

## Network

### Proxies, firewalls, and model gateways

**Applies if:** You upgrade from 0.16.0 or earlier, and traffic to or from your server passes through a proxy, firewall, or model gateway.

#### Traffic to your server



On Kubernetes, the dispatcher that manages sandboxes can delete sessions’ files if you change its proxy or `ANTHROPIC_BASE_URL` while it runs.

To change either on Kubernetes, first stop `cma-dispatcher`. Start it again only after a request to read a session at that address returns `200`.

Requests to the new release can fail in these cases:

- **Your proxy or firewall has rules for `/cma-onprem/` paths:** Add the same rules for `/cma-server/`, which the new release calls. Keep the old rules too, because old sandboxes and the console on your server still use them.
- **A Kubernetes dispatcher’s `ANTHROPIC_BASE_URL` answers with a redirect:** Set it to your server’s final address, because the new dispatcher doesn’t follow redirects.

#### Traffic to your inference provider

Model calls from the new release can fail in these cases:

- **A proxy adds `cache_control` to model calls:** Turn off that behavior.
- **A proxy filters requests to the Claude API:** Allow the `anthropic-beta` header and the `thinking.block_binding` field.
- **An `anthropic-messages` model gateway rejects streaming:** Set `inference.gateway.streaming` to `false`.
- **An `anthropic-messages` model gateway rejects web tools:** Delete every `web_tools` setting. Your server then refuses agents that turn on a web tool.

## Next steps



[Upgrade self-hosted Claude Managed Agents](managed-agents-self-hosted-upgrade.md)

Return to the upgrade steps.



[Self-hosted Claude Managed Agents troubleshooting](managed-agents-self-hosted-troubleshooting.md)

Fix an upgrade that hangs or fails.
