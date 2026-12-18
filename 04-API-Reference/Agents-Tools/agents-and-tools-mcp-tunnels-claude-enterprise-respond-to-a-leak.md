---
title: "Respond to a leaked MCP tunnel credential in Claude Enterprise - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/respond-to-a-leak"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-18T06:26:49Z"
tags: ["api", "enterprise", "mcp", "search"]
---

2.  [Claude Enterprise](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md)

# Respond to a leaked MCP tunnel credential in Claude Enterprise

Revoke a leaked setup or connect token, check the tunnel for changes, and deploy new tokens.

Whoever copies a connect token could take requests meant for your MCP servers.

To cut off that access, an Owner starts immediately on the tunnel’s page. The engineer who runs the [tunnel stack](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#how-it-works) does the steps that don’t name the Owner.

An Owner (Owner or Primary Owner) opens the tunnel’s page from [**Organization settings \> Tunnels**](https://claude.ai/admin-settings/tunnels) in claude.ai.

## When to respond to a leak

Respond to a leak when you:

- Find a [connect token or a setup token](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#tunnel-credentials) where others can read it
- Suspect that someone copied one

To choose your response, first check these cases in order:

- If the tunnel’s page shows a **Beta** badge or a **Beta token**, or has no **Connect tokens** section, start at [Respond for a research preview tunnel](#if-you-have-a-research-preview-tunnel).
- If both kinds of token or anything else could be exposed, such as stored keys, a host, or an Owner’s account, check [when to respond to a compromise](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-compromise.md#when-to-respond-to-a-compromise).

## Respond to a leaked token

These steps cover one kind of exposed token. The last applies only to a connect token.

### Revoke the token (Owner)



Each cluster or host that uses a revoked connect token disconnects until it gets a new one.

Find the token under **Setup tokens** or **Connect tokens** by its partial **Token** value, and select **Revoke** in its three-dot menu. If the revoke fails twice, [respond to a compromised MCP tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-compromise.md). Otherwise, continue, and don’t wait for a connect token’s [open connections to end](#considerations).

### Check the certificates and tokens

Until you revoke a setup token, its holder can add or revoke a certificate authority (CA). An added CA stays active after the revoke.

Unless a step says otherwise, these rules apply:

- **Helm:** Commands use `values.yaml` and the name `mcp-tunnel`.
- **Docker Compose:** Commands run in the install’s deployment directory.
- **An install with [another install name](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#use-another-name):** Use that name in place of `mcp-tunnel` in each of its steps and commands, including on linked pages.
- **Argo CD or `kubectl apply` (including Kustomize):** Follow the Helm instructions wherever your tool has none of its own.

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

### Deploy new connect tokens

For each cluster or host that used the leaked token, the Owner creates a token under **Connect tokens** and sends it through your secrets manager. The engineer deploys each one. On Helm, a Ready pod is connected.

HelmHelm

Helm with a secrets toolHelm with a secrets tool

Docker ComposeDocker Compose

Helm

If you store the token yourself, switch to a new Secret:

1.  1

    ### Record the old Secret’s name

    Record the old name from `tunnel.connectTokenSecret` in your values.

2.  2

    ### Create the new Secret

    Store the new connect token in a new Secret.

    ``` shiki
    (
      printf 'Connect token: '; read -rs TOKEN; echo
      [ -n "$TOKEN" ] && printf %s "$TOKEN" |
        kubectl -n mcp-tunnel create secret generic "tunnel-connect-$(date +%Y%m%d%H%M)" \
          --from-file=connect-token=/dev/stdin
    )
    ```

    

    `kubectl` prints the new Secret’s name.

3.  3

    ### Switch to the new Secret

    Set `tunnel.connectTokenSecret` to the new name. Don’t set the old name again or roll back to a revision that names it, because that Secret holds the leaked token.

    [Apply the change](agents-and-tools-mcp-tunnels-claude-enterprise-apply-a-change.md#apply-a-change), and wait until no old pod is left and each new pod is Ready (connected to Anthropic).

4.  4

    ### Check the Secret in use

    Print the connect token Secret that each pod reads.

    ``` shiki
    kubectl -n mcp-tunnel get pods -l app.kubernetes.io/instance=mcp-tunnel,app.kubernetes.io/component=gateway \
      -o jsonpath='{..env[?(@.name=="TUNNEL_TOKEN")].valueFrom.secretKeyRef.name}'
    ```

    

    Continue only if the output holds the new name and no other.

5.  5

    ### Delete the old Secret

    Delete the Secret that you recorded. Keep the `mcp-tunnel` Secret.

Helm with a secrets tool

If a secrets tool writes the token, keep the existing Secret, and never write the leaked token back:

1.  1

    ### Write the new token

    Have the tool write the new token, and confirm that the Secret holds it.

2.  2

    ### Restart the pods

    Change `tunnel.tokenVersion` to any new value and [apply the change](agents-and-tools-mcp-tunnels-claude-enterprise-apply-a-change.md#apply-a-change). Wait until no old pod is left and each new pod is Ready.

Docker Compose

1.  1

    ### Store the new token

    From the deployment directory, store the connect token in `data/connect-token`.

    ``` shiki
    (
      sudo -v && printf 'Connect token: ' && read -rs TOKEN; echo
      [ -n "$TOKEN" ] && printf %s "$TOKEN" |
        sudo install -m 0400 -o 65532 -g 65532 /dev/stdin data/connect-token &&
        sudo ls -l data/connect-token
    )
    ```

    

    The listing shows the current time and a size above zero.

2.  2

    ### Recreate the tunnel client

    Run `docker compose up -d --force-recreate --no-deps tunnel-client`.

3.  3

    ### Check the log

    Check that `docker compose logs tunnel-client` shows `relay authenticated` and no `at capacity` line. If it doesn’t, find the cause in [Tunnel client errors](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md#tunnel-client-connection).

If your CA was revoked, [replace the revoked CA](agents-and-tools-mcp-tunnels-claude-enterprise-replace-the-ca.md#if-the-ca-was-revoked) now.

## Respond for a research preview tunnel

For a [research preview tunnel in claude.ai](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md#upgrading-from-research-preview), go by the banner or token on its page, not the **Beta** badge.

If your organization doesn’t have [access to MCP tunnels](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#get-access), the tunnel’s page shows a **Tunnel token** instead of a banner or **Beta token**. Choose your steps by what you can do with that token:

- **You can show its value:** Follow the steps for “This is a beta tunnel.”
- **You can only rotate it:** Follow the steps for a **Beta token**.

### If the banner says “This is a beta tunnel”

To cut off the tunnel’s access after any leak, follow these steps, which archive it permanently:

1.  1

    ### Revoke the Tunnels API keys (Owner)

    On the **Tunnels** page, an Owner revokes each active Tunnels API key with **Manage keys** under **Tunnels API**.

2.  2

    ### Remove the connectors (Owner)

    In [**Organization settings \> Connectors**](https://claude.ai/admin-settings/connectors), an Owner removes each custom connector that points at the tunnel domain.

3.  3

    ### Archive the tunnel (Owner)

    
    Archiving the tunnel is permanent.

    The Owner archives the tunnel.

4.  4

    ### Notify Anthropic

    Contact your Anthropic account team. If the tunnel’s page showed no banner, also ask for [access to MCP tunnels](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#get-access). You need this access to set up a new tunnel.

To complete the response, also follow the first case that applies, if any:

- **A private key, cluster, or host could be exposed:** [Respond to a compromised MCP tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-compromise.md). Each of these counts as one of its cases, and it also covers an Owner’s account that could be exposed.
- **An Owner’s account could be exposed:** Secure it and [check each tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-compromise.md#if-an-owners-account-could-be-compromised).

### If the page says “Use connect tokens for this tunnel” or shows a Beta token

If you have to check a tunnel on a release before 3.0.0, ask your Anthropic account team for the check, and revoke no certificate until then.

To respond to the leak, follow each case that applies:

1.  1

    ### If the Beta token could be exposed

    It has no **Revoke**, so an Owner rotates it, which disconnects the tunnel clients that use it. The Owner also contacts your Anthropic account team.

2.  2

    ### If a Tunnels API key, cluster, host, or Owner’s account could be exposed

    On the **Tunnels** page, an Owner revokes each active key with **Manage keys** under **Tunnels API**. Then, in order, follow each case that applies:

    - **A cluster, host, or Owner’s account:** [Respond to a compromised MCP tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-compromise.md), which includes the check of each tunnel.
    - **A key:** Treat each tunnel’s Beta token as exposed, as in **If the Beta token could be exposed**. For a tunnel marked “This is a beta tunnel,” follow the [beta tunnel steps](#beta-tunnel). Then, [check each tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-compromise.md#if-an-owners-account-could-be-compromised).

3.  3

    ### If anything else could be exposed

    If a [compromise case](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-compromise.md#when-to-respond-to-a-compromise) applies, follow that page. Otherwise, [respond to a leaked token](#respond-to-a-leaked-token).

## Considerations

A revoked connect token can’t open new connections. Its open ones end within about 5 minutes or, during an outage of Anthropic’s token check, within 1 hour. Until then, the token’s holder can take your requests, which can fail, but can’t read them with only the token.

## Reference



[Configuration](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md)

Proxy settings and chart values.



[Security model](agents-and-tools-mcp-tunnels-claude-enterprise-security.md)

What a tunnel protects and what remains.

[PreviousYour server certificate](agents-and-tools-mcp-tunnels-claude-enterprise-manage-your-certificates.md)[NextCompromised tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-compromise.md)
