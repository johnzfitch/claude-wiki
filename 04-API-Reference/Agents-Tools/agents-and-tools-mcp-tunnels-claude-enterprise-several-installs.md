---
title: "MCP tunnels on several clusters or hosts in Claude Enterprise - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/several-installs"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-18T06:26:50Z"
tags: ["api", "enterprise", "mcp"]
---

2.  [Claude Enterprise](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md)

# MCP tunnels on several clusters or hosts in Claude Enterprise

Serve one tunnel from more than one cluster or host, and add or remove an install.

One tunnel can run on several clusters or hosts, each with its own install of the [tunnel stack](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#how-it-works).

## When to use several clusters or hosts

Use several clusters or hosts when you:

- Want the tunnel to keep serving when one cluster or host stops
- Need to move the tunnel by adding an install and then removing the old one

If you already have a research preview tunnel in claude.ai, first read [Upgrading from research preview](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md#upgrading-from-research-preview). The page for such a tunnel shows a **Beta** badge or **Beta token**, or has no **Connect tokens** section.

## How several installs work

With two installs, a request can arrive at either one, because any connected tunnel client can receive it. Each install needs the same routes, and each MCP server must accept a request for a session that started through another install.

On Docker Compose, the first host is the one that you set up first. It ran the setup component, unless you use your own server certificate. An added host uses the first host’s server certificate and certificate authority (CA).

## Add a cluster

Read the [best practices for several installs](#best-practices), then deploy the Helm chart:

1.  1

    ### Meet the prerequisites

    Meet the [Helm prerequisites](agents-and-tools-mcp-tunnels-claude-enterprise-setup.md#prerequisites), including the new cluster’s IP allowlist entry and outbound connections.

2.  2

    ### Choose the replica counts

    Choose `gateway.replicaCount` (2 by default) for each cluster so that all installs total at most three tunnel clients, one for each pod or host. [Apply the change](agents-and-tools-mcp-tunnels-claude-enterprise-apply-a-change.md#apply-a-change) in each existing cluster whose count changes.

3.  3

    ### Follow the Helm setup

    From a new directory, follow the [Helm setup](agents-and-tools-mcp-tunnels-claude-enterprise-setup.md) from start to end with the count from step 2. The page marks each step that differs for another install of an existing tunnel.

## Add a host

An added Docker Compose host runs one tunnel client. Run three at most across all installs, as the [tunnel limits](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#tunnel-limits) explain. Meet the [Docker Compose prerequisites](agents-and-tools-mcp-tunnels-claude-enterprise-setup-docker-compose.md#prerequisites), including the host’s IP allowlist entry and outbound connections.

Then, to add the host, do these steps on it, and don’t run setup or schedule renewal there:

1.  1

    ### Prepare the deployment directory

    Take the `.env` values from the first host’s file.

    
    If the host already runs a tunnel stack from a directory named `mcp-tunnel`, use another [install name](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#use-another-name). The same name replaces that stack’s containers and can overwrite its files.

    Create the directory and its `.env` file with your tunnel ID, tunnel domain, and image digests.

    ``` shiki
    mkdir -p mcp-tunnel/config && cd mcp-tunnel
    cat > .env <<'EOF'
    TUNNEL_ID=tnl_01...
    TUNNEL_DOMAIN=abc123.tunnel.anthropic.com
    PROXY_IMAGE=us-docker.pkg.dev/anthropic-public-registry/images/tunnel-gateway@<gateway-digest>
    TUNNEL_CLIENT_IMAGE=us-docker.pkg.dev/anthropic-public-registry/images/tunnel-client@<client-digest>
    EOF
    sudo install -d -m 0700 -o 65532 -g 65532 data
    ```

    

2.  2

    ### Copy the first host’s files

    Copy `docker-compose.yaml`, `config/`, `data/tls.crt`, and `data/tls.key` from the first host.

3.  3

    ### Protect the TLS files

    Give both TLS files owner `65532` and mode `0600`. Delete any transfer copy.

4.  4

    ### Store a connect token

    Ask an Owner (Owner or Primary Owner) for a connect token named for this host.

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

5.  5

    ### Start the stack

    Run `docker compose up -d` and [check the connection](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#check-the-connection).

    [Test the tunnel with a tool call](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#test-the-tunnel-with-a-tool-call) until the `mcp-proxy` log of this host shows `request completed` with status `200` or `202`.

From now on, [copy each new certificate](#copy-a-new-certificate) to this host.

## Copy a new certificate to added hosts

When setup issues the server certificate, only the first host renews it (about every 60 days). Requests fail when a copy expires, so alert on each host’s [certificate expiry date](agents-and-tools-mcp-tunnels-claude-enterprise-maintain.md#renew-the-server-certificate). After each renewal or new CA, update one added host at a time:

1.  1

    ### Copy the TLS files

    Copy `data/tls.crt` and `data/tls.key` from the first host.

2.  2

    ### Protect the TLS files

    Give both TLS files owner `65532` and mode `0600`. Delete any transfer copy.

3.  3

    ### Load the new files

    [Create both containers again](agents-and-tools-mcp-tunnels-claude-enterprise-apply-a-change.md#apply-a-change), because a running proxy doesn’t see a file that `mv` or `install` replaced.

If you issue the certificate, [renew your server certificate](agents-and-tools-mcp-tunnels-claude-enterprise-manage-your-certificates.md#renew-your-server-certificate) on each host.

## Remove one cluster or host

For the last install, [remove the tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-remove-a-tunnel.md) instead. Otherwise, follow these steps to remove one install, and leave the tunnel and its connectors in place.

Unless a step says otherwise, these rules apply:

- **Helm:** Commands use `values.yaml` and the name `mcp-tunnel`.
- **Docker Compose:** Commands run in the install’s deployment directory.
- **An install with [another install name](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#use-another-name):** Use that name in place of `mcp-tunnel` in each of its steps and commands, including on linked pages.
- **Argo CD or `kubectl apply` (including Kustomize):** Follow the Helm instructions wherever your tool has none of its own.

1.  1

    ### Find out which installs share the CA

    [Print the CA fingerprint](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#print-the-ca-fingerprint) of each install of the tunnel, including stopped ones and any that share a cluster or host. Use each install’s own name and cluster context on Helm or its own deployment directory on Docker Compose. An added host uses its first host’s CA.

    Record each install’s fingerprint. Two cases differ:

    - **An added host:** Record each fingerprint of the first host whose certificate it uses.
    - **An install partway through a CA replacement:** Use the old CA’s fingerprint from your records and any new one that the command prints.

    Also record a CA that is still served after a return to the old CA or by an install that prints nothing. **Add an old CA that is still served** in [Revoke an unused certificate](agents-and-tools-mcp-tunnels-claude-enterprise-repairs.md#revoke-an-unused-certificate) describes both cases.

2.  2

    ### Move the CA if added hosts stay

    Skip this step unless you’re removing a first host and keeping added hosts that use its certificate.

    To make an added host the first host, copy everything in `data/` except `connect-token` to it from the first host, with the same owner and mode. Delete any transfer copy, but keep your [backup of `data/`](agents-and-tools-mcp-tunnels-claude-enterprise-setup-docker-compose.md#protect-the-data-directory).

    Then, move the [daily renewal](agents-and-tools-mcp-tunnels-claude-enterprise-setup-docker-compose.md#schedule-certificate-renewal) to that host. Finally, [create both containers again](agents-and-tools-mcp-tunnels-claude-enterprise-apply-a-change.md#apply-a-change) there.

3.  3

    ### Test a remaining install

    Skip this test only if calls already fail on every install. Repeat the test until the `mcp-proxy` log of a remaining install shows `request completed` with status `200` or `202`. Run the command with that install’s own cluster context, name, and directory.

    Test the tunnel with a member of your organization. The member finds the connector in their connector settings in claude.ai and clicks **Connect** to sign in, as [Add a connector by URL](https://claude.com/docs/connectors/custom/add-unlisted#add-a-connector-by-url) describes. Then, the member asks Claude to use one of the connector’s tools.

    Within 2 minutes of the call, run the following command.

    HelmHelm
    Docker ComposeDocker Compose

    Helm

    ``` shiki
    kubectl -n mcp-tunnel logs -l app.kubernetes.io/component=gateway \
      -c mcp-proxy --prefix --tail=-1 --since=2m | grep "request completed"
    ```

    

    Docker Compose

    ``` shiki
    docker compose logs --since 2m mcp-proxy | grep "request completed"
    ```

    

    Find the line with the connector’s hostname in `request_host`. Your MCP server’s response is in `status`:

    - **`200` or `202` at the time of the request:** The tunnel works.
    - **`401` before sign-in:** This is normal.
    - **No line or another status for the call:** [Find where the request failed](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#find-where-a-request-failed).

    With several clusters or hosts, read the log on each, and repeat the call until each one shows a new line, unless your procedure names the install to test.

4.  4

    ### Stop the departing install

    Use the install’s own cluster context, name, and directory.

    HelmHelm
    Docker ComposeDocker Compose

    Helm

    On Argo CD, turn off automated sync first. On Argo CD or `kubectl apply`, leave out `helm uninstall` and the `&&` before it.

    ``` shiki
    kubectl -n mcp-tunnel scale deployment/mcp-tunnel --replicas=0
    kubectl -n mcp-tunnel wait --for=delete pod --timeout=330s \
      -l app.kubernetes.io/instance=mcp-tunnel,app.kubernetes.io/component=gateway &&
      helm uninstall mcp-tunnel -n mcp-tunnel
    ```

    

    If the wait times out, check `kubectl -n mcp-tunnel get pods` for a stuck pod before you run the commands again.

    Without `helm uninstall`, finish the removal when the pods are gone:

    - **Argo CD:** Delete this install’s Application.
    - **`kubectl apply`:** Delete the resources in this install’s manifests from the cluster.

    Docker Compose

    Stop the tunnel client and remove the containers.

    ``` shiki
    docker compose stop tunnel-client && docker compose down
    ```

    

    Remove any [daily renewal](agents-and-tools-mcp-tunnels-claude-enterprise-setup-docker-compose.md#schedule-certificate-renewal) of this install from the host’s schedule.

    If `docker compose ls -a` shows other projects from this directory, repeat the stop command for each with `-p <name>` after both uses of `docker compose`.

5.  5

    ### Revoke its tokens

    If another install shares the connect token, keep that token until you replace it after the last step.

    Ask an Owner to find these tokens by name on the tunnel’s page and revoke them: this install’s own connect token and any setup token that it got.

6.  6

    ### Revoke its CA if nothing else uses it

    
    When a CA is revoked, requests fail immediately on any install that still uses it, until an Owner adds it again or you replace it.

    Leave each CA whose fingerprint you recorded for a remaining install or added host. Also leave any new CA that one of them still has to move to. Give the Owner this install’s other fingerprints to match and revoke under **Certificates**.

7.  7

    ### Delete its credentials

    Work on the departing install only. If you moved the CA, check that it’s on the new first host before you delete `data/`.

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

If another install shares the connect token, finish by [replacing the connect token](agents-and-tools-mcp-tunnels-claude-enterprise-replace-a-connect-token.md) there.

## Best practices

- **Connect tokens:** Give each install its own, so that revoking one keeps the others connected.
- **CAs:** Each install with a setup token adds a CA, and a tunnel holds at most two. To keep room for a CA replacement, share [your own CA](agents-and-tools-mcp-tunnels-claude-enterprise-certificates.md#choose-who-creates-the-certificates) between clusters.

## Reference



[Configuration](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md)

Proxy settings and chart values.



[Limits and credentials](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md)

Credential lifetimes and maximums.

[PreviousApply a change](agents-and-tools-mcp-tunnels-claude-enterprise-apply-a-change.md)[NextRemove a tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-remove-a-tunnel.md)
