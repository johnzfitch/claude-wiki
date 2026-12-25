---
title: "MCP tunnel setup repairs in Claude Enterprise"
source_url: https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/repairs
description: "Steps to run setup again or with a new token, revoke an unused CA, and switch to a CA that setup added."
updated: 2026-12-18
---

# MCP tunnel setup repairs in Claude Enterprise

Run setup or revoke a certificate authority (CA) only when a step or fix sends you here. An Owner (Owner or Primary Owner) opens the tunnel’s page from [**Organization settings > Tunnels**](https://claude.ai/admin-settings/tunnels) in claude.ai.

For a research preview tunnel in claude.ai (its page shows a **Beta** badge or **Beta token**, or has no **Connect tokens** section), these instructions apply only on release 3.0.0 or later. On an earlier release, follow [Upgrading from research preview](migration.md#upgrading-from-research-preview) or contact your Anthropic account team.

Unless a step says otherwise, these rules apply:

* **Helm:** Commands use `values.yaml` and the name `mcp-tunnel`.
* **Docker Compose:** Commands run in the install’s deployment directory.
* **An install with [another install name](configuration.md#install-names):** Use that name in place of `mcp-tunnel` in each of its steps and commands, including on linked pages.
* **Argo CD or `kubectl apply` (including Kustomize):** Follow the Helm instructions wherever your tool has none of its own.

## Create a lost Docker Compose data directory again

If all of `data/` was lost, how you get it back depends on whether you have a current backup.

### Restore a backup

If all of `data/` was lost on Docker Compose and you have a current [backup of `data/`](setup-docker-compose.md#protect-the-data-directory), follow these steps:

**1. Restore the directory**

Restore `data/` with the same owner and mode.

**2. Update the server certificate**

The restored server certificate can be expired, so use the first case that matches:

* **Your own server certificate:** Copy the current one with the copy command in [Set up the certificates](setup-docker-compose.md#set-up-the-certificates).
* **An added host:** [Copy the certificate](several-installs.md#copy-a-new-certificate-to-added-hosts) from the first host.
* **The first host:** From the deployment directory, run the [renewal command](setup-docker-compose.md#schedule-certificate-renewal), `docker compose run --rm -T setup renew-cert --output=dir:/data --renew-before=720h`.

**3. Create the containers again**

[Create both containers again](apply-a-change.md#deploy-the-change).

### Rebuild without a backup

Without a current backup, follow these steps to rebuild `data/`:

**1. Create the directory**

Run `sudo install -d -m 0700 -o 65532 -g 65532 data`.

**2. Store the connect token**

[Store your connect token again](setup-docker-compose.md#start-the-stack), but don’t start the stack.

**3. Put the certificates back**

Use the case that fits:

* On the first host, copy your own CA with the command in [Set up the certificates](setup-docker-compose.md#set-up-the-certificates).
* With your own server certificate, use the copy command in [Set up the certificates](setup-docker-compose.md#set-up-the-certificates) on any host.
* With a CA that setup created, [run setup with a new token](#run-setup-with-a-new-token) on the first host.
* On an added host, unless you use your own server certificate, [copy the certificate](several-installs.md#copy-a-new-certificate-to-added-hosts) from the first host instead.

**4. Create the containers again**

Skip this step if [Switch to a CA that setup added](#switch-to-a-ca-that-setup-added) already did it. Otherwise, after setup passes or after the copy, [create both containers again](apply-a-change.md#deploy-the-change).

**5. Revoke a replaced connect token**

If the token is new, have an Owner [revoke the old token](replace-a-connect-token.md#revoke-the-old-token).

## Run setup again

Setup doesn’t run if your [certificate option](certificates.md#how-your-own-certificates-work) is your own server certificate, which `kubectl apply` requires. If setup needs a token, such as to add its CA to the tunnel, and has none that is valid, [run setup with a new token](#run-setup-with-a-new-token) instead.

> [!WARNING]
> Keep the `mcp-tunnel` Secret on Helm and Argo CD, and keep `data/` on Docker Compose. They can hold a CA already on the tunnel, which setup keeps.

To run setup again, follow the tab for your deployment tool.

**Helm**

* **The first install failed:** If `helm history mcp-tunnel -n mcp-tunnel` shows only a failed revision 1, run `helm uninstall mcp-tunnel -n mcp-tunnel`, which keeps that Secret. Then, [install the chart](setup.md#install-the-chart) again.
* **An upgrade failed:** Leave the release installed, and run the same `helm upgrade` again.
* **Any other case:** Leave the release installed, and [apply the change](apply-a-change.md#deploy-the-change). With your own CA, add `--set setup.force=true` after `-f values.yaml` to run setup.

**Argo CD**

1. Set `setup.skip: false`.
2. Start a full sync. After a failed sync, start it as in [An Argo CD sync fails at setup](troubleshooting.md#an-argo-cd-sync-fails-at-setup).
3. With your own CA, set `setup.skip` back to `true`.

**Docker Compose**

Run setup only on the [first host](several-installs.md#how-several-installs-work). On an added host, it can add a second CA to the tunnel and replace that host’s certificate.

If setup needs no token, as with your own CA, run only `docker compose run --rm -T setup`. Otherwise, or if you got a new setup token, use the following command.

From the deployment directory, run the setup component, which writes its CA and the proxy’s server certificate to `data/` and keeps a CA that it finds there. Paste the setup token at the prompt.

```bash
(
  printf 'Setup token: '; read -rs API_TOKEN; echo
  export API_TOKEN
  docker compose run --rm -T -e API_TOKEN setup </dev/null
)
```

The log ends with `init completed successfully`.

When setup passes, finish any install or procedure that it interrupted. If setup passes and interrupted nothing, check whether to [switch to a CA that setup added](#switch-to-a-ca-that-setup-added).

## Run setup with a new token

To replace a setup token that is missing or that setup failed with, follow these steps:

**1. Get a setup token**

Ask an Owner to create a [setup token](limits.md#tunnel-credentials) for this tunnel under **Setup tokens**.

**2. Store the token on Helm**

Skip this step on Docker Compose, where setup prompts for the token. If the old Secret holds the wrong credential, first record which one.

Create the setup token’s Secret, and paste the token at the prompt.

```bash
kubectl -n mcp-tunnel delete secret tunnel-setup --ignore-not-found
(
  printf 'Setup token: '; read -rs TOKEN; echo
  [ -n "$TOKEN" ] && printf %s "$TOKEN" |
    kubectl -n mcp-tunnel create secret generic tunnel-setup \
      --from-file=setup-token=/dev/stdin
)
```

`kubectl` prints `secret/tunnel-setup created`.

**3. Run setup**

Setup doesn’t run if your [certificate option](certificates.md#how-your-own-certificates-work) is your own server certificate, which `kubectl apply` requires. If the new token fails the same way, contact your Anthropic account team.

> [!WARNING]
> Keep the `mcp-tunnel` Secret on Helm and Argo CD, and keep `data/` on Docker Compose. They can hold a CA already on the tunnel, which setup keeps.

To run setup again, follow the tab for your deployment tool.

**Helm**

* **The first install failed:** If `helm history mcp-tunnel -n mcp-tunnel` shows only a failed revision 1, run `helm uninstall mcp-tunnel -n mcp-tunnel`, which keeps that Secret. Then, [install the chart](setup.md#install-the-chart) again.
* **An upgrade failed:** Leave the release installed, and run the same `helm upgrade` again.
* **Any other case:** Leave the release installed, and [apply the change](apply-a-change.md#deploy-the-change). With your own CA, add `--set setup.force=true` after `-f values.yaml` to run setup.

**Argo CD**

1. Set `setup.skip: false`.
2. Start a full sync. After a failed sync, start it as in [An Argo CD sync fails at setup](troubleshooting.md#an-argo-cd-sync-fails-at-setup).
3. With your own CA, set `setup.skip` back to `true`.

**Docker Compose**

Run setup only on the [first host](several-installs.md#how-several-installs-work). On an added host, it can add a second CA to the tunnel and replace that host’s certificate.

If setup needs no token, as with your own CA, run only `docker compose run --rm -T setup`. Otherwise, or if you got a new setup token, use the following command.

From the deployment directory, run the setup component, which writes its CA and the proxy’s server certificate to `data/` and keeps a CA that it finds there. Paste the setup token at the prompt.

```bash
(
  printf 'Setup token: '; read -rs API_TOKEN; echo
  export API_TOKEN
  docker compose run --rm -T -e API_TOKEN setup </dev/null
)
```

The log ends with `init completed successfully`.

When setup passes, finish any install or procedure that it interrupted. Then, do the next step.

**4. Revoke the token**

Do this step when setup passes.

Have an Owner revoke each setup token that you got for this install (under **Setup tokens**), unless it’s already revoked. On Helm, delete any `tunnel-setup` Secret.

If setup added a CA, or the procedure that sent you here goes on to serve a new certificate, [check the tunnel’s CAs](security.md#tunnel-change-monitoring) after that certificate is served. Otherwise, check them now.

An API key or token that you stored by mistake stays valid. If it’s a connect token that an install uses, [replace the connect token](replace-a-connect-token.md) instead of revoking it. Otherwise, revoking it cuts off its other uses, so check for them, then have it revoked. A setup token that belongs to another tunnel is on that tunnel’s page.

Then, unless setup interrupted a CA replacement, check whether to [switch to a CA that setup added](#switch-to-a-ca-that-setup-added).

## Revoke an unused certificate

Revoke a CA only after you find that no install uses it:

**1. List the CAs in use**

[Print the CA fingerprint](check-a-tunnel.md#print-the-ca-fingerprint) of each install of the tunnel, including stopped ones and any that share a cluster or host. Use each install’s own name and cluster context on Helm or its own deployment directory on Docker Compose. An added host uses its first host’s CA.

**2. Add an old CA that is still served**

The proxy can use an old CA that the command doesn’t print. Add the old fingerprint from your records in either case:

* A CA replacement failed or isn’t finished, or a CA was lost, and a proxy, including one on an added host, might still serve the old server certificate.
* An install that has ever connected to this tunnel prints either nothing or a fingerprint that an Owner doesn’t find under **Certificates**.

If you went back to the old CA, and a proxy, including one on an added host, might still serve a certificate from the new one, add the new CA’s fingerprint.

Instead of adding the new CA’s fingerprint, you can first finish going back to the old CA on each host.

If a case applies and you have no record, revoke nothing and contact your Anthropic account team.

**3. Compare and revoke**

> [!WARNING]
> When a CA is revoked, requests fail immediately on any install that still uses it, until an Owner adds it again or you replace it.

Revoke a CA only when no replacement is under way and each install passes a [tool call test](check-a-tunnel.md#test-the-tunnel-with-a-tool-call) on the CA that stays. If an install’s CA is revoked or expired, or the install serves no requests, it needs no test, but its CA stays on your list. A replacement that stopped at the [limit of two CAs](limits.md#tunnel-maximums) isn’t under way.

Have an Owner compare your list with the CAs under **Certificates** that aren’t revoked:

* **A CA isn’t on your list:** The Owner revokes it.
* **Each is on your list:** Revoke nothing.

To make room when each is on your list, [remove a cluster or host](several-installs.md#remove-one-cluster-or-host) whose CA no other install shares. If none fits, or the tunnel has one install, contact your Anthropic account team.

If nobody can account for a CA under **Certificates**, also [respond to a compromised tunnel](respond-to-a-compromise.md), even if the Owner revoked it. One entry for a CA that an install lost is accounted for, unless its key could be exposed.

## Switch to a CA that setup added

If the install worked before and an Owner finds that setup added a new CA under **Certificates**, the stored CA was lost. With OpenSSL 3, switch to the new CA in the cluster or on the [first host](several-installs.md#how-several-installs-work):

**1. Serve the new certificate**

Check that the stored CA signed the stored server certificate. Continue only if the check prints `OK`. Otherwise, revoke nothing.

**Helm**

The first command overwrites any `ca.crt` in the current directory.

```bash
kubectl -n mcp-tunnel get secret mcp-tunnel -o jsonpath='{.data.ca\.crt}' | base64 -d > ca.crt
kubectl -n mcp-tunnel get secret mcp-tunnel -o jsonpath='{.data.tls\.crt}' | base64 -d |
  openssl verify -no-CApath -no-CAstore -CAfile ca.crt &&
  kubectl -n mcp-tunnel rollout restart deployment/mcp-tunnel &&
  kubectl -n mcp-tunnel rollout status deployment/mcp-tunnel
```

**Docker Compose**

Run the check.

```bash
sudo openssl verify -no-CApath -no-CAstore -CAfile data/ca.crt data/tls.crt
```

From the deployment directory, rerun `docker compose logs --since 1h mcp-proxy` until it shows `TLS certificate reloaded` with a time after setup ran. If that line is missing after 2 minutes, [create the proxy and tunnel client containers again](apply-a-change.md#deploy-the-change) instead.

If you added hosts, [copy the new certificate to each one](several-installs.md#copy-a-new-certificate-to-added-hosts).

**2. Check the new CA**

[Print the CA fingerprint](check-a-tunnel.md#print-the-ca-fingerprint), and have an Owner compare it with the CA that setup added. If they don’t match, revoke nothing, and [replace the CA that setup created](replace-the-ca.md#replace-the-ca-that-setup-created).

Otherwise, wait until no old pod is left (Helm) and each added host has the new server certificate (Docker Compose). Then, [test the tunnel with a tool call](check-a-tunnel.md#test-the-tunnel-with-a-tool-call).

**3. Revoke the old CA and the setup token**

When the test passes, follow [Revoke an unused certificate](#revoke-an-unused-certificate), where the old CA is the one missing from your list.

Have an Owner revoke each setup token that you got for this install (under **Setup tokens**), unless it’s already revoked. On Helm, delete any `tunnel-setup` Secret.

## More on MCP tunnels

- [How MCP tunnels work](overview.md): Get access and follow a request’s path.
- [Set up with Helm](setup.md): Deploy on Kubernetes and test a tool call.
- [Set up with Docker Compose](setup-docker-compose.md): Deploy on a Linux host and test a tool call.
- [Expiry and renewal](maintain.md): Track when tokens and certificates expire.
- [Migration](migration.md): Upgrade a release or leave research preview.
- [Troubleshooting](troubleshooting.md): Match a symptom or an error to its fix.

## More reference

- [Configuration](configuration.md): Proxy settings and chart values.
- [Network requirements](network-requirements.md): Hostnames, ports, and forward proxy settings.
- [Limits and credentials](limits.md): Credential lifetimes and maximums.
- [Security model](security.md): What a tunnel protects and what remains.
- [Releases](releases.md): Versions and digests.
- [Wrong domain or ID](correct-a-domain-or-id.md): Correct the value that setup stored.
