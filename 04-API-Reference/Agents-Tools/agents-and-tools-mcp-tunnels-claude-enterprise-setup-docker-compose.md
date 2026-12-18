---
title: "Set up an MCP tunnel in Claude Enterprise with Docker Compose - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/setup-docker-compose"
category: "04-API-Reference/Agents-Tools"
fetched_at: "2026-12-18T06:27:33Z"
tags: ["api", "connectors", "docker", "enterprise", "mcp"]
---

2.  [Claude Enterprise](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md)

# Set up an MCP tunnel in Claude Enterprise with Docker Compose

Create a tunnel in claude.ai, deploy the tunnel stack on a Linux host with Docker Compose, and add your MCP servers as connectors.

You, the engineer, deploy the [tunnel stack](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#how-it-works) on a Linux host. An Owner (Owner or Primary Owner) does the steps in claude.ai. Run the commands in bash or zsh. For Kubernetes, [set up the tunnel with Helm](agents-and-tools-mcp-tunnels-claude-enterprise-setup.md) instead.

If you already have a research preview tunnel in claude.ai, first read [Upgrading from research preview](agents-and-tools-mcp-tunnels-claude-enterprise-migration.md#upgrading-from-research-preview). The page for such a tunnel shows a **Beta** badge or **Beta token**, or has no **Connect tokens** section.

## Prerequisites

You need the following for the deployment:

- A Linux host or VM with Docker Compose 2.24 or later
- A user with access to Docker and `sudo`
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

Choose the first option that fits, and tell the Owner whether you need a setup token.

| Option | Use when | Trade-off |
|----|----|----|
| Your own server certificate | The CA key must stay out of the deployment | You create a dedicated CA, and you issue and renew the certificate |
| Your own CA | The deployment can’t have a setup token or access to `api.anthropic.com` | You create the CA, and its key is in the deployment |
| Setup token | Neither of the others fits | The CA key is in the deployment |

The first two options are [your own certificates](agents-and-tools-mcp-tunnels-claude-enterprise-certificates.md).

## Create a tunnel and its tokens

If you only need one more host beside a running Docker Compose install, [add a host](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md#add-a-host) instead of following this page.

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

## Write the deployment files

These steps give you a reference deployment, and you are responsible for adapting it to your organization’s security requirements.

For more hosts, set up the first one here, and then [add a host](agents-and-tools-mcp-tunnels-claude-enterprise-several-installs.md#add-a-host).

### Prepare the deployment directory

For another install of an existing tunnel, use the same tunnel ID and domain. For any install, if you copied the release to a private registry, use your copies’ addresses in `PROXY_IMAGE` and `TUNNEL_CLIENT_IMAGE`.



If the host already runs a tunnel stack from a directory named `mcp-tunnel`, use another [install name](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#use-another-name). The same name replaces that stack’s containers and can overwrite its files.

Create the directory and its `.env` file with your tunnel ID, tunnel domain, and image digests.

```python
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

Run the remaining commands from this directory.

Ask an Owner to compare the tunnel ID and domain in `values.yaml` (Helm) or `.env` (Docker Compose) with the tunnel’s page, because the setup component can’t detect a wrong domain.

### Write docker-compose.yaml



The proxy doesn’t authenticate its caller, so any process that can reach it can reach your MCP servers.

Keep other processes away from the proxy:

- Keep the Compose file free of `ports` entries.
- Keep other containers off the Docker network that Compose creates.
- Limit who can run processes on the host.

Create the Compose file.

```python
cat > docker-compose.yaml <<'EOF'
x-hardening: &hardening
  user: "65532:65532"
  read_only: true
  security_opt:
    - no-new-privileges:true
  cap_drop:
    - ALL
  logging:
    options:
      max-size: "10m"
      max-file: "3"

services:
  setup:
    <<: *hardening
    image: ${PROXY_IMAGE:?}
    entrypoint: ["/setup"]
    command:
      - init
      - --api-url=https://api.anthropic.com
      - --output=dir:/data
      - --transport=relay
      - --tunnel-id=${TUNNEL_ID:?}
      - --tunnel-domain=${TUNNEL_DOMAIN:?}
      - --skip-token
      - --register-ca
    volumes:
      - ./data:/data
    profiles: ["setup"]

  mcp-proxy:
    <<: *hardening
    image: ${PROXY_IMAGE:?}
    command: ["-config=/etc/mcp-gateway/config.yaml", "-tunnel-domain=${TUNNEL_DOMAIN:?}"]
    # Only these files: the proxy must not read the CA key or the connect token.
    volumes:
      - {type: bind, source: ./config/mcp-proxy.yaml, target: /etc/mcp-gateway/config.yaml, read_only: true, bind: {create_host_path: false}}
      - {type: bind, source: ./data/tls.crt, target: /data/tls.crt, read_only: true, bind: {create_host_path: false}}
      - {type: bind, source: ./data/tls.key, target: /data/tls.key, read_only: true, bind: {create_host_path: false}}
    restart: unless-stopped
    # Longer than shutdown_timeout in the proxy config
    stop_grace_period: 35s

  tunnel-client:
    <<: *hardening
    image: ${TUNNEL_CLIENT_IMAGE:?}
    command: ["connect", "--config=/etc/tunnel-client/config.yaml"]
    environment:
      TUNNEL_ID: ${TUNNEL_ID:?}
    # Compose stops the client before the proxy, and restarts it with the proxy.
    depends_on:
      mcp-proxy: {condition: service_started, restart: true}
    volumes:
      - {type: bind, source: ./config/tunnel-client.yaml, target: /etc/tunnel-client/config.yaml, read_only: true, bind: {create_host_path: false}}
      - {type: bind, source: ./data/connect-token, target: /etc/tunnel-client/connect-token, read_only: true, bind: {create_host_path: false}}
    restart: unless-stopped
    # Longer than drain_timeout in the client config
    stop_grace_period: 70s
EOF
```



### Add forward proxy values

Skip this section unless your network has a forward proxy.

1.  1

    ### Prepare the forward proxy’s address

    Give the setup component and the tunnel client the forward proxy’s address in the `HTTPS_PROXY` environment variable:

    - Start the address with `http://`.
    - Don’t set `HTTP_PROXY`. You need no `NO_PROXY`, because only connections to Anthropic use the forward proxy.
    - If the forward proxy requires credentials, prefer a rule that lets the stack through without them.

2.  2

    ### Add the address to the Compose file

    In `docker-compose.yaml`, add a line such as `HTTPS_PROXY: http://proxy.example.corp:3128` under `environment` for each of these services:

    - **`tunnel-client`:** Use its existing `environment` key.
    - **`setup`:** Add an `environment` key. If you deleted this service to use your own server certificate, skip it.

3.  3

    ### Use any images that you built

    Point the deployment at each image that you built for the forward proxy, if any.

    In `.env`, set `PROXY_IMAGE` for `tunnel-gateway` and `TUNNEL_CLIENT_IMAGE` for `tunnel-client`, each as `<repository>@<digest>`. Sign in to your registry on each host.

### Write the proxy and client configs

The tunnel stack needs at least one [route to a server](agents-and-tools-mcp-tunnels-claude-enterprise-overview.md#how-it-works). Each route follows these rules:

- **Name:** Use lowercase letters, digits, and hyphens.
- **Internal URL:** Use the form `scheme://host:port` with no path. An `https://` URL also needs `include_system_cas` or a mounted `ca_file` from the [proxy settings](agents-and-tools-mcp-tunnels-claude-enterprise-configuration.md#proxy-settings).
- **Server:** Route only to MCP servers that [require OAuth](agents-and-tools-mcp-tunnels-claude-enterprise-security.md#require-authentication) and, if sign-in needs it, to their authorization server. That server needs a route for [OAuth sign-in through a tunnel](agents-and-tools-mcp-tunnels-claude-enterprise-oauth.md) if it’s inside your network or its source-IP allowlist blocks Anthropic.

For another install of an existing tunnel, use the same routes.

From the deployment directory, create the config files with these edits:

- Replace `docs` and `search` with your routes. List each one twice: under `routes` in the proxy config and by name under `servers` in the tunnel client config.
- To protect against server-side request forgery, set `upstream.allowed_ips` to the narrowest ranges that cover the servers that you route to.
- Leave `${TUNNEL_ID}` as written.

```python
cat > config/mcp-proxy.yaml <<'EOF'
listen_addr: ":8080"
log_level: info
shutdown_timeout: 30s
# The proxy then refuses unknown keys in this file.
local_tunnel_client: true
tls:
  cert_file: /data/tls.crt
  key_file: /data/tls.key
routes:
  docs: http://docs-mcp.example.corp:8080
  search: http://10.0.12.7:9000
upstream:
  allowed_ips:
    - 10.0.0.0/8
EOF

cat > config/tunnel-client.yaml <<'EOF'
relay:
  tunnel_id: ${TUNNEL_ID}
  token_file: /etc/tunnel-client/connect-token
proxy:
  url: http://mcp-proxy:8080
  allow_non_loopback: true
drain_timeout: 60s
servers:
  - name: docs
  - name: search
EOF

chmod 644 config/*.yaml
```



## Set up the certificates

If you use your own certificates and the tunnel already has a setup token, first [revoke the setup token](#revoke-the-setup-token) and check the tunnel’s CAs. Then, return here, and skip that step when you reach it.

Setup tokenSetup token

Your own CAYour own CA

Your own server certificateYour own server certificate

Setup token

From the deployment directory, run the setup component, which writes its CA and the proxy’s server certificate to `data/` and keeps a CA that it finds there. Paste the setup token at the prompt.

```python
(
  printf 'Setup token: '; read -rs API_TOKEN; echo
  export API_TOKEN
  docker compose run --rm -T -e API_TOKEN setup </dev/null
)
```



The log ends with `init completed successfully`.

If setup fails, keep `data/`, correct the [setup error](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md#setup-errors), and run the command again.

Your own CA

The CA lasts 5 years, and you [replace your own CA](agents-and-tools-mcp-tunnels-claude-enterprise-replace-the-ca.md#replace-your-own-ca) more than 90 days before it expires.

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

    ### Point the setup component at the CA

    In `docker-compose.yaml`, replace the `--register-ca` line with this one.

    docker-compose.yaml

    

    ``` shiki
          - --ca-dir=/data/own-ca
    ```

4.  4

    ### Copy the CA and run setup

    From the deployment directory, copy the CA into `data/` and run setup.

    ``` shiki
    sudo install -d -m 0700 -o 65532 -g 65532 data/own-ca &&
      sudo install -m 0400 -o 65532 -g 65532 /path/to/ca.crt /path/to/ca.key data/own-ca/ &&
      docker compose run --rm -T setup
    ```

    

    The log ends with `init completed successfully`. If it doesn’t, correct the [setup error](agents-and-tools-mcp-tunnels-claude-enterprise-troubleshooting.md#setup-errors).

5.  5

    ### Secure the CA key

    Move the CA’s `ca.key` from the directory where you created it to your secrets manager. If you reused a CA, delete your working copy of `ca.key`.

    Keep the copy in `data/own-ca`, which setup reads.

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

    ### Remove the setup component

    Delete the `setup` service from `docker-compose.yaml`.

6.  6

    ### Give the certificate to the proxy

    From the deployment directory, copy the certificate and its key into `data/`.

    ``` shiki
    sudo install -m 0600 -o 65532 -g 65532 /path/to/tls.crt /path/to/tls.key data/
    ```

    

### Revoke the setup token

With the **Setup token** option, revoke the token as soon as setup passes. A running install and its renewals don’t need it.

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

## Start the stack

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

Then, start the stack.

```python
docker compose up -d
```



### Schedule certificate renewal

Skip this section only if you use your own server certificate.

A daily command [renews the server certificate](agents-and-tools-mcp-tunnels-claude-enterprise-maintain.md#renew-the-server-certificate), which lasts 90 days, when 30 days or less remain. To test and schedule the command, follow these steps:

1.  1

    ### Test the command

    Put the deployment directory’s path in this command and run it once.

    ``` shiki
    cd /path/to/mcp-tunnel && docker compose run --rm -T setup renew-cert --output=dir:/data --renew-before=720h
    ```

    

    On a new install, the log shows `server certificate not yet due for renewal; skipping`.

2.  2

    ### Schedule the command

    Schedule the command daily as a user with access to Docker, for example with cron, and alert when it fails.

### Protect the data directory

The `data/` directory holds the TLS key, the connect token, and, unless you use your own server certificate, the CA key. Protect it with your file-permission and encryption-at-rest controls. Treat access to Docker as root access, and keep an encrypted backup. Renew the backup after each new CA or token.

### Check the connection

Search the tunnel client’s log for `relay authenticated`, which shows that Anthropic accepted the [connect token](agents-and-tools-mcp-tunnels-claude-enterprise-limits.md#tunnel-credentials).

```python
docker compose logs tunnel-client | grep -E "relay authenticated|at capacity"
```



The `relay authenticated` lines list your route names, and no `at capacity` line appears.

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
docker compose logs --since 2m mcp-proxy | grep "request completed"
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

[Set up with Helm](agents-and-tools-mcp-tunnels-claude-enterprise-setup.md)

Deploy on Kubernetes and test a tool call.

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

[PreviousWith Helm](agents-and-tools-mcp-tunnels-claude-enterprise-setup.md)[NextForward proxy](agents-and-tools-mcp-tunnels-claude-enterprise-forward-proxy.md)
