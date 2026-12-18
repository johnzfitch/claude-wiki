---
title: "Apply a change to an MCP tunnel in Claude Enterprise - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/apply-a-change"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-18T06:26:46Z"
tags: ["api", "docker", "enterprise", "mcp"]
---

2.  [Claude Enterprise](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md)

# Apply a change to an MCP tunnel in Claude Enterprise

Deploy edited values or config files to a running MCP tunnel, and avoid a gap on a single Docker Compose host.

Applying a change rolls out an edit to a running [tunnel stack](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#how-it-works) with as few interrupted calls as possible.

## Deploy the change

If you already have a research preview tunnel in claude.ai, first read [Upgrading from research preview](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md#upgrading-from-research-preview). The page for such a tunnel shows a **Beta** badge or **Beta token**, or has no **Connect tokens** section.

For a new release, start at [Upgrade to a new release](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md#upgrade-to-a-new-release), which verifies and prepares the release before it sends you here.



On Kubernetes, a change to the [egress policy](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#egress-policy) or another `networkPolicy` value applies to the running pods immediately. A wrong egress rule cuts their connections before any rollout check, so check the change first.

A stopping tunnel client takes no new requests and gives open calls up to 60 seconds to end.

Unless a step says otherwise, these rules apply:

- **Helm:** Commands use `values.yaml` and the name `mcp-tunnel`.
- **Docker Compose:** Commands run in the install’s deployment directory.
- **An install with [another install name](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#use-another-name):** Use that name in place of `mcp-tunnel` in each of its steps and commands, including on linked pages.
- **Argo CD or `kubectl apply` (including Kustomize):** Follow the Helm instructions wherever your tool has none of its own.

HelmHelm

Argo CDArgo CD

kubectl applykubectl apply

Docker ComposeDocker Compose

Helm

Make any edits in `values.yaml`, then upgrade with the chart version and digest that you recorded. Pass the complete file, because with `--reuse-values` Helm can keep a route that you deleted.

```python
helm upgrade mcp-tunnel \
  oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
  -n mcp-tunnel \
  -f values.yaml &&
  kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel &&
  kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway
```



[Helm upgrade options](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#helm-upgrade-options) cover a lost digest and more time for open calls.

Argo CD

1.  1

    ### Edit the Application

    Edit the values in the Application. For a new release, set the chart only after the upgrade’s checks pass:

    - **Argo CD 3.1 or later:** Set its digest in `targetRevision`.
    - **Earlier versions:** Copy the verified chart to a registry that you control and that has immutable tags, and set its exact version.

2.  2

    ### Sync the Application

    Start a manual sync.

3.  3

    ### Watch the rollout

    Run `kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel`.

    Then, run `kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway`.

kubectl apply

1.  1

    ### Edit the values

    Make any edits in `values.yaml`.

2.  2

    ### Render the chart

    From the directory that holds `values.yaml`, render the chart to `rendered.yaml` with the chart version and digest that you verified.

    ``` shiki
    helm template mcp-tunnel \
      oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
      -n mcp-tunnel \
      -f values.yaml > rendered.yaml
    ```

    

3.  3

    ### Deploy the output

    Run `kubectl apply -f rendered.yaml`, or use Kustomize.

4.  4

    ### Watch the rollout

    Run `kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel`.

    Then, run `kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway`.

Docker Compose

The host takes no new requests until the open calls end and the new tunnel client connects, unless you [apply the change with no gap](#apply-a-change-with-no-gap).

1.  1

    ### Create both containers again

    Make any edits in `config/`, then create the proxy and tunnel client containers again together, because a restart of the proxy alone can cut open calls.

    ``` shiki
    docker compose stop tunnel-client &&
      docker compose up -d --force-recreate mcp-proxy tunnel-client &&
      sleep 5 && docker compose logs mcp-proxy
    ```

    

2.  2

    ### Check the proxy’s log

    Check that the proxy’s log in the output shows `mcp-proxy listening`. If it doesn’t, run `docker compose stop tunnel-client` so that this host takes no requests. Then, correct the error and repeat the full command in step 1.

3.  3

    ### Check the tunnel client’s log

    Check that `docker compose logs tunnel-client` shows `relay authenticated` and no `at capacity` line. If it doesn’t, find the cause in [Tunnel client errors](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md#tunnel-client-connection).

On Kubernetes, the change is complete when no old pod is left and each new pod is Ready (connected to Anthropic). If the new pods don’t become Ready, [correct what stalled the rollout](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md#a-rollout-does-not-finish) immediately, because the remaining old pods serve only until they restart.

After the change, [test the tunnel with a tool call](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#test-the-tunnel-with-a-tool-call), unless another page’s steps sent you here.

## Apply a change with no gap on Docker Compose

To keep a single host serving, start a second Compose project from the same directory before you stop the first. All four conditions must hold:

- The tunnel is below its [tunnel client limit](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#tunnel-limits).
- `docker-compose.yaml` has no service other than `setup`, `mcp-proxy`, and `tunnel-client`.
- The file has no `name`, `networks`, `ports`, `container_name`, or named volume.
- Your MCP servers don’t use the first project’s Docker network, because the new project gets its own.

Otherwise, [deploy the change](#apply-a-change) with a gap.

If a check in steps 2–4 fails, remove the new project with `docker compose -p "${NEW:?}" down` before you try again. Undo or correct the edit immediately, because the first project reads the same files when it restarts.

To move the host to a second Compose project without a gap, run all steps in one shell in the install’s deployment directory.

1.  1

    ### Make the change

    Unless you already did, edit the files in `config/`. For new images, start at [Upgrade to a new release](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md#upgrade-to-a-new-release), which sets them before it sends you here.

2.  2

    ### Start the new proxy

    Record the project names as `OLD` and `NEW`, and start the proxy.

    ``` shiki
    OLD=$(docker compose config | sed -n 's/^name: //p'); NEW=mcp-tunnel-$(date +%s)
    docker compose -p "$NEW" up -d mcp-proxy && sleep 5 && docker compose -p "$NEW" logs mcp-proxy
    ```

    

    Continue only if the log shows `mcp-proxy listening`.

3.  3

    ### Start the new tunnel client

    When the new tunnel client connects, either project can take a member’s call.

    ``` shiki
    docker compose -p "${NEW:?}" up -d && sleep 5 && docker compose -p "$NEW" logs tunnel-client
    ```

    

    Continue only if the log shows `relay authenticated` and no `at capacity` line.

4.  4

    ### Test the new project

    Make tool calls from Claude until `docker compose -p "${NEW:?}" logs mcp-proxy` shows `request completed` with status `200` or `202`. Continue only if no call fails.

5.  5

    ### Stop the first project

    This command also removes the project and records the new project’s name in `.env`.

    ``` shiki
    docker compose -p "${OLD:?}" stop tunnel-client && docker compose -p "${OLD:?}" down &&
      sed -i."${NEW:?}" '/^COMPOSE_PROJECT_NAME=/d' .env && rm ".env.$NEW" &&
      printf '\nCOMPOSE_PROJECT_NAME=%s\n' "$NEW" >> .env && unset OLD NEW
    ```

    

    `docker compose ps` then lists the new project’s containers.

## Reference



[Configuration](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md)

Proxy settings and chart values.



[Limits and credentials](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md)

Credential lifetimes and maximums.



[Releases](agents-and-tools-mcp-tunnels-claude-enterprise-releases.md)

Versions and digests.



[Troubleshooting](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md)

Match a symptom or an error to its fix.

[PreviousCheck a tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md)[NextSeveral clusters or hosts](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md)
