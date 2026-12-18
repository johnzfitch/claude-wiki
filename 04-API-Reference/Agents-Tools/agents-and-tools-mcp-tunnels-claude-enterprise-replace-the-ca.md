---
title: "Replace an MCP tunnel CA in Claude Enterprise - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/replace-the-ca"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-18T06:27:01Z"
tags: ["api", "enterprise", "mcp"]
---

2.  [Claude Enterprise](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md)

# Replace an MCP tunnel CA in Claude Enterprise

Move a running tunnel to a new certificate authority, whether setup created the CA or you supplied it.

Requests fail when your MCP tunnel’s certificate authority (CA) expires, and the [tunnel stack](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#how-it-works) doesn’t renew it. Finish the replacement before the CA’s [expiry date](agents-and-tools-mcp-tunnels-claude-enterprise-maintain.md#track-expiry-dates) or, if you supplied a CA and its key, more than 90 days before. If a credential leaked, first check [when to respond to a leak](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-leak.md#choose-a-response).

If you already have a research preview tunnel in claude.ai, first read [Upgrading from research preview](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md#upgrading-from-research-preview). The page for such a tunnel shows a **Beta** badge or **Beta token**, or has no **Connect tokens** section.

## Choose your procedure

Find what you supplied when you deployed. Every `kubectl apply` or Kustomize install uses the last row and the Helm steps. For a revoked CA, first read [If the CA was revoked](#if-the-ca-was-revoked).

| You supplied | Helm values | Docker Compose `setup` service | Procedure |
|----|----|----|----|
| No certificate | No `caSecret` or `serverCertSecret` | `--register-ca` | [Replace the CA that setup created](#replace-the-ca-that-setup-created) |
| A CA and its key | `caSecret` | `--ca-dir` | [Replace your own CA](#replace-your-own-ca) |
| A server certificate | `serverCertSecret` | None | [Replace the CA of your server certificate](#replace-the-ca-of-your-server-certificate) |

### If the CA was revoked

Follow the [procedure for what you supplied](#choose-your-procedure), with these changes:

- If a connect token leaked, first deploy the new token, as [Respond to a leaked token](agents-and-tools-mcp-tunnels-claude-enterprise-respond-to-a-leak.md#respond-to-a-leaked-token) describes.
- Skip revoking the old CA.
- If the procedure uses a setup token, still have an Owner revoke it and, on Helm, delete the `tunnel-setup` Secret.

## Prepare for the replacement

Each procedure needs the following:

- A terminal with OpenSSL 3 and access to each install
- For `helm upgrade`, the chart version and digest from your records or a [recovered digest](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#helm-upgrade-options)
- An Owner
- Room for one more CA under the tunnel’s [limit of two CAs](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#tunnel-limits)

An Owner (Owner or Primary Owner) opens the tunnel’s page from [**Organization settings \> Tunnels**](https://claude.ai/admin-settings/tunnels) in claude.ai. If **Certificates** lists two that aren’t revoked, including expired ones, use the first case that matches:

| Case | What to do |
|----|----|
| A replacement is partway done, and setup didn’t stop at the limit of two certificates | Continue it with the old fingerprint from your records, and make no room. |
| Two clusters or [first hosts](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md#first-host) each use one of them | [Remove one install](#remove-one-install-to-make-room). |
| Any other case | [Revoke an unused certificate](agents-and-tools-mcp-tunnels-claude-enterprise-repairs.md#revoke-an-unused-certificate). |

If setup stopped at the limit during a replacement, don’t start that procedure again. After you make room, continue at **Run setup** with the old fingerprint from your records.

Unless a step says otherwise, these rules apply:

- **Helm:** Commands use `values.yaml` and the name `mcp-tunnel`.
- **Docker Compose:** Commands run in the install’s deployment directory.
- **An install with [another install name](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#use-another-name):** Use that name in place of `mcp-tunnel` in each of its steps and commands, including on linked pages.
- **Argo CD or `kubectl apply` (including Kustomize):** Follow the Helm instructions wherever your tool has none of its own.

### Remove one install to make room

[Remove the install](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md#remove-one-cluster-or-host) whose CA expired or expires first, after you remove any hosts that you added to it. Then, find your case:

- **The other CA needs no replacement:** Add the install again, and stop there.
- **Otherwise:** Add it only after the procedure’s last step, because a new CA takes the room that the procedure needs.

To add it, [add the cluster](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md#add-a-cluster) or [add each host](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md#add-a-host), and don’t reuse a revoked CA. For hosts with no first host left, first get new tokens and [set up a Docker Compose host](agents-and-tools-mcp-tunnels-claude-enterprise-setup-docker-compose.md) with the same tunnel and routes, skipping **Create a tunnel and its tokens**.

## Replace the CA that setup created

Use these steps only if you supplied no certificate. If your Helm values set `caSecret` or `serverCertSecret`, [choose another procedure](#choose-your-procedure).

The setup component keeps a stored CA when it runs again, so you delete that CA and then run setup. First, [prepare for the replacement](#prepare-for-the-replacement), and don’t delete the CA until the tunnel has room for a new one. Then, check these conditions, and correct any value that differs:

HelmHelm

Docker ComposeDocker Compose

Helm

Check these values in `values.yaml` or, on Argo CD, in the Application:

- `tunnel.domain` is set.
- `certificates` has only `setupTokenSecret`, which names the `tunnel-setup` Secret.
- `setup.skip` isn’t `true`.

Docker Compose

The `setup` service and `.env` match the [reference deployment](agents-and-tools-mcp-tunnels-claude-enterprise-setup-docker-compose.md#write-docker-compose-yaml), apart from your own values, any forward proxy lines, and any `COMPOSE_PROJECT_NAME` line.

To replace the CA, work in the cluster or on the [first host](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md#first-host), and use your install’s name if it isn’t `mcp-tunnel`:

1.  1

    ### Record the old fingerprint

    [Print the CA fingerprint](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#print-the-ca-fingerprint) and record it.

2.  2

    ### Get a setup token

    Ask an Owner to create a [setup token](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#tunnel-credentials) for this tunnel under **Setup tokens**.

    HelmHelm
    Docker ComposeDocker Compose

    Helm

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

    Docker Compose

    Keep the token ready to paste.

3.  3

    ### Delete the stored CA

    
    You can’t undo deleting the stored CA, and nothing can renew the server certificate until setup passes.

    Delete the CA, then run setup immediately.

    HelmHelm
    Docker ComposeDocker Compose

    Helm

    ``` shiki
    kubectl -n mcp-tunnel patch secret mcp-tunnel \
      -p '{"data":{"ca.crt":null,"ca.key":null,"ca-pending.crt":null,"ca-pending.key":null}}'
    ```

    

    Docker Compose

    ``` shiki
    sudo rm data/ca.crt data/ca.key
    ```

    

4.  4

    ### Run setup

    HelmHelm
    Docker ComposeDocker Compose

    Helm

    Upgrade at your recorded chart version and digest with no further edit. With Argo CD, start a manual sync instead.

    ``` shiki
    helm upgrade mcp-tunnel \
      oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
      -n mcp-tunnel \
      -f values.yaml &&
      kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel &&
      kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway
    ```

    

    Docker Compose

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

    If setup fails, [correct the setup error](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md#setup-errors) and run it again before you continue. If you continue without doing so, the failure stays hidden: the proxy serves its current certificate until that expires. The daily renewal doesn’t report the problem until 30 days before that date.

5.  5

    ### Serve the new certificate

    Check that the stored CA signed the stored server certificate. Continue only if the check prints `OK`. Otherwise, revoke nothing.

    HelmHelm
    Docker ComposeDocker Compose

    Helm

    The first command overwrites any `ca.crt` in the current directory.

    ``` shiki
    kubectl -n mcp-tunnel get secret mcp-tunnel -o jsonpath='{.data.ca\.crt}' | base64 -d > ca.crt
    kubectl -n mcp-tunnel get secret mcp-tunnel -o jsonpath='{.data.tls\.crt}' | base64 -d |
      openssl verify -no-CApath -no-CAstore -CAfile ca.crt &&
      kubectl -n mcp-tunnel rollout restart deployment/mcp-tunnel &&
      kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel
    ```

    

    Docker Compose

    Run the check.

    ``` shiki
    sudo openssl verify -no-CApath -no-CAstore -CAfile data/ca.crt data/tls.crt
    ```

    

    From the deployment directory, rerun `docker compose logs --since 1h mcp-proxy` until it shows `TLS certificate reloaded` with a time after setup ran. If that line is missing after 2 minutes, [create the proxy and tunnel client containers again](agents-and-tools-mcp-tunnels-claude-enterprise-apply-a-change.md#apply-a-change) instead.

    If you added hosts, [copy the new certificate to each one](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md#copy-a-new-certificate).

6.  6

    ### Check the new CA

    Print the CA fingerprint again, and compare it with the old one. If it hasn’t changed, revoke nothing, check this procedure’s conditions, and start again at **Delete the stored CA**.

    Otherwise, wait until no old pod is left (Helm) and each added host has the new server certificate (Docker Compose). Then, [test the tunnel with a tool call](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#test-the-tunnel-with-a-tool-call).

7.  7

    ### Revoke the old CA and the setup token

    
    When a CA is revoked, requests fail immediately on any install that still uses it, until an Owner adds it again or you replace it.

    When the test passes, ask an Owner to revoke the CA with the old fingerprint under **Certificates**.

    Keep the setup token until the test passes, too. Have an Owner revoke each setup token that you got for this replacement (under **Setup tokens**), unless it’s already revoked. On Helm, delete any `tunnel-setup` Secret.

## Replace your own CA

Use these steps only if you supplied a CA and its key, because they put the CA key in the deployment. The setup component issues each server certificate for 90 days and refuses a CA that expires sooner.

First, [prepare for the replacement](#prepare-for-the-replacement). Then, follow these steps to replace your CA:

1.  1

    ### Record the old CA’s fingerprint

    [Print the CA fingerprint](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#print-the-ca-fingerprint) and record it.

2.  2

    ### Create the new CA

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

3.  3

    ### Add the new CA to the tunnel

    With an Owner, [add the CA to the tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-manage-your-certificates.md#add-a-ca-to-the-tunnel).

4.  4

    ### Issue a server certificate from the new CA

    HelmHelm
    Docker ComposeDocker Compose

    Helm

    
    This step puts the new certificate in service, and `helm rollback` doesn’t undo that.

    To issue the certificate, work in each cluster, and use your install’s name if it isn’t `mcp-tunnel`. Use a new Secret name in place of `tunnel-ca`.

    From the directory that holds the `ca.crt` and `ca.key` to deploy, create the CA’s Secret.

    ``` shiki
    kubectl -n mcp-tunnel create secret generic tunnel-ca \
      --from-file=ca.crt --from-file=ca.key
    ```

    

    Record the old Secret’s name from `certificates.caSecret`, then set that value to the new name.

    To run setup, upgrade with `setup.force=true` at your recorded chart version and digest. With Argo CD, instead run one full sync with `setup.skip: false`, then set it back to `true`.

    ``` shiki
    helm upgrade mcp-tunnel \
      oci://us-docker.pkg.dev/anthropic-public-registry/charts/tunnel:<chart-version>@<chart-digest> \
      -n mcp-tunnel \
      -f values.yaml \
      --set setup.force=true
    ```

    

    Docker Compose

    The command overwrites the old CA’s files in `data/own-ca/` before it runs setup. Only before you run it the first time, put the old `ca.crt` (`sudo cat data/own-ca/ca.crt`) in your secrets manager with the old `ca.key`. Keep both until the old CA is revoked, because going back needs them.

    Run the command from the deployment directory (on the [first host](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md#first-host) if you added hosts). Replace `/path/to` with the directory that holds the new CA.

    ``` shiki
    sudo install -m 0400 -o 65532 -g 65532 /path/to/ca.crt /path/to/ca.key data/own-ca/ &&
      docker compose run --rm -T setup
    ```

    

5.  5

    ### Check the certificate, then restart or reload the proxy

    From the directory that holds the new `ca.crt`, check that the new CA signed the stored certificate. If the check doesn’t print `OK`, revoke nothing. Instead, [correct any setup error](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md#setup-errors) and repeat the previous step, but don’t overwrite the old Secret name in your records.

    HelmHelm
    Docker ComposeDocker Compose

    Helm

    In each cluster, run these commands.

    ``` shiki
    kubectl -n mcp-tunnel get secret mcp-tunnel -o jsonpath='{.data.tls\.crt}' | base64 -d |
      openssl verify -no-CApath -no-CAstore -CAfile ca.crt &&
      kubectl -n mcp-tunnel rollout restart deployment/mcp-tunnel &&
      kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel
    ```

    

    Wait until the rollout ends and `kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway` shows no old pod.

    To go back while the old CA is active and has more than 90 days left, set `certificates.caSecret` to the old name and run setup as in the previous step. Then, repeat this step with the old `ca.crt` before anyone revokes the new CA, and don’t revoke the old one. Finally, [revoke an unused certificate](agents-and-tools-mcp-tunnels-claude-enterprise-repairs.md#revoke-an-unused-certificate) and delete the new Secret.

    Docker Compose

    On the same host, run the check. Replace `/path/to/mcp-tunnel` with the deployment directory.

    ``` shiki
    sudo cat /path/to/mcp-tunnel/data/tls.crt | openssl verify -no-CApath -no-CAstore -CAfile ca.crt
    ```

    

    From the deployment directory, rerun `docker compose logs --since 1h mcp-proxy` until it shows `TLS certificate reloaded` with a time after setup ran. If that line is missing after 2 minutes, [create the proxy and tunnel client containers again](agents-and-tools-mcp-tunnels-claude-enterprise-apply-a-change.md#apply-a-change) instead.

    If you added hosts, [copy the new certificate to each one](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md#copy-a-new-certificate).

    To go back while the old CA is active and has more than 90 days left, repeat the previous step and this step with the old CA’s files, including the copy to each added host. Finish before anyone revokes the new CA, and don’t revoke the old one. Finally, [revoke an unused certificate](agents-and-tools-mcp-tunnels-claude-enterprise-repairs.md#revoke-an-unused-certificate).

6.  6

    ### Secure the new CA key

    Move the new CA’s `ca.key` from the directory where you created it to your secrets manager.

7.  7

    ### Test the tunnel

    When each install serves the new certificate, [test the tunnel with a tool call](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#test-the-tunnel-with-a-tool-call).

8.  8

    ### Revoke the old CA

    
    When a CA is revoked, requests fail immediately on any install that still uses it, until an Owner adds it again or you replace it.

    When the test passes, ask an Owner to revoke the CA with the old fingerprint under **Certificates**.

9.  9

    ### Delete the old CA’s Secret on Helm

    In each cluster, delete the Secret whose name you recorded and any unused new Secret from a repeated step. Keep the `mcp-tunnel` Secret and the one that `certificates.caSecret` names.

## Replace the CA of your server certificate

If you supplied a server certificate, first [prepare for the replacement](#prepare-for-the-replacement). Then, follow these steps to replace its CA:

1.  1

    ### Record the old CA’s fingerprint

    Use the `ca.crt` of the CA that signed the deployed `tls.crt`, and record the result.

    From the directory that holds `ca.crt`, print its SHA-256 fingerprint.

    ``` shiki
    openssl x509 -in ca.crt -noout -fingerprint -sha256 | cut -d= -f2 | tr -d : | tr A-F a-f
    ```

    

2.  2

    ### Create the new CA

    Dedicate the new CA to the tunnel, and keep its certificate in a new directory.

    In your certificate system, create a self-signed root CA that meets all the [CA certificate requirements](agents-and-tools-mcp-tunnels-claude-enterprise-certificate-requirements.md#ca-certificate-requirements). Save its certificate as `ca.crt`.

3.  3

    ### Add the new CA to the tunnel

    With an Owner, [add the CA to the tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-manage-your-certificates.md#add-a-ca-to-the-tunnel).

4.  4

    ### Deploy a certificate from the new CA

    [Renew your server certificate](agents-and-tools-mcp-tunnels-claude-enterprise-manage-your-certificates.md#renew-your-server-certificate) from the new CA on every install, and use the new `ca.crt` to check it.

5.  5

    ### Stop serving the old certificate

    HelmHelm
    Docker ComposeDocker Compose

    Helm

    In each cluster, run `kubectl -n mcp-tunnel rollout restart deployment/mcp-tunnel`.

    Wait until the rollout ends and `kubectl -n mcp-tunnel get pods -l app.kubernetes.io/component=gateway` shows no old pod.

    Docker Compose

    Continue only when each host meets one condition:

    - `docker compose logs --since 1h mcp-proxy` shows `TLS certificate reloaded` with a time after you copied the new files.
    - You created its containers again after that copy.

6.  6

    ### Test the tunnel

    When each install serves the new certificate, [test the tunnel with a tool call](agents-and-tools-mcp-tunnels-claude-enterprise-check-a-tunnel.md#test-the-tunnel-with-a-tool-call).

7.  7

    ### Revoke the old CA

    
    When a CA is revoked, requests fail immediately on any install that still uses it, until an Owner adds it again or you replace it.

    When the test passes, ask an Owner to revoke the CA with the old fingerprint under **Certificates**.

## Reference



[Configuration](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md)

Proxy settings and chart values.



[Setup repairs](agents-and-tools-mcp-tunnels-claude-enterprise-repairs.md)

Run setup again or revoke an unused CA.

[PreviousConnect token](agents-and-tools-mcp-tunnels-claude-enterprise-replace-a-connect-token.md)[NextYour server certificate](agents-and-tools-mcp-tunnels-claude-enterprise-manage-your-certificates.md)
