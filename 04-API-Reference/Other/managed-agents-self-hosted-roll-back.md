---
title: "Roll back an upgrade - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/self-hosted/roll-back"
category: "04-API-Reference/Other"
fetched_at: "2026-12-16T06:21:25Z"
tags: ["api"]
---

# Roll back an upgrade

Copy page



Return a self-hosted Claude Managed Agents deployment to the release that it ran before an upgrade, with or without restoring the database backup.

Copy page





To request access to self-hosted Claude Managed Agents, contact your Anthropic account team. If you belong to a Claude Console organization that already has access, [sign in to the Claude Console](platform-claude-com-playground.md) and switch to that organization. Then reload this page.

## Who needs to roll back

Roll back when an upgrade of self-hosted Claude Managed Agents causes a problem that you can’t fix. You return from the new release to the old release, the one that you ran before. If the upgrade itself failed, [troubleshoot the upgrade](managed-agents-self-hosted-troubleshooting.md#upgrades) first, because you might be able to finish it.

If you use workload authorization grants, read the [rollback rules for grants](https://platform.claude.com/docs/en/managed-agents/self-hosted/workload-authorization-grants#if-you-roll-back-an-upgrade) before you continue. A rollback can lose their credentials or bring back access that you removed.

## Choose how to roll back

You can’t reverse an upgrade’s migration, so how you roll back depends on whether the old release can run on the migrated database.

| Method | Use when | Effect on your database |
|----|----|----|
| **Redeploy** the old release | The old release accepts the migrated database. | You keep every record. |
| **Restore** your backup | The old release refuses the migrated database. | You lose everything written since the backup started. |

If you aren’t sure, try a redeploy. An old release that refuses the database leaves it unchanged, so you can still restore.



If you redeploy 0.16.x or earlier, sessions that the new release served can fail or end and can lose their `/workspace` files.

Check the new archive’s `CHANGELOG.md` for extra work to go back from each release. Add that work to the next two steps, which both methods share.

## Prepare the old release’s files

If you’ve added settings since the upgrade, look up each one’s rollback steps in the [documentation in the new archive](managed-agents-self-hosted.md#where-to-start). You have to undo some, such as TLS for the egress gateway, while the new release still runs. Record what you undo.

The old server can’t start with a setting from a later release, so go back to the files that it had before the upgrade:

Kubernetes

Docker Compose

Kubernetes

1.  Save a copy of the new release’s values files, because repeating the upgrade overwrites them.
2.  Put the old server values file and each old sandbox values file in the top directory of the old release’s archive.

Docker Compose

1.  Save a copy of `.env` and `compose.config.yaml` from the new Compose directory. Repeating the upgrade overwrites them, and they might hold your only copy of a secret.
2.  Open the same two files in the old Compose directory, where the stack ran before the upgrade.

The old files can give back access that you took away later, so repeat these changes in them:

- **Sign-in issuers:** Replace `auth.issuers` with its current value. Otherwise, one person might be able to pass as another.
- **Removed access:** Remove any access that the new files don’t allow, such as a group’s role or an allowed host.
- **Replaced credentials:** Update each credential that you replaced during or after the upgrade.
- **Egress gateway:** If you turned it on after the upgrade, turn it on here too. Otherwise, sandboxes get their earlier network access back.

## Turn off idle cleanup

Idle cleanup deletes a session’s `/workspace` files after the session has been idle for a set time. On 0.17.x or earlier and after any restore, it can delete files that you still need.

Turn it off for every rollback, because a redeploy can end in a restore. Change both releases’ files so that it stays off whichever release you start.

Kubernetes

Docker Compose

Kubernetes

Write down any `dispatcher.retentionDays` value in the new sandbox values files. Then, change it to `0` in each old and new file that sets it.

Docker Compose

Write down any `CMA_SANDBOX_WORKSPACE_KEEP` value in the new `.env`. Then, set `CMA_SANDBOX_WORKSPACE_KEEP=0` in both `.env` files, which is safe on a release without idle cleanup. Add the line if it’s missing, because the default limit is 7 days.

**If you’re restoring, continue with [Restore a database backup](managed-agents-self-hosted-restore-a-backup.md).** If you’re redeploying, go on to the next step.

## Redeploy the old release

Plan for an outage. Stop your clients and let running sessions finish if they can. Then, stop any workers that you started yourself.

If the old release is 0.16.x or earlier, [copy the files that you need](managed-agents-self-hosted-restore-a-backup.md#copy-files) now, because sessions can lose them when it starts.

Kubernetes

Docker Compose

Kubernetes

Set `$server` to the name of your server’s Deployment:

```python
server=$(kubectl -n cma-server get deployment -l anthropic.com/role=server -o jsonpath='{.items[*].metadata.name}')
echo "$server"
```



If the output is empty, check that `kubectl` points to the right cluster.

Then, replace the new release with the old one:

1.  Stop the dispatcher, which manages sandboxes, and end the sandbox pods. For each environment, run these commands with its namespace after `-n`:

    ``` shiki
    kubectl -n cma scale deployment cma-dispatcher --replicas=0
    kubectl -n cma wait --for=delete pod -l anthropic.com/role=dispatcher \
      --field-selector=status.phase=Running --timeout=2m
    kubectl -n cma delete pod -l anthropic.com/role=sandbox
    ```

    

2.  Stop your servers:

    ``` shiki
    kubectl -n cma-server scale deployment/$server --replicas=0
    kubectl -n cma-server wait --for=delete pod -l anthropic.com/role=server --timeout=90s
    ```

    

3.  In a second terminal, deploy the server chart from the old archive’s top directory.

    If you use autoscaling, the usual `helm upgrade` doesn’t start stopped servers. To start them, follow the two steps in [Autoscaled servers](managed-agents-self-hosted-upgrade-special-cases.md#autoscaling).

    ``` shiki
    helm upgrade cma-server kubernetes/server/chart --namespace cma-server -f cma-server-values.yaml --wait
    ```

    

4.  While Helm waits, read the migration log in your first terminal. A failed migration’s log disappears, so repeat step 3 if you miss it.

    ``` shiki
    kubectl -n cma-server logs job/$server-migrate
    ```

    

    The right log shows the old release’s number after `binary:`. If you see the new release’s, run the command again.

    If the log contains `cannot downgrade`, wait for Helm to fail. Then, skip the rest of this page and [restore a database backup](managed-agents-self-hosted-restore-a-backup.md).

5.  After Helm succeeds, deploy the sandbox chart in the second terminal. Run this command for each environment with its own Helm release name, namespace, and sandbox values file:

    ``` shiki
    helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
    ```

    

Docker Compose

Set up the terminal where you run Compose commands:

- Run `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`. Otherwise, Compose passes their values to your server, which uses them for model calls.
- If your stack uses extra Compose files, list every file in `COMPOSE_FILE`, including `docker-compose.yml` and any `docker-compose.override.yml`. For example, run `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`.
- If your stack has a custom project name, export it as `COMPOSE_PROJECT_NAME`.

Then, replace the new stack with the old one:

1.  Run `unset CMA_SANDBOX_WORKSPACE_KEEP`, because a value in your terminal overrides the `0` in `.env`.

2.  Wait 2 minutes for idle sandboxes to save their memory store files. If you set `CMA_SANDBOX_MAX_IDLE`, wait 1 minute longer than its value instead.

3.  In the new Compose directory, stop the sandboxes and then the rest of the stack:

    ``` shiki
    docker compose stop sandbox
    docker compose down
    ```

    

4.  In the old Compose directory, start the stack. The command waits until the server is ready.

    ``` shiki
    docker compose up --build -d
    ```

    

    If it fails, run `docker compose logs`. If the log contains `cannot downgrade`, stop here and [restore a database backup](managed-agents-self-hosted-restore-a-backup.md).

## Check the result

Restart any port-forward and any workers that you stopped. Then, [start a session](managed-agents-self-hosted-call-the-api.md#start-a-session) and ask the agent to run a command. If the command runs, start your clients again. If this check or an earlier step fails, [troubleshoot your deployment](managed-agents-self-hosted-troubleshooting.md).

## Turn idle cleanup back on later

While idle cleanup is off, idle sessions keep their files, so watch your disk space. Leave it off for as long as either of these applies:

- **You run 0.17.x or earlier:** Wait until you upgrade again.
- **You recently restored a backup:** Wait until your usual idle limit, such as 7 days, has passed since the restore.

When neither applies, put your limit back:

Kubernetes

Docker Compose

Kubernetes

In the running release’s sandbox values files, set `dispatcher.retentionDays` to the values that you wrote down. To apply them, run the sandbox chart’s `helm upgrade` for each environment from that release’s archive.

Docker Compose

Set up the terminal where you run Compose commands:

- Run `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`. Otherwise, Compose passes their values to your server, which uses them for model calls.
- If your stack uses extra Compose files, list every file in `COMPOSE_FILE`, including `docker-compose.yml` and any `docker-compose.override.yml`. For example, run `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`.
- If your stack has a custom project name, export it as `COMPOSE_PROJECT_NAME`.

Then, change the limit and apply it:

1.  In the running release’s `.env`, set `CMA_SANDBOX_WORKSPACE_KEEP` to the value that you wrote down. If you added the line, delete it instead.
2.  Wait until no session is running, because the next command stops running sandboxes.
3.  In that release’s Compose directory, run `docker compose up --build -d`.

## Next steps



[Restore a database backup](managed-agents-self-hosted-restore-a-backup.md)

Finish the rollback when the old release refuses your database.



[Upgrade self-hosted Claude Managed Agents](managed-agents-self-hosted-upgrade.md)

Upgrade again after you’ve fixed the problem.
