---
title: "Run one sandbox per session - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/self-hosted-sandboxes-per-session"
category: "04-API-Reference/Other"
fetched_at: "2026-12-20T06:23:17Z"
tags: ["api", "sdk"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Environments](managed-agents-environments.md)
4.  [Self-hosted sandboxes](managed-agents-self-hosted-sandboxes.md)

# Run one sandbox per session

Give each session its own self-hosted sandbox with the Helm chart on Kubernetes, a spawn script, or the SDK poller.

Feature  
- [Prebuilt self-hosted workers](managed-agents-self-hosted-sandboxes-workers.md)

Feature of  
- [Self-hosted sandboxes](managed-agents-self-hosted-sandboxes.md)

Status  
Beta

Models  
- All models

APIs  
- Managed Agents

Platforms  
- Claude API
- Claude Platform on AWS

Header  
- 
  Copy`managed-agents-2026-04-01`

ZDR  
- Not eligible

HIPAA  
- Not eligible

[Availability details](managed-agents-self-hosted-sandboxes-workers.md#feature-availability)[Details](managed-agents-self-hosted-sandboxes-workers.md#feature-availability)

In the sandbox-per-session pattern, each session runs in a fresh sandbox, which can have its own filesystem, resource limits, and network controls. To compare it with the other patterns, see [Choose a deployment pattern](managed-agents-self-hosted-sandboxes-workers.md#choose-a-deployment-pattern).

You can set it up in three ways:

- **[Helm chart on Kubernetes](#run-sandboxes-on-kubernetes):** Anthropic’s dispatcher claims work and starts a pod for each session on your cluster.
- **[Spawn script](#launch-sandboxes-with-a-spawn-script):** The `ant` CLI claims work and calls your script, which launches a sandbox on any platform.
- **[SDK poller](#launch-sandboxes-from-the-sdk-poller):** Your own code claims work and launches the sandbox.

The sections after [Run sandboxes on Kubernetes](#run-sandboxes-on-kubernetes) apply to the spawn script and the SDK poller.

## Run sandboxes on Kubernetes

Anthropic publishes a Helm chart, `cma-sandboxes`, and its images. The chart runs one sandbox per session on your own Kubernetes cluster. Its dispatcher polls the environment’s work queue and gives each session a pod of its own:

- **Isolation:** Each pod runs under [gVisor](https://gvisor.dev/) behind the chart’s network policies. It has its own filesystem and resource limits. Only the dispatcher holds the environment key.
- **Session affinity:** Every message in a session goes to that session’s sandbox. After the session is idle for 30 minutes (the default of the chart’s `sandbox.idleTimeout` setting), its pod stops. Its `/workspace` volume stays until the session ends. The next message starts a pod on the same volume.
- **Warm pool:** Except on Google Kubernetes Engine (GKE), the chart keeps two pods ready for new sessions (the default of the chart’s `sandbox.warmPoolSize` setting).

Sandbox pods run the `ant` CLI worker. They support [memory stores](managed-agents-self-hosted-sandboxes-memory.md) with the default sync settings, and they don’t support [custom tools](managed-agents-self-hosted-sandboxes-custom-tools.md).

### Install the chart

The chart runs on GKE, Amazon EKS, and other clusters. Set up the following before you install it:

- **In the cluster:** The [Agent Sandbox](https://github.com/kubernetes-sigs/agent-sandbox) controller (on GKE, the Agent Sandbox add-on), nodes that run gVisor, and a network plugin that enforces NetworkPolicy.
- **In your own namespace:** Restricted Pod Security Standard labels, a Secret with the environment ID and [environment key](managed-agents-self-hosted-sandboxes.md#run-your-first-session), and the dispatcher’s TLS certificate.
- **On GKE:** GKE 1.35, or 1.36.3-gke.1767000 or a later 1.36 version, and a [maintenance exclusion](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/maintenance-windows-and-exclusions#configuring_a_maintenance_exclusion) that blocks minor version upgrades.

The [install guide on GitHub](https://github.com/anthropics/anthropic-cli/blob/main/sandboxes/kubernetes/README.md) has the setup steps for each kind of cluster. It also covers upgrades and key rotation.

On GKE, sandboxes can fail after an automatic upgrade to the next minor version. The exclusion lasts at most until the end of support for the cluster’s minor version. Before it ends, upgrade the cluster yourself with the steps in [Upgrading a GKE cluster](https://github.com/anthropics/anthropic-cli/blob/main/sandboxes/kubernetes/README.md#upgrading-a-gke-cluster) in the install guide.

Save your settings as `cma-values.yaml`. The install fails without the three settings in this file:

cma-values.yaml





```python
platform: gke             # or eks, or generic for any other cluster
# A GKE cluster on Cloud DNS or with NodeLocal DNSCache also needs a gke setting.
egress:
  # The chart already blocks the private ranges. List your other addresses
  # that sandboxes must not reach.
  clusterCIDRs:
    - 203.0.113.10/32     # your cluster's Kubernetes API endpoint
  cmaServer:
    public: true          # the Claude API has a public address
```

On GKE, your cluster’s DNS setup determines whether the file also needs a top-level `gke` setting. Autopilot clusters need one, and so do new Standard clusters by default. On a new Standard cluster with the default setup, the install succeeds without it, but sandboxes can’t resolve hostnames.

- **Cloud DNS for GKE, with or without NodeLocal DNSCache:** `gke: {dns: cloudDns}`. Autopilot clusters use Cloud DNS. For a Standard cluster, the **DNS provider** field on the cluster’s page in the Google Cloud console shows the provider.
- **kube-dns with [NodeLocal DNSCache](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/nodelocal-dns-cache):** `gke: {dns: nodeLocalCache, kubeDnsUpstreamIP: <address>}`. To print the address, run `kubectl -n kube-system get svc kube-dns-upstream -o jsonpath='{.spec.clusterIP}'`. New Standard clusters have this setup by default. A kube-dns cluster runs the cache if `kubectl -n kube-system get pods` lists `node-local-dns` pods.
- **kube-dns without the cache:** No `gke` setting is necessary.

The install guide lists the other settings that depend on your cluster. It also says when `egress.clusterIsPrivate: true` takes the place of `egress.clusterCIDRs`.

Then, install the chart:

```python
helm install cma \
  oci://us-docker.pkg.dev/anthropic-public-registry/sandboxes/charts/cma-sandboxes \
  --version 0.1.2 \
  --namespace cma \
  -f cma-values.yaml \
  --wait
```



After the install, run the preflight check that the install guide describes.



Don’t remove the chart with `helm uninstall` alone. That command deletes the network policies and leaves the sessions’ sandboxes running without them. Stop the dispatcher and delete the sandboxes first, in the order that the [Removal section of the install guide](https://github.com/anthropics/anthropic-cli/blob/main/sandboxes/kubernetes/README.md#removal) gives.

### Add tools to the sandbox image

The published sandbox image is Alpine Linux with `bash`, `curl`, `jq`, and the `ant` CLI. The chart runs it with a read-only root filesystem and as a non-root user, so an agent can’t install packages during a session.

To give your agents more tools, such as Python or Git, build both images from the repository at the release’s tag. The [Install section of the install guide](https://github.com/anthropics/anthropic-cli/blob/main/sandboxes/kubernetes/README.md#install) has the commands. Push the images to your registry as `cma-dispatcher` and `cma-sandbox`, with the chart’s version as the tag. Then, set `image.registry` to that registry. If you pin image digests, use the digests of your own images.

### Restrict network egress

By default, the chart’s network policies let a sandbox reach the public IPv4 internet. They block private address ranges, the cloud metadata server, and the addresses in `egress.clusterCIDRs`. A prompt-injected agent can send what it reads to any address that its sandbox can reach. [Network egress](https://github.com/anthropics/anthropic-cli/blob/main/sandboxes/kubernetes/README.md#network-egress) in the install guide has the details.

- **GKE with Dataplane V2:** Set `egress.mode` to `fqdnGke` to limit connections to port 443 on the hosts in `egress.fqdnGke.hosts`. Keep `api.anthropic.com` in that list, and add every host that your agents’ commands need. Unlike the default, this mode has no list of blocked ranges. It allows whatever address a listed host’s name resolves to, so list only hosts whose DNS you trust. A sandbox can still send data out inside DNS lookups.
- **Other clusters and GKE without Dataplane V2:** The default is the only mode.
- **Every cluster:** Network policies don’t cover the ports that the cluster’s own nodes listen on. See [Node isolation you own](https://github.com/anthropics/anthropic-cli/blob/main/sandboxes/kubernetes/README.md#node-isolation-you-own) in the install guide.

## Launch sandboxes with a spawn script

A poller on the host claims work and calls your script once for each work item. The script launches a sandbox for that one session.

1.  1

    ### Build the sandbox image

    Install `ant` and set `ant beta:worker run` as the entrypoint. When a sandbox starts, it reads session details from environment variables, handles that session, and exits. The base image must provide `/bin/bash`; the build uses `curl` only to download `ant`.

    Dockerfile
    
    

    ``` shiki
    FROM your-base-image
    ARG ANT_VERSION=2.22.0
    ARG TARGETARCH
    RUN ARCH=$([ "$TARGETARCH" = "arm64" ] && echo arm64 || echo amd64) && \
        curl -fsSL "https://github.com/anthropics/anthropic-cli/releases/download/v${ANT_VERSION}/ant_${ANT_VERSION}_linux_${ARCH}.tar.gz" \
          | tar -xz -C /usr/local/bin ant
    WORKDIR /workspace
    VOLUME /workspace
    ENTRYPOINT ["ant", "beta:worker", "run"]
    ```

2.  2

    ### Write the spawn script

    The script forwards the session details into a fresh sandbox. It requires `jq` on the poller host.

    spawn.sh
    
    

    ``` shiki
    #!/bin/bash
    # spawn.sh: called once for each claimed work item
    # The claimed work item arrives as JSON on stdin.
    ANTHROPIC_WORK_SECRET="$(jq -r '.secret // empty')"
    export ANTHROPIC_WORK_SECRET
    mkdir -p "/host/outputs/$ANTHROPIC_SESSION_ID"
    exec docker run --rm \
      -e ANTHROPIC_SESSION_ID -e ANTHROPIC_WORK_ID \
      -e ANTHROPIC_ENVIRONMENT_ID -e ANTHROPIC_BASE_URL \
      -e ANTHROPIC_WORK_SECRET \
      -v "/host/outputs/$ANTHROPIC_SESSION_ID":/workspace \
      your-image
    ```

    The poller sets `ANTHROPIC_WORK_ID`, `ANTHROPIC_ENVIRONMENT_ID`, `ANTHROPIC_SESSION_ID`, and `ANTHROPIC_ENVIRONMENT_KEY`. `ANTHROPIC_BASE_URL` reaches the script only if you set it on the poller’s host. The script reads `ANTHROPIC_WORK_SECRET` from the work item’s JSON on standard input. See [Environment variables](managed-agents-self-hosted-sandboxes-reference.md#environment-variables).

    The script leaves the environment key on the host, and the worker in the sandbox authenticates with the [work item’s secret](#forward-the-work-items-secret). If you replace `docker run`, pass only the five variables that it names with `-e`, not the script’s whole environment.

    `/host/outputs` is a host directory you choose. Mounting it at `/workspace` lets you retrieve the session’s deliverables after the sandbox exits. The mount also picks up the downloaded `skills/` tree and any intermediate files.

3.  3

    ### Start the poller

    ``` shiki
    ant beta:worker poll --on-work ./spawn.sh
    ```

    

## Forward the work item’s secret

Each claimed work item can carry a `secret` that Anthropic issues for that session. When it does, the worker that runs the session authenticates with the secret. The worker also needs it to mount [memory stores](managed-agents-self-hosted-sandboxes-memory.md).

A worker that claims and runs sessions in one process passes the secret along itself. `EnvironmentWorker` with `run()` is one such worker, and `ant beta:worker poll` without `--on-work` is another. When your own code sits between the claim and the worker, you forward the secret:

| You claim work with | The secret arrives as | Pass it to the worker as |
|----|----|----|
| `ant beta:worker poll --on-work` | The `secret` field of the work item JSON on your script’s standard input | `ANTHROPIC_WORK_SECRET` in the sandbox’s environment |
| The Python, TypeScript, or Go SDK’s `work.poller()` | The `secret` field of each claimed work item | `ANTHROPIC_WORK_SECRET` in the sandbox’s environment or the `work_secret` argument to `handle_item()` |

The agent’s commands can read the worker’s environment variables, so limit what you pass into the sandbox:

- **The secret:** Pass it only into the sandbox that serves that session, and never log it.
- **The environment key:** Keep it out of the sandbox. It gives access to every session in the environment.

See [Security model](managed-agents-self-hosted-sandboxes-security.md) for how the two credentials relate.

To run on the secret alone, the worker in the sandbox needs one of these versions or later:

- `ant` CLI 1.32.0 (1.33.0 to use memory stores)
- Python SDK 1.5.0
- TypeScript SDK 0.125.0
- Go SDK 1.72.0

A worker that has no usable secret and no environment key exits with an error and runs no tool calls. An older worker exits the same way. The error names the environment key, but don’t add the key. Check the worker’s version, and check that the secret reaches the sandbox.

## Launch sandboxes from the SDK poller

To claim work from your own code instead of `ant beta:worker poll --on-work`, use the poller in the Python, TypeScript, or Go SDK: `work.poller()`. It polls the queue and gives you each claimed session, and you launch the sandbox:

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
import asyncio
import os

from anthropic import AsyncAnthropic
from anthropic.types.beta.environments import BetaSelfHostedWork

SANDBOX_ENV = (
    "ANTHROPIC_ENVIRONMENT_ID",
    "ANTHROPIC_WORK_ID",
    "ANTHROPIC_SESSION_ID",
    "ANTHROPIC_WORK_SECRET",
    "ANTHROPIC_BASE_URL",  # forwarded only when set on this host
)


async def launch_container(work: BetaSelfHostedWork) -> None:
    print(f"claimed session {work.data.id}")
    # Replace `docker run` with your own sandbox launcher. Forward the work item's
    # secret, never the environment key or your API key. The worker inside
    # authenticates with the secret.
    env = os.environ | {
        "ANTHROPIC_WORK_ID": work.id,
        "ANTHROPIC_SESSION_ID": work.data.id,
        "ANTHROPIC_WORK_SECRET": work.secret or "",
    }
    forward = [arg for name in SANDBOX_ENV for arg in ("-e", name)]
    launcher = await asyncio.create_subprocess_exec(
        "docker", "run", "--rm", "--detach", *forward, "your-image", env=env
    )
    await launcher.wait()


async def main() -> None:
    environment_key = os.environ["ANTHROPIC_ENVIRONMENT_KEY"]
    environment_id = os.environ["ANTHROPIC_ENVIRONMENT_ID"]
    async with AsyncAnthropic(auth_token=environment_key) as client:
        async for work in client.beta.environments.work.poller(
            environment_id=environment_id,
            environment_key=environment_key,
            auto_stop=False,  # the launched sandbox owns the stop call
        ):
            await launch_container(work)


asyncio.run(main())
```

## Run the SDK worker inside the sandbox

Replace the `ant beta:worker run` entrypoint with an SDK entrypoint when the sandbox must [serve custom tools](managed-agents-self-hosted-sandboxes-custom-tools.md) or use [non-default memory sync settings](managed-agents-self-hosted-sandboxes-memory.md#configure-sync). The entrypoint constructs `EnvironmentWorker` and calls `handle_item()`, which reads the same `ANTHROPIC_*` variables that the spawn script forwards. The client needs no credential of its own, because the worker authenticates with the [work item’s secret](#forward-the-work-items-secret).

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
import asyncio
import contextlib
import signal
from anthropic import AsyncAnthropic
from anthropic.lib.environments import EnvironmentWorker


async def main() -> None:
    async with AsyncAnthropic() as client:
        worker = EnvironmentWorker(client, workdir="/workspace")
        # With no arguments, handle_item() reads the ANTHROPIC_* variables the spawn
        # script forwarded. It authenticates with ANTHROPIC_WORK_SECRET.
        task = asyncio.create_task(worker.handle_item())
        # Canceling the task when the container is stopped lets the worker upload
        # changed memory files and remove the store directories before it exits.
        loop = asyncio.get_running_loop()
        for signum in (signal.SIGINT, signal.SIGTERM):
            loop.add_signal_handler(signum, task.cancel)
        with contextlib.suppress(asyncio.CancelledError):
            await task


asyncio.run(main())
```

## Stage files for a session

Anthropic doesn’t mount files or GitHub repositories into self-hosted sandboxes. To make session-specific files available:

1.  Pass file references, such as an S3 path or commit SHA, in the session’s `metadata` field.
2.  In your spawn script or `--on-work` handler, retrieve the session (`GET /v1/sessions/{session_id}`) and read `metadata`. The claimed work item carries the session ID but not the metadata.
3.  Stage the files into the working directory before any tool runs.

The cURL sample reads an access token from `ANTHROPIC_AUTH_TOKEN`. To get one, set up Workload Identity Federation with the default `workspace:developer` scope, as [Set up federation](manage-claude-workload-identity-federation.md#set-up-federation) describes. Then, exchange your workload’s identity token for an access token, as [Authenticate from your workload](manage-claude-workload-identity-federation.md#authenticate-from-your-workload) shows. Set `ANTHROPIC_AUTH_TOKEN` only in the shell where you run the cURL sample, because it takes precedence over your federation settings. [Authentication](manage-claude-authentication.md) lists the other credentials that the API accepts, such as the API key from the quickstart.

cURL

CLI

Python

TypeScript

C#

Go

Java

PHP

Ruby

Rust

LanguagePython

Python



```python
session = client.beta.sessions.create(
    agent=agent.id,
    environment_id=environment.id,
    metadata={"input_file": "s3://my-bucket/data.csv"},
)
```

## Next steps



[Monitor and troubleshoot self-hosted workers](managed-agents-self-hosted-sandboxes-operations.md)

Read queue depth, stop sessions and workers cleanly, and fix common failures.

[PreviousDeploy workers](managed-agents-self-hosted-sandboxes-workers.md)[NextMemory stores in self-hosted sandboxes](managed-agents-self-hosted-sandboxes-memory.md)
