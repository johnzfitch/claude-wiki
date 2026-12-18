---
title: "Stop a sandbox on your server - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/self-hosted/stop-a-sandbox"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:06Z"
tags: ["api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Self-hosted Managed Agents](managed-agents-self-hosted.md)

# Stop a sandbox on your server

Learn how to stop a sandbox by hand on a self-hosted Claude Managed Agents server when a pause doesn’t stop it.



To request access to self-hosted Claude Managed Agents, contact your Anthropic account team. If you belong to a Claude Console organization that already has access, [sign in to the Claude Console](platform-claude-com-playground.md) and switch to that organization. Then reload this page.

Compromised code can freeze its worker and keep running with the sandbox’s network access. Stop a sandbox yourself if you suspect that it’s compromised or if its session is still `pausing` after a minute.

## Before you begin

You need an administrator’s credential and a terminal, set up as for [pausing an agent](managed-agents-self-hosted-pause-an-agent.md#before-you-begin).

## Stop a sandbox

First, [pause the session’s own agent](managed-agents-self-hosted-pause-an-agent.md#pause-the-agent), which can be a coordinator. Otherwise, a new sandbox can repeat the tool call. If the session has ended, stopping its sandbox can delete its files, so decide whether to [copy the session’s files](managed-agents-self-hosted-pause-an-agent.md#files-in-workspace) first. Its code runs while you copy. These steps lose memory edits that the worker hasn’t uploaded.

1.  1

    ### Stop the sandbox

    Stop the sandbox with your session’s ID in the command. If nothing matches, check the ID and the Docker host or namespace. On Kubernetes, also [stop a `Terminating` pod](#stop-a-terminating-pod) of the session.

    Docker ComposeDocker Compose
    GKEGKE
    Other KubernetesOther Kubernetes
    Your workersYour workers

    Docker Compose

    ``` shiki
    docker kill $(docker ps -q \
      --filter label=cma-server.session=sesn_local_011CZkZAtmR3yMPDzynEDxu7)
    ```

    

    GKE

    Delete only the pod, because the `/workspace` volume goes with the `sandbox` object. The second command finds the pod’s name where it differs from the sandbox’s:

    ``` shiki
    SANDBOX=$(kubectl -n cma get sandboxes \
      -l anthropic.com/session-id=sesn_local_011CZkZAtmR3yMPDzynEDxu7 \
      -o jsonpath='{.items[*].metadata.name}')
    POD=$(kubectl -n cma get sandbox "${SANDBOX:?}" \
      -o jsonpath='{.metadata.annotations.agents\.x-k8s\.io/pod-name}')
    kubectl -n cma delete pod "${POD:-${SANDBOX:?}}" --grace-period=1
    ```

    

    Other Kubernetes

    Delete only the pod, because the `/workspace` volume goes with the `sandboxclaim` and `sandbox` objects. The second command finds the pod’s name where it differs from the sandbox’s:

    ``` shiki
    SANDBOX=$(kubectl -n cma get sandboxclaims \
      -l anthropic.com/session-id=sesn_local_011CZkZAtmR3yMPDzynEDxu7 \
      -o jsonpath='{.items[*].status.sandbox.name}')
    POD=$(kubectl -n cma get sandbox "${SANDBOX:?}" \
      -o jsonpath='{.metadata.annotations.agents\.x-k8s\.io/pod-name}')
    kubectl -n cma delete pod "${POD:-${SANDBOX:?}}" --grace-period=1
    ```

    

    Your workers

    Stop the container or VM that runs the session’s tools.

    On Kubernetes, a replacement pod can start. `kubectl` prints `deleted` before the pod has stopped, so the old pod can run until the command returns. Don’t add `--force`, which hides the pod and doesn’t stop it. If the command hangs after it prints `deleted`, press Ctrl+C, which leaves the delete in effect. Then, start at step 3 of [Stop a `Terminating` pod](#stop-a-terminating-pod), with `${POD:-$SANDBOX}` as the pod’s name.

2.  2

    ### Force-stop the work item

    As an administrator, force-stop the session’s work item, its entry in the environment’s queue. This ends the worker’s token for the session. A deleted session gets a `404` error. Use the IDs of the session and its environment, and check that the work item is `stopped`:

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

    ``` shiki
    client = Anthropic()

    work = client.beta.environments.work.stop(
        "sesn_local_011CZkZAtmR3yMPDzynEDxu7",
        environment_id="env_local_01595EKxaaTTGwwY3kyXdtbs",
        force=True,
    )
    print(work.state)
    ```

3.  3

    ### Revoke and replace credentials

    Revoke and replace each credential that the sandbox could read, such as the environment key of a worker that polls for work. Code that has the server API key can unpause agents. A restart erases a server that has no database. However, event streams that a leaked key or worker token opened can stay open until you restart the servers. A stream that a single sign-on token opened ends a minute after the token expires.

## Stop a `Terminating` pod

Minutes after a session ends, the dispatcher, which starts sandboxes on Kubernetes, deletes the session’s sandbox, so step 1 of [Stop a sandbox](#stop-a-sandbox) finds nothing. While the pod shows `Terminating`, its code can keep running for up to 6 minutes on a `Ready` node. Another delete doesn’t always end it sooner, and `--force` only hides it.

`/workspace` can go with the pod, so decide whether to [copy the session’s files](managed-agents-self-hosted-pause-an-agent.md#files-in-workspace) first.

1.  1

    ### List the pods

    List the sandbox pods and their nodes:

    ``` shiki
    kubectl -n cma get pods -l anthropic.com/role=sandbox -o wide
    ```

    

2.  2

    ### Find the session of each pod

    Print the session ID of each `Terminating` pod, with the pod’s name in the command. If nothing prints, add `--previous` after `fetch`. Treat a pod that still shows no ID as your session’s:

    ``` shiki
    kubectl -n cma logs cma-sandbox-x7k2p -c fetch \
      | grep "assigned session"
    ```

    

3.  3

    ### End the processes

    End the processes in each pod of your session. In another session’s pod, this command ends that session’s work:

    ``` shiki
    kubectl -n cma exec cma-sandbox-x7k2p -c worker -- \
      /bin/sh -c 'kill -KILL -1'
    ```

    

4.  4

    ### Check the pod

    Repeat step 1 to check that the pod no longer shows `Terminating`. A new pod can have the same name.

5.  5

    ### Force-stop the work item

    Force-stop the work item, as in step 2 of [Stop a sandbox](#stop-a-sandbox).

6.  6

    ### Decide whether to power off the node

    If the pod still shows `Terminating`, its code can still run, with no time limit if its node isn’t `Ready`. Powering off the node’s machine stops it, but also ends the node’s other pods. Their commands can run again, and all the node’s sessions wait until it’s repaired or deleted. If you can’t wait, power off the machine, and delete the node only after that.

7.  7

    ### Revoke and replace credentials

    Revoke and replace credentials, as in step 3 of [Stop a sandbox](#stop-a-sandbox).

After step 7, skip steps 2 and 3 of [Stop a sandbox](#stop-a-sandbox).

[PreviousPause an agent](managed-agents-self-hosted-pause-an-agent.md)[NextKeep a pause in a restore](managed-agents-self-hosted-keep-a-pause-through-a-database-restore.md)
