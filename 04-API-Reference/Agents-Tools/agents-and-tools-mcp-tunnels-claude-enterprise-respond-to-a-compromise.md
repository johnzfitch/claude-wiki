---
title: "Respond to a compromised MCP tunnel in Claude Enterprise - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-compromise"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-18T06:27:32Z"
tags: ["api", "connectors", "enterprise", "mcp"]
---

2.  [Claude Enterprise](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md)

# Respond to a compromised MCP tunnel in Claude Enterprise

Archive and replace a compromised tunnel, or check each tunnel after an Owner account compromise.

An intruder with the connect token and a certificate’s private key from your [tunnel stack](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#how-it-works) can run a proxy that Anthropic trusts and read your requests.

The response to a compromise shuts the tunnel down and replaces it.

## When to respond to a compromise

Respond to a compromise when you:

- Could have exposed both a [connect token and a setup token](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#tunnel-credentials)
- Could have exposed the private key of your certificate authority (CA) or server certificate, or the `mcp-tunnel` Secret or `data/` directory that can hold it
- Suspect an intruder in a cluster or host that runs the stack, or in an Owner’s account or session
- Checked each install’s CA fingerprint, and nobody can account for a CA or token on the tunnel
- Failed twice to revoke a leaked token

If you suspect an intruder in a cluster or host, respond for each tunnel that has an install there.

If the tunnel’s page shows a **Beta** badge or a **Beta token**, or has no **Connect tokens** section, first [respond for a research preview tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-leak.md#if-you-have-a-research-preview-tunnel). Skip this if those steps sent you here. If none of the cases applies, [respond to a leaked token](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-leak.md#respond-to-a-leaked-token) instead.

Otherwise, two people start the response together:

- **An Owner (Owner or Primary Owner)** starts at [Archive the tunnel](#archive-the-tunnel) and does the steps that name the Owner.
- **The engineer who runs the stack** starts at [Save the logs](#save-the-logs), does the others, and runs the commands in each cluster and host. After **Save the logs**, continue only for an archived tunnel, apart from the check of each tunnel.

If your organization doesn’t have [access to MCP tunnels](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#get-access), the tunnel’s page shows a **Tunnel token** instead of a banner or **Beta token**. Choose your steps by what you can do with that token:

- **You can show its value:** Follow the steps for “This is a beta tunnel.”
- **You can only rotate it:** Follow the steps for a **Beta token**.

## Archive the tunnel (Owner)



Archiving is permanent, and you add your connectors again afterward with new URLs.

If only an Owner’s account could be compromised, [check each tunnel](#if-an-owners-account-could-be-compromised) first, and archive only one with an unknown certificate or token. If no tunnel has one, stop here and tell the engineer. Do the later steps only for an archived tunnel.

Unless the tunnel is already archived, go to [**Organization settings \> Tunnels**](https://claude.ai/admin-settings/tunnels) and select **Archive** in the tunnel’s three-dot menu, which closes its connections. Then, tell the engineer.

If either case applies, [check each tunnel](#if-an-owners-account-could-be-compromised) before you continue:

- An Owner’s account could also be compromised. Secure it first.
- A cluster or host could be exposed, and the tunnel’s page showed “Use connect tokens for this tunnel” or a **Beta token**. If you have to check a tunnel on a release before 3.0.0, ask your Anthropic account team for the check, and revoke no certificate until then.

## Revoke the tunnel’s tokens (Owner)

Skip this step for a tunnel whose banner said “This is a beta tunnel.”

Archiving doesn’t revoke the tokens. On the **Tunnels** page, set **Status** to **All** and open the archived tunnel. Revoke each token under **Setup tokens** and **Connect tokens**. If a revoke fails, tell the engineer.

## Save the logs

Save the logs to `~/tunnel-logs.txt`. Use another file name for each further install or project. Spend 1 minute at most.

Unless a step says otherwise, these rules apply:

- **Helm:** Commands use `values.yaml` and the name `mcp-tunnel`.
- **Docker Compose:** Commands run in the install’s deployment directory.
- **An install with [another install name](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#use-another-name):** Use that name in place of `mcp-tunnel` in each of its steps and commands, including on linked pages.
- **Argo CD or `kubectl apply` (including Kustomize):** Follow the Helm instructions wherever your tool has none of its own.

HelmHelm

Docker ComposeDocker Compose

Helm

```python
for p in false true; do
  (umask 077; kubectl logs -n mcp-tunnel -l app.kubernetes.io/instance=mcp-tunnel --previous=$p \
    --all-containers --prefix --timestamps --tail=-1 --ignore-errors --request-timeout=20s >> ~/tunnel-logs.txt)
done
```



Docker Compose

```python
(umask 077; docker compose logs --timestamps > ~/tunnel-logs.txt)
```



If `docker compose ls -a` shows other projects from the deployment directory, repeat the command for each with `-p <name>` before `logs`.

Copy each file, which can hold sensitive data, to a safe system, but don’t delay the next step.

## Stop the tunnel stack immediately

Run these commands, which cut open calls, as soon as the Owner has archived the tunnel and not before. If you stop first, an attacker’s tunnel client could be the only one connected.

HelmHelm

Docker ComposeDocker Compose

Helm

With Argo CD, turn off automated sync first. With Argo CD or `kubectl apply`, leave out the `helm uninstall` line.

```python
kubectl delete deployment,replicaset -n mcp-tunnel -l app.kubernetes.io/instance=mcp-tunnel --cascade=orphan
kubectl delete pod -n mcp-tunnel --grace-period=1 \
  -l app.kubernetes.io/instance=mcp-tunnel,app.kubernetes.io/component=gateway
helm uninstall mcp-tunnel -n mcp-tunnel
kubectl -n mcp-tunnel get pods
```



If the last command lists a tunnel pod, run the commands again. Only these can stay:

- The `mcp-tunnel-setup` pods of a failed setup Job, until you delete the stored credentials
- With Argo CD, finished pods of the `mcp-tunnel-cert-renew` CronJob

Docker Compose

```python
docker compose down -t 0
```



Stop each other project from the deployment directory with `docker compose -p <name> down -t 0`.

If you haven’t copied the log files, copy them now.

## Remove the connectors (Owner)

Skip this step if this tunnel’s connectors are already removed. In [**Organization settings \> Connectors**](https://claude.ai/admin-settings/connectors), an Owner removes each custom connector that points at the tunnel domain.

## Notify Anthropic and investigate

Report and investigate the incident:

1.  1

    ### Notify Anthropic

    Contact your Anthropic account team, and report any revoke that failed.

2.  2

    ### Rotate OAuth tokens and secrets

    For each server that the tunnel routes to, including any authorization server, rotate the OAuth tokens and secrets that it issued.

3.  3

    ### Review the logs

    Review the saved logs and your MCP servers’ logs for unrecognized activity.

## Delete the stored credentials

To delete the credentials, follow these steps:

1.  1

    ### Decide what to keep and what to delete

    If your security team needs evidence, first put one copy in encrypted offline storage, and keep it. Include your own CA, if you deployed one, and each other backup in what you delete.

2.  2

    ### Handle what can still run

    If the tunnel’s banner said “This is a beta tunnel,” you don’t reuse its Helm values or Docker Compose directory. Handle what can still run:

    - **Docker Compose:** Remove the [daily renewal](agents-and-tools-mcp-tunnels-claude-enterprise-setup-docker-compose.md#schedule-certificate-renewal) unless you reuse the directory.
    - **Argo CD:** If you don’t reuse the Application, delete it, because automated sync brings the Deployment back.
    - **`kubectl apply`:** Delete the resources in this install’s manifests from the cluster.

3.  3

    ### Delete the credentials

    Delete the credentials so that a new install doesn’t use the CA again. Use the install’s own cluster context, name, and directory.

    HelmHelm
    Docker ComposeDocker Compose

    Helm

    With `kubectl -n mcp-tunnel get secrets`, find the `mcp-tunnel` Secret and each one that you created for a token, a CA, or a certificate.

    | Secret           | What it holds                              |
    |------------------|--------------------------------------------|
    | `mcp-tunnel`     | CA and server certificate, stored by setup |
    | `tunnel-connect` | Connect token                              |
    | `tunnel-setup`   | Setup token                                |
    | `tunnel-ca`      | Your own CA                                |
    | `tunnel-tls`     | Your own server certificate                |

    Change the `delete secret` command to name each one that you found. A name changes when you replace a connect token or your own CA.

    ``` shiki
    kubectl -n mcp-tunnel delete secret mcp-tunnel tunnel-connect
    kubectl -n mcp-tunnel get pods,secrets
    ```

    

    Check that the list shows nothing from this install, apart from any renewal pods that stay on Argo CD. If a failed setup Job or its pods remain, remove the Job and its objects.

    ``` shiki
    kubectl delete job,sa,role,rolebinding,netpol -n mcp-tunnel \
      --field-selector metadata.name=mcp-tunnel-setup
    ```

    

    With Argo CD, if an object stays, remove its `argocd.argoproj.io/hook-finalizer` finalizer, for example with `kubectl edit`.

    Docker Compose

    Delete `data/` by its full path to protect other directories with that name.

    ``` shiki
    sudo rm -r /path/to/mcp-tunnel/data
    ```

    

    When no install uses the CA, delete any backup of these credentials.

    Keep any evidence copy.

## Set up a new tunnel

To restore service, the Owner and the engineer follow these steps:

1.  1

    ### Rebuild what could be compromised

    If a cluster or host could be compromised, rebuild or replace it.

2.  2

    ### Choose your files

    Follow the first case that applies, if any:

    - **The old tunnel’s banner said “This is a beta tunnel”:** Use new files. On Helm, start from a new `values.yaml`, because chart 3 refuses the values and images of the research preview’s chart 2. On Docker Compose, use a new directory, because the old `.env` can hold the old token or key.
    - **You keep your Helm values or `.env`:** Read [Update the files that you reuse](#if-you-reuse-your-files).

3.  3

    ### Set up the new tunnel

    Follow the [Helm setup](agents-and-tools-mcp-tunnels-claude-enterprise-setup.md) or [Docker Compose setup](agents-and-tools-mcp-tunnels-claude-enterprise-setup-docker-compose.md). Use new tokens and a new CA, and add the connectors again.

### Update the files that you reuse

After the Owner creates the new tunnel and before you install, put its ID and domain in your files.

HelmHelm

Docker ComposeDocker Compose

Helm

Change `tunnel.id` and `tunnel.domain`, and set `tunnel.connectTokenSecret` to the new token’s Secret.

With Argo CD, make the changes in the Application and keep its name, which is safe to reuse because its stack is stopped. Record your [`setup.skip` value](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#argo-cd), then set `setup.skip: false`. After the first successful sync, restore your earlier value and automated sync.

Docker Compose

Change `TUNNEL_ID` and `TUNNEL_DOMAIN` in `.env`. Instead of the commands in [Prepare the deployment directory](agents-and-tools-mcp-tunnels-claude-enterprise-setup-docker-compose.md#prepare-the-deployment-directory), run `sudo install -d -m 0700 -o 65532 -g 65532 data` in your directory.

## Check each tunnel

Do this check when a step sends you here. If an Owner’s account could be compromised, secure it first. Then, check each active tunnel.



When a CA is revoked, requests fail immediately on any install that still uses it, until an Owner adds it again or you replace it.

Never add a CA again if its key could be exposed.

To check the tunnel’s certificates and tokens, the engineer lists the CAs that should be there, and the Owner compares:

1.  1

    ### List the CAs in use

    [Print the CA fingerprint](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#print-the-ca-fingerprint) of each install of the tunnel, including stopped ones and any that share a cluster or host. Use each install’s own name and cluster context on Helm or its own deployment directory on Docker Compose. An added host uses its first host’s CA.

2.  2

    ### Add any other CA that a proxy might still serve

    The Owner helps with this step.

    The proxy can use an old CA that the command doesn’t print. Add the old fingerprint from your records in either case:

    - A CA replacement failed or isn’t finished, or a CA was lost, and a proxy, including one on an added host, might still serve the old server certificate.
    - An install that has ever connected to this tunnel prints either nothing or a fingerprint that an Owner doesn’t find under **Certificates**.

    If you went back to the old CA, and a proxy, including one on an added host, might still serve a certificate from the new one, add the new CA’s fingerprint.

3.  3

    ### Allow for a CA that you have no record of

    A CA from the previous step, old or new, accounts for one certificate in the next step only if all of these are true:

    - A case in the previous step applies, including a return to the old CA.
    - A running proxy might still serve that CA.
    - You have no record of its fingerprint.

    If all three are true, the Owner revokes no certificate on the tunnel, contacts your Anthropic account team, and still checks the tokens.

4.  4

    ### Compare the list with the tunnel’s page (Owner)

    The engineer gives the list to the Owner, who compares **Certificates** with it and checks each token. Follow the first case that applies, if any:

    - **A certificate or token is unknown:** No cluster or host uses it, and no Owner recognizes it. Revoke it unless the previous step rules that out. In either case, [respond to a compromised MCP tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-compromise.md).
    - **Your CA was revoked:** Calls fail until the CA is replaced. If a connect token leaked, first have [new connect tokens](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-leak.md#deploy-new-connect-tokens) deployed. Then, ask the engineer to follow [If the CA was revoked](agents-and-tools-mcp-tunnels-claude-enterprise-replace-the-ca.md#if-the-ca-was-revoked).

Then, go back to the step that sent you here. A tunnel that failed the check needs no second check.

## Reference



[Configuration](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md)

Proxy settings and chart values.



[Security model](agents-and-tools-mcp-tunnels-claude-enterprise-security.md)

What a tunnel protects and what remains.

[PreviousLeaked credential](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-leak.md)[NextConfiguration](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md)
