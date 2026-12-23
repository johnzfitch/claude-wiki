---
title: "Restore a database backup - Claude Platform Docs"
source_url: "https://platform.claude.com/docs/en/managed-agents/self-hosted/restore-a-backup"
category: "04-API-Reference/Other"
fetched_at: "2026-12-23T06:25:50Z"
tags: ["api"]
---

2.  [Managed Agents](managed-agents-overview.md)
3.  [Self-hosted Managed Agents](managed-agents-self-hosted.md)
4.  [Upgrade](managed-agents-self-hosted-upgrade.md)

# Restore a database backup

Replace the database of a self-hosted Claude Managed Agents deployment with a backup and start the release that the backup came from.



To request access to self-hosted Claude Managed Agents, contact your Anthropic account team. If you belong to a Claude Console organization that already has access, [sign in to the Claude Console](platform-claude-com-playground.md) and switch to that organization. Then reload this page.

## Who needs to restore a backup

Restore a backup when you [roll back an upgrade](managed-agents-self-hosted-roll-back.md) of self-hosted Claude Managed Agents and the old release refuses the migrated database.

You can also restore without changing releases. In that case, “old” and “new” in these steps both mean the release that you run.



A restore discards everything that clients have written since the backup started.

A restore affects your agents’ work in these ways:

