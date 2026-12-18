---
title: "Replace an MCP tunnel connect token in Claude Enterprise - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/replace-a-connect-token"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-18T06:26:41Z"
tags: ["api", "cli", "enterprise", "mcp"]
---

2.  [Claude Enterprise](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md)

# Replace an MCP tunnel connect token in Claude Enterprise

Switch each install of a tunnel to a new connect token before an Owner revokes the old one.

The tunnel client in your [tunnel stack](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#how-it-works) reads the [connect token](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#tunnel-credentials) at startup and disconnects soon after it expires.

If the token leaked, [respond to the leaked credential](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-leak.md) instead, even on a research preview tunnel.

If you already have a research preview tunnel in claude.ai, first read [Upgrading from research preview](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md#upgrading-from-research-preview). The page for such a tunnel shows a **Beta** badge or **Beta token**, or has no **Connect tokens** section.

## Switch each install to a new token

An Owner (Owner or Primary Owner) opens the tunnel’s page from [**Organization settings \> Tunnels**](https://claude.ai/admin-settings/tunnels) in claude.ai. To get a new token, ask the Owner to do the following there:

1.  1

    ### Create the new token

    Create a token under **Connect tokens**. Each token needs its own name, so add the date.

2.  2

    ### Hand it over

    Send the token, which is shown once, through your secrets manager.

3.  3

    ### Leave the old token active

    Keep the old token, because an install of the stack disconnects when its token is revoked.

Then, record when the new token expires, and switch each install that uses the old one.

Unless a step says otherwise, these rules apply:

- **Helm:** Commands use `values.yaml` and the name `mcp-tunnel`.
- **Docker Compose:** Commands run in the install’s deployment directory.
- **An install with [another install name](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#use-another-name):** Use that name in place of `mcp-tunnel` in each of its steps and commands, including on linked pages.
- **Argo CD or `kubectl apply` (including Kustomize):** Follow the Helm instructions wherever your tool has none of its own.

HelmHelm

Helm with a secrets toolHelm with a secrets tool

Docker ComposeDocker Compose

Helm

If you create the token’s Secret yourself, use a new one:

1.  1

    ### Store the token in a new Secret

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

2.  2

    ### Switch to the new Secret

    Record the old name from `tunnel.connectTokenSecret` in your values. Set the new name there.

    [Apply the change](agents-and-tools-mcp-tunnels-claude-enterprise-apply-a-change.md#apply-a-change), and wait until no old pod is left and each new pod is Ready (connected to Anthropic).

    If the new pods don’t become Ready, keep the old token, set the old name again, and apply that change.

3.  3

    ### Check the Secret in use

    Print the connect token Secret that each pod reads.

    ``` shiki
    kubectl -n mcp-tunnel get pods -l app.kubernetes.io/instance=mcp-tunnel,app.kubernetes.io/component=gateway \
      -o jsonpath='{..env[?(@.name=="TUNNEL_TOKEN")].valueFrom.secretKeyRef.name}'
    ```

    

    Continue only if the output holds the new name and no other.

Helm with a secrets tool

If a secrets tool writes the token into the Secret, keep that Secret and restart the pods:

1.  1

    ### Write the new token

    Have the tool write the new token, and confirm that the Secret holds it.

2.  2

    ### Restart the pods

    Change `tunnel.tokenVersion` to any new value and [apply the change](agents-and-tools-mcp-tunnels-claude-enterprise-apply-a-change.md#apply-a-change). Wait until no old pod is left and each new pod is Ready.

Docker Compose

You briefly run a second tunnel client, so the tunnel must be below its [tunnel client limit](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#tunnel-limits). To switch the host to the new token, run all steps in one shell.

1.  1

    ### Store the new token

    This step replaces the stored token, so first make sure that your secrets manager holds the old one. Keep it there until it’s revoked.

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

    ### Start a second tunnel client

    The second tunnel client reads the new token.

    ``` shiki
    OLD=$(docker compose ps -aq tunnel-client)
    docker compose up -d --no-deps --no-recreate --scale tunnel-client=2 tunnel-client
    NEW=$(docker compose ps -aq tunnel-client | grep -v "$OLD")
    ```

    

3.  3

    ### Stop the old tunnel client

    This command removes the old tunnel client only if the new one has authenticated.

    ``` shiki
    sleep 5; docker logs "${NEW:?}" 2>&1 | grep "at capacity" ||
      { docker logs "$NEW" 2>&1 | grep "relay authenticated" && docker stop "$OLD" && docker rm "$OLD"; }
    ```

    

    Match the output:

    - **`relay authenticated`:** Continue.
    - **Nothing:** Run the command again.
    - **Nothing a second time or `at capacity`:** [Remove the second tunnel client](#if-the-second-tunnel-client-fails).

## Revoke the old token

Wait until no install uses the old token. After the Owner revokes it, don’t roll back to a revision that names an old Secret. To revoke the token and delete any old Secret, follow these steps:

1.  1

    ### Have the Owner revoke it

    Ask the Owner to find the token by its partial **Token** value and select **Revoke** in its three-dot menu.

2.  2

    ### Delete any old Secret

    In each cluster with a new Secret, delete the one whose name you recorded.

## If the second tunnel client fails

On Docker Compose, the old tunnel client keeps serving, but it reads the stored token if it restarts. Recover in the same shell:

1.  1

    ### Remove the second tunnel client

    Read the cause with `docker logs "$NEW"`, then run `docker rm -f "$NEW"`.

2.  2

    ### Restore the old token if needed

    If you can’t correct the cause immediately, store the old token again with the command in **Store the new token**.

3.  3

    ### Correct what failed

    Correct the cause. For `at capacity`, follow [The tunnel is at capacity](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md#the-tunnel-is-at-capacity).

4.  4

    ### Repeat the switch

    Start again at **Store the new token**.

## Reference



[Configuration](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md)

Proxy settings and chart values.



[Limits and credentials](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md)

Credential lifetimes and maximums.

[PreviousExpiry and renewal](agents-and-tools-mcp-tunnels-claude-enterprise-maintain.md)[NextCA](agents-and-tools-mcp-tunnels-claude-enterprise-replace-the-ca.md)
