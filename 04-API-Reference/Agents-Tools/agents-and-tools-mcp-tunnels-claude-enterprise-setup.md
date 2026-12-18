---
title: "Set up an MCP tunnel in Claude Enterprise with Helm - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/setup"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-18T06:27:02Z"
tags: ["api", "connectors", "enterprise", "mcp"]
---

2.  [Claude Enterprise](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md)

# Set up an MCP tunnel in Claude Enterprise with Helm

Create a tunnel in claude.ai, deploy the tunnel stack to Kubernetes with Helm, Argo CD, or kubectl, and add your MCP servers as connectors.

You, the engineer, deploy the [tunnel stack](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#how-it-works) with Helm, Argo CD, `kubectl apply`, or Kustomize. An Owner (Owner or Primary Owner) does the steps in claude.ai. Run the commands in bash or zsh. For a Linux host, [set up the tunnel with Docker Compose](agents-and-tools-mcp-tunnels-claude-enterprise-setup-docker-compose.md) instead.

If you already have a research preview tunnel in claude.ai, first read [Upgrading from research preview](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md#upgrading-from-research-preview). The page for such a tunnel shows a **Beta** badge or **Beta token**, or has no **Connect tokens** section.

## Prerequisites

You need the following for the deployment:

- A Kubernetes cluster with room for three pods that each request 1 CPU and 1 GiB of memory (two run, and a rollout adds one)
- `kubectl` and Helm 3.19 or later
- [cosign 3 or later](https://docs.sigstore.dev/cosign/system_config/installation/)
- OpenSSL 3

You also need the following in your organization and its network:

- [Access to MCP tunnels](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#get-access), which you request from your Anthropic account team
- The Enterprise plan, an Owner, and a location in one of the [supported regions](../Endpoints/supported-regions.md)
- API key creation turned on, because an Owner [can’t create the tunnel’s tokens](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md#creating-tunnel-tokens-is-turned-off-for-this-organization) without it
- If you have an [IP allowlist](agents-and-tools-mcp-tunnels-claude-enterprise-network-requirements.md#ip-allowlist), the egress address of the deployment or its forward proxy, added by an Owner
- A firewall that allows DNS and [outbound connections](agents-and-tools-mcp-tunnels-claude-enterprise-network-requirements.md#outbound-connections) on TCP 443 to the required hostnames

Your MCP servers must use the Streamable HTTP transport, [require OAuth](agents-and-tools-mcp-tunnels-claude-enterprise-security.md#require-authentication), and fit the [limits for MCP servers](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#limits-to-design-for).

If your network has a forward proxy, first [set up the forward proxy](agents-and-tools-mcp-tunnels-claude-enterprise-forward-proxy.md). Skip that if you already did it for this install, or if you’re following [Add a host](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md#add-a-host), which copies the first host’s files.

## Choose who creates the certificates

The stack’s proxy (`mcp-proxy`) needs a server certificate from a certificate authority (CA) that the tunnel trusts. The stack’s setup component can create both and add the CA with an Owner’s setup token through the [tunnel certificate API](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#tunnel-certificate-api), which is in beta.

`kubectl apply` and Kustomize need **Your own server certificate**. If several clusters share one CA, you need one of the first two options.

Choose the first option that fits, and tell the Owner whether you need a setup token.

| Option | Use when | Trade-off |
|----|----|----|
| Your own server certificate | The CA key must stay out of the deployment | You create a dedicated CA, and you issue and renew the certificate |
| Your own CA | The deployment can’t have a setup token or access to `api.anthropic.com` | You create the CA, and its key is in the deployment |
| Setup token | Neither of the others fits | The CA key is in the deployment |

The first two options are [your own certificates](agents-and-tools-mcp-tunnels-claude-enterprise-certificates.md).

## Create a tunnel and its tokens

For another install of an existing tunnel, the Owner opens that tunnel’s page in place of step 1 and names the new connect token for this install.

After your organization has [access to MCP tunnels](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#get-access), an Owner creates the tunnel and its tokens with these steps:

1.  1

    ### Create the tunnel

    In claude.ai, go to [**Organization settings \> Tunnels**](https://claude.ai/admin-settings/tunnels) and click **Create tunnel**. Enter a name, which can’t be changed later.

2.  2

    ### Create a connect token

    
    Any tunnel client that connects with this token can receive any request for the tunnel.

    On the tunnel’s page, under **Connect tokens**, click **Create connect token**. Enter a name and select a lifetime under **Expires in**. Copy the token, which is shown once, and record when it expires to [track expiry dates](agents-and-tools-mcp-tunnels-claude-enterprise-maintain.md#track-expiry-dates).

3.  3

    ### Copy the ID and the domain

    Copy the **Tunnel ID**, which starts with `tnl_`, and the **Domain**, which looks like `abc123.tunnel.anthropic.com`.

4.  4

    ### Create a setup token

    
    A setup token’s holder can add or revoke a CA on the tunnel.

    Skip this step if the engineer uses their own certificates.

    Under **Setup tokens**, click **Create setup token** and enter a name. The token expires after 1 day unless you select 7 days under **Expires in**. Copy the token, which is shown once.

5.  5

    ### Hand over the values

    Give the engineer the ID and the domain, and send the tokens through your organization’s secrets manager.

## Verify the release

If you built images for a forward proxy on a release different from the one that you verify here, [build the images again](agents-and-tools-mcp-tunnels-claude-enterprise-forward-proxy.md#add-the-ca-to-the-images) on this one.

Anthropic’s release workflow signs the Helm chart and both images, `tunnel-gateway` (the proxy) and `tunnel-client`. Helm, Argo CD, and Docker don’t check these signatures, so check them before each install or upgrade.

Take the chart version and the three digests from [MCP tunnel releases](agents-and-tools-mcp-tunnels-claude-enterprise-releases.md), not from the registry, because older signed releases also pass the signature check. Use the version and digests in place of the placeholders in each command, here and in later steps. Each digest starts with `sha256:`. If the signing identity changes, the releases page gives the new value for `--certificate-identity-regexp`.

With cosign 3 or later, check the signatures and the provenance.

```python
(
  set -- \
    --certificate-identity-regexp '^https://github\.com/anthropics/(mcp-gateway|tunnel)/\.github/workflows/publish\.yml@refs/heads/main$' \
    --certificate-oidc-issuer https://token.actions.githubusercontent.com
  for REF in \
    us-docker.pkg.dev/anthropic-public-registry/charts/tunnel@<chart-digest> \
    us-docker.pkg.dev/anthropic-public-registry/images/tunnel-gateway@<gateway-digest> \
    us-docker.pkg.dev/anthropic-public-registry/images/tunnel-client@<client-digest>
  do
    cosign verify "$@" "$REF" > /dev/null &&
      cosign verify-attestation --type slsaprovenance1 "$@" "$REF" > /dev/null &&
      echo "Verified $REF" || exit 1
  done
)
```



Count the `Verified` lines:

- **Three:** Deploy by these digests. To use a [private registry](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#use-your-own-registry), copy the release to it.
- **Fewer:** Don’t deploy the release. Find the fix under [Verification fails](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md#verification-fails).

## Prepare the install

For [several clusters or hosts](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md), set up the first one here, and start each later one from that page. Each pod runs the tunnel client and the proxy, and the chart calls both the pods and the proxy `gateway`.

### Write values.yaml



The proxy doesn’t authenticate its caller, so any process that can reach it can reach your MCP servers.

The chart’s NetworkPolicy blocks all ingress to the pods only if your cluster’s network plugin enforces it, so check that it does.

The tunnel stack needs at least one [route to a server](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#how-it-works). Each route follows these rules:

- **Name:** Use lowercase letters, digits, and hyphens.
- **Internal URL:** Use the form `scheme://host:port` with no path. An `https://` URL also needs `include_system_cas` or a mounted `ca_file` from the [proxy settings](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#proxy-settings).
- **Server:** Route only to MCP servers that [require OAuth](agents-and-tools-mcp-tunnels-claude-enterprise-security.md#require-authentication) and, if sign-in needs it, to their authorization server. That server needs a route for [OAuth sign-in through a tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-oauth.md) if it’s inside your network or its source-IP allowlist blocks Anthropic.

To write `values.yaml`, follow these steps:

1.  1

    ### Choose a directory

    If you keep an existing install, work in a new directory, so that it keeps its files.

2.  2

    ### Create the file

    Create `values.yaml` with your tunnel ID, tunnel domain, and routes. It holds no token.

    For another install of an existing tunnel, use the same ID, domain, and routes, and add a `gateway.replicaCount` (2 by default) that keeps all installs at three tunnel clients at most.

    values.yaml

    

    ``` shiki
    tunnel:
      id: tnl_01...
      domain: abc123.tunnel.anthropic.com
      connectTokenSecret: tunnel-connect
    certificates:
      setupTokenSecret: tunnel-setup
    gateway:
      config:
        routes:
          docs: http://docs-mcp.example.corp:8080
          search: http://10.0.12.7:9000
    ```

3.  3

    ### Limit the addresses that the proxy can reach

    Beside `routes`, add an `upstream` key with an `allowed_ips` list under it, which replaces the [default private ranges](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#proxy-settings). To protect against server-side request forgery, list the narrowest IPv4 ranges that cover the servers that you route to.

4.  4

    ### Check the ID and the domain

    Ask an Owner to compare the tunnel ID and domain in `values.yaml` (Helm) or `.env` (Docker Compose) with the tunnel’s page, because the setup component can’t detect a wrong domain.

5.  5

    ### Add other chart values

    Add any [Helm chart values](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#helm-chart-values) that you need for tainted nodes, restricted egress, or a private registry.

### Add forward proxy values

Skip this section unless your network has a forward proxy.

1.  1

    ### Prepare the forward proxy’s address

    Give the setup component and the tunnel client the forward proxy’s address in the `HTTPS_PROXY` environment variable:

    - Start the address with `http://`.
    - Don’t set `HTTP_PROXY`. You need no `NO_PROXY`, because only connections to Anthropic use the forward proxy.
    - If the forward proxy requires credentials, prefer a rule that lets the stack through without them.

2.  2

    ### Merge the values

    Merge the following values into `values.yaml`, and reuse existing keys, such as `tunnel`. Keep credentials out of the address, because the pod spec and the Helm history store it.

    Leave out `networkPolicy` unless you use the [chart’s egress policy](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#egress-policy). If you do, list your own MCP servers, including those in the release’s namespace, because the first `mcpServers` entry ends the default rule that allows pods there.

    With that policy, also give `anthropic` the forward proxy’s IP ranges and port, as in the sample.

    values.yaml

    

    ``` shiki
    setup:
      extraEnv:
        - {name: HTTPS_PROXY, value: "http://proxy.example.corp:3128"}
    tunnel:
      client:
        extraEnv:
          - {name: HTTPS_PROXY, value: "http://proxy.example.corp:3128"}
    networkPolicy:
      egress:
        enabled: true
        anthropic: {port: 3128, cidrs: [10.20.0.15/32]}
        mcpServers:
          - {labels: {app: docs-mcp}, namespace: docs, port: 8080}
          - {cidr: 10.0.12.7/32, port: 9000}
    ```

3.  3

    ### Use any images that you built

    Point the deployment at each image that you built for the forward proxy, if any.

    In `values.yaml`, reuse the existing `gateway` and `tunnel` keys. Set `repository` and `digest` under each image’s key: `gateway.image` for `tunnel-gateway` and `tunnel.client.image` for `tunnel-client`.

    List a pull Secret under `imagePullSecrets`, and create it before you deploy. When you render the chart, check that the images have your digests.

### Store the connect token

These steps name the install `mcp-tunnel`. Leave any existing install as it is, because reusing its name can replace the running stack. Choose another [install name](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#use-another-name) that contains `mcp-tunnel` in these cases:

- A tunnel stack already runs in the `mcp-tunnel` namespace.
- With Argo CD, an Application or an earlier install’s namespace already has that name, unless you [reuse your files after a compromise](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-compromise.md#if-you-reuse-your-files).
- You want a different release name.

For this install only, use that name in each step and command, including as the namespace and on linked pages.

Create a dedicated namespace and the connect token’s Secret, and paste the token at the prompt.

```python
kubectl create namespace mcp-tunnel
(
  printf 'Connect token: '; read -rs TOKEN; echo
  [ -n "$TOKEN" ] && printf %s "$TOKEN" |
    kubectl -n mcp-tunnel create secret generic tunnel-connect \
      --from-file=connect-token=/dev/stdin
)
```



`kubectl` prints `secret/tunnel-connect created`.

If you reuse the namespace of a removed install, `kubectl` reports an `AlreadyExists` error for the namespace. That error is harmless only if `kubectl -n mcp-tunnel get secrets` shows no Secret of that install from before this step. Setup keeps a CA that it finds there. If the list shows one, use another [install name](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#use-another-name) and repeat this step. If this step created `tunnel-connect` in the old namespace, delete that Secret.

### Set up the certificates

If you use your own certificates and the tunnel already has a setup token, first [revoke the setup token](#revoke-the-setup-token) and check the tunnel’s CAs. Then, return here, and skip that step when you reach it.

Setup tokenSetup token

Your own CAYour own CA

Your own server certificateYour own server certificate

Setup token

The install first runs the setup component, which stores its CA and the server certificate in the `mcp-tunnel` Secret. Anyone who can read the namespace’s Secrets can read the CA key.

Create the setup token’s Secret, and paste the token at the prompt.

```python
kubectl -n mcp-tunnel delete secret tunnel-setup --ignore-not-found
(
  printf 'Setup token: '; read -rs TOKEN; echo
  [ -n "$TOKEN" ] && printf %s "$TOKEN" |
    kubectl -n mcp-tunnel create secret generic tunnel-setup \
      --from-file=setup-token=/dev/stdin
)
```



`kubectl` prints `secret/tunnel-setup created`.

Your own CA

Reuse a CA that you already created for this option if it’s active on the tunnel and setup hasn’t refused it, as when several clusters share it. In that case, use its files (`ca.crt` and `ca.key`) and skip the first two steps.

1.  1

    ### Create the CA

    
    Keep your company CA out of the deployment. Anyone who can read the namespace’s Secrets (Kubernetes) or `data/` (Docker Compose) can read the CA key.

    In a new, empty directory, create a CA for this tunnel only.

    ``` shiki
    (umask 077; openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:secp384r1 \
      -pkeyopt ec_param_enc:named_curve -nodes -sha384 -days 1825 -keyout ca.key -out ca.crt \
      -config <(printf '%s\n' '[req]' prompt=no distinguished_name=dn x509_extensions=ca \
        '[dn]' 'CN=MCP Tunnel CA' '[ca]' basicConstraints=critical,CA:TRUE,pathlen:0 \
        keyUsage=critical,keyCertSign,cRLSign subjectKeyIdentifier=hash))
    ```

    

2.  2

    ### Add the CA to the tunnel

    With an Owner, [add the CA to the tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-manage-your-certificates.md#add-a-ca-to-the-tunnel).

3.  3

    ### Give the CA to the setup component

    In `values.yaml`, replace the `certificates` block with this one.

    values.yaml

    

    ``` shiki
    certificates:
      caSecret: tunnel-ca
    ```

    From the directory that holds the `ca.crt` and `ca.key` to deploy, create the CA’s Secret.

    ``` shiki
    kubectl -n mcp-tunnel create secret generic tunnel-ca \
      --from-file=ca.crt --from-file=ca.key
    ```

    

4.  4

    ### Secure the CA key

    Move the CA’s `ca.key` from the directory where you created it to your secrets manager. If you reused a CA, delete your working copy of `ca.key`.

The CA lasts 5 years, and you [replace your own CA](agents-and-tools-mcp-tunnels-claude-enterprise-replace-the-ca.md#replace-your-own-ca) more than 90 days before it expires.

Your own server certificate

The deployment runs no setup component and no renewal job, so [renew your server certificate](agents-and-tools-mcp-tunnels-claude-enterprise-manage-your-certificates.md#renew-your-server-certificate) before it expires.



Dedicate the CA to the tunnel. Anyone who holds a connect token can impersonate your proxy if they can get a certificate for your tunnel domain from your CA.

If you already created a CA for this option and it’s active on the tunnel, use its `ca.crt` and skip steps 1 and 3, because a new CA takes one of the tunnel’s two places.

Create and check the certificates before you deploy:

1.  1

    ### Create the CA

    In your certificate system, create a self-signed root CA that meets all the [CA certificate requirements](agents-and-tools-mcp-tunnels-claude-enterprise-certificate-requirements.md#ca-certificate-requirements). Save its certificate as `ca.crt`.

2.  2

    ### Issue the server certificate

    Directly from that CA, issue `tls.crt` and `tls.key` that meet all the [server certificate requirements](agents-and-tools-mcp-tunnels-claude-enterprise-certificate-requirements.md#server-certificate-requirements). With the domain from the tunnel’s page, name one of these:

    - The wildcard `*.<your-tunnel-domain>`
    - Each route’s hostname, such as `docs.abc123.tunnel.anthropic.com`

3.  3

    ### Add the CA to the tunnel

    With an Owner, [add the CA to the tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-manage-your-certificates.md#add-a-ca-to-the-tunnel).

4.  4

    ### Check the server certificate

    [Check the server certificate](agents-and-tools-mcp-tunnels-claude-enterprise-manage-your-certificates.md#check-a-server-certificate), and continue only if it passes.

5.  5

    ### Give the certificate to the proxy

    In `values.yaml`, replace the `certificates` block with this one.

    values.yaml

    

    ``` shiki
    certificates:
      serverCertSecret: tunnel-tls
    ```

    From the directory that holds the certificate and its key, create that Secret.

    ``` shiki
    kubectl -n mcp-tunnel create secret generic tunnel-tls \
      --from-file=tls.crt --from-file=tls.key
    ```

    

## Deploy the chart

These steps give you a reference deployment, and you are responsible for adapting it to your organization’s security requirements.

### Review the rendered manifests

From the directory that holds `values.yaml`, render the chart to `rendered.yaml` with the chart version and digest that you verified.

```python
helm template mcp-tunnel \
  oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
  -n mcp-tunnel \
  -f values.yaml > rendered.yaml
```



Review `rendered.yaml`, and check that each `image` has a digest that you verified. An image that you built on a verified one for a forward proxy has your own digest.

### Install the chart

HelmHelm

Argo CDArgo CD

kubectl applykubectl apply

Helm

Keep `mcp-tunnel` in the release name. If a script supplies the digest, make the script stop on an empty value, because Helm then installs whichever chart the registry serves.

```python
helm install mcp-tunnel \
  oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
  -n mcp-tunnel \
  -f values.yaml &&
  kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel
```



If the install fails, find the fix under [Helm install fails with a hook error](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md#helm-install-fails-with-a-hook-error).

Argo CD

1.  1

    ### Create the Application

    
    Reusing the Application of a running tunnel stack replaces that stack.

    Give the Application the install’s name from [Store the connect token](#store-the-connect-token), and set its destination to the namespace with that name.

    Keep the setup token’s Secret out of the Application’s manifests, because the setup component runs before Argo CD applies them. With your own CA, keep `tunnel-ca` out too, so that a prune can’t remove it.

2.  2

    ### Pin the chart that you verified

    **Argo CD 3.1 or later:** Use this `oci://` source, and keep the chart digest in `targetRevision`. With a version there, Argo CD deploys whichever chart the registry serves.

    ``` shiki
    source:
      repoURL: oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel
      path: .
      targetRevision: <chart-digest>
    ```

    

    **Before Argo CD 3.1:** Use a source with a `chart` field, which accepts only a version. Copy the verified chart to a registry that you control and that has immutable tags, and set the exact version.

3.  3

    ### Add your values and sync

    Add your values under `helm.valuesObject` in the `source` block. If you reuse values that set `setup.skip: true`, set it to `false` for this sync. Then, sync.

    If the sync fails, find the fix under [An Argo CD sync fails at setup](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md#an-argo-cd-sync-fails-at-setup).

4.  4

    ### Finish the deployment

    With your own CA, set `setup.skip: true` after the first sync, and sync again. Without that value, later [setup runs on Argo CD](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#argo-cd) can give running pods a certificate that the tunnel doesn’t trust. Continue when the pods are Ready.

kubectl apply

Apply `rendered.yaml` with `kubectl apply -f rendered.yaml` or Kustomize. Then, run `kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel`.

If the pods don’t become Ready, find the fix under [A rollout doesn’t finish](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md#a-rollout-does-not-finish).

Record the chart version and digest beside `values.yaml`, because each later change needs them. Don’t delete these Secrets:

- `tunnel-connect`
- `tunnel-ca` or `tunnel-tls`, while `values.yaml` names it
- With a setup token or your own CA, `mcp-tunnel`, which holds the CA key that [renews the server certificate](agents-and-tools-mcp-tunnels-claude-enterprise-maintain.md#renew-the-server-certificate)

### Revoke the setup token

With the **Setup token** option, revoke the token as soon as setup passes.

A running install doesn’t need the token. If you stored one for this install, first delete its Secret, which doesn’t revoke the token. Leave that install’s `certificates.setupTokenSecret` value in place, because later upgrades and syncs work without the Secret.

```python
kubectl -n mcp-tunnel delete secret tunnel-setup
```



If no setup token was created for the tunnel, skip the following steps.



Until the setup token is revoked or expires, its holder can add or revoke a CA on the tunnel.

To revoke a setup token and check the tunnel’s CAs, do these steps once for each token:

1.  1

    ### Revoke the token

    If the token isn’t revoked yet, ask an Owner to revoke it under **Setup tokens** on the tunnel’s page.

2.  2

    ### Print the CA fingerprints

    [Print the CA fingerprint](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#print-the-ca-fingerprint) of each install of the tunnel, including stopped ones and any that share a cluster or host. Use each install’s own name and cluster context on Helm or its own deployment directory on Docker Compose. An added host uses its first host’s CA.

3.  3

    ### Compare the fingerprints with the tunnel’s page

    Ask the Owner to compare the fingerprints with **Certificates** on the tunnel’s page, because revoking the token doesn’t remove a CA that it added. Don’t expect a forward proxy’s CA among them.

If nobody can account for a listed CA, work with an Owner to follow [Revoke an unused certificate](agents-and-tools-mcp-tunnels-claude-enterprise-repairs.md#revoke-an-unused-certificate), which first rules out an old CA that an install still serves. If the CA is still unexplained after that check, also [respond to a compromised MCP tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-compromise.md), even if the Owner revoked it.

### Check the connection

Search the tunnel client’s log for `relay authenticated`, which shows that Anthropic accepted the [connect token](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#tunnel-credentials).

```python
kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway
kubectl -n mcp-tunnel logs -l app.kubernetes.io/component=gateway -c tunnel-client --prefix --tail=-1 |
  grep -E "relay authenticated|at capacity"
```



Each pod shows `2/2` under `READY`, the `relay authenticated` lines list your route names, and no `at capacity` line appears.

If your output differs, find your case in [Check an MCP tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#check-the-connection). Only the tool call in [Verify the tunnel](#verify) proves that the domain and the certificate are correct.

## Add your servers as connectors

For another install of an existing tunnel, skip each server that already has a connector.

Each MCP server needs one custom connector. Its URL joins the route name, the tunnel domain from the tunnel’s page, and the server’s path, as in `https://docs.abc123.tunnel.anthropic.com/mcp`.

If the OAuth authorization server is inside your network or its source-IP allowlist blocks Anthropic, first find its case:

- **No route on the tunnel:** [Set up OAuth sign-in](agents-and-tools-mcp-tunnels-claude-enterprise-oauth.md) in place of the following steps.
- **A route and no [split metadata](agents-and-tools-mcp-tunnels-claude-enterprise-oauth.md#publish-split-metadata):** [Set the Tunnel OAuth configuration](agents-and-tools-mcp-tunnels-claude-enterprise-oauth.md#set-the-tunnel-oauth-configuration) in place of the following steps.
- **A route and split metadata:** Check that `authorization_servers` in this MCP server’s `/.well-known/oauth-protected-resource` lists that route’s hostname, or sign-in can fail. If it does, continue. If it doesn’t, edit that document as step 4 of [Publish split metadata](agents-and-tools-mcp-tunnels-claude-enterprise-oauth.md#publish-split-metadata) shows.

Give an Owner the connector URL, the [authentication settings](https://claude.com/docs/connectors/custom/add-unlisted#choose-authentication-settings) to choose, and any OAuth client ID. To add the connector, the Owner then follows these steps:

1.  1

    ### Start a custom connector

    In claude.ai, go to **Organization settings \> Connectors** and click **Add** or **Add connector**. Select the custom connector option. If the dialog asks for a type, select **Web**.

2.  2

    ### Enter the URL, name, and authentication settings

    Enter the connector URL, check or enter the name, and then choose the authentication settings.

3.  3

    ### Add the connector

    Leave **Tunnel OAuth configuration** off and click **Add**.

## Verify

For another install of an existing tunnel, repeat the test until the `mcp-proxy` log of this install shows `request completed` with status `200` or `202`.

Test the tunnel with a member of your organization. The member finds the connector in their connector settings in claude.ai and clicks **Connect** to sign in, as [Add a connector by URL](https://claude.com/docs/connectors/custom/add-unlisted#add-a-connector-by-url) describes. Then, the member asks Claude to use one of the connector’s tools.

Within 2 minutes of the call, run the following command.

```python
kubectl -n mcp-tunnel logs -l app.kubernetes.io/component=gateway \
  -c mcp-proxy --prefix --tail=-1 --since=2m | grep "request completed"
```



Find the line with the connector’s hostname in `request_host`. Your MCP server’s response is in `status`:

- **`200` or `202` at the time of the request:** The tunnel works.
- **`401` before sign-in:** This is normal.
- **No line or another status for the call:** [Find where the request failed](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#find-where-a-request-failed).

With several clusters or hosts, read the log on each, and repeat the call until each one shows a new line, unless your procedure names the install to test.

## Clean up

Only when you don’t need the tunnel anymore, [remove the tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-remove-a-tunnel.md).

## More on MCP tunnels



[How MCP tunnels work](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md)

Get access and follow a request’s path.

[Set up with Docker Compose](agents-and-tools-mcp-tunnels-claude-enterprise-setup-docker-compose.md)

Deploy on a Linux host and test a tool call.



[Migration](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md)

Upgrade a release or leave research preview.



[Troubleshooting](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md)

Match a symptom or an error to its fix.

## Reference



[Configuration](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md)

Proxy settings and chart values.



[Network requirements](agents-and-tools-mcp-tunnels-claude-enterprise-network-requirements.md)

Hostnames, ports, and forward proxy settings.



[Limits and credentials](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md)

Credential lifetimes and maximums.



[Security model](agents-and-tools-mcp-tunnels-claude-enterprise-security.md)

What a tunnel protects and what remains.



[Setup repairs](agents-and-tools-mcp-tunnels-claude-enterprise-repairs.md)

Run setup again or revoke an unused CA.



[Releases](agents-and-tools-mcp-tunnels-claude-enterprise-releases.md)

Versions and digests.



[Wrong domain or ID](agents-and-tools-mcp-tunnels-claude-enterprise-correct-a-domain-or-id.md)

Correct the value that setup stored.



[Certificate requirements](agents-and-tools-mcp-tunnels-claude-enterprise-certificate-requirements.md)

Rules for your CA and server certificate.

[PreviousMCP tunnel troubleshooting in Claude Enterprise](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md)[NextWith Docker Compose](agents-and-tools-mcp-tunnels-claude-enterprise-setup-docker-compose.md)
