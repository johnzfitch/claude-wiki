---
title: "Remove an MCP tunnel in Claude Enterprise - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/remove-a-tunnel"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-18T06:27:31Z"
tags: ["api", "enterprise", "mcp"]
---

2.  [Claude Enterprise](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md)

# Remove an MCP tunnel in Claude Enterprise

Remove a tunnel’s connectors, stop its stack, archive it, and delete its credentials.

Until you remove a tunnel, its [tunnel stack](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#how-it-works) keeps running, and its tokens and certificate authority (CA) stay on your cluster or host.

Removal is permanent. An Owner (Owner or Primary Owner) works in claude.ai, and you run the commands on every install of the stack. Finish each step before the next.

If you suspect a compromise, [respond to a compromised MCP tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-compromise.md) instead. If another cluster or host keeps serving the tunnel, [remove one cluster or host](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md#remove-one-cluster-or-host).

If you already have a research preview tunnel in claude.ai, first read [Upgrading from research preview](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md#upgrading-from-research-preview). The page for such a tunnel shows a **Beta** badge or **Beta token**, or has no **Connect tokens** section.

## Remove the tunnel

Unless a step says otherwise, these rules apply:

- **Helm:** Commands use `values.yaml` and the name `mcp-tunnel`.
- **Docker Compose:** Commands run in the install’s deployment directory.
- **An install with [another install name](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#use-another-name):** Use that name in place of `mcp-tunnel` in each of its steps and commands, including on linked pages.
- **Argo CD or `kubectl apply` (including Kustomize):** Follow the Helm instructions wherever your tool has none of its own.

1.  1

    ### Remove the connectors

    In [**Organization settings \> Connectors**](https://claude.ai/admin-settings/connectors), an Owner removes each custom connector that points at the tunnel domain.

2.  2

    ### Stop the tunnel stack

    Stop every install. Use the install’s own cluster context, name, and directory.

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

3.  3

    ### Archive the tunnel

    
    Archiving is permanent and disconnects the tunnel’s clusters and hosts.

    An Owner (Owner or Primary Owner) opens the tunnel’s page from [**Organization settings \> Tunnels**](https://claude.ai/admin-settings/tunnels) in claude.ai. To revoke the tokens and archive the tunnel, ask the Owner to do the following there:

    1.  Under **Connect tokens** and **Setup tokens**, select **Revoke** in each token’s three-dot menu, because archiving doesn’t revoke tokens.
    2.  Select **Archive** in the three-dot menu at the top of the page.

4.  4

    ### Delete the stored credentials

    Do this on every install.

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

## Reference



[Configuration](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md)

Proxy settings and chart values.



[Limits and credentials](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md)

Credential lifetimes and maximums.

[PreviousSeveral clusters or hosts](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md)[NextExpiry and renewal](agents-and-tools-mcp-tunnels-claude-enterprise-maintain.md)
