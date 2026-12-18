---
title: "Email - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/self-hosted/email"
category: "04-API-Reference/Other"
fetched_at: "2026-12-18T06:27:54Z"
tags: ["api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Self-hosted Managed Agents](managed-agents-self-hosted.md)

# Email

Connect your self-hosted Claude Managed Agents server to an SMTP server so that it can send risk detection alerts and tell you when it pauses an agent.



To request access to self-hosted Claude Managed Agents, contact your Anthropic account team. If you belong to a Claude Console organization that already has access, [sign in to the Claude Console](platform-claude-com-playground.md) and switch to that organization. Then reload this page.

[Risk detection](managed-agents-self-hosted-risk-detection.md) emails you when a daily check finds new high-risk sessions and when it pauses an agent. Set up email once, on the server, before you turn on risk detection.

## Before you begin

- **A self-hosted Claude Managed Agents release that includes risk detection:** [Upgrade every server](managed-agents-self-hosted-upgrade.md) first.
- **An SMTP server:** It must offer STARTTLS with a certificate that your server trusts. You can [trust your own certificate authority](#trust-your-own-certificate-authority). Your server must reach it directly on port 587 unless you set [another port](#email-settings).

## Set up email

1.  Add your SMTP server to the [settings file](managed-agents-self-hosted-configuration-reference.md#where-settings-go). Every email goes to all the addresses in `recipients`, and each recipient sees the others. The emails link to the address in `console.url`.

    ``` shiki
    mail:
      host: smtp.example.com
      from: cma-server@example.com
      recipients:
        - alerts@example.com
      username: mailer
    console:
      url: https://cma.example.com
    ```

    

    If the file already has a `console` section, add `url` to it. The server doesn’t start if the file has two `console` sections. On Kubernetes, put the settings under `config` in your existing `server` block. Helm keeps only the last of two blocks with the same name and shows no error. With the quickstart’s mock sign-in provider, the file is `compose.config.oidc.yaml`.

2.  Set the password as `CMA_MAIL__PASSWORD` in the server’s environment. If the SMTP server needs no sign-in, remove `username` and set no password.

    Docker ComposeDocker Compose
    KubernetesKubernetes

    Docker Compose

    Add the password to `.env` in single quotes. Write a single quote in the password as `\'`. The password can’t have a backslash at the end or right before a single quote.

    ```
    CMA_MAIL__PASSWORD='your-password'
    ```

    

    Kubernetes

    To keep the password out of your shell history, run this command on its own, type the password, and press Enter:

    ``` shiki
    IFS= read -rs SMTP_PASSWORD
    ```

    

    Then, add it to the `cma-server-keys` Secret with this command, which keeps the Secret’s other keys. If `server.secretName` is set, use that name instead. If your values file has `earlierNames: true`, find the names to use on this page in [Earlier object and command names](managed-agents-self-hosted-upgrade-special-cases.md#object-names).

    ``` shiki
    [ -n "$SMTP_PASSWORD" ] && printf '{"data":{"CMA_MAIL__PASSWORD":"%s"}}' "$(printf %s "$SMTP_PASSWORD" | base64 | tr -d '\n')" \
      | kubectl -n cma-server patch secret cma-server-keys --type merge --patch-file /dev/stdin
    unset SMTP_PASSWORD
    ```

    

    The command prints `patched` when it works.

3.  Restart the server. A restart fails a check that is running.

    Docker ComposeDocker Compose
    KubernetesKubernetes

    Docker Compose

    Use a terminal with no `ANTHROPIC_`, `CMA_`, `SSL_CERT_`, or proxy variables set. Use the same `COMPOSE_FILE` value or `-f` options that started the stack.

    Run `docker compose up -d --force-recreate cma-server`, and check that `docker compose ps cma-server` shows `healthy`. If it doesn’t, run `docker compose logs migrate cma-server`.

    Kubernetes

    Follow [Apply a change to the settings file](managed-agents-self-hosted-configuration-reference.md#apply-a-change-to-the-settings-file).

## Check the result

Send a test email to each recipient. Replace `user@example.com` with the address.

Docker ComposeDocker Compose

KubernetesKubernetes

Docker Compose

On an Arm host, replace `linux_amd64` with `linux_arm64`.

```python
docker compose exec cma-server /opt/cma-server/bin/linux_amd64/cma-server check-mail \
  -config /etc/cma-server/config.yaml -to user@example.com
```



Kubernetes

```python
kubectl -n cma-server exec deployment/cma-server -- /usr/local/bin/cma-server check-mail \
  -config /etc/cma-server/config.yaml -to user@example.com
```



The command says whether the SMTP server accepted the email. If it fails, see [Settings errors](managed-agents-self-hosted-risk-detection-troubleshooting.md#settings-errors). To confirm that the servers use the settings, find `risk detection digest email: on` in the startup log.

Then, [turn on risk detection for your agents](managed-agents-self-hosted-risk-detection-setup.md).

## Technical details

### Trust your own certificate authority

- **Docker Compose:** If `.env` already sets `SSL_CERT_FILE`, add the certificate to that file. Otherwise, save it beside `docker-compose.yml` as `ca.pem`, and run `chmod go+r ca.pem`. Uncomment the mount to `/etc/cma-server/ca.pem` in `docker-compose.yml`, and set `SSL_CERT_FILE=/etc/cma-server/ca.pem` in `.env`. If the `cma-server` service has its own `volumes:` list, add the mount there too. At each upgrade, copy `ca.pem` and repeat the `docker-compose.yml` edits before you start the new stack.
- **Kubernetes:** If `server.trustedCA.configMapName` is set, add the certificate to that ConfigMap’s `ca.pem` because other connections can use it. Otherwise, run `kubectl -n cma-server create configmap cma-trusted-ca --from-file=ca.pem`, and set that value to `cma-trusted-ca`.

Then, restart the server as in [Set up email](#set-up-email).

### Email settings

For what each label in this table means, see [How to read the tables](managed-agents-self-hosted-configuration-reference.md#how-settings-work). On Docker Compose and Kubernetes, put every setting except the password in the settings file. If you set any `mail` setting other than the password, the server doesn’t start without the three required ones.

[TABLE]

[PreviousSingle sign-on](managed-agents-self-hosted-configure.md)[NextAgent identity and credentials](managed-agents-self-hosted-agent-identity.md)