- **Workspace files:** Sessions created since the backup lose their `/workspace` files unless you [copy the files](#copy-files).
- **Files API outputs:** Those written after the backup are lost, so [download the outputs that you need](managed-agents-self-hosted-files.md#download-outputs) while the new release is still running.
- **Unfinished turns:** They run again, so their tool calls can repeat.

A restore also lifts later agent pauses, including those from risk detection. Unless you’re sure that no agent was paused and no sandbox was force-stopped since the backup, follow [Keep a pause through a database restore](managed-agents-self-hosted-keep-a-pause-through-a-database-restore.md). That page sends you back here for the restore steps.

If you use workload authorization grants, a restore can remove their credentials. Read the [rollback rules for grants](managed-agents-self-hosted-workload-authorization-grants.md#if-you-roll-back-an-upgrade) first.

## Before you begin

To restore a backup, you need the following:

- **The backup and its backup key:** You created both when you [backed up the database](managed-agents-self-hosted-upgrade.md#back-up-the-database). In the commands, replace `cma_server-<old-version>.dump.age` and `cma-backup.agekey` with their paths.
- **`age`:** The commands that load the backup decrypt it with the [`age` encryption tool](https://age-encryption.org). Use version 1.4.0 or later.
- **The old release’s archive and settings:** If you haven’t already, [prepare the old release’s files](managed-agents-self-hosted-roll-back.md#prepare-the-old-files) and [turn off idle cleanup](managed-agents-self-hosted-roll-back.md#turn-off-idle-cleanup).
- **Disk space for two databases:** Your current database stays until you delete it.
- **A database administrator login, if you deploy on Kubernetes:** You use it to create, rename, and delete databases.

## Load the backup into a second database

Stop your clients and any workers that you started yourself. Then, load the backup into a database of its own so that a failed load can’t harm your current one.

Any PostgreSQL role can connect to a new database and read its live session text. If your current database restricts `CONNECT` or has default privileges, repeat those settings right after you create the second one.

KubernetesKubernetes

Docker ComposeDocker Compose

Kubernetes

1.  Find your connection string, which names `<database>` and `<role>`, in `migrate.database.url` in the server values file. If that isn’t set, use `database.url`. Leave out any password, because the command prompts for it. Point any certificate path at a copy on this machine.

2.  Connect to the `postgres` database as a database administrator and create the second database:

    ``` shiki
    CREATE DATABASE <database>_restored OWNER <role>;
    ```

    

3.  Load the backup with a `pg_restore` that has the same major version as your database server. In the connection string, change the database to `<database>_restored`.

    ``` shiki
    age -d -i cma-backup.agekey cma_server-<old-version>.dump.age \
      | PGSSLMODE=require pg_restore -d '<connection-string-for-restored-database>' --no-owner --exit-on-error
    ```

    

If you get an error, fix its cause, run `DROP DATABASE <database>_restored;`, and repeat steps 2 and 3.

Docker Compose

Set up the terminal where you run Compose commands:

- Run `unset ANTHROPIC_BASE_URL ANTHROPIC_API_KEY ANTHROPIC_AUTH_TOKEN`. Otherwise, Compose passes their values to your server, which uses them for model calls.
- If your stack uses extra Compose files, list every file in `COMPOSE_FILE`, including `docker-compose.yml` and any `docker-compose.override.yml`. For example, run `export COMPOSE_FILE=docker-compose.yml:docker-compose.egress.yml`.
- If your stack has a custom project name, export it as `COMPOSE_PROJECT_NAME`.

Use this terminal for every `docker compose` command in the restore. To leave only the database running, follow these steps:

1.  Run `unset CMA_SANDBOX_WORKSPACE_KEEP`, because a value in your terminal can turn idle cleanup back on.
2.  Run `docker compose down` in the Compose directory where you last started the stack. After a failed redeploy, that’s the old one.
3.  Go to the old Compose directory and stay there for the rest of the restore.
4.  Start the database with `docker compose up -d --wait postgres`.

Create the second database and load the backup into it. Leave `$POSTGRES_USER` and `$POSTGRES_DB` as they are, because the container sets them.

```python
docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d postgres \
    -c "DROP DATABASE IF EXISTS ${POSTGRES_DB}_restored" -c "CREATE DATABASE ${POSTGRES_DB}_restored"' \
  && age -d -i cma-backup.agekey cma_server-<old-version>.dump.age \
  | docker compose exec -T postgres sh -c 'pg_restore -U "$POSTGRES_USER" -d "${POSTGRES_DB}_restored" --no-owner --exit-on-error'
```



A successful load prints `DROP DATABASE` and `CREATE DATABASE` with no error after them. If you get an error, fix its cause and run the command again.

Until you swap the databases, you can return to the new release. Run `docker compose down` here and then `docker compose up --build -d` in the new Compose directory.

## Swap the databases

Give the restored database your current database’s name so that your connection settings keep working. The current database stays on disk with `_upgraded` added to its name.

KubernetesKubernetes

Docker ComposeDocker Compose

Kubernetes

If a tool such as Argo CD manages your deployment, turn off its automated sync, or it can undo your changes and restart what you stop. Leave it off until everything runs again and the tool’s source matches what you deployed.

Set `$server` to the name of your server’s Deployment:

```python
server=$(kubectl -n cma-server get deployment -l anthropic.com/role=server -o jsonpath='{.items[*].metadata.name}')
echo "$server"
```



If the output is empty, check that `kubectl` points to the right cluster.

Stop everything before you swap, or sessions created since the backup can lose their files before you copy them:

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

3.  Connect to the `postgres` database as a database administrator and rename both databases:

    ``` shiki
    ALTER DATABASE <database> RENAME TO <database>_upgraded;
    ALTER DATABASE <database>_restored RENAME TO <database>;
    ```

    

    If a database is in use, close the connections that `pg_stat_activity` lists, such as a connection pooler’s. Then, rerun each statement that failed.

4.  Connect to `<database>` as `<role>` and run `ANALYZE;` to rebuild the statistics that PostgreSQL plans queries with. You can ignore warnings about system tables.

Docker Compose

1.  Rename both databases:

    ``` shiki
    docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d postgres \
        -c "ALTER DATABASE $POSTGRES_DB RENAME TO ${POSTGRES_DB}_upgraded" \
        -c "ALTER DATABASE ${POSTGRES_DB}_restored RENAME TO $POSTGRES_DB"'
    ```

    

2.  Rebuild the statistics that PostgreSQL plans queries with:

    ``` shiki
    docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c ANALYZE'
    ```

    

## Revoke outdated credentials

The restored database holds the secrets that you had when you took the backup, and your server can use them as soon as it starts. If you’ve replaced or removed a vault credential since then, revoke the earlier one at the service that issued it.

The database also holds the key that signs workers’ tokens. If you’ve replaced that key since the backup, delete the restored one so that your server creates a new key when it starts:

KubernetesKubernetes

Docker ComposeDocker Compose

Kubernetes

Connect to `<database>` as `<role>` and run this statement:

```python
DELETE FROM store_config WHERE key = 'worker_token_key';
```



Docker Compose

Run this command in the old Compose directory:

```python
echo "DELETE FROM store_config WHERE key = 'worker_token_key';" \
  | docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"'
```



## Stop schedules and workflows

A backup taken on 0.20.0 or later can hold work that restarts as soon as a server does. If your backup is from an earlier release, skip this step.

### Pause scheduled deployments

[Scheduled deployments](managed-agents-self-hosted-scheduled-deployments.md) run on the schedules in the backup, even if someone archived, paused, or edited them later. To prevent that, pause them all:

KubernetesKubernetes

Docker ComposeDocker Compose

Kubernetes

Connect to `<database>` as `<role>` and run this statement:

```python
UPDATE deployments SET paused = TRUE, next_run_at = NULL
  WHERE archived_at IS NULL AND NOT paused RETURNING id;
```



Docker Compose

Run this command in the old Compose directory:

```python
docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
    -c "UPDATE deployments SET paused = TRUE, next_run_at = NULL WHERE archived_at IS NULL AND NOT paused RETURNING id"'
```



Save the output, which lists the IDs that you paused.

### End workflow runs

Your server resumes every [dynamic workflow](managed-agents-self-hosted-dynamic-workflows.md) run that was open when you took the backup, so a run can repeat its actions. End any run that must not continue. The [documentation in the new archive](managed-agents-self-hosted.md#where-to-start) shows how to list and end runs with `cma-server sched` while no server is running.

## Start the old server

If you’ve rotated the encryption key since the backup, your server needs both keys in its Secret or `.env`. Set `CMA_STORE__CREDENTIALS_ENCRYPTION_KEY` to the newest key and `CMA_STORE__CREDENTIALS_ENCRYPTION_KEYS_RETIRING` to the key that your server had when you took the backup.

Start the server without its sandboxes so that you can correct the restored records first. If the old release is earlier than 0.16.0, use its [earlier service and command names](managed-agents-self-hosted-upgrade-special-cases.md#object-names) from here on.

KubernetesKubernetes

Docker ComposeDocker Compose

Kubernetes

If you use autoscaling, the usual `helm upgrade` doesn’t start stopped servers. To start them, follow the two steps in [Autoscaled servers](managed-agents-self-hosted-upgrade-special-cases.md#autoscaling).

From the old archive’s top directory, deploy only the server chart:

```python
helm upgrade cma-server kubernetes/server/chart --namespace cma-server -f cma-server-values.yaml --wait
```



If the command fails although the servers are ready, [check the dispatcher’s environment key](managed-agents-self-hosted-troubleshooting.md#if-the-key-check-fails), which might be newer than the backup.

Docker Compose

Start only the server’s service. If your stack uses `docker-compose.scale.yml`, add `lb` to the end of the command to start the load balancer too.

```python
docker compose up --build -d cma-server
```



## Redo later changes

Your agents, environments, vault credentials, and sessions are back as they were in the backup. So are the environment keys that workers authenticate with: keys that you revoked later work again, and keys that you created later are gone.

To bring them up to date, first connect to your server:

KubernetesKubernetes

Docker ComposeDocker Compose

Kubernetes

Forward the server’s port and leave the command running:

```python
kubectl -n cma-server port-forward --address 127.0.0.1 svc/$server 8400:8400
```



In a second terminal, [point your client at your server](managed-agents-self-hosted-call-the-api.md#point-your-client-at-your-server). Use that terminal from here on.

Docker Compose

In a second terminal, [point your client at your server](managed-agents-self-hosted-call-the-api.md#point-your-client-at-your-server). Don’t run `docker compose` there, because it would pass your client’s variables to the server.

Then, correct the records in the second terminal:

1.  Repeat the changes that you made after the backup. For example, if you had archived an agent, archive it again.

2.  From the old archive’s top directory, list the keys of every environment. Pass each ID from `ant beta:environments list` as `-env`:

    ``` shiki
    echo "$ANTHROPIC_API_KEY" | ./cma-server-admin list-keys \
      -base-url http://127.0.0.1:8400 -env env_01595EKxaaTTGwwY3kyXdtbs \
      -key-file - -all
    ```

    

3.  Revoke each key that you had revoked. Pass its ID as `-key-id`:

    ``` shiki
    echo "$ANTHROPIC_API_KEY" | ./cma-server-admin revoke-key \
      -base-url http://127.0.0.1:8400 -env env_01595EKxaaTTGwwY3kyXdtbs \
      -key-id etok_01AbCdEfGhIjKlMnOpQrStUv -key-file -
    ```

    

4.  If a key that you created for your own workers is missing, give them a new one:

    ``` shiki
    echo "$ANTHROPIC_API_KEY" | ./cma-server-admin mint-key \
      -base-url http://127.0.0.1:8400 -env env_01595EKxaaTTGwwY3kyXdtbs -key-file -
    ```

    

## Copy the files that you need

Save the `/workspace` files that you want to keep to a `.tar` file for each session. In a restore, the sessions at risk are those created since the backup. In a redeploy of 0.16.x or earlier, they’re all those that ran after the upgrade, whenever they were created.

KubernetesKubernetes

Docker ComposeDocker Compose

Kubernetes

1.  List each sandbox with its session and creation time. Use the environment’s namespace after `-n`. On Google Kubernetes Engine (GKE), write `sandboxes` in place of `sandboxclaims`.

    ``` shiki
    kubectl -n cma get sandboxclaims -o 'custom-columns=NAME:.metadata.name,SESSION:.metadata.labels.anthropic\.com/session-id,SANDBOX:.status.sandbox.name,CREATED:.metadata.creationTimestamp'
    ```

    

2.  Set `$SANDBOX` to the name in the `SANDBOX` column (`NAME` on GKE) and copy its files:

    ``` shiki
    SANDBOX=<sandbox-name>
    kubectl -n cma exec "$SANDBOX" -c worker -- tar -C /workspace -cf - . > "$SANDBOX.tar"
    ```

    

3.  If `kubectl` finds no pod, install `jq` and copy the files through a temporary pod:

    ``` shiki
    kubectl -n cma get sandbox "$SANDBOX" -o json | jq --arg volume "workspace-$SANDBOX" '{
      apiVersion: "v1", kind: "Pod", metadata: {name: ("copy-" + $volume)},
      spec: (.spec.podTemplate.spec | {
        runtimeClassName, nodeSelector, tolerations, imagePullSecrets, securityContext,
        automountServiceAccountToken: false, restartPolicy: "Never", terminationGracePeriodSeconds: 1,
        containers: [.containers[] | select(.name == "worker") | {
          name: "copy", image, resources, securityContext, command: ["sleep", "3600"],
          volumeMounts: [.volumeMounts[] | select(.mountPath == "/workspace") | .readOnly = true]}],
        volumes: [{name: "workspace", persistentVolumeClaim: {claimName: $volume, readOnly: true}}]})}' \
      | kubectl -n cma create -f - &&
      kubectl -n cma wait "pod/copy-workspace-$SANDBOX" --for=condition=Ready --timeout=5m &&
      kubectl -n cma exec "copy-workspace-$SANDBOX" -- tar -C /workspace -cf - . > "$SANDBOX.tar"
    kubectl -n cma delete pod "copy-workspace-$SANDBOX"
    ```

    

Docker Compose

1.  List the sessions’ volumes. Each `/workspace` volume is named `<project>-ws-<session-id>`.

    ``` shiki
    docker volume ls --filter label=cma-server.workspace=true
    ```

    

    To see when a volume was created, run `docker volume inspect <name>`.

2.  Copy a session’s files. Take both values from its volume’s name:

    ``` shiki
    project=<project>
    session=<session-id>
    docker volume inspect "$project-ws-$session" >/dev/null &&
    docker run --rm --pull never --user 0 --entrypoint tar \
      --mount "type=volume,source=$project-ws-$session,target=/workspace,readonly" \
      "$project-sandbox" -C /workspace -cf - . > "workspace-$session.tar"
    ```

    

Check that `tar -tf` lists the files that you expect. An agent wrote them, so treat them as untrusted. Unpack them in an empty directory and don’t run `git` there, even through an editor or shell prompt.

If you’re redeploying, return to [Redeploy the old release](managed-agents-self-hosted-roll-back.md#deploy-the-old-release-again).

## Start the sandboxes



This step permanently deletes the `/workspace` files of sessions created since the backup, even with idle cleanup off.

Start any workers that you stopped. Then, start the sandboxes:

KubernetesKubernetes

Docker ComposeDocker Compose

Kubernetes

From the old archive’s top directory, deploy the sandbox chart, which restarts the dispatcher. Run this command for each environment with its own Helm release name, namespace, and sandbox values file:

```python
helm upgrade cma kubernetes/chart --namespace cma -f cma-values.yaml --wait
```



Docker Compose

In your first terminal, start the rest of the stack:

```python
docker compose up --build -d
```



## Check the result and clean up

Test the deployment and return it to service:

1.  [Start a session](managed-agents-self-hosted-call-the-api.md#start-a-session) and ask the agent to run a command.
2.  If the command runs, start your clients again. Otherwise, keep them stopped and [troubleshoot your deployment](managed-agents-self-hosted-troubleshooting.md).
3.  Check when it’s safe to [turn idle cleanup back on](managed-agents-self-hosted-roll-back.md#turn-idle-cleanup-back-on).
4.  If you paused scheduled deployments, ask their creators to unpause the ones that they still want.
5.  If the restored deployment uses the Files API, list the files whose contents are gone. Run `cma-server files audit` as the [documentation in the new archive](managed-agents-self-hosted.md#where-to-start) shows.

The `_upgraded` database still holds what clients wrote between the backup and the restore. Deleting it is permanent, so wait until you’re sure that you don’t need those records.

KubernetesKubernetes

Docker ComposeDocker Compose

Kubernetes

To delete it, connect to the `postgres` database as a database administrator and run this statement:

```python
DROP DATABASE <database>_upgraded;
```



Docker Compose

To delete it, run this command in the old Compose directory:

```python
docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d postgres -c "DROP DATABASE ${POSTGRES_DB}_upgraded"'
```



## Test a backup

To check a backup before you depend on it, load it into a second database and then delete that database. Your deployment keeps running, and the backup passes if it loads with no error.



Don’t start a server on the second database. It would run the backup’s unfinished turns again and call your inference provider and MCP servers. If you use the [Files API](managed-agents-self-hosted-files.md), it could also delete your stored files.

In the commands, replace `cma_server-<old-version>.dump.age` and `cma-backup.agekey` with the paths of your backup and its backup key.

KubernetesKubernetes

Docker ComposeDocker Compose

Kubernetes

1.  Find your connection string, which names `<database>` and `<role>`, in `migrate.database.url` in the server values file. If that isn’t set, use `database.url`. Leave out any password, because the command prompts for it. Point any certificate path at a copy on this machine.

2.  Connect to the `postgres` database as a database administrator and create the second database:

    ``` shiki
    CREATE DATABASE <database>_restored OWNER <role>;
    ```

    

3.  Load the backup with a `pg_restore` that has the same major version as your database server. In the connection string, change the database to `<database>_restored`.

    ``` shiki
    age -d -i cma-backup.agekey cma_server-<old-version>.dump.age \
      | PGSSLMODE=require pg_restore -d '<connection-string-for-restored-database>' --no-owner --exit-on-error
    ```

    

If you get an error, fix its cause, run `DROP DATABASE <database>_restored;`, and repeat steps 2 and 3.

When you’re done, delete the second database as the database administrator:

```python
DROP DATABASE <database>_restored;
```



Docker Compose

Leave the stack running and go to its Compose directory.

Create the second database and load the backup into it. Leave `$POSTGRES_USER` and `$POSTGRES_DB` as they are, because the container sets them.

```python
docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d postgres \
    -c "DROP DATABASE IF EXISTS ${POSTGRES_DB}_restored" -c "CREATE DATABASE ${POSTGRES_DB}_restored"' \
  && age -d -i cma-backup.agekey cma_server-<old-version>.dump.age \
  | docker compose exec -T postgres sh -c 'pg_restore -U "$POSTGRES_USER" -d "${POSTGRES_DB}_restored" --no-owner --exit-on-error'
```



A successful load prints `DROP DATABASE` and `CREATE DATABASE` with no error after them. If you get an error, fix its cause and run the command again.

When you’re done, delete the second database:

```python
docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d postgres -c "DROP DATABASE ${POSTGRES_DB}_restored"'
```



## Next steps



[Upgrade self-hosted Claude Managed Agents](managed-agents-self-hosted-upgrade.md)

Upgrade again after you’ve fixed the problem.

[PreviousRoll back](managed-agents-self-hosted-roll-back.md)[NextPause an agent](managed-agents-self-hosted-pause-an-agent.md)
