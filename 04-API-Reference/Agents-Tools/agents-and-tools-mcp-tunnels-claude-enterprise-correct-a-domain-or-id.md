---
title: "Wrong MCP tunnel domain or ID in Claude Enterprise - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/correct-a-domain-or-id"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-18T06:26:39Z"
tags: ["api", "enterprise", "mcp"]
---

2.  [Claude Enterprise](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md)

# Wrong MCP tunnel domain or ID in Claude Enterprise

Steps to correct a tunnel domain or ID that setup stored.

The setup component stores the tunnel domain and ID at its first run and can’t check the domain. When a troubleshooting fix sends you here, follow these steps in order.

For a research preview tunnel in claude.ai (its page shows a **Beta** badge or **Beta token**, or has no **Connect tokens** section), these instructions apply only on release 3.0.0 or later. On an earlier release, follow [Upgrading from research preview](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md#upgrading-from-research-preview) or contact your Anthropic account team.

An Owner (Owner or Primary Owner) opens the tunnel’s page from [**Organization settings \> Tunnels**](https://claude.ai/admin-settings/tunnels) in claude.ai.

Unless a step says otherwise, these rules apply:

- **Helm:** Commands use `values.yaml` and the name `mcp-tunnel`.
- **Docker Compose:** Commands run in the install’s deployment directory.
- **An install with [another install name](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#use-another-name):** Use that name in place of `mcp-tunnel` in each of its steps and commands, including on linked pages.
- **Argo CD or `kubectl apply` (including Kustomize):** Follow the Helm instructions wherever your tool has none of its own.

## Edit the value

With Argo CD, turn off automated sync first, because it deploys each edit immediately. With Argo CD, also record `setup.skip`, and set it to `false`.

Then, have an Owner read the values on the correct tunnel’s page. Edit each wrong value, and don’t deploy it yet:

- **Helm:** `tunnel.domain` or `tunnel.id` in your values
- **Docker Compose:** `TUNNEL_DOMAIN` or `TUNNEL_ID` in the [first host](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md#first-host)’s `.env`

## Get credentials for the correct tunnel

Skip to [Deploy the correct value](#deploy-the-correct-value) if only the domain was wrong. Also skip to that section if all of these are true:

- This install’s connect token is on the correct tunnel’s page.
- Its [certificate authority (CA) fingerprint](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#print-the-ca-fingerprint) is there, not revoked.
- Setup never passed with another tunnel’s setup token.

### Store a connect token

Skip this section where the connect token is on the correct tunnel’s page. Otherwise, ask an Owner for one there. On an added host, wait until a later step links here.

HelmHelm

Docker ComposeDocker Compose

Helm

1.  1

    ### Record the old Secret’s name

    Record the old Secret’s name from `tunnel.connectTokenSecret`.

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

    Set `tunnel.connectTokenSecret` to the new name.

Docker Compose

From the deployment directory, store the connect token in `data/connect-token`.

```python
(
  sudo -v && printf 'Connect token: ' && read -rs TOKEN; echo
  [ -n "$TOKEN" ] && printf %s "$TOKEN" |
    sudo install -m 0400 -o 65532 -g 65532 /dev/stdin data/connect-token &&
    sudo ls -l data/connect-token
)
```



The listing shows the current time and a size above zero.

### Let the correct tunnel trust your CA

Follow only the steps for your CA.

#### With your own CA or server certificate

If you [supplied the CA or the server certificate](agents-and-tools-mcp-tunnels-claude-enterprise-certificates.md), have an Owner look for the CA on the correct tunnel’s page:

- **The CA is revoked there:** Don’t add it. [Replace the revoked CA](agents-and-tools-mcp-tunnels-claude-enterprise-replace-the-ca.md#if-the-ca-was-revoked), and use the old fingerprint in steps 2 and 3 of [Revoke the unused credentials](#revoke-the-unused-credentials).
- **The CA isn’t there:** Ask the Owner to [add the CA](agents-and-tools-mcp-tunnels-claude-enterprise-manage-your-certificates.md#add-a-ca-to-the-tunnel).

Then, [deploy the correct value](#deploy-the-correct-value).

#### With a CA that setup created

If setup created the CA, it needs room under the [tunnel maximums](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#tunnel-limits) and a setup token on the correct tunnel. To get both, follow these steps:

1.  1

    ### Make room for the CA if needed

    If an Owner finds two other CAs under **Certificates** that aren’t revoked, [revoke an unused certificate](agents-and-tools-mcp-tunnels-claude-enterprise-repairs.md#revoke-an-unused-certificate) on that tunnel.

2.  2

    ### Get a setup token

    Ask the Owner for a setup token.

3.  3

    ### On Helm, store the setup token

    Create the setup token’s Secret, and paste the token at the prompt.

    ``` shiki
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

## Deploy the correct value

Follow only the steps for your server certificate, then [test the tunnel with a tool call](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#test-the-tunnel-with-a-tool-call).

### With your own server certificate

Setup doesn’t run with this option. An install made with `kubectl apply` always uses it. To deploy the correct value, follow these steps:

1.  1

    ### Check the domain in the certificate

    [Check the certificate](agents-and-tools-mcp-tunnels-claude-enterprise-manage-your-certificates.md#check-a-server-certificate) against the correct domain.

    On Docker Compose, also print each host’s names with `sudo openssl x509 -in data/tls.crt -noout -ext subjectAltName`, and compare them with that domain.

2.  2

    ### Renew the certificate if a check fails

    If a check fails, [renew your server certificate](agents-and-tools-mcp-tunnels-claude-enterprise-manage-your-certificates.md#renew-your-server-certificate) for that domain.

3.  3

    ### Correct any added host

    On Docker Compose, correct `.env` on each added host with a wrong value, because it still takes calls and fails them. For a new ID, also [store a connect token](#store-a-connect-token) there.

4.  4

    ### Apply the change

    [Apply the change](agents-and-tools-mcp-tunnels-claude-enterprise-apply-a-change.md#apply-a-change) in the cluster or, on Docker Compose, on each host whose `.env` or token changed, one at a time.

### With a server certificate that setup issues

Remove the stored domain and run setup, even if only the ID is wrong. Setup needs no valid setup token unless you got one for the correct tunnel. If setup fails, [correct the setup error](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md#setup-errors) and repeat the command or sync.

HelmHelm

Docker ComposeDocker Compose

Helm



After you remove the stored domain, new pods can’t start until setup passes.

To remove the stored domain and run setup, do these steps in order:

1.  1

    ### Prepare the command

    Unless you use Argo CD, prepare this command without running it. Use your recorded [chart version and digest](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#helm-upgrade-options), and add `--set setup.force=true` after `-f values.yaml`.

    ``` shiki
    helm upgrade mcp-tunnel \
      oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
      -n mcp-tunnel \
      -f values.yaml &&
      kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel &&
      kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway
    ```

    

2.  2

    ### Remove the stored domain

    ``` shiki
    kubectl -n mcp-tunnel patch secret mcp-tunnel -p '{"data":{"tunnel-domain":null}}'
    ```

    

3.  3

    ### Run setup immediately

    Immediately run the prepared command. With Argo CD, start a full sync with no `setup.force` instead.

4.  4

    ### Wait for the rollout

    When setup has passed, wait until any rollout has ended and `kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway` lists no `Terminating` pod.

5.  5

    ### Restart the pods

    Run `kubectl -n mcp-tunnel rollout restart deployment/mcp-tunnel`, because the upgrade doesn’t always replace the pods.

Docker Compose

If only an added host has the wrong value, skip these steps. On that host, correct `.env` and, for a new ID, [store a connect token](#store-a-connect-token). Then, [copy the first host’s certificate](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md#copy-a-new-certificate) to that host only, which applies the change.

Otherwise, to remove the stored domain and run setup, do these steps in order:

1.  1

    ### Remove the stored domain

    On the first host, remove the stored domain.

    ``` shiki
    sudo rm data/tunnel-domain
    ```

    

2.  2

    ### Run setup immediately

    Immediately run setup. Without a setup token for the correct tunnel, run only `docker compose run --rm -T setup`. Otherwise, use the following command.

    From the deployment directory, run the setup component, which writes its CA and the proxy’s server certificate to `data/` and keeps a CA that it finds there. Paste the setup token at the prompt.

    ``` shiki
    (
      printf 'Setup token: '; read -rs API_TOKEN; echo
      export API_TOKEN
      docker compose run --rm -T -e API_TOKEN setup </dev/null
    )
    ```

    

    The log ends with `init completed successfully`.

3.  3

    ### Update the first host

    [Apply the change](agents-and-tools-mcp-tunnels-claude-enterprise-apply-a-change.md#apply-a-change).

4.  4

    ### Correct each added host

    On each host that you added from this one, correct `.env` and, for a new ID, [store a connect token](#store-a-connect-token).

5.  5

    ### Copy the new certificate

    [Copy the new certificate](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md#copy-a-new-certificate) to those hosts, which applies the change.

If an Owner finds this install’s [CA fingerprint](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#print-the-ca-fingerprint) revoked under **Certificates** on the correct tunnel, [replace the CA that setup created](agents-and-tools-mcp-tunnels-claude-enterprise-replace-the-ca.md#replace-the-ca-that-setup-created) now. Record the old fingerprint, and use it in steps 2 and 3 of [Revoke the unused credentials](#revoke-the-unused-credentials).

## Revoke the unused credentials

Always do step 1. Skip steps 2 and 3 unless another tunnel (the wrong tunnel) is involved: this install or an added host used its ID or tokens, setup ran for it, or it lists the CA.



When a CA is revoked, requests fail immediately on any install that still uses it, until an Owner adds it again or you replace it.

Revoke a CA only on the wrong tunnel, and keep each token or CA that one of its installs still uses.

1.  1

    ### Revoke the setup tokens that you got

    Have an Owner revoke each setup token that you got for the correct tunnel (under **Setup tokens**), unless it’s already revoked. On Helm, delete any `tunnel-setup` Secret.

2.  2

    ### Compare the CA fingerprints

    Print the CA fingerprint of this install and of the wrong tunnel’s installs, including stopped ones, each with its own name. Keep this install’s CA on the wrong tunnel if another install there prints the same fingerprint.

3.  3

    ### Revoke credentials on the wrong tunnel

    On the wrong tunnel’s page, have an Owner revoke the tokens that this install and its added hosts used there and, unless you keep it, the CA with this install’s fingerprint.

4.  4

    ### Delete the old Secret if you replaced it

    If you stored a new connect token on Helm, delete the old Secret that you recorded. Keep the `mcp-tunnel` Secret.

5.  5

    ### Restore your Argo CD settings

    With Argo CD, restore `setup.skip` and automated sync.

## More on MCP tunnels



[How MCP tunnels work](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md)

Get access and follow a request’s path.

[Set up with Helm](agents-and-tools-mcp-tunnels-claude-enterprise-setup.md)

Deploy on Kubernetes and test a tool call.

[Set up with Docker Compose](agents-and-tools-mcp-tunnels-claude-enterprise-setup-docker-compose.md)

Deploy on a Linux host and test a tool call.



[Expiry and renewal](agents-and-tools-mcp-tunnels-claude-enterprise-maintain.md)

Track when tokens and certificates expire.



[Migration](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md)

Upgrade a release or leave research preview.



[Troubleshooting](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md)

Match a symptom or an error to its fix.

## More reference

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

[PreviousSetup repairs](agents-and-tools-mcp-tunnels-claude-enterprise-repairs.md)[NextReleases](agents-and-tools-mcp-tunnels-claude-enterprise-releases.md)
