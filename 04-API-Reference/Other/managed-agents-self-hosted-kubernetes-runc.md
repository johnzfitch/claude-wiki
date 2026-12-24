---
title: "Run sandboxes under runc - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/self-hosted/kubernetes/runc"
category: "04-API-Reference/Other"
fetched_at: "2026-12-24T06:24:00Z"
tags: ["api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Self-hosted Managed Agents](managed-agents-self-hosted.md)

# Run sandboxes under runc

Set up sandboxes as ordinary containers on Kubernetes nodes that can’t run gVisor or Kata.



To request access to self-hosted Claude Managed Agents, contact your Anthropic account team. If you belong to a Claude Console organization that already has access, [sign in to the Claude Console](platform-claude-com-playground.md) and switch to that organization. Then reload this page.

On Kubernetes, self-hosted Claude Managed Agents uses a sandboxed runtime, gVisor or Kata, to separate agents’ commands from the node’s kernel. Anthropic recommends that you use one. If your nodes can run neither, you can run sandboxes under `runc`, the standard container runtime.

## Before you begin



Under `runc`, agents’ commands share the node’s kernel. A flaw in that kernel can give an agent control of the node and every pod on it.

To run sandboxes under `runc`, you need the following:

- **A cluster outside Google Kubernetes Engine (GKE):** Apart from the sandboxed runtime, it must meet the [requirements for other clusters](managed-agents-self-hosted-kubernetes.md#other-clusters).
- **Nodes for sandboxes alone:** Run no other workloads on them.
- **Your sandbox values file:** Its `platform` must be `eks`, `aks`, or `generic`. For a first install, follow [Install the stack](managed-agents-self-hosted-kubernetes.md#install-the-stack) until you save `cma-values.yaml`. Stop before the last `helm install`.

## Set up `runc`

A Kubernetes RuntimeClass selects both the runtime and the nodes for sandbox pods. To create one for `runc` and use it, follow these steps:

1.  1

    ### Reserve the sandbox nodes

    Give each sandbox node the label `cma.anthropic.com/sandbox-node=true` and the taint `cma.anthropic.com/sandbox-node=true:NoSchedule`, which keeps other pods off it.

2.  2

    ### Create the RuntimeClass

    Save this definition as `runc.yaml` and run `kubectl apply -f runc.yaml`. Keep the `scheduling` block, because without it sandboxes can run beside your other workloads.

    ``` shiki
    apiVersion: node.k8s.io/v1
    kind: RuntimeClass
    metadata:
      name: runc
    handler: runc
    scheduling:
      nodeSelector:
        cma.anthropic.com/sandbox-node: "true"
      tolerations:
        - key: cma.anthropic.com/sandbox-node
          operator: Equal
          value: "true"
          effect: NoSchedule
    ```

    

3.  3

    ### Name the class in the sandbox values file

    Add these values to `cma-values.yaml`. On Amazon EKS, `create: false` stops the chart from creating a class of its own.

    ``` shiki
    runtimeClass:
      name: runc
      create: false
    ```

    

4.  4

    ### Install or update the sandbox chart

    On an existing Amazon EKS install, this step removes the `gvisor` class, so wait until you’re finished with the sessions that use it. Run this command from the top directory of the archive for your server’s release. For a first install, replace `upgrade` with `install`.

    ``` shiki
    helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
    ```

    

## Check the result

[Run a session](managed-agents-self-hosted-kubernetes.md#run-a-session) so that a sandbox starts. Then, list the RuntimeClass and the sandbox pods:

```python
kubectl get runtimeclass runc
kubectl -n cma get pods -l anthropic.com/role=sandbox \
  -o custom-columns=NAME:.metadata.name,RUNTIME:.spec.runtimeClassName,NODE:.spec.nodeName
```



The first command shows `runc` as the handler. The second shows the session’s pod with `runc` under `RUNTIME` and one of your sandbox nodes under `NODE`.

## Archive sessions after you move off `runc`

After you move to gVisor or Kata, earlier sessions still run under `runc`. To end them, copy out any files that you need and archive the sessions, which [deletes their `/workspace` volumes](managed-agents-self-hosted-kubernetes.md#free-a-sessions-volume).

## Next steps



[Deploy on Kubernetes](managed-agents-self-hosted-kubernetes.md#put-tls-in-front-of-the-server)

Put TLS in front of the server and limit what sandboxes can reach.

[PreviousDeploy on Kubernetes](managed-agents-self-hosted-kubernetes.md)[NextDifferences from hosted](managed-agents-self-hosted-differences.md)
